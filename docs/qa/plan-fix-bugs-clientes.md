---
title: Plan de fixes — bugs reportados (Clientes + Inventory)
status: pendiente
fecha: 2026-05-20
owner: Leandro
---

# Plan de fixes — bugs reportados

Cuatro bugs reportados, dos comparten raíz. Todos frontend-only.

---

## Bug 1 — Alta de Persona Jurídica falla con "El nombre es obligatorio"

### Síntoma
Al intentar dar de alta una Persona Jurídica desde el modal de Cliente, el backend rechaza la creación con "El nombre es obligatorio", aunque la Razón Social esté completa.

### Causa raíz
- Backend (swagger): `CrearClienteRequest.nombre` es `required` con `minLength: 1`.
- Frontend ([src/components/shared/ClienteModal.tsx:259](../../src/components/shared/ClienteModal.tsx#L259)): al armar el payload para `tipoSujeto === 'J'` envía `nombre: ''` (string vacío). El backend lo rechaza.

### Fix propuesto
En `ClienteModal.handleSubmit`, mapear `nombre = razonSocial.trim()` cuando es Persona Jurídica. Es la solución mínima que satisface `minLength: 1` sin tocar backend y es semánticamente correcta (en 'J', el "nombre del sujeto" ES la razón social).

```diff
- nombre: state.tipoSujeto === 'J' ? '' : state.nombre.trim(),
+ nombre: state.tipoSujeto === 'J' ? state.razonSocial.trim() : state.nombre.trim(),
```

### Archivos a tocar
- [src/components/shared/ClienteModal.tsx](../../src/components/shared/ClienteModal.tsx) — línea 259.

### Tests
- Agregar caso en [src/components/shared/__tests__/ClienteModal.test.tsx](../../src/components/shared/__tests__/ClienteModal.test.tsx) que verifique que al guardar una Persona Jurídica el `createCliente` es invocado con `nombre === razonSocial`.

---

## Bug 2 — "Error al actualizar cliente" al agregar teléfono / datos de contacto

### Síntoma
Al editar un cliente existente y agregar/modificar teléfono, email o dirección, el guardado falla con el mensaje genérico "Error al actualizar cliente".

### Causa raíz
**Misma raíz que Bug 1** cuando el cliente editado es Persona Jurídica:
- `ActualizarClienteRequest.nombre` también es `required` con `minLength: 1`.
- El frontend sigue armando el payload con `nombre: ''` para 'J' ([src/components/shared/ClienteModal.tsx:259](../../src/components/shared/ClienteModal.tsx#L259)).
- El PUT vuelve 400 y el handler de error en [src/lib/api/clientes.ts:113](../../src/lib/api/clientes.ts#L113) no extrae `title`/`detail` del ProblemDetails de .NET, por lo que se muestra el fallback genérico.

### Causas secundarias a descartar (verificar tras el fix)
1. **Permiso Admin**: el endpoint `PUT /api/clientes/{id}` requiere rol `Admin` (swagger). Si el usuario que reporta no es Admin → 403 → mismo mensaje genérico.
2. **`telefono` con más de 20 caracteres**: el backend lo rechaza (`maxLength: 20`).

### Fix propuesto
1. **Fix principal**: mismo cambio del Bug 1 (resuelve el caso de Persona Jurídica, que es el escenario más probable).
2. **Mejora de feedback de error** en [src/lib/api/clientes.ts](../../src/lib/api/clientes.ts): el parser actual hace `err?.error || err?.message || JSON.stringify(err?.errors)`. ProblemDetails de .NET trae `title` y `detail`, y `ValidationProblemDetails` además trae `errors: { campo: [mensajes] }`. Mejorar:

```ts
const errorMessage =
  err?.detail ||
  err?.title ||
  err?.error ||
  err?.message ||
  (err?.errors ? Object.entries(err.errors).map(([k, v]) => `${k}: ${(v as string[]).join(', ')}`).join(' · ') : null) ||
  'Error al actualizar cliente';
```

Aplicar igual en `createCliente` y `updateCliente`.

### Archivos a tocar
- [src/components/shared/ClienteModal.tsx](../../src/components/shared/ClienteModal.tsx) — fix compartido con Bug 1.
- [src/lib/api/clientes.ts](../../src/lib/api/clientes.ts) — parser de errores `createCliente` y `updateCliente`.

### Tests
- Caso en `ClienteModal.test.tsx` que verifique edición de Persona Jurídica con solo teléfono modificado: `updateCliente` debe llamarse con `nombre === razonSocial`.
- Caso en `clientes.test.ts` que verifique extracción de `title`/`detail` y `errors` de ProblemDetails.

### Verificación manual post-fix
- Editar un cliente Persona Jurídica existente, agregar un teléfono y guardar → debe persistir.
- Editar un cliente Persona Física, agregar email y guardar → debe persistir.
- Si tras el fix sigue fallando, capturar el body de la respuesta 4xx desde DevTools (Network) — el nuevo parser debería mostrarlo en pantalla.

---

## Bug 3 — Sacar botón "Ver Cuenta Corriente" del listado de clientes

### Síntoma
El botón "Ver Cuenta Corriente" (ícono de flechas) aparece en cada fila del directorio de clientes y no se quiere mostrar.

### Ubicación
[src/components/shared/ClientesView.tsx:120-127](../../src/components/shared/ClientesView.tsx#L120-L127) — `<Link>` con `title="Ver Cuenta Corriente"` que apunta a `/admin/clientes/{id}/cuenta-corriente`.

El componente se reusa tanto en `/admin/clientes` como en `/pos/clientes`, así que el botón desaparece de ambos contextos.

### Fix propuesto
Eliminar el `<Link>` de "Ver Cuenta Corriente". Mantener la página `/admin/clientes/[id]/cuenta-corriente` viva para no romper deep-links existentes. Si se decide eliminar la página completa, hacerlo en un cambio separado.

### Archivos a tocar
- [src/components/shared/ClientesView.tsx](../../src/components/shared/ClientesView.tsx) — eliminar líneas 120-127 (el `<Link>` y su SVG).
- Eliminar `Link` del import si queda sin uso después del cambio (verificar `<Link>` en el resto del archivo).

### Tests
- Eliminar el test `muestra link de cuenta corriente por cliente` en [src/components/shared/__tests__/ClientesView.test.tsx:183-188](../../src/components/shared/__tests__/ClientesView.test.tsx#L183-L188).
- Revisar [e2e/admin-clientes.spec.ts](../../e2e/admin-clientes.spec.ts) por si hay un caso e2e que clickea el botón.

---

## Bug 4 — Sacar card "Promoción" del formulario de inventario

### Síntoma
La card "Promoción" (toggle con descripción `"Activá para definir una promoción del tipo 'Llevá N, pagá M'"`) aparece en el alta y edición de productos. Se quiere ocultarla del front.

### Ubicación
- Componente: [src/components/admin/inventory/PromocionSection.tsx](../../src/components/admin/inventory/PromocionSection.tsx).
- Renderizada en:
  - [src/app/(app)/admin/inventory/new/page.tsx:642](../../src/app/(app)/admin/inventory/new/page.tsx#L642).
  - [src/app/(app)/admin/inventory/edit/[id]/page.tsx:528](../../src/app/(app)/admin/inventory/edit/[id]/page.tsx#L528).

### Fix propuesto
Sacar la card del front sin borrar la lógica de persistencia (puede que se reactive más adelante). Mínima invasión:

1. Eliminar el render de `<PromocionSection ... />` en ambas pages (línea 642 de `new` y 528 de `edit`).
2. Eliminar el import de `PromocionSection` en ambas pages.
3. **Conservar** el state `promocion` / `productState.promocion` y las llamadas `savePromocion` / `deletePromocion` para no romper productos que ya tengan promoción cargada (al editar, simplemente no se ve la sección pero no se borra). Si se quiere borrado total, hacerlo en un cambio aparte.
4. El componente `PromocionSection.tsx` y los tests quedan vivos por si se vuelve a montar (no eliminar archivos).

> Alternativa más agresiva: borrar también el state, los imports de `savePromocion/deletePromocion/PromocionNxM/getPromocion`, el componente y sus tests. Definir antes si la decisión es "ocultar temporalmente" o "remover feature".

### Archivos a tocar
- [src/app/(app)/admin/inventory/new/page.tsx](../../src/app/(app)/admin/inventory/new/page.tsx).
- [src/app/(app)/admin/inventory/edit/[id]/page.tsx](../../src/app/(app)/admin/inventory/edit/[id]/page.tsx).

### Tests
- No hace falta tocar `PromocionSection.test.tsx` (el componente sigue existiendo).
- Si existe algún e2e que abre la card en el form de producto, eliminarlo.

### A confirmar antes de implementar
- ¿Ocultar temporalmente (mantener archivos) o remover por completo (borrar componente, hook y tests)?

---

## Orden sugerido de ejecución

1. Bug 3 (quitar botón cuenta corriente) — cambio aislado.
2. Bug 4 (sacar card Promoción) — cambio aislado, definir antes alcance (ocultar vs remover).
3. Bug 1 + Bug 2 (un solo commit) — comparten raíz, fix idéntico en `ClienteModal`. Sumar la mejora del parser de errores de `clientes.ts` en el mismo commit.

Cada uno como un commit `fix:` / `refactor:` separado (auto-tagging semver):
- `fix(clientes): permitir alta y edicion de personas juridicas`
- `fix(clientes): mostrar detalle de error de validacion del backend`
- `fix(clientes): quitar boton ver cuenta corriente del listado`
- `refactor(inventory): ocultar card de promocion del formulario de producto`
