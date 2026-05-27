# Módulo de Stock — Plan de Implementación (V1 Mock)

## Descripción

Construir el módulo `/admin/stock` con **datos mockeados** que repliquen fielmente la estructura real del backend (según `StockV1.md`). Cuando los endpoints estén listos, el swap a datos reales será solo cambiar las funciones de la capa `api/stock.ts` sin tocar componentes.

Incluye **ajuste manual de stock** (entrada/egreso) como formulario modal.

---

## Scope V1

| Vista | Ruta | Descripción |
|-------|------|-------------|
| Depósitos | `/admin/stock` | Lista de depósitos, badge default |
| Detalle Depósito | `/admin/stock/[depositoId]` | Productos con stock actual vs mínimo + ajuste manual |
| Movimientos | `/admin/stock/movimientos` | Historial de entradas/salidas con filtros |

---

## Propuesta de Cambios

---

### Capa API + Hooks (mockeados, swap-ready)

#### [NEW] `src/lib/api/stock.ts`

Tipos según `StockV1.md`:

```ts
DepositoDto, DepositoProductoDto, MovimientoStockDto, AjusteStockDto
```

Funciones mockeadas (comentario `// TODO: replace with fetch()`):
- `fetchDepositos()` → lista de depósitos mock
- `fetchDepositoDefault()` → depósito marcado como default
- `fetchDepositoProductos(depositoId)` → productos con stock y mínimo
- `fetchMovimientos(params?)` → historial con filtros opcionales
- `crearAjusteStock(data: AjusteStockDto)` → simula un movimiento manual (entrada o salida)

#### [NEW] `src/lib/hooks/useStock.ts`
- `useDepositos()`
- `useDepositoDefault()`
- `useDepositoProductos(depositoId)`
- `useMovimientos(params?)`
- `useCrearAjusteStock()` → mutation con invalidación de cache

---

### Mock Data

**Depósitos (2):** uno default, uno secundario.  
**Productos por depósito (6-8):** stock variado, algunos bajo mínimo para mostrar alertas.  
**Movimientos (10-12):** mezcla de entradas (factura, ajuste manual) y salidas (factura).

---

### Páginas

#### [NEW] `src/app/(app)/admin/stock/page.tsx`
- Tabla de depósitos: Código, Nombre, Dirección, Valor, Estado, Default badge
- Botones por fila: **Ver Productos** (link), **Editar** (futuro)
- Stats header: total depósitos, valor inventario total

#### [NEW] `src/app/(app)/admin/stock/[depositoId]/page.tsx`
- Header: nombre del depósito + badge "Default" si aplica
- Botón: **+ Ajuste Manual** → abre `AjusteStockModal`
- Tabla de productos: Código, Nombre, Stock Actual, Stock Mínimo, Último movimiento
  - Badge rojo si `stock < min`
  - Badge amarillo si `stock < min * 1.2` (stock bajo)
- Link "Ver movimientos de este depósito"

#### [NEW] `src/app/(app)/admin/stock/movimientos/page.tsx`
- Filtros: por depósito (select), por tipo (Entrada/Salida/Todos), por fecha
- Tabla: Fecha, Producto, Depósito, Cantidad (verde si entrada, rojo si salida), Origen (Factura #N / Ajuste manual)

---

### Componentes

#### [NEW] `src/components/admin/stock/AjusteStockModal.tsx`
Modal con formulario:
- **Tipo**: Entrada / Salida (toggle)
- **Cantidad**: numérico
- **Motivo**: texto libre (opcional)
- Muestra stock actual antes y el resultado proyectado
- Llama a `useCrearAjusteStock()`

---

### Integración con Inventory

#### [MODIFY] `src/app/(app)/admin/inventory/page.tsx`
- Importar `useDepositoDefault()` + `useDepositoProductos()`
- Reemplazar stock hardcodeado `10` por `depositoProducto.stock` real
- Activar `stockCriticoCount` con productos donde `stock < min`

---

### Navegación

#### [MODIFY] `src/app/(app)/admin/layout.tsx`
Agregar item "Stock" con ícono `Warehouse` apuntando a `/admin/stock`.

---

## Datos Mock (estructura)

```ts
// Depósitos
{ id: 'dep-1', codigo: 'DEP01', nombre: 'Depósito Principal', default: true, habilitado: true }
{ id: 'dep-2', codigo: 'DEP02', nombre: 'Depósito Secundario', default: false, habilitado: true }

// DepositoProducto
{ depositoId: 'dep-1', productoId: '...', codigo: 'CAFE01', descripcion: 'Mate Cocido', stock: 3, min: 10 }  // crítico
{ depositoId: 'dep-1', productoId: '...', codigo: 'SNK01',  descripcion: 'Alfajor',     stock: 45, min: 20 } // ok
```

---

## Verificación

1. `/admin/stock` muestra 2 depósitos mock con badge "Default" en el primero.
2. Click en depósito → detalle con tabla de productos, badges de alerta correctos.
3. Botón "+ Ajuste Manual" abre modal → formulario funciona → stock se actualiza (en estado local).
4. `/admin/stock/movimientos` muestra historial con filtros funcionales.
5. `/admin/inventory` muestra stock real del mock (no el `10` hardcoded), stock crítico > 0.
6. Navegación admin incluye link a Stock.

---

_Generado: 2026-04-23 | Puma POS — Frontend Planning_
