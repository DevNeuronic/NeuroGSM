# Auditoría de cobertura E2E — Puma POS

Aplicando metodología senior-qa: cross-layer + risk-based prioritization.
Última revisión: 2026-05-08.

---

## TL;DR

**El gap más serio:** ningún test E2E verifica el contrato POS → Facturas.
Si el backend dejara de generar facturas tras un cobro, la suite no lo detectaría.

**Estadísticas:**
- 12 spec files E2E, ~131 tests
- 78 archivos de unit tests (Jest)
- 12 routes admin + 7 routes POS
- **5 flujos críticos del negocio sin test E2E**

---

## 1. Mapa de routes vs cobertura

### POS (`src/app/(app)/pos/`)

| Route | Spec E2E | Estado |
|---|---|---|
| `/pos` (venta) | `pos.spec.ts` | ✅ |
| `/pos/apertura` | `pos-apertura-cierre.spec.ts` | ✅ |
| `/pos/cierre` | `pos-apertura-cierre.spec.ts` | ✅ |
| `/pos/historial` | `pos-historial-reportes.spec.ts` | ✅ |
| `/pos/reportes` | `pos-historial-reportes.spec.ts` | ✅ |
| `/pos/clientes` | — | ❌ |
| `/pos/servicios` | — | ❌ |

### Admin (`src/app/(app)/admin/`)

| Route | Spec E2E | Estado |
|---|---|---|
| `/admin/inventory` | `admin-inventory.spec.ts` | ✅ |
| `/admin/inventory/combos` | `admin-inventory.spec.ts` | 🟡 smoke |
| `/admin/stock` | `admin-stock.spec.ts` | 🟡 read-only |
| `/admin/stock/movimientos` | `admin-stock.spec.ts` | 🟡 read-only |
| `/admin/clientes` | `admin-clientes.spec.ts` | ✅ |
| `/admin/clientes/[id]/cuenta-corriente` | `admin-clientes.spec.ts` | 🟡 |
| `/admin/facturas` | `admin-facturas.spec.ts` | 🟡 lectura solamente |
| `/admin/facturas/[id]` | `admin-facturas.spec.ts` | 🟡 |
| `/admin/pagos` | `admin-facturas.spec.ts` | 🟡 smoke |
| `/admin/compras` | `admin-compras.spec.ts` | ✅ |
| `/admin/usuarios` | `admin-usuarios.spec.ts` | ✅ |
| `/admin/sucursales` | `admin-usuarios.spec.ts` | ✅ |
| `/admin/terminales` | `admin-usuarios.spec.ts` | ✅ |
| `/admin/suppliers` | `admin-suppliers.spec.ts` | ✅ |
| `/admin/listas-precios` | `admin-listas-precios.spec.ts` | 🟡 |
| `/admin/categories` | — | ❌ |

---

## 2. Cobertura por capa (test pyramid)

| Capa | Cobertura | Notas |
|---|---|---|
| **Unit (jest)** | ~95% lines según commit history | 103 errores TS pre-existentes en mocks (ver TECH_DEBT) |
| **Integration (jest + RTL)** | Buena en hooks y componentes | Mocks desactualizados afectan confiabilidad |
| **E2E (Playwright)** | UI-only, sin verificación cross-módulo | Falta el "círculo cerrado" POS → Facturas → Pagos |

---

## 3. Gaps por severidad

### 🔴 CRÍTICO (bloqueantes para producción)

| # | Gap | API afectada | Riesgo |
|---|---|---|---|
| 1 | **Generación de factura tras cobro POS** no verificada end-to-end | `createFactura` | Vendés sin facturar y nadie se entera; problema fiscal AFIP |
| 2 | **Anular factura** no probado E2E | `anularFactura` | Anulaciones no propagan al stock; doble venta del mismo ítem |
| 3 | **Decremento de stock al vender** no verificado | `createVenta` + stock | Sobreventa silenciosa; descuadre con inventario físico |
| 4 | **Registrar pago contra factura** no probado E2E | `createPago` | Cuentas por cobrar inconsistentes; cliente paga 2 veces |
| 5 | **Cuenta corriente del cliente** sin verificación de saldos | facturas + pagos | Saldo falso; el cliente debe lo que no debe |

### 🟠 IMPORTANTE (riesgo medio)

