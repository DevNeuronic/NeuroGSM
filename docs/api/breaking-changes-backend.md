# Breaking Changes — Backend API

> Cubre los commits `4b0af79` → `f253b28` (21-22 Abr 2026).  
> Todo lo que el frontend **debe actualizar** para seguir funcionando.

---

## 1. Auth — Login Request

### ❌ Antes
```json
POST /api/auth/login
{
  "tenantSlug": "puma",
  "email": "admin@pumashop.com",
  "password": "Admin123!"
}
```

### ✅ Ahora
```json
POST /api/auth/login
{
  "empresaCodigo": "PUMA01",
  "email": "admin@pumashop.com",
  "password": "Admin123!"
}
```

> El concepto de **Tenant** fue eliminado. Ahora la empresa se identifica con `EmpresaCodigo` (ej. `"PUMA01"`).

---

## 2. IDs de Usuario: `Guid` → `short`

Todos los endpoints que reciben o retornan un ID de usuario cambiaron de `Guid` a `short` (entero pequeño).

| Endpoint | Cambio |
|----------|--------|
| `GET /api/usuarios/{id}` | `{id}` ahora es `int`, no GUID |
| `PUT /api/usuarios/{id}` | ídem |
| `PUT /api/usuarios/{id}/password` | ídem |
| `DELETE /api/usuarios/{id}` | ídem |
| `GET /api/auth/me` → `UsuarioInfoDto.Id` | era `Guid`, ahora `short` |
| `TurnoDto.CajeroUsuarioId` | era `Guid`, ahora `short` |

---

## 3. Ventas → Facturas (cambio de modelo completo)

El módulo de ventas fue **completamente reemplazado**. Los endpoints `/api/ventas` ya no existen.

### Endpoints eliminados
```
POST /api/ventas
GET  /api/ventas
GET  /api/ventas/{id}
POST /api/ventas/{id}/anular
```

### Endpoints nuevos

#### Facturas — `/api/facturas`
```
GET    /api/facturas                  → listar facturas
POST   /api/facturas                  → crear factura (estado PENDIENTE)
GET    /api/facturas/{id}             → obtener factura
POST   /api/facturas/{id}/confirmar   → confirmar (deduce stock)
POST   /api/facturas/{id}/anular      → anular factura
```

#### Clientes — `/api/clientes`
```
GET    /api/clientes                  → listar clientes
POST   /api/clientes                  → crear cliente
GET    /api/clientes/{id}             → obtener cliente
PUT    /api/clientes/{id}             → actualizar cliente
DELETE /api/clientes/{id}             → eliminar cliente
```

#### Pagos — `/api/pagos`
```
POST   /api/pagos                     → registrar pago para una factura
DELETE /api/pagos/{id}                → eliminar pago
```

### Nuevo body para crear factura
```json
POST /api/facturas
{
  "clienteId": 1,
  "puntoVentaId": "guid-opcional",
  "tipoComprobanteCodigo": "FA",
  "moneda": "ARS",
  "listaPrecioCodigo": "DEFAULT",
  "mueveStock": true,
  "detalles": [
    {
      "productoId": "guid",
      "cantidad": 2,
      "descuentoPorc": 0,
      "observaciones": null
    }
  ]
}
```

### Nuevo body para registrar pago
```json
POST /api/pagos
{
  "facturaId": "guid",
  "monto": 3600.00,
  "metodoPagoId": "guid",
  "medio": "Efectivo",
  "referencia": null
}
```

---

## 4. Stock — Nuevo módulo `/api/depositos`

Se agregó un módulo completo de depósitos y stock.

```
GET    /api/depositos                      → listar depósitos
POST   /api/depositos                      → crear depósito
GET    /api/depositos/{id}                 → obtener depósito
PUT    /api/depositos/{id}                 → actualizar depósito
DELETE /api/depositos/{id}                 → eliminar depósito
GET    /api/depositos/{id}/stock           → stock de productos en el depósito
GET    /api/depositos/{id}/stock/{prodId}  → stock de un producto específico
```

---

## 5. `TurnoDto` — campo eliminado

El campo `CantidadVentas` fue eliminado del DTO de turno.

```diff
- public int CantidadVentas { get; set; }
```

Si el frontend usaba este campo para mostrar algo, debe calcularlo por otro medio o eliminarlo.

---

## 6. `UsuarioDto` — campo eliminado

```diff
- public DateTime CreadoEn { get; set; }
```

---

## 7. Resumen de tipos de datos cambiados

| Campo / Contexto | Antes | Ahora |
|------------------|-------|-------|
| `LoginRequest.TenantSlug` | `string` | ❌ eliminado, reemplazado por `EmpresaCodigo` |
| `UsuarioInfoDto.Id` | `Guid` | `short` |
| `UsuarioDto.Id` | `Guid` | `short` |
| `UsuarioDto.CreadoEn` | `DateTime` | ❌ eliminado |
| `TurnoDto.CajeroUsuarioId` | `Guid` | `short` |
| `TurnoDto.CantidadVentas` | `int` | ❌ eliminado |
| Rutas `usuarios/{id}` | `:guid` | `:int` |
| `VentaDto` / `VentaService` | ✅ existía | ❌ eliminado → usar `FacturaDto` |
| `CrearVentaRequest` | ✅ existía | ❌ eliminado → usar `CrearFacturaRequest` |
