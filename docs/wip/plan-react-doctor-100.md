# Plan: React Doctor 98 → 100

## Contexto
Score actual: **98/100** en branch `refactor/react-doctor-score-95`. Quedan 18 issues en 15 archivos:
- `no-giant-component ×11` — componentes >250 líneas
- `no-effect-event-handler ×6` — useEffect simulando event handlers

Pipeline: Husky corre `eslint --fix` + `jest --bail` + `tsc --noEmit`. Todo pasa.

---

## Tier A — Effect Event Handlers (×6)

### A1. `src/app/(app)/admin/listas-precios/page.tsx:80`
**Patrón actual:**
```ts
useEffect(() => {
  if (data) {
    alert(`✓ ${data.mensaje}\n${data.filasProcesadas} filas procesadas`);
    const timer = setTimeout(() => {
      resetFileState();
      if (fileInputRef.current) fileInputRef.current.value = '';
      reset();
    }, 500);
    return () => clearTimeout(timer);
  }
}, [data, reset]);
```
**Fix:** Mover al `onSuccess` de `useImportarListaPrecios(...)`. Quitar `useEffect` del import si queda sin usos.

### A2. `src/components/shared/MovimientosStockPage.tsx:27`
**Patrón actual:**
```ts
useEffect(() => {
  if (queryDepositoId) setDepositoId(queryDepositoId);
}, [queryDepositoId]);
```
**Fix:** Ya usamos `useState(queryDepositoId || '')` para inicializar. Simplemente eliminar este useEffect — el `depositoId` ya arranca sincronizado. El onChange del select maneja updates posteriores.

### A3. `src/app/(app)/pos/layout.tsx:74`
**Patrón actual:**
```ts
useEffect(() => {
  if (debeBloquear) replace('/pos/apertura');
}, [debeBloquear, replace]);
```
**Fix:** Mover a un render guard early return que llame `replace` directamente:
```ts
if (debeBloquear) { replace('/pos/apertura'); return null; }
```
O extraer a un `<RouteGuard debeBloquear={debeBloquear} />` que use `useEffect(fn, [])` con las dependencias reales.

### A4. `src/app/(app)/pos/layout.tsx:50`
**Patrón actual:**
```ts
useEffect(() => {
  if (clienteGenericoId !== null) return;
  fetchClientes({ porPagina: 100 })
    .then((clientes) => {
      const cf = clientes.find(c => c.nombre === 'Consumidor' && c.apellido === 'Final' && c.habilitado);
      if (cf) setClienteGenerico(cf.id);
    })
    .catch(() => {});
}, [clienteGenericoId, setClienteGenerico]);
```
**Fix:** Convertir a un `useEffect(() => { /* init */ }, [])` de mount-only usando un `useRef` como guard para evitar doble ejecución en Strict Mode.

### A5. `src/app/(app)/admin/inventory/edit/[id]/page.tsx:91`
**Patrón actual:**
```ts
useEffect(() => {
  if (product) {
    reset({ descripcion: product.descripcion, ... });
    if (product.imagenUrl) setImageBase64(product.imagenUrl);
    setProductState({ isLoaded: true, promocion: getPromocion(product.id) });
  }
}, [product, reset]);
```
**Fix:** Usar `defaultValues` lazy en `useForm` + `useEffect(fn, [product?.id])` con un ref de "ya inicializado" para ejecutar solo una vez, o mover al `onSuccess` del hook `useProducto`.

### A6. `src/app/(app)/admin/inventory/edit/[id]/page.tsx:35`
Revisar cuál es el segundo useEffect en ese archivo (alrededor de línea 35) y aplicar el mismo patrón.

---

## Tier B — Giant Components (×11)

### B1. `src/app/(app)/admin/cajas/[id]/page.tsx` (329 líneas) — **Prioridad 1, más fácil**
Ya tiene `UsuariosTab` y `MetodosTab` como funciones internas. Extraer a archivos separados en `src/components/admin/cajas/`:
- `UsuariosTab.tsx` — recibe `cajaId: string`
- `MetodosTab.tsx` — recibe `cajaId: string`

El estado de cada tab es propio (sin compartir con la página padre), así que el split es limpio.

### B2. `src/components/facturas/FacturaDetalleView.tsx` (385 líneas) — **Prioridad 2**
Extraer 5 tabs como funciones locales dentro del mismo archivo (evita prop-drilling porque todas reciben `factura`):
- `function GeneralTab({ factura })` (~59 líneas)
- `function DetalleTab({ factura })` (~57 líneas)
- `function FiscalesTab({ factura })` (~42 líneas)
- `function PagosTab({ factura })` (~61 líneas)
- `function AuditoriaTab({ factura })` (~25 líneas)

Esto reduce el componente principal a ~80 líneas (header + tab nav + render del tab activo).

### B3. `src/app/(app)/admin/inventory/page.tsx` (398 líneas) — **Prioridad 3**
Extraer como funciones locales en el mismo archivo:
- `function ProductRow({ producto, onDelete })` (~35 líneas) — la fila de tabla
- `function InventoryFilters({ rubros, rubroId, busqueda, onChange })` (~60 líneas) — search + pills

### B4. `src/app/(app)/admin/categories/page.tsx` (360 líneas) — **Prioridad 4**
Extraer como funciones locales:
- `function CategoryCard({ categoria, onEdit, onDelete })` (~45 líneas)
- `function CategoryModal({ mode, categoria, onClose, onSubmit, ... })` (~107 líneas)

---

## Archivos a modificar

| Archivo | Tier | Líneas | Cambio |
|---------|------|--------|--------|
| `src/app/(app)/admin/listas-precios/page.tsx` | A1 | 365 | useEffect → onSuccess |
| `src/components/shared/MovimientosStockPage.tsx` | A2 | 220 | eliminar useEffect redundante |
| `src/app/(app)/pos/layout.tsx` | A3+A4 | 157 | 2 useEffects → render guard + mount-only |
| `src/app/(app)/admin/inventory/edit/[id]/page.tsx` | A5+A6 | 532 | useEffects → onSuccess / mount |
| `src/app/(app)/admin/cajas/[id]/page.tsx` | B1 | 329 | extraer UsuariosTab + MetodosTab |
| `src/components/facturas/FacturaDetalleView.tsx` | B2 | 385 | extraer 5 tabs como funciones locales |
| `src/app/(app)/admin/inventory/page.tsx` | B3 | 398 | extraer ProductRow + InventoryFilters |
| `src/app/(app)/admin/categories/page.tsx` | B4 | 360 | extraer CategoryCard + CategoryModal |

**Nuevos archivos a crear:**
- `src/components/admin/cajas/UsuariosTab.tsx`
- `src/components/admin/cajas/MetodosTab.tsx`

---

## Orden de ejecución

1. **Tier A** (effect handlers) — rápido y quirúrgico. `typecheck` después.
2. **Tier B** (giant components) — en orden B1→B4. `jest --bail` después de cada split.
3. `npx react-doctor@latest . --score` después de cada tier para confirmar avance.

## Verificación final
```bash
pnpm run typecheck           # 0 errores
pnpm exec jest --bail        # todos los tests pasan
npx react-doctor@latest . --score   # objetivo: 100
```