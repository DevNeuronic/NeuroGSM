# Plan — Ampliar cobertura de tests (resto del frontend)

## Context

Ya completamos la cobertura de la feature *Reintentar CAE* y de `MultiSelectDropdown` (commits `f479d4e` + `8c3b001`, 74 tests nuevos). Resta cubrir el resto de los archivos sin test del frontend.

**Objetivo**: dejar tests para todos los archivos productivos relevantes, organizados por tier de prioridad. Frenamos en componentes UI primitivos triviales (Skeleton, EmptyState, etc.) donde el ROI de testear es bajo.

**Patrón base ya establecido** (de los commits previos):
- API tests: `global.fetch = jest.fn()`, helper `mockOk(data)`, validar URL/method/body/error paths
- Hook tests: `jest.mock('@/lib/api/<x>')`, `makeWrapper()` con QueryClient fresco, `renderHook` + `waitFor`
- Component tests: mock de hooks de React Query, mock de `ModalFrame` para aislar, `screen.getByRole` / `getByText`

---

## Inventario completo (archivos sin test, ordenados)

### Tier 1 — Componentes críticos compartidos (alta prioridad)

| Archivo | Por qué importa | Patrón de test | Casos estimados |
|---|---|---|---|
| `src/components/shared/ModalFrame.tsx` | Base de TODOS los modales | Mockear `useFocusTrap`. Probar título, footer, X/Escape/backdrop, animación de exit (`setTimeout` con fake timers) | ~10 |
| `src/components/facturas/FacturasTable.tsx` | Compartido POS/Admin, mucha lógica condicional | Mockear `useHandleAnularFactura`. Probar loading skeleton, empty, badges, acciones condicionales por estado/letra | ~12 |
| `src/components/facturas/FacturaDetalleView.tsx` | Compartido POS/Admin | Mockear `useFactura`, `useClientes`, `usePagosByFactura`. Probar loading/error/data, tabs, botón Reintentar CAE condicional, modal de imprimir | ~10 |
| `src/components/facturas/AsociarClienteModal.tsx` | Asocia cliente a factura — lógica de búsqueda | Mockear `useAsociarClienteFactura`, `fetchClientePorDocumento`. Probar query, búsqueda, cliente encontrado/no encontrado, confirmar | ~10 |
| `src/components/facturas/AsociarClienteButton.tsx` | Wrapper del modal | Mockear `AsociarClienteModal`. Probar render, abrir/cerrar | ~4 |
| `src/components/reportes/DateRangePicker.tsx` | Usado en 4 páginas de reportes | Probar render de presets, click preset, custom date inputs, `buildPresetRange` (función exportada) | ~10 |
| `src/components/reportes/ReportesTable.tsx` | Usado en 4 páginas de reportes | Probar render columnas, loading skeleton, empty, paginación, botones prev/next disabled | ~10 |

### Tier 2 — Hooks y APIs sin test

| Archivo | Patrón | Casos estimados |
|---|---|---|
| `src/lib/api/tipos-comprobante.ts` | `global.fetch` mock | ~3 |
| `src/lib/api/caja-turnos.ts` | `global.fetch` mock | ~5 |
| `src/lib/api/cajas.ts` | `global.fetch` mock | ~5 |
| `src/lib/api/combos.ts` | `global.fetch` mock | ~5 |
| `src/lib/api/themes.ts` | `global.fetch` mock | ~3 |
| `src/lib/hooks/useTiposComprobante.ts` | Mock API + `makeWrapper` | ~2 |
| `src/lib/hooks/useCombos.ts` | Mock API + `makeWrapper` | ~3 |
| `src/lib/hooks/useApiThemes.ts` | Mock API + `makeWrapper` | ~2 |
| `src/lib/hooks/useFacturaImprimible.ts` | Mock fetch o api dependencies. Revisar implementación primero | ~5 |
| `src/lib/hooks/useBarcodeScanner.ts` | `renderHook` + simular eventos `keydown` | ~5 |
| `src/lib/hooks/useFocusTrap.ts` | `renderHook` + render component con ref, simular Tab/Shift+Tab | ~5 |

### Tier 3 — Componentes shared simples

