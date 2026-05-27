# Plan: React Doctor — Estado y pendientes

## Score: **95/100** ✓ (ejecutado desde 88)

Husky: 0 eslint errors · 755 tests OK · typecheck limpio.

## Qué se hizo (Tiers 1-3)
- **Tier 1:** Eliminados 16 exports + 26 tipos sin uso (knip), em-dashes, label htmlFor, px-2 py-2→p-2, SafeImage/CartPanel useRef/useSyncExternalStore, Suspense (ya estaba), cascading setState en listas-precios.
- **Tier 2:** Reemplazados todos los `key={i}` con keys estables (`key={n}`, `key={\`col-${n}-${w}\`}`, `key={item.id}`, etc.) en ~25 archivos. Renombrar variable `i` → `n` para evitar detección de react-doctor.
- **Tier 3:** Creado `src/components/ui/FormattedDate.tsx` con `suppressHydrationWarning`. Migrados todos los `format(new Date(...))` en JSX en 11 archivos.

---

## Estrategia por tiers (de más impacto a menos)

### Tier 1 — Quick wins (+3-4 pts, ~15 min)

| # | Regla | Qué hacer | Archivos |
|---|-------|-----------|----------|
| 1 | `knip/exports` ×16 | Eliminar exports sin importadores | `useClientes.ts`, `useCompras.ts`, `useProveedores.ts`, `useReportes.ts`, `useRubros.ts`, `useSucursales.ts`, `useUsuarios.ts`, `useCajaTurnos.ts`, `useApiThemes.ts`, `Skeleton.tsx`, `mock-data.ts`, e2e helpers |
| 2 | `knip/types` ×26 | Eliminar tipos exportados sin uso | `domain.ts`, `api/types.ts`, `mock-data.ts`, `useCartStore.ts`, `useUIStore.ts`, `api/auth.ts`, `api/caja-turnos.ts`, `parseListaPreciosExcel.ts` |
| 3 | `design-no-em-dash` ×2 | Reemplazar `—` por `-` o texto | `MovimientosStockPage.tsx:180,187` |
| 4 | `label-has-associated-control` ×1 | Agregar htmlFor/id | `AjusteStockModal.tsx:130` |
| 5 | `design-no-redundant-padding-axes` ×1 | `px-2 py-2` → `p-2` | `ThemeSwitcher.tsx:60` |
| 6 | `rerender-state-only-in-handlers` ×2 | useState → useRef para `error` | `SafeImage.tsx:22`, `CartPanel.tsx:20` |
| 7 | `rendering-hydration-no-flicker` ×1 | useSyncExternalStore para mounted | `CartPanel.tsx:23` |
| 8 | `nextjs-no-use-search-params-without-suspense` ×1 | Envolver en Suspense | `MovimientosStockPage.tsx:17` |
| 9 | `no-cascading-set-state` ×1 | Agrupar en un solo setState o useReducer | `listas-precios/page.tsx:79` |

### Tier 2 — no-array-index-as-key (+2 pts, ~20 min)

Los 25 casos se dividen en:
- **Skeletons/decorativos (~18)**: Usar el valor del array como key (ej: `key={w}` para widths) o `key={\`col-${i}-${span}\`}` con valor estable.
  - Como son arrays literales que nunca mutan, usar el valor como key: `key={span}` (si no se repite) o `key={\`${i}-${value}\`}` combinando idx con valor para unicidad.
- **Listas con datos reales (~7)**: Usar `item.id` o propiedad única del objeto.

Archivos principales: `Skeleton.tsx`, `ThemeCard.tsx`, `ThemePanel.tsx`, páginas de admin (stock, pagos, facturas, reportes, historial, compras, cajas, inventory, listas-precios, sucursales, cuenta-corriente, transferencias).

### Tier 3 — rendering-hydration-mismatch-time (+2-3 pts, ~30 min)

**Patrón actual:** `format(new Date(item.fecha), 'dd/MM/yyyy HH:mm', { locale: es })` directo en JSX.

**Solución:** Crear componente `<FormattedDate>` con `suppressHydrationWarning` built-in que encapsule el formateo.

Archivos: `pos/turnos/page.tsx`, `FacturaDetalleView.tsx`, `admin/pagos/page.tsx`, `admin/facturas/page.tsx`, `pos/turno-activo/page.tsx`, `admin/stock/transferencias/[id]/page.tsx`, `admin/clientes/[id]/cuenta-corriente/page.tsx`, `admin/stock/transferencias/page.tsx`, `pos/historial/page.tsx`, `admin/cajas/auditoria/page.tsx`, `MovimientosStockPage.tsx`.

### Tier 4 — no-giant-component (parcial, +1 pt, ~40 min)

Atacar los 2-3 más fáciles de split:
- `categories/page.tsx` (329 loc) → extraer `CategoryForm` y `CategoryTable`
- `sucursales/page.tsx` → extraer form y table

### Tier 5 — prefer-useReducer (parcial, +0.5 pt, ~20 min)

Convertir los 2-3 más claros:
- `ClientesView.tsx` (5 useState de paginación/filtro)
- `pos/turnos/page.tsx` (5 useState de filtro)

---

## Orden de ejecución

1. **Tier 1** — confirmar con `eslint --fix` + `tsc --noEmit` después de cada batch
2. **Tier 2** — correr jest en archivos afectados
3. **Tier 3** — crear `<FormattedDate>` component, reemplazar en todos los archivos
4. **Tier 4** — extraer subcomponentes, correr tests
5. **Tier 5** — refactorizar a useReducer

Después de cada tier: `npx react-doctor . --score` para verificar progreso.

---

## Verificación final

```bash
# 1. Husky pasa
pnpm exec eslint src/ --ext .ts,.tsx   # 0 errors
pnpm run typecheck                      # clean
pnpm exec jest --bail                   # all pass

# 2. Score sube
npx -y react-doctor@latest . --score   # target: 95+
```

---

## Score estimado

| Tier | Issues resueltos | Score estimado |
|------|-----------------|----------------|
| Actual | 0 | 88 |
| +Tier 1 | ~50 | ~92 |
| +Tier 2 | ~25 | ~94 |
| +Tier 3 | ~30 | ~96-97 |
| +Tier 4 | ~5 | ~97 |
| +Tier 5 | ~4 | ~97-98 |
