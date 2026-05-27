# Auditoría Técnica — Puma Shop POS

**Fecha:** 2026-04-17  
**Alcance:** Análisis completo del frontend Next.js vs Swagger del backend .NET  
**Swagger:** `https://hazardous-mia-cir-engineers.trycloudflare.com/swagger/v1/swagger.json`

---

## Skills Utilizadas

| # | Skill | Foco |
|---|-------|------|
| 1 | **find-bugs** | Detección de bugs, vulnerabilidades y problemas de calidad |
| 2 | **software-architecture** | Clean Architecture, SRP, DRY, separación de concerns |
| 3 | **debugger** | Root-cause analysis de errores potenciales en runtime |
| 4 | **vulnerability-scanner** | OWASP 2025, autenticación, inyección, sesiones |
| 5 | **clean-code** | Código duplicado, archivos largos, naming inconsistente |

---

## 🔴 CRÍTICO — Bugs que rompen funcionalidad

### BUG-1: Proveedores y Compras NO EXISTEN en el backend

**Archivo:** `src/lib/api/proveedores.ts`, `src/lib/api/compras.ts`  
**Severidad:** 🔴 Crítico  

El frontend llama a `/api/proxy/proveedores` y `/api/proxy/compras`, pero al analizar el Swagger del backend, **estos endpoints NO existen**. Los tags disponibles son:

| Tag del Swagger | Ruta backend |
|-----------------|-------------|
| Auth | `/api/auth/*` |
| Categorias | `/api/categorias` |
| Comprobantes | `/api/comprobantes` |
| MercadoPago | `/api/mercadopago/*` |
| MetodosPago | `/api/metodos-pago` |
| Productos | `/api/productos` |
| Reportes | `/api/reportes/*` |
| Sucursales | `/api/sucursales` |
| Terminales | `/api/terminales` |
| Turnos | `/api/turnos/*` |
| Ventas | `/api/ventas` |

**No hay** `/api/proveedores` ni `/api/compras`. Estas pantallas van a devolver **404** al navegar.

**Fix:** El equipo de .NET debe crear estos controladores, o el frontend debe desactivar estas pantallas hasta que existan.

---

### BUG-2: El método PATCH no está soportado por el Proxy

**Archivo:** `src/lib/api/compras.ts:38-46`, `src/app/api/proxy/[...path]/route.ts`  
**Severidad:** 🔴 Crítico  

`updateEstadoOrdenCompra()` usa `method: 'PATCH'`, pero el proxy solo exporta handlers para `GET`, `POST`, `PUT` y `DELETE`. **No hay `PATCH` handler**.

```typescript
// compras.ts:39 — Usa PATCH
const res = await fetch(`/api/proxy/compras/${id}/estado`, {
    method: 'PATCH', // ❌ NO SOPORTADO POR EL PROXY
```

```typescript
// route.ts — Solo 4 métodos exportados
export async function GET(...)  { ... }
export async function POST(...) { ... }
export async function PUT(...)  { ... }
export async function DELETE(...) { ... }
// ❌ Falta: export async function PATCH(...)
```

**Fix:** Agregar handler `PATCH` al proxy, o cambiar la llamada a `PUT`.

---

### BUG-3: Turno hardcodeado en el Store

**Archivo:** `src/store/useCajaStore.ts:41`  
**Severidad:** 🟠 Alto  

El estado inicial del store tiene un turno de test hardcodeado:

```typescript
turnoActivo: { id: 'turno-test-123' },  // ❌ Valor de test en producción
```

En la primera carga (sin datos persistidos en localStorage), la app arranca con un turno falso. Cualquier operación que use `turnoActivo.id` (crear venta, reportes, etc.) enviará un UUID inválido al backend.

**Fix:** Cambiar el estado inicial a `turnoActivo: null` y manejar el caso `null` en la UI.

---

## 🟠 ALTO — Vulnerabilidades de Seguridad

### SEC-1: Session cookie trivialmente falsificable

**Archivo:** `src/middleware.ts:5-10`  
**Severidad:** 🟠 Alto (OWASP A01: Broken Access Control)  

El middleware determina el rol del usuario parseando una cookie con formato `role:id`:

```typescript
const session = request.cookies.get('puma_pos_session')?.value;
const role = session ? session.split(':')[0] : null;
```

Esta cookie es `httpOnly` (bien) pero **no se verifica contra el JWT**. Si un atacante consigue crear esta cookie (XSS, manipulación de dev tools, etc.), puede navegar como admin poniendo `admin:fake-uuid`.

**Fix:** Verificar el JWT real en el middleware usando `jose` o similar, no confiar en una cookie de texto plano.

---

### SEC-2: No hay lógica de refresh token

**Archivo:** `src/lib/api/auth.ts:44-49`, `src/app/api/proxy/[...path]/route.ts`  
**Severidad:** 🟠 Alto (OWASP A07: Authentication Failures)  

Existe la función `refreshTokenApi()` perfectamente definida, pero **nunca se invoca**. Cuando el `access_token` expira:

1. El proxy envía las requests sin token válido
2. El backend devuelve 401  
3. El usuario queda en un estado roto sin feedback

**Fix:** Implementar interceptor en el proxy que detecte 401, use el `refresh_token` de la cookie, y reintente la request.

---

### SEC-3: Logout no limpia cookies httpOnly

**Archivo:** `src/store/useAuthStore.ts:27`  
**Severidad:** 🟡 Medio  

