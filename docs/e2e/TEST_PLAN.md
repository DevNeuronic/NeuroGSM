# Plan de tests E2E faltantes — Puma POS

Plan ejecutable de los tests que faltan, aplicando metodología senior-qa.
Cada test es **self-contained**: el admin crea la data necesaria desde la UI
(no asumimos seed de staging). Convención de naming: nombres con timestamp
para evitar colisiones entre corridas.

---

## Patrón self-seeding compartido

Todos los tests siguen este esqueleto base:

```
1. Admin abre browser context limpio (loginAs admin)
2. Admin crea data necesaria con sufijo único (Date.now())
3. (si aplica) Cajero abre otro browser context limpio (loginAs cajero)
4. Cajero ejecuta acción
5. Admin (volviendo a su context) verifica resultado
6. Cleanup: nada — la data queda en staging con prefijo identificable para
   cleanup manual periódico
```

**Helpers a extraer en `e2e/helpers/seed.ts`:**

| Helper | Qué hace |
|---|---|
| `crearDepositoDefault(page, nombre)` | Modal nuevo depósito + checkbox default + submit |
| `crearProductoConStock(page, datos)` | Form `/admin/inventory/new` completo |
| `abrirCajaSiHaceFalta(page)` | Detecta apertura/ya-abierta y navega al POS |
| `cobrarPrimerProducto(page, opciones)` | F2 → buscar → Enter → Cobrar → método pago |
| `irADetalleUltimaFactura(page)` | Click en primera factura del listado |

Estos helpers se reutilizan entre los 10 tests planificados.

---

## Tests planificados

Cada uno indica: prioridad · spec file · seed · acciones · verificaciones · esfuerzo.

### 🔴 Test #1 — Factura: ciclo POS → Admin

**Estado:** ✅ Implementado en `e2e/factura-generation.spec.ts`.

| Item | Detalle |
|---|---|
| **Seed** | Admin crea depósito default + producto con stock=10 a $1000 |
| **Acción** | Cajero abre caja, vende 1 unidad con tipo "Factura A" |
| **Verificación** | En `/admin/facturas` aparece la factura, su detalle muestra el producto con el monto correcto y estado CONFIRMADA |
| **Esfuerzo** | 2 hs (hecho) |

---

### 🔴 Test #2 — Decremento de stock al vender

**Spec:** `e2e/stock-integrity.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Crear depósito + producto con stock inicial = 10 |
| **Acción** | Cajero vende 3 unidades del producto |
| **Verificación** | En `/admin/stock/[depositoId]` o `/admin/stock/movimientos`, el stock del producto es 7 y existe un movimiento de salida con cantidad 3 |
| **Edge case** | Intentar vender 11 (stock insuficiente) → cobro debe rechazar / mostrar warning |
| **Esfuerzo** | 2 hs |

---

### 🔴 Test #3 — Anular factura devuelve stock y revierte pago

**Spec:** sumar al `e2e/factura-generation.spec.ts` (mismo archivo, otro `test()`)

| Item | Detalle |
|---|---|
| **Seed** | Reutilizar setup del Test #1 (depósito + producto) |
| **Acción** | Cajero vende 2 unidades → admin anula desde el detalle de factura |
| **Verificación** | (a) factura pasa a estado ANULADA; (b) stock vuelve a 10; (c) si había pago, se revierte o queda marcado |
| **Riesgo si falla** | Stock fantasma; cliente pidió devolución y queda double-charged |
| **Esfuerzo** | 2 hs |

---

### 🔴 Test #4 — Registrar pago contra factura

**Spec:** `e2e/pagos.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Crear factura sin pagar (vía cobro POS con método "Cuenta Corriente" o equivalente que deje pendiente) |
| **Acción** | Admin va a `/admin/pagos`, registra un pago con monto = total de la factura, vinculado a esa factura |
| **Verificación** | En `/admin/facturas/[id]` la factura aparece como pagada; en `/admin/pagos` el pago aparece linkeado |
| **Edge case** | Pago parcial → factura queda con saldo |
| **Pre-requisito** | Confirmar con backend si "Cuenta Corriente" como medio de pago genera factura pendiente. Si no, alternativa: crear factura vía API directa (endpoint `createFactura` sin cobro) |
| **Esfuerzo** | 3 hs |

