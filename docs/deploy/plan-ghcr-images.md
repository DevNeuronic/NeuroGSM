# Plan — Deploy dual: cloud actual + on-prem futuro

> **Estado:** en ejecución. Fases 1 y 2 completadas.
> **Última revisión:** 2026-05-21.
> **Repos afectados:** `puma-stg`, `puma-pos-backend`, `puma-stack`.

---

## 1. Contexto

Tenemos dos horizontes de deploy que **conviven**:

| Horizonte | Frontend | Backend | DB | Estado |
|---|---|---|---|---|
| **Hoy (cloud)** | Vercel | Railway | Railway (Postgres addon) | Activo |
| **Futuro (on-prem)** | Docker en server cliente | Docker en server cliente | Docker en server cliente | Server pendiente de entrega |

Vercel y Railway buildean directo desde GitHub — no usan Docker images publicadas. **Pero** podemos preparar el flujo on-prem en paralelo sin tocar nada del cloud actual: publicar imágenes en GHCR es un canal adicional que no interfiere.

### Por qué dejar todo armado ya

1. **Cero costo** de tener el CI publicando a GHCR mientras tanto.
2. **Cuando llegue el server**, copy-paste y deploy en una tarde, no una semana.
3. **Fallback inmediato** si Vercel/Railway tienen problemas (poco probable, pero gratis).
4. **Documentación fresca**, no escrita a último momento.

---

## 2. Solución propuesta

### Para cloud (hoy)
- **Frontend:** Vercel sigue como está. Auto-deploy en push a `main` (prod) y branches `staging`/`dev` como preview.
- **Backend:** Railway sigue como está. Build desde GitHub usando el `Dockerfile`.
- **DB:** Postgres addon de Railway.

### Para on-prem (futuro)
- El servidor del cliente **no compila código**, solo descarga imágenes de GHCR.
- Imágenes versionadas con el mismo tag semver que genera el CI actual (`vX.Y.Z`).
- Cliente clona solo `puma-stack`, edita `.env`, corre `docker compose up -d`.

---

## 3. Diagramas

### Estado dual (hoy + futuro corriendo en paralelo)

```
┌─────────────────────────┐         ┌─────────────────────────┐
│   puma-pos (frontend)    │         │ puma-pos-backend (.NET) │
│   push a main / tag v*   │         │   push a main / tag v*   │
└────────┬────────────┬───┘         └────────┬────────────┬────┘
         │            │                       │            │
         ▼            ▼                       ▼            ▼
   ┌─────────┐  ┌─────────────┐         ┌─────────┐  ┌─────────────┐
   │ Vercel  │  │ CI: build & │         │ Railway │  │ CI: build & │
   │ build & │  │ push GHCR   │         │ build & │  │ push GHCR   │
   │ deploy  │  │             │         │ deploy  │  │             │
   └────┬────┘  └──────┬──────┘         └────┬────┘  └──────┬──────┘
        │              │                      │              │
        ▼              ▼                      ▼              ▼
  ┌──────────┐  ┌──────────────┐       ┌──────────┐  ┌──────────────┐
  │ Cloud    │  │ ghcr.io/     │       │ Cloud    │  │ ghcr.io/     │
  │ Vercel   │  │ neuronicti/  │       │ Railway  │  │ neuronicti/  │
  │ (Next.js)│  │ puma-web     │       │ (.NET +  │  │ puma-api     │
  │          │  │ :vX.Y.Z      │       │ Postgres)│  │ :vX.Y.Z      │
  └──────────┘  └──────┬───────┘       └──────────┘  └──────┬───────┘
       ▲               │                     ▲               │
       │               │                     │               │
       │  (hoy)        │ (cuando             │  (hoy)        │ (cuando
       │ tráfico real  │  llegue server)     │ tráfico real  │  llegue server)
       │               ▼                     │               ▼
       │      ┌──────────────────────────────────────────────┐
       │      │       SERVER ON-PREM DEL CLIENTE              │
       │      │       ~/puma-stack/deploy/                    │
       │      │       docker compose pull + up -d             │
       │      └──────────────────────────────────────────────┘
       │
       └─ Clientes / cajeros usan la app vía Vercel + Railway
          hasta que se entregue el server on-prem
```

---

## 4. Cambios concretos por repo

### 4.1. `puma-pos-backend` — DONE ✅

Workflow `publish-image` agregado a [.github/workflows/ci.yml](../../../../puma-pos-backend/.github/workflows/ci.yml). Se dispara después del job `version`, usa el tag generado por `mathieudutour/github-tag-action`, y publica `ghcr.io/neuronicti/puma-api:vX.Y.Z` (más `:latest` solo en push a `main`).

Permissions: `packages: write`. Login con `GITHUB_TOKEN` (no requiere secrets adicionales).

### 4.2. `puma-stg` — DONE ✅

Mismo patrón. Publica `ghcr.io/neuronicti/puma-web:vX.Y.Z`. Sin cambios en el `Dockerfile` ni en el flujo de Vercel — Vercel ignora completamente este job.

### 4.3. `puma-stack` — PENDIENTE

Crear estructura nueva sin afectar el `docker-compose.yml` de dev local existente:

```
puma-stack/
├── docker-compose.yml            ← DEV LOCAL (intacto)
└── deploy/                       ← NUEVO (todo on-prem)
    ├── docker-compose.yml           image: ghcr.io/neuronicti/puma-web:${WEB_VERSION}
    ├── .env.example
    ├── Caddyfile                    (copia de puma-stg/deploy/)
    ├── README.md                    setup en cliente nuevo + release + rollback
    └── scripts/
        ├── backup.sh                (copia)
        ├── offsite-sync.sh          (copia)
        └── restore-test.sh          (copia)
```

