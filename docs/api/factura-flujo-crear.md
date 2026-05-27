# Flujo de creación de factura — Guía para el frontend

## Visión general

Una factura pasa por dos pasos separados:

1. **Crear** (`POST /api/facturas`) — persiste la factura en estado `PENDIENTE`. No mueve stock, no emite CAE.
2. **Confirmar** (`POST /api/facturas/{id}/confirmar`) — emite el CAE (si corresponde), descuenta stock y registra cuenta corriente.

El flujo normal es crear → confirmar en la misma sesión de caja. El estado `PENDIENTE` existe como buffer; no es para dejar facturas sin confirmar.

---

## Datos previos que el frontend necesita tener

Antes de mostrar la pantalla de nueva factura, el frontend ya debe contar con:

| Dato | De dónde sale |
|---|---|
| `sucursalId` | Claim `sucursal_id` del JWT del cajero logueado |
| Lista de clientes | `GET /api/clientes` |
| Lista de productos | `GET /api/productos` |
| Tipos de comprobante | hardcodeados (ver tabla abajo) o `GET /api/tipos-comprobante` si existe |

### `sucursalId` desde el JWT

Al hacer login, la respuesta incluye:

```json
{
  "accessToken": "...",
  "usuario": {
    "id": 1,
    "nombre": "Juan",
    "rol": "Cajero",
    "sucursalId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

Este `sucursalId` es el `puntoVentaId` que hay que mandar al crear la factura. El usuario no lo elige — se toma automáticamente de la sesión.

---

## Tipos de comprobante

| Código | Descripción | Emite CAE | Requiere `puntoVentaId` |
|---|---|---|---|
| `A` | Factura A | Sí | Sí |
| `B` | Factura B | Sí | Sí |
| `C` | Factura C | Sí | Sí |
| `X` | Ticket | No | No (opcional) |
| `NC` | Nota de Crédito | Sí | Sí |
| `ND` | Nota de Débito | Sí | Sí |

**Regla**: cualquier tipo que emita CAE requiere `puntoVentaId` obligatorio. Si se omite, la API devuelve `400`.

### Qué tipo mostrarle al cliente según situación IVA

La API valida esto y devuelve `409` si hay incompatibilidad, pero es mejor pre-seleccionar en el frontend:

| Situación IVA del cliente | Tipo a emitir |
|---|---|
| `CF` — Consumidor Final | `B` |
| `RI` — Responsable Inscripto | `A` |
| `M` — Monotributista | `B` |
| `EX` — Exento | `B` |
| `EXT` — Exterior | `B` |

> La empresa seedeada es `RI`. Si la empresa fuera `M` o `EX`, el tipo sería `C` para todos los casos. La lógica exacta está en el backend (`ValidacionFacturaService`), pero pre-seleccionar evita un round-trip fallido.

---

## Paso 1 — Crear factura

### Request

```
POST /api/facturas
Authorization: Bearer {token}
Content-Type: application/json
```

```json
{
  "clienteId": 1,
  "puntoVentaId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "tipoComprobanteCodigo": "B",
  "moneda": "ARS",
  "listaPrecioCodigo": "DEFAULT",
  "mueveStock": true,
  "detalles": [
    {
      "productoId": "a1b2c3d4-...",
      "cantidad": 2,
      "descuentoPorc": 0,
      "observaciones": null
    }
  ]
}
```

| Campo | Tipo | Requerido | Notas |
|---|---|---|---|
| `clienteId` | `int` | Sí | |
| `puntoVentaId` | `guid` | Sí si tipo A/B/C/NC/ND | Tomar del JWT |
| `tipoComprobanteCodigo` | `string` | Sí | `"A"`, `"B"`, `"C"`, `"X"` |
| `moneda` | `string` | No | Default `"ARS"` |
| `listaPrecioCodigo` | `string` | No | Default `"DEFAULT"` |
| `mueveStock` | `bool` | No | Default `true` |
| `detalles` | array | Sí (mín. 1 ítem) | |
| `detalles[].productoId` | `guid` | Sí | |
| `detalles[].cantidad` | `decimal` | Sí | Debe ser > 0 |
| `detalles[].descuentoPorc` | `decimal` | No | Default `0`. Ej: `10` = 10% |

### Response `201 Created`

```json
{
  "id": "factura-guid",
  "estado": "PENDIENTE",
  "estadoPago": "PENDIENTE",
  "numero": null,
  "cae": null,
  "caefchVto": null,
  "totalMonedaDefault": 3600.00,
  "detalles": [
    {
      "productoId": "...",
      "nombreProducto": "Coca-Cola 500ml",
      "cantidad": 2,
      "precio": 1487.60,
      "alicuotaIVA": 21.00,
      "descuentoPorc": 0,
      "importe": 2975.21,
      "importeIVA": 624.79,
      "total": 3600.00
    }
  ]
}
```

> Los precios en `detalles` que devuelve la API son **sin IVA** (`precio`, `importe`). El campo `total` es con IVA. El frontend puede mostrar ambos o solo el total según el tipo de comprobante (A muestra IVA discriminado, B/C/X no).

### Errores posibles en Crear

| HTTP | Causa |
|---|---|
| `400` | Sin detalles, cantidad ≤ 0, importe ≤ 0, puntoVentaId faltante para tipo electrónico |
| `404` | Cliente o producto no encontrado |
| `409` | Situación IVA incompatible (ej: cliente CF con Factura A), producto inactivo |

---

## Paso 2 — Confirmar factura

```
POST /api/facturas/{id}/confirmar
Authorization: Bearer {token}
```

Sin body. La factura debe estar en estado `PENDIENTE`.

### Qué hace la API al confirmar

- **Tipo A/B/C/NC/ND**: llama a Simple FE para obtener el CAE. Si ARCA aprueba, asigna `numero`, `cae` y `caefchVto`.
- **Tipo X (Ticket)**: asigna número local incremental por punto de venta.
- Descuenta stock en depósito.
- Registra movimiento en cuenta corriente del cliente.
- Cambia estado a `CONFIRMADO`.

### Response `200 OK`

```json
{
  "id": "factura-guid",
  "estado": "CONFIRMADO",
  "numero": 1,
  "cae": "12345678901234",
  "caefchVto": "2026-05-14T00:00:00Z",
  "totalMonedaDefault": 3600.00
}
```

### Errores posibles en Confirmar

| HTTP | Causa |
|---|---|
| `400` | La factura no tiene puntoVentaId y el tipo requiere CAE |
| `404` | Factura no encontrada |
| `409` | La factura no está en estado PENDIENTE, o Simple FE rechazó el comprobante |

---

## Flujo completo — pseudocódigo

```js
// 1. Obtener sucursalId del JWT al iniciar sesión
const { sucursalId } = authResponse.usuario;

