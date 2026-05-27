# Plan: Mejora de Cobertura E2E - Puma POS

## Context

Actualmente hay **127 test cases** en 15 spec files, pero existen gaps importantes tanto en POS (cajero) como en Admin. El objetivo es cubrir todos los flujos críticos que faltan, priorizando por funcionalidad real (backend conectado) vs mocked/placeholder.

---

## Estado actual por feature

### Leyenda
- **REAL** = conectado a backend, se puede testear E2E completo
- **MOCK** = usa localStorage, se puede testear el comportamiento UI
- **PLACEHOLDER** = solo UI sin lógica, no tiene sentido testear

---

## FASE 1: POS - Flujos Críticos de Venta (REAL backend)

### 1.1 Anular Venta desde Historial
- **Status:** REAL (POST `/api/proxy/facturas/{id}/anular`)
- **Archivo:** `e2e/pos-anular-venta.spec.ts`
- **Tests:**
  - Boton "Anular" visible en venta del turno actual
  - Confirmacion requerida antes de anular
  - Status cambia a ANULADA despues de confirmar
  - Total del turno se actualiza (resta la venta anulada)

### 1.2 Venta con Cliente Asociado
- **Status:** REAL (clientes backend + factura con clienteId)
- **Archivo:** `e2e/pos-venta-cliente.spec.ts`
- **Tests:**
  - Selector de cliente visible en pantalla de cobro
  - Buscar cliente por documento
  - Asociar cliente a la venta
  - Factura generada incluye datos del cliente

### 1.3 Cierre de Caja Completo (Arqueo)
- **Status:** REAL (backend turno/cierre)
- **Archivo:** `e2e/pos-cierre-completo.spec.ts`
- **Tests:**
  - Formulario de denominaciones (billetes) funcional
  - Calculo de total fisico declarado
  - Diferencia entre esperado y declarado (color coding)
  - Confirmacion cierra el turno
  - Despues de cerrar, redirect a apertura

---

## FASE 2: POS - Features Mockeados (localStorage)

### 2.1 Combos en POS
- **Status:** MOCK (localStorage `puma_combos`)
- **Archivo:** `e2e/pos-combos.spec.ts`
- **Tests:**
  - Filtro "Combos" muestra solo combos
  - Agregar combo al carrito
  - Precio del combo se refleja en total
  - Combo aparece como item en el carrito

### 2.2 Promociones NxM
- **Status:** MOCK (localStorage `puma_promociones`)
- **Archivo:** `e2e/pos-promociones.spec.ts`
- **Tests:**
  - Badge de promo visible en card del producto
  - Al agregar N unidades, descuento se aplica automaticamente
  - Total del carrito refleja el descuento
  - Detalle del descuento visible en linea del carrito

---

## FASE 3: POS - Servicios (PLACEHOLDER - solo lo funcional)

### 3.1 Pagina de Servicios
- **Status:** PLACEHOLDER (botones con toast, excepto "Cierre de Turno")
- **Archivo:** `e2e/pos-servicios.spec.ts`
- **Tests:**
  - Pagina carga con todos los botones de servicio
  - "Cierre de Turno" navega a `/pos/cierre` (unico funcional)
  - Botones placeholder muestran toast de confirmacion

---

## FASE 4: Admin - Gaps Criticos (REAL backend)

### 4.1 Categorias/Rubros (sin E2E)
- **Status:** REAL (CRUD completo `/api/proxy/rubros`)
- **Archivo:** `e2e/admin-categories.spec.ts`
- **Tests:**
  - Listado de categorias con conteo de productos
  - Crear categoria nueva (codigo, nombre, descripcion)
  - Validacion de campos requeridos
  - Editar categoria existente
  - Eliminar/desactivar categoria
  - Toggle activo/inactivo

### 4.2 Anular Factura desde Admin
- **Status:** REAL (POST `/api/proxy/facturas/{id}/anular`)
- **Archivo:** Extender `e2e/admin-facturas.spec.ts`
- **Tests:**
  - Boton anular visible en factura CONFIRMADA
  - Dialogo de confirmacion
  - Status cambia a ANULADA
  - (Si verificable) stock se revierte

### 4.3 Registrar Pago contra Factura
- **Status:** REAL (POST `/api/proxy/pagos`)
- **Archivo:** Extender `e2e/admin-facturas.spec.ts` o nuevo `e2e/admin-pagos.spec.ts`
- **Tests:**
  - Abrir modal de registro de pago
  - Seleccionar factura pendiente
  - Ingresar monto y metodo de pago
  - Pago aparece en listado
  - (Si verificable) status factura cambia a PAGADO/PARCIAL

### 4.4 Transiciones de Estado en Compras
- **Status:** REAL (PATCH `/api/proxy/compras/{id}/estado`)
- **Archivo:** Extender `e2e/admin-compras.spec.ts`
- **Tests:**
  - Orden en Borrador -> marcar como Enviada
  - Orden Enviada -> marcar como Recibida (con nro remito)
  - Orden Recibida -> marcar como Facturada
  - Cancelar orden

---

## FASE 5: Flujo Cross-Role (re-habilitar)

### 5.1 Factura Generation E2E (actualmente skipped)
- **Status:** REAL pero skipped por timeout (>180s)
- **Archivo:** `e2e/factura-generation.spec.ts`
- **Accion:** Optimizar para que no haga timeout:
  - Reusar datos existentes en staging en vez de crear todo de cero
  - Reducir pasos intermedios
  - Aumentar timeout si es necesario

---

## Archivos clave a reutilizar

| Archivo | Uso |
|---|---|
| `e2e/helpers/auth.ts` | `loginAs()`, `goToAdmin()`, `goAsCajero()` |
| `e2e/helpers/pos.ts` | `addFirstProduct()`, `addProductByName()` |
| `playwright.config.ts` | Config base (2 workers, chromium, localhost:3000) |

---

## Orden de ejecucion recomendado

| Prioridad | Fase | Estimacion | Justificacion |
|---|---|---|---|
| 1 | 1.1 Anular Venta | ~1h | Critico para produccion, backend real |
| 2 | 1.3 Cierre Completo | ~1h | Flujo diario del cajero, backend real |
| 3 | 4.1 Categorias | ~1h | Feature completo sin ningun test |
| 4 | 4.2 Anular Factura Admin | ~45min | Extension de test existente |
| 5 | 4.3 Pagos | ~1h | Critico para produccion |
| 6 | 1.2 Venta con Cliente | ~1h | Flujo real importante |
| 7 | 4.4 Compras transiciones | ~1h | Completar coverage existente |
| 8 | 2.1 Combos | ~45min | Mock pero UX importante |
| 9 | 2.2 Promociones | ~45min | Mock pero afecta precios |
| 10 | 3.1 Servicios | ~30min | Smoke test basico |
| 11 | 5.1 Factura Generation | ~1h | Re-habilitar test skipped |

**Total estimado: ~10-11 horas de trabajo**

---

## Verificacion

Para cada spec nuevo:
```bash
npx playwright test e2e/<archivo>.spec.ts --headed
```

Para el suite completo:
```bash
npx playwright test
```

---

## Notas

- **NO testear:** Cuenta Corriente como metodo de pago (no implementado en POS)
- **NO testear:** Cuenta Corriente saldo (datos 100% mock generados client-side)
- **NO testear:** Servicios individuales que son placeholder (reimprimir, abrir cajon, etc.)
- **Combos y Promos:** Se testean porque aunque son localStorage, el usuario los usa y la logica de carrito es real
