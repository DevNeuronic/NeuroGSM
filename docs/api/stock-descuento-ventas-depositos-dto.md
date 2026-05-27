# Cambios de API — Descuento de stock en ventas y respuesta de depósitos

Fecha: 2026-04-29  
Branch: `main`

---

## 1. Stock — Descuento real al confirmar venta

### Qué pasaba

`POST /api/facturas/{id}/confirmar` no descontaba stock. `DescontarAsync` era un stub (`Task.CompletedTask`) y `TipoComprobante.MovStock` era `null` en todos los registros, por lo que `SetMovimientoAsync` salía antes de procesar cualquier movimiento.

### Qué cambió

- `DescontarAsync` ahora resuelve el depósito predeterminado y ejecuta `SetMovimientoAsync`.
- Migración de datos: los tipos de comprobante de venta recibieron el valor correcto de `MovStock`:

| Código | Tipo | MovStock | Efecto |
|--------|------|----------|--------|
| `A`, `B`, `C`, `X` | VENTA | `E` | Descuenta stock al confirmar |
| `NC` | VENTA | `I` | Repone stock al confirmar (devolución) |
| `ND` | VENTA | `null` | No mueve stock |

### Requisito para que el descuento ocurra

La factura **debe tener `TipoComprobanteCodigo`** asignado. Si es `null`, el backend omite el movimiento de stock sin error. Asegurarse de enviar este campo al crear la factura:

```jsonc
// POST /api/facturas
{
  "tipoComprobanteCodigo": "X",   // ← obligatorio para mover stock
  "mueveStock": true,             // default true
  "detalles": [...]
}
```

### Flujo completo

```
POST /api/facturas/{id}/confirmar
  → verifica factura.MueveStock && factura.TipoComprobanteCodigo != null
  → obtiene depósito predeterminado (Habilitado=true, Default=true)
  → por cada detalle donde producto.MueveStock=true:
      - producto simple/servicio: crea MovimientoStock y actualiza DepositoProducto.Stock
      - producto combo: crea MovimientoStock por cada componente × cantidad
  → guarda cambios dentro de la misma transacción de confirmación
```

---

## 2. Depósitos — Respuesta rediseñada con productos y precio

### `GET /api/depositos` y `GET /api/depositos/{id}`

**Antes:** devolvía la entidad cruda, `depositoProductos` siempre llegaba `[]`.

**Ahora:** devuelve un DTO proyectado con el stock de cada producto en ese depósito.

**Respuesta:**

```jsonc
{
  "id": "...",
  "codigo": "DEP-01",
  "nombre": "Depósito Central",
  "ubicacion": "Planta baja",
  "habilitado": true,
  "default": true,
  "stockTotal": 150.0,           // suma de stock de todos los productos
  "depositoProductos": [
    {
      "productoId": "...",
      "nombre": "Agua mineral 500ml",
      "precio": 500.00,          // precio de lista del producto
      "stock": 100.0,
      "stockMinimo": 10.0,       // umbral de reposición (0 = sin control)
      "ultActualizacion": "2026-04-29T12:00:00Z"
    }
  ]
}
```

**`GET /api/depositos/default`** devuelve la misma estructura para el depósito marcado como predeterminado.

### `stockMinimo` — qué significa

Es el umbral de alerta de reposición por producto/depósito. Cuando `stock < stockMinimo`, el producto está bajo mínimo. Un valor `0` indica que no se configuró umbral.

Se establece al crear el producto (`POST /api/productos` con `stockMinimo: N`) y aplica al primer movimiento de entrada al depósito predeterminado.

---

## Resumen de endpoints con cambios

| Método | Endpoint | Cambio |
|--------|----------|--------|
| `POST` | `/api/facturas/{id}/confirmar` | Ahora descuenta stock real en el depósito predeterminado |
| `GET` | `/api/depositos` | Respuesta incluye `stockTotal` y `depositoProductos` con `precio` |
| `GET` | `/api/depositos/{id}` | Ídem |
| `GET` | `/api/depositos/default` | Ídem |
