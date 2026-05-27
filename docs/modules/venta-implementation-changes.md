# Cambios en endpoints — Implementación módulo Venta

**Fecha:** 2026-04-24  
**Commit:** `cdec615`

Los cambios son de comportamiento en la capa de servicio. Los contratos HTTP (rutas, métodos, body) no cambiaron.

---

## `POST /api/facturas` — Crear factura

**Cambio:** La validación de situación IVA ahora se ejecuta al crear, no solo al confirmar.

**Reglas aplicadas según `TipoComprobanteCodigo`:**

| Tipo | Empresa (`SitAnteIVA`) | Cliente (`SitAnteIVA`) | Resultado |
|------|----------------------|----------------------|-----------|
| `A`  | `RI` | `RI` | ✅ OK |
| `A`  | cualquier otro | cualquier otro | ❌ 409 Conflict |
| `B`  | `RI` | `M`, `EX` o `CF` | ✅ OK |
| `B`  | cualquier otro | cualquier otro | ❌ 409 Conflict |
| `C`  | `M` o `EX` | cualquier | ✅ OK |
| `C`  | cualquier otro | cualquier | ❌ 409 Conflict |
| Otros (`X`, `NC`, `ND`, …) | cualquier | cualquier | ✅ OK |
| `null` | — | — | ✅ OK (sin validación) |

---

## `POST /api/facturas/{id}/confirmar` — Confirmar factura

**Cambios:**

1. **Validación IVA** — igual que en Crear, aplica las reglas de situación IVA antes de confirmar.

2. **Numeración** — ahora usa `PuntoVentaTipoComprobante` en lugar de `MAX(Numero) + 1`:
   - Se obtiene un advisory lock por `(sucursalId, tipoCodigo)` para evitar numeración duplicada concurrente.
   - Si no existe el registro para esa combinación, se crea con `UltNroUtilizado = 1`.
   - El número asignado a la factura es `UltNroUtilizado` incrementado.
   - Solo numera si la factura tiene `PuntoVentaId` **y** `TipoComprobanteCodigo`.

3. **Cuenta corriente** — al confirmar, se registra automáticamente un movimiento en `CuentaCorriente`:
   - `Debe = TotalMonedaDefault`
   - `Saldo = TotalMonedaDefault`

---

## `POST /api/facturas/{id}/anular` — Anular factura

**Cambio:** Al anular, se registra automáticamente el movimiento inverso en `CuentaCorriente`:
- `Haber = TotalMonedaDefault`
- `Saldo = -TotalMonedaDefault`

---

## `POST /api/pagos` — Registrar pago

**Cambios:**

1. **Validación de monto** — nuevo control: el monto no puede superar el saldo adeudado.

   ```
   saldo_adeudado = factura.TotalMonedaDefault - SUM(pagos existentes)
   ```

   Si `request.Monto > saldo_adeudado` → `400 Bad Request`.

2. **Actualización de `EstadoPago`** — después de guardar el pago, la factura se actualiza automáticamente:

   | Condición | `EstadoPago` resultante |
   |-----------|------------------------|
   | `SUM(pagos) >= TotalMonedaDefault` | `PAGADO` |
   | `SUM(pagos) > 0` | `PARCIAL` |

---

## `DELETE /api/pagos/{id}` — Eliminar pago

**Cambio:** Al eliminar, `EstadoPago` de la factura se recalcula:

| Condición | `EstadoPago` resultante |
|-----------|------------------------|
| Sin pagos restantes | `PENDIENTE` |
| `SUM(pagos) >= TotalMonedaDefault` | `PAGADO` |
| `SUM(pagos) > 0` | `PARCIAL` |

---

## `POST /api/clientes` y `PUT /api/clientes/{id}` — Crear / actualizar cliente

**Cambio:** El campo `SitAnteIVA` pasó de `short` a `string`. Valores válidos: `"RI"`, `"M"`, `"EX"`, `"CF"`. Cualquier otro valor devuelve `400 Bad Request`.

Este campo es el que controla la validación IVA al crear y confirmar facturas.

**Antes:**
```json
{ "sitAnteIVA": 1 }
```

**Después:**
```json
{ "sitAnteIVA": "RI" }
```

---

## Nuevas entidades creadas (sin endpoints propios aún)

| Entidad | Tabla | Descripción |
|---------|-------|-------------|
| `CuentaCorriente` | `CuentaCorriente` | Asientos de debe/haber por cliente, generados automáticamente al confirmar/anular facturas |
| `ListaPrecio` | `ListaPrecio` | Listas de precios por empresa. Seed inicial: `DEFAULT` |
| `ListaPrecioProducto` | `ListaPrecioProducto` | Precios específicos de cada producto en cada lista |
| `PuntoVentaTipoComprobante` | `PuntoVentaTipoComprobante` | Contador de numeración correlativa por sucursal y tipo de comprobante |
