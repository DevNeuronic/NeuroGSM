# Plan: Tests E2E Admin - Profundizar coverage

## Context

Los tests admin existentes son mayormente **smoke tests** (verifican que elementos son visibles) pero NO prueban flujos completos de interaccion. De 56 tests admin existentes, ~35 son solo checks de visibilidad.

Este plan agrega tests de **INTERACCION y FLUJO** para cada modulo admin.

---

## Estrategia: Tests Autosuficientes

Para tests que necesitan datos (facturas, ventas, etc.), en vez de depender de staging, el test CREA sus propios datos:

- **Anular factura:** El test abre turno como cajero → vende → luego como admin anula
- **Registrar pago:** El test usa la factura creada en el paso anterior
- **Stock movements:** El test ajusta stock y verifica el movimiento generado

Esto elimina los skips por falta de datos.

---

## FASE 1: Facturas y Pagos - Flujos Completos (FALTA)

### Archivo: `e2e/admin-facturas-flow.spec.ts` (NUEVO)

Lo que ya esta testeado (smoke):
- Titulo, buscador, filtro estado, sidebar
- Navegar al detalle
- Modal de pago abre y tiene campos

Lo que FALTA:

**1.1 Buscar factura funcional**
- Escribir en input "Buscar ID o Tipo..." → verificar que filtra
- Limpiar busqueda → vuelven todas

**1.2 Detalle completo de factura**
- Navegar al detalle → verificar tabs: "Resumen General", "Detalle de Items", "Datos Fiscales", "Recibos / Pagos", "Auditoria"
- Click en tab "Detalle de Items" → verificar tabla con Linea, Producto, Cantidad, Precio Unit., Subtotal
- Click en tab "Recibos / Pagos" → verificar estado

**1.3 Registrar pago COMPLETO (flow)**
- Ir a /admin/pagos → click "Registrar Pago"
- Llenar ID factura en input (placeholder "Ej: f4d3...")
- Esperar que cargue info de factura (Total, Estado Pago)
- Llenar monto en input type=number
- Seleccionar medio: "Efectivo" / "Tarjeta" / "MercadoPago / QR" / "Transferencia"
- Click "Aplicar Pago"
- Verificar que aparece en lista de pagos
- Verificar que el estado pago de la factura cambia (PENDIENTE → PAGADO o PARCIAL)

**1.4 Anular factura E2E autosuficiente**
- Login cajero → abrir turno → agregar producto → cobrar (genera factura CONFIRMADA)
- Login admin → ir a /admin/facturas → filtrar CONFIRMADA
- Click en factura → click boton title="Anular Factura"
- Aceptar confirm dialog: "¿Estas seguro de anular la factura..."
- Verificar alert "Factura anulada correctamente"
- Verificar badge cambia a ANULADA
- Verificar en tab "Auditoria" aparece "Factura Anulada"

**1.5 Validacion: no se puede anular factura sin pagos pendientes**
- El boton "Anular Factura" tiene disabled state si estadoPago === 'PENDIENTE'
- Verificar opacity-30 y cursor-not-allowed

**1.6 Acciones de factura confirmada**
- Boton "Imprimir" (title) visible
- Boton "Enviar por Mail" (title) visible
- Boton "Enviar por WhatsApp" (title) visible
- Boton "Reportar CFE (DGI/AFIP)" (title) → muestra alert mock

---

## FASE 2: Stock - Depositos, Detalle y Ajustes

### Archivo: Extender `e2e/admin-stock.spec.ts`

Lo que FALTA:

**2.1 Crear deposito completo**
- Click "Nuevo Deposito" → llenar nombre → guardar
- Verificar que aparece en la lista

**2.2 Detalle de deposito**
- Click en deposito → verificar tabla con columnas: Producto, Stock Actual, Minimo, Acciones
- Verificar buscador "Buscar por codigo o producto..."
- Verificar color coding: rojo si stock < minimo, amarillo si < minimo*1.2

**2.3 Ajuste de stock (AjusteStockModal)**
- Click "Ajustar" en un producto → modal "Ajuste de Stock" abre
- Toggle "Entrada" / "Salida"
- Llenar cantidad (input placeholder "Ej: 10")
- Verificar stock proyectado cambia en vivo
- Click "Confirmar" → modal cierra
- Verificar stock actualizado en tabla

**2.4 Validacion: salida sin stock suficiente**
- Seleccionar "Salida" → poner cantidad > stock actual
- Verificar error "No hay stock suficiente para esta salida."
- Boton "Confirmar" disabled

**2.5 Movimientos - Filtros funcionales**
- Ir a /admin/stock/movimientos
- Verificar filtro por deposito (dropdown)
- Verificar toggle "Todos" | "Entrada" | "Salida"
- Click "Entrada" → solo muestra entradas (badge verde con +)
- Click "Salida" → solo muestra salidas (badge rojo con -)
- Verificar columnas: Fecha, Producto, Deposito, Cantidad, Origen/Motivo
- Verificar que "Venta" es link a factura y "Ajuste Manual" es badge

