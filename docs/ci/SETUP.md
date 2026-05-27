# CI/CD — Tests automáticos en commits y PRs

Setup híbrido: **husky local** (pre-commit rápido) + **GitHub Actions** (suite
completa en push y PR). Branch protection en `main` impide mergear si CI falla.

---

## Resumen del flujo

| Acción | Qué corre | Dónde | Tiempo |
|---|---|---|---|
| `git commit` | lint-staged (eslint + jest related) + typecheck global | Local (husky) | <30 s |
| `git push` a feature branch | Job `unit` (lint + tsc + jest) | GitHub Actions | ~1-2 min |
| Abrir PR a `main` | Jobs `unit` + `e2e` | GitHub Actions | ~3-5 min |
| Merge a `main` | Jobs `unit` + `e2e` | GitHub Actions | ~3-5 min |

---

## Capa 1 — Pre-commit local (husky + lint-staged)

### Cómo funciona

Cuando hacés `git commit`, husky intercepta antes de crear el commit y corre:

1. **`lint-staged`** — solo sobre los archivos staged:
   - `*.{ts,tsx}`: `eslint --fix` + `jest --bail --findRelatedTests`
   - `*.{js,jsx,json,md,css}`: `eslint --fix`
2. **`tsc --noEmit`** — type check global del proyecto entero (atrapa errores
   cross-file que `findRelatedTests` no ve).

Si algo falla → el commit se aborta. Si pasa → commit normal.

### Archivos involucrados

```
.husky/pre-commit       ← script del hook
package.json            ← config de lint-staged + script "prepare"
```

### Skip de emergencia

```bash
git commit --no-verify -m "..."
```

Solo en emergencias reales. Si lo usás seguido, el setup está mal calibrado.

### Por qué NO corren los E2E acá

Los E2E tardan 3+ min y dependen del backend de staging. Bloquear cada commit
local con eso sería insufrible. Van solo en CI.

---

## Capa 2 — GitHub Actions

### Workflow

Archivo: `.github/workflows/ci.yml`. Dos jobs paralelos:

#### Job `unit` (siempre corre)
- `pnpm install --frozen-lockfile`
- `pnpm run lint`
- `pnpm run typecheck`
- `pnpm run test:ci` (jest con coverage)
- Sube el reporte de coverage como artifact (retención 7 días)

#### Job `e2e` (solo en PRs y push a main)
- `pnpm install --frozen-lockfile`
- `npx playwright install --with-deps chromium`
- `pnpm run e2e` (contra staging via `BACKEND_URL`)
- Sube `playwright-report/` como artifact si falla (para debug)

### Triggers

```yaml
on:
  pull_request:        # cualquier PR
  push:
    branches: [main]   # merges directos a main
```

Push a feature branches: corre **solo** el job `unit` para feedback rápido.
E2E queda reservado para PRs (ahorra minutos de Actions).

### Cancelación de runs viejos

Si pusheás dos veces seguidas al mismo branch, el primer run se cancela
automáticamente — solo importa el último commit.

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

---

## Setup inicial (una sola vez)

### 1. Instalar dependencias localmente

```bash
pnpm install
```

Con esto se instala husky + lint-staged y se activa el hook automáticamente
(via el script `prepare` del `package.json`).

> **Nota:** este proyecto usa **pnpm** (campo `packageManager` en `package.json`).
> No commitear `package-lock.json` ni `yarn.lock` — solo `pnpm-lock.yaml`.

### 2. Configurar secrets en GitHub

**Settings → Secrets and variables → Actions → New repository secret**:

| Nombre | Valor |
|---|---|
| `BACKEND_URL` | `https://puma-pos-backend-staging.up.railway.app/` |
| `EMPRESA_CODIGO` | `PUMA01` |

Sin esto, los E2E fallan porque el frontend no sabe a qué backend pegarle.

### 3. Habilitar branch protection en `main`

**Settings → Branches → Add branch ruleset**:

