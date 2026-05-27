# Plan — Combos (productos con componentes)

Implementación frontend de los endpoints de combos.

## Contrato backend

```
GET    /api/productos/{id}/combo
POST   /api/productos/{id}/combo            { componenteId, cantidad }
PUT    /api/productos/{id}/combo/{nro}      { cantidad }
DELETE /api/productos/{id}/combo/{nro}      → 204
```

- Un producto es combo cuando tiene `Tipo: "C"` (se setea en POST/PUT `/api/productos`).
- `GET /api/productos/{id}` devuelve `componentes[]` con `{ numeroLinea, componenteId, componenteCodigo, componenteDescripcion, cantidad }`.

## Reglas del backend
- Sólo productos con `Tipo = "C"` aceptan componentes.
- No se puede agregar un combo dentro de otro combo.
- No se puede duplicar el mismo componente.
- Cantidad siempre > 0.
- El `nro` de la ruta es el `numeroLinea` que devuelve el GET/POST.

## Capa de datos

### `src/lib/api/combos.ts` (existente — extender)
- `fetchComboComponentes(productoId)` → GET
- `agregarComponente(productoId, { componenteId, cantidad })` → POST
- `actualizarCantidadComponente(productoId, nro, cantidad)` → PUT
- `eliminarComponente(productoId, nro)` → DELETE

### `src/lib/hooks/useCombos.ts` (existente — extender)
- `useComboComponentes(productoId)` con `enabled: !!productoId`
- `useAgregarComponente()`, `useActualizarComponente()`, `useEliminarComponente()` con invalidación de `['productos']`, `['productos', id]` y `['combos', id]`.

### `src/lib/api/productos.ts`
- Agregar campo opcional `componentes?: ComponenteDto[]` a `ProductoApi`.
- Agregar campo `tipo?: 'C' | 'P' | string` (si todavía no está).

## UI

### `/admin/inventory/new` y `/admin/inventory/edit/[id]`
- Toggle / checkbox **"Es combo"** que setea `Tipo: 'C'` en el create/update.
- Cuando el toggle está activo, esconder o deshabilitar campos que no aplican a combos (stock inicial, depósito) — a definir según el contrato del backend.

### `/admin/inventory/edit/[id]` — sección "Componentes del combo"
- Aparece sólo cuando `producto.tipo === 'C'`.
- Tabla: Componente (codigo + descripción) · Cantidad (editable inline) · Acción (eliminar).
- Botón **"Agregar componente"** → modal con:
  - Autocomplete sobre productos NO-combo (filtra `tipo !== 'C'` + excluye los ya agregados).
  - Input cantidad (entero > 0).
- Estado vacío: "Este combo no tiene componentes aún."

## Validaciones cliente

- No agregar el mismo `componenteId` dos veces (filtrar en autocomplete).
- No agregar productos cuyo `tipo === 'C'` (filtrar en autocomplete).
- Cantidad: entero > 0, sin decimales.
- Si el usuario destildea "Es combo" en un producto que ya tiene componentes → bloquear con mensaje *"Primero eliminá los componentes."*

## Decisiones tomadas

| Decisión | Valor |
|---|---|
| Sección de componentes | Sólo visible cuando `tipo === 'C'` |
| Destildar "Es combo" con componentes existentes | Bloquear con mensaje "Primero eliminá los componentes" |
| Stock inicial / depósito en alta | Se ocultan cuando "Es combo" está activado |
| Autocomplete de componentes | Cualquier producto no-combo, sin filtro de stock |
| Badge "Combo" en listado | Sí, chip chico al lado del nombre |
| Cantidad | Entero > 0, sin decimales |
| Precio del combo | Manual (el admin lo setea, sin sugerencia automática) |

## Orden de implementación

1. Extender API + tipos en `combos.ts` y `productos.ts`.
2. Hooks `useComboComponentes`, `useAgregar/Actualizar/EliminarComponente`.
3. Componente `ComponentesComboSection` en `/components/admin/inventory/`.
4. Toggle "Es combo" en alta y edición.
5. Wireup en `/admin/inventory/edit/[id]` debajo del form.
6. Badge "Combo" en listado.

## Fuera de alcance

- Cálculo automático de precio del combo a partir de los componentes (backend no lo expone).
- Bulk-add de componentes desde CSV.
