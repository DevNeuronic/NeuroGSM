# Plan de Tests — Jest + Playwright

**Fecha de análisis:** 2026-05-07
**Proyecto:** `c:\dev\puma` (Next.js 16 + React 19 + Jest + Playwright + MSW + React Query + Zustand)
**Generado por:** Análisis previo en conversación con Claude Code

---

## Skills a usar (instaladas via marketplace `claude-code-skills`)

Bundle instalado: `engineering-skills@claude-code-skills` v2.2.3
Ubicación: `C:\Users\usuario\.claude\plugins\cache\claude-code-skills\engineering-skills\2.2.3\`
Scope: project (`C:\dev\puma`)

| Skill | Para qué la uso | Path |
|-------|-----------------|------|
| **`senior-qa`** | Generar tests Jest (RTL) para componentes/hooks/stores, scaffold Playwright desde rutas Next, mocks MSW, análisis LCOV | `skills/senior-qa/` |
| **`playwright-pro`** | E2E con sub-skills `init`, `generate`, `coverage`, `fix`, `migrate`, `pw`, `report`, `review` | `playwright-pro/` |
| **`tdd-guide`** | Workflow red-green-refactor general | `skills/tdd-guide/` |
| **`api-test-suite-builder`** (opcional, bundle `engineering-advanced-skills`) | Tests de API routes Next (login/logout/proxy) — adaptar a Jest porque genera Vitest | no instalada aún |

**Cómo invocarlas:** mencionar en el prompt el nombre de la skill o frases clave que disparan su descripción (ej: *"generá tests Jest para X"* dispara `senior-qa`; *"e2e test the checkout flow"* dispara `playwright-pro`).

---

## Estado actual de tests

### Tests Jest existentes (8 archivos)
- [src/store/__tests__/useUIStore.test.ts](../src/store/__tests__/useUIStore.test.ts)
- [src/store/__tests__/useCartStore.test.ts](../src/store/__tests__/useCartStore.test.ts)
- [src/lib/__tests__/mock-data.test.ts](../src/lib/__tests__/mock-data.test.ts)
- [src/lib/__tests__/mock-data-compras.test.ts](../src/lib/__tests__/mock-data-compras.test.ts)
- [src/lib/__tests__/msw-handlers.test.ts](../src/lib/__tests__/msw-handlers.test.ts)
- [src/lib/__tests__/useCheckout.test.ts](../src/lib/__tests__/useCheckout.test.ts)
- [src/lib/__tests__/usePOSHotkeys.test.ts](../src/lib/__tests__/usePOSHotkeys.test.ts)
- [src/lib/__tests__/useProductSearch.test.ts](../src/lib/__tests__/useProductSearch.test.ts)

### Tests Playwright existentes (2 archivos)
- [e2e/admin-compras.spec.ts](../e2e/admin-compras.spec.ts)
- [e2e/pos.spec.ts](../e2e/pos.spec.ts)

### Configuración
- [jest.config.mjs](../jest.config.mjs) — usa `next/jest`, `jsdom`, alias `@/` → `src/`, ignora `e2e/`
- [playwright.config.ts](../playwright.config.ts) — chromium only, baseURL `http://localhost:3000`, `webServer: npm run dev`
- [jest.setup.ts](../jest.setup.ts)

---

## Gaps detectados

### Jest

| Capa | Total | Testeados | **Faltantes** |
|------|------:|----------:|--------------:|
| API clients ([src/lib/api/](../src/lib/api/)) | 20 | 0 | **20** |
| Hooks React Query ([src/lib/hooks/](../src/lib/hooks/)) | 24 | 3 | **21** |
| Stores Zustand ([src/store/](../src/store/)) | 3 | 2 | **1** ([useAuthStore.ts](../src/store/useAuthStore.ts)) |
| Componentes ([src/components/](../src/components/)) | 25 | 0 | **25** |
| API routes ([src/app/api/](../src/app/api/)) | 4 | 0 | **4** |

#### API clients sin test (20)
`auth.ts`, `client.ts`, `clientes.ts`, `combos.ts`, `compras.ts`, `facturas.ts`, `listaPrecios.ts`, `metodos-pago.ts`, `pagos.ts`, `productos.ts`, `proveedores.ts`, `reportes.ts`, `rubros.ts`, `stock.ts`, `sucursales.ts`, `terminales.ts`, `turnos.ts`, `types.ts`, `usuarios.ts`, `ventas.ts`

#### Hooks sin test (21)
`useTurnos`, `useMetodosPago`, `useVentas`, `useReportes`, `useProveedores`, `useCompras`, `useSucursales`, `useUsuarios`, `useCuentaCorriente`, `useDebounce`, `useTerminales`, `useCombos`, `usePromociones`, `useFacturas`, `useClientes`, `useRubros`, `useCheckoutTrigger`, `useStock`, `useListaPrecios`, `useProductos`, `usePagos`

#### Componentes sin test (25)
**Admin:** `AdminGuard`, `ConfirmDeleteModal`, `Sidebar`, `Topbar`, `inventory/ComboProductPicker`, `inventory/PromocionSection`, `pagos/PagoModal`, `stock/AjusteStockModal`, `stock/NuevoDepositoModal`
**POS:** `CartPanel`, `ClienteSelector`, `Header`, `POSModals`, `Sidebar`, `TurnoDropdown`, `modals/CheckoutSuccessModal`, `modals/ConfirmCierreModal`, `modals/MovimientoCajaModal`, `modals/PaymentModal`, `modals/SearchModal`
**Providers/Shared/UI:** `providers/QueryProvider`, `providers/MSWProvider`, `shared/ClienteModal`, `shared/ClientesView`, `ui/SafeImage`

