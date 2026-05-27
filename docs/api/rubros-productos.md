# API Reference — Rubros y Productos

> Base URL: `http://localhost:5006`  
> Todos los endpoints requieren `Authorization: Bearer <token>`.  
> Obtener token: `POST /api/auth/login` con `{ "email", "password", "tenantSlug" }`.

---

## Cambios respecto a la versión anterior

| Antes | Ahora |
|---|---|
| `GET /api/categorias` | `GET /api/rubros` |
| `Categoria.Id` era `Guid` | `Rubro.Id` es `int` |
| `Producto.SKU` | `Producto.Codigo` |
| `Producto.Nombre` | `Producto.Descripcion` |
| `Producto.Descripcion` | `Producto.Detalle` |
| `Producto.Activo` | `Producto.Habilitado` |
| `Producto.CategoriaId` (Guid) | `Producto.RubroId` (int) |
| `Producto.CategoriaNombre` | `Producto.RubroNombre` |
| `GET /api/productos?categoriaId=` | `GET /api/productos?rubroId=` (int) |
| `GET /api/productos?activo=` | `GET /api/productos?habilitado=` |
| `GET /api/depositos/valor-inventario?categoriaId=` | `?rubroId=` (int) |

---

## Autenticación

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "admin@pumashop.com",
  "password": "Admin123!",
  "tenantSlug": "puma01"
}
```

**Respuesta:** `{ "accessToken", "refreshToken", "expiresIn" }`

---

## Rubros

### `GET /api/rubros`

Lista los rubros de la empresa.

| Query param | Tipo | Default | Descripción |
|---|---|---|---|
| `incluirInhabilitados` | bool | `false` | Incluir rubros inhabilitados |

**Respuesta 200:**
```json
[
  {
    "id": 1,
    "codigo": "CAFE",
    "nombre": "Café y Bebidas Calientes",
    "descripcion": "Cafés, mates, infusiones",
    "habilitado": true,
    "orden": 1,
    "cantidadProductos": 3
  }
]
```

---

### `GET /api/rubros/{id}`

Obtiene un rubro por ID entero.

```http
GET /api/rubros/1
```

**Respuesta 200:** mismo shape que el elemento de la lista.  
**Respuesta 404:** rubro no existe.

---

### `POST /api/rubros` *(Admin)*

```json
{
  "codigo": "SNACKS",
  "nombre": "Snacks Frescos",
  "descripcion": "Medialunas, sandwiches, tortas",
  "orden": 2
}
```

**Respuesta 201:** `Location: /api/rubros/{id}` + body del rubro creado.

| Campo | Tipo | Requerido | Max |
|---|---|---|---|
| `codigo` | string | ✓ | 40 |
| `nombre` | string | ✓ | 100 |
| `descripcion` | string | — | 200 |
| `orden` | int | — | — |

---

### `PUT /api/rubros/{id}` *(Admin)*

```json
{
  "codigo": "SNACKS",
  "nombre": "Snacks y Facturas",
  "descripcion": "...",
  "orden": 2,
  "habilitado": true
}
```

Incluye `habilitado` para reactivar un rubro inhabilitado.

---

### `DELETE /api/rubros/{id}` *(Admin)*

Soft-delete: pone `habilitado = false`. Falla con **409** si el rubro tiene productos habilitados asociados.

---

## Productos

### `GET /api/productos`

| Query param | Tipo | Descripción |
|---|---|---|
| `rubroId` | int | Filtrar por rubro |
| `search` | string | Busca en Descripcion, Codigo y CodigoBarras (case-insensitive) |
| `habilitado` | bool | `true` = solo activos, `false` = solo inactivos, omitir = todos |
| `marca` | string | Filtrar por marca (case-insensitive, parcial) |
| `pagina` | int | Default `1` |
| `porPagina` | int | Default `20` |

**Ejemplo:**
```http
GET /api/productos?rubroId=1&habilitado=true&pagina=1&porPagina=20
```

**Respuesta 200:**
```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "codigo": "CAF001",
    "codigoBarras": null,
    "descripcion": "Café Espresso",
    "detalle": null,
    "imagenUrl": null,
    "rubroId": 1,
    "rubroNombre": "Café y Bebidas Calientes",
    "costo": 750.00,
    "precio": 1500.00,
    "alicuotaIVA": 21.00,
    "marca": null,
    "modelo": null,
    "codigoExterno": null,
    "comisionPorcentaje": null,
    "unidadMedidaCodigo": null,
    "unidades": null,
    "actListaPrecioRef": false,
    "mueveStock": false,
    "tipo": "S",
    "habilitado": true,
    "stockTotal": 0.0,
    "stocksPorDeposito": []
  }
]
```

---

### `GET /api/productos/barcode/{codigoBarras}`

```http
GET /api/productos/barcode/7790895001015
```

**Respuesta 200:** objeto producto completo.  
**Respuesta 404:** no encontrado o producto inhabilitado.

---

### `GET /api/productos/{id}`

```http
GET /api/productos/3fa85f64-5717-4562-b3fc-2c963f66afa6
```

**Respuesta 200:** mismo shape que la lista. `stocksPorDeposito` siempre presente con detalle por depósito.

---

### `POST /api/productos` *(Admin)*

```json
{
  "codigo": "LUB003",
  "codigoBarras": "7791138240021",
  "descripcion": "Aceite Mobil 5W30 1L",
  "detalle": "Aceite sintético para autos modernos",
  "rubroId": 4,
  "costo": 8000.00,
  "precio": 16000.00,
  "alicuotaIVA": 21.0,
  "marca": "Mobil",
  "modelo": "5W30",
  "codigoExterno": "MOB-5W30-1L",
  "comisionPorcentaje": null,
  "unidadMedidaCodigo": "LT",
  "unidades": 1.0,
  "actListaPrecioRef": false,
  "mueveStock": true,
  "tipo": "S",
  "depositoId": null,
  "stockInicial": 10,
  "stockMinimo": 2,
  "largo": null,
  "ancho": null,
  "alto": null,
  "peso": null
}
```

**Campos requeridos:** `codigo`, `descripcion`, `rubroId`, `precio`, `alicuotaIVA`.

| Campo | Tipo | Notas |
|---|---|---|
| `codigo` | string (16) | Único por empresa. Solo letras, números, `-`, `_` |
| `descripcion` | string (100) | Nombre visible del producto |
| `detalle` | string (200) | Descripción larga, opcional |
| `rubroId` | int | ID del rubro (ver `/api/rubros`) |
| `costo` | decimal | Precio de costo |
| `precio` | decimal | Precio de venta (con IVA incluido) |
| `alicuotaIVA` | decimal | 0 / 10.5 / 21 / 27 |
| `marca` | string (100) | Opcional |
| `modelo` | string (100) | Opcional |
| `codigoExterno` | string (40) | Código en sistema externo |
| `unidadMedidaCodigo` | string (40) | Ej: `"UN"`, `"KG"`, `"LT"` |
| `unidades` | decimal | Cantidad por unidad de venta |
| `mueveStock` | bool | Si aplica descuento de stock al vender |
| `tipo` | char | `S`=Simple, `P`=Pesable, `C`=Combo, `Z`=Servicio |
| `depositoId` | Guid? | Para stock inicial. Si `null` usa depósito default |
| `stockInicial` | decimal | Stock al crear. Default `0` |
| `stockMinimo` | decimal | Alerta de stock mínimo. Default `0` |
| `largo/ancho/alto/peso` | decimal? | Atributos físicos para envíos |

**Respuesta 201:** `Location: /api/productos/{id}` + body completo.

---

### `PUT /api/productos/{id}` *(Admin)*

Mismo body que POST pero sin `depositoId`, `stockInicial`, `stockMinimo`. Incluye `habilitado` para reactivar.

```json
{
  "codigo": "LUB003",
  "descripcion": "Aceite Mobil 5W30 1L",
  "rubroId": 4,
  "costo": 8500.00,
  "precio": 17000.00,
  "alicuotaIVA": 21.0,
  "marca": "Mobil",
  "habilitado": true,
  ...
}
```

---

### `DELETE /api/productos/{id}` *(Admin)*

Soft-delete: pone `habilitado = false`. Responde **204 No Content**.

---

### `POST /api/productos/{id}/imagen` *(Admin)*

Sube o reemplaza la imagen del producto.

```http
POST /api/productos/{id}/imagen
Content-Type: multipart/form-data

