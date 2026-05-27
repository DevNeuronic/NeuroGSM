# Versionado Automático

## Qué hace

Cada vez que se pushea a `dev`, `staging` o `main`, el CI crea automáticamente un tag de versión semver y un GitHub Release.

## Cómo funciona

1. Se pushea código a una rama con deploy (`dev`, `staging`, `main`)
2. El CI corre lint, typecheck y tests
3. Si pasan, `github-tag-action` lee los commits desde el último tag y determina el bump
4. Crea un tag git y un GitHub Release
5. Commitea `version.json` en la raíz del repo con la versión actual
6. Vercel/Railway detecta el push y hace rebuild — el endpoint `/api/version` ya tiene el tag

## Tags por entorno

| Rama | Sufijo | Ejemplo | Tipo de release |
|------|--------|---------|-----------------|
| `dev` | `-dev.N` | `v0.1.0-dev.0`, `v0.1.0-dev.1` | Pre-release |
| `staging` | `-rc.N` | `v0.1.0-rc.0`, `v0.1.0-rc.1` | Pre-release |
| `main` | _(ninguno)_ | `v0.1.0`, `v0.2.0` | Release estable |

## Bump de versión según commit

| Prefijo del commit | Bump | Ejemplo |
|---|---|---|
| `feat:` / `feat(scope):` | minor (v0.1.0 → v0.2.0) | `feat(pos): agregar cierre de caja` |
| `fix:` / `fix(scope):` | patch (v0.1.0 → v0.1.1) | `fix(auth): corregir logout` |
| `refactor:`, `test:`, `chore:`, `docs:` | patch | `chore: actualizar deps` |
| Sin prefijo | patch (default) | `update readme` |

Si hay múltiples commits, se usa el bump más alto.

## Endpoint `/api/version`

Cada app expone un endpoint que devuelve:

```json
{
  "version": "v0.1.0-rc.1",
  "commit": "0842fff",
  "branch": "staging",
  "env": "preview",
  "deployedAt": "2026-05-14T12:00:00.000Z"
}
```

Este endpoint es universal — funciona en Vercel, Railway o cualquier host. Lee la versión de `version.json` (commiteado por el CI) y las variables de entorno del host para commit, branch y env.

## Archivos involucrados

- `.github/workflows/ci.yml` — job `version` que crea tags y commitea `version.json`
- `version.json` — archivo en la raíz con `{"version":"v0.1.0-rc.1"}`, actualizado por el CI
- `src/app/api/version/route.ts` — endpoint que expone la info de versión (Next.js)
