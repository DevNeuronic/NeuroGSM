# Bug: Error de subida a S3 — `The Content-Encoding HTTP header is invalid`

## Resumen

Al hacer `POST /api/productos/{id}/imagen` con un archivo de imagen, el endpoint responde
con **400 Bad Request** y el siguiente mensaje:

```json
{
  "error": "No se pudo subir el archivo al almacenamiento: The Content-Encoding HTTP header is invalid.",
  "status": 400
}
```

---

## Causa raíz

El **AWS SDK para .NET** utiliza por defecto `Content-Encoding: aws-chunked` al hacer
`PutObjectAsync` (chunked streaming con firma SigV4). El proveedor **Tigris** no soporta
`aws-chunked` y rechaza el upload con ese error.

Este comportamiento es propio del SDK y no se manifiesta si el backend está en AWS S3 real,
pero sí ocurre con servicios S3-compatibles como Tigris, Cloudflare R2 o MinIO.

Referencias:
- [AWS SDK for .NET — UseChunkEncoding](https://docs.aws.amazon.com/sdkfornet/v3/apidocs/items/S3/TPutObjectRequest.html)
- [Tigris compatibility notes — chunked uploads not supported](https://www.tigrisdata.com/docs/objects/putobject/)

---

## Fix recomendado

En el servicio `S3AlmacenamientoService.cs`, al construir el `PutObjectRequest`, agregar las
dos propiedades siguientes:

```csharp
var putRequest = new PutObjectRequest
{
    BucketName    = _options.BucketName,
    Key           = key,
    InputStream   = stream,
    ContentType   = contentType,

    // ↓ AGREGADO: deshabilitar chunked encoding para compatibilidad con Tigris
    UseChunkEncoding    = false,
    DisablePayloadSigning = true,
};
```

### Por qué cada propiedad

| Propiedad | Valor | Motivo |
|-----------|-------|--------|
| `UseChunkEncoding` | `false` | Evita que el SDK envíe `Content-Encoding: aws-chunked`. Tigris rechaza chunked uploads. |
| `DisablePayloadSigning` | `true` | Desactiva la firma SigV4 del payload chunk-by-chunk, que es la contraparte obligatoria de `aws-chunked`. Sin esto algunas versiones del SDK igualmente agregan el header. |

---

## Código de ejemplo completo

Si actualmente el servicio usa algo así:

```csharp
var putRequest = new PutObjectRequest
{
    BucketName  = _options.BucketName,
    Key         = s3Key,
    InputStream = fileStream,
    ContentType = archivo.ContentType,
};

await _s3Client.PutObjectAsync(putRequest);
```

Debe quedar:

```csharp
var putRequest = new PutObjectRequest
{
    BucketName            = _options.BucketName,
    Key                   = s3Key,
    InputStream           = fileStream,
    ContentType           = archivo.ContentType,
    UseChunkEncoding      = false,   // ← agregar
    DisablePayloadSigning = true,    // ← agregar
};

await _s3Client.PutObjectAsync(putRequest);
```

---

## Alternativa: configurar en el cliente S3

Si se prefiere aplicar el fix globalmente (sin tocar cada `PutObjectRequest`), se puede
configurar el `AmazonS3Client` al momento de registrarlo en el DI:

```csharp
var s3Config = new AmazonS3Config
{
    ServiceURL            = options.Endpoint,
    ForcePathStyle        = true,
    UseChunkEncoding      = false,   // ← aplica a todos los requests
    DisablePayloadSigning = true,
};

var s3Client = new AmazonS3Client(
    options.AccessKey,
    options.SecretKey,
    s3Config
);
```

> **Nota:** `AmazonS3Config` expone `UseChunkEncoding` desde AWS SDK v3.7+.
> Si la versión instalada es anterior, la única opción es setearlo por request en `PutObjectRequest`.

---

## Verificación

Luego de aplicar el fix, hacer `POST /api/productos/{id}/imagen` con una imagen de prueba
debe devolver **200 OK** con el `ProductoDto` actualizado e `ImagenUrl` apuntando al bucket.

```json
{
  "id": "...",
  "imagenUrl": "https://fly.storage.tigris.dev/puma-pos/tenants/.../productos/.../uuid.jpg",
  ...
}
```
