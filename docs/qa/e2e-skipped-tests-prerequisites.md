# E2E Tests Skipped - Prerequisitos para que pasen

## Resumen

De 71 tests nuevos/extendidos, 31 se skipean por falta de precondiciones en el entorno.
Todos los skips son intencionales (graceful) — no hay failures.

---

## Tests skipped por categoria

### Sin turno activo (14 tests)

El cajero no tiene caja abierta. Afecta:

| Spec | Tests | Que necesitan |
|---|---|---|
| `pos-cierre-completo.spec.ts` | 7 | Turno activo para ver formulario de arqueo |
| `pos-venta-cliente.spec.ts` | 3 | Turno activo para acceder a grilla de productos |
| `pos-anular-venta.spec.ts` | 4 de 5 | Ventas en el turno actual |

**Solucion:** Abrir caja desde `/pos/apertura` con el cajero antes de correr estos tests.

---

### Sin combos configurados (4 tests)

El localStorage `puma_combos` esta vacio.

| Spec | Tests | Que necesitan |
|---|---|---|
| `pos-combos.spec.ts` | 4 | Al menos 1 combo creado en Admin > Inventario > Combos |

**Solucion:** Crear un combo desde `/admin/inventory?tab=combos` (se guarda en localStorage).

---

### Sin promociones configuradas (2 tests)

El localStorage `puma_promociones` esta vacio.

| Spec | Tests | Que necesitan |
|---|---|---|
| `pos-promociones.spec.ts` | 2 de 3 | Al menos 1 promo NxM configurada |

**Solucion:** Crear una promocion NxM desde la UI de admin (se guarda en localStorage).

---

### Sin facturas confirmadas en staging (3 tests)

No hay facturas con status CONFIRMADA disponibles.

| Spec | Tests | Que necesitan |
|---|---|---|
| `admin-facturas.spec.ts` (Anular) | 3 | Al menos 1 factura CONFIRMADA |

**Solucion:** Completar una venta desde POS (genera factura confirmada automaticamente).

---

### Sin ordenes de compra en staging (8 tests)

No hay ordenes en los distintos estados requeridos.

| Spec | Tests | Que necesitan |
|---|---|---|
| `admin-compras.spec.ts` (Transiciones) | 4 | Ordenes en Borrador, Enviadas y Recibidas |
| `admin-compras.spec.ts` (Detalle) | 3 | Al menos 1 orden existente |
| `admin-compras.spec.ts` (Crear) | 1 | Proveedores y productos cargados |

**Solucion:** Crear ordenes de compra desde `/admin/compras/nueva` y avanzar su estado.

---

## Pasos para desbloquear TODOS los tests

Ejecutar en orden:

1. **Crear proveedor** en `/admin/suppliers` (si no hay)
2. **Crear producto** en `/admin/inventory` (si no hay con stock)
3. **Crear combo** en `/admin/inventory?tab=combos`
4. **Crear promo NxM** desde admin (asociar a un producto)
5. **Crear orden de compra** en `/admin/compras/nueva` y transicionar estados
6. **Abrir turno** en `/pos/apertura` (terminal + fondo fijo)
7. **Realizar 1 venta** desde `/pos` (genera factura confirmada)
8. **Correr tests:**
   ```bash
   npx playwright test e2e/ --reporter=html
   ```

---

## Notas

- Los tests estan disenados para ser **resilientes**: si no hay datos, se skipean en vez de fallar.
- Esto permite correrlos en CI sin setup previo (reportan skip, no failure).
- Para CI completo, considerar un script de **seed** que prepare el entorno antes de los tests.
- Los tests que SI pasan sin precondiciones (40 de 71) cubren: admin-categories CRUD, admin-facturas listado/filtros/pagos, pos-servicios smoke, y verificaciones basicas.
