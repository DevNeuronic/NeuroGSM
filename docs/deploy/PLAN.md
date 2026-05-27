# Plan de Deploy — Puma POS On-Prem

Documento vivo. Última revisión: 2026-05-08.

---

## Cómo funciona el modelo "local + backup diario"

### La idea de "todo local"

La app **no depende de internet** para funcionar. Todo el ciclo —cajero abre caja,
vende, cierra turno— sucede dentro de la red interna del local:

```
┌─────────── Local del cliente ──────────────────┐
│                                                 │
│   PC cajero ──┐                                 │
│   PC cajero ──┼──► Server on-prem               │
│   PC cajero ──┘    (Linux + Docker)             │
│                       │                         │
│                       ├─ Next.js (UI)           │
│                       ├─ API .NET               │
│                       └─ Postgres ──► disco SSD │
│                                                 │
└─────────────────────────────────────────────────┘
```

Cada vez que un cajero cobra una venta:

1. El browser manda el pedido al server (mismo edificio, milisegundos).
2. El backend escribe la transacción en Postgres.
3. Postgres confirma cuando los datos están **en el disco físico** del server (no sólo en RAM).
4. La app le dice al cajero "OK".

La data vive en un único lugar: el archivo de Postgres en el disco del server.
**Si el disco se rompe, perdés todo lo que no tengas backupeado.**

### Cómo Postgres guarda los datos

Postgres no guarda "filas" como Excel. Tiene varias capas:

```
RAM (shared_buffers)  ← cache de páginas calientes
   │
   ▼
WAL (Write-Ahead Log) ← cada cambio se escribe acá PRIMERO, sequencial
   │
   ▼
Tablas en disco       ← se actualizan después, en background
```

**El WAL es la garantía de durabilidad.** Cuando hacés un INSERT, Postgres:

1. Anota el cambio en el WAL y lo flushea a disco.
2. Recién ahí responde "commit OK".
3. Eventualmente actualiza la tabla real.

Si se corta la luz en el medio, al reiniciar Postgres lee el WAL y reaplica los
cambios pendientes. **Por eso un UPS es crítico**: si el corte ocurre mientras
escribe el WAL, podés terminar con archivos corruptos.

### Qué hace `pg_dump` (el backup diario)

`pg_dump` es un **backup lógico**: pregunta a Postgres "¿qué hay adentro?" y
exporta todo a un archivo portable.

```
Postgres en vivo (con datos)
       │
       │  pg_dump pregunta: "¿qué tablas, qué filas, qué relaciones?"
       ▼
Archivo .dump (formato custom comprimido)
   ├── Schema (CREATE TABLE, índices, vistas, funciones)
   ├── Data (todas las filas)
   └── Constraints (foreign keys, etc.)
```

**Características importantes:**

- **Es consistente.** Postgres usa MVCC (multi-versión), así que `pg_dump` ve un
  "snapshot" coherente de la DB en un instante específico, incluso si hay otras
  transacciones corriendo en paralelo. No hay que parar la app para backupear.
- **Es portable.** El archivo `.dump` se puede restaurar en otra máquina, otra
  versión de Postgres, otro sistema operativo.
- **Es atómico desde el punto de vista del consumidor.** O el archivo está
  completo y bien, o falla. No te queda un backup "a medio hacer".
- **No incluye lo de afuera.** Solo data de Postgres. NO incluye: archivos
  subidos, configuración de Caddy, certificados, secrets en `.env`. Esos se
  backupean aparte (o se reconstruyen desde el repo).

### La línea de tiempo del día

```
00:00 ─────────────────────────────────── 23:59
       │                                    │
       │  ◄── operación normal ──►          │
       │  cajeros venden, transacciones     │
       │  se escriben en Postgres en vivo   │
       │                                    │
   03:00 │                                  │
       │  ┌─ pg_dump genera archivo .dump
       │  │  (~30 segundos para una DB chica)
       │  │  → ./deploy/backups/pumapos_20260508_030000.dump
       │  │
   03:01│  └─ rotación: borra dumps con +30 días
       │
   05:00│
       │  ┌─ rsync sube el archivo al VPS off-site
       │  │  (~10-30 seg para 100 MB con buena conexión)
       │  │
       │  └─ misma rotación off-site
       │                                    │
       ▼                                    ▼
```

Si el server se quema a las 14:00 hs, **lo último que tenés guardado es el dump
de las 03:00 de esa madrugada** → perdés ~11 horas de operación.

