# Plan — Búsqueda de cliente por nombre con autocomplete

## Contexto

Hoy el frontend solo puede buscar clientes por documento exacto (`GET /api/clientes/por-documento/{documento}`). El `CreateFacturaModal` y el `ClienteSelector` del POS replican ese flujo: input → botón Buscar → chip si encuentra.

Queremos sumar **búsqueda por nombre con sugerencias** mientras el usuario escribe (autocomplete), sin reemplazar la búsqueda por DNI/CUIT (que vive aparte).

## Decisiones tomadas

- **Mínimo de caracteres para disparar la búsqueda**: 3.
- **No incluir clientes deshabilitados** (`habilitado = false`) en los resultados.
- **No buscar por DNI/CUIT en este endpoint** — la búsqueda solo matchea contra campos de nombre.
- **Mostrar en cada sugerencia**: nombre + tipo doc + número de documento + categoría IVA.

## Backend (puma-pos-backend)

### Endpoint

`GET /api/clientes` — agregar query params:

| Param | Tipo | Default | Descripción |
|---|---|---|---|
| `busqueda` | string opcional | — | Match parcial case-insensitive contra `nombre`, `apellido`, `razonSocial`, `nombreFantasia`. **No** matchea documento/CUIT. |
| `pagina` | int | 1 | Existente |
| `porPagina` | int | 10 | Bajar default a 10 para autocomplete |
| `habilitado` | bool opcional | — | Si se pasa, filtra; el front mandará `true` |

### Reglas de matching

- Normalizar tildes (`unaccent` en Postgres) y case.
- Match con `ILIKE '%q%'` sobre los 4 campos (cualquiera que matchee).
- Ordenar por: prefix match primero (empieza con `q`), luego alfabético por nombre.

### Performance

- Si la tabla crece (> ~5k clientes), agregar extensión `pg_trgm` e índice GIN sobre los 4 campos concatenados:
  ```sql
  CREATE EXTENSION IF NOT EXISTS pg_trgm;
  CREATE INDEX idx_clientes_busqueda_trgm
    ON clientes USING gin (
      (coalesce(nombre,'') || ' ' || coalesce(apellido,'') || ' ' ||
       coalesce(razon_social,'') || ' ' || coalesce(nombre_fantasia,''))
      gin_trgm_ops
    );
  ```
- Para empresas chicas alcanza con `ILIKE` sin índice.

### Tests

- Match por nombre / apellido / razón social / nombre fantasía.
- Insensible a tildes y mayúsculas.
- No devuelve deshabilitados cuando `habilitado=true`.
- Paginación correcta con `busqueda`.

## Frontend (puma-pos)

### API client

`src/lib/api/clientes.ts` — extender `fetchClientes`:

```ts
fetchClientes(params?: {
  porPagina?: number;
  pagina?: number;
  busqueda?: string;
  habilitado?: boolean;
}): Promise<ClienteDto[]>
```

### Hook

Nuevo hook en `src/lib/hooks/useClientes.ts`:

```ts
export function useClientesBusqueda(query: string) {
  const q = query.trim();
  return useQuery({
    queryKey: ['clientes', 'busqueda', q],
    queryFn: () => fetchClientes({ busqueda: q, habilitado: true, porPagina: 10 }),
    enabled: q.length >= 3,
    staleTime: 30 * 1000,
  });
}
```

Debounce de **300 ms** sobre el input antes de actualizar `query` (usar `useDebounce` ya existente).

### Componente

Nuevo componente `src/components/shared/ClienteAutocomplete.tsx` (reusable):

- Props: `value: ClienteDto | null`, `onChange(c: ClienteDto | null)`, `onCreateRequest?: (texto: string) => void`.
- Estados:
  - Si `value`: chip verde con nombre + documento + X para quitar (igual al actual).
  - Si no: input con ícono lupa.
- Mientras el usuario escribe (≥3 chars, debounce 300ms):
  - Muestra dropdown con hasta 10 sugerencias.
  - Cada item: descripción en dos líneas (nombre grande, doc + categoría IVA chica).
  - Teclado: ↑/↓ navega, Enter selecciona, Esc cierra.
- Si `0` resultados: línea con botón **+ Crear cliente** (dispara `onCreateRequest` con el texto actual).

### Integración

1. **`CreateFacturaModal`**: reemplazar el bloque actual de DNI/CUIT por `ClienteAutocomplete`. Mantener el flujo de creación (abre `ClienteModal` con `documentoInicial=''`, `nombreInicial=texto` si tiene sentido).
2. **`ClienteSelector` del POS**: migrar al mismo componente para unificar UX. Decidir si se conserva la búsqueda por DNI separada (probablemente sí: el lector de códigos de barras escupe documentos numéricos).

### Notas de UX

- El autocomplete **no** debe disparar fetch antes de los 3 chars.
- Cancelar requests en vuelo cuando el query cambia (React Query lo hace automáticamente si el `queryKey` cambia).
- Mostrar un spinner pequeño dentro del input mientras `isFetching`.

## Orden de implementación

1. Backend: param `busqueda` + `habilitado`, tests, refrescar `swagger.json`. (1–2 h)
2. Frontend: `fetchClientes` extendido + `useClientesBusqueda`. (30 min)
3. Frontend: `ClienteAutocomplete` componente reusable + integración en `CreateFacturaModal`. (1–2 h)
4. Frontend (opcional): migrar `ClienteSelector` del POS. (30 min)
5. Si la tabla crece, evaluar índice trigram en el backend.

## Pendiente de decidir

- ¿El POS sigue con búsqueda por documento separada (caso lector de barras) o se unifica todo en el autocomplete?
- ¿La categoría IVA se muestra como código (`RI`, `CF`) o como descripción larga?
