# Plan de Implementación: Completar Backoffice (Venta & Stock)

Este plan tiene como objetivo cerrar la brecha entre la versión actual (optimizada para Punto de Venta rápido) y las especificaciones completas definidas en `specs_venta.md` y `specs_stock.md`, desarrollando las interfaces y lógicas avanzadas de Administración.

Dado el volumen de requerimientos, el plan se divide en tres fases iterativas.

## Preguntas Abiertas (Para el equipo/backend)

1. **Cuenta Corriente:** El documento de backend indica que la entidad `CuentaCorriente` se genera automáticamente al confirmar/anular pero "sin endpoints propios aún". ¿Podemos confirmar si crearán el endpoint `GET /api/cuentacorriente/{clienteId}` pronto, o si armamos un mock temporal para poder visualizar la tabla de la Fase 1?
2. **Facturación Electrónica (CFE):** La spec menciona botones para enviar CFE a DGI/AFIP. ¿Implementamos botones con mock de éxito o ya existe un endpoint?
3. **Reglas de IVA:** Las validaciones de Tipo de Comprobante (A, B, C) vs Situación IVA ya operan en backend devolviendo `409 Conflict`. ¿Debemos replicar estas reglas estrictamente en la UI (deshabilitando opciones en la caja) para evitar que el usuario intente crear la factura, o solo dejamos que falle y mostramos el error `409`?

---

## FASE 1: Clientes Avanzados y Cuenta Corriente

Esta fase establece la base para la gestión comercial y crediticia de los clientes.

### Tareas
- **Modelo de Cliente (`src/lib/api/clientes.ts`)**
  - Extender el tipo `Cliente` para incluir: `ClienteTipoSujeto` (Fisica/Juridica), `ClienteCUIT`, y actualizar `ClienteSituacionIVA` a `string` (valores: `"RI"`, `"M"`, `"EX"`, `"CF"`).
- **Formulario de Clientes (`src/components/admin/clientes/ClienteModal.tsx`)**
  - Refactorizar el modal actual a un diseño por "Tabs" (Datos Generales, Datos Fiscales, Contactos).
  - Implementar combo de Situación IVA con los nuevos strings válidos.
  - Implementar renderizado condicional: Mostrar Apellido si es Persona Física, o Razón Social si es Persona Jurídica.
  - Implementar validación de máscara para CUIT (`XX-XXXXXXXX-X`).
- **Vista de Cuenta Corriente (`src/app/(app)/admin/clientes/[id]/cuenta-corriente/page.tsx`)**
  - Crear grilla que muestre Fecha, Tipo, Comprobante, Debe, Haber y Saldo.
  - Implementar badges de color para el Saldo (Rojo si > 0, Verde si <= 0).

---

## FASE 2: Facturas Backoffice y Módulo de Pagos Autónomo

Esta fase separa la lógica de pagos de la caja registradora, permitiendo cobrar facturas a crédito (Pendientes) desde la administración.

### Tareas
- **Grilla de Facturas Admin (`src/app/(app)/admin/facturas/page.tsx`)**
  - Grilla completa con filtros avanzados (Rango de Fechas, Estado, Vendedor, Monto).
  - Acciones por fila: Imprimir, Confirmar, Anular, Pago, Mail, WhatsApp, CFE.
- **Detalle de Factura (`src/app/(app)/admin/facturas/[id]/page.tsx`)**
  - Vista de solo lectura con Tabs: General, Detalle (Líneas), Datos Fiscales, Pagos Asociados.
- **Módulo de Pagos (`src/app/(app)/admin/pagos/page.tsx`)**
  - Grilla de pagos globales registrados en el sistema.
- **Formulario de Pago Manual (`src/app/(app)/admin/pagos/nuevo/page.tsx` o Modal)**
  - Formulario para aplicar un pago a una factura pendiente.
  - Selección de Método de Pago, Banco (condicional) y Número de Cheque (condicional).
  - Validación estricta en UI: `PagoMonto <= SaldoFactura` (y manejo del error `400 Bad Request` del backend si se excede).

---

## FASE 3: Completar Módulo de Stock (ABM)

Completar las funcionalidades puramente administrativas de logística y depósitos.

### Tareas
- **ABM de Depósitos (`src/app/(app)/admin/stock/depositos-modal.tsx`)**
  - Crear modal o página para Crear, Editar y Eliminar depósitos completos (Nombre, Código, Dirección, Default).
- **Detalle de Producto en Stock (`src/app/(app)/admin/stock/[depositoId]/page.tsx`)**
  - Añadir la columna y capacidad de edición para "Stock Máximo".
- **Histórico por Producto (`src/app/(app)/admin/stock/historico/[productoId]/page.tsx`)**
  - Grilla exclusiva para ver los movimientos de un solo ítem, filtrable por fechas.

---

## Verificación

- **Formulario Clientes:** Verificar que elegir "Persona Física" oculte el campo Razón Social y exija Apellido.
- **Validación IVA:** Comprobar que en el POS no se pueda facturar "Comprobante A" a un Consumidor Final ("CF").
- **Pagos Restringidos:** Intentar aplicar un pago de \$2000 a una factura con saldo de \$1000 y verificar que el formulario bloquee la acción.
