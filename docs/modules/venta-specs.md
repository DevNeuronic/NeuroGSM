---
kb: Morgana
modulo: Venta
categoria: specs-frontend
generado: 2026-04-24
---

# Specs Frontend: Venta

Módulo de gestión comercial y facturación.

## Factura

### Grilla

Lista de facturas de venta.

#### Columnas

| # | Campo | Etiqueta | Tipo | Ordenable | Filtrable | Visible |
|---|-------|---------|------|----------|----------|---------|
| 1 | FacturaFecha | Fecha | date | true | true | default |
| 2 | FacturaTipoComprobanteDes | Tipo | text | true | true | default |
| 3 | FacturaCodigo | Código | text | true | true | default |
| 4 | ClienteRazonSocial | Cliente | text | true | true | default |
| 5 | FacturaListaPrecioDescripcion | Lista de precios | text | false | true | default |
| 6 | FacturaMueveStock | Mueve Stock | boolean | false | true | false |
| 7 | FacturaMonedaTotalF | Total | text | false | true | default |
| 8 | FacturaMontoPago | Pago | text | false | true | default |
| 9 | FacturaSecUserName | Vendedor | text | true | true | default |

#### Orden

- Default: FacturaFecha DESC
- Opciones: ASC/DESC por cualquier columna ordenable

#### Filtros

| Campo | Tipo | Operadores |
|-------|------|-----------|
| FacturaFecha | date | equals, range |
| FacturaTipoComprobanteDes | select | equals |
| FacturaCodigo | text | equals, contains |
| ClienteRazonSocial | text | equals, contains |
| FacturaListaPrecioDescripcion | select | equals |
| FacturaMueveStock | boolean | equals |
| FacturaMonedaTotalF | text | equals, range |
| FacturaMontoPago | text | equals, range |
| FacturaSecUserName | text | equals, contains |

#### Acciones por fila

| Acción | Ícono | Condición.visible | Link/Action |
|--------|-------|------------------|------------|
| Ver detalle | fa-angle-right | siempre | GET /factura/{id}/view |
| Imprimir | fa-print | Estado != ANULADO | POST /factura/{id}/print |
| Confirmar | fa-check | Estado = PENDIENTE | POST /factura/{id}/confirmar |
| Anular | fa-ban | Estado != ANULADO AND CFE activo | POST /factura/{id}/anular |
| Editar | fa-pen | Autorizado AND Estado = PENDIENTE | GET /factura/{id}/edit |
| Pago | fa-money-bill | Autorizado AND EstadoPago != PAGADO AND Estado != ANULADO | GET /pago/new?facturaId={id} |
| EnviarMail | fa-envelope | Estado != ANULADO | POST /factura/{id}/mail |
| WhatsApp | fab fa-whatsapp | Estado != ANULADO | POST /factura/{id}/whatsapp |
| Enviar CFE DGI | fa-file-export | flag + CFE + Estado != ANULADO + CFE DGI activo | POST /factura/{id}/cfe/dgi |
| Enviar CFE AFIP | fa-file-export | flag + CFE + Estado != ANULADO + CFE AFIP activo | POST /factura/{id}/cfe/afip |

#### Estados visuales

| Campo | Condición | CSS Class |
|-------|-----------|-----------|
| FacturaMontoPago | Estado != PENDIENTE AND EstadoPago = PENDIENTE | danger (rojo) |
| FacturaMontoPago | EstadoPago = PARCIAL | warning (amarillo) |
| FacturaMontoPago | EstadoPago = PAGADO | success (verde) |

### Vista

Formulario de visualización (solo lectura) de factura.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | General | Datos principales |
| 2 | Detalle | Líneas de factura |
| 3 | Datos Fiscales | Información CFE |
| 4 | Pagos | Pagos asociados |
| 5 | Auditoría | Fechas y usuario |

#### Campos (readonly)

