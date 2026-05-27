# Plan — Resize client-side y validación min/max de imágenes de producto

## Contexto

El backend ya soporta subida de imágenes vía filesystem local (ver [subida-imagenes-producto.md](subida-imagenes-producto.md) — pendiente actualizar con los cambios de storage filesystem). El frontend ya tiene wireada la subida en `/admin/inventory/new` y `/admin/inventory/edit/[id]` con un check de 2MB de tamaño, pero **no valida dimensiones ni redimensiona** antes de subir.

Como el POS va a correr en servidores locales (LAN, hardware modesto, bandwidth limitado) y `next.config.ts` tiene `unoptimized: true` (las imágenes se sirven tal cual sin pasar por la pipeline de Next), una imagen 4000×3000 de 2 MB:

- Se descarga completa para renderizarse a 40×40 px en la tabla admin.
- Multiplicada por 50 productos = ~90 MB de bandwidth por listado.
- Infla el storage local (cada producto pesa 10-20× lo que debería).

**Objetivo**: redimensionar las imágenes en el cliente antes del upload, con validación de dimensiones mínimas y máximas para evitar tanto imágenes pixeladas (subir un favicon 64×64) como decodificaciones gigantes (TIFFs, scans 10000×10000) que pueden tirar el browser.

## Decisiones tomadas

| Validación | Valor | Razón |
|---|---|---|
| **Min dimensiones** | 200 × 200 px | El display más grande en POS es ~300px. Más chico se ve borroso. |
| **Max dimensiones (rechazar)** | 8000 × 8000 px | Encima es scan/TIFF raro; decode en memoria puede tirar browsers modestos. |
| **Tamaño archivo input** | 10 MB | Subo del actual 2MB. Como redimensionamos, da margen para fotos de celular 4K. |
| **Target del resize** | 1024 px (lado máximo, mantiene aspect ratio) | Cubre 2× DPI hasta display de 512px. |
| **Formato output** | JPEG | Universal, mejor compresión para fotos. PNG con transparencia se preserva como PNG. |
| **Calidad JPEG** | 0.85 | Balance peso/calidad estándar. |
| **Output esperado** | 80-250 KB | Bandwidth chico. Tabla admin 50 items: ~5-10 MB vs ~90 MB. |

**No se fuerza aspect ratio** — `object-cover` en CSS ya acomoda cualquier proporción en los contenedores existentes.

## Archivos afectados

| Archivo | Acción |
|---|---|
| [src/lib/utils/resizeImage.ts](../../src/lib/utils/resizeImage.ts) | **NUEVO** — helper de validación + resize + clase de error |
| [src/lib/utils/__tests__/resizeImage.test.ts](../../src/lib/utils/__tests__/resizeImage.test.ts) | **NUEVO** — tests unitarios |
| [src/app/(app)/admin/inventory/edit/[id]/page.tsx](../../src/app/(app)/admin/inventory/edit/[id]/page.tsx) | Reemplazar `handleImageUpload` (líneas 437-448) |
| [src/app/(app)/admin/inventory/new/page.tsx](../../src/app/(app)/admin/inventory/new/page.tsx) | Reemplazar `handleImageUpload` (líneas 524-540) |
| Backend | **Sin cambios** (la red de seguridad de 5 MB y content-type ya cubre uploads no-UI) |

## Detalle de implementación

### `src/lib/utils/resizeImage.ts`

Constantes del módulo (no van a config; son decisiones de producto):

```ts
const MIN_DIMENSION = 200;
const MAX_DIMENSION = 8000;
const RESIZE_TARGET = 1024;
const MAX_INPUT_SIZE_BYTES = 10 * 1024 * 1024;
const JPEG_QUALITY = 0.85;
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp'] as const;
```

API pública:

```ts
export type ImageValidationCode =
  | 'format' | 'size' | 'too-small' | 'too-large' | 'decode-failed';

export class ImageValidationError extends Error {
  constructor(message: string, readonly code: ImageValidationCode) { ... }
}

export async function processImageForUpload(file: File): Promise<File>;
export function mensajeErrorImagen(code: ImageValidationCode): string;
```

Helpers internos (no exportados, salvo para tests):

