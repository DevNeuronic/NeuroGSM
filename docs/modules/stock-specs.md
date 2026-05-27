---
kb: Morgana
modulo: Stock
categoria: specs-frontend
generado: 2026-04-24
---

# Specs Frontend: Stock

Módulo de gestión de estoque y movimientos.

## Deposito

### Grilla

Lista de depósitos.

#### Columnas

| # | Campo | Etiqueta | Tipo | Ordenable | Filtrable | Visible |
|---|-------|---------|------|----------|----------|---------|
| 1 | DepositoCodigo | Código | text | true | true | default |
| 2 | DepositoNombre | Nombre | text | true | true | default |
| 3 | DepositoDireccion | Dirección | text | true | true | default |
| 4 | DepositoValor | Valor | numeric | false | true | default |
| 5 | DepositoHabilitado | Habilitado | boolean | false | true | default |
| 6 | DepositoDefault | Default | boolean | false | true | default |

#### Orden

- Default: DepositoCodigo ASC
- Opciones: ASC/DESC por cualquier columna ordenable

#### Filtros

| Campo | Tipo | Operadores |
|-------|------|-----------|
| DepositoCodigo | text | equals, contains |
| DepositoNombre | text | equals, contains |
| DepositoDireccion | text | contains |
| DepositoHabilitado | boolean | equals |
| DepositoDefault | boolean | equals |

#### Acciones por fila

| Acción | Ícono | Condición.visible | Link/Action |
|--------|-------|------------------|------------|
| Ver detalle | fa-angle-right | siempre | GET /deposito/{id}/view |
| Editar | fa-pen | Autorizado | GET /deposito/{id}/edit |
| Eliminar | fa-times | Autorizado | POST /deposito/{id}/delete |

#### Estados visuales

| Campo | Condición | CSS Class |
|-------|-----------|-----------|
| DepositoHabilitado | false | text-muted |

### Vista

Formulario de visualización (solo lectura) de depósito.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | General | Datos del depósito |
| 2 | Auditoría | Fechas y usuario |

#### Campos (readonly)

| Campo | Tipo | Visible |
|-------|------|---------|
| DepositoCodigo | text | always |
| DepositoNombre | text | always |
| DepositoDireccion | text | always |
| DepositoValor | numeric | always |
| DepositoHabilitado | boolean | always |
| DepositoDefault | boolean | always |

### Insert-Edit

Formulario de creación y edición de depósito.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | General | Datos del depósito |

#### Campos (edición)

| Campo | Tipo | Required | Validación | Visible |
|-------|------|----------|------------|---------|
| DepositoCodigo | text | true | max:10 | always |
| DepositoNombre | text | true | min:2, max:60 | always |
| DepositoDireccion | text | false | max:100 | always |
| DepositoValor | numeric | false | min:0 | always |
| DepositoHabilitado | boolean | false | - | always |
| DepositoDefault | boolean | false | - | always |

#### Validaciones

| Campo | Regla | Mensaje |
|-------|------|---------|
| DepositoCodigo | unique | El código ya existe |
| DepositoCodigo | required | Código es requerido |
| DepositoNombre | required | Nombre es requerido |
| DepositoDefault | onlyOne | Solo puede haber un depósito por defecto |

#### Popups de Selección

| Popup | Entidad | Campo que lo invoca |
|------|--------|--------------------|
| (ninguno) | - | - |

---

## DepositoProducto

### Grilla

Lista de productos por depósito (stock).

#### Columnas

| # | Campo | Etiqueta | Tipo | Ordenable | Filtrable | Visible |
|---|-------|---------|------|----------|----------|---------|
| 1 | ProductoCodigo | Código | text | true | true | default |
| 2 | ProductoNombre | Producto | text | true | true | default |
| 3 | DepositoNombre | Depósito | text | true | true | default |
| 4 | DepositoProductoStock | Stock | numeric | false | true | default |
| 5 | DepositoProductoStockMinimo | Stock Mínimo | numeric | false | true | default |
| 6 | DepositoProductoStockMaximo | Stock Máximo | numeric | false | true | default |

#### Orden

- Default: ProductoCodigo ASC
- Opciones: ASC/DESC por cualquier columna ordenable

#### Filtros

