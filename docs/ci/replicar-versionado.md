# Guía: Replicar versionado automático en otro proyecto

## Requisitos previos

- Repositorio en GitHub
- Ramas `dev`, `staging` y `main` (o las que uses)
- Deploy automático desde esas ramas (Vercel, Railway, etc.)

## Paso 1: Agregar el job de versionado al CI

En `.github/workflows/ci.yml`, agregar las ramas con deploy al trigger:

```yaml
on:
  push:
    branches: [main, staging, dev]
```

Agregar el job `version` (después del job de tests):

```yaml
  version:
    name: Auto version tag
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/staging' || github.ref == 'refs/heads/dev'
    needs: [unit]  # o el nombre de tu job de tests
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Bump version and tag (production)
        if: github.ref == 'refs/heads/main'
        id: tag-prod
        uses: mathieudutour/github-tag-action@v6.2
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          default_bump: patch
          tag_prefix: v

      - name: Bump version and tag (staging)
        if: github.ref == 'refs/heads/staging'
        id: tag-stg
        uses: mathieudutour/github-tag-action@v6.2
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          default_bump: patch
          tag_prefix: v
          pre_release_branches: staging
          append_to_pre_release_tag: rc

      - name: Bump version and tag (dev)
        if: github.ref == 'refs/heads/dev'
        id: tag-dev
        uses: mathieudutour/github-tag-action@v6.2
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          default_bump: patch
          tag_prefix: v
          pre_release_branches: dev
          append_to_pre_release_tag: dev

      - name: Create GitHub Release (production)
        if: steps.tag-prod.outputs.new_tag
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.tag-prod.outputs.new_tag }}
          generate_release_notes: true

      - name: Create GitHub Release (staging)
        if: steps.tag-stg.outputs.new_tag
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.tag-stg.outputs.new_tag }}
          prerelease: true
          generate_release_notes: true

      - name: Create GitHub Release (dev)
        if: steps.tag-dev.outputs.new_tag
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.tag-dev.outputs.new_tag }}
          prerelease: true
          generate_release_notes: true

      - name: Commit version.json
        run: |
          TAG="${{ steps.tag-prod.outputs.new_tag || steps.tag-stg.outputs.new_tag || steps.tag-dev.outputs.new_tag }}"
          if [ -n "$TAG" ]; then
            echo "{\"version\":\"$TAG\"}" > version.json
            git config user.name "github-actions[bot]"
            git config user.email "github-actions[bot]@users.noreply.github.com"
            git add version.json
            git commit -m "chore: update version to $TAG [skip ci]"
            git push
          fi
```

## Paso 2: Crear `version.json` en la raíz

```json
{"version":"dev"}
```

Este archivo lo va a actualizar el CI automáticamente.

## Paso 3: Crear el endpoint `/api/version`

### Next.js (frontend)

Crear `src/app/api/version/route.ts`:

```typescript
import { NextResponse } from "next/server";
import versionFile from "../../../../version.json";

const BUILD_INFO = {
  version: versionFile.version || "dev",
  commit:
    (process.env.VERCEL_GIT_COMMIT_SHA ||
    process.env.RAILWAY_GIT_COMMIT_SHA ||
    process.env.GIT_COMMIT_SHA ||
    "local").slice(0, 7),
  branch:
    process.env.VERCEL_GIT_COMMIT_REF ||
    process.env.RAILWAY_GIT_BRANCH ||
    process.env.GIT_BRANCH ||
    "local",
  env:
    process.env.VERCEL_ENV ||
    process.env.RAILWAY_ENVIRONMENT_NAME ||
    process.env.NODE_ENV ||
    "development",
  deployedAt: new Date().toISOString(),
};

export function GET() {
  return NextResponse.json(BUILD_INFO);
}
```

### Express / Fastify (backend)

```typescript
import versionFile from "../version.json";

app.get("/api/version", (req, res) => {
  res.json({
    version: versionFile.version || "dev",
    commit: (process.env.RAILWAY_GIT_COMMIT_SHA || process.env.GIT_COMMIT_SHA || "local").slice(0, 7),
    branch: process.env.RAILWAY_GIT_BRANCH || process.env.GIT_BRANCH || "local",
    env: process.env.RAILWAY_ENVIRONMENT_NAME || process.env.NODE_ENV || "development",
    deployedAt: new Date().toISOString(),
  });
});
```

### Spring Boot / Java (backend)

Leer `version.json` desde resources y exponerlo en un controller GET `/api/version`.

## Paso 4: Verificar

1. Pushear a `staging`
2. Esperar que el CI termine
3. Verificar que se creó un tag en GitHub → Tags
4. Hacer `GET https://<tu-app>/api/version` y verificar que devuelve la versión

## Checklist

- [ ] CI con job `version` en `.github/workflows/ci.yml`
- [ ] `version.json` en la raíz del repo
- [ ] Endpoint `/api/version` en la app
- [ ] Usar conventional commits (`feat:`, `fix:`, etc.)
