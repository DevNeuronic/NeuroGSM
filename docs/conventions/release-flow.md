# Flujo de releases

Cómo promover cambios entre los tres ambientes y cómo se generan tags, releases y notificaciones a Discord.

## Branches y ambientes

| Branch | Ambiente | Tag generado | Discord |
|--------|----------|--------------|---------|
| `dev` (frontend) / `development` (backend) | dev | `vX.Y.Z-dev.N` | no notifica |
| `staging` | staging | `vX.Y.Z-rc.N` | notifica |
| `main` | production | `vX.Y.Z` | notifica |

Cada push a uno de estos branches dispara el job `version` del workflow CI, que:
1. Lee los commits desde el último tag.
2. Genera el siguiente tag según [Conventional Commits](./commits.md).
3. Crea un GitHub Release.
4. Commitea `version.json` al branch con `[skip ci]` (lo lee `/api/version`).
5. Publica imagen Docker en GHCR.

## Promoción dev → staging

### Paso 1 — Asegurarse de que `dev` está listo
- Todos los PRs de features ya están mergeados.
- El CI del último push está verde.
- Probaste lo que querés promover en el ambiente dev real.

### Paso 2 — Abrir el PR

```bash
gh pr create --base staging --head dev --title "Promover dev a staging"
```

Backend: usar `--head development`.

### Paso 3 — Resolver el conflicto en `version.json`

**Esperá conflicto siempre.** `dev` y `staging` mantienen series distintas (`-dev.N` vs `-rc.N`) del mismo archivo. Git no puede mergearlas solo.

**Resolución vía GitHub UI:**
1. En el PR, botón "Resolve conflicts".
2. Editar `version.json` dejando el contenido del lado **staging** (descartar el de dev).
3. "Mark as resolved" → "Commit merge".

**Resolución vía CLI (más rápida):**
```bash
git checkout staging
git pull origin staging --ff-only
git merge origin/dev --no-ff
# git marca conflict en version.json
git checkout --ours version.json
git add version.json
git commit --no-edit
git push origin staging
```

El push cierra el PR automáticamente y dispara el CI que regenera `version.json` con el nuevo tag rc.

### Paso 4 — Mergear y verificar
- Botón **"Create a merge commit"** (NO squash — preservar history de Conventional Commits).
- El CI corre y notifica Discord 🧪.
- Vercel / Railway deploya.
- Dashboard refleja la nueva versión.

## Promoción staging → main (production)

Mismo flujo que dev → staging. El conflicto en `version.json` se da igual: resolver tomando el lado **main**. El CI genera `vX.Y.Z` (sin sufijo), Discord notifica 🚀, deploy a producción.

## Sync inverso staging → dev (post-hotfix)

Si alguien metió un hotfix directo en `staging`, `dev` queda atrás. Traerlo:

```bash
git checkout dev
git pull origin dev --ff-only
git merge origin/staging --no-ff
git checkout --ours version.json
git add version.json
git commit --no-edit
git push origin dev
```

Acá `--ours` mantiene la versión de `dev` (estamos parados en dev). El CI regenera `version.json` con el siguiente `-dev.N`.

## Por qué `version.json` siempre conflictúa

El workflow commitea `{"version":"vX.Y.Z-..."}` a cada branch para que `/api/version` sirva la versión real desplegada. Cada serie (dev/rc/prod) tiene su propio histórico y `git merge` no tiene manera de combinarlos.

**Alternativa para eliminar el conflicto de raíz:** generar `version.json` en build time (Vercel/Railway/Docker) leyendo el tag git, sin commitearlo. Requiere refactor de los workflows + `VersionController.cs` (backend) + `route.ts` (frontend). No es prioritario mientras la resolución manual sea ocasional.

## Atajos útiles

```bash
# Ver últimos releases de un repo
gh release list -R Neuronicti/puma-pos --limit 10

# Ver runs recientes del CI
gh run list -R Neuronicti/puma-pos --limit 10

# Ver estado del dashboard
# https://neuronic-hub.vercel.app
```