| Campo | Tipo | Operadores |
|-------|------|-----------|
| ProductoCodigo | text | equals, contains |
| ProductoNombre | text | contains |
| DepositoNombre | select | equals |

#### Acciones por fila

| Acción | Ícono | Condición.visible | Link/Action |
|--------|-------|------------------|------------|
| Editar stock | fa-pen | Autorizado | GET /depositoproducto/{depositoId}/{productoId}/edit |

#### Estados visuales

| Campo | Condición | CSS Class |
|-------|-----------|-----------|
| DepositoProductoStock | <= StockMinimo | warning (amarillo) |
| DepositoProductoStock | = 0 | danger (rojo) |

### Vista

Vista de stock por producto.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | Stock | Datos de stock |

#### Campos (readonly)

| Campo | Tipo | Visible |
|-------|------|---------|
| ProductoCodigo | text | always |
| ProductoNombre | text | always |
| DepositoNombre | text | always |
| DepositoProductoStock | numeric | always |
| DepositoProductoStockMinimo | numeric | always |
| DepositoProductoStockMaximo | numeric | always |

### Insert-Edit

Formulario de edición de stock.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | Stock | Datos de stock |

#### Campos (edición)

| Campo | Tipo | Required | Validación | Visible |
|-------|------|----------|------------|---------|
| DepositoProductoStock | numeric | true | min:0 | always |
| DepositoProductoStockMinimo | numeric | false | min:0 | always |
| DepositoProductoStockMaximo | numeric | false | min:0 | always |

#### Validaciones

| Campo | Regla | Mensaje |
|-------|------|---------|
| DepositoProductoStock | min:0 | Stock no puede ser negativo |
| DepositoProductoStockMaximo | > StockMinimo | Máximo debe ser mayor que mínimo |

#### Popups de Selección

| Popup | Entidad | Campo que lo invoca |
|------|--------|--------------------|
| ProductoPopup | Producto | ProductoId |
| DepositoPopup | Deposito | DepositoId |

### ProductoPopup (definido aquí)

> Popup de selección de productos

#### Columnas

| # | Campo | Etiqueta | Ordenable | Filtrable |
|---|-------|---------|----------|----------|
| 1 | ProductoId | ID | false | false |
| 2 | ProductoCodigo | Código | true | true |
| 3 | ProductoNombre | Producto | true | true |

#### Filtros

| Campo | Tipo |
|-------|------|
| ProductoCodigo | text (equals) |
| ProductoNombre | text (contains) |

#### Acción de selección

- Al seleccionar fila: retornar ProductoId y cerrar popup

---

## MovimientoStock

### Grilla

Lista de movimientos de stock.

#### Columnas

| # | Campo | Etiqueta | Tipo | Ordenable | Filtrable | Visible |
|---|-------|---------|------|----------|----------|---------|
| 1 | MovimientoStockFecha | Fecha | date | true | true | default |
| 2 | MovimientoStockTipo | Tipo | text | true | true | default |
| 3 | ProductoNombre | Producto | text | true | true | default |
| 4 | DepositoNombre | Depósito | text | true | true | default |
| 5 | MovimientoStockCantidad | Cantidad | numeric | false | true | default |
| 6 | MovimientoStockreferencia | Referencia | text | false | true | default |

#### Orden

- Default: MovimientoStockFecha DESC
- Opciones: ASC/DESC por cualquier columna ordenable

#### Filtros

| Campo | Tipo | Operadores |
|-------|------|-----------|
| MovimientoStockFecha | date | equals, range |
| MovimientoStockTipo | select | equals |
| ProductoNombre | text | contains |
| DepositoNombre | select | equals |

#### Acciones por fila

| Acción | Ícono | Condición.visible | Link/Action |
|--------|-------|------------------|------------|
| Ver detalle | fa-eye | siempre | GET /movimientostock/{id}/view |

#### Estados visuales

| Campo | Condición | CSS Class |
|-------|-----------|-----------|
| MovimientoStockCantidad | positiva | text-success (verde) |
| MovimientoStockCantidad | negativa | text-danger (rojo) |

### Vista

Formulario de visualización (solo lectura) de movimiento de stock.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | General | Datos del movimiento |
| 2 | Auditoría | Fechas y usuario |