| Campo | Tipo | Visible |
|-------|------|---------|
| FacturaFecha | date | always |
| FacturaCodigo | text | always |
| ClienteId | numeric | always |
| ClienteRazonSocial | text | always |
| FacturaTipoComprobanteDes | text | always |
| FacturaPuntoVenta | numeric | always |
| FacturaNumero | numeric | always |
| FacturaMoneda | text | always |
| FacturaMonedaCotizacion | numeric | Moneda != MonedaDefault |
| FacturaSubtotal | numeric | always |
| FacturaIVA | numeric | always |
| FacturaTotal | numeric | always |
| FacturaObservaciones | textarea | always |
| FacturaEstado | text | always |
| FacturaEstadoFecha | datetime | always |

### Insert-Edit

Formulario de creación y edición de factura.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | General | Datos principales |
| 2 | Detalle | Líneas de factura |
| 3 | Datos Fiscales | Información CFE |

#### Campos (edición)

| Campo | Tipo | Required | Validación | Visible |
|-------|------|----------|------------|---------|
| FacturaFecha | date | true | - | always |
| ClienteId | select | true | - | always |
| FacturaTipoComprobanteCodigo | select | true | - | always |
| FacturaPuntoVenta | select | true | - | always |
| FacturaNumero | numeric | readonly | - | always |
| FacturaMoneda | select | true | - | always |
| FacturaMonedaCotizacion | numeric | false | - | Moneda != MonedaDefault |
| FacturaListaPrecio | select | true | - | always |
| FacturaMueveStock | boolean | false | - | always |
| FacturaDepositoId | select | false | - | FacturaMueveStock = true |
| FacturaObservaciones | textarea | false | max:500 | always |
| FacturaDescuentoRecargoPorc | numeric | false | min:-100, max:100 | always |
| FacturaDescuentoRecargoMonto | numeric | false | min:0 | always |

#### Validaciones

| Campo | Regla | Mensaje |
|-------|------|---------|
| ClienteId | requerido | Cliente es requerido |
| FacturaTipoComprobanteCodigo | requerido | Tipo de comprobante es requerido |
| FacturaNumero | readonly | Se asigna automáticamente |
| LineaCantidad | min:1 | La cantidad debe ser mayor a 0 |
| LineaPrecioUnitario | min:0 | El precio debe ser mayor o igual a 0 |

#### Popups de Selección

| Popup | Entidad | Campo que lo invoca |
|------|--------|--------------------|
| ClientePopup | Cliente | ClienteId |
| ListaPrecioPopup | ListaPrecio | FacturaListaPrecio |
| ProductoPopup | Producto | Linea.ProductoId |

---

## Cliente

### Grilla

Lista de clientes.

#### Columnas

| # | Campo | Etiqueta | Tipo | Ordenable | Filtrable | Visible |
|---|-------|---------|------|----------|----------|---------|
| 1 | ClienteRazonSocial | Cliente | text | true | true | default |
| 2 | ClienteEmail | Email | text | true | true | default |
| 3 | ClienteTelefono | Teléfono | text | true | true | default |
| 4 | ClienteLocalidad | Localidad | text | true | true | default |
| 5 | ClienteDireccion | Dirección | text | true | true | default |

#### Orden

- Default: ClienteRazonSocial ASC
- Opciones: ASC/DESC por cualquier columna ordenable

#### Filtros

| Campo | Tipo | Operadores |
|-------|------|-----------|
| ClienteRazonSocial | text | equals, contains |
| ClienteEmail | text | contains |
| ClienteTelefono | text | contains |
| ClienteLocalidad | text | equals, contains |
| ClienteDireccion | text | contains |

#### Acciones por fila

| Acción | Ícono | Condición.visible | Link/Action |
|--------|-------|------------------|------------|
| Ver detalle | fa-angle-right | siempre | GET /cliente/{id}/view |
| Editar | fa-pen | Autorizado | GET /cliente/{id}/edit |
| Eliminar | fa-times | Autorizado | POST /cliente/{id}/delete |

### Vista

