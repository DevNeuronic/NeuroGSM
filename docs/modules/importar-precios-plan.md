# Plan: Importar Lista de Precios desde Excel

## Resumen

Agregar una pantalla en el panel admin que permita subir un archivo `.xlsx` al endpoint
`POST /api/lista-precios/importar` y mostrar el resultado (éxito con cantidad de filas
procesadas o detalle del error).

Este plan **solo cubre la importación**. No incluye listar/editar listas de precios
(no está en la spec entregada).

## Contexto del proyecto relevante

- El proxy [src/app/api/proxy/[...path]/route.ts](../src/app/api/proxy/%5B...path%5D/route.ts) **ya soporta `multipart/form-data`**: reconstruye el FormData y forwardea con el JWT de la cookie `puma_access_token`. **No hay que tocarlo.**
- Patrón ya existente de upload: [`uploadProductoImagen`](../src/lib/api/productos.ts) en `src/lib/api/productos.ts:166`. Lo seguimos.
- Hooks por dominio en `src/lib/hooks/` siguiendo convención `use<Dominio>.ts` con React Query.
- Sidebar admin: [src/components/admin/Sidebar.tsx](../src/components/admin/Sidebar.tsx). Hay que agregar entrada nueva.
- `AdminGuard` en `(app)/admin/layout.tsx` ya bloquea por rol — el endpoint requiere `Admin` y el JWT lo tiene.
- "Lista de precios" hoy se referencia hardcodeada como `'DEFAULT'` en [useCheckout.ts:83](../src/lib/hooks/useCheckout.ts#L83). No hay administración previa.

## Comportamiento del backend (confirmado)

Esto define la UX y el copy de la pantalla, así que lo dejo explícito:

- **Upsert por par `(ListaPrecioCodigo, ProductoCodigo)`**: si ya existe, actualiza
  precio, habilitado y fecha. Si no existe, crea el registro.
- **Multi-lista en un solo archivo**: la columna A define la lista por fila, así que
  un mismo Excel puede tocar varias listas.
- **Atómico (todo o nada)**: si cualquier fila falla (producto no encontrado, formato
  incorrecto, cabeceras inválidas, etc.) la importación se detiene y **no se guarda
  ningún cambio**. No hay importación parcial.

**Implicancias para la UI:**

1. Antes de importar, mostrar un disclaimer prominente:
   > "Si una fila falla, no se actualizará ningún precio. Revisá el archivo antes de subir."
2. En caso de error, el mensaje del backend ya identifica la fila/producto que rompió
   (ej. `"Producto XXXX no existe"`) — mostrarlo tal cual para que el operador sepa
   qué corregir.
3. En caso de éxito, mostrar `filasProcesadas` para que el operador confirme que se
   importó la cantidad esperada.

## Archivos a crear/modificar

### 1. `src/lib/api/listaPrecios.ts` (nuevo)

API client. Misma convención que `productos.ts`. Expone:

```ts
export interface ImportarListaPreciosResponse {
  mensaje: string;
  filasProcesadas: number;
}

export async function importarListaPrecios(file: File): Promise<ImportarListaPreciosResponse>
```

Detalles:
- Usa `FormData` con campo `archivo`.
- `POST` al proxy `/api/proxy/lista-precios/importar`.
- En `!res.ok`: parsear texto crudo (la spec devuelve 400 con string en body — no JSON estructurado), envolverlo en `Error` para que el componente lo muestre.
- Validación cliente previa: extensión `.xlsx`, tamaño ≤ 20 MB. Si falla, lanzar Error sin tocar la red.

### 2. `src/lib/hooks/useListaPrecios.ts` (nuevo)

Hook con `useMutation` de React Query:

```ts
export function useImportarListaPrecios() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (file: File) => importarListaPrecios(file),
    onSuccess: () => {
      // Los precios cambiaron — invalidar productos
      qc.invalidateQueries({ queryKey: productosKeys.lists() });
    },
  });
}
```

### 3. `src/app/(app)/admin/listas-precios/page.tsx` (nuevo)

UI mínima con:
- Title + descripción del feature.
- **Disclaimer prominente sobre la atomicidad** (banner ámbar con icono de info):
  "La importación es atómica: si cualquier fila tiene un error, no se actualiza
  ningún precio. Revisá las cabeceras y los códigos de producto antes de subir."
- Drop-zone / botón "Seleccionar archivo .xlsx" (input `type="file"` con `accept=".xlsx"`).
- Preview del archivo seleccionado (nombre, tamaño formateado).
- Botón "Importar" deshabilitado mientras no haya archivo o `isPending`.
- Estados visuales:
  - **Idle:** placeholder explicando el formato (cabeceras esperadas).
  - **Loading:** spinner + "Procesando importación...".
  - **Éxito:** banner verde con `"{mensaje} ({filasProcesadas} filas)"`.
  - **Error:** banner rojo con el mensaje crudo del backend. Como puede ser tan
    específico como `"Producto PROD042 no existe"`, lo mostramos tal cual para que el
    operador identifique la fila a corregir.
- Bloque informativo (collapsible o panel lateral) con la tabla de cabeceras
  exactas y el ejemplo de filas — así el usuario sabe qué formato usar sin salir
  de la pantalla.

### 4. `src/components/admin/Sidebar.tsx` (modificar)

Agregar entrada al `menuItems`:

```ts
{ href: '/admin/listas-precios', label: 'Listas Precios', icon: DollarSign }
```

(Icono tentativo `DollarSign` o `Banknote` de lucide-react — alinear con resto.)

Posición sugerida: después de "Productos" y antes de "Stock", ya que es un feature de pricing.

## Validaciones a implementar en el cliente

| Validación              | Acción                                                           |
| ----------------------- | ---------------------------------------------------------------- |
| Archivo no seleccionado | Botón Importar deshabilitado                                     |
| Extensión ≠ `.xlsx`     | Error inline al seleccionar; no permitir continuar               |
| Tamaño > 20 MB          | Error inline al seleccionar; no permitir continuar               |
| Auth/permiso            | Ya cubierto por `AdminGuard` + JWT — no validar acá              |

## Manejo de errores del backend

El backend devuelve `400` con string en body (no JSON estructurado). En `importarListaPrecios`:

```ts
if (!res.ok) {
  const text = await res.text();
  throw new Error(text || 'Error desconocido al importar');
}
```

La página muestra el `error.message` del mutation crudo. Esto cubre los casos
documentados en la spec (`"Error al abrir excel: ..."`, `"Error formato de cabecera"`,
`"Excede maximo de lineas..."`, `"Producto XXXX no existe"`).

## Cosas que NO están en este plan (preguntar al usuario si las quiere)

- **Listar listas de precios existentes**: la spec solo expone import. No hay GET.
- **Edición manual fila a fila**: tampoco.
- **Multi-archivo / cola de importaciones**: parece overkill; la spec procesa un archivo por request.
- **Descargar plantilla `.xlsx`**: útil para el operador pero requiere generar el Excel (server-side o dependencia extra). Lo dejaría para una iteración posterior.
- **Logging / historial de importaciones**: el backend podría tenerlo pero no está expuesto en la spec.
- **Conexión con otras pantallas**: hoy `useCheckout` hardcodea `listaPrecioCodigo: 'DEFAULT'`. Permitir elegir lista al cobrar es otro feature distinto.

## Riesgos / cosas a verificar antes de codear

1. **Confirmar el path del proxy.** Si el endpoint está bajo `/api/lista-precios/importar`, el proxy va a `BACKEND_URL/api/lista-precios/importar`. Validar que el backend responda en esa misma ruta.
2. **Cache invalidation.** Tras importar, los precios de productos cambian. Invalidamos `productosKeys.lists()`. Si hay otras queries que muestran precios (ej. detalle de factura, histórico), evaluar si también necesitan invalidación. Por ahora con `productosKeys.lists()` debería alcanzar.
3. **Error de cabeceras case-sensitive.** La spec marca cabeceras "exactamente estas" — el usuario va a romperse la cabeza si pone `listaprecioCodigo` minúscula. Mostrar la lista exacta en la UI lo mitiga.

## Pasos de implementación (cuando lo apruebes)

1. Crear `src/lib/api/listaPrecios.ts` con la función + interfaces.
2. Crear `src/lib/hooks/useListaPrecios.ts` con la mutation.
3. Crear `src/app/(app)/admin/listas-precios/page.tsx` con la UI.
4. Agregar item al sidebar admin.
5. Probar manualmente: archivo válido, archivo con cabecera mal, archivo > 20 MB, archivo no `.xlsx`, producto inexistente.
6. (Opcional) Test unitario del cliente API con MSW si queremos.

## Estimación

Pequeño-mediano. ~1-2 horas de implementación + prueba manual.
