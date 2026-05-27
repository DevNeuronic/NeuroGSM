# Módulo Caja — Guía para el Frontend

> **Estado:** implementado en `staging`. Migración aplicada automáticamente al iniciar el servidor.
> Base URL: `http://localhost:5006` (dev) · Auth: JWT Bearer en header `Authorization`.

---

## Qué cambió respecto a la versión anterior

| Antes | Ahora |
|---|---|
| `GET/POST/PUT /api/terminales` | **eliminado** → usar `GET/POST/PUT /api/cajas` |
| `GET/POST /api/turnos` | **eliminado** → usar `GET/POST /api/caja-turnos` |
| `Turno.Activo` (bool) | `CajaTurno.Estado` (`"ABIERTA"` · `"CERRADA"` · `"AUDITADA"`) |
| `Turno.MontoInicial/MontoFinal` (global) | apertura y cierre **por medio de pago** |
| `POST /api/pagos` no validaba caja | ahora devuelve **409** si no hay turno abierto del usuario |
| anulación de factura no tocaba caja | ahora registra **EGRESO automático** en el turno |

---

## Flujo operativo completo

```
[Admin] Configurar caja
   └─ POST /api/cajas
   └─ POST /api/cajas/{id}/usuarios        ← asignar cajero
   └─ PUT  /api/cajas/{id}/metodos-pago    ← configurar medios

[Cajero] Apertura de turno
   └─ POST /api/caja-turnos/abrir

[Cajero] Operar (ventas, ingresos/egresos manuales)
   └─ POST /api/facturas + POST /api/pagos  ← crea INGRESO automático
   └─ POST /api/caja-turnos/{id}/movimientos ← ingreso/egreso manual
   └─ GET  /api/caja-turnos/{id}/saldo-actual ← saldo en tiempo real

[Cajero] Cierre
   └─ GET  /api/caja-turnos/{id}/resumen    ← ver saldo sistema antes de declarar
   └─ POST /api/caja-turnos/{id}/cerrar     ← con arqueo por medio de pago

[Admin] Auditoría
   └─ POST /api/caja-turnos/{id}/auditar
   └─ GET  /api/caja-turnos/{id}/resumen.pdf
```

---

## 1. Gestión de cajas — `/api/cajas`

### `GET /api/cajas`

Lista las cajas de la empresa.

**Query params:** `sucursalId` (Guid, opcional)

**Respuesta 200:**
```json
[
  {
    "id": "...",
    "numero": 1,
    "nombre": "Caja Principal",
    "sucursalId": "...",
    "sucursalNombre": "Casa Central",
    "fondoFijo": 5000.00,
    "activo": true
  }
]
```

---

### `POST /api/cajas` · rol: Admin

```json
{
  "numero": 1,
  "nombre": "Caja Principal",
  "sucursalId": "...",
  "fondoFijo": 5000.00
}
```

Devuelve `201` con `CajaDto`.

---

### `PUT /api/cajas/{id}` · rol: Admin

```json
{
  "numero": 1,
  "nombre": "Caja Principal",
  "fondoFijo": 5000.00,
  "activo": true
}
```

---

### `GET /api/cajas/{id}/usuarios` · rol: Admin

```json
[
  {
    "id": "...",
    "cajaId": "...",
    "secUserId": 2,
    "nombreCompleto": "Juan Pérez",
    "email": "cajero@pumashop.com",
    "activo": true
  }
]
```

---

### `POST /api/cajas/{id}/usuarios` · rol: Admin

Asigna un usuario como operador autorizado de la caja.

```json
{ "secUserId": 2 }
```

> El `secUserId` se obtiene de `GET /api/usuarios`. Esta asignación es **independiente** de quién abre el turno; controla quién tiene permiso de operar la caja.

---

### `DELETE /api/cajas/{id}/usuarios/{secUserId}` · rol: Admin

Devuelve `204 No Content`.

---

### `GET /api/cajas/{id}/metodos-pago` · rol: Admin

```json
[
  {
    "id": "...",
    "cajaId": "...",
    "metodoPagoId": "...",
    "metodoPagoNombre": "Efectivo",
    "editarApertura": true,
    "mostrarSaldoCierre": true,
    "activo": true
  }
]
```

| Campo | Significado |
|---|---|
| `editarApertura` | el cajero puede ingresar el saldo inicial manualmente al abrir |
| `mostrarSaldoCierre` | el sistema muestra el saldo calculado al cerrar (false = arqueo "a ciegas") |

---

### `PUT /api/cajas/{id}/metodos-pago` · rol: Admin

Crea o actualiza la configuración de un método de pago en la caja.

```json
{
  "metodoPagoId": "...",
  "editarApertura": true,
  "mostrarSaldoCierre": true,
  "activo": true
}
```

---

## 2. Turnos — `/api/caja-turnos`

### `GET /api/caja-turnos/activo`

Devuelve el turno abierto del usuario autenticado. Útil para saber si el cajero ya tiene caja abierta.

