# Gestión de Usuarios y Sucursales — Panel de Administración

Documentación de la API REST para el panel de administración. Todos los endpoints requieren JWT Bearer y rol **Admin**, salvo los de lectura de Sucursales.

---

## Autenticación

Obtener token antes de cualquier operación:

```
POST /api/auth/login
{
  "email": "admin@pumashop.com",
  "password": "Admin123!",
  "tenantSlug": "pumashop"
}
```

---

## Sucursales

Endpoints para gestionar las sucursales físicas del tenant.

### Endpoints

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `GET` | `/api/sucursales` | Cualquier rol | Listar sucursales (con filtros) |
| `GET` | `/api/sucursales/{id}` | Cualquier rol | Obtener sucursal por ID |
| `POST` | `/api/sucursales` | Admin | Crear sucursal |
| `PUT` | `/api/sucursales/{id}` | Admin | Actualizar sucursal |
| `DELETE` | `/api/sucursales/{id}` | Admin | Desactivar sucursal (soft delete) |

### Filtros disponibles en GET /api/sucursales

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `busqueda` | `string?` | Filtra por nombre o código |
| `activo` | `bool?` | Filtra por estado activo/inactivo |
| `pagina` | `int` | Número de página (default: 1) |
| `porPagina` | `int` | Resultados por página (default: 20) |

### Campos de Sucursal

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `codigo` | `string` | Sí | Código único por tenant (mayúsculas, números y guiones) |
| `nombre` | `string` | Sí | Nombre de la sucursal |
| `direccion` | `string?` | No | Dirección física |
| `activo` | `bool` | Solo en PUT | Estado activo/inactivo |
| `cuit` | `string?` | No | CUIT del emisor (11 dígitos) — requerido para emitir comprobantes ARCA |
| `puntoVentaAfip` | `int` | No | Número de punto de venta ARCA (default: 1, rango: 1–99999) |
| `razonSocial` | `string?` | No | Razón social para comprobantes ARCA |
| `direccionFiscal` | `string?` | No | Domicilio fiscal para comprobantes ARCA |

> **Nota:** Los campos `cuit`, `puntoVentaAfip`, `razonSocial` y `direccionFiscal` son necesarios para emitir comprobantes fiscales vía ARCA. Si no se configuran, la sucursal puede operar pero no podrá facturar electrónicamente.

### Respuesta (SucursalDto)

```json
{
  "id": "uuid",
  "codigo": "104",
  "nombre": "Sucursal Centro",
  "direccion": "Av. Principal 104",
  "activo": true,
  "cantidadTerminales": 2,
  "cuit": "20123456789",
  "puntoVentaAfip": 1,
  "razonSocial": "PumaShop S.A.",
  "direccionFiscal": "Av. Principal 104",
  "proximoNumeroTicket": 142,
  "creadoEn": "2026-04-17T12:00:00Z",
  "actualizadoEn": "2026-04-20T09:30:00Z"
}
```

### Reglas de negocio

- El `codigo` debe ser único dentro del tenant. Intentar crear dos sucursales con el mismo código devuelve `400`.
- El `DELETE` hace un **soft delete**: marca `Activo = false`. La sucursal sigue existiendo en la base de datos para preservar la integridad referencial con ventas históricas.
- Una sucursal inactiva no puede abrir nuevos turnos ni procesar ventas.
- El `proximoNumeroTicket` es gestionado internamente por el sistema al crear ventas — no se expone para edición.

---

## Usuarios

Endpoints para gestionar las cuentas de acceso al sistema del tenant.

### Endpoints

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `GET` | `/api/usuarios` | Admin | Listar usuarios (con filtros) |
| `GET` | `/api/usuarios/roles` | Admin | Listar roles válidos del sistema |
| `GET` | `/api/usuarios/{id}` | Admin | Obtener usuario por ID |
| `POST` | `/api/usuarios` | Admin | Crear usuario |
| `PUT` | `/api/usuarios/{id}` | Admin | Actualizar usuario |
| `PUT` | `/api/usuarios/{id}/password` | Admin | Resetear contraseña (sin requerir la actual) |
| `DELETE` | `/api/usuarios/{id}` | Admin | Desactivar usuario (soft delete) |

