# Plan — ABM de Proveedores

## Estado actual

**Backend** (`c:\dev\puma-pos-backend\src\PumaShop.Api\`)
- ✅ Entidad `Entities/Compras/Proveedor.cs` (con `Activo`, `EmpresaCodigo`, etc.)
- ✅ Tabla `Proveedor` ya en BD (migración `20260526211801_AddDemoCrystal`)
- ✅ DTOs: `ProveedorDto`, `CrearProveedorRequest` en `DTOs/Compras/ComprasDto.cs`
- ✅ `GET /api/compras/proveedores` y `POST /api/compras/proveedores`
- ❌ Falta `PUT` (editar) y `PATCH` (toggle activo)

**Frontend** (`c:\dev\puma-pos\src\`)
- ✅ `fetchProveedores`, `crearProveedor` en `lib/api/compras.ts`
- ✅ `useProveedores`, `useCrearProveedor` en `lib/hooks/useCompras.ts`
- ✅ Sidebar tiene link "Proveedores" → `/admin/suppliers` (página **no existe**)
- ❌ Falta la página ABM completa

---

## Backend — cambios mínimos

### 1. DTO nuevo
`DTOs/Compras/ComprasDto.cs`:
```csharp
public record EditarProveedorRequest(
    string RazonSocial,
    string? NombreFantasia,
    string? CUIT,
    string? Telefono,
    string? Email,
    string? Contacto
);
```

### 2. Service
`Services/Compras/IComprasService.cs` + `ComprasService.cs`:
- `Task<ProveedorDto> EditarProveedorAsync(int id, EditarProveedorRequest req)`
- `Task<ProveedorDto> ToggleActivoProveedorAsync(int id)` (invierte el flag)

Ambos: buscar por `Id`, actualizar campos, `SaveChangesAsync`, mapear a `ProveedorDto`. Tirar `NotFound` si no existe.

### 3. Controller
`Controllers/ComprasController.cs`:
- `PUT /api/compras/proveedores/{id}` → `EditarProveedorAsync`
- `PATCH /api/compras/proveedores/{id}/toggle-activo` → `ToggleActivoProveedorAsync`

No requiere migración. No requiere atributos adicionales (ya están bajo `[SoloDemoCrystal]`).

---

## Frontend

### 1. API + hooks
`lib/api/compras.ts` — agregar:
```ts
export const editarProveedor = (id: number, body: Omit<ProveedorDto, 'id' | 'activo'>) =>
  proxyFetch<ProveedorDto>(`compras/proveedores/${id}`, { method: 'PUT', body: JSON.stringify(body) });

export const toggleProveedor = (id: number) =>
  proxyFetch<ProveedorDto>(`compras/proveedores/${id}/toggle-activo`, { method: 'PATCH' });
```

`lib/hooks/useCompras.ts` — agregar `useEditarProveedor`, `useToggleProveedor`, invalidando `['compras','proveedores']`.

### 2. Página listado
**Nuevo:** `app/(app)/admin/proveedores/page.tsx`
- Gate `if (!demoCrystalEnabled) notFound()`
- Header con título + botón "Nuevo proveedor" (`bg-brand-primary`)
- `SearchInput` para filtrar por razón social / nombre fantasía / CUIT
- Filtro "Mostrar inactivos" (checkbox/toggle)
- Tabla (mismo patrón que `clientes/page.tsx`):
  - Columnas: Razón social, Nombre fantasía, CUIT, Teléfono, Email, Estado, Acciones
  - Estado: badge "Activo" (`bg-brand-primary/10 text-brand-primary`) o "Inactivo" (`bg-pumas-red/10 text-pumas-red`)
  - Acciones: botón Editar (lápiz) y botón Desactivar/Activar
- Skeleton inline mientras carga (replicando la tabla — ver `docs/conventions/skeletons.md`)
- Empty state cuando no hay proveedores
- Tokens semánticos (NO `slate-*`, `gray-*`, etc.)

### 3. Modal reutilizable
**Nuevo:** `components/admin/proveedores/ProveedorModal.tsx`
- Props: `{ isOpen, onClose, proveedor?: ProveedorDto | null }`
  - Si `proveedor` viene poblado → modo edición (llama `useEditarProveedor`)
  - Si `proveedor` es `null/undefined` → modo creación (llama `useCrearProveedor`)
- Campos: Razón social*, Nombre fantasía, CUIT, Teléfono, Email, Contacto
- Validación: razón social requerida
- Mostrar error del backend con el patrón `bg-pumas-red/10 border border-pumas-red/25`
- Botones: Cancelar / Guardar (con spinner `Loader2` mientras `isPending`)

### 4. Sidebar
**Editar** `components/admin/Sidebar.tsx` línea 14:
```
{ href: '/admin/suppliers', label: 'Proveedores', icon: Truck }
```
→ cambiar a `'/admin/proveedores'`.
Verificar también `components/shared/Sidebar.tsx` por si tiene el mismo link.

---

## Verificación

1. Ir a `/admin/proveedores` → ver listado vacío o con los que estén en BD
2. Click "Nuevo proveedor" → modal → completar → guardar → aparece en la tabla
3. Click "Editar" en una fila → modal con datos pre-cargados → modificar → guardar → datos actualizados
4. Click "Desactivar" → badge pasa a "Inactivo" → el proveedor sigue visible si está el toggle "mostrar inactivos"
5. Click "Activar" en uno inactivo → vuelve a "Activo"
6. Filtrar por texto → solo aparecen los matchs

---

## Orden de implementación

```
1. Backend: DTO + service + endpoints PUT/PATCH       (~20 min)
2. Frontend: API + hooks                              (~5 min)
3. Frontend: ProveedorModal.tsx                       (~20 min)
4. Frontend: app/admin/proveedores/page.tsx           (~30 min)
5. Frontend: sidebar (cambiar ruta)                   (~2 min)
6. Rebuild backend en Docker + verificar              (~5 min)
```

## Notas

- La entidad ya tiene `Activo` así que **no hay migración**
- El listado del backend hoy filtra `Activo == true` o trae todos? Hay que **verificar** y, si filtra, agregar param `?incluirInactivos=true` para que el toggle del front funcione
- Convenciones React: leer `docs/conventions/react-quality.md` antes de crear el `.tsx` del modal y de la página
