# Plan — Transferencia de stock entre depósitos

Implementación frontend del feature documentado en [transferencia-stock.md](./transferencia-stock.md).

## Defaults asumidos

| Decisión | Valor |
|---|---|
| Selector de producto | Autocomplete por nombre + lista de items agregados abajo |
| Validación de cantidades | Bloqueante (no se puede submit si supera stock disponible) |
| Después de crear | Redirige al detalle de la transferencia |
| Cantidad | Decimal con hasta 2 decimales |
| Acceso desde sidebar | No (se accede vía /admin/stock) |

## Capa de datos

### `src/lib/api/stock.ts` — agregar

**Tipos:**
- `TransferenciaItemDto` — `{ productoId, productoNombre, cantidad }`
- `TransferenciaDto` — encabezado + detalles (según response del POST/GET detalle)
- `TransferenciaResumenDto` — fila del listado (`id, fecha, depositoOrigenNombre, depositoDestinoNombre, cantidadProductos, cantidadTotal`)
- `CrearTransferenciaRequest` — `{ depositoOrigenId, depositoDestinoId, observacion?, items: [{productoId, cantidad}] }`
- `TransferenciasFilters` — `{ depositoOrigenId?, depositoDestinoId?, desde?, hasta?, pagina?, porPagina? }`

**Funciones:**
- `createTransferencia(data)` — POST `/api/proxy/depositos/transferencias`. Maneja 409 con mensaje del backend.
- `fetchTransferencia(id)` — GET `/api/proxy/depositos/transferencias/{id}`
- `fetchTransferencias(filters)` — GET `/api/proxy/depositos/transferencias` con query params

### `src/lib/hooks/useStock.ts` — agregar

- `useTransferencias(filters)` — query con key `['transferencias', filters]`
- `useTransferencia(id)` — query con key `['transferencias', id]`
- `useCreateTransferencia()` — mutación que invalida:
  - `['depositos']` (stockTotal cambia en ambos)
  - `['depositos', origenId, 'productos']`
  - `['depositos', destinoId, 'productos']`
  - `['movimientos']`
  - `['valor-inventario']`
  - `['transferencias']`

## UI

### `/admin/stock/transferencias/page.tsx` — listado

- Header con título "Transferencias" + botón "Nueva transferencia"
- Filtros: select de origen, select de destino, fecha desde, fecha hasta
- Tabla: Fecha · Origen → Destino · # productos · Cantidad total · Acciones (Eye → detalle)
- Banner de error si la query falla
- Paginación simple (pagina, porPagina) — fase 2 si hace falta

### `/admin/stock/transferencias/nueva/page.tsx` — alta

Layout dos columnas:

**Columna izquierda — Configuración:**
- Select origen (cajas habilitadas)
- Select destino (excluye el seleccionado como origen)
- Textarea observación (max 500 chars, contador)

**Columna derecha — Items:**
- Autocomplete sobre productos del stock del origen (deshabilitado hasta elegir origen)
- Al seleccionar producto, se agrega a la lista con:
  - nombre
  - input cantidad (number, step 0.01, min 0.01)
  - chip con stock disponible
  - botón eliminar
- Validación inline si `cantidad > stockDisponible`
- Si el producto ya está en la lista, se enfoca su input en lugar de duplicar
- Estado vacío: "Seleccioná productos para transferir"

**Footer del form:**
- Resumen: "X productos · Y unidades totales"
- Botón "Cancelar" (vuelve a la lista)
- Botón "Confirmar transferencia" — disabled si: sin origen, sin destino, sin items, alguna cantidad inválida, alguna cantidad supera stock, en submit
- Mensaje de error general (caso 400/409 del backend)

**Al éxito:** redirige a `/admin/stock/transferencias/{id}`

### `/admin/stock/transferencias/[id]/page.tsx` — detalle

- Breadcrumb back a la lista
- Card encabezado: fecha, origen → destino, observación
- Tabla de detalles: producto · cantidad
- Sin acciones (las transferencias son inmutables per el contrato)

## Wireup

- En `/admin/stock/page.tsx` (header de "Depósitos"), botón secundario al lado de "Nuevo depósito":
  - "Transferencias" → `/admin/stock/transferencias`

## Orden de implementación

1. API + tipos (`stock.ts`)
2. Hooks (`useStock.ts`)
3. Listado (`/transferencias/page.tsx`)
4. Detalle (`/transferencias/[id]/page.tsx`)
5. Alta (`/transferencias/nueva/page.tsx`) — el más grande
6. Wireup en `/admin/stock/page.tsx`
7. Verificar typecheck final

## Fuera de alcance (futuro)

- Anulación / reversión de transferencias (el contrato actual no expone endpoint para eso)
- Bulk import de items vía CSV
- Adjuntar archivos a la observación