| Archivo | Patrón | Casos estimados |
|---|---|---|
| `src/components/shared/MetricCard.tsx` | Render directo | ~5 |
| `src/components/shared/ConfirmDialog.tsx` | Render + eventos onConfirm/onClose | ~6 |
| `src/components/shared/Breadcrumb.tsx` | Render + props de items | ~4 |
| `src/components/shared/Sidebar.tsx` | Mock auth store, probar links/permisos | ~6 |
| `src/components/facturas/TicketFactura.tsx` | Mock `useFacturaImprimible`. Validar render de campos fiscales | ~6 |
| `src/components/facturas/TicketFacturaModal.tsx` | Wrapper modal — render + close | ~4 |
| `src/components/shared/MovimientosStockPage.tsx` | Mock hooks de reportes. Render + filtros | ~6 |

### Tier 4 — UI primitives (incluidos a pedido del usuario)

| Archivo | Patrón | Casos estimados |
|---|---|---|
| `src/components/ui/StatusBadge.tsx` | Probar render según `status` (CONFIRMADA/PENDIENTE/ANULADA/PAGADO/etc.) — mapeo de color y label | ~6 |
| `src/components/ui/CurrencyInput.tsx` | Render + formato AR$, onChange con valor parseado, validación de input | ~6 |
| `src/components/ui/FilterPills.tsx` | Render pills, click toggle, prop activo | ~5 |
| `src/components/ui/FormattedDate.tsx` | Render con fecha válida, fallback con `null`/inválido, formatos custom | ~5 |
| `src/components/ui/SearchInput.tsx` | Render + onChange — leer primero por si tiene debounce | ~4 |
| `src/components/ui/EmptyState.tsx` | Render props (title, description, icon, action) | ~4 |
| `src/components/ui/Skeleton.tsx` | Render con clase CSS, prop `className` y `style` mergeados | ~3 |

### Tier 5 — Factories internas (SKIP)

| Archivo | Razón de skip |
|---|---|
| `src/lib/hooks/crudHooksFactory.ts` | Factory cubierto indirectamente por todos los hooks que genera (useClientes, useRubros, useProveedores, etc.) |
| `src/lib/hooks/queryKeysFactory.ts` | Idem |

---

## Ejecución (decisión del usuario)

**Alcance**: Tier 1 + 2 + 3 + 4 (todo excepto Tier 5).
**Commit**: 1 solo commit grande al final.
**Orden de trabajo**: por tier (T1 → T2 → T3 → T4) para que si algo se complica podemos parar y commitar lo hecho.

**Totales**:
- Tier 1: 7 archivos / ~66 casos
- Tier 2: 11 archivos / ~43 casos
- Tier 3: 7 archivos / ~37 casos
- Tier 4: 7 archivos / ~33 casos
- **Gran total: 32 archivos nuevos / ~179 casos**

Más realista incluyendo casos no estimados (edge cases): **~200 tests nuevos**.

---

## Convenciones aplicadas (de los commits previos)

1. **mockFactura** completo (con `letra` y `puntoVentaNro`) — copiar del existente en [src/lib/api/__tests__/facturas.test.ts](../../src/lib/api/__tests__/facturas.test.ts)
2. **Mock de ModalFrame** en tests de modales para aislar — copiar pattern de [ReintentarCAEModal.test.tsx](../../src/components/facturas/__tests__/ReintentarCAEModal.test.tsx)
3. **Mock de hooks de mutation** con `mockImplementation` para simular onSuccess/onError — pattern de `ReintentarCAEModal.test.tsx`
4. **`makeWrapper()`** para tests de hooks de React Query — pattern de [useFacturas.test.ts](../../src/lib/__tests__/useFacturas.test.ts)
5. **`describe` por sub-feature** (ej. "estado cerrado", "apertura", "Aplicar/Limpiar") — pattern de [MultiSelectDropdown.test.tsx](../../src/components/shared/__tests__/MultiSelectDropdown.test.tsx)

---

## Archivos críticos (rutas para referencia)

### Componentes a testear (Tier 1)
- [src/components/shared/ModalFrame.tsx](../../src/components/shared/ModalFrame.tsx)
- [src/components/facturas/FacturasTable.tsx](../../src/components/facturas/FacturasTable.tsx)
- [src/components/facturas/FacturaDetalleView.tsx](../../src/components/facturas/FacturaDetalleView.tsx)
- [src/components/facturas/AsociarClienteModal.tsx](../../src/components/facturas/AsociarClienteModal.tsx)
- [src/components/facturas/AsociarClienteButton.tsx](../../src/components/facturas/AsociarClienteButton.tsx)
- [src/components/reportes/DateRangePicker.tsx](../../src/components/reportes/DateRangePicker.tsx)
- [src/components/reportes/ReportesTable.tsx](../../src/components/reportes/ReportesTable.tsx)

