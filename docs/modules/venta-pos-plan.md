# Plan: Flujo de Venta completo en el POS

## Diagnóstico actual

### Lo que ya existe ✅
| Componente | Estado |
|-----------|--------|
| `useCartStore` — carrito de productos | ✅ Funciona |
| `useTurnoActivo` — verifica turno activo | ✅ Funciona |
| `useMetodosPago` — carga métodos de pago | ✅ Funciona |
| `useCheckout` — hook de checkout | ✅ Existe pero usa endpoint incorrecto |
| Guard: redirige a apertura si no hay turno | ✅ Funciona |
| POS page con grilla de productos | ✅ Funciona |

### El problema crítico: el endpoint de venta es incorrecto ❌

El `useCheckout` actual llama a `POST /api/ventas` (un endpoint propio que no existe en el backend).

Según la documentación, el flujo real son **3 llamadas secuenciales**:

```
POST /api/facturas                   → crea factura en PENDIENTE
POST /api/facturas/{id}/confirmar    → confirma (descuenta stock)
POST /api/pagos                      → registra el pago
```

Además, el cliente es obligatorio en la factura (`clienteId` requerido), y actualmente el POS **no tiene selector de cliente**.

---

## Lo que falta construir

### 1. Capa de API (`lib/api/`)

| Archivo | Qué agregar |
|---------|------------|
| **[NEW]** `lib/api/clientes.ts` | `fetchClientes`, `fetchClientePorDocumento`, `createCliente` |
| **[NEW]** `lib/api/facturas.ts` | `createFactura`, `confirmarFactura`, tipos `FacturaDto`, `DetalleFactura` |
| **[NEW]** `lib/api/pagos.ts` | `createPago`, tipo `PagoDto` |
| **[MODIFY]** `lib/api/ventas.ts` | Deprecar / eliminar `createVenta` (reemplazado por el flujo de 3 pasos) |

### 2. Hooks de React Query (`lib/hooks/`)

| Archivo | Qué agregar |
|---------|------------|
| **[NEW]** `lib/hooks/useClientes.ts` | `useClientes`, `useClientePorDocumento`, `useCreateCliente` |
| **[NEW]** `lib/hooks/useFacturas.ts` | `useCreateFactura`, `useConfirmarFactura` |
| **[NEW]** `lib/hooks/usePagos.ts` | `useCreatePago` |

### 3. Checkout hook (`lib/hooks/useCheckout.ts`)

**[MODIFY]** Reemplazar `createVenta` por el flujo correcto:

```
1. POST /api/facturas   → facturaId
2. POST /api/facturas/{id}/confirmar
3. POST /api/pagos      → pago registrado
```

Además agregar estado para el `clienteId` seleccionado.

### 4. Componentes de UI en el POS

| Componente | Descripción |
|-----------|-------------|
| **[NEW]** `components/pos/ClienteSelector.tsx` | Input de búsqueda por documento + botón "Sin cliente". Si no se elige, usa Consumidor Final automáticamente. |
| **[MODIFY]** `components/pos/CheckoutModal.tsx` | Agregar cliente seleccionado visible, errores de API inline, flujo de 3 pasos. |
| **[NEW]** `components/pos/ClienteQuickCreateModal.tsx` | Modal mínimo para crear cliente en el momento (nombre + DNI + categoría). Se abre si el documento buscado no existe. |

### 5. Estado global (`store/`)

| Store | Cambio |
|-------|--------|
| **[MODIFY]** `useCartStore.ts` | Agregar `clienteId: number \| null`, `clienteGenericoId: number \| null`, `setCliente(id)`, `setClienteGenerico(id)` |

---

## Flujo de UI resultante

```
[POS Page]
  │
  ├── Usuario busca/escanea producto → addItem al carrito
  │
  ├── (Opcional) Busca cliente por documento → setCliente
  │     └── Si no existe → ClienteQuickCreateModal → createCliente → setCliente
  │
  └── Presiona "Cobrar" → CheckoutModal
        ├── Muestra total, cliente seleccionado (o "Consumidor Final"), método de pago
        ├── Si metodoPago === 'Efectivo' → input monto recibido + vuelto
        └── Confirmar (F10):
              1. POST /api/facturas   { clienteId, tipoComprobanteCodigo: "B", detalles, ... }
              2. POST /api/facturas/{id}/confirmar
              3. POST /api/pagos      { facturaId, monto, medio }
              → éxito → clearCart + mostrar ticket
```

### Caso "Consumidor Final" (sin cliente identificado)

La factura exige `clienteId`. Estrategia:
- Al montar el layout del POS, `GET /api/clientes?porPagina=100` → filtrar `nombre === "Consumidor" && apellido === "Final"` → guardar ID en el store.
- Si el cajero no selecciona cliente, se usa ese ID automáticamente.

---

## Archivos a crear/modificar

### Nuevos
```
src/lib/api/clientes.ts
src/lib/api/facturas.ts
src/lib/api/pagos.ts
src/lib/hooks/useClientes.ts
src/lib/hooks/useFacturas.ts
src/lib/hooks/usePagos.ts
src/components/pos/ClienteSelector.tsx
src/components/pos/ClienteQuickCreateModal.tsx
```

### Modificados
```
src/lib/hooks/useCheckout.ts         — flujo de 3 pasos
src/store/useCartStore.ts            — agregar clienteId + clienteGenericoId
src/components/pos/CheckoutModal.tsx — cliente + errores inline
src/app/(app)/pos/layout.tsx         — fetch inicial del Consumidor Final
```

---

## Orden de ejecución

1. **Capa API** — `clientes.ts`, `facturas.ts`, `pagos.ts` (tipos + fetch, sin UI)
2. **Hooks** — `useClientes`, `useFacturas`, `usePagos`
3. **Store** — extender `useCartStore` con `clienteId` y `clienteGenericoId`
4. **Layout POS** — fetch inicial del Consumidor Final al montar
5. **`useCheckout`** — reemplazar lógica de venta por flujo de 3 pasos
6. **`ClienteSelector`** — componente de búsqueda por documento
7. **`ClienteQuickCreateModal`** — modal de creación rápida
8. **`CheckoutModal`** — integrar todo y mostrar errores inline
9. **Smoke test manual** — venta completa en la app

---

## Decisiones técnicas confirmadas

| # | Decisión | Valor |
|---|----------|-------|
| 1 | ID del Consumidor Final | No es fijo — buscarlo al iniciar el POS y guardar en store |
| 2 | `tipoComprobanteCodigo` | Siempre `"B"` (hardcodeado) |
| 3 | `puntoVentaId` | Siempre `null` (hasta integración AFIP) |

### Implicaciones en el diseño

- `tipoComprobanteCodigo` y `puntoVentaId` son constantes, no inputs del usuario.
- El selector de cliente es **opcional** — si el cajero no lo usa, el flujo continúa con el Consumidor Final.
- El fetch del CF se hace **una sola vez** al montar el layout del POS (no en cada venta).
