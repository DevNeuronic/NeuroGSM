# Plan v2 — Ampliar cobertura de tests (Tier A + B)

> Continuación del plan v1 (`docs/qa/plan-ampliar-cobertura-tests.md`, commit `84bd5e5`). Branch: `chore/ampliar-cobertura-tests-v2` (basada en `dev`).

## Baseline (al iniciar v2)

- **109 suites / 1119 tests** todos pasando
- **Statements 89.9% / Branches 77.55% / Functions 87.21% / Lines 91.81%**

## Objetivo

Subir **branches del 77% al ≥85%** atacando hooks y APIs con cobertura baja. No tocar pages, e2e ni componentes (esos están en eventual Tier C/D/E).

## Estado de ejecución

### Tier A — Branches faltantes en hooks (en curso)

| Hook | Estado | Tests sumados | Cobertura inicial → objetivo |
|---|---|---|---|
| `useMetodosPago.ts` | ✅ Hecho | +4 (mutations Create/Update con resolve/reject) | stmts 28% → 100% / funcs 14% → 100% |
| `useCombos.ts` | ✅ Hecho | +3 (`useCostoTotalCombo` con/sin costo, productoId null) | branches 0% → ~100% |
| `useStock.ts` | ✅ Hecho | +6 (`useDeleteDeposito`, `useTransferencias` ±filtros, `useTransferencia` id null, `useCreateTransferencia`, `useValorInventario` con params) | branches 0% → ~100% |
| `useClientes.ts` | ⏳ Pendiente | error paths | branches 0% |
| `useFacturas.ts` | ⏳ Pendiente | `useReintentarCAE`, `useInfiniteFacturas`, `useAnularFactura` (carrito) | branches 59% |
| `useCheckout.ts` | ⏳ Pendiente | error de pago, validación métodos | branches 75% |

### Tier B — Branches faltantes en APIs (pendiente)

| API | Cobertura branches | Foco |
|---|---|---|
| `productos.ts` | 58% | filtros opcionales, paths 164-210 |
| `reportes-v2.ts` | 67% | params undefined, paths 142, 178 |
| `clientes.ts` | 73% | error paths 70-72, 96-101 |
| `cajas.ts` | 68% | branches no cubiertas |
| `usuarios.ts` | 62% | branches 53-126 |
| `stock.ts` | 69% | branches 259-292 |
| `sucursales.ts` | 65% | branches de filtros |
| `metodos-pago.ts` | 72% | branch 22 |

## Convenciones aplicadas

- **`makeWrapper()`** local en cada test con `QueryClient` (retry: false en queries y mutations).
- **`jest.mock('@/lib/api/<x>')`** + cast a `jest.Mocked<typeof api>` para los hooks.
- Para verificar `isSuccess`/`isError` después de mutaciones, usar **`await waitFor(...)`** — los estados de React Query no se actualizan sincrónicamente tras `mutateAsync`.
- Para `mutationFn` pasada por referencia (`mutationFn: createX`), `toHaveBeenCalledWith` ve también el contexto de mutación — usar **`mock.calls[0][0]`** para verificar solo el primer arg, o `expect.objectContaining(...)`.
- En `useCostoTotalCombo` (usa `useQueries`), esperar el **resultado calculado** (`costoTotal`/`costosPorComponente`), no `isLoading` — las subqueries terminan después de la query padre.

## Cómo retomar

1. Branch actual: `chore/ampliar-cobertura-tests-v2` (sin commits aún — work in progress en working dir).
2. Tests creados (sin commitear todavía):
   - `src/lib/__tests__/useMetodosPago.test.ts` (4 tests nuevos)
   - `src/lib/__tests__/useCombos.test.ts` (3 tests nuevos)
   - `src/lib/__tests__/useStock.test.ts` (6 tests nuevos)
3. Próximo paso: continuar con `useClientes.test.ts` siguiendo los patterns documentados arriba.

Para ver el estado: `npx jest src/lib/__tests__/{useMetodosPago,useCombos,useStock}.test.ts --no-coverage`
