# Setup cloud — Vercel + Railway

Deploy del stack en cloud mientras se espera el server on-prem del cliente. Vercel hostea el frontend; Railway hostea backend + PostgreSQL.

> Para el modelo on-prem (Docker + GHCR en server propio del cliente), ver [`puma-stack/deploy/README.md`](https://github.com/Neuronicti/puma-stack/blob/main/deploy/README.md). Para el contexto general y la decisión técnica, ver [plan-ghcr-images.md](plan-ghcr-images.md).

---

## Arquitectura

```
                   Usuario final (browser)
                            │
                            ▼
              ┌─────────────────────────────┐
              │     Vercel (edge global)     │
              │     puma-pos (Next.js)       │
              │                              │
              │     • SSR + ISR              │
              │     • API routes proxy       │
              │     • TLS automático         │
              └──────────────┬──────────────┘
                             │ HTTPS
                             ▼
              ┌─────────────────────────────┐
              │   Railway (Sao Paulo region)  │
              │                              │
              │   ┌──────────────────────┐  │
              │   │ puma-pos-backend     │  │
              │   │ (.NET 10 + Dockerfile)│  │
              │   └─────────┬────────────┘  │
              │             │                │
              │             ▼                │
              │   ┌──────────────────────┐  │
              │   │ Postgres (addon)     │  │
              │   └──────────────────────┘  │
              └─────────────────────────────┘
```

Vercel y Railway buildean **directo desde GitHub** cuando hay push. No usan las imágenes que se publican en GHCR — esas existen para el deploy on-prem futuro.

---

## Mapeo branches → entornos

| Branch | Vercel | Railway | URL típica |
|---|---|---|---|
| `main` | Production | Production | `puma.vercel.app` + `puma-pos-backend.up.railway.app` |
| `staging` | Preview (alias `staging`) | Staging service | `puma-staging.vercel.app` + `puma-pos-backend-staging.up.railway.app` |
| `dev` | Preview | Dev service | URLs efímeras |
| `feat/*` | Preview | — | URL efímera por commit |

> Cada `git push` a `main` o `staging` dispara **4 cosas en paralelo**:
> 1. Vercel buildea + deploya el frontend.
> 2. Railway buildea + deploya el backend.
> 3. GitHub Actions tagea `vX.Y.Z` y crea release con Discord notify.
> 4. GitHub Actions publica imágenes a GHCR (para on-prem futuro).

---

## Variables de entorno

### Vercel (frontend)

Settings → Environment Variables. Configurar para cada entorno (Production, Preview, Development):

| Variable | Production | Preview/Staging | Descripción |
|---|---|---|---|
| `BACKEND_URL` | `https://puma-pos-backend.up.railway.app` | `https://puma-pos-backend-staging.up.railway.app` | URL del backend Railway. **Server-side only** (no NEXT_PUBLIC_). |
| `EMPRESA_CODIGO` | `pumashop` (o el código real) | `pumashop` | Identificador del tenant. |
| `MAINTENANCE_MODE` | `false` | `false` | Activa banner de mantenimiento. |
| `NEXT_PUBLIC_DEV_TOOLS` | `0` | `1` | Habilita herramientas de dev en la UI. |
| `NEXT_PUBLIC_MAINTENANCE_MODE` | opcional | opcional | Alternativa pública a `MAINTENANCE_MODE` para uso desde el cliente. |

Vercel inyecta automáticamente:
- `VERCEL_GIT_COMMIT_SHA`, `VERCEL_GIT_COMMIT_REF`, `VERCEL_ENV` — usados por [src/app/api/version/route.ts](../../src/app/api/version/route.ts) para mostrar la versión.

### Railway (backend)

Variables del service del backend:

| Variable | Valor | Descripción |
|---|---|---|
| `ASPNETCORE_ENVIRONMENT` | `Production` (o `Staging`) | Determina qué `appsettings.{Env}.yaml` aplica. |
| `ASPNETCORE_URLS` | `http://+:${PORT}` | Railway inyecta `PORT` automáticamente. |
| `ConnectionStrings__Default` | Referencia al Postgres addon: `${{Postgres.DATABASE_URL}}` | Connection string completa. |
| `Jwt__Secret` | `openssl rand -base64 48` | Mínimo 32 chars. |
| `MercadoPago__AccessToken` | token producción/sandbox | Si aplica el módulo de pagos. |
| `Seed__IncludeDemoData` | `false` en prod, `true` en staging si querés data dummy | Idempotente: solo aplica con DB vacía. |
| `Cors__AllowedOrigins__0` | `https://puma.vercel.app` | El frontend Vercel debe estar permitido. |

Railway inyecta automáticamente:
- `RAILWAY_GIT_COMMIT_SHA`, `RAILWAY_GIT_BRANCH`, `RAILWAY_ENVIRONMENT_NAME`.

### Postgres (Railway addon)

Railway expone una `DATABASE_URL` con formato:

```
postgresql://user:pass@host:port/dbname
```

El backend usa `Host`, `Port`, `Database`, `Username`, `Password` por separado (`ConnectionStrings__Default`). Si Railway no expone esos componentes, usar `DATABASE_URL` y parsearla en el backend o setear cada componente como variable.

---

## Migraciones de DB

EF Core con provider Npgsql. Aplicarlas desde el backend tras el deploy:

```bash
# Opción A: dotnet ef desde local apuntando a Railway
dotnet ef database update \
  --project src/PumaShop.Api \
  --connection "$(railway variables get DATABASE_URL --service puma-pos-backend)"

# Opción B: ejecutar las migraciones en el arranque del contenedor (preferido para staging)
# Configurar en Program.cs: db.Database.Migrate() al startup
```

> Para producción real, **no** aplicar migraciones automáticamente al arranque. Hacerlo manual desde un release controlado.

---

## Sincronización del swagger

El hook PreToolUse del repo descarga `swagger.json` desde Railway staging cuando Claude empieza a trabajar (ver [memoria: reference_swagger_sync.md](file:///C:/Users/leand/.claude/projects/d--dev-puma-stg/memory/reference_swagger_sync.md)). Esto garantiza que el frontend siempre tenga el contrato actualizado.

Manualmente:

```bash
curl https://puma-pos-backend-staging.up.railway.app/swagger/v1/swagger.json \
  -o swagger.json
```

---

## Verificar versión deployada

Endpoint público que reporta SHA + branch + entorno:

```bash
curl https://puma.vercel.app/api/version
# {"sha":"c8ce8a2","ref":"main","env":"production"}

curl https://puma-pos-backend.up.railway.app/health  # si está implementado
```

---

## Domains

| Entorno | Dominio recomendado |
|---|---|
| Production frontend | `pos.cliente.com` (CNAME a Vercel) |
| Production backend | `api.cliente.com` (CNAME a Railway) |
| Staging | usar URLs default de cada plataforma |

Configurar en Vercel: Settings → Domains. En Railway: Settings → Networking → Custom Domains. Ambas plataformas emiten TLS automáticamente.

> Si el dominio del backend cambia, actualizar `BACKEND_URL` en Vercel.

---

## Operativa diaria

| Tarea | Cómo |
|---|---|
| Ver logs frontend | Vercel Dashboard → Deployments → ver runtime logs |
| Ver logs backend | `railway logs --service puma-pos-backend --follow` |
| Rollback frontend | Vercel Dashboard → Deployments → Promote previous |
| Rollback backend | Railway Dashboard → Deployments → Redeploy previous |
| Bajar DB local de Railway | `railway run pg_dump -Fc > local.dump` |
| Restaurar DB local a Railway | **NO** — usar UI o migración controlada |

---

## Costos esperados

| Servicio | Plan | Costo aprox |
|---|---|---|
| Vercel | Hobby (1 proyecto) o Pro | $0–$20/mes |
| Railway | Pay-as-you-go (~$5 mínimo + uso) | $5–$15/mes para staging chico |
| Postgres addon | Incluido en Railway, escala con uso | parte del costo Railway |
| GHCR (privado) | Gratis para repos privados de la org | $0 |

Para staging chico, ~$10–25/mes total.

---

## Troubleshooting

| Síntoma | Diagnóstico |
|---|---|
| Frontend deployea pero al login responde 500 | `BACKEND_URL` en Vercel está mal o el backend está caído. Probar `/api/debug-env`. |
| CORS error en console | Falta `Cors__AllowedOrigins__0` en Railway con la URL exacta de Vercel. |
| Auth no persiste tras refresh | Cookies seguras requieren HTTPS. Verificar que `NODE_ENV=production` en Vercel para que las cookies tengan `Secure`. |
| Deploy Railway falla en build | Dockerfile del backend funciona local pero Railway tiene timeout — escalar el plan o revisar `dotnet publish` flags. |
| Vercel deploy queda en "Building" largo | Caché desactualizado. Settings → Caches → Purge. |
| Versión correcta en `/api/version` pero UI vieja | CDN cache de Vercel. Esperar 5min o redeploy desde dashboard. |

---

## Migración cloud → on-prem (futuro)

Cuando se entregue el server on-prem del cliente:

1. **Backup full de la DB Railway** + transferir al server local.
2. Setup del server siguiendo [`puma-stack/deploy/README.md`](https://github.com/Neuronicti/puma-stack/blob/main/deploy/README.md).
3. Restore del dump en el Postgres del server.
4. Cutover DNS — cambiar el dominio del cliente para apuntar a la IP local (o usar `puma.local` interno).
5. Validar smoke test, después apagar el service de Railway.

Vercel/Railway quedan disponibles como **fallback** durante una semana o dos antes de bajarlos definitivamente.
