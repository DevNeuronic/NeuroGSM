# QA Fixes: Inventario, Stock, Categorías — Plan de Implementación

Integración de los cambios de API documentados en `qa-fixes-inventario-stock-categorias.md` (branch `staging`, 2026-04-27). Se actualizan tipos, capas de API, hooks y páginas del frontend para alinear con los nuevos campos y endpoints del backend.

## User Review Required

> [!IMPORTANT]
> **Stock en `stock.ts` actualmente es MOCK.** La API de stock (`src/lib/api/stock.ts`) todavía usa datos mockeados con `delay()`. ¿Querés que como parte de este plan también migre stock.ts a llamadas reales via `/api/proxy/depositos/...`? O lo dejamos para otro momento?

> [!IMPORTANT]  
> **Endpoint valor-inventario.** Actualmente el "Valor de Inventario" en la página de productos se calcula en el frontend como `SUM(precio × stock)`. El nuevo endpoint `GET /api/depositos/valor-inventario` lo calcula en el backend. ¿Lo reemplazo para usar el endpoint real, o mantengo el cálculo frontend por ahora?

## Resumen de Hallazgos

| # | Hallazgo | Qué cambió en backend | Qué hacer en frontend |
|---|----------|----------------------|----------------------|
| 1 | TIENDA-015 | Seed/migración; sin cambio de contrato | **Nada** — el error ya se muestra correctamente |
| 2 | CATEGORIAS-013 | Soft delete, campo `activo`, param `incluirInactivas` | Actualizar tipos, API, UI de categorías |
| 3 | INVENTARIO-006 | `POST /api/productos` acepta `stockInicial`, `stockMinimo`, `depositoId` | Actualizar tipo `CrearProductoRequest` y form de nuevo producto |
| 4 | INVENTARIO-005 | Nuevo endpoint `GET /api/depositos/valor-inventario` | Crear fetch + hook, reemplazar cálculo manual |
| 5 | INVENTARIO-002 | `ProductoDto` incluye `stockTotal` y `stocksPorDeposito` | Actualizar tipo `ProductoApi`, eliminar lookup manual de stock |

---

## Proposed Changes

### Componente 1: Tipos y API de Categorías

#### [MODIFY] [categorias.ts](file:///c:/dev/puma/src/lib/api/categorias.ts)

- Hacer `activo` **required** en `CategoriaApi` (ya no es opcional, el backend siempre lo devuelve)
- Agregar `cantidadProductos?: number` a `CategoriaApi`
- Agregar `activo?: boolean` a `ActualizarCategoriaRequest`
- Agregar parámetro `incluirInactivas?: boolean` a `fetchCategorias()`
- Mejorar error handling en `deleteCategoria()` para capturar el 409 (categoría con productos activos)

#### [MODIFY] [useCategorias.ts](file:///c:/dev/puma/src/lib/hooks/useCategorias.ts)

- Agregar parámetro opcional `{ incluirInactivas?: boolean }` a `useCategorias()`
- Actualizar query key para incluir el filtro

---

### Componente 2: Tipos y API de Productos

#### [MODIFY] [productos.ts](file:///c:/dev/puma/src/lib/api/productos.ts)

- Agregar `stockTotal?: number` y `stocksPorDeposito?: StockDeposito[] | null` a `ProductoApi`
- Crear interface `StockDeposito` (`depositoId`, `depositoNombre`, `stock`, `stockMinimo`)
- Agregar `depositoId?: string`, `stockInicial?: number`, `stockMinimo?: number` a `CrearProductoRequest`

---

### Componente 3: Endpoint Valor Inventario (nuevo)

#### [MODIFY] [stock.ts](file:///c:/dev/puma/src/lib/api/stock.ts)

- Agregar interface `ValorInventarioDto` con `valorTotal`, `porDeposito[]`, `porCategoria[]`
- Agregar función `fetchValorInventario(params?: { depositoId?, categoriaId? })`

#### [MODIFY] [useStock.ts](file:///c:/dev/puma/src/lib/hooks/useStock.ts)

- Agregar hook `useValorInventario(params?)` que llame a `fetchValorInventario`

---

### Componente 4: Página de Inventario (listado)

#### [MODIFY] [page.tsx](file:///c:/dev/puma/src/app/%28app%29/admin/inventory/page.tsx)

- **Eliminar** imports y uso de `useDepositoDefault` y `useDepositoProductos` — ya no necesarios
- **Eliminar** función `getProductStock()` — reemplazar por `product.stockTotal ?? 0`
- **Simplificar** `isStockCritico()` — usar `stockTotal` directamente (sin lookup en stockData)
- **Reemplazar** cálculo manual de `valorInventario` por el hook `useValorInventario()` (si se aprueba) o simplificar con `stockTotal`

---

### Componente 5: Formulario Nuevo Producto

#### [MODIFY] [page.tsx (new)](file:///c:/dev/puma/src/app/%28app%29/admin/inventory/new/page.tsx)

- Enviar `stockInicial: data.stock` y `stockMinimo: 0` (o agregar campo) en `createProducto()`
- Así el stock se crea automáticamente en el backend al crear el producto

---

### Componente 6: Formulario Editar Producto

#### [MODIFY] [page.tsx (edit)](file:///c:/dev/puma/src/app/%28app%29/admin/inventory/edit/%5Bid%5D/page.tsx)

- **Eliminar** el valor hardcodeado `stock: 10` en línea 92
- Usar `product.stockTotal ?? 0` para mostrar el stock real
- El campo stock en edición es de solo lectura (el stock se ajusta via movimientos, no editando el producto)

---

### Componente 7: Página de Categorías

#### [MODIFY] [page.tsx (categories)](file:///c:/dev/puma/src/app/%28app%29/admin/categories/page.tsx)

- Enviar `activo` en el body del `updateCategoria()` (ya tiene el toggle en el form, pero no lo envía al backend)
- Usar `cantidadProductos` del backend en vez de contar productos en frontend con `productCount()`
- Actualizar el mensaje del modal de delete para reflejar que es soft delete

---

## Verification Plan

### Automated Tests

```bash
npx tsc --noEmit   # Verificar que compila sin errores de tipo
npm run build       # Verificar build completo
```

### Manual Verification

1. **Inventario:** Verificar que la columna "Stock" muestra el valor de `stockTotal` del backend en vez de hacer lookup contra el depósito
2. **Nuevo Producto:** Crear un producto con stock inicial > 0 y verificar que el backend crea el movimiento
3. **Editar Producto:** Verificar que muestra el stock real (no "10")
4. **Categorías:** Editar una categoría y cambiar `activo` → verificar que el backend recibe el campo. Eliminar una categoría → verificar que sigue existiendo como inactiva
5. **Valor Inventario:** Verificar que la tarjeta "Valor de Inventario" muestra el valor correcto