- **200** con `CajaTurnoDto` si hay turno abierto.
- **204 No Content** si no hay turno activo → mostrar pantalla de apertura.

**Respuesta 200:**
```json
{
  "id": "...",
  "cajaId": "...",
  "cajaNombre": "Caja Principal",
  "cajeroUsuarioId": 2,
  "cajeroNombre": "Juan Pérez",
  "numero": 3,
  "nombreTurno": "Turno Mañana",
  "fechaApertura": "2026-05-11T08:00:00Z",
  "fechaCierre": null,
  "montoApertura": 5000.00,
  "montoCierreReal": null,
  "montoCierreSistema": null,
  "estado": "ABIERTA",
  "observaciones": null,
  "aperturaDetalle": [
    {
      "metodoPagoId": "...",
      "metodoPagoNombre": "Efectivo",
      "montoApertura": 5000.00,
      "montoSistema": 0.00,
      "montoAjuste": 5000.00
    }
  ]
}
```

---

### `GET /api/caja-turnos`

**Query params:** `cajaId` (Guid) · `fecha` (ISO 8601 date) · `estado` (`"ABIERTA"` / `"CERRADA"` / `"AUDITADA"`)

Devuelve lista de `CajaTurnoDto`.

---

### `POST /api/caja-turnos/abrir` · rol: Admin, Cajero

**Antes de llamar:** verificar con `GET /api/caja-turnos/activo` que el usuario no tenga turno abierto.

```json
{
  "cajaId": "...",
  "nombreTurno": "Turno Mañana",
  "aperturaDetalle": [
    { "metodoPagoId": "...", "montoApertura": 5000.00 },
    { "metodoPagoId": "...", "montoApertura": 0.00 }
  ]
}
```

> **`aperturaDetalle`:** incluir una entrada por cada método de pago activo de la caja (obtenidos de `GET /api/cajas/{id}/metodos-pago`). Solo se aplica el monto si `editarApertura = true` para ese método.

**Errores posibles:**
| Código | Motivo |
|---|---|
| 403 | el usuario no está asignado a esta caja |
| 409 | ya hay un turno abierto en la caja, o el usuario ya tiene turno en otra |

**Respuesta 201:** `CajaTurnoDto`.

---

### `GET /api/caja-turnos/{id}/saldo-actual`

Saldo calculado en tiempo real. Llamar periódicamente durante el turno o antes de cerrar.

```json
{
  "cajaTurnoId": "...",
  "montoApertura": 5000.00,
  "totalIngresos": 12500.00,
  "totalEgresos": 300.00,
  "saldoActual": 17200.00,
  "porMedioPago": [
    {
      "metodoPagoId": "...",
      "metodoPagoNombre": "Efectivo",
      "montoApertura": 5000.00,
      "ingresos": 8000.00,
      "egresos": 300.00,
      "saldo": 12700.00
    },
    {
      "metodoPagoId": "...",
      "metodoPagoNombre": "Débito",
      "montoApertura": 0.00,
      "ingresos": 4500.00,
      "egresos": 0.00,
      "saldo": 4500.00
    }
  ]
}
```

---

### `GET /api/caja-turnos/{id}/resumen`

Informe de cierre. Llamar antes de renderizar la pantalla de arqueo para mostrar los saldos del sistema al cajero (si `mostrarSaldoCierre = true`).

```json
{
  "cajaTurnoId": "...",
  "cajaNombre": "Caja Principal",
  "cajeroNombre": "Juan Pérez",
  "fechaApertura": "2026-05-11T08:00:00Z",
  "fechaCierre": "2026-05-11T16:00:00Z",
  "estado": "CERRADA",
  "observaciones": null,
  "totalIngresos": 12500.00,
  "totalVentas": 12000.00,
  "totalOtrosIngresos": 500.00,
  "totalEgresos": 300.00,
  "montoCierreSistema": 17200.00,
  "montoCierreReal": 17150.00,
  "arqueo": [
    {
      "metodoPagoId": "...",
      "metodoPagoNombre": "Efectivo",
      "montoSistema": 12700.00,
      "montoDeclarado": 12650.00,
      "diferencia": -50.00
    }
  ]
}
```

| Campo | Uso |
|---|---|
| `totalVentas` | ingresos generados por cobros de facturas |
| `totalOtrosIngresos` | ingresos manuales (fondeo, diferencias) |
| `diferencia` | negativo = faltante · positivo = sobrante |

---

### `POST /api/caja-turnos/{id}/cerrar` · rol: Admin, Cajero

**Importante:** enviar una fila de arqueo por **cada** método de pago activo de la caja, o el servidor devuelve 400.

```json
{
  "montoCierreReal": 17150.00,
  "observaciones": "Faltante de $50 en efectivo, diferencia de cambio.",
  "arqueo": [
    { "metodoPagoId": "...", "montoDeclarado": 12650.00 },
    { "metodoPagoId": "...", "montoDeclarado": 4500.00 }
  ]
}
```