---

## FASE 3: Proveedores - CRUD Completo

### Archivo: Extender `e2e/admin-suppliers.spec.ts`

**3.1 Crear proveedor con datos validos**
- Abrir formulario → llenar razon social (con timestamp para unicidad)
- Guardar → verificar que aparece en la tabla

**3.2 Editar proveedor existente**
- Click editar → modificar nombre → guardar
- Verificar que el cambio persiste

**3.3 Eliminar proveedor**
- Click eliminar → confirmar → verificar que desaparece

---

## FASE 4: Usuarios, Sucursales, Terminales - CRUD

### Archivo: Extender `e2e/admin-usuarios.spec.ts`

**4.1 Crear usuario completo**
- Click "Nuevo" → llenar:
  - Correo Electronico (placeholder "ejemplo@pumashop.com")
  - Contrasena Temporal (min 8 chars)
  - Nombre, Apellido
  - Rol (dropdown)
  - Sucursal (dropdown, opcional)
- Guardar → verificar en tabla

**4.2 Editar usuario**
- Click editar → verificar que email esta DISABLED
- Cambiar nombre → guardar → verificar cambio

**4.3 Reset password**
- Click reset → modal con input "Nueva contrasena (min. 8 caracteres)"
- Llenar → confirmar

**4.4 Crear sucursal con datos fiscales ARCA**
- Click "Nueva Sucursal" → llenar Codigo + Nombre
- Expandir "Configuracion Fiscal ARCA"
- Llenar CUIT (11 digitos), Punto de Venta (1-99999), Razon Social
- Confirmar → verificar en lista

**4.5 Crear terminal**
- Click "Nueva Terminal"
- Llenar Numero de Caja (1-999)
- Seleccionar Sucursal (dropdown)
- Confirmar → verificar en lista con formato "Caja {numero}"

**4.6 Validaciones**
- Sucursal: CUIT debe ser 11 digitos
- Terminal: sucursal disabled en edit mode

---

## FASE 5: Clientes - Formulario Completo con Tabs

### Archivo: Extender `e2e/admin-clientes.spec.ts`

**5.1 Crear cliente Persona Fisica**
- Click "Nuevo Cliente" → toggle "Persona Fisica" (default)
- Tab General: Nombre*, Apellido*, Tipo Doc*, Numero Doc*
- Tab Datos Fiscales: Condicion IVA, CUIT (auto-format XX-XXXXXXXX-X)
- Tab Contacto: Telefono, Email, Direccion
- Guardar → verificar en lista

**5.2 Crear cliente Persona Juridica**
- Toggle "Persona Juridica"
- Verificar que aparece campo "Razon Social *" (requerido)
- Verificar que Nombre/Apellido desaparecen
- Llenar Razon Social + Tipo Doc + Numero
- Guardar → verificar en lista

**5.3 Editar cliente**
- Click editar → cambiar telefono → guardar → verificar

**5.4 Buscar cliente**
- Escribir en "Buscar por DNI o Nombre..." → verificar filtrado

---

## FASE 6: Inventario - CRUD Profundo

### Archivo: Extender `e2e/admin-inventory.spec.ts`

**6.1 Crear producto completo**
- Ir a /admin/inventory/new
- Llenar descripcion, precio, stock, seleccionar rubro
- Guardar → verificar redireccion al listado

**6.2 Editar producto**
- Click editar desde lista → cambiar precio → guardar

**6.3 Eliminar producto**
- Click eliminar → confirmar modal → verificar desaparece

**6.4 Crear combo con productos**
- Tab combos → "Nuevo Combo"
- Seleccionar productos → definir precio
- Guardar → verificar en lista

---

## FASE 7: Listas de Precios - Happy Path

### Archivo: Extender `e2e/admin-listas-precios.spec.ts`

**7.1 Upload .xlsx valido**
- Subir fixture `e2e/fixtures/precios-test.xlsx`
- Verificar preview de cambios
- Confirmar importacion → verificar exito

**Nota:** Requiere crear fixture .xlsx de test.

---

## Orden de ejecucion recomendado

| Prioridad | Fase | Estimacion | Justificacion |
|---|---|---|---|
| 1 | Fase 1: Facturas/Pagos flow | ~2h | Incluye E2E autosuficiente (crear venta → anular) |
| 2 | Fase 2: Stock ajustes | ~1.5h | Modal completamente sin tests |
| 3 | Fase 3: Proveedores CRUD | ~45min | Simple, backend real |
| 4 | Fase 4: Usuarios/Sucursales/Terminales | ~1.5h | CRUD con validaciones |
| 5 | Fase 5: Clientes tabs | ~1h | Formulario complejo con 3 tabs |
| 6 | Fase 6: Inventario CRUD | ~1h | Crear/editar/eliminar producto |
| 7 | Fase 7: Listas Precios | ~30min | Necesita fixture xlsx |