### 4.4. `puma-stg/deploy/` — CONSERVAR temporalmente

**Cambio respecto al plan original:** no se borra. Razón: hasta que se valide el deploy on-prem real en una VM, mantener ambas referencias evita perder algo. Una vez probado el setup nuevo, se borra.

---

## 5. Plan de implementación (fases)

| Fase | Acción | Repo | Estado |
|------|--------|------|--------|
| **1** | Workflow `publish-image` en CI del backend | `puma-pos-backend` | ✅ DONE |
| **2** | Workflow `publish-image` en CI del frontend | `puma-stg` | ✅ DONE |
| **3** | Crear `puma-stack/deploy/` (compose + .env.example + Caddyfile + scripts + README) | `puma-stack` | ⏳ Pendiente |
| **4** | Documentar setup cloud actual (Vercel + Railway) en `docs/deploy/setup-cloud.md` | `puma-stg` | ⏳ Pendiente |
| **5** | Verificar que el CI publica una imagen real en GHCR tras el próximo push a `main` | ambos | ⏳ Pendiente (depende de push real) |
| **6** | Probar el deploy on-prem en una VM local | local | ⏳ Cuando haya tiempo |
| **7** | Borrar `puma-stg/deploy/` (queda en `puma-stack/deploy/`) | `puma-stg` | ⏳ Después de fase 6 OK |
| **8** | Migrar primer cliente real al on-prem | producción | ⏳ Cuando se entregue server |

**Nota:** las fases 3-5 se pueden ejecutar ahora sin afectar el deploy cloud que está corriendo.

---

## 6. Operativa

### 6.1. Release a cloud (hoy)

```
git push origin main
  ├─► Vercel: builda + deploya frontend a su edge
  ├─► Railway: builda + deploya backend en su VM
  ├─► GitHub CI: tagea vX.Y.Z + crea release + notifica Discord
  └─► GitHub CI: publica ghcr.io/neuronicti/puma-{web,api}:vX.Y.Z  ← para on-prem futuro
```

Nada cambia respecto a hoy. El cliente final accede a la app por la URL de Vercel.

### 6.2. Release a on-prem (futuro)

```bash
# En el server del cliente
cd ~/puma-stack/deploy
nano .env                       # bumpear WEB_VERSION o API_VERSION
docker compose pull
docker compose up -d
```

Rollback = volver a la versión anterior en `.env` + `up -d`. Tiempo: ~1 min.

### 6.3. Setup inicial cliente on-prem (futuro)

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

git clone git@github.com:Neuronicti/puma-stack.git ~/puma-stack
cd ~/puma-stack/deploy

# Login a GHCR con PAT read-only generado para este cliente
echo $GHCR_TOKEN | docker login ghcr.io -u puma-deploy --password-stdin

cp .env.example .env
nano .env                       # POSTGRES_PASSWORD, EMPRESA_CODIGO, versiones

docker compose pull
docker compose up -d
```

---

## 7. Decisiones tomadas

| Pregunta | Decisión | Motivo |
|---|---|---|
| Tag `latest` en GHCR | **Sí, pero solo desde push a `main`** | Útil para "última versión estable"; staging/dev solo usan tags inmutables |
| ¿Cómo distribuir PAT a clientes? | **Uno por cliente** | Permite revocar acceso sin afectar al resto |
| ¿Tag propio para `puma-stack`? | **No** | El contrato son las imágenes; el compose cambia poco |
| ¿Reusar `puma-stack` o crear `puma-deploy` aparte? | **Reusar `puma-stack`** | Hoy alcanza; separar más adelante si surge un caso de uso (ej: cliente solo accede al repo de deploy) |
| ¿Borrar `puma-stg/deploy/` ya? | **No** | Esperar a validar el setup nuevo en VM primero (fase 6 → 7) |

---

## 8. Open questions

| Pregunta | Para resolver |
|---|---|
| ¿Cómo se notifica al cliente de una nueva release on-prem? | Cuando se entregue el primer server. Por ahora, manual |
| ¿Watchtower o updates manuales en el cliente? | Por ahora manual (más control, sin sorpresas) |
| ¿Multi-tenancy en GHCR? | No por ahora. Si crece, evaluar `ghcr.io/neuronicti/puma-web-<cliente>` |
| ¿Mismo `EMPRESA_CODIGO` para todos los clientes on-prem? | No: cada cliente tiene su propio código en `.env` |

---

## 9. Lo que NO cambia

- Vercel y Railway siguen funcionando exactamente igual. Cero impacto.
- Estructura de 3 repos: sigue separada.
- CI existente (lint/typecheck/test/semver/discord): solo se **agrega** un job nuevo, nada se modifica.
- Tagging Conventional Commits → semver automático: sigue igual.
- El [docker-compose.yml de dev local](../../../../puma-stack/docker-compose.yml) en `puma-stack` raíz: intacto.
- [docs/deploy/PLAN.md](PLAN.md) (el plan original on-prem): queda como referencia histórica del modelo "todo local".

---

## 10. Cambios respecto al plan original (2026-05-21)

- **Contexto:** se aclara que el stack actual usa Vercel + Railway, y que ambos canales (cloud + on-prem) van a convivir.
- **Fase 5 (mover `puma-stg/deploy/`):** convertida en "copiar" + borrado posterior tras validación en VM.
- **Fase 4 nueva:** documentar el setup cloud existente, que antes no estaba.
- **Sección 6.1 nueva:** flujo de release dual (cloud + GHCR en paralelo).
- **Sección 7:** decisiones marcadas como tomadas, no abiertas.