imagen: <archivo>
```

- Formatos permitidos: `image/jpeg`, `image/png`, `image/webp`
- Tamaño máximo: **10 MB**
- La URL queda en `producto.imagenUrl`

**Respuesta 200:** objeto producto actualizado.

---

## Inventario (endpoint actualizado)

### `GET /api/depositos/valor-inventario`

| Query param | Tipo | Descripción |
|---|---|---|
| `depositoId` | Guid? | Filtrar por depósito |
| `rubroId` | int? | Filtrar por rubro *(antes era `categoriaId` Guid)* |

**Respuesta 200:**
```json
{
  "valorTotal": 250000.00,
  "porDeposito": [
    { "depositoId": "...", "nombre": "Depósito Central", "valor": 250000.00 }
  ],
  "porRubro": [
    { "rubroId": 4, "nombre": "Lubricantes", "valor": 190000.00 },
    { "rubroId": 3, "nombre": "Bebidas", "valor": 60000.00 }
  ]
}
```

---

## Tipos de producto (`tipo`)

| Valor | Significado |
|---|---|
| `S` | Simple — ítem genérico |
| `P` | Pesable — se vende por peso/cantidad variable |
| `C` | Combo — agrupa otros productos |
| `Z` | Servicio — no mueve stock |

---

## Códigos de error comunes

| HTTP | Cuándo |
|---|---|
| 400 | Validación fallida (campo requerido, longitud excedida, etc.) |
| 401 | Token ausente o expirado |
| 403 | Rol insuficiente (endpoint Admin, usuario Cajero) |
| 404 | Recurso no encontrado |
| 409 | Conflicto: código duplicado, rubro con productos activos, etc. |

---

## Seed disponible en desarrollo

Credenciales: `admin@pumashop.com / Admin123!`, tenant slug: `puma01`

| Rubro | ID | Código |
|---|---|---|
| Café y Bebidas Calientes | 1 | CAFE |
| Snacks Frescos | 2 | SNACKS |
| Bebidas | 3 | BEB |
| Lubricantes | 4 | LUB |
| Merchandising | 5 | MERCH |

10 productos seed disponibles en `GET /api/productos`.