### Qué pasa con la data entre las 03:00 y el momento del desastre

Esta es la pregunta clave. **No hay magia que la recupere automáticamente.**
Las opciones son:

1. **Aceptás la pérdida** (estrategia A, lo que tenemos). Tenés que tener forma
   de re-tipear esas ventas: tickets impresos, cierre Z físico, fotos del cajero
   del día. En un POS chico esto es viable pero tedioso.
2. **PITR** (Point-In-Time Recovery, estrategia B que dejamos para después).
   Postgres copia continuamente el WAL a una carpeta separada → tenés "los
   cambios desde el último dump". En un desastre podés restaurar el dump y
   aplicar los WALs hasta el minuto del fallo. Pierdes minutos, no horas.
3. **Replicación** (estrategia D). Otro Postgres en otro lado escucha los WALs
   en tiempo real y mantiene una copia idéntica. Si el primario muere, el
   secundario tiene todo (o casi todo). Esto es HA (high availability), no
   backup propiamente dicho.

### El concepto de "3-2-1" aplicado a esto

Regla clásica de la industria:

```
3 copias de los datos
2 medios distintos
1 fuera del sitio
```

En este setup:

| Copia | Dónde | Medio |
|---|---|---|
| 1 | Postgres en vivo en el server | SSD del server |
| 2 | `deploy/backups/*.dump` en el server | SSD del server (mismo medio, diferente proceso) |
| 3 | VPS off-site | Disco del proveedor cloud |

La copia #3 salva del incendio/robo. Sin esa copia, las otras dos son sólo "la
misma cosa en el mismo edificio".

### Restore: cómo se reconstruye desde un dump

```
Archivo .dump
   │
   │  pg_restore lee el archivo
   ▼
Postgres vacío
   │
   ├─ Recrea schema (tablas, índices, etc.)
   ├─ Inserta filas
   └─ Aplica constraints al final
   │
   ▼
DB exactamente como estaba al momento del backup
```

**No hay "diff" ni merge.** Es full → vacío → full. Por eso la prueba mensual
del `restore-test.sh` no toca la prod, sino que crea una DB temporal aparte.

### Garantías y límites de este modelo

✅ **Garantiza:**

- La data vive en el servidor del cliente; nadie externo la ve.
- La operación nunca depende de internet; si cae internet → seguís funcionando.
- Si hay desastre total, podés volver al estado de hace ≤24 hs.
- El backup no afecta la operación (Postgres lo hace en caliente).

❌ **NO garantiza:**

- Cero pérdida de datos (perdés hasta 24 hs).
- Alta disponibilidad (si el server cae, hay downtime hasta levantar reemplazo).
- Recuperación instantánea (1-2 hs para reconstruir desde cero).

Para un POS de un local con 1-10 cajeros, este modelo es el sweet spot: simple
de operar, barato, y los riesgos están acotados a algo recuperable. Cuando el
negocio crezca y "perder 24 hs" sea inaceptable, saltás a PITR o replicación.

---

### 📌 Upgrade futuro: PITR — backup cada 15 minutos

> **Nota:** lo que sigue NO está implementado todavía. Es la evolución natural
> cuando "perder hasta 24 hs" se vuelva inaceptable. Documentado acá para que
> sepamos exactamente cómo activarlo el día que se decida.

#### Qué es

**PITR = Point-In-Time Recovery.** En vez de depender sólo del dump diario, le
pedimos a Postgres que **archive cada cambio** en cuanto sucede, en archivos
chicos llamados WAL segments. Cada WAL pesa ~16 MB y contiene minutos de
actividad. Combinando el último dump + todos los WALs posteriores, podés
reconstruir la DB en **cualquier instante exacto** entre el dump y el momento
del fallo.

```
   Dump diario (3 AM)
        │
        ▼
   [base de datos]
        │
        ├── WAL 03:15 ← cambios de 03:00 a 03:15
        ├── WAL 03:30 ← cambios de 03:15 a 03:30
        ├── WAL 03:45
        ├── ... (uno cada 15 min, o cuando llena 16 MB)
        └── WAL 14:00 ← último archivado antes del desastre
              │
              ▼
        Restore = dump + reaplicar WALs hasta las 13:58 (por ejemplo)
```

**Resultado:** RPO de ~5-15 min en vez de 24 hs.

#### Cómo funcionaría operativamente