La función `logout()` solo limpia el estado de Zustand:

```typescript
logout: () => set({ user: null, isAuthenticated: false }),
```

Pero las cookies `puma_access_token`, `puma_refresh_token` y `puma_pos_session` **siguen activas**. El usuario "deslogueado" sigue autenticado para el backend.

**Fix:** Crear un endpoint `/api/auth/logout` que limpie las cookies httpOnly desde el server side.

---

## 🟡 MEDIO — Desacoples Frontend ↔ Swagger

### DESACOPLE-1: ProveedorApi usa campos en inglés, backend espera español

**Archivo:** `src/lib/api/proveedores.ts:5-17`  
**Severidad:** 🟡 Medio  

La interfaz `ProveedorApi` define campos como `name`, `contact`, `phone`, `address`, pero el patrón del backend .NET usa campos en español (`nombre`, `contacto`, `telefono`, `direccion`). Cuando el backend de proveedores se implemente, los datos probablemente no van a mapear correctamente.

**Fix:** Alinear la interfaz con el naming del backend (español) cuando se conozca el schema real, o agregar una capa de transformación.

---

### DESACOPLE-2: Endpoints disponibles en Swagger no conectados

**Severidad:** 🟡 Medio (Oportunidad)  

El Swagger expone funcionalidades que el frontend **no consume todavía**:

| Tag | Endpoints | Estado Frontend |
|-----|-----------|-----------------|
| **Comprobantes** | Emitir factura, consultar por venta | ❌ No conectado |
| **MercadoPago** | Iniciar pago, consultar estado, webhook | ❌ No conectado |
| **Sucursales** | CRUD completo | ❌ No conectado |
| **Auth** | `/api/auth/change-password`, `/api/auth/register` | ❌ No conectado |
| **Productos** | `/api/productos/barcode/{codigoBarras}` | ❌ No conectado (útil para scanner POS) |

---

### DESACOPLE-3: Productos API no maneja paginación del backend

**Archivo:** `src/lib/api/productos.ts:65-70`  
**Severidad:** 🟡 Medio  

El Swagger define que `GET /api/productos` acepta `pagina` y `porPagina` (default 20), y probablemente devuelve un objeto paginado `{ data: [...], total, pagina }`. Pero `fetchProductos()` hace `return res.json()` asumiendo que es un array plano. Si el backend devuelve un wrapper paginado, se rompe.

---

## 🔵 BAJO — Calidad de Código y Mantenibilidad

### CODE-1: `buildQueryString()` duplicada

**Archivos:** `src/lib/api/productos.ts:54-63`, `src/lib/api/proveedores.ts:27-36`  
**Severidad:** 🔵 Bajo (DRY violation)  

La misma función `buildQueryString` existe idéntica en dos archivos. Debería extraerse a un utilitario compartido.

---

### CODE-2: Import residual de `mock-data.ts` en `suppliers/page.tsx`

**Archivo:** `src/app/(app)/admin/suppliers/page.tsx:3`  
**Severidad:** 🔵 Bajo  

```typescript
import { CondicionIVA, Category } from '@/lib/mock-data';
```

Estos tipos se re-exportan desde mock-data pero originan en `@/types/domain.ts`. El import debería apuntar directamente a `domain.ts` para eventualmente poder borrar `mock-data.ts`.

---

### CODE-3: Archivos de página demasiado largos

**Severidad:** 🔵 Bajo (Software Architecture > 200 lines rule)  

| Archivo | Líneas |
|---------|--------|
| `suppliers/page.tsx` | 417 |
| `categories/page.tsx` | 357 |

Cada uno mezcla: formulario, modal, tabla, estadísticas y lógica CRUD. Podrían descomponerse en componentes: `<SupplierTable>`, `<SupplierForm>`, `<SupplierStats>`.

---

### CODE-4: Manejo inconsistente de respuestas API

**Severidad:** 🔵 Bajo  

| Archivo | Patrón |
|---------|--------|
| `productos.ts` | `return res.json()` (asume array directo) |
| `proveedores.ts` | `Array.isArray(data) ? data : (data.data \|\| [])` (unwrap defensivo) |

Debería estandarizarse un solo patrón de unwrap para todos los módulos.

---

### CODE-5: Tests siguen referenciando mock-data

**Archivos:** `__tests__/mock-data.test.ts`, `__tests__/mock-data-compras.test.ts`, `__tests__/useCartStore.test.ts`, `mocks/handlers/*.ts`  
**Severidad:** 🔵 Bajo  

Los tests unitarios y MSW handlers siguen usando `mockProducts`, `mockSuppliers`, etc. Cuando se elimine `mock-data.ts`, estos tests se romperán. Necesitan migrar a fixtures propias o factories.

---

## 📊 Resumen

| Severidad | Cantidad | Acción |
|-----------|----------|--------|
| 🔴 Crítico | 3 | Resolver antes de producción |
| 🟠 Alto | 3 | Resolver en sprint actual |
| 🟡 Medio | 3 | Planificar para próximo sprint |
| 🔵 Bajo | 5 | Mejora continua / refactor |

### Prioridades Inmediatas

1. **Confirmar con el equipo .NET** si van a crear los endpoints de Proveedores y Compras, o si debemos deshabilitar esas pantallas
2. **Agregar handler `PATCH` al proxy** (1 línea de código)
3. **Cambiar `turnoActivo` inicial a `null`** y manejar los nulls
4. **Implementar refresh token** e invalidación de sesión en logout