Formulario de visualización (solo lectura) de cliente.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | Datos Generales | Datos principales |
| 2 | Datos Fiscales | CUIT, situación IVA |
| 3 | Contactos | Teléfonos, emails |
| 4 | Direcciones | Direcciones |
| 5 | Categorías | Categorías y listas de precio |
| 6 | Documentación | Archivos adjuntos |

#### Campos (readonly)

| Campo | Tipo | Visible |
|-------|------|---------|
| ClienteTipoSujeto | text | always |
| ClienteNombre | text | always |
| ClienteApellido | text | always |
| ClienteRazonSocial | text | always |
| ClienteNroDocumento | text | always |
| ClienteTipoDocCodigo | text | always |
| ClienteCUIT | text | always |
| ClienteSituacionIVA | text | always |
| ClienteEmail | text | always |
| ClienteTelefono | text | always |
| ClienteDireccion | text | always |
| ClienteLocalidad | text | always |

### Insert-Edit

Formulario de creación y edición de cliente.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | Datos Generales | Datos principales |
| 2 | Datos Fiscales | CUIT, situación IVA |
| 3 | Contactos | Teléfonos, emails |
| 4 | Direcciones | Direcciones |
| 5 | Categorías | Categorías y listas de precio |
| 6 | Documentación | Archivos adjuntos |

#### Campos (edición)

| Campo | Tipo | Required | Validación | Visible |
|-------|------|----------|------------|---------|
| ClienteTipoSujeto | radio | true | - | always |
| ClienteNombre | text | true | min:2, max:40 | always |
| ClienteApellido | text | false | min:2, max:40 | ClienteTipoSujeto = PERSONA_FISICA |
| ClienteRazonSocial | text | true | min:3, max:80 | ClienteTipoSujeto = PERSONA_JURIDICA |
| ClienteNroDocumento | text | true | - | always |
| ClienteTipoDocCodigo | select | true | - | always |
| ClienteCategoria | select | true | - | always |
| ClienteListaPrecio | select | false | - | always |
| ClienteCUIT | text | false | formato XX-XXXXXXXX-X | always |
| ClienteSituacionIVA | select | true | - | always |
| ClienteNroIngBrutos | text | false | - | always |
| ClienteEntidadFiscalCFE | select | false | - | always |

#### Validaciones

| Campo | Regla | Mensaje |
|-------|------|---------|
| ClienteNombre | required | Nombre es requerido |
| ClienteApellido | required | Apellido es requerido (persona física) |
| ClienteRazonSocial | required | Razón social es requerida (persona jurídica) |
| ClienteNroDocumento | required | Número de documento es requerido |
| ClienteNroDocumento | unique | El número de documento ya existe |
| ClienteCUIT | formato | Formato inválido (XX-XXXXXXXX-X) |

#### Popups de Selección

| Popup | Entidad | Campo que lo invoca |
|------|--------|--------------------|
| ListaPrecioPopup | ListaPrecio | ClienteListaPrecio |
| ClienteCategoriaPopup | ClienteCategoria | ClienteCategoria |

### ClientePopup

> Popup de selección de clientes

#### Columnas

| # | Campo | Etiqueta | Ordenable | Filtrable |
|---|-------|---------|----------|----------|
| 1 | ClienteId | ID | false | false |
| 2 | ClienteRazonSocial | Cliente / Razón Social | true | true |
| 3 | ClienteNroDocumento | Nro Documento | true | true |
| 4 | ClienteLocalidad | Localidad | true | true |

#### Filtros

| Campo | Tipo |
|-------|------|
| ClienteRazonSocial | text (contains) |
| ClienteNroDocumento | text (equals) |
| ClienteLocalidad | text (contains) |

#### Acción de selección

- Al seleccionar fila: retornar ClienteId y cerrar popup

---

## Pago

### Grilla

Lista de pagos registrados.

#### Columnas