#### Campos (readonly)

| Campo | Tipo | Visible |
|-------|------|---------|
| MovimientoStockFecha | datetime | always |
| MovimientoStockTipo | text | always |
| ProductoNombre | text | always |
| DepositoNombre | text | always |
| MovimientoStockCantidad | numeric | always |
| MovimientoStockReferencia | text | always |

### Insert-Edit

Formulario de creación de movimiento de stock.

#### Tabs

| # | Label | Descripción |
|---|-------|-------------|
| 1 | General | Datos del movimiento |

#### Campos (edición)

| Campo | Tipo | Required | Validación | Visible |
|-------|------|----------|------------|---------|
| MovimientoStockTipo | select | true | - | always |
| ProductoId | select | true | - | always |
| DepositoId | select | true | - | always |
| DepositoProductoCantidad | numeric | true | min:1 | always |
| MovimientoStockReferencia | text | false | max:50 | always |

#### Validaciones

| Campo | Regla | Mensaje |
|-------|------|---------|
| DepositoProductoCantidad | availableStock | Stock insuficiente para la operación |
| MovimientoStockTipo | validType | Tipo de movimiento no válido |

#### Popups de Selección

| Popup | Entidad | Campo que lo invoca |
|------|--------|--------------------|
| ProductoPopup | Producto | ProductoId |
| DepositoPopup | Deposito | DepositoId |

---

## StockHistorico

### Grilla

Histórico de movimientos de stock por producto.

#### Columnas

| # | Campo | Etiqueta | Tipo | Ordenable | Filtrable | Visible |
|---|-------|---------|------|----------|----------|---------|
| 1 | MovimientoStockFecha | Fecha | date | true | true | default |
| 2 | ProductoNombre | Producto | text | true | true | default |
| 3 | DepositoNombre | Depósito | text | true | true | default |
| 4 | MovimientoStockTipoDescripcion | Tipo | text | true | true | default |
| 5 | MovimientoStockCantidad | Cantidad | text | false | true | default |
| 6 | MovimientoStockreferencia | Referencia | text | false | true | default |
| 7 | SecUserName | Usuario | text | true | true | default |

#### Orden

- Default: MovimientoStockFecha DESC
- Opciones: ASC/DESC por cualquier columna ordenable

#### Filtros

| Campo | Tipo | Operadores |
|-------|------|-----------|
| MovimientoStockFecha | date | equals, range |
| ProductoNombre | text | contains |
| DepositoNombre | select | equals |
| MovimientoStockTipoDescripcion | select | equals |

#### Acciones por fila

| Acción | Ícono | Condición.visible | Link/Action |
|--------|-------|------------------|------------|
| Ver detalle | fa-eye | siempre | GET /stockhistorico/{id}/view |

#### Estados visuales

| Campo | Condición | CSS Class |
|-------|-----------|-----------|
| MovimientoStockCantidad | positiva | text-success (verde) |
| MovimientoStockCantidad | negativa | text-danger (rojo) |

**Nota:** StockHistorico no tiene Vista ni Insert-Edit. Es solo grilla de consulta.

---

## Notas para el desarrollador frontend

- [ ] Implementar grillas con las columnas especificadas
- [ ] Implementar filtros con los operadores disponibles
- [ ]Ordenar por cualquier columna (ASC/DESC)
- [ ] Implementar acciones por fila con condiciones de visibilidad
- [ ] Implementar estados visuales (badges, colores, alertas de stock bajo)
- [ ] Implementar forms con tabs (Vista e Insert-Edit)
- [ ] Implementar validaciones de campos según especificación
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

## APIs esperadas

| Recurso | Métodos |
|---------|---------|
| /api/depositos | GET, POST |
| /api/depositos/{id} | GET, PUT, DELETE |
| /api/depositos/{id}/productos | GET |
| /api/depositos/{id}/productos/{productoId} | GET, PUT |
| /api/productos/{id}/stock | GET |
| /api/movimientosstock | GET, POST |
| /api/movimientosstock/{id} | GET |
| /api/stockhistorico | GET |
| /api/stockhistorico/{productoId} | GET |
| /api/popups/depositos | GET |
| /api/popups/productos | GET |

_Generado: 2026-04-24 | Morgana --specs Frontend_