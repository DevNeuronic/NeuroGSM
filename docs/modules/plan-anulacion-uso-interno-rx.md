# Plan: Soporte anulación de Uso Interno (X → RX)

## Contexto

El backend ya implementa la reversión de comprobantes de Uso Interno (tipo X): cuando se llama `POST /api/facturas/{id}/anular` sobre un comprobante X confirmado, lo convierte a RX, revierte el stock, y registra el movimiento en caja. No tiene impacto fiscal (no se envía a ARCA). El frontend ya muestra el botón "Anular" para comprobantes X (la condición `estado === 'CONFIRMADA' && estadoPago !== 'PENDIENTE'` aplica), pero no diferencia el mensaje ni el resultado para este tipo.

## Cambios

### 1. Modificar `useHandleAnularFactura` — [useFacturas.ts:80-94](src/lib/hooks/useFacturas.ts#L80-L94)

Agregar parámetro `tipoComprobante` para diferenciar el mensaje de confirmación y éxito:

```tsx
const handleAnular = (id: string, comprobante: string, tipoComprobante?: string) => {
  const esUsoInterno = tipoComprobante === 'X';
  const mensaje = esUsoInterno
    ? `¿Anular el comprobante de Uso Interno ${comprobante}?\nSe generará una reversión (RX) y se reingresará el stock.`
    : `¿Estás seguro de anular la factura ${comprobante}?\nEsta acción revertirá el stock y no se puede deshacer.`;

  if (!confirm(mensaje)) return;

  anular(id, {
    onSuccess: () => {
      const msg = esUsoInterno
        ? '✓ Uso Interno anulado. Reversión (RX) generada y stock reingresado.'
        : '✓ Factura anulada correctamente';
      alert(msg);
    },
    onError: (err) => alert(`Error al anular:\n${err.message}`),
  });
};
```

No se necesita cambiar la API (`anularFactura`) ni el endpoint — el backend ya detecta el tipo X internamente.

### 2. Pasar `tipoComprobanteCodigo` en las llamadas

**[pos/historial/page.tsx:202](src/app/(app)/pos/historial/page.tsx#L202)**:
```tsx
onClick={() => handleAnular(f.id, formatComprobante(f.letra, f.puntoVentaNro, f.numero), f.tipoComprobanteCodigo)}
```

**[admin/facturas/page.tsx:207](src/app/(app)/admin/facturas/page.tsx#L207)**:
```tsx
onClick={() => handleAnular(f.id, formatComprobante(f.letra, f.puntoVentaNro, f.numero), f.tipoComprobanteCodigo)}
```

### 3. Invalidar queries de stock — [useFacturas.ts:68-77](src/lib/hooks/useFacturas.ts#L68-L77)

Dado que la anulación de X revierte stock, agregar invalidación de queries de stock/productos:

```tsx
onSuccess: (_, id) => {
  queryClient.invalidateQueries({ queryKey: ['facturas'] });
  queryClient.invalidateQueries({ queryKey: ['facturas', id] });
  queryClient.invalidateQueries({ queryKey: ['productos'] });
  queryClient.invalidateQueries({ queryKey: ['stock'] });
},
```

---

## Archivos a modificar

1. **[useFacturas.ts](src/lib/hooks/useFacturas.ts)** — hook con mensaje diferenciado + invalidar stock
2. **[pos/historial/page.tsx](src/app/(app)/pos/historial/page.tsx)** — pasar tipoComprobanteCodigo
3. **[admin/facturas/page.tsx](src/app/(app)/admin/facturas/page.tsx)** — pasar tipoComprobanteCodigo

## Verificación

- Crear un comprobante de Uso Interno (tipo X) desde el POS
- Confirmar que el botón "Anular" aparece en historial
- Al anular: verificar que el mensaje menciona "Uso Interno" y "reversión (RX)"
- Confirmar que el stock se reingresa (verificar en inventario)
- Verificar que facturas normales (A/B) siguen mostrando el mensaje original