| Aspecto | Backup diario actual (A) | PITR (B) |
|---|---|---|
| RPO (datos perdibles) | hasta 24 hs | ~5-15 min |
| RTO (tiempo de restore) | ~5 min | ~15-30 min |
| Espacio extra | ~30-50 MB/día | ~1-3 GB/día (depende de actividad) |
| Complejidad operativa | baja | media |
| Costo en VPS off-site | trivial | ~10× más espacio |

El cron diario sigue corriendo igual; PITR se suma encima.

#### Cambios técnicos necesarios

1. **Configurar `postgresql.conf`** vía variables o config mount al contenedor `db`:
   ```conf
   wal_level = replica
   archive_mode = on
   archive_command = 'test ! -f /backups/wal/%f && cp %p /backups/wal/%f'
   archive_timeout = 900            # forzar archivo cada 15 min mínimo
   max_wal_size = 1GB
   ```

2. **Volumen extra para WALs** en `docker-compose.yml`:
   ```yaml
   db:
     volumes:
       - db_data:/var/lib/postgresql/data
       - ./backups/wal:/backups/wal       # ← nuevo
   ```

3. **Limpieza de WALs viejos.** Tras cada `pg_dump` exitoso, los WALs anteriores
   al dump pueden borrarse. Postgres trae `pg_archivecleanup` para esto:
   ```bash
   pg_archivecleanup /backups/wal $(basename $LAST_DUMP_WAL)
   ```
   Sin esto, el directorio crece sin parar y llena el disco.

4. **Sync off-site de los WALs.** El `offsite-sync.sh` actual sólo sube los
   `.dump`. Habría que agregar `backups/wal/` al rsync.

5. **Script de restore PITR**, más complejo que un `pg_restore` plano:
   ```bash
   # 1. Detener Postgres
   # 2. Borrar /var/lib/postgresql/data
   # 3. pg_restore del dump base
   # 4. Crear recovery.signal y recovery.conf con:
   #      restore_command = 'cp /backups/wal/%f %p'
   #      recovery_target_time = '2026-05-08 13:58:00'
   # 5. Arrancar Postgres → aplica WALs hasta el target
   # 6. Promote: SELECT pg_wal_replay_resume();
   ```

6. **Test de PITR**, no sólo restore plano. Verificar que el target time
   funciona y que la data llega exactamente hasta ese punto.

#### Trade-offs honestos

**Pros:**

- RPO bajísimo sin necesidad de un segundo servidor.
- Te salva del clásico "alguien hizo `DELETE FROM ventas` sin WHERE a las 11 AM"
  → restaurás a las 10:59:59.
- Lo que ya tenemos sigue funcionando; PITR se suma.

**Contras:**

- Más superficie operativa: un proceso de archive que puede fallar silenciosamente
  (si se llena el disco, Postgres se traba esperando).
- El restore es más delicado y requiere haberlo probado al menos una vez.
- Espacio: WALs ocupan más que el dump.

#### Cuándo activarlo

Recomendación: **cuando ocurra cualquiera de estos disparadores:**

- El cliente reporta que "perder un día sería catastrófico".
- Pasa algún incidente real donde se perdieron horas de ventas.
- La DB pasa los 5 GB y el negocio creció lo suficiente para justificar el upgrade.
- Se suman más locales / cajeros y aumenta la criticidad.

**Esfuerzo de implementación:** ~2-4 horas de un dev con experiencia en Postgres,
+ un test de DR completo (otra hora). Cabe en un sprint.

---

## Arquitectura objetivo

```
LAN cliente
   │
   ▼
┌──────────────────────── Servidor on-prem (Ubuntu 24.04 LTS) ────────────────────────┐
│                                                                                      │
│   Caddy (80/443) ─── HTTPS interno (mkcert) ── puma.local                            │
│       │                                                                              │
│       ├──→ web (Next.js, :3000)  ─── BACKEND_URL=http://api:8080                     │
│       └──→ api (.NET 8, :8080)   ─── ConnectionStrings__Default → Host=db            │
│                                                                                      │
│   db (Postgres 16) ─── volumen db_data                                               │
│   backup (pg_dump cron 3 AM) ─── ./backups/                                          │
│                                                                                      │
└─────────────────┬────────────────────────────────────────────────────────────────────┘
                  │  rsync 5 AM (cron host)
                  ▼
            VPS off-site (rotación 30 días)
```