---

### 🔴 Test #5 — Cuenta corriente: saldo refleja facturas + pagos

**Spec:** sumar a `e2e/admin-clientes.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Crear cliente, crear factura a nombre de ese cliente (vía POS con cliente seleccionado), registrar pago parcial |
| **Acción** | Admin navega a `/admin/clientes/[id]/cuenta-corriente` |
| **Verificación** | Saldo mostrado = total_facturas − total_pagos. Lista muestra ambos movimientos en orden cronológico |
| **Edge case** | Cliente sin movimientos → saldo $0, "sin movimientos registrados" |
| **Esfuerzo** | 2 hs |

---

### 🟠 Test #6 — Ajuste manual de stock (entrada y salida)

**Spec:** `e2e/stock-ajuste.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Depósito + producto con stock 5 |
| **Acción** | (a) Admin registra entrada de 10 → stock debe ser 15. (b) Registra salida de 3 → stock debe ser 12 |
| **Verificación** | Stock actualizado y movimiento aparece en `/admin/stock/movimientos` con tipo correcto (ENTRADA/SALIDA), cantidad, motivo |
| **Edge case** | Salida mayor al stock disponible → error |
| **Esfuerzo** | 2 hs |

---

### 🟠 Test #7 — Tipos de comprobante (Ticket / Factura A / Factura B)