#### API routes sin test (4)
[src/app/api/auth/login/route.ts](../src/app/api/auth/login/route.ts), [src/app/api/auth/logout/route.ts](../src/app/api/auth/logout/route.ts), [src/app/api/debug-env/route.ts](../src/app/api/debug-env/route.ts), [src/app/api/proxy/[...path]/route.ts](../src/app/api/proxy/[...path]/route.ts)

### Playwright

Sólo 2 de ~30 rutas testeadas. Faltan:

**Auth:** `(auth)/login`
**Admin (15):** `inventory` (+ `new`, `edit/[id]`, `combos/new`, `combos/[id]/edit`), `clientes` (+ `[id]/cuenta-corriente`), `categories`, `usuarios`, `sucursales`, `terminales`, `facturas` (+ `[id]`), `pagos`, `listas-precios`, `stock` (+ `[depositoId]`, `movimientos`), `suppliers`
**POS (6):** `cierre`, `apertura`, `historial`, `reportes`, `clientes`, `servicios`

---

## Plan priorizado

### Fase 1 — Críticos (alto riesgo financiero/operativo)

Disparar con: *"usá `senior-qa` para generar tests Jest de los API clients críticos: ventas, facturas, pagos, compras, stock"*

1. **API clients críticos** (Jest + MSW):
   - `ventas.ts`, `facturas.ts`, `pagos.ts`, `compras.ts`, `stock.ts`, `auth.ts`, `client.ts`
2. **Hooks de mutación crítica** (Jest + RTL + React Query test utils):
   - `useVentas`, `useFacturas`, `usePagos`, `useCompras`, `useStock`, `useTurnos`
3. **Store faltante** (Jest):
   - `useAuthStore`
4. **API routes auth** (Jest + Next route handler testing):
   - `auth/login/route.ts`, `auth/logout/route.ts`, `proxy/[...path]/route.ts`
5. **E2E críticos** (Playwright — disparar con `playwright-pro`):
   - Login completo (login → redirect → logout)
   - POS flujo de venta completo (apertura → carga carrito → checkout → cierre)
   - Admin: factura — crear → confirmar con pagos → anular

### Fase 2 — Componentes con lógica de negocio

Disparar con: *"usá `senior-qa` para generar tests RTL de los componentes del POS"*

- POS: `CartPanel`, `PaymentModal`, `CheckoutSuccessModal`, `ConfirmCierreModal`, `MovimientoCajaModal`, `SearchModal`, `ClienteSelector`, `TurnoDropdown`
- Admin: `PagoModal`, `AjusteStockModal`, `NuevoDepositoModal`, `ComboProductPicker`, `PromocionSection`, `ConfirmDeleteModal`, `AdminGuard`
- Shared: `ClienteModal`, `ClientesView`

### Fase 3 — Resto de hooks y API clients

- 14 hooks restantes (CRUD admin: clientes, productos, sucursales, etc.)
- 13 API clients restantes
- Componentes UI/layout (`Sidebar` x2, `Topbar`, `Header`, `POSModals`, `SafeImage`, providers)

### Fase 4 — Cobertura E2E completa

Disparar con: *"usá `playwright-pro` con sub-skill `coverage` para mapear rutas faltantes"* y luego *"usá `generate` para scaffold E2E de admin/inventory"*

- Admin: inventory (CRUD + combos), clientes (cuenta corriente), stock (depósitos + movimientos), suppliers, listas-precios (importar), facturas, pagos, usuarios, sucursales
- POS: apertura, cierre, historial, reportes

### Fase 5 — Coverage gates y CI

Disparar con: *"usá `senior-qa` para analizar cobertura LCOV y configurar threshold 80%"*

- Configurar thresholds en `jest.config.mjs` (statements/branches/lines/functions)
- Generar reporte de coverage y revisar gaps remanentes
- Agregar workflow CI que corra `npm test -- --coverage` y `npm run e2e`

---

## Notas técnicas

### Patrones a usar (validados en tests existentes)
- **MSW** para mockear el backend en hooks (ya hay setup en [src/lib/mocks/](../src/lib/mocks/))
- **`@testing-library/react`** + `@testing-library/jest-dom` para componentes
- **Wrapper con QueryProvider** para hooks de React Query (ver patrón en [useCheckout.test.ts](../src/lib/__tests__/useCheckout.test.ts))
- **Playwright `webServer`** ya configurado — los E2E levantan `npm run dev` solos

### Detalles del proxy
[src/app/api/proxy/[...path]/route.ts](../src/app/api/proxy/[...path]/route.ts) actúa de proxy hacia el backend real — los tests Jest deben mockearlo o testear sólo el shape de request/response. Para integración real usar Playwright con MSW desactivado (o backend de staging).

### Auth en Playwright
Para evitar repetir login en cada test, configurar `storageState` en [playwright.config.ts](../playwright.config.ts) con un setup project que loguee una vez y guarde la sesión.

---

## Comando rápido para retomar en sesión nueva

> "Leé `docs/plan-tests-jest-playwright.md` y arrancamos por la Fase 1. Usá la skill `senior-qa` para generar tests Jest de los API clients críticos empezando por `ventas.ts`."