**Resumen:** un host Linux con Docker corriendo 5 contenedores. Frontend Next.js
y backend .NET hablan por la red interna; sólo Caddy expone puertos al host.
Acceso desde la LAN vía `https://puma.local`.

---

## Fase 0 — Lo que ya está hecho ✅

### Frontend (este repo)

| # | Item | Archivo | Estado |
|---|---|---|---|
| 1 | Suite E2E corre contra staging real | `e2e/helpers/auth.ts`, `e2e/helpers/pos.ts`, 11 specs | ✅ commit `5220f54` |
| 2 | Next.js configurado para self-hosting | `next.config.ts` (`output: 'standalone'`) | ✅ commit `4e25b69` |
| 3 | Dockerfile multi-stage del frontend | `Dockerfile`, `.dockerignore` | ✅ commit `4e25b69` |
| 4 | Stack docker-compose completo | `deploy/docker-compose.yml` | ✅ commit `4e25b69` |
| 5 | Reverse proxy con HTTPS interno | `deploy/Caddyfile` | ✅ commit `4e25b69` |
| 6 | Backup local diario + rotación 30 d | `deploy/scripts/backup.sh` | ✅ commit `4e25b69` |
| 7 | Sync off-site a VPS remoto | `deploy/scripts/offsite-sync.sh` | ✅ commit `4e25b69` |
| 8 | Test de restore mensual | `deploy/scripts/restore-test.sh` | ✅ commit `4e25b69` |
| 9 | Plantilla Dockerfile para backend | `deploy/backend.Dockerfile.example` | ✅ commit `4e25b69` |
| 10 | Documentación de operativa y DR | `deploy/README.md` | ✅ commit `4e25b69` |

---

## Fase 1 — Falta del lado del backend .NET 🟠

**Esto lo hace el equipo del backend en su propio repo.**

| # | Tarea | Detalle | Esfuerzo |
|---|---|---|---|
| 1.1 | Crear `Dockerfile` en el repo backend | Tomar como base `deploy/backend.Dockerfile.example`, ajustar paths del `.csproj` y el nombre del `.dll` final | 1-2 hs |
| 1.2 | Verificar provider Npgsql en EF Core | Que `Program.cs` use `UseNpgsql(...)` y no `UseSqlServer(...)` | 30 min |
| 1.3 | Leer connection string desde env var | `ConnectionStrings__Default` (variable que pasamos en compose). En .NET es automático si está en `appsettings.json` con ese nombre, pero verificar | 30 min |
| 1.4 | Decidir estrategia de migraciones | Opción A: correr `dotnet ef database update` manual antes de cada release. Opción B: aplicar migraciones al boot del contenedor (típicamente con `dbContext.Database.Migrate()` en `Program.cs`) — recomendado para entorno chico | 1-2 hs |
| 1.5 | Endpoint de health check | `/health` que devuelva 200 si la DB responde — útil para healthcheck del compose | 30 min |
| 1.6 | Build local de la imagen | `docker build -t puma-api:latest .` desde el repo backend, verificar que arranca | 30 min |
| 1.7 | Test de integración contra Postgres | Levantar `db` + `api` con compose, hacer un POST de login, verificar que conecta | 1 hs |

**Total Fase 1: ~6-8 horas del equipo backend.**

---

## Fase 2 — Provisión de infraestructura 🔴

| # | Tarea | Detalle | Quién | Costo |
|---|---|---|---|---|
| 2.1 | Conseguir el servidor on-prem | Hardware: 4 vCPU / 8 GB RAM / 100 GB SSD. Puede ser una PC fija dedicada o un mini-PC tipo NUC | Cliente | $$ una vez |
| 2.2 | UPS para el servidor | **CRÍTICO** — sin UPS un corte = posible corrupción de Postgres | Cliente | ~$100-200 |
| 2.3 | IP fija del server en la LAN | Reservar IP en el router (ej. `192.168.1.50`) por MAC | Vos / IT cliente | gratis |
| 2.4 | VPS off-site para backups | Cualquier proveedor (Hetzner, DO, OVH, Contabo). Lo más chico alcanza: 1 vCPU / 2 GB RAM / 40 GB | Vos | ~$5/mes |
| 2.5 | Decidir ruta para "puma.local" en clientes | Opción A: editar `/etc/hosts` en cada PC (≤5 clientes está bien). Opción B: configurar DNS local en el router (más prolijo) | Vos / IT cliente | gratis |

---