| # | Campo | Etiqueta | Tipo | Ordenable | Filtrable | Visible |
|---|-------|---------|------|----------|----------|---------|
| 1 | PagoId | ID | numeric | true | false | default |
| 2 | PagoFecha | Fecha | date | true | true | default |
| 3 | PagoMonto | Monto | numeric | false | true | default |
| 4 | MetodoPagoDescripcion | Método | text | true | true | default |
| 5 | ClienteRazonSocial | Cliente | text | true | true | default |
| 6 | FacturaCodigo | Factura | text | true | true | default |

#### Orden

- Default: PagoFecha DESC
- Opciones: ASC/DESC por cualquier columna ordenable

#### Filtros

| Campo | Tipo | Operadores |
|-------|------|-----------|
| PagoFecha | date | equals, range |
| PagoMonto | numeric | equals, range |
| MetodoPagoDescripcion | select | equals |
| ClienteRazonSocial | text | contains |
| FacturaCodigo | text | contains |

#### Acciones por fila

| Acción | Ícono | Condición.visible | Link/Action |
|--------|-------|------------------|------------|
| Ver detalle | fa-angle-right | siempre | GET /pago/{id}/view |
| Editar | fa-pen | Estado = PENDIENTE | GET /pago/{id}/edit |
| Eliminar | fa-times | Estado = PENDIENTE | POST /pago/{id}/delete |

### Vista

Formulario de visualización (solo lectura) de pago.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | General | Datos del pago |
| 2 | Auditoría | Fechas y usuario |

#### Campos (readonly)

| Campo | Tipo | Visible |
|-------|------|---------|
| PagoFecha | date | always |
| PagoMonto | numeric | always |
| MetodoPagoDescripcion | text | always |
| ClienteRazonSocial | text | always |
| FacturaCodigo | text | always |
| PagoReferencia | text | always |
| BancoDescripcion | text | always |
| ChequeNumero | text | always |

### Insert-Edit

Formulario de registro de pago.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | General | Datos del pago |

#### Campos (edición)

| Campo | Tipo | Required | Validación | Visible |
|-------|------|----------|------------|---------|
| FacturaId | select | true | - | always |
| PagoFecha | date | true | - | always |
| PagoMonto | numeric | true | min:0.01 | always |
| MetodoPagoId | select | true | - | always |
| PagoReferencia | text | false | max:50 | always |
| BancoId | select | false | - | MetodoPago.RequiereBanco |
| ChequeNumero | text | false | - | MetodoPago.EsCheque |

#### Validaciones

| Campo | Regla | Mensaje |
|-------|------|---------|
| FacturaId | required | Factura es requerida |
| PagoMonto | required | El monto es requerido |
| PagoMonto | max:saldo | El monto no puede exceder el saldo de la factura |
| BancoId | required | Banco es requerido para este método de pago |
| ChequeNumero | required | Número de cheque es requerido |

#### Popups de Selección

| Popup | Entidad | Campo que lo invoca |
|------|--------|--------------------|
| FacturaPopup | Factura | FacturaId |
| MetodoPagoPopup | MetodoPago | MetodoPagoId |
| BancoPopup | Banco | BancoId |

### MetodoPagoPopup

> Popup de selección de método de pago

#### Columnas

| # | Campo | Etiqueta | Ordenable | Filtrable |
|---|-------|---------|----------|----------|
| 1 | MetodoPagoId | ID | false | false |
| 2 | MetodoPagoDescripcion | Método de Pago | true | true |

#### Filtros

| Campo | Tipo |
|-------|------|
| MetodoPagoDescripcion | text (contains) |

#### Acción de selección

- Al seleccionar fila: retornar MetodoPagoId y cerrar popup

### BancoPopup

> Popup de selección de banco

#### Columnas

| # | Campo | Etiqueta | Ordenable | Filtrable |
|---|-------|---------|----------|----------|
| 1 | BancoId | ID | false | false |
| 2 | BancoDescripcion | Banco | true | true |

#### Filtros

| Campo | Tipo |
|-------|------|
| BancoDescripcion | text (contains) |

#### Acción de selección

- Al seleccionar fila: retornar BancoId y cerrar popup

---

## CuentaCorriente

### Grilla

Estado de cuenta corriente por cliente.

#### Columnas

