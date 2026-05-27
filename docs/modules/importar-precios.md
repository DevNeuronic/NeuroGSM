# API: Importación de Lista de Precios desde Excel

## Endpoint

```
POST /api/lista-precios/importar
```

## Autenticación

Requiere JWT con rol **Admin**.

```
Authorization: Bearer <token>
```

---

## Request

- **Content-Type:** `multipart/form-data`
- **Tamaño máximo:** 20 MB

| Campo     | Tipo   | Requerido | Descripción                     |
|-----------|--------|-----------|---------------------------------|
| `archivo` | `File` | Sí        | Archivo `.xlsx` con los precios |

### Ejemplo con fetch

```js
const formData = new FormData();
formData.append("archivo", excelFile); // File object

const response = await fetch("/api/lista-precios/importar", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${token}`,
  },
  body: formData,
});

const result = await response.json();
```

### Ejemplo con axios

```js
const formData = new FormData();
formData.append("archivo", excelFile);

const { data } = await axios.post("/api/lista-precios/importar", formData, {
  headers: {
    Authorization: `Bearer ${token}`,
    "Content-Type": "multipart/form-data",
  },
});
```

---

## Response exitosa — `200 OK`

```json
{
  "mensaje": "Importacion completada",
  "filasProcesadas": 42
}
```

| Campo             | Tipo     | Descripción                       |
|-------------------|----------|-----------------------------------|
| `mensaje`         | `string` | Mensaje descriptivo del resultado |
| `filasProcesadas` | `number` | Cantidad de filas procesadas      |

---

## Respuestas de error — `400 Bad Request`

El servidor retorna `400` con un mensaje en el body cuando:

| Causa                               | Mensaje de error                                     |
|-------------------------------------|------------------------------------------------------|
| El archivo no es un Excel válido    | `"Error al abrir excel: ..."`                        |
| Las cabeceras no coinciden          | `"Error formato de cabecera"`                        |
| Supera el máximo de filas (10 000)  | `"Excede maximo de lineas. Cantidad maxima: 10000"`  |
| Un producto no existe               | `"Producto XXXX no existe"`                          |

---

## Formato del archivo Excel

| Fila   | Contenido                         |
|--------|-----------------------------------|
| 1 – 2  | Vacías o informativas (ignoradas) |
| **3**  | **Cabeceras obligatorias**        |
| 4+     | Datos                             |

### Cabeceras (fila 3) — deben ser exactamente estas

| Columna | Cabecera                        |
|---------|---------------------------------|
| A       | `ListaPrecioCodigo`             |
| B       | `ListaPrecioProductoCod`        |
| C       | `ListaPrecioProductoPrecio`     |
| D       | `ListaPrecioProductoHabilitado` |

### Ejemplo de datos (fila 4 en adelante)

| ListaPrecioCodigo | ListaPrecioProductoCod | ListaPrecioProductoPrecio | ListaPrecioProductoHabilitado |
|-------------------|------------------------|---------------------------|-------------------------------|
| LISTA_A           | PROD001                | 1500.00                   | SI                            |
| LISTA_A           | PROD002                | 800.50                    | NO                            |
| LISTA_B           | PROD001                | 1400.00                   | SI                            |

> **Nota:** El campo `ListaPrecioProductoHabilitado` acepta `SI` (habilitado) o cualquier otro valor (deshabilitado). No es case-sensitive.

---

## Comportamiento de la importación

- Si el par `(ListaPrecioCodigo, ProductoCodigo)` **ya existe** → actualiza precio, habilitado y fecha.
- Si **no existe** → crea un nuevo registro.
- Si **cualquier fila falla** (producto no encontrado, formato incorrecto) → la importación se **detiene** y no se guarda nada.
- Un mismo archivo puede actualizar **múltiples listas de precios** a la vez (columna A define la lista por fila).



Request
Content-Type: multipart/form-data
Tamaño máximo: 20 MB

| Campo     | Tipo   | Requerido | Descripción                     |
|-----------|--------|-----------|---------------------------------|
| archivo | File | Sí        | Archivo .xlsx con los precios |