# Plan: Refactorización — Eliminar código duplicado

## Contexto
Análisis del codebase identificó ~500-700 líneas de código duplicado en componentes, hooks y patrones de UI que se repiten entre POS y Admin.

---

## Prioridad ALTA

### 1. `ModalFrame` — Componente base para modales
- **Problema:** 5+ modales repiten: overlay + card + header con X + body + footer
- **Archivos afectados:**
  - `src/components/pos/modals/PaymentModal.tsx`
  - `src/components/pos/modals/MovimientoCajaModal.tsx`
  - `src/components/admin/stock/AjusteStockModal.tsx`
  - `src/components/admin/stock/NuevoDepositoModal.tsx`
  - `src/components/admin/pagos/PagoModal.tsx`
- **Solución:** Crear `src/components/shared/ModalFrame.tsx` con props: `title`, `subtitle`, `onClose`, `children`, `footer`

### 2. `StatusBadge` — Badge de estado reutilizable
- **Problema:** 10+ ubicaciones con el mismo patrón `clsx(...)` para estados (CONFIRMADA, ANULADA, PENDIENTE, Activo, Inactivo, Crítico)
- **Archivos afectados:**
  - `src/app/(app)/admin/facturas/page.tsx`
  - `src/app/(app)/admin/compras/page.tsx`
  - `src/app/(app)/pos/historial/page.tsx`
  - `src/app/(app)/admin/stock/[depositoId]/page.tsx`
  - `src/app/(app)/pos/stock/[depositoId]/page.tsx`
- **Solución:** Crear `src/components/ui/StatusBadge.tsx` con mapa de estado a colores

### 3. `SearchInput` — Input de búsqueda con icono
- **Problema:** 5+ ubicaciones con estructura idéntica (Search icon + input + estilos)
- **Archivos afectados:**
  - `src/app/(app)/admin/facturas/page.tsx`
  - `src/app/(app)/pos/historial/page.tsx`
  - `src/app/(app)/pos/turno-activo/page.tsx`
  - `src/app/(app)/admin/stock/[depositoId]/page.tsx`
  - `src/app/(app)/pos/stock/[depositoId]/page.tsx`
- **Solución:** Crear `src/components/ui/SearchInput.tsx`

### 4. `CurrencyInput` — Input de moneda con $
- **Problema:** 3 ubicaciones con patrón idéntico ($ prefix + input number + estilos)
- **Archivos afectados:**
  - `src/components/pos/modals/PaymentModal.tsx`
  - `src/components/admin/pagos/PagoModal.tsx`
  - `src/components/pos/modals/MovimientoCajaModal.tsx`
- **Solución:** Crear `src/components/ui/CurrencyInput.tsx`

---

## Prioridad MEDIA

### 5. `MetricCard` — Card de métricas/stats
- **Problema:** 4-5 páginas con patrón idéntico (label uppercase + valor grande)
- **Archivos afectados:**
  - `src/app/(app)/admin/compras/page.tsx`
  - `src/app/(app)/admin/inventory/page.tsx`
  - `src/app/(app)/admin/categories/page.tsx`
  - `src/app/(app)/admin/suppliers/page.tsx`
  - `src/app/(app)/pos/turno-activo/page.tsx` (ya tiene `StatCard` local)
- **Solución:** Generalizar `StatCard` a `src/components/shared/MetricCard.tsx`

### 6. `createQueryKeys(resource)` — Factory de query keys
- **Problema:** 5+ hooks repiten la misma estructura `{ all, lists, list, details, detail }`
- **Archivos afectados:**
  - `src/lib/hooks/useProveedores.ts`
  - `src/lib/hooks/useProductos.ts`
  - `src/lib/hooks/useRubros.ts`
  - `src/lib/hooks/useSucursales.ts`
  - `src/lib/hooks/useUsuarios.ts`
- **Solución:** Crear `src/lib/hooks/queryKeysFactory.ts`

### 7. `createCrudHooks(resource, api)` — Factory de mutations CRUD
- **Problema:** 5+ hooks repiten useCreate/useUpdate/useDelete con invalidación de queries
- **Archivos afectados:** mismos que punto 6
- **Solución:** Crear `src/lib/hooks/crudHooksFactory.ts`

---

## Prioridad BAJA

### 8. Unificar modales de confirmación
- **Problema:** 2 modales de confirmación con 90% de estructura compartida
- **Archivos afectados:**
  - `src/components/admin/ConfirmDeleteModal.tsx`
  - `src/components/pos/modals/ConfirmCierreModal.tsx`
- **Solución:** Unificar en `src/components/shared/ConfirmDialog.tsx`

---

## Componentes ya unificados

- `src/components/shared/Sidebar.tsx` — Sidebar POS y Admin
- `src/components/shared/ClienteModal.tsx` — Modal de cliente
- `src/components/shared/ClientesView.tsx` — Vista de clientes

## Estimación

| Prioridad | Items | LOC eliminadas | Esfuerzo |
|-----------|-------|---------------|----------|
| Alta      | 4     | ~300          | 4-5h     |
| Media     | 3     | ~300          | 4-5h     |
| Baja      | 1     | ~50           | 0.5h     |
| **Total** | **8** | **~650**      | **~10h** |
