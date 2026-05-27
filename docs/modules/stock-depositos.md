# Stock y Depósitos

## Modelo de datos

Un producto puede estar en **múltiples depósitos**. La tabla `DepositoProducto` guarda el stock de cada combinación producto+depósito de forma independiente.

```
Producto ──< DepositoProducto >── Deposito
                  │
               Stock
               StockMinimo
               UltActualizacion
```

## Asociación producto-depósito

No hay un paso explícito de "agregar producto al depósito". La asociación se crea **automáticamente la primera vez que entra stock** para esa combinación. Si el producto ya estaba en ese depósito, simplemente suma.

## Endpoints

| Acción | Endpoint | Body |
|---|---|---|
| Agregar stock (desde el producto) | `POST /api/productos/{id}/stock` | `{ depositoId, cantidad, stockMinimo }` |
| Agregar stock (desde el depósito) | `POST /api/depositos/{id}/stock/entrada` | `{ productoId, cantidad, stockMinimo }` |
| Retirar stock manualmente | `POST /api/depositos/{id}/stock/salida` | `{ productoId, cantidad }` |
| Mover stock entre depósitos | `POST /api/depositos/transferencias` | `{ depositoOrigenId, depositoDestinoId, items[] }` |
| Ver movimientos | `GET /api/depositos/movimientos` | `?productoId=&depositoId=&pagina=&porPagina=` |

> Todos los endpoints de escritura requieren rol **Admin**.

## Flujos comunes

### Producto nuevo sin stock
1. Crear el producto (`POST /api/productos`)
2. Agregar stock en el depósito deseado (`POST /api/productos/{id}/stock`)
   → Si el producto no estaba en ese depósito, se crea la asociación automáticamente

### Producto que quedó sin depósito
Puede ocurrir si se eliminó el depósito donde estaba el producto con stock 0.
Solución: usar `POST /api/productos/{id}/stock` con cualquier depósito activo para reinicializar.

### Producto en múltiples depósitos
Llamar a `POST /api/productos/{id}/stock` con distintos `depositoId`.
Cada llamada crea o actualiza la relación en ese depósito de forma independiente.

### Mover stock de un depósito a otro
Usar `POST /api/depositos/transferencias`. Descuenta del origen y acredita en el destino con trazabilidad completa.