## Fase 3 — Setup del servidor (día del deploy) 🟢

Tiempo estimado: **medio día de trabajo enfocado**.

| # | Paso | Comando / acción | Tiempo |
|---|---|---|---|
| 3.1 | Instalar Ubuntu 24.04 LTS | ISO oficial, partición simple, usuario sin sudo, SSH habilitado | 30 min |
| 3.2 | Hardening básico | Deshabilitar SSH password (sólo key), actualizar paquetes, instalar fail2ban | 30 min |
| 3.3 | Configurar firewall (ufw) | Sólo 80/443 abiertos hacia la LAN, SSH desde IPs específicas | 15 min |
| 3.4 | Sincronizar reloj (NTP) | **Crítico para POS** — `timedatectl set-timezone America/Argentina/Buenos_Aires` | 5 min |
| 3.5 | Instalar Docker Engine + compose | `curl -fsSL https://get.docker.com \| sh` | 10 min |
| 3.6 | Clonar este repo y el del backend | `git clone` ambos en `/home/usuario/` | 5 min |
| 3.7 | Generar cert mkcert | Ver `deploy/README.md` paso 3 | 10 min |
| 3.8 | Configurar `.env` | `cp deploy/.env.example deploy/.env` y completar passwords | 5 min |
| 3.9 | Build imágenes | `cd backend && docker build -t puma-api .` y `cd deploy && docker compose build` | 5-10 min |
| 3.10 | Primer arranque | `docker compose up -d` + verificar `docker compose ps` todos healthy | 5 min |
| 3.11 | Aplicar migraciones EF | Si Fase 1.4 fue manual: `docker compose exec api dotnet ef database update` | 5 min |
| 3.12 | Smoke test | Login, ver inventario, abrir caja, hacer una venta de prueba | 15 min |

---

## Fase 4 — Setup off-site backup 🟢

Tiempo: **1 hora**.

| # | Paso | Detalle |
|---|---|---|
| 4.1 | Provisionar VPS remoto | Crear, anotar IP, acceder por SSH inicial |
| 4.2 | Crear usuario `puma-backup` | Restringido, sin sudo, sin login por password |
| 4.3 | Generar SSH key dedicada en el server POS | `ssh-keygen -f ~/.ssh/puma_offsite` |
| 4.4 | Autorizar la pubkey en el VPS | Pegar en `/home/puma-backup/.ssh/authorized_keys` |
| 4.5 | Configurar `/etc/default/puma-offsite` | IP, usuario, path destino |
| 4.6 | Test manual del sync | `~/puma/deploy/scripts/offsite-sync.sh` debe terminar OK |
| 4.7 | Cron diario 5 AM | `crontab -e` en el server POS |
| 4.8 | Ejecutar `restore-test.sh` | Verificar que el primer backup se puede restaurar |

Pasos detallados en `deploy/README.md`.

---

## Fase 5 — Distribución a clientes (cajeros) 🟢

Tiempo: **5-10 minutos por PC cliente**.

| # | Paso | En cada PC |
|---|---|---|
| 5.1 | Agregar `puma.local` a hosts | `/etc/hosts` (Linux/Mac) o `C:\Windows\System32\drivers\etc\hosts` (Windows). **Opcional si configurás DNS en el router.** |
| 5.2 | Instalar la CA de mkcert | Copiar `rootCA.pem` desde el server (con `scp` o pendrive). Doble click → "Trusted Root Certification Authorities" en Windows |
| 5.3 | Probar acceso | Browser a `https://puma.local` debe mostrar candado verde |
| 5.4 | Crear shortcut en escritorio | Para cajeros, link directo |

---

## Fase 6 — Datos iniciales 🟠

| # | Tarea | Detalle |
|---|---|---|
| 6.1 | Crear usuario admin inicial | Vía script de seed del backend, o INSERT directo en Postgres. **NO** dejar `admin@pumashop.com / Admin123!` en producción real |
| 6.2 | Configurar empresa, sucursal, terminales | Datos reales del negocio (CUIT, dirección, etc.) |
| 6.3 | Importar lista de productos | Si tienen Excel, usar la importación de listas de precios del propio admin |
| 6.4 | Configurar métodos de pago | Efectivo, tarjetas habilitadas, MercadoPago si corresponde |
| 6.5 | Setear stock inicial | Movimiento de stock de ingreso por producto |

---

## Fase 7 — Pendientes post-deploy (operativa) 🔵

