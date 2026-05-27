---
kb: Morgana
modulo: Stock
descripcion: Modulo de gestion de stock - depositos, movimientos y control de inventario
fecha_documentacion: 2026-04-20
---

# Modulo Stock - Analisis de Negocio

## 1. Vision General

### Entidades principales
| Entidad | Descripcion |
|---------|-------------|
| Deposito | Depositos/almacenes de la empresa |
| DepositoProducto | Stock de cada producto por deposito |
| MovimientoStock | Movimientos de ingreso/egreso de stock |
| StockHistorico | Historico de stock por producto |
| EquivalenciaProducto | Equivalencias entre productos |

### Procesos clave
- **SetMovimientoStock**: Registra movimiento de stock
- **AnularMovimientoStockByFactura**: Anula movimiento de stock por factura
- **GetDepositoDefault**: Obtiene deposito por defecto
- **ResetDeposito**: Resetea stock de un deposito

### Estados
- Sin estados complejos (movimientos de stock no tienen estado)

---

## 2. Modelo de Datos

### 2.1 Deposito
| Campo | Tipo | Fuente tipo | Null | PK/FK | Descripcion |
|-------|------|-------------|------|------|-------------|
| DepositoId | GUID | xpz | not null | [PK] | |
| DepositoCodigo | VarChar | xpz | nullable | | Codigo deposito |
| DepositoNombre | VarChar | xpz | nullable | | Nombre deposito |
| DepositoUbicacion | VarChar(100) | xpz | nullable | | Ubicacion |
| DepositoDireccion | Address | xpz | nullable | | Direccion |
| DepositoTelefono | Phone | xpz | nullable | | Telefono |
| DepositoEmpresaCodigo | [ver SQL] | sql | nullable | FK | Empresa |
| DepositoValor | Importe | xpz | nullable | | Valor deposito |
| DepositoHabilitado | Boolean | xpz | nullable | | Esta habilitado |
| DepositoDefault | Boolean | xpz | nullable | | Es deposito default |

### 2.2 DepositoProducto
| Campo | Tipo | Null | PK/FK |
|-------|------|------|-------|
| DepositoId | GUID | not null | [PK] |
| DepositoNombre | VarChar | not null | inferido |
| DepositoProductoId | [ver SQL] | not null | [PK] FK |
| DepositoProductoCodigo | [ver SQL] | nullable | inferido |
| DepositoProductoDescripcion | [ver SQL] | nullable | inferido |
| DepositoProductoStock | Numeric(12,4) | nullable | inferido |
| DepositoProductoMin | Numeric(12,4) | nullable | Stock minimo |
| DepositoProductoUltActualizacion | DateTime | nullable | ultima actualizacion |

### 2.3 MovimientoStock
| Campo | Tipo | Null | PK/FK |
|-------|------|------|-------|
| MovimientoId | GUID | not null | [PK] |
| MovimientoDepositoId | [ver SQL] | nullable | FK |
| MovimientoDepositoNombre | [ver SQL] | nullable | inferido |
| MovimientoProductoId | [ver SQL] | nullable | FK |
| MovimientoProductoCodigo | [ver SQL] | nullable | inferido |
| MovimientoProductoDescripcion | [ver SQL] | nullable | inferido |
| MovimientoComprobanteId | GUID | nullable | Comprobante origen |
| MovimientoCantidad | Numeric(12,4) | nullable | Cantidad movimiento |
| MovimientoFecha | DateTime | nullable | Fecha movimiento |
| MovimientoEmpresaCodigo | [ver SQL] | nullable | FK |

### 2.4 EquivalenciaProducto
| Campo | Tipo | Null | PK/FK |
|-------|------|------|-------|
| EquivalenciaId | GUID | not null | [PK] |
| EquivalenciaProductoId | [ver SQL] | not null | FK -> Producto |
| EquivalenciaCodigo | VarChar | nullable | |
| EquivalenciaDescripcion | VarChar | nullable | |

> Fuente tipo: `xpz` = del XPZ, `sql` = de INFORMATION_SCHEMA, `?` = no resuelto

---

## 3. Dominios / Enumeraciones

Sin dominios específicos en este módulo.

---

## 4. Reglas de Negocio

### 4.1 Validaciones

| Campo | Regla | Mensaje | Procedure |
|-------|------|---------|-----------|
| Deposito | Codigo obligatorio | WWP_RequiredAttribute('Deposito Codigo') | - |
| Deposito | Nombre obligatorio | WWP_RequiredAttribute('Deposito Nombre') | - |
| Deposito | Solo un default | Ya existe un deposito default | DepositoControlDefault() |

