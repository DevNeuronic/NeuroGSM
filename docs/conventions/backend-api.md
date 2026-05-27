# Convención: Backend API (Swagger)

El archivo `swagger.json` en la raíz del proyecto contiene la especificación actualizada de todos los endpoints del backend .NET.

## Regla

Antes de asumir el formato de un request/response, los parámetros de un endpoint, o el comportamiento de paginación/filtros, **consultá `swagger.json`**. No adivines — leé el spec.

## Cuándo consultar

- Al crear o modificar funciones en `src/lib/api/`
- Al agregar campos a interfaces (`*Dto`, `*Request`, `*Filters`)
- Al conectar un formulario o listado con un endpoint
- Cuando haya dudas sobre: tipos de datos, valores default, parámetros opcionales/obligatorios, formato de respuesta