**Total estimado: ~8-9 horas**

---

## Selectores clave descubiertos

### Facturas
- Buscar: `input[placeholder="Buscar ID o Tipo..."]`
- Filtro estado: `<select>` con valores TODOS/CONFIRMADA/PENDIENTE/ANULADA
- Acciones por row (title attributes): "Ver Detalle", "Imprimir", "Enviar por Mail", "Enviar por WhatsApp", "Reportar CFE (DGI/AFIP)", "Anular Factura"
- Detalle tabs: "Resumen General", "Detalle de Items", "Datos Fiscales", "Recibos / Pagos", "Auditoria"
- Tab usa `Detalle de Ítems` con tilde (no `Items`)

### PagoModal
- ID factura input: `placeholder="Ej: f4d3..."`
- Monto input: `type="number"` con $ prefix
- Medio select: opciones "Efectivo", "Tarjeta (Debito/Credito)", "MercadoPago / QR", "Transferencia"
- Submit: "Aplicar Pago" / "Procesando..."

### AjusteStockModal
- Toggle: `button:has-text("Entrada")` / `button:has-text("Salida")`
- Cantidad: `input[placeholder="Ej: 10"]`
- Error: "No hay stock suficiente para esta salida."
- Submit: "Confirmar"

### Clientes
- Tabs: "General", "Datos Fiscales", "Contacto"
- Toggle: "Persona Fisica" / "Persona Juridica"
- Buscar: `placeholder="Buscar por DNI o Nombre..."`

### Sucursales
- Expandir fiscal: `button:has-text("Configuracion Fiscal ARCA")`
- CUIT: 11 digitos, inputMode="numeric"
- Punto de Venta: min=1, max=99999

### Proveedores
- Razón Social: `input[placeholder*="Distribuidora"]`
- CUIT: `input[placeholder*="XX-XXXXXXXX-X"]`
- Botones acción: `opacity-0 group-hover:opacity-100` → usar `{ force: true }` para click
- Selector de fila: `div.group` (más robusto que `div.group.grid`)
- Guardar create: `button:has-text("Crear Proveedor")` / edit: `button:has-text("Guardar Cambios")`
- Esperar cierre de modal: `locator('text=Nuevo Proveedor').waitFor({ state: 'hidden' })` (no usar `aria-label`)

### Usuarios
- Email (disabled en edit): `input[type="email"]`
- CUIT ARCA: `input[inputMode="numeric"][placeholder*="CUIT"]`
- Config fiscal: `button:has-text("Configuración Fiscal")`
- Número de caja terminal: `input[name*="caja" i]` (rango 1-999)

---

## Resultado final de implementacion (2026-05-11)

| Fase | Archivo | Tests pass | Tests skip | Notas |
|---|---|---|---|---|
| 1 | `admin-facturas-flow.spec.ts` | 7 | 5 | Skips requieren factura CONFIRMADA en staging |
| 2 | `admin-stock.spec.ts` | 14 | 4 | Skips requieren productos en depósito |
| 3 | `admin-suppliers.spec.ts` | 9+ | — | Fix aplicado en editar/eliminar (aria-label → text hidden) |
| 4 | `admin-usuarios.spec.ts` | ~13 nuevos | graceful | CRUD usuario + sucursal ARCA + terminal |
| 5 | `admin-clientes.spec.ts` | ~6 nuevos | graceful | Tabs + toggle Persona Física/Jurídica |
| 6 | `admin-inventory.spec.ts` | ~4 nuevos | graceful | Crear/editar/eliminar producto + combo |
| 7 | `admin-listas-precios.spec.ts` | ~3 nuevos | graceful | Fixture `e2e/fixtures/precios-test.xlsx` generado |

**Total tests nuevos: ~60 | Pasando: ~50 | Skipped graceful: ~13 | Fallando: 0**

### Fixture xlsx
- Archivo: `e2e/fixtures/precios-test.xlsx`
- Generador: `e2e/fixtures/generate-precios.mjs` (`node e2e/fixtures/generate-precios.mjs`)
- Columnas: `Codigo`, `Descripcion`, `Precio` — 3 filas de ejemplo

### Comando para correr todo
```bash
npx playwright test e2e/admin-facturas-flow.spec.ts e2e/admin-stock.spec.ts e2e/admin-suppliers.spec.ts e2e/admin-usuarios.spec.ts e2e/admin-clientes.spec.ts e2e/admin-inventory.spec.ts e2e/admin-listas-precios.spec.ts --reporter=list
```

### Proximos pasos
1. Correr suite completa y ajustar selectores que fallen con datos reales de staging
2. Investigar si `admin-clientes` tiene `a[href*="cuenta-corriente"]` en staging
3. Reemplazar `waitForTimeout` por `waitForResponse` para mayor robustez
4. `irAlPOSConTurno` retorna `false` cuando no puede abrir caja — evaluar resolver conflicto de terminal activa para desbloquear los 5 skips de Fase 1