**Regla de negocio prioritaria:** Solo puede existir un deposito default por empresa.

### 4.2 Defaults

| Campo | Valor |
|-------|-------|
| DepositoHabilitado | true |

### 4.3 Post-Condiciones

Sin post-condiciones específicas.

### 4.4 Interfaz Grilla (WorkWith)
> Extraido de archivos en `morgana-docs/workwith/`
> Esta lógica debe replicarse en el componente de UI equivalente.

#### 4.4.1 Columnas visibles (ww_depositoww)
| Campo | Etiqueta | Visible por defecto |
|-------|----------|-------------------|
| DepositoCodigo | Codigo | True |
| DepositoNombre | Nombre | True |
| DepositoDireccion | Direccion | True |
| DepositoValor | Valor | True |
| DepositoHabilitado | Habilitado | True |
| DepositoDefault | Default | True |

#### 4.4.2 Botones por fila (Grid.Load)

| Boton | Icono | Visible cuando | Accion |
|------|------|---------------|-------|
| Update | fa fa-pen | IsAuthorized_Update | Editar deposito (Link Update) |
| Delete | fa fa-times | IsAuthorized_Delete | Eliminar deposito (Link Delete) |

#### 4.4.3 Estilos de columna

Sin estilos conditional por estado.

#### 4.4.4 Acciones de navegacion

| Evento | Destino |
|--------|---------|
| &Update.Link | Stock.Deposito.Link(TrnMode.Update, DepositoId) |
| &Delete.Link | Stock.Deposito.Link(TrnMode.Delete, DepositoId) |
| DepositoCodigo.Link | Stock.DepositoView.Link(DepositoId) |

---

## 5. Operaciones

### 5.1 SetMovimientoStock
- Input: TipoComprobanteCod, FacturaId, DepositoId
- Logica: Registra movimiento de stock (entrada/salida) vinculadas a documento
- Output: Movimiento creado

### 5.2 AnularMovimientoStockByFactura
- Input: FacturaId
- Logica: Anula movimientos de stock asociados a una factura
- Output: Movimientos anulados

### 5.3 GetDepositoDefault
- Input: -
- Logica: Obtiene el deposito default de la empresa actual
- Output: DepositoId del deposito default

### 5.4 ResetDeposito
- Input: DepositoId
- Logica: Resetea el stock de un deposito a cero
- Output: Stock reseteado

### 5.5 GetProductoIdByCodigoBarra
- Input: CodigoBarra
- Logica: Busca producto por codigo de barra
- Output: ProductoId

### 5.6 GetProductoIdByEquivalencia
- Input: EquivalenciaCodigo
- Logica: Busca producto por codigo de equivalencia
- Output: ProductoId

---

## 6. Dependencias Externas

| Funcion | Descripcion |
|---------|-------------|
| GetParametroBoolean | Obtiene valor de parametro |
| SecIsAuthByFunctionalityKey | Verifica autorizacion por funcionalidad |

---

## 7. Referencias

| Archivo | Descripcion |
|---------|-------------|
| entidades/trn_deposito.md | Definicion de Deposito |
| entidades/trn_depositoproducto.md | Definicion de DepositoProducto |
| entidades/trn_movimientostock.md | Definicion de MovimientoStock |
| entidades/trn_stockhistorico.md | Historico de stock |
| entidades/trn_equivalenciaproducto.md | Equivalencias producto |
| procesos/prc_setmovimientostock.md | Proceso de movimiento stock |
| procesos/prc_getdepositodefault.md | Obtiene deposito default |
| workwith/ww_depositoww.md | Grilla DepositoWW |
| workwith/ww_depositoproductoww.md | Grilla DepositoProductoWW |
| workwith/ww_movimientostockww.md | Grilla MovimientoStockWW |

---

## 8. Notas

- **WorkWith logic NO se migra tal cual** → se replica en componente de UI equivalente
- Las FK de tipo [ver SQL] requieren consulta a INFORMATION_SCHEMA
- Stock se controla porDeposito y porProducto
- Existe stock minimo (DepositoProductoMin) por deposito
- Equivalencias permiten buscar producto por codigo alternativo
- MovimientoStock registra tanto entradas como salidas de stock

_Generado: 2026-04-20 | Morgana - Analisis de Negocio_