// 2. Crear la factura
const factura = await api.post('/api/facturas', {
  clienteId: clienteSeleccionado.id,
  puntoVentaId: sucursalId,          // siempre desde el JWT
  tipoComprobanteCodigo: tipoSegunCliente(clienteSeleccionado.sitAnteIVA),
  detalles: carrito.map(item => ({
    productoId: item.id,
    cantidad: item.cantidad,
    descuentoPorc: item.descuento ?? 0,
  })),
});

// 3. Confirmar
const facturaConfirmada = await api.post(`/api/facturas/${factura.id}/confirmar`);

// 4. Mostrar comprobante
console.log(facturaConfirmada.numero, facturaConfirmada.cae);
```

---

## Notas

- **`puntoVentaId` nunca lo elige el usuario**: se toma del claim `sucursal_id` del JWT. Si el cajero no tiene sucursal asignada (rol Admin global), el administrador deberá seleccionarla o la factura será sin CAE (tipo X).
- **Precios**: el backend recalcula todo desde el catálogo. Lo que manda el frontend en `detalles` son solo `productoId`, `cantidad` y `descuentoPorc` — no precios.
- **Stock**: se descuenta al confirmar, no al crear. Si la confirmación falla, el stock no se mueve.
- **CAE**: si Simple FE está caído o devuelve error, la confirmación falla con `409` y la factura queda `PENDIENTE`. Se puede reintentar confirmar.