**Errores posibles:**
| Código | Motivo |
|---|---|
| 400 | falta arqueo de algún método de pago activo |
| 409 | hay cobros con pasarela (MP) en estado PENDIENTE — resolver primero |

**Respuesta 200:** `CajaTurnoDto` con `estado: "CERRADA"`.

---

### `POST /api/caja-turnos/{id}/auditar` · rol: Admin

Marca el turno `CERRADA → AUDITADA`. Sin body.

**Respuesta 200:** `CajaTurnoDto` con `estado: "AUDITADA"`.

---

### `GET /api/caja-turnos/{id}/resumen.pdf`

Descarga el PDF del informe de cierre.

```
Content-Type: application/pdf
Content-Disposition: attachment; filename="resumen-caja-{id}.pdf"
```

Ejemplo de uso en el frontend:
```js
const resp = await fetch(`/api/caja-turnos/${turnoId}/resumen.pdf`, {
  headers: { Authorization: `Bearer ${token}` }
});
const blob = await resp.blob();
const url  = URL.createObjectURL(blob);
window.open(url);
```

---

### `GET /api/caja-turnos/{id}/movimientos`

Lista todos los movimientos del turno en orden cronológico.

```json
[
  {
    "id": "...",
    "cajaTurnoId": "...",
    "metodoPagoId": "...",
    "metodoPagoNombre": "Efectivo",
    "fecha": "2026-05-11T10:30:00Z",
    "tipo": "INGRESO",
    "concepto": "Venta - A 1-1",
    "importe": 1500.00,
    "pagoId": "..."
  },
  {
    "id": "...",
    "cajaTurnoId": "...",
    "metodoPagoId": "...",
    "metodoPagoNombre": "Efectivo",
    "fecha": "2026-05-11T11:00:00Z",
    "tipo": "EGRESO",
    "concepto": "Fondo chico",
    "importe": 300.00,
    "pagoId": null
  }
]
```

> `pagoId != null` → movimiento generado automáticamente por un cobro o devolución.
> `pagoId == null` → movimiento manual del cajero.

---

### `POST /api/caja-turnos/{id}/movimientos` · rol: Admin, Cajero

Registra un ingreso o egreso manual (no vinculado a factura).

```json
{
  "metodoPagoId": "...",
  "tipo": "EGRESO",
  "concepto": "Retiro para fondo chico",
  "importe": 300.00
}
```

`tipo` acepta solo `"INGRESO"` o `"EGRESO"`.

**Respuesta 201:** `CajaMovimientoDto`.

---

## 3. Integración con cobros (`/api/pagos`)

El flujo de cobro no cambia desde el frontend. El servidor valida internamente:

- Si el usuario autenticado **no tiene un turno ABIERTA** → `409 Conflict`
  ```json
  { "error": "No es posible registrar el cobro: debe realizar la Apertura de Caja primero." }
  ```
- Si el método de pago es de tipo `CTACTE` (Cuenta Corriente) → no genera movimiento de caja (es esperado).
- Si el método de pago es `CONTADO` → crea automáticamente un `CajaMovimiento INGRESO`.

**Acción recomendada:** al recibir un 409 en `POST /api/pagos`, redirigir al cajero a la pantalla de apertura de caja.

---

## 4. Reversión automática al anular facturas

Al llamar a `DELETE /api/facturas/{id}` (o al emitirse una Nota de Crédito automática), el backend crea un `CajaMovimiento EGRESO` automáticamente. No requiere ninguna acción del frontend.

**Posible 409** si el usuario autorizante no tiene caja abierta al momento de anular. En ese caso, el cajero debe abrir su caja antes de proceder a la anulación.

---

## 5. Cheatsheet de estados

### `CajaTurno.Estado`

| Valor | Quién lo setea | Desde dónde |
|---|---|---|
| `"ABIERTA"` | `POST /api/caja-turnos/abrir` | Cajero / Admin |
| `"CERRADA"` | `POST /api/caja-turnos/{id}/cerrar` | Cajero / Admin |
| `"AUDITADA"` | `POST /api/caja-turnos/{id}/auditar` | Admin |

### `CajaMovimiento.Tipo`

| Valor | Cuándo |
|---|---|
| `"INGRESO"` | cobro de factura (automático) · ingreso manual |
| `"EGRESO"` | devolución/anulación (automático) · egreso manual |

---

## 6. Guía de roles

| Acción | Admin | Cajero |
|---|---|---|
| Crear / editar caja | ✅ | ❌ |
| Asignar usuarios y métodos de pago | ✅ | ❌ |
| Ver listado de cajas | ✅ | ✅ |
| Abrir / cerrar turno | ✅ | ✅ |
| Registrar movimiento manual | ✅ | ✅ |
| Auditar turno | ✅ | ❌ |
| Descargar PDF | ✅ | ✅ |
