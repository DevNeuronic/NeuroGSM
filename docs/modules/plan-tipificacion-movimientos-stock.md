# Plan: Tipificación de movimientos manuales de stock

## Contexto
El backend ahora soporta `tipoMovimiento` ("Ajuste" | "Mercaderia") y `textoLibre` en los endpoints de entrada/salida de stock y en el listado de movimientos. Hay que actualizar el frontend para enviar y mostrar estos campos.

## Archivos a modificar

| # | Archivo | Cambio |
|---|---------|--------|
| 1 | `src/lib/api/stock.ts` | Agregar `tipoMovimiento` y `textoLibre` al tipo `MovimientoStockDto`, y a los request `RegistrarEntradaStockRequest` / `RegistrarSalidaStockRequest` |
| 2 | `src/components/admin/stock/AjusteStockModal.tsx` | Agregar dropdown "Tipo de Movimiento" + campo texto dinámico con validación |
| 3 | `src/app/(app)/admin/stock/movimientos/page.tsx` | Agregar columnas "Tipo" y "Referencia" a la tabla |
| 4 | `src/app/(app)/pos/stock/movimientos/page.tsx` | Idem columnas "Tipo" y "Referencia" |

## Detalle por archivo

### 1. `src/lib/api/stock.ts` — Tipos

```ts
// MovimientoStockDto: agregar
tipoMovimiento: string | null;
textoLibre: string | null;

// RegistrarEntradaStockRequest: agregar
tipoMovimiento: 'Ajuste' | 'Mercaderia';
textoLibre: string;

// RegistrarSalidaStockRequest: agregar
tipoMovimiento: 'Ajuste' | 'Mercaderia';
textoLibre: string;
```

### 2. `AjusteStockModal.tsx` — Formulario

- Nuevo state: `tipoMovimiento` (default `'Ajuste'`) y `textoLibre` (default `''`)
- Reset ambos en el `useEffect` de `isOpen`
- **Dropdown** "Tipo de Movimiento" entre el bloque de Entrada/Salida y Cantidad:
  - Opciones: `Ajuste` / `Mercadería` (display con tilde, valor sin tilde)
- **Campo texto** debajo del dropdown, etiqueta dinámica según tabla:

  | tipoMovimiento | sentido (tipo) | label | required |
  |---|---|---|---|
  | Ajuste | Ambos | "Motivo de Ajuste" | Sí |
  | Mercaderia | Entrada | "Número de Remito" | Sí |
  | Mercaderia | Salida | "Número de Remito" | No |

- Actualizar `isValid` para incluir la obligatoriedad del textoLibre
- Enviar `tipoMovimiento` y `textoLibre` en el body de `registrarEntrada` / `registrarSalida`
- Los errores 400 ya se manejan con el `catch` existente que hace `alert(error.message)` — la API devuelve el mensaje descriptivo

### 3-4. Páginas de movimientos (admin + POS)

La tabla actual usa `grid-cols-12` con distribución: Fecha(2) Producto(3) Depósito(2) Cantidad(2) Origen(3).

Nueva distribución: Fecha(2) Producto(2) Depósito(2) Cantidad(1) **Tipo(2)** **Referencia(2)** Origen(1)

- Columna **Tipo**: muestra `m.tipoMovimiento` o `—` si null (movimientos automáticos)
- Columna **Referencia**: muestra `m.textoLibre` o `—` si null
- Actualizar skeletons para matchear las nuevas columnas
- Mismos cambios en ambas páginas (admin y POS)

## Verificación
1. Abrir el modal de ajuste de stock, verificar que el dropdown y campo texto aparecen
2. Probar que la validación funciona (Ajuste requiere motivo, Mercadería+Entrada requiere remito, Mercadería+Salida no requiere)
3. Registrar un movimiento y verificar que las columnas Tipo y Referencia se muestran en el listado
4. Verificar que movimientos automáticos (ventas) muestran `—` en las nuevas columnas
