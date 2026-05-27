# Plan: pos/stock — vista read-only

## Context
El equipo necesita que los operadores de POS puedan consultar el stock disponible por depósito sin acceder al panel de administración. La vista debe ser idéntica en información a `/admin/stock` pero sin ninguna acción de escritura ni datos sensibles (valorizaciones).

---

## Archivos creados

```
src/app/(app)/pos/stock/
├── page.tsx              ← Listado de depósitos (read-only)
├── [depositoId]/
│   └── page.tsx          ← Detalle de productos de un depósito (read-only)
└── movimientos/
    └── page.tsx          ← Historial de movimientos (read-only)
```

## Archivos modificados

| Archivo | Cambio |
|---|---|
| `src/components/pos/Sidebar.tsx` | Agregado ítem "Stock" con icono `Warehouse` apuntando a `/pos/stock` |

---

## Implementación por archivo

### `src/components/pos/Sidebar.tsx`
- Import de `Warehouse` de `lucide-react`
- Item `{ href: '/pos/stock', label: 'Stock', icon: Warehouse }` insertado después de "Historial", antes de "Reportes"

### `src/app/(app)/pos/stock/page.tsx`
Basado en `src/app/(app)/admin/stock/page.tsx`.  
**Incluye:**
- `useDepositos()` para listar depósitos
- Card con cantidad de depósitos activos
- Tabla con código, nombre, dirección y estado
- Click en fila → `/pos/stock/{depositoId}`

**Excluye:**
- Botón "Nuevo Depósito"
- Botón "Eliminar"
- Botón "Transferencias"
- Switch "Default"
- Card de valorización total y columna de valorización por depósito
- `useUpdateDeposito`, `useDeleteDeposito`

### `src/app/(app)/pos/stock/[depositoId]/page.tsx`
Basado en `src/app/(app)/admin/stock/[depositoId]/page.tsx`.  
**Incluye:**
- `useDepositos()` + `useDepositoProductos(depositoId)`
- Búsqueda local de productos
- Tabla con nombre, stock actual, stock mínimo, indicadores de estado (crítico/bajo/normal)
- Botón "Ver Movimientos" del depósito completo
- Link "Historial" por producto → filtra movimientos de ese producto

**Excluye:**
- Botón "Ingreso/Egreso"
- `AjusteStockModal`

### `src/app/(app)/pos/stock/movimientos/page.tsx`
Basado en `src/app/(app)/admin/stock/movimientos/page.tsx`.  
**Incluye:**
- `useMovimientos()` con filtros por depósito, tipo (Entrada/Salida) y producto
- Tabla con fecha, producto, depósito, cantidad y origen/motivo
- Banner informativo cuando se filtra por un producto específico

**Excluye:**
- Links a facturas de admin (muestra "Venta" como texto plano)

---

## Hooks y utilidades reutilizadas (sin cambios)
- `useDepositos()` — `src/lib/hooks/useStock.ts`
- `useDepositoProductos(depositoId)` — `src/lib/hooks/useStock.ts`
- `useMovimientos(params)` — `src/lib/hooks/useStock.ts`
- Clases CSS: `bg-surface`, `text-foreground`, `border-surface-border`, `text-pumas-red`, `bg-brand-primary`

---

## Verificación
1. Navegar a `/pos/stock` → ver lista de depósitos sin acciones de escritura ni valorizaciones
2. Click en un depósito → ver productos con indicadores de stock, sin botón "Ingreso/Egreso"
3. Click "Historial" en un producto → ver movimientos filtrados por ese producto
4. Click "Ver Movimientos" → ver todos los movimientos del depósito
5. Sidebar de POS muestra "Stock" activo cuando se está en esas rutas
6. Ningún botón de mutación debe ser visible
