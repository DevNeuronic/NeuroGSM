# Convenciones del proyecto

Antes de crear o modificar código, leer las convenciones relevantes en [docs/conventions/](docs/conventions/):

- **[UI — Colores y temas](docs/conventions/ui-colors.md)** — usar tokens semánticos. **Nunca** `slate-*`, `gray-*`, `green-*`, etc.
  Mapeo rápido: fondo página `bg-brand-secondary`, card/input `bg-surface`, texto principal `text-foreground`, secundario `text-foreground-muted`, borde `border-surface-border`, botón `bg-brand-primary`.
- **[UI — Skeletons](docs/conventions/skeletons.md)** — cada skeleton replica fielmente la UI final (inline, mismos wrappers/grid). No usar genéricos ni `loading.tsx`.
- **[Commits](docs/conventions/commits.md)** — Conventional Commits (`feat:`, `fix:`, `refactor:`). El CI genera tags semver automáticamente.
- **[React Quality](docs/conventions/react-quality.md)** — react-doctor score actual 98/100, **nunca bajar**. Antes de crear o editar cualquier `.tsx`, **leer `docs/conventions/react-quality.md`** y cumplir todas las reglas.
- **[Backend API](docs/conventions/backend-api.md)** — ante dudas sobre endpoints, params o tipos, consultar `swagger.json` en la raíz. No adivinar.
- **[Estructura docs](docs/conventions/docs-structure.md)** — todo `.md` generado (planes, specs, auditorías) va dentro de `docs/` en su subcarpeta. Nunca dejar suelto en raíz.
- **[Flujo de releases](docs/conventions/release-flow.md)** — promoción dev → staging → main, tags automáticos por branch, y cómo resolver el conflicto recurrente en `version.json`.