| # | Tarea | Cuándo |
|---|---|---|
| 7.1 | Probar Disaster Recovery completo | Antes de pasar a prod real, simular: server muerto → reconstruir desde el VPS off-site |
| 7.2 | Documentar runbook para el cliente | "Si pasa X, hacer Y". 1 página A4, lenguaje no técnico |
| 7.3 | Agregar monitoreo simple | Uptime Kuma en el VPS off-site, monitorea `https://puma.local` y alerta si cae (vía Telegram/email) |
| 7.4 | Capacitar al equipo del cliente | 1-2 hs: cómo hacer un backup manual, cómo reiniciar la app, a quién llamar si pasa algo |
| 7.5 | Definir ventana de updates | Ej. "lunes a la mañana antes de abrir" — 5 min de downtime |

---

## Fase 8 — Mejoras futuras (opcional) 🔵

Por si en algún momento se justifica:

| Mejora | Cuándo |
|---|---|
| **CI/CD con GitHub Actions** | Cuando los deploys manuales empiecen a doler |
| **WAL archiving (PITR)** | Cuando perder 1 día de ventas sea inaceptable |
| **Réplica caliente** | Cuando el negocio crezca a varios locales o pasen +50 transacciones/min |
| **Logs centralizados** (Loki + Grafana) | Cuando aparezcan bugs difíciles de reproducir |
| **Acceso remoto** (Tailscale) | Si el dueño quiere ver reportes desde casa |
| **Dominio público + Let's Encrypt** | Si exponés a internet |
| **Migrar a Kubernetes** | NUNCA salvo que tengas decenas de locales |

---

## Cronograma sugerido

Si arrancás mañana, todo paralelo donde se pueda:

```
Día 1-2: Fase 1 (backend Dockerfile + migraciones)         ← Equipo backend
Día 1:   Fase 2 (compras de hardware/VPS)                  ← Cliente / vos
Día 3:   Fase 3 (setup servidor + primer deploy)           ← Vos
Día 3:   Fase 4 (off-site)                                 ← Vos
Día 4:   Fase 5 (distribución a clientes)                  ← Vos / IT cliente
Día 4-5: Fase 6 (datos iniciales)                          ← Cliente con tu apoyo
Día 5:   Fase 7.1 (test DR completo)                       ← Vos
Día 5:   Go-live                                           ← Cliente
```

**Total realista: 1 semana de trabajo intermitente** (no son 5 días seguidos full-time).

---

## Riesgos y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Backend no lee connection string Postgres | Media | Alto | Test de integración en Fase 1.7 antes de día de deploy |
| Migraciones EF rompen al boot | Media | Alto | Tener un backup pre-deploy + estrategia de rollback |
| UPS no instalado y hay corte | Media | Alto | Comprarla **antes** del go-live, no después |
| Cajeros no instalan la CA mkcert | Alta | Medio | Hacerlo vos en cada PC, no delegar al cliente |
| VPS off-site se cae el día que se rompe el server | Baja | Crítico | Por eso el backup local también existe. Tener clave SSH guardada en otro lado |
| Cliente cambia password de Postgres por error | Baja | Alto | Documentar que `MSSQL_SA_PASSWORD`/`POSTGRES_PASSWORD` no se toca a mano |
| Disco se llena con backups | Media | Medio | Rotación de 30 días ya configurada, monitorear con `df -h` |

---

## Checklist pre-go-live

Antes de entregar al cliente, **todo esto debe estar verificado**:

- [ ] Stack levanta limpio con `docker compose up -d`
- [ ] Todos los servicios marcan `healthy` en `docker compose ps`
- [ ] Login funciona con credenciales reales (no las de staging)
- [ ] Se puede hacer una venta completa end-to-end
- [ ] `https://puma.local` muestra candado verde en al menos una PC cliente
- [ ] Backup local generó al menos 1 archivo en `deploy/backups/`
- [ ] `restore-test.sh` pasa OK
- [ ] Off-site sync corrió al menos una vez (ver tamaño en VPS remoto)
- [ ] Disaster Recovery probado: server apagado → recuperado desde off-site
- [ ] UPS conectada y probada (cortar luz física durante 1 min, verificar que el server sigue)
- [ ] Auto-start verificado: `sudo reboot` y todo levanta solo
- [ ] Runbook entregado al cliente (1 página)
- [ ] Cliente sabe cómo: pedir un backup manual, reiniciar la app, contactar soporte