- Branch name pattern: `main`
- ✅ Require a pull request before merging
- ✅ Require status checks to pass before merging
  - Marcar: `Lint, typecheck & Jest` y `Playwright E2E`
- ✅ Require branches to be up to date before merging
- ✅ Do not allow bypassing the above settings *(opcional pero recomendado)*

Con esto **nadie puede mergear a `main` si CI falla**, ni siquiera por
push directo.

---

## Costo en GitHub Actions

Para repos privados, GitHub regala **2000 min/mes** en plan Free.

Estimación con esta config:

| Tipo de evento | Tiempo aprox. | Veces/mes razonable | Total min/mes |
|---|---|---|---|
| Push a feature branch (solo `unit`) | 2 min | 50 | 100 |
| PR (unit + e2e) | 5 min | 30 | 150 |
| Merge a main (unit + e2e) | 5 min | 30 | 150 |
| **Total estimado** | | | **~400 min/mes** |

Sobra holgado dentro del plan Free. Si en algún momento se queda corto,
suben a $4/mes por 3000 min adicionales.

---

## Mantenimiento

### Si el pre-commit empieza a tardar mucho

Probablemente jest está corriendo demasiados tests "relacionados". Opciones:

- Mover el `jest --findRelatedTests` de `lint-staged` a un `pre-push` hook (en
  vez de pre-commit).
- Cambiar el patrón de `lint-staged` para excluir tests de archivos que importan
  mucho (ej. utilidades cross-cutting).

### Si CI falla por timeout

Default de GitHub Actions es 6 horas. Si los E2E timean en 3 min como ahora,
no debería ser problema. Si crece la suite, sumá `timeout-minutes: 30` al job.

### Si querés correr CI manualmente

Desde Actions tab → seleccionar workflow → "Run workflow" (con el `workflow_dispatch`
trigger). No está habilitado todavía; agregalo en el `on:` del yml si lo necesitás:

```yaml
on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:    # ← agrega botón "Run workflow"
```

---

## Cómo se relaciona con Vercel

**Vercel y GitHub Actions son independientes.** Vercel sigue auto-deployando
cada push (preview en feature branches, prod en main) sin importar qué pase
con Actions.

Si querés que Vercel **no deployee** cuando CI falla:

- Opción A: en Vercel → Settings → Git → "Ignored Build Step" con un script
  que mire el status de Actions.
- Opción B: Vercel tiene una integración nativa con GitHub Status Checks que
  bloquea el deploy si los checks fallan. **Activala en Settings → Git → "Enable Status Checks"**.

Recomiendo B — es 1 click y queda atado al branch protection.

---

## Troubleshooting

| Síntoma | Causa probable | Solución |
|---|---|---|
| `husky: command not found` al hacer commit | Hook instalado antes de `pnpm install` | Correr `pnpm install` y reintentar |
| Pre-commit pasa local pero CI falla en lint | Versión distinta de eslint o ts | Sincronizar Node version (CI usa 20) |
| E2E pasan local pero fallan en CI | Diferencia de timing/render en runners de Linux | Aumentar timeouts puntuales o usar `waitFor` más explícitos |
| Coverage cae sin razón aparente | Jest no encuentra archivos por path absoluto | Verificar `moduleNameMapper` en `jest.config` |
| `pnpm install --frozen-lockfile` falla en CI | Lockfile desactualizado | Correr `pnpm install` local y commitear `pnpm-lock.yaml` |

---

## Roadmap futuro

| Mejora | Cuándo |
|---|---|
| Agregar **test de integración** del backend (cuando esté en Docker) en CI | Tras Fase 1 del deploy |
| **Vercel Preview** + E2E contra el preview URL en lugar de staging | Cuando staging quede saturado |
| **Visual regression** (Percy / Chromatic) | Si surgen bugs visuales recurrentes |
| **Dependabot** auto-PRs de updates | Recomendado activar ya, gratis |
| **CodeQL** security scanning | Recomendado activar ya, gratis |
