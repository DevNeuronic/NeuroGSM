# Deuda técnica conocida

Lista de cosas que sabemos que están mal pero no bloquean operación.
Cuando alguien tenga tiempo libre, se atacan de acá.

---

## 🔴 103 errores TypeScript en archivos de test

**Estado:** los archivos quedan excluidos de `tsc --noEmit` vía
[`tsconfig.typecheck.json`](../../tsconfig.typecheck.json) para no bloquear CI.
Jest los corre y pasan en runtime — el problema es **solo** que los tipos
de los mocks dejaron de coincidir con los DTOs reales.

**Impacto:** ninguno en producción. Los tests dan green en CI. Los errores TS
solo aparecen si corrés `tsc --noEmit` sin el config de typecheck.

**Categorías de errores:**

| Patrón | Cantidad | Ejemplo | Fix típico |
|---|---|---|---|
| Cast directo a `jest.Mock` con zustand stores | ~15 | `useAuthStore as jest.Mock` | Cambiar a `useAuthStore as unknown as jest.Mock` |
| Mock objects con campos viejos | ~80 | `{ username, password, nombre, rol }` cuando el DTO ahora es `{ email, apellido, ... }` | Actualizar el mock al DTO actual |
| `@testing-library/user-event` no instalado | 4 | `Cannot find module '@testing-library/user-event'` | `npm i -D @testing-library/user-event` |
| Tipos cambiados en hooks (id `string` → `number`) | ~5 | `useUsuario('u1')` cuando ahora espera `number` | Cambiar el mock a `useUsuario(1)` |

**Archivos afectados (29):**

- `src/components/admin/__tests__/{AdminGuard,Sidebar,Topbar}.test.tsx`
- `src/components/pos/__tests__/{CartPanel,ClienteSelector,Header,POSModals,POSSidebar,PaymentModal,TurnoDropdown}.test.tsx`
- `src/components/pos/modals/__tests__/{CheckoutSuccessModal,MovimientoCajaModal,SearchModal}.test.tsx`
- `src/components/shared/__tests__/ClienteModal.test.tsx`
- `src/lib/__tests__/{useCombos,useMetodosPago,useProveedores,useRubros,useSucursales,useTerminales,useUsuarios}.test.ts`
- `src/lib/api/__tests__/{metodos-pago,productos,proveedores,reportes,rubros,sucursales,terminales,usuarios}.test.ts`

**Cómo verlos:** correr `npx tsc --noEmit` (sin el `-p tsconfig.typecheck.json`)
y se listan los 103.

**Estimación de fix:** ~3-5 hs de trabajo enfocado. No requiere cambiar lógica,
solo alinear mocks con tipos.

**Cuando se complete:** eliminar las exclusiones de `tsconfig.typecheck.json`
y correr `tsc --noEmit` directo sin config separado.

---

---

## 🟠 175 warnings de ESLint pendientes

**Estado:** reglas bajadas a `warn` en [`eslint.config.mjs`](../../eslint.config.mjs)
para no bloquear CI. El lint sale en 0 pero deja warnings visibles.

**Impacto:** ninguno en runtime; solo ruido en consola y deuda de calidad.

**Reglas downgradeadas y categorías de violación:**

| Regla | ~Cantidad | Qué arreglar |
|---|---|---|
| `@typescript-eslint/no-explicit-any` | ~100 | Tipar correctamente los `any` (DTOs, callbacks, mocks) |
| `@typescript-eslint/no-require-imports` | ~16 | Cambiar `require(...)` por `import` ESM |
| `react/no-unescaped-entities` | ~6 | Escapar comillas en JSX (`'` → `&apos;`) |
| `react/display-name` | ~5 | Agregar `Component.displayName = '...'` |
| `react-hooks/set-state-in-effect` | varias | Refactorizar effects que llaman setState innecesariamente |
| `react-hooks/purity` | 4 | Reemplazar `Math.random()` en render por `useMemo`/state |

**Cómo verlos:** `pnpm run lint`.

**Estimación de fix:** ~4-6 hs. La mayoría son `no-explicit-any` (mecánico).

**Cuando se complete:** subir cada regla de vuelta a `error` en
`eslint.config.mjs` y eliminar la sección de overrides.

---

---

## 🔴 12 tests E2E críticos sin implementar

**Estado:** plan completo en [`e2e/TEST_PLAN.md`](../e2e/TEST_PLAN.md). El test #1
([`e2e/factura-generation.spec.ts`](../../e2e/factura-generation.spec.ts)) está
escrito pero **desactivado con `test.skip`** — el flujo completo (4 fases, 2
contextos de browser) tarda >3 min y supera el timeout. Reactivar tras:
optimizar latencia de staging, extraer helpers compartidos, o subir timeout.

**Impacto:** flujos core del negocio (facturación, stock, pagos, cuenta corriente)
no tienen verificación end-to-end. Si el backend cambia comportamiento, la
suite no lo detecta. **Bloqueante para el go-live on-prem.**

**Tests pendientes (orden de prioridad):**

### Críticos — antes del go-live (~3-4 hs reales)

| # | Spec | Verifica | Esfuerzo |
|---|---|---|---|
| 2 | `e2e/stock-integrity.spec.ts` | Vender N unidades decrementa stock en N | ~45 min |
| 3 | `e2e/factura-generation.spec.ts` (sumar) | Anular factura → estado ANULADA + stock devuelto + pago revertido | ~30 min |
| 4 | `e2e/pagos.spec.ts` | Registrar pago contra factura pendiente actualiza saldo | ~1 hs |
| 5 | `e2e/admin-clientes.spec.ts` (sumar) | Cuenta corriente: saldo = facturas − pagos | ~45 min |

### Importantes — primer mes post-deploy (~12 hs)

| # | Spec | Verifica |
|---|---|---|
| 6 | `e2e/stock-ajuste.spec.ts` | Ajuste manual entrada/salida actualiza stock y movimientos |
| 7 | `e2e/factura-generation.spec.ts` (sumar) | Tipo de comprobante (Ticket / Factura A / B) se respeta en el backend |
| 8 | `e2e/pos-servicios.spec.ts` | Reimprimir y anular última venta funcionan |
| 9 | `e2e/combo-stock.spec.ts` | Vender combo decrementa stock de productos hijos |
| 10 | `e2e/admin-listas-precios.spec.ts` (sumar) | Importar Excel actualiza precios visibles en POS |

### Nice-to-have — backlog (~4 hs)

| # | Spec | Verifica |
|---|---|---|
| 11 | `e2e/admin-categories.spec.ts` | CRUD de categorías |
| 12 | `e2e/admin-usuarios.spec.ts` (sumar) | Reset de password permite login con la nueva |
| 13 | `e2e/admin-inventory.spec.ts` (sumar) | Editar producto persiste cambios |

**Pre-requisito:** extraer helpers compartidos a `e2e/helpers/seed.ts`
(crearDepositoDefault, crearProductoConStock, cobrarPrimerProducto, etc.)
para no duplicar lógica entre los 12 specs.

**Estimación total:** ~20 hs reales (si lo hace alguien con contexto del proyecto;
~27 hs en el plan original que es más conservador).

**Cuando se complete:** mover detalle a `docs/e2e/` como histórico y dejar acá
una nota "✅ resuelto el YYYY-MM-DD".

---

## 📋 Plantilla para nueva entrada

```markdown
## 🔴 / 🟠 / 🟢  Título descriptivo

**Estado:** dónde está el workaround.
**Impacto:** qué efecto tiene en prod / en dev.
**Fix:** qué hay que hacer.
**Estimación:** cuánto cuesta.
```
