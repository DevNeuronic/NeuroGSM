# Plan: Integración Lector de Código de Barras en POS

## Contexto

El endpoint `GET /api/productos/barcode/{codigoBarras}` ya existe en el backend. El trabajo es 100% frontend.

Un escáner de código de barras se comporta como un teclado que tipea muy rápido (< 50ms entre caracteres) y envía Enter al final. El frontend debe detectar esto, buscar el producto por barcode y agregarlo al carrito sin abrir el modal de búsqueda.

## Estado actual

El POS ya tiene un flujo parcial:
1. `usePOSHotkeys.ts` detecta teclas alfanuméricas y abre el `SearchModal`
2. `SearchModal` busca por nombre, código SKU o `codigoBarras` (filtro local)
3. El usuario selecciona con Enter y se agrega al carrito

**Problema:** Este flujo abre el modal de búsqueda, filtra localmente (no usa el endpoint de barcode), y requiere interacción manual. Con un escáner necesitamos un flujo directo sin modal.

## Flujo deseado

```
Escáner envía "7790001000010" + Enter (< 50ms entre caracteres)
    ↓
Hook useBarcodeScanner detecta input rápido
    ↓
Llama a GET /api/productos/barcode/7790001000010
    ↓
┌── Producto encontrado → addItem(producto) al carrito automáticamente
└── No encontrado → toast "Producto no encontrado"
```

No se abre ningún modal. El flujo es instantáneo.

## Implementación

### Paso 1: Crear hook `useBarcodeScanner`

**Archivo:** `src/lib/hooks/useBarcodeScanner.ts`

Lógica:
- Escuchar eventos `keydown` a nivel global
- Acumular caracteres en un buffer
- Si el tiempo entre caracteres es < 50ms → es un escáner
- Si el tiempo entre caracteres es > 50ms → es un humano, ignorar (dejar que lo maneje `usePOSHotkeys`)
- Al recibir Enter con buffer lleno y timing de escáner:
  1. Prevenir que se abra el `SearchModal`
  2. Llamar a `GET /api/productos/barcode/{buffer}`
  3. Si encuentra → `addItem(producto)`
  4. Si no → toast de error
  5. Limpiar buffer

```typescript
// Pseudocódigo
const SCANNER_THRESHOLD_MS = 50;
const MIN_BARCODE_LENGTH = 6;

function useBarcodeScanner(onProductFound: (product) => void) {
  const buffer = useRef('');
  const lastKeyTime = useRef(0);

  useEffect(() => {
    const handleKeyDown = async (e: KeyboardEvent) => {
      // Ignorar si hay un input/textarea con focus
      if (isTypingInInput()) return;

      const now = Date.now();
      const timeDiff = now - lastKeyTime.current;

      if (e.key === 'Enter' && buffer.current.length >= MIN_BARCODE_LENGTH) {
        // Verificar que el tipeo fue rápido (escáner)
        if (timeDiff < SCANNER_THRESHOLD_MS * buffer.current.length) {
          e.preventDefault();
          e.stopImmediatePropagation();
          const barcode = buffer.current;
          buffer.current = '';
          // Buscar producto por barcode
          const producto = await fetchByBarcode(barcode);
          if (producto) onProductFound(producto);
          else toast.error('Producto no encontrado');
        }
        buffer.current = '';
      } else if (e.key.length === 1 && !e.ctrlKey && !e.altKey) {
        if (timeDiff > 500) buffer.current = ''; // Reset si pasó mucho tiempo
        buffer.current += e.key;
      }

      lastKeyTime.current = now;
    };

    window.addEventListener('keydown', handleKeyDown, { capture: true });
    return () => window.removeEventListener('keydown', handleKeyDown, { capture: true });
  }, []);
}
```

**Importante:** Usar `{ capture: true }` y `stopImmediatePropagation()` para que el evento no llegue a `usePOSHotkeys` y no abra el `SearchModal`.

### Paso 2: Agregar función API `fetchProductoByBarcode`

**Archivo:** `src/lib/api/productos.ts`

```typescript
export async function fetchProductoByBarcode(barcode: string): Promise<ProductoApi | null> {
  const res = await fetch(`/api/proxy/productos/barcode/${barcode}`);
  if (res.status === 404) return null;
  if (!res.ok) throw new Error('Error buscando producto');
  return res.json();
}
```

### Paso 3: Integrar en el layout del POS

**Archivo:** `src/app/(app)/pos/layout.tsx`

```typescript
useBarcodeScanner((producto) => {
  addItem(producto);
  toast.success(`${producto.descripcion} agregado`);
});
```

### Paso 4: Ajustar `usePOSHotkeys`

**Archivo:** `src/lib/hooks/usePOSHotkeys.ts`

El hook de barcode usa `capture: true` y `stopImmediatePropagation()`, así que si el input es rápido (escáner), `usePOSHotkeys` nunca recibe el evento. Si es lento (humano), sigue funcionando como antes y abre el modal.

No debería requerir cambios en `usePOSHotkeys`, pero verificar que no haya conflictos.

## Archivos a crear/modificar

| Archivo | Acción |
|---------|--------|
| `src/lib/hooks/useBarcodeScanner.ts` | Crear — hook de detección de escáner |
| `src/lib/api/productos.ts` | Modificar — agregar `fetchProductoByBarcode` |
| `src/app/(app)/pos/layout.tsx` | Modificar — integrar `useBarcodeScanner` |

## Edge cases

- **Producto ya en el carrito:** `addItem` ya maneja esto — incrementa cantidad
- **Escáner lento (bluetooth):** Ajustar `SCANNER_THRESHOLD_MS` si hay escáneres lentos. Podría ser configurable
- **Código de barras no numérico:** Soportar cualquier formato (EAN-13, UPC, Code 128, etc.)
- **Múltiples escaneos rápidos:** El buffer se limpia después de cada Enter, así que escaneos consecutivos funcionan
- **Modal abierto:** Si hay un modal abierto (ej: cobro), ignorar el escaneo o cerrar el modal primero

## Testing

- [ ] Escanear producto existente → se agrega al carrito
- [ ] Escanear producto inexistente → toast de error
- [ ] Escanear mismo producto 2 veces → cantidad incrementa a 2
- [ ] Tipear manualmente un código → abre SearchModal como antes
- [ ] Escanear durante modal de cobro → no hace nada
- [ ] Escanear rápido varios productos seguidos → todos se agregan