**Spec:** sumar a `e2e/factura-generation.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Producto con stock |
| **Acción** | Repetir el flujo de cobro 3 veces, una por cada tipo de comprobante |
| **Verificación** | En `/admin/facturas`, cada factura tiene el tipo correcto en su detalle. El número de comprobante sigue la secuencia esperada (B vs A vs Ticket) |
| **Riesgo si falla** | Implicancias fiscales: Factura A a consumidor final = sanción AFIP |
| **Esfuerzo** | 2 hs |

---

### 🟠 Test #8 — POS Servicios (reimprimir / anular última venta)

**Spec:** `e2e/pos-servicios.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Cajero hace una venta (Test #1 puede reusar setup) |
| **Acción** | Cajero va a `/pos/servicios`, prueba: (a) reimprimir el último ticket; (b) anular última venta |
| **Verificación** | (a) modal/alert de impresión aparece; (b) anular → factura ANULADA + stock devuelto |
| **Esfuerzo** | 2 hs |

---

### 🟠 Test #9 — Vender combo decrementa stock de productos hijos

**Spec:** `e2e/combo-stock.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | (a) Crear depósito; (b) crear 2 productos A y B con stock 10 c/u; (c) crear combo "A+B" en `/admin/inventory/combos/new` |
| **Acción** | Cajero vende 1 unidad del combo |
| **Verificación** | Stock de A = 9 y stock de B = 9. Factura tiene el combo como item |
| **Riesgo si falla** | Stock se descuadra silenciosamente con cada venta de combo |
| **Esfuerzo** | 3 hs |

---

### 🟠 Test #10 — Importar lista de precios actualiza precios en POS

**Spec:** sumar a `e2e/admin-listas-precios.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Crear producto con código `EXCEL-XX` y precio inicial $500. Generar archivo Excel programáticamente con `[code, price]` = `[EXCEL-XX, 1500]` |
| **Acción** | Admin importa el Excel desde `/admin/listas-precios`, confirma preview |
| **Verificación** | (a) `/admin/inventory` muestra producto con precio $1500; (b) cajero ve $1500 en POS al buscar el producto |
| **Esfuerzo** | 3 hs (hay que generar el Excel en el test) |

---

### 🟡 Test #11 — `/admin/categories` (sin spec hoy)

**Spec:** `e2e/admin-categories.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | — (CRUD propio) |
| **Acción** | Listar, crear, editar, eliminar categoría |
| **Verificación** | Cada operación se refleja en el listado y el sidebar muestra la entrada |
| **Esfuerzo** | 2 hs |

---

### 🟡 Test #12 — Reset de password de usuario

**Spec:** sumar a `e2e/admin-usuarios.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Crear usuario con password X |
| **Acción** | Admin resetea password a Y |
| **Verificación** | Logout admin → login con el usuario nuevo + password Y → debería entrar |
| **Esfuerzo** | 1 hs |

---

### 🟡 Test #13 — Edición de producto persiste cambios

**Spec:** sumar a `e2e/admin-inventory.spec.ts`

| Item | Detalle |
|---|---|
| **Seed** | Crear producto con descripción A y precio $100 |
| **Acción** | Editar a descripción B y precio $200 |
| **Verificación** | El listado muestra la descripción B y el precio $200; volver a entrar al edit muestra los nuevos valores |
| **Esfuerzo** | 1 hs |

---

## Resumen y priorización

| # | Test | Prioridad | Esfuerzo | Estado |
|---|---|---|---|---|
| 1 | Factura ciclo completo | 🔴 | 2 hs | ✅ Hecho |
| 2 | Decremento stock al vender | 🔴 | 2 hs | ⏳ Pendiente |
| 3 | Anular factura devuelve stock | 🔴 | 2 hs | ⏳ Pendiente |
| 4 | Registrar pago contra factura | 🔴 | 3 hs | ⏳ Pendiente |
| 5 | Cuenta corriente saldo | 🔴 | 2 hs | ⏳ Pendiente |
| 6 | Ajuste manual stock | 🟠 | 2 hs | ⏳ Pendiente |
| 7 | Tipos de comprobante | 🟠 | 2 hs | ⏳ Pendiente |
| 8 | POS Servicios | 🟠 | 2 hs | ⏳ Pendiente |
| 9 | Combo decrementa hijos | 🟠 | 3 hs | ⏳ Pendiente |
| 10 | Importar lista precios | 🟠 | 3 hs | ⏳ Pendiente |
| 11 | `/admin/categories` | 🟡 | 2 hs | ⏳ Pendiente |
| 12 | Reset password | 🟡 | 1 hs | ⏳ Pendiente |
| 13 | Edición producto | 🟡 | 1 hs | ⏳ Pendiente |
| | **Total críticos** | | **11 hs** | |
| | **Total importantes** | | **12 hs** | |
| | **Total nice-to-have** | | **4 hs** | |
| | **TOTAL** | | **~27 hs** | |

---

## Estrategia de implementación

### Sprint 1 (críticos, ~11 hs) — antes de go-live on-prem

Tests #1 a #5. Cubren el core fiscal y de inventario.
**Bloqueante para producción.**

### Sprint 2 (importantes, ~12 hs) — primer mes post-deploy

Tests #6 a #10. Cubren operativa diaria del cajero y admin.

### Sprint 3 (nice-to-have, ~4 hs) — backlog

Tests #11 a #13. Mejoras de cobertura.

---

## Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Cada corrida deja data en staging | Naming con timestamp + script de cleanup mensual (`pnpm e2e:cleanup`) |
| Tests lentos (cross-rol + I/O) | Subir timeout por test a 3 min. Correr en CI solo en PRs y main |
| Staging cae → todos los E2E fallan | Job e2e con `continue-on-error: false` pero con retry automático del workflow |
| Backend cambia contrato → tests rompen masivamente | Helpers centralizados en `e2e/helpers/` permiten arreglar en 1 lugar |
| Tests dependen unos de otros | Cada test crea SU propio depósito/producto; nunca comparte estado |

---

## Métricas a trackear

Una vez implementado el plan completo:

- **% de routes cubiertos por al menos 1 test E2E**: hoy ~85%, objetivo 100%.
- **% de operaciones de la API críticas con test E2E** (createFactura, anularFactura, createPago, ajusteStock): hoy ~20%, objetivo 100%.
- **Flaky rate**: tests que fallan intermitentemente. Objetivo <2%.
- **Tiempo total de la suite en CI**: hoy ~3 min. Objetivo <8 min al completar el plan.

---

## Próximos pasos sugeridos

1. **Extraer helpers compartidos** a `e2e/helpers/seed.ts` antes de escribir el Test #2 (evitar duplicar lógica del Test #1).
2. **Implementar Test #2 y #3** juntos (comparten setup similar de venta + verificación de stock).
3. **Coordinar con backend** para Test #4 — confirmar el método de pago "Cuenta Corriente" o equivalente.
4. **Script de cleanup periódico** en `deploy/scripts/cleanup-staging.sh` para borrar data E2E con prefijo `e2e-*`.
