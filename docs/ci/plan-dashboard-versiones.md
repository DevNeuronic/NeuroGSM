# Plan: Dashboard de Versiones

App independiente que muestra la versión deployada de cada servicio en cada entorno.

## Objetivo

Una tabla que muestre de un vistazo qué versión está corriendo en cada ambiente:

```
┌──────────────┬─────────────────┬─────────────────┬─────────────────┐
│ Servicio     │ Dev             │ Staging         │ Production      │
├──────────────┼─────────────────┼─────────────────┼─────────────────┤
│ Frontend     │ v0.2.0-dev.3    │ v0.2.0-rc.1     │ v0.1.0          │
│ Backend      │ v0.5.0-dev.7    │ v0.5.0-rc.2     │ v0.4.0          │
└──────────────┴─────────────────┴─────────────────┴─────────────────┘
```

## Arquitectura

```
Dashboard (repo aparte)
    │
    ├── GET https://puma-dev.vercel.app/api/version
    ├── GET https://puma-stg.vercel.app/api/version
    ├── GET https://puma.vercel.app/api/version
    ├── GET https://api-dev.railway.app/api/version
    ├── GET https://api-stg.railway.app/api/version
    └── GET https://api.railway.app/api/version
```

Cada endpoint devuelve:

```json
{
  "version": "v0.2.0-rc.1",
  "commit": "0842fff",
  "branch": "staging",
  "env": "preview",
  "deployedAt": "2026-05-14T12:00:00.000Z"
}
```

## Stack recomendado

HTML + CSS + JS vanilla (o React/Next.js si querés). No necesita backend propio, solo hace fetch a los endpoints.

## Implementación

### 1. Configuración de servicios

```typescript
const services = [
  {
    name: "Frontend",
    endpoints: {
      dev: "https://puma-dev.vercel.app/api/version",
      staging: "https://puma-stg.vercel.app/api/version",
      production: "https://puma.vercel.app/api/version",
    },
  },
  {
    name: "Backend",
    endpoints: {
      dev: "https://api-dev.railway.app/api/version",
      staging: "https://api-stg.railway.app/api/version",
      production: "https://api.railway.app/api/version",
    },
  },
];
```

### 2. Fetch de versiones

```typescript
async function fetchVersions() {
  const results = [];

  for (const service of services) {
    const row = { name: service.name, envs: {} };

    for (const [env, url] of Object.entries(service.endpoints)) {
      try {
        const res = await fetch(url);
        row.envs[env] = await res.json();
      } catch {
        row.envs[env] = { version: "unreachable", error: true };
      }
    }

    results.push(row);
  }

  return results;
}
```

### 3. Renderizado de tabla

Mostrar por cada celda:
- **Versión** (tag): `v0.2.0-rc.1`
- **Commit**: `0842fff` (link a GitHub)
- **Fecha de deploy**: `hace 2 horas`

Colores sugeridos:
- Verde: producción con release estable
- Amarillo: staging con `-rc`
- Azul: dev con `-dev`
- Rojo: si el fetch falla (servicio caído)

### 4. CORS

Los endpoints `/api/version` deben permitir CORS desde el dominio del dashboard. En Next.js:

```typescript
export function GET() {
  return NextResponse.json(BUILD_INFO, {
    headers: { "Access-Control-Allow-Origin": "*" },
  });
}
```

## Features opcionales

- [ ] Auto-refresh cada 60 segundos
- [ ] Comparar versiones entre entornos (ej: staging está 3 commits adelante de prod)
- [ ] Historial de deploys
- [ ] Notificación cuando staging y prod están desincronizados
- [ ] Link directo al GitHub Release de cada versión

## Pasos para crear el repo

1. Crear repo `version-dashboard` (o similar)
2. HTML/JS estático deployado en Vercel (gratis)
3. Configurar las URLs de cada servicio/entorno
4. Agregar CORS a los endpoints `/api/version` de cada app
