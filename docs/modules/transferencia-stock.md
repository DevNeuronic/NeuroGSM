# Transferencia de Stock entre Depósitos

Base URL: `http://localhost:5006`  
Auth: JWT Bearer — todos los endpoints requieren `Authorization: Bearer <token>`. Los que modifican datos requieren rol `Admin`.

---

## Flujo completo

```
1. GET /api/depositos              → listar depósitos disponibles (origen y destino)
2. GET /api/depositos/{id}/stock   → ver stock del depósito origen (qué hay disponible)
3. POST /api/depositos/transferencias  → ejecutar la transferencia
4. GET /api/depositos/transferencias/{id}  → confirmar el resultado
```

---

## 1. Listar depósitos

Usar para poblar los selectores de origen y destino.

**Request**
```
GET /api/depositos
Authorization: Bearer <token>
```

**Response `200`**
```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "codigo": "DEP-CENTRAL",
    "nombre": "Depósito Central",
    "ubicacion": "Planta Baja",
    "habilitado": true,
    "default": true,
    "stockTotal": 450.0,
    "depositoProductos": [...]
  }
]
```

Solo devuelve depósitos habilitados y no eliminados.

---

## 2. Ver stock de un depósito

Usar para mostrar qué productos hay disponibles en el origen y validar cantidades del lado del cliente antes de enviar.

**Request**
```
GET /api/depositos/{depositoId}/stock
Authorization: Bearer <token>
```

**Response `200`**
```json
[
  {
    "productoId": "a1b2c3d4-...",
    "nombre": "Gaseosa 500ml",
    "precio": 1500.00,
    "stock": 120.0,
    "stockMinimo": 10.0,
    "ultActualizacion": "2026-05-12T13:41:40Z"
  }
]
```

> `stock` es la cantidad actual. Si el producto no tiene stock en ese depósito, no aparece en la lista.

---

## 3. Crear transferencia

Mueve uno o más productos del depósito origen al destino en una sola operación atómica.

**Request**
```
POST /api/depositos/transferencias
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "depositoOrigenId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "depositoDestinoId": "7cb96e21-1234-4562-b3fc-9d874f22bcd1",
  "observacion": "Reposición sucursal norte",
  "items": [
    { "productoId": "a1b2c3d4-...", "cantidad": 30 },
    { "productoId": "e5f6a7b8-...", "cantidad": 15 }
  ]
}
```

| Campo | Tipo | Requerido | Notas |
|---|---|---|---|
| `depositoOrigenId` | `uuid` | Sí | Debe ser diferente al destino |
| `depositoDestinoId` | `uuid` | Sí | |
| `observacion` | `string` | No | Texto libre, max 500 chars |
| `items` | `array` | Sí | Al menos 1 ítem |
| `items[].productoId` | `uuid` | Sí | Sin duplicados en la lista |
| `items[].cantidad` | `decimal` | Sí | Mayor a 0 |

**Response `201`**
```json
{
  "id": "f9e8d7c6-...",
  "fecha": "2026-05-12T13:41:40Z",
  "depositoOrigenId": "3fa85f64-...",
  "depositoOrigenNombre": "Depósito Central",
  "depositoDestinoId": "7cb96e21-...",
  "depositoDestinoNombre": "Sucursal Norte",
  "observacion": "Reposición sucursal norte",
  "detalles": [
    { "productoId": "a1b2c3d4-...", "productoNombre": "Gaseosa 500ml", "cantidad": 30 },
    { "productoId": "e5f6a7b8-...", "productoNombre": "Agua Mineral 1L", "cantidad": 15 }
  ]
}
```

El header `Location` de la respuesta apunta a `GET /api/depositos/transferencias/{id}`.

---

## 4. Obtener una transferencia

**Request**
```
GET /api/depositos/transferencias/{id}
Authorization: Bearer <token>
```

**Response `200`** — misma estructura que el `201` de arriba.

---

## 5. Listar transferencias

**Request**
```
GET /api/depositos/transferencias
Authorization: Bearer <token>
```

Query params opcionales:

| Param | Tipo | Ejemplo |
|---|---|---|
| `depositoOrigenId` | `uuid` | `?depositoOrigenId=3fa85f64-...` |
| `depositoDestinoId` | `uuid` | |
| `desde` | `datetime` | `?desde=2026-05-01T00:00:00Z` |
| `hasta` | `datetime` | `?hasta=2026-05-31T23:59:59Z` |
| `pagina` | `int` | `?pagina=1` (default: 1) |
| `porPagina` | `int` | `?porPagina=50` (default: 50) |

**Response `200`**
```json
[
  {
    "id": "f9e8d7c6-...",
    "fecha": "2026-05-12T13:41:40Z",
    "depositoOrigenNombre": "Depósito Central",
    "depositoDestinoNombre": "Sucursal Norte",
    "cantidadProductos": 2,
    "cantidadTotal": 45.0
  }
]
```

> Para ver el detalle de ítems de una transferencia del listado, hacer `GET /api/depositos/transferencias/{id}`.

---

## Errores posibles

| Status | Cuándo |
|---|---|
| `400` | Origen == destino / items vacíos / producto duplicado / cantidad ≤ 0 / producto no maneja stock |
| `404` | Depósito o producto no encontrado |
| `409` | Stock insuficiente en el origen para uno o más productos |

**Ejemplo de error 409**
```json
{
  "error": "Stock insuficiente en 'Depósito Central': 'Gaseosa 500ml' (disponible: 5, solicitado: 30).",
  "status": 409
}
```

Si la operación falla por cualquier motivo (incluyendo stock insuficiente), **ningún producto se mueve** — es totalmente atómica.

---

## Verificar stock antes de enviar (recomendado)

Para evitar el 409, hacer el `GET /stock` del origen antes de mostrar el formulario y deshabilitar cantidades que superen el stock disponible:

```js
const stock = await fetch(`/api/depositos/${origenId}/stock`, { headers })
  .then(r => r.json());

const stockMap = Object.fromEntries(stock.map(p => [p.productoId, p.stock]));

// Al validar cada ítem del form:
if (item.cantidad > (stockMap[item.productoId] ?? 0)) {
  // mostrar error: "Stock insuficiente"
}
```
