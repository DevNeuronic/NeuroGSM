# API PumaShop POS — Guía completa de venta

> **Base URL:** `http(s)://<host>/api`  
> **Content-Type:** `application/json`  
> **Autenticación:** `Authorization: Bearer <token>`

## Índice

1. [Autenticación](#1-autenticación)
2. [Errores](#2-errores)
3. [Pre-requisitos de venta](#3-pre-requisitos-de-venta)
4. [Clientes](#4-clientes)
5. [Productos](#5-productos)
6. [Métodos de pago](#6-métodos-de-pago)
7. [Turnos](#7-turnos)
8. [Facturas](#8-facturas)
9. [Pagos](#9-pagos)
10. [Flujo completo de una venta](#10-flujo-completo-de-una-venta)

---

---

## 1. Autenticación

Antes de usar cualquier endpoint, obtener un JWT:

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "cajero@empresa.com",
  "password": "miPassword123",
  "tenantSlug": "empresa-demo"
}
```

**Response 200:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "d2fbc91e-4a3b-4c71-8a2d-abc123",
  "expiresIn": 3600
}
```

Usar el `accessToken` en **todas** las requests siguientes:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## 2. Errores

| Código | Cuándo ocurre |
|--------|---------------|
| `400` | Validación fallida — revisar `errors` |
| `401` | Token ausente, inválido o expirado |
| `403` | El rol del usuario no tiene permiso |
| `404` | El recurso no existe |
| `409` | Conflicto de estado (ej: confirmar factura ya confirmada) |

**Ejemplo de respuesta 400:**
```json
{
  "errors": {
    "Nombre": ["El nombre es obligatorio."],
    "CategoriaCodigo": ["CategoriaCodigo debe ser RI, M, EX o CF."]
  }
}
```

---

---

## 3. Pre-requisitos de venta

Antes de poder realizar una venta, el cajero necesita:

| # | Qué | Cómo verificar |
|---|-----|----------------|
| 1 | Tener un **turno activo** | `GET /api/turnos/activo` → debe devolver 200 con un `TurnoDto` |
| 2 | Conocer el **cliente** | `GET /api/clientes/por-documento/{doc}` o crear uno nuevo |
| 3 | Tener los **productos** con ID y precio | `GET /api/productos` o `GET /api/productos/barcode/{codigo}` |
| 4 | (opcional) Conocer los **métodos de pago** configurados | `GET /api/metodos-pago` |

> Si el cajero no tiene turno abierto, debe abrirlo primero con `POST /api/turnos/abrir`. Sin turno activo la operación puede ser rechazada por el backend.

---

## 4. Clientes

### 3.1 `GET /api/clientes` — Listar

**Quién puede:** todos los roles

**Query params opcionales:**

| Param | Tipo | Default | Descripción |
|-------|------|---------|-------------|
| `pagina` | number | `1` | Número de página |
| `porPagina` | number | `20` | Registros por página |

**Request:**
```http
GET /api/clientes?pagina=1&porPagina=5
Authorization: Bearer <token>
```

**Response 200:**
```json
[
  {
    "id": 1,
    "codigoExterno": null,
    "tipoSujeto": "F",
    "nombre": "Juan",
    "apellido": "Pérez",
    "razonSocial": null,
    "nombreFantasia": null,
    "telefono": "2615551234",
    "email": "juan@email.com",
    "direccion": "Av. San Martín 123",
    "localidad": "Mendoza",
    "codigoPostal": 5500,
    "provincia": "Mendoza",
    "jurisdiccionId": null,
    "paisId": null,
    "categoriaCodigo": "CF",
    "tipoDocumentoCodigo": "DNI",
    "documento": "30123456",
    "habilitado": true,
    "sitAnteIVA": null,
    "agenteRetSN": false
  },
  {
    "id": 2,
    "codigoExterno": "CLI-002",
    "tipoSujeto": "J",
    "nombre": "Empresa",
    "apellido": null,
    "razonSocial": "Empresa SRL",
    "nombreFantasia": "Empresa",
    "telefono": "2614449876",
    "email": "info@empresa.com",
    "direccion": "Belgrano 456",
    "localidad": "Godoy Cruz",
    "codigoPostal": 5501,
    "provincia": "Mendoza",
    "jurisdiccionId": null,
    "paisId": null,
    "categoriaCodigo": "RI",
    "tipoDocumentoCodigo": "CUIT",
    "documento": "30712345678",
    "habilitado": true,
    "sitAnteIVA": 1,
    "agenteRetSN": false
  }
]
```

> **Paginación:** si el array devuelve menos registros que `porPagina`, es la última página. No hay wrapper `{ data, total }`.

---

### 3.2 `GET /api/clientes/{id}` — Obtener por ID

**Quién puede:** todos los roles

**Path params:** `id` — número entero

**Request:**
```http
GET /api/clientes/1
Authorization: Bearer <token>
```

**Response 200:**
```json
{
  "id": 1,
  "codigoExterno": null,
  "tipoSujeto": "F",
  "nombre": "Juan",
  "apellido": "Pérez",
  "razonSocial": null,
  "nombreFantasia": null,
  "telefono": "2615551234",
  "email": "juan@email.com",
  "direccion": "Av. San Martín 123",
  "localidad": "Mendoza",
  "codigoPostal": 5500,
  "provincia": "Mendoza",
  "jurisdiccionId": null,
  "paisId": null,
  "categoriaCodigo": "CF",
  "tipoDocumentoCodigo": "DNI",
  "documento": "30123456",
  "habilitado": true,
  "sitAnteIVA": null,
  "agenteRetSN": false
}
```

**Response 404:**
```json
{ "detail": "No se encontró el cliente con id 999." }
```

---

### 3.3 `GET /api/clientes/por-documento/{documento}` — Buscar por DNI/CUIT

**Quién puede:** todos los roles

**Path params:** `documento` — string

**Request:**
```http
GET /api/clientes/por-documento/30123456
Authorization: Bearer <token>
```

**Response 200:** mismo objeto que `GET /api/clientes/{id}`

**Response 404:**
```json
{}
```

> Útil para verificar si un cliente ya existe antes de crearlo.

---

### 3.4 `POST /api/clientes` — Crear

**Quién puede:** `Admin`, `Cajero`

**Request:**
```http
POST /api/clientes
Authorization: Bearer <token>
Content-Type: application/json

{
  "tipoSujeto": "F",
  "nombre": "María",
  "apellido": "González",
  "razonSocial": null,
  "nombreFantasia": null,
  "telefono": "2615559876",
  "email": "maria@email.com",
  "direccion": "Chile 789",
  "localidad": "Mendoza",
  "codigoPostal": 5500,
  "provincia": "Mendoza",
  "jurisdiccionId": null,
  "paisId": null,
  "pais": null,
  "categoriaCodigo": "CF",
  "tipoDocumentoCodigo": "DNI",
  "documento": "27654321",
  "agenteRetSN": false,
  "sitAnteIVA": null,
  "codigoExterno": null
}
```

**Campos requeridos y validaciones:**

| Campo | Requerido | Regla |
|-------|-----------|-------|
| `nombre` | ✅ | máx. 200 caracteres |
| `categoriaCodigo` | ✅ | `"CF"` / `"RI"` / `"M"` / `"EX"` |
| `email` | ❌ | formato válido si se envía |
| `telefono` | ❌ | máx. 20 caracteres |
| los demás | ❌ | opcionales |

**`categoriaCodigo` — valores aceptados:**
- `"CF"` → Consumidor Final _(default para personas físicas)_
- `"RI"` → Responsable Inscripto
- `"M"` → Monotributista
- `"EX"` → Exento

**Response 201:**
```json
{
  "id": 3,
  "codigoExterno": null,
  "tipoSujeto": "F",
  "nombre": "María",
  "apellido": "González",
  "razonSocial": null,
  "nombreFantasia": null,
  "telefono": "2615559876",
  "email": "maria@email.com",
  "direccion": "Chile 789",
  "localidad": "Mendoza",
  "codigoPostal": 5500,
  "provincia": "Mendoza",
  "jurisdiccionId": null,
  "paisId": null,
  "categoriaCodigo": "CF",
  "tipoDocumentoCodigo": "DNI",
  "documento": "27654321",
  "habilitado": true,
  "sitAnteIVA": null,
  "agenteRetSN": false
}
```

También viene el header:
```
Location: /api/clientes/3
```

**Response 400 (ejemplo):**
```json
{
  "errors": {
    "CategoriaCodigo": ["CategoriaCodigo debe ser RI, M, EX o CF."],
    "Nombre": ["El nombre es obligatorio."]
  }
}
```

---

### 3.5 `PUT /api/clientes/{id}` — Actualizar

**Quién puede:** `Admin`

**Request:**
```http
PUT /api/clientes/3
Authorization: Bearer <token>
Content-Type: application/json

{
  "tipoSujeto": "F",
  "nombre": "María",
  "apellido": "González Actualizada",
  "razonSocial": null,
  "nombreFantasia": null,
  "telefono": "2615550001",
  "email": "maria.nueva@email.com",
  "direccion": "Chile 789",
  "localidad": "Mendoza",
  "codigoPostal": 5500,
  "provincia": "Mendoza",
  "jurisdiccionId": null,
  "paisId": null,
  "pais": null,
  "categoriaCodigo": "CF",
  "tipoDocumentoCodigo": "DNI",
  "documento": "27654321",
  "agenteRetSN": false,
  "sitAnteIVA": null,
  "codigoExterno": null
}
```

**Response 200:** mismo objeto `ClienteDto` con los datos actualizados

**Response 404:** cliente no encontrado

---

### 3.6 `DELETE /api/clientes/{id}` — Eliminar

**Quién puede:** `Admin`

```http
DELETE /api/clientes/3
Authorization: Bearer <token>
```

**Response 204:** sin body

---

---

## 5. Productos

### 5.1 `GET /api/productos` — Listar / buscar productos

**Quién puede:** todos los roles

**Query params opcionales:**

| Param | Tipo | Descripción |
|-------|------|-------------|
| `search` | string | Busca por nombre o SKU |
| `categoriaId` | UUID | Filtra por categoría |
| `activo` | boolean | `true` solo activos (recomendado en venta) |
| `pagina` | number | Default `1` |
| `porPagina` | number | Default `20` |

**Request:**
```http
GET /api/productos?search=aceite&activo=true&porPagina=10
Authorization: Bearer <token>
```

**Response 200:**
```json
[
  {
    "id": "11111111-2222-3333-4444-555555555555",
    "sku": "ACE-001",
    "codigoBarras": "7790001234567",
    "nombre": "Aceite 1L",
    "descripcion": "Aceite de girasol 1 litro",
    "imagenUrl": "https://cdn.ejemplo.com/aceite-1l.jpg",
    "categoriaId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
    "categoriaNombre": "Almacén",
    "precio": 1500.00,
    "alicuotaIVA": 21.0,
    "activo": true
  }
]
```

> El `precio` ya incluye IVA o es base según la configuración. El campo `alicuotaIVA` es el porcentaje (ej: `21.0` = 21%).

---

### 5.2 `GET /api/productos/barcode/{codigoBarras}` — Buscar por código de barras

**Quién puede:** todos los roles

**Uso típico:** integración con lector de barras en caja

**Request:**
```http
GET /api/productos/barcode/7790001234567
Authorization: Bearer <token>
```

**Response 200:** un único `ProductoDto` (mismo schema que el listado)

**Response 404:** producto no encontrado

---

### 5.3 `GET /api/productos/{id}` — Obtener por ID

**Request:**
```http
GET /api/productos/11111111-2222-3333-4444-555555555555
Authorization: Bearer <token>
```

**Response 200:** un único `ProductoDto`

---

## 6. Métodos de pago

### `GET /api/metodos-pago` — Listar métodos activos

**Quién puede:** todos los roles

**Cuándo usarlo:** al mostrar las opciones de pago en el checkout (para obtener el `id` a usar en `POST /api/pagos`)

**Request:**
```http
GET /api/metodos-pago
Authorization: Bearer <token>
```

**Response 200:**
```json
[
  {
    "id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
    "nombre": "Tarjeta de débito",
    "activo": true
  },
  {
    "id": "ffffffff-eeee-dddd-cccc-bbbbbbbbbbbb",
    "nombre": "Mercado Pago QR",
    "activo": true
  }
]
```

> Usar el `id` del método elegido en el campo `metodoPagoId` de `POST /api/pagos`. Si el pago es en efectivo, `metodoPagoId` puede ser `null` y `medio` = `"EFECTIVO"`.

---

## 7. Turnos

El cajero debe tener un **turno abierto** para operar. El turno registra quién trabajó, en qué terminal, y con cuánto dinero.

### 7.1 `GET /api/turnos/activo` — Verificar turno activo

**Request:**
```http
GET /api/turnos/activo
Authorization: Bearer <token>
```

**Response 200** (tiene turno):
```json
{
  "id": "cccccccc-dddd-eeee-ffff-000000000000",
  "terminalId": "12345678-1234-1234-1234-123456789012",
  "terminalNumero": 1,
  "cajeroUsuarioId": 5,
  "cajeroNombre": "Diego Cajero",
  "nombreTurno": "Turno Mañana",
  "horaInicio": "2025-04-22T08:00:00Z",
  "horaFin": null,
  "activo": true,
  "montoInicial": 5000.00,
  "montoFinal": null
}
```

**Response 204:** no tiene turno activo → debe abrir uno

---

### 7.2 `POST /api/turnos/abrir` — Abrir turno

**Quién puede:** `Admin`, `Cajero`

**Request:**
```http
POST /api/turnos/abrir
Authorization: Bearer <token>
Content-Type: application/json

{
  "terminalId": "12345678-1234-1234-1234-123456789012",
  "nombreTurno": "Turno Mañana",
  "montoInicial": 5000.00
}
```

**Response 201:** `TurnoDto` (el mismo schema del GET)

**Response 409:** ya tiene un turno abierto

> El `terminalId` se obtiene de `GET /api/terminales`.

---

### 7.3 `GET /api/terminales` — Listar terminales disponibles

```http
GET /api/terminales
Authorization: Bearer <token>
```

**Response 200:**
```json
[
  {
    "id": "12345678-1234-1234-1234-123456789012",
    "numero": 1,
    "sucursalId": "aabbccdd-eeff-0011-2233-445566778899",
    "sucursalNombre": "Sucursal Centro",
    "activo": true
  }
]
```

---

## 8. Facturas

### Estados posibles

```
PENDIENTE  → (confirmar)  →  CONFIRMADA  → (anular)  →  ANULADA
```

- Se crea siempre en `PENDIENTE`.
- Al **confirmar**: descuenta stock, actualiza cuenta corriente del cliente.
- Al **anular**: revierte el stock (solo desde `CONFIRMADA`).

---

### 4.1 `GET /api/facturas` — Listar

**Quién puede:** todos los roles

**Query params opcionales:**

| Param | Tipo | Descripción |
|-------|------|-------------|
| `clienteId` | number | Filtra por cliente |
| `estado` | string | `PENDIENTE` / `CONFIRMADA` / `ANULADA` |
| `desde` | string ISO 8601 | Desde fecha (ej: `2025-01-01T00:00:00`) |
| `hasta` | string ISO 8601 | Hasta fecha (ej: `2025-12-31T23:59:59`) |
| `pagina` | number | Default `1` |
| `porPagina` | number | Default `20` |

**Request:**
```http
GET /api/facturas?clienteId=1&estado=PENDIENTE&pagina=1
Authorization: Bearer <token>
```

**Response 200:**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "fecha": "2025-04-22T18:30:00Z",
    "clienteId": 1,
    "moneda": "ARS",
    "monedaCotizacion": 1.0,
    "totalMonedaDefault": 3630.00,
    "listaPrecioCodigo": "DEFAULT",
    "tipoComprobanteCodigo": "B",
    "numero": null,
    "estado": "PENDIENTE",
    "estadoPago": null,
    "estadoFecha": null,
    "mueveStock": true,
    "ultimaLinea": 1,
    "secUserId": 5,
    "secUserNombre": "Diego Cajero",
    "loteId": null,
    "puntoVentaId": null,
    "detalles": [],
    "pagos": []
  }
]
```

> En el listado los `detalles` y `pagos` pueden venir vacíos. Usar `GET /api/facturas/{id}` para el objeto completo.

---

### 4.2 `GET /api/facturas/{id}` — Obtener por ID (con detalles y pagos)

**Quién puede:** todos los roles

**Path params:** `id` — UUID

**Request:**
```http
GET /api/facturas/550e8400-e29b-41d4-a716-446655440000
Authorization: Bearer <token>
```

**Response 200:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "fecha": "2025-04-22T18:30:00Z",
  "clienteId": 1,
  "moneda": "ARS",
  "monedaCotizacion": 1.0,
  "totalMonedaDefault": 3630.00,
  "listaPrecioCodigo": "DEFAULT",
  "tipoComprobanteCodigo": "B",
  "numero": null,
  "estado": "PENDIENTE",
  "estadoPago": null,
  "estadoFecha": null,
  "mueveStock": true,
  "ultimaLinea": 2,
  "secUserId": 5,
  "secUserNombre": "Diego Cajero",
  "loteId": null,
  "puntoVentaId": null,
  "detalles": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "linea": 1,
      "productoId": "11111111-2222-3333-4444-555555555555",
      "nombreProducto": "Aceite 1L",
      "cantidad": 2,
      "precio": 1500.00,
      "alicuotaIVA": 21.0,
      "descuentoPorc": 0,
      "importe": 3000.00,
      "total": 3630.00,
      "observaciones": null
    }
  ],
  "pagos": [
    {
      "id": "f0a1b2c3-d4e5-f678-9012-3456789abcde",
      "fecha": "2025-04-22T18:35:00Z",
      "clienteId": 1,
      "facturaId": "550e8400-e29b-41d4-a716-446655440000",
      "monto": 3630.00,
      "metodoPagoId": null,
      "medio": "EFECTIVO",
      "referencia": null
    }
  ]
}
```

---

### 4.3 `POST /api/facturas` — Crear factura

**Quién puede:** `Admin`, `Cajero`

**Request:**
```http
POST /api/facturas
Authorization: Bearer <token>
Content-Type: application/json

{
  "clienteId": 1,
  "puntoVentaId": null,
  "tipoComprobanteCodigo": "B",
  "moneda": "ARS",
  "listaPrecioCodigo": "DEFAULT",
  "mueveStock": true,
  "loteId": null,
  "detalles": [
    {
      "productoId": "11111111-2222-3333-4444-555555555555",
      "cantidad": 2,
      "descuentoPorc": 0,
      "observaciones": null
    },
    {
      "productoId": "22222222-3333-4444-5555-666666666666",
      "cantidad": 1,
      "descuentoPorc": 10,
      "observaciones": "Descuento especial"
    }
  ]
}
```

**Validaciones:**

| Campo | Requerido | Regla |
|-------|-----------|-------|
| `clienteId` | ✅ | mayor a 0 |
| `tipoComprobanteCodigo` | ✅ | no vacío (ej: `"B"`, `"A"`, `"X"`) |
| `moneda` | ✅ | no vacío (usar `"ARS"`) |
| `listaPrecioCodigo` | ✅ | no vacío (usar `"DEFAULT"`) |
| `detalles` | ✅ | al menos 1 ítem |
| `detalles[].productoId` | ✅ | UUID válido |
| `detalles[].cantidad` | ✅ | mayor a 0 |
| `detalles[].descuentoPorc` | ❌ | entre 0 y 100 (default `0`) |
| `detalles[].observaciones` | ❌ | máx. 100 caracteres |

**Response 201:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "fecha": "2025-04-22T18:30:00Z",
  "clienteId": 1,
  "moneda": "ARS",
  "monedaCotizacion": 1.0,
  "totalMonedaDefault": 5082.00,
  "listaPrecioCodigo": "DEFAULT",
  "tipoComprobanteCodigo": "B",
  "numero": null,
  "estado": "PENDIENTE",
  "estadoPago": null,
  "estadoFecha": null,
  "mueveStock": true,
  "ultimaLinea": 2,
  "secUserId": 5,
  "secUserNombre": "Diego Cajero",
  "loteId": null,
  "puntoVentaId": null,
  "detalles": [
    {
      "id": "a1b2c3d4-0000-0000-0000-111111111111",
      "linea": 1,
      "productoId": "11111111-2222-3333-4444-555555555555",
      "nombreProducto": "Aceite 1L",
      "cantidad": 2,
      "precio": 1500.00,
      "alicuotaIVA": 21.0,
      "descuentoPorc": 0,
      "importe": 3000.00,
      "total": 3630.00,
      "observaciones": null
    },
    {
      "id": "b2c3d4e5-0000-0000-0000-222222222222",
      "linea": 2,
      "productoId": "22222222-3333-4444-5555-666666666666",
      "nombreProducto": "Azúcar 1kg",
      "cantidad": 1,
      "precio": 1800.00,
      "alicuotaIVA": 21.0,
      "descuentoPorc": 10,
      "importe": 1620.00,
      "total": 1960.20,
      "observaciones": "Descuento especial"
    }
  ],
  "pagos": []
}
```

Header:
```
Location: /api/facturas/550e8400-e29b-41d4-a716-446655440000
```

---

### 4.4 `POST /api/facturas/{id}/confirmar` — Confirmar

**Quién puede:** `Admin`, `Cajero`

**Cuándo:** cuando la factura está en `PENDIENTE`

**Request:**
```http
POST /api/facturas/550e8400-e29b-41d4-a716-446655440000/confirmar
Authorization: Bearer <token>
```

> No lleva body.

**Response 200:** el mismo objeto `FacturaDto` con `"estado": "CONFIRMADA"`

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "estado": "CONFIRMADA",
  "estadoFecha": "2025-04-22T18:45:00Z",
  "numero": 1042,
  ...
}
```

**Response 409** (si ya estaba confirmada):
```json
{ "detail": "La factura ya fue confirmada." }
```

---

### 4.5 `POST /api/facturas/{id}/anular` — Anular

**Quién puede:** `Admin`

**Cuándo:** cuando la factura está en `CONFIRMADA`

**Request:**
```http
POST /api/facturas/550e8400-e29b-41d4-a716-446655440000/anular
Authorization: Bearer <token>
```

> No lleva body.

**Response 200:** el mismo objeto `FacturaDto` con `"estado": "ANULADA"`

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "estado": "ANULADA",
  "estadoFecha": "2025-04-22T19:00:00Z",
  ...
}
```

**Response 409** (si no está confirmada):
```json
{ "detail": "Solo se pueden anular facturas confirmadas." }
```

---

---

## 9. Pagos

### 5.1 `GET /api/pagos?facturaId={uuid}` — Listar pagos de una factura

**Quién puede:** todos los roles

**Request:**
```http
GET /api/pagos?facturaId=550e8400-e29b-41d4-a716-446655440000
Authorization: Bearer <token>
```

**Response 200:**
```json
[
  {
    "id": "f0a1b2c3-d4e5-f678-9012-3456789abcde",
    "fecha": "2025-04-22T18:35:00Z",
    "clienteId": 1,
    "facturaId": "550e8400-e29b-41d4-a716-446655440000",
    "monto": 2000.00,
    "metodoPagoId": null,
    "medio": "EFECTIVO",
    "referencia": null
  },
  {
    "id": "e1f2a3b4-c5d6-e789-0123-456789abcdef",
    "fecha": "2025-04-22T18:36:00Z",
    "clienteId": 1,
    "facturaId": "550e8400-e29b-41d4-a716-446655440000",
    "monto": 1630.00,
    "metodoPagoId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
    "medio": "TARJETA",
    "referencia": "TRX-98765"
  }
]
```

---

### 5.2 `POST /api/pagos` — Registrar pago

**Quién puede:** `Admin`, `Cajero`

**Request:**
```http
POST /api/pagos
Authorization: Bearer <token>
Content-Type: application/json

{
  "facturaId": "550e8400-e29b-41d4-a716-446655440000",
  "monto": 3630.00,
  "metodoPagoId": null,
  "medio": "EFECTIVO",
  "referencia": null
}
```

**Validaciones:**

| Campo | Requerido | Regla |
|-------|-----------|-------|
| `facturaId` | ✅ | UUID válido |
| `monto` | ✅ | mayor a 0 |
| `medio` | ✅ | no vacío, máx. 50 caracteres |
| `metodoPagoId` | ❌ | UUID del método de pago (o `null`) |
| `referencia` | ❌ | string libre (número de transacción, etc.) |

**Valores típicos de `medio`:**
- `"EFECTIVO"`
- `"TARJETA"`
- `"QR"`
- `"TRANSFERENCIA"`
- `"CUENTA_CORRIENTE"`

**Response 200:**
```json
{
  "id": "f0a1b2c3-d4e5-f678-9012-3456789abcde",
  "fecha": "2025-04-22T18:35:00Z",
  "clienteId": 1,
  "facturaId": "550e8400-e29b-41d4-a716-446655440000",
  "monto": 3630.00,
  "metodoPagoId": null,
  "medio": "EFECTIVO",
  "referencia": null
}
```

---

### 5.3 `DELETE /api/pagos/{id}` — Eliminar pago

**Quién puede:** `Admin`

```http
DELETE /api/pagos/f0a1b2c3-d4e5-f678-9012-3456789abcde
Authorization: Bearer <token>
```

**Response 204:** sin body

---

---

## 10. Flujo completo de una venta

```
── Al iniciar el turno (una sola vez por jornada) ──────────────────────────

Pre A — Obtener terminal disponible
  GET  /api/terminales
    ← [{ id: "12345678-...", numero: 1, ... }]

Pre B — Verificar si ya hay turno activo
  GET  /api/turnos/activo
    → 204 = sin turno → abrir
    → 200 = ya tiene turno → continuar

Pre C — Abrir turno (si no había)
  POST /api/turnos/abrir  { terminalId: "12345678-...", nombreTurno: "Mañana", montoInicial: 5000 }
    ← TurnoDto con id: "cccccccc-..."

Pre D — Cargar métodos de pago en el frontend (una sola vez)
  GET  /api/metodos-pago
    ← [{ id: "aaaaaaaa-...", nombre: "Tarjeta débito" }, ...]

── Por cada venta ───────────────────────────────────────────────────────────

Step 1 — Buscar producto (por nombre/SKU o escaneando barras)
  GET  /api/productos?search=aceite&activo=true     (búsqueda)
  GET  /api/productos/barcode/7790001234567         (scanner)
    ← ProductoDto con id y precio → agregar al carrito

Step 2 — Buscar o crear cliente
  GET  /api/clientes/por-documento/30123456
    → 404 = no existe → crear
  POST /api/clientes  { nombre, categoriaCodigo: "CF", documento, ... }
    ← ClienteDto con id: 1

Step 3 — Crear factura (estado PENDIENTE)
  POST /api/facturas  { clienteId: 1, tipoComprobanteCodigo: "B",
                        moneda: "ARS", listaPrecioCodigo: "DEFAULT",
                        detalles: [{ productoId, cantidad, descuentoPorc }] }
    ← FacturaDto con id: "550e8400-..."  total: 3630

Step 4 — Confirmar factura (descuenta stock)
  POST /api/facturas/550e8400-.../confirmar
    ← FacturaDto con estado: "CONFIRMADA"  numero: 1042

Step 5 — Registrar pago(s)
  POST /api/pagos  { facturaId: "550e8400-...", monto: 3630,
                     medio: "EFECTIVO", metodoPagoId: null }
    ← PagoDto
  (Si pago mixto, repetir con otro monto y medio)
```

---

## 7. Tipos de datos — Referencia rápida

| Campo | Tipo JS/TS | Ejemplo |
|-------|-----------|---------|
| ID cliente | `number` | `1` |
| ID factura / pago / producto | `string` (UUID) | `"550e8400-e29b-41d4-..."` |
| Montos | `number` (decimal) | `3630.00` |
| Fechas | `string` ISO 8601 UTC | `"2025-04-22T18:30:00Z"` |
| Estado factura | `string` enum | `"PENDIENTE"` / `"CONFIRMADA"` / `"ANULADA"` |

```typescript
// Parsear fecha
const fecha = new Date(factura.fecha)  // o dayjs(factura.fecha)

// Formatear monto
const monto = new Intl.NumberFormat('es-AR', { style: 'currency', currency: 'ARS' }).format(3630)
// → "$\u00a03.630,00"
```
