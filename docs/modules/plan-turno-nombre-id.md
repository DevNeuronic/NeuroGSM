# Plan: Integrar `turnoNombreId` en apertura de caja y filtro de turnos

> Fecha: 2025-05-13

El backend ahora gestiona los "nombres de turno" como entidades con ID (`TurnoNombre`). Hay que:
1. Reemplazar el campo libre `nombreTurno: string` por `turnoNombreId: int` (obligatorio) al abrir caja.
2. Consumir el nuevo endpoint `GET /api/caja-turnos/nombres` para obtener las opciones disponibles.
3. Agregar el filtro `turnoNombreId` en `/pos/turnos` y en `/admin/cajas/auditoria`.

---

## Datos del Swagger (fuente de verdad)

**`TurnoNombreDto`** — `{ id: int, nombre: string, orden: int }`

**`AbrirCajaTurnoRequest`** (actualizado) — ya **no tiene** `nombreTurno: string`, ahora tiene:
```json
{ "cajaId": "uuid", "turnoNombreId": int, "aperturaDetalle": [...] }
```

**`CajaTurnoDto`** (actualizado) — reemplazó `nombreTurno: string | null` por:
- `turnoNombreId: int | null`
- `turnoNombreNombre: string | null`

**`GET /api/caja-turnos`** — nuevo query param: `turnoNombreId: int`

---

## Cambios por archivo

### 1. `src/lib/api/caja-turnos.ts` — Capa API

- **Nuevo type `TurnoNombreDto`**: `{ id: number; nombre: string | null; orden: number }`
- **Actualizar `CajaTurnoDto`**: quitar `nombreTurno: string | null`, agregar `turnoNombreId: number | null` y `turnoNombreNombre: string | null`
- **Actualizar `AbrirCajaTurnoRequest`**: quitar `nombreTurno?: string | null`, agregar `turnoNombreId: number` (obligatorio)
- **Actualizar `CajaTurnosFilters`**: agregar `turnoNombreId?: number`
- **Actualizar `fetchCajaTurnos`**: enviar `turnoNombreId` como query param si está presente
- **Nueva función `fetchTurnoNombres()`**: `GET /api/proxy/caja-turnos/nombres` → `TurnoNombreDto[]`

### 2. `src/lib/hooks/useCajaTurnos.ts` — Hooks

- Importar `fetchTurnoNombres` y `TurnoNombreDto`
- Nuevo hook **`useTurnoNombres()`** — `useQuery` sobre `['turno-nombres']`

### 3. `src/app/(app)/pos/apertura/page.tsx` — Página Apertura

- Importar `useTurnoNombres`
- Reemplazar `<input>` de texto libre "Nombre del turno" → `<select>` con opciones de `TurnoNombreDto` ordenadas por `orden`
- State: `nombreTurno: string` → `turnoNombreId: number | ''`
- En `handleSubmit`: enviar `turnoNombreId: number` en vez de `nombreTurno`
- Quitar el `useEffect` que auto-llenaba `nombreTurno` con el nombre del usuario

### 4. `src/app/(app)/pos/turnos/page.tsx` — Página Turnos (filtro)

- Importar `useTurnoNombres`
- Agregar state `turnoNombreId` para el nuevo filtro
- Agregar `<select>` de filtro con opciones de `turnoNombres` (+ opción "Todos")
- Pasar `turnoNombreId` al hook `useCajaTurnos`
- Donde se muestra `t.nombreTurno`, cambiar a `t.turnoNombreNombre`

### 5. `src/app/(app)/admin/cajas/auditoria/page.tsx` — Auditoría (filtro)

- Importar `useTurnoNombres`
- Agregar state `turnoNombreId` para el nuevo filtro
- Agregar `<select>` de filtro (4ª columna en el grid de filtros, pasar a `grid-cols-4`)
- Pasar `turnoNombreId` al hook `useCajaTurnos`

---

## Verificación

- `pnpm build` sin errores de TypeScript
- Verificar visualmente apertura, turnos y auditoría