| # | Gap | Por qué importa |
|---|---|---|
| 6 | **Ajuste manual de stock** (entrada/salida) sin test E2E | Operación más sensible del módulo de stock; toca contabilidad |
| 7 | **Selector de tipo de comprobante** no verifica que el backend cree el tipo correcto | Factura A vs Ticket = impacto fiscal |
| 8 | **POS Servicios** (reimprimir, anular última venta) sin tests | Funcionalidad usada por cajeros varias veces al día |
| 9 | **Combos**: vender un combo, verificar decremento de productos hijos | Stock inconsistente sin que nadie lo note |
| 10 | **Importar lista de precios** no verifica que los precios queden aplicados | El POS sigue cobrando precios viejos |

### 🟡 NICE-TO-HAVE

| # | Gap |
|---|---|
| 11 | `/admin/categories` no tiene spec |
| 12 | Reset de password de usuario |
| 13 | Reportes: export CSV/PDF si existe |
| 14 | Edición de producto (solo se prueba navegación al form) |

---

## 4. Top 5 tests a agregar (prioridad ejecución)

### #1 — Generación de factura E2E (LO QUE PEDISTE)

**Archivo nuevo:** `e2e/factura-generation.spec.ts`

**Intent:**
> Después de un cobro POS con tipo "Factura A", verificar que la factura
> aparece en `/admin/facturas` con estado CONFIRMADA, monto correcto y
> los items vendidos.

**Por qué:** sin este test, el contrato POS↔Facturas vive en producción
sin red de seguridad. Es el bug fiscal más caro que puede tener un POS.

---

### #2 — Decremento de stock al vender

**Archivo:** sumar al `e2e/pos.spec.ts` o nuevo `e2e/stock-integrity.spec.ts`

**Intent:**
> Capturar stock actual de un producto → vender 1 unidad vía POS →
> verificar en `/admin/stock` que el stock decrementó en exactamente 1.

**Por qué:** sobrevender es el problema #1 de POS mal implementados.

---

### #3 — Anulación de factura con devolución de stock

**Archivo:** `e2e/factura-generation.spec.ts` (tests siguientes al #1)

**Intent:**
> Vender → factura confirmada → anular desde admin → verificar
> estado ANULADA + stock devuelto + pago revertido si existía.

**Por qué:** anulaciones mal implementadas duplican stock o lo pierden.
Devoluciones reales pasan todos los días en un comercio.

---

### #4 — Registrar pago contra factura

**Archivo nuevo:** `e2e/pagos.spec.ts`

**Intent:**
> Crear factura (vía cobro POS o seed) → ir a `/admin/pagos` → registrar
> un pago vinculado a esa factura → verificar que la factura aparece
> como pagada y el saldo del cliente bajó.

**Por qué:** hoy `/admin/pagos` solo tiene un smoke test. Si los pagos no
se atan correctamente a facturas, contabilidad explota a fin de mes.

---

### #5 — Cuenta corriente: saldo refleja facturas + pagos

**Archivo:** sumar a `e2e/admin-clientes.spec.ts`

**Intent:**
> Para un cliente con facturas y pagos preexistentes, navegar a su cuenta
> corriente y verificar que el saldo mostrado = sum(facturas) − sum(pagos).
> O bien: registrar una factura, después un pago parcial, y verificar que
> el saldo se actualiza correctamente.

**Por qué:** una cuenta corriente errónea es la causa #1 de disputas con
clientes. El saldo es el dato más mirado del módulo.

---

## 5. Esfuerzo estimado

| Tarea | Tiempo |
|---|---|
| Test #1 (Factura E2E) | 2-3 hs |
| Test #2 (Stock E2E) | 1-2 hs |
| Test #3 (Anulación) | 2-3 hs |
| Test #4 (Pagos) | 2-3 hs |
| Test #5 (Cuenta corriente) | 1-2 hs |
| **Total top 5** | **~10-13 hs** |

Ojo: muchos de estos tests requieren **data semilla en staging** (productos
con stock, facturas previas, clientes con saldo). Hoy 21 tests están skipped
porque staging no tiene productos con stock > 0. Antes de escribir estos
tests vale la pena coordinar con el equipo backend para tener data fija.

---

## 6. Conclusión

**Recomendación inmediata:** agregar el test #1 (Factura E2E) **antes**
del go-live on-prem. El resto se puede priorizar en sprints siguientes
según criticidad operativa.

**Test #1 no es opcional para un POS de retail.** Es la diferencia entre
"sé que estoy facturando bien" y "ojalá esté facturando bien".
