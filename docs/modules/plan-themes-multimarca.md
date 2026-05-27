# Sistema de Themes Multi-Marca

## Objetivo

Permitir cambiar el tema visual de la app entre múltiples marcas durante desarrollo, sin modificar ningún componente existente. Los temas se persisten en una API REST propia y se pueden crear, editar y eliminar desde el panel de temas.

## Arquitectura

### Por qué funciona sin tocar Tailwind

Las clases como `bg-brand-primary` referencian `--color-brand-primary` (definida en `globals.css` con `@theme`). Al sobreescribir esas CSS variables en `document.documentElement.style` via JS, todos los componentes se actualizan automáticamente sin cambiar ningún `className`.

### Componentes del sistema

```
d:/dev/theme/          ← API REST (FastAPI + PostgreSQL + Docker)
d:/dev/puma-stg/       ← Frontend Next.js
```

## Backend — Theme API

Servicio independiente en `d:/dev/theme`. Ver [README completo](../../../theme/README.md).

### Levantar

```bash
cd d:/dev/theme
docker compose up -d
```

> Requiere Docker Desktop corriendo. Se inicia automáticamente al arrancar Docker Desktop si el contenedor ya fue creado.

### Bajar

```bash
docker compose down
```

### Tests

```bash
docker exec theme-api-1 sh -c "cd /app && python -m pytest tests/ -v"
```

### Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/themes` | Listar todos los temas |
| POST | `/themes` | Crear tema custom → 201 |
| PUT | `/themes/{id}` | Actualizar tema → 200 / 404 |
| DELETE | `/themes/{id}` | Eliminar tema → 204 / 403 / 404 |

Los temas con `is_default: true` no pueden eliminarse (403).

Documentación interactiva: [http://localhost:8001/docs](http://localhost:8001/docs)

## Frontend — Archivos involucrados

| Acción | Archivo |
|--------|---------|
| Interfaces + fallback | `src/config/themes.ts` |
| Context + API integration | `src/components/providers/ThemeProvider.tsx` |
| Proxy hacia theme API | `src/app/api/theme-proxy/[...path]/route.ts` |
| API functions | `src/lib/api/themes.ts` |
| React Query hooks | `src/lib/hooks/useApiThemes.ts` |
| Card de tema | `src/components/dev/ThemeCard.tsx` |
| Editor con color pickers | `src/components/dev/ThemeEditorModal.tsx` |
| Panel lateral | `src/components/dev/ThemePanel.tsx` |
| Botón flotante | `src/components/dev/ThemeSwitcher.tsx` |

### Env var requerida

En `.env.local`:
```
THEME_API_URL=http://localhost:8001
```

## Variables de color (ThemeColors)

| Variable | Uso |
|----------|-----|
| `brand-primary` | Color principal (botones, links, accents) |
| `brand-primary-dark` | Hover / estado activo del primary |
| `brand-secondary` | Fondo de página / canvas exterior |
| `brand-accent` | Color de acento secundario |
| `pumas-red` | Errores y acciones destructivas |
| `surface` | Fondo de cards, modales, inputs |
| `surface-border` | Bordes estándar |
| `foreground` | Texto principal |
| `foreground-muted` | Texto secundario / placeholders |

## Temas predeterminados (seeded en DB)

| ID | Marca | Paleta |
|----|-------|--------|
| puma | Puma (default) | Verde + gris claro |
| mcdonalds | McDonald's | Rojo + amarillo dorado |
| aws | Amazon AWS | Naranja + azul marino |
| mercadolibre | Mercado Libre | Amarillo + azul |
| github | GitHub | Negro + gris oscuro |
| spotify | Spotify | Verde neón + negro |
| netflix | Netflix | Rojo + negro |
| starbucks | Starbucks | Verde oscuro + crema |
| ibm | IBM | Azul cobalto + gris |
| cocacola | Coca-Cola | Rojo + blanco |

## Flujo de funcionamiento

1. App arranca → `ThemeProvider` aplica el `FALLBACK_THEME` (Puma) inmediatamente
2. `useApiThemes()` carga los temas desde la API en segundo plano
3. Cuando llegan, resuelve el tema guardado en `localStorage` y lo aplica
4. Usuario abre el panel → puede aplicar, crear, editar o eliminar temas
5. Editor tiene live preview: los CSS vars se aplican al root mientras el usuario elige colores
6. Al guardar → llama `POST /themes` o `PUT /themes/{id}` → invalida el cache de React Query

## Restricciones

- Solo disponible en desarrollo (`NEXT_PUBLIC_DEV_TOOLS=1`)
- No afecta ningún componente existente (todo via CSS vars)
- El tema Puma es el fallback si la API no responde
- Los temas predeterminados no pueden editarse ni eliminarse desde la UI
