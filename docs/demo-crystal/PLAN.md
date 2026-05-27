# Plan — Demo Crystal Ice (dev-only)

Demo de flujos de gestión para Crystal Ice. **Solo visible en dev y local**, nunca en staging/prod.

## 0. Gate dev-only

**Env flag:** `NEXT_PUBLIC_ENABLE_DEMO_CRYSTAL=true` en `.env.local` y en Railway dev. En prod queda `undefined`.

- Helper `src/lib/featureFlags.ts` → `export const demoCrystalEnabled = process.env.NEXT_PUBLIC_ENABLE_DEMO_CRYSTAL === 'true'`.
- Sidebar/menús: secciones nuevas envueltas en `{demoCrystalEnabled && ...}`.
- Rutas nuevas: `notFound()` al inicio del `page.tsx` si el flag está off (defensa por si alguien escribe la URL).
- Backend (.NET): endpoints nuevos protegidos por middleware que valida `ASPNETCORE_ENVIRONMENT == "Development"` **o** un header `X-Demo-Crystal: 1` que el front manda solo si el flag está on. En staging/prod responde 404.

## 1. Módulos (paralelo por prioridad Crystal)

### A. Presupuestos / Cotizaciones a cliente

- **Backend:** entidad `Presupuesto` (header + items + cliente + lista de precios + vigencia + estado: `borrador|enviado|confirmado|rechazado` + `motivoRechazo`). `PresupuestosController` CRUD + acción `confirmar` (genera Nota de Pedido) y `rechazar(motivo)`.
- **Front:** `src/app/(app)/admin/presupuestos/` (lista, nuevo, [id]). Reutiliza selector de productos del POS y autocomplete de cliente (ya existe).
- **PDF:** misma utilería que facturas.

### B. Notas de Pedido + estados + reserva de stock

- **Backend:** entidad `NotaPedido` con estados `pendiente|en_produccion|en_preparacion|despachado` y `slaHoras` por estado. Trigger automático al confirmar presupuesto. Servicio `ReservaStock` que suma campo `cantidadReservada` en `StockItem` (planificación de producción ignora reservado). Si no hay stock → crea `OrdenProduccion`.
- **Front:** `admin/notas-pedido/` (tablero por estado con plazos vencidos en rojo), detalle con timeline.
- **OP/OF:** `admin/ordenes-produccion/` mínimo (lista + cambio de estado manual; vinculada a NP).

### C. Remitos

- **Backend:** entidad `Remito` generada desde NP (total o parcial), multi-depósito, flag `bajaStock` opcional, `transporteId`. Endpoint emisión de factura desde remito (parcial/total) reutilizando `FacturasController`. PDF + envío mail (servicio mail ya existe para facturas).
- **Front:** `admin/remitos/` (lista + nuevo desde NP) con paso a paso: selección items pendientes → depósito → transporte → baja stock sí/no → forma de pago al facturar.

### D. Compras — solicitud de cotización + comparativa + OC + recepción

- **Backend:** entidades `SolicitudCotizacion`, `CotizacionProveedor` (N por solicitud), `OrdenCompra` (existe parcialmente en front; falta backend). `ComprasController` con endpoints `solicitudes`, `cotizaciones`, `comparar` (matriz ítem × proveedor con highlight de mejor precio), `recepcionar` (parcial → suma stock, marca renglones pendientes).
- **Front:** completar `admin/compras/` actual + nueva sección `admin/compras/cotizaciones/` con comparativa visual (tabla) y "convertir a OC".
- **Informe pendientes de recepción:** vista derivada de OCs con renglones `cantidadPendiente > 0` (segunda tanda).

## 2. Orden de ejecución (paralelizable)

1. Infra: flag env + middleware backend + helper front. *(½ día)*
2. **A. Presupuestos** end-to-end. *(2-3 días)*
3. **B. Notas de Pedido + reserva + OP** sobre el modelo de A. *(3-4 días)*
4. **C. Remitos + factura desde remito.** *(2-3 días)*
5. **D. Compras (cotización → comparativa → OC → recepción).** Independiente, paralelo a A-C. *(3-4 días)*

## 3. Convenciones a respetar

- UI tokens semánticos ([../conventions/ui-colors.md](../conventions/ui-colors.md)).
- Skeletons inline replicando UI ([../conventions/skeletons.md](../conventions/skeletons.md)).
- React-doctor ≥98 ([../conventions/react-quality.md](../conventions/react-quality.md)).
- Commits `feat(demo-crystal): ...` en branch `feat/demo-crystal`.
- Doc por módulo en `docs/demo-crystal/<modulo>.md` (specs, endpoints, seed).

## 4. Riesgos

- **Backend .NET sin Compras/Presupuestos hoy** → camino crítico. Arrancar A y D en paralelo del lado backend ya mismo.
- **Datos demo:** seed (clientes, productos, proveedores, listas de precios) en dev. Script idempotente en `Migrations` o endpoint `/admin/seed-demo` gateado por env.
- **Mail/PDF:** ya resueltos para facturas — reutilizar.

## 5. Decisiones tomadas

- Gate: env flag `NEXT_PUBLIC_ENABLE_DEMO_CRYSTAL`.
- Profundidad: full backend nuevo (no mocks).
- Orden: paralelo, prioridad Crystal = A + B + C + D (todos sí o sí), OP/OF incluido, informes nuevos fuera del MVP.