### Hooks a testear (Tier 2)
- [src/lib/hooks/useTiposComprobante.ts](../../src/lib/hooks/useTiposComprobante.ts)
- [src/lib/hooks/useCombos.ts](../../src/lib/hooks/useCombos.ts)
- [src/lib/hooks/useApiThemes.ts](../../src/lib/hooks/useApiThemes.ts)
- [src/lib/hooks/useFacturaImprimible.ts](../../src/lib/hooks/useFacturaImprimible.ts)
- [src/lib/hooks/useBarcodeScanner.ts](../../src/lib/hooks/useBarcodeScanner.ts)
- [src/lib/hooks/useFocusTrap.ts](../../src/lib/hooks/useFocusTrap.ts)

### APIs a testear (Tier 2)
- [src/lib/api/tipos-comprobante.ts](../../src/lib/api/tipos-comprobante.ts)
- [src/lib/api/caja-turnos.ts](../../src/lib/api/caja-turnos.ts)
- [src/lib/api/cajas.ts](../../src/lib/api/cajas.ts)
- [src/lib/api/combos.ts](../../src/lib/api/combos.ts)
- [src/lib/api/themes.ts](../../src/lib/api/themes.ts)

### Componentes shared simples (Tier 3)
- [src/components/shared/MetricCard.tsx](../../src/components/shared/MetricCard.tsx)
- [src/components/shared/ConfirmDialog.tsx](../../src/components/shared/ConfirmDialog.tsx)
- [src/components/shared/Breadcrumb.tsx](../../src/components/shared/Breadcrumb.tsx)
- [src/components/shared/Sidebar.tsx](../../src/components/shared/Sidebar.tsx)
- [src/components/shared/MovimientosStockPage.tsx](../../src/components/shared/MovimientosStockPage.tsx)
- [src/components/facturas/TicketFactura.tsx](../../src/components/facturas/TicketFactura.tsx)
- [src/components/facturas/TicketFacturaModal.tsx](../../src/components/facturas/TicketFacturaModal.tsx)

### UI primitives (Tier 4)
- [src/components/ui/StatusBadge.tsx](../../src/components/ui/StatusBadge.tsx)
- [src/components/ui/CurrencyInput.tsx](../../src/components/ui/CurrencyInput.tsx)
- [src/components/ui/FilterPills.tsx](../../src/components/ui/FilterPills.tsx)
- [src/components/ui/FormattedDate.tsx](../../src/components/ui/FormattedDate.tsx)
- [src/components/ui/SearchInput.tsx](../../src/components/ui/SearchInput.tsx)
- [src/components/ui/EmptyState.tsx](../../src/components/ui/EmptyState.tsx)
- [src/components/ui/Skeleton.tsx](../../src/components/ui/Skeleton.tsx)

---

## Verificación

Durante el trabajo de cada tier, correr solo los tests nuevos:
```bash
npx jest --testPathPatterns="<patterns>" --no-coverage
```

Al final, full suite + typecheck (pre-commit hook ya lo hace):
```bash
npm run test:ci
```

El CI valida coverage con `--coverage`. Apuntamos a mantener pass-rate 100% y subir cobertura global ~25-30 puntos absolutos al sumar los 4 tiers.

---

## Notas de implementación importantes

1. **No leer files de a uno** — leer en paralelo (3-4 por mensaje) para acelerar. El patrón ya está establecido, sólo necesitamos confirmar la firma del componente.
2. **Skip si el componente no compila bien sin mocks pesados** — si un componente requiere context providers complejos no triviales (ej. NextJS router), considerar si el ROI vale.
3. **Para Sidebar, mockear el auth store** — `jest.mock('@/store/useAuthStore')`.
4. **Para Breadcrumb y otros que usen `usePathname`** — `jest.mock('next/navigation')`.
5. **Para FacturasTable** — mockear `useHandleAnularFactura` que ya usa `confirm()` y `alert()`. Mockear también `window.confirm`/`window.alert`.