- `validateImageFile(file)` — sync, valida formato + tamaño.
- `loadImage(file)` → `Promise<HTMLImageElement>` (usa `URL.createObjectURL`).
- `validateDimensions(img)` — chequea contra MIN/MAX.
- `resizeToJpegFile(img, file, maxDim, quality)` → `Promise<File>` (canvas + `toBlob`).

Flujo de `processImageForUpload`:

1. `validateImageFile` → throw si formato/tamaño no aplica.
2. `loadImage` → throw `decode-failed` si no se puede leer.
3. `validateDimensions` → throw si <MIN o >MAX.
4. Si `max(naturalWidth, naturalHeight) > RESIZE_TARGET` → `resizeToJpegFile` (output JPEG).
5. Si no → devolver el File original tal cual.

### Mensajes de error (en el helper)

```ts
const MENSAJES: Record<ImageValidationCode, string> = {
  format: 'Formato no soportado. Usá JPG, PNG o WebP.',
  size: 'El archivo supera 10 MB. Reducilo o usá una foto más liviana.',
  'too-small': 'La imagen es muy chica. El mínimo es 200×200 px.',
  'too-large': 'La imagen es muy grande. El máximo es 8000×8000 px.',
  'decode-failed': 'No se pudo leer la imagen. ¿Está corrupta?',
};
```

### Integración en las páginas

Reemplazar el `handleImageUpload` actual (mismo patrón en ambas páginas):

```ts
const handleImageUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
  const file = e.target.files?.[0];
  if (!file) return;
  try {
    const processed = await processImageForUpload(file);
    // edit/[id]: setSelectedFile(processed)
    // new:      selectedFileRef.current = processed
    const reader = new FileReader();
    reader.onload = (ev) => setImageBase64(ev.target?.result as string);
    reader.readAsDataURL(processed);
  } catch (err) {
    if (err instanceof ImageValidationError) {
      alert(mensajeErrorImagen(err.code));
    } else {
      alert('No se pudo procesar la imagen.');
    }
  }
};
```

### Tests

`src/lib/utils/__tests__/resizeImage.test.ts`:

- `validateImageFile` rechaza `image/gif`, `image/bmp`, `application/pdf`.
- `validateImageFile` rechaza archivo de 11 MB.
- `validateImageFile` acepta JPEG/PNG/WebP ≤ 10 MB.
- `validateDimensions` rechaza 100×100 (`too-small`) y 9000×9000 (`too-large`).
- `validateDimensions` acepta 200×200 y 8000×8000 (bordes).
- `mensajeErrorImagen` retorna mensaje legible para cada código.
- (Opcional) Test del resize completo con un canvas mockeado en jsdom. Si se complica, dejar marcado para verificación manual E2E.

## Verificación end-to-end

1. `pnpm test src/lib/utils/__tests__/resizeImage.test.ts` → todo verde.
2. `pnpm dev` + `dotnet run` (backend).
3. Subir foto de celular 4000×3000 (~2 MB) en `/admin/inventory/new` → procesa a ~150 KB, se guarda OK.
4. Subir imagen 100×100 → rechazo con mensaje "muy chica".
5. Subir un PDF → rechazo con mensaje "formato no soportado".
6. Verificar en tabla admin: network tab muestra ~150 KB por imagen en vez de los ~2 MB del original.
7. Verificar que `object-cover` en POS sigue mostrando bien imágenes no-cuadradas (ej. una 1024×600 cropeada al cuadrado).
8. Backend logs: cada imagen guardada en `App_Data/uploads/empresas/PUMA01/productos/{id}/{guid}.jpg` debería pesar 80-250 KB.

## Por qué no se valida en el backend

- El frontend ya valida formato, tamaño y dimensiones antes de subir.
- Agregar validación de dimensiones server-side requeriría `SixLabors.ImageSharp` (+5 MB en el publish, +50ms CPU por upload).
- La red de seguridad actual del backend (`Storage:MaxFileSizeBytes` = 5 MB + content-type allowlist) ya cubre uploads que no pasen por la UI (curl, scripts, futura app móvil).
- Decision: defense-in-depth pero sin meter dependencias nativas. Si en el futuro hace falta normalizar/limitar dimensiones también server-side, se evalúa entonces.