### Filtros disponibles en GET /api/usuarios

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `busqueda` | `string?` | Filtra por nombre, apellido o email |
| `rol` | `string?` | Filtra por rol: `Admin`, `Cajero`, `Reporting` |
| `sucursalId` | `uuid?` | Filtra por sucursal asignada |
| `activo` | `bool?` | Filtra por estado activo/inactivo |
| `pagina` | `int` | Número de página (default: 1) |
| `porPagina` | `int` | Resultados por página (default: 20) |

### Campos para crear/actualizar usuario

**POST /api/usuarios (CrearUsuarioRequest)**

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `email` | `string` | Sí | Email único dentro del tenant |
| `password` | `string` | Sí | Mínimo 8 caracteres |
| `nombre` | `string` | Sí | Nombre |
| `apellido` | `string` | Sí | Apellido |
| `rol` | `string` | Sí | `Admin` \| `Cajero` \| `Reporting` |
| `sucursalId` | `uuid?` | No | Sucursal asignada (generalmente para `Cajero`) |

**PUT /api/usuarios/{id} (ActualizarUsuarioRequest)**

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | `string` | Sí | |
| `apellido` | `string` | Sí | |
| `rol` | `string` | Sí | `Admin` \| `Cajero` \| `Reporting` |
| `sucursalId` | `uuid?` | No | |
| `activo` | `bool` | Sí | Estado activo/inactivo |

**PUT /api/usuarios/{id}/password (ResetPasswordRequest)**

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `passwordNuevo` | `string` | Sí | Mínimo 8 caracteres |

### Respuesta (UsuarioDto)

```json
{
  "id": "uuid",
  "email": "cajero@pumashop.com",
  "nombre": "Juan",
  "apellido": "García",
  "rol": "Cajero",
  "sucursalId": "uuid",
  "sucursalNombre": "Sucursal Centro",
  "activo": true,
  "creadoEn": "2026-04-17T12:00:00Z"
}
```

> **Seguridad:** `passwordHash` y `refreshToken` nunca se exponen en ninguna respuesta.

### Roles del sistema

Obtenibles dinámicamente desde `GET /api/usuarios/roles`:

| Rol | Acceso |
|-----|--------|
| `Admin` | CRUD completo, gestión de usuarios, reportes, configuración |
| `Cajero` | Apertura/cierre de turno, ventas, consulta de productos |
| `Reporting` | Solo lectura: reportes y consultas |

### Reglas de negocio

**Creación:**
- El `email` debe ser único dentro del tenant. Email duplicado devuelve `400`.
- Si se especifica `sucursalId`, la sucursal debe existir en el mismo tenant. Sucursal inexistente devuelve `400`.
- La contraseña se hashea con **BCrypt** y nunca se almacena en texto plano.

**Actualización:**
- Un Admin **no puede desactivarse a sí mismo** (`activo: false` sobre su propio ID devuelve `409`).
- Un Admin **no puede cambiar su propio rol** (devuelve `409`). Esto evita que el último Admin quede bloqueado.
- Cambios de email no están disponibles (por diseño — implicaría validaciones adicionales de unicidad y notificación).

**Reset de contraseña:**
- El Admin puede establecer una contraseña nueva para cualquier usuario **sin necesitar la contraseña actual**.
- Al resetear la contraseña, el `refreshToken` activo del usuario se invalida, forzando un nuevo login.

**Eliminación:**
- El `DELETE` hace un **soft delete**: marca `Activo = false` e invalida el `refreshToken` activo (el usuario es deslogueado inmediatamente).
- Un Admin **no puede eliminarse a sí mismo** (devuelve `409`).
- Las ventas y turnos históricos del usuario se conservan intactos.

---

## Códigos de Error Comunes

| Código | Causa |
|--------|-------|
| `400` | Email duplicado, código de sucursal duplicado, sucursal inexistente, validación de campos |
| `403` | El token no tiene rol Admin |
| `404` | Usuario o sucursal no encontrado |
| `409` | Auto-desactivación, auto-eliminación, auto-cambio de rol |
| `401` | Token inválido o expirado |
