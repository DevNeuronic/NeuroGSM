# Confirmar factura con pagos — Cambio de API

## Qué cambió

El endpoint `POST /api/facturas/{id}/confirmar` **ahora acepta un body opcional** con los pagos que el cajero registra al momento de cerrar la venta.

Antes no recibía body. Ahora puede recibir uno o varios métodos de pago.

---

## Nuevo body del request

```
POST /api/facturas/{id}/confirmar
Authorization: Bearer {token}
Content-Type: application/json
```

```json
{
  "pagos": [
    {
      "monto": 2000.00,
      "metodoPagoId": "guid-del-metodo",
      "medio": "Efectivo",
      "referencia": null
    },
    {
      "monto": 1600.00,
      "metodoPagoId": "guid-del-metodo-2",
      "medio": "Tarjeta de débito",
      "referencia": "OP-8821"
    }
  ]
}
```

| Campo | Tipo | Requerido | Notas |
|---|---|---|---|
| `pagos` | array | No | Si se omite o es `[]`, la factura queda sin pagos registrados |
| `pagos[].monto` | `decimal` | Sí | Debe ser > 0 |
| `pagos[].metodoPagoId` | `guid` | No | ID del método de pago configurado en el sistema. Obtener de `GET /api/metodos-pago` |
| `pagos[].medio` | `string` | No | Texto libre. Si se omite y hay `metodoPagoId`, el backend usa el nombre del método |
| `pagos[].referencia` | `string` | No | Número de operación, voucher, etc. |

**El body completo es opcional.** Si no se envía body (o se envía `{}`), el endpoint funciona igual que antes.

---

## Regla de validación

Si se envían pagos, **la suma de todos los montos debe ser exactamente igual al `totalMonedaDefault` de la factura**. De lo contrario la API devuelve `400`.

```
suma(pagos[].monto) === factura.totalMonedaDefault
```

---

## Efecto sobre `estadoPago`

| Escenario | `estadoPago` resultante |
|---|---|
| Se mandan pagos que cubren el total | `PAGADO` |
| No se mandan pagos (body vacío o ausente) | `PENDIENTE` |

Los pagos parciales no están permitidos en este endpoint — o se paga el total o no se registra nada. Para registrar pagos parciales o posteriores usar `POST /api/pagos` (flujo existente).

---

## Compatibilidad hacia atrás

El cambio es **retrocompatible**. Cualquier llamada existente sin body sigue funcionando. No es necesario actualizar el código del frontend hasta que se quiera usar la nueva funcionalidad.

---

## Flujo recomendado en caja

```js
// 1. Crear factura (sin cambios)
const factura = await api.post('/api/facturas', { ... });

// 2. El cajero selecciona los medios de pago en la UI
//    Obtener métodos disponibles:
//    GET /api/metodos-pago

// 3. Confirmar con pagos
const facturaConfirmada = await api.post(`/api/facturas/${factura.id}/confirmar`, {
  pagos: [
    { monto: 2000.00, metodoPagoId: 'guid-efectivo', medio: 'Efectivo' },
    { monto: 1600.00, metodoPagoId: 'guid-debito',   medio: 'Tarjeta de débito' },
  ],
});

// estadoPago === 'PAGADO', pagos incluidos en la respuesta
console.log(facturaConfirmada.estadoPago); // "PAGADO"
console.log(facturaConfirmada.pagos);      // array con los dos pagos
```

---

## Errores nuevos en Confirmar

| HTTP | Causa |
|---|---|
| `400` | La suma de los pagos no coincide con el total de la factura |
