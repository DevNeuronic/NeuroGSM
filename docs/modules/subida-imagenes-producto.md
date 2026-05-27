# Subida de imágenes de producto

## Resumen

Los productos pueden tener una imagen asociada almacenada en un bucket S3 compatible (Tigris). La imagen se sube mediante un endpoint dedicado y la URL pública resultante se persiste en el campo `ImagenUrl` del producto.

---

## Endpoint

```
POST /api/productos/{id}/imagen
Authorization: Bearer <token>   (rol: Admin)
Content-Type: multipart/form-data
```

**Parámetro de ruta**

| Nombre | Tipo   | Descripción       |
|--------|--------|-------------------|
| `id`   | `Guid` | ID del producto   |

**Body (form-data)**

| Campo    | Tipo     | Descripción                         |
|----------|----------|-------------------------------------|
| `imagen` | `IFormFile` | Archivo de imagen a subir        |

**Respuesta exitosa (200)**

Devuelve el `ProductoDto` completo con `ImagenUrl` actualizado.

---

## Validaciones

| Regla | Detalle |
|-------|---------|
| Archivo requerido | `imagen` no puede ser nulo ni vacío |
| Tamaño máximo | Configurable vía `S3Storage:MaxFileSizeBytes` (default: 5 MB). Límite hard del controller: 10 MB. |
| Tipos permitidos | Configurable vía `S3Storage:AllowedContentTypes` (ej. `image/jpeg`, `image/png`, `image/webp`) |

Los errores de validación retornan `400 Bad Request` via `ExcepcionMiddleware`.

---

## Flujo interno

```
[Cliente] -- multipart/form-data --> [ProductosController.SubirImagen]
                                              |
                                    ProductoService.ActualizarImagenAsync
                                              |
                          ┌───────────────────┼───────────────────┐
                          │                   │                   │
                    Validar tamaño    Generar S3 key        Buscar producto
                    y content-type    (con TenantId)        en BD
                          │                   │
                          └───────────────────┘
                                       |
                              S3AlmacenamientoService.SubirAsync
                              (PutObject con ACL: public-read)
                                       |
                              Guardar ImagenUrl en producto
                                       |
                              Eliminar imagen anterior (si existe)
```

### Generación de la key S3

```
tenants/{tenantId}/productos/{productoId}/{uuid}{extension}
```

- El `tenantId` proviene del JWT via `ITenantProvider`, garantizando aislamiento multi-tenant.
- El UUID aleatorio evita colisiones y permite reemplazar imágenes sin conflictos de caché.
- La extensión se extrae del nombre del archivo o se infiere del `Content-Type`.

### Reemplazo de imagen existente

1. Se extrae la key de la URL anterior con `ExtraerKeyDesdeUrl`.
2. Se sube la nueva imagen y se actualiza `ImagenUrl` en la base de datos.
3. Se elimina el objeto anterior del bucket (operación best-effort, no bloqueante).

---

## Configuración

En `appsettings.json` (o variables de entorno):

```json
"S3Storage": {
  "Endpoint": "https://fly.storage.tigris.dev",
  "Region": "auto",
  "BucketName": "puma-pos",
  "PublicBaseUrl": "https://pub-<id>.r2.dev",
  "AccessKey": "...",
  "SecretKey": "...",
  "MaxFileSizeBytes": 5242880,
  "AllowedContentTypes": ["image/jpeg", "image/png", "image/webp"]
}
```

| Campo | Descripción |
|-------|-------------|
| `Endpoint` | URL del servicio S3 compatible |
| `Region` | Región (usar `auto` para Tigris/Cloudflare R2) |
| `BucketName` | Nombre del bucket |
| `PublicBaseUrl` | Base de las URLs públicas. Si se omite, se construye como `{Endpoint}/{BucketName}` |
| `AccessKey` / `SecretKey` | Credenciales de acceso |
| `MaxFileSizeBytes` | Tamaño máximo por archivo en bytes |
| `AllowedContentTypes` | Lista blanca de MIME types. Si está vacío, acepta cualquier tipo |

---

## Archivos relevantes

| Archivo | Rol |
|---------|-----|
| [Controllers/ProductosController.cs](../src/PumaShop.Api/Controllers/ProductosController.cs) | Endpoint `POST /{id}/imagen` |
| [Services/Productos/ProductoService.cs](../src/PumaShop.Api/Services/Productos/ProductoService.cs) | Lógica de validación y orquestación |
| [Services/Almacenamiento/IAlmacenamientoService.cs](../src/PumaShop.Api/Services/Almacenamiento/IAlmacenamientoService.cs) | Contrato del servicio de almacenamiento |
| [Services/Almacenamiento/S3AlmacenamientoService.cs](../src/PumaShop.Api/Services/Almacenamiento/S3AlmacenamientoService.cs) | Implementación S3 (Tigris) |
| [Services/Almacenamiento/S3StorageOptions.cs](../src/PumaShop.Api/Services/Almacenamiento/S3StorageOptions.cs) | Opciones de configuración tipadas |