| # | Campo | Etiqueta | Tipo | Ordenable | Filtrable | Visible |
|---|-------|---------|------|----------|----------|---------|
| 1 | Fecha | Fecha | date | true | true | default |
| 2 | Tipo | Tipo | text | true | true | default |
| 3 | Comprobante | Comprobante | text | true | true | default |
| 4 | Debe | Debe | numeric | false | true | default |
| 5 | Haber | Haber | numeric | false | true | default |
| 6 | Saldo | Saldo | numeric | false | true | default |

#### Orden

- Default: Fecha DESC
- Opciones: ASC/DESC por cualquier columna ordenable

#### Filtros

| Campo | Tipo | Operadores |
|-------|------|-----------|
| Fecha | date | equals, range |
| Tipo | select | equals |
| Comprobante | text | contains |

#### Acciones por fila

| Acción | Ícono | Condición.visible | Link/Action |
|--------|-------|------------------|------------|
| Ver comprobante | fa-eye | siempre | GET /{tipo}/{id}/view |

#### Estados visuales

| Campo | Condición | CSS Class |
|-------|-----------|-----------|
| Saldo | Saldo > 0 | danger (rojo) |
| Saldo | Saldo <= 0 | success (verde) |

**Nota:** Esta grilla no tiene Vista ni Insert-Edit propios. Los registros se crean/anulan desde Factura y Pago.

---

## Notas para el desarrollador frontend

- [ ] Implementar grillas con las columnas especificadas
- [ ] Implementar filtros con los operadores disponibles
- [ ] Ordenar por cualquier columna (ASC/DESC)
- [ ] Implementar acciones por fila con condiciones de visibilidad
- [ ] Implementar estados visuales (badges, colores)
- [ ] Implementar forms con tabs (Vista e Insert-Edit)
- [ ] Implementar validaciones de campos según especificación
- [ ] Implementar lógica de Cliente tipo persona física/jurídica
- [ ] Implementar gestión de líneas de factura (add/remove)
- [ ] Implementar popups de selección
- [ ] Sincronizar con APIs del backend

## Mapping GeneXus → Frontend

| GeneXus | Equivalente Frontend |
|---------|---------------------|
| InitializeColumnsSelector | ColumnDefs de la grilla |
| Grid.Load | Row actions + cell renderers |
| DDO_Grid.OnOptionClicked | Filtros + sorting |
| GridPaginationBar | Pagination component |
| Variables del Prompt | Form fields |
| Tabs | Tab component |
| ActionGroup | Header actions / toolbar |
| WWColumnTagDanger | .text-danger (rojo) |
| WWColumnTagWarning | .text-warning (amarillo) |
| WWColumnTagSuccess | .text-success (verde) |
| Popup(EntityPrompt, ...) | Modal con búsqueda |
| Persona Física / Jurídica | Lógica de campos condicionales |

## APIs esperadas

| Recurso | Métodos |
|---------|---------|
| /api/facturas | GET, POST |
| /api/facturas/{id} | GET, PUT, DELETE |
| /api/facturas/{id}/confirmar | POST |
| /api/facturas/{id}/anular | POST |
| /api/facturas/{id}/print | POST |
| /api/facturas/{id}/mail | POST |
| /api/facturas/{id}/cfe/dgi | POST |
| /api/facturas/{id}/cfe/afip | POST |
| /api/clientes | GET, POST |
| /api/clientes/{id} | GET, PUT, DELETE |
| /api/pagos | GET, POST |
| /api/pagos/{id} | GET, PUT, DELETE |
| /api/cuentacorriente/{clienteId} | GET |
| /api/parametros/{key} | GET |
| /api/popups/clientes | GET (para autocomplete) |
| /api/popups/productos | GET (para autocomplete) |
| /api/popups/listaprecios | GET |
| /api/popups/metodospago | GET |
| /api/popups/bancos | GET |
| /api/popups/monedaspago | GET |
| /api/popups/puntosventa | GET |

_Generado: 2026-04-24 | Morgana - Specs Frontend_