# Cambios de API — QA fixes: Inventario, Stock, Categorías y Tienda

Fecha: 2026-04-27  
Branch: `staging`

---

## 1. TIENDA-015 — Cobro a Consumidor Final ya no da error 409

**Qué pasaba:** `POST /api/facturas` con tipo `B` y el cliente *Consumidor Final* devolvía 409 porque ese cliente no tenía Situación IVA configurada.

**Qué cambió en el backend:** El seed y la migración corrigen los clientes existentes. No hay cambio en el contrato del endpoint de facturas.

**Acción frontend:** Ninguna. Si el error sigue apareciendo en otra cuenta, es porque el cliente fue creado sin `sitAnteIVA`; el nuevo mensaje de error lo indica claramente:

```
"El cliente 'X' no tiene Situación IVA configurada. Actualice el cliente antes de emitir comprobante."
```

Para crear/actualizar clientes correctamente, asegurarse de enviar `sitAnteIVA` en `POST /api/clientes` y `PUT /api/clientes/{id}`. Si se omite, el backend lo deriva del campo `categoriaCodigo` cuando coincide con `RI`, `M`, `EX` o `CF`.

---

## 2. CATEGORIAS-013 — Soft delete: inactivar en lugar de borrar

### `GET /api/categorias`

**Nuevo query param:**

| Param | Tipo | Default | Descripción |
|-------|------|---------|-------------|
| `incluirInactivas` | `boolean` | `false` | Si `true`, devuelve también las categorías inactivas |

**Nuevo campo en la respuesta:**

```jsonc
// CategoriaDto — campo agregado
{
  "id": "...",
  "nombre": "Bebidas",
  "descripcion": null,
  "imagenUrl": null,
  "orden": 1,
  "activo": true,       // ← NUEVO
  "cantidadProductos": 5
}
```

### `PUT /api/categorias/{id}`

**Nuevo campo en el body:**

```jsonc
{
  "nombre": "Bebidas",
  "descripcion": null,
  "imagenUrl": null,
  "orden": 1,
  "activo": true    // ← NUEVO — omitir o enviar true para mantener activa; false para inactivar
}
```

> Usar `PUT` con `activo: true` para **reactivar** una categoría previamente inactivada.

### `DELETE /api/categorias/{id}`

El delete ahora es **soft delete**: la categoría queda con `activo: false` en la base de datos en lugar de eliminarse físicamente. El comportamiento de la respuesta no cambia (`204 No Content`).

La guarda contra categorías con productos activos sigue vigente (responde `409`).

---

## 3. INVENTARIO-006 — Stock inicial al crear producto

### `POST /api/productos`

**Nuevos campos opcionales en el body:**

```jsonc
{
  // campos existentes...
  "sku": "PROD-001",
  "nombre": "Agua mineral 500ml",
  "categoriaId": "...",
  "precio": 500.00,
  "alicuotaIVA": 10.5,

  // ← NUEVOS (todos opcionales)
  "depositoId": "guid-del-deposito",  // null → usa el depósito predeterminado
  "stockInicial": 50,                 // default 0 → no crea movimiento si es 0
  "stockMinimo": 10                   // default 0
}
```

Si `stockInicial > 0`, el backend crea automáticamente el `DepositoProducto` y registra el `MovimientoStock` de entrada. La respuesta ya incluye el `stockTotal` (ver sección 5).

---

## 4. INVENTARIO-005 — Valor del inventario (endpoint nuevo)

### `GET /api/depositos/valor-inventario`

**Query params opcionales:**

| Param | Tipo | Descripción |
|-------|------|-------------|
| `depositoId` | `guid` | Filtra por depósito |
| `categoriaId` | `guid` | Filtra por categoría de producto |

**Respuesta `200`:**

```jsonc
{
  "valorTotal": 125000.00,
  "porDeposito": [
    { "depositoId": "...", "nombre": "Depósito Central", "valor": 80000.00 },
    { "depositoId": "...", "nombre": "Depósito Playa",   "valor": 45000.00 }
  ],
  "porCategoria": [
    { "categoriaId": "...", "nombre": "Bebidas",    "valor": 60000.00 },
    { "categoriaId": "...", "nombre": "Snacks",     "valor": 65000.00 }
  ]
}
```

Cálculo: `SUM(stock × precio)` para todos los productos con stock > 0 en el scope elegido.

---

## 5. INVENTARIO-002 — Stock real en ProductoDto (ya no muestra 10)

### `GET /api/productos` y `GET /api/productos?busqueda=...`

**Nuevo campo en cada item:**

```jsonc
{
  "id": "...",
  "nombre": "Agua mineral 500ml",
  "precio": 500.00,
  "activo": true,
  "stockTotal": 50,       // ← NUEVO — suma de stock en todos los depósitos
  "stocksPorDeposito": null  // null en listado; ver detalle en GET /api/productos/{id}
}
```

### `GET /api/productos/{id}`

Devuelve además el detalle por depósito:

```jsonc
{
  "id": "...",
  "nombre": "Agua mineral 500ml",
  "precio": 500.00,
  "activo": true,
  "stockTotal": 50,
  "stocksPorDeposito": [          // ← NUEVO
    {
      "depositoId": "...",
      "depositoNombre": "Depósito Central",
      "stock": 30,
      "stockMinimo": 10
    },
    {
      "depositoId": "...",
      "depositoNombre": "Depósito Playa",
      "stock": 20,
      "stockMinimo": 5
    }
  ]
}
```

> **Nota:** El campo `stockTotal` reemplaza el valor hardcodeado `10` que mostraba la UI en el formulario de modificación. Cablear ese campo con `GET /api/productos/{id}` resuelve el hallazgo INVENTARIO-002.

---

## Resumen de endpoints con cambios

| Método | Endpoint | Cambio |
|--------|----------|--------|
| `GET` | `/api/categorias` | Nuevo param `?incluirInactivas=false`; respuesta incluye `activo` |
| `PUT` | `/api/categorias/{id}` | Body acepta `activo` para reactivar/inactivar |
| `DELETE` | `/api/categorias/{id}` | Soft delete (la categoría no se elimina físicamente) |
| `POST` | `/api/productos` | Body acepta `depositoId`, `stockInicial`, `stockMinimo` |
| `GET` | `/api/productos` | Respuesta incluye `stockTotal` |
| `GET` | `/api/productos/{id}` | Respuesta incluye `stockTotal` y `stocksPorDeposito` |
| `GET` | `/api/productos?busqueda=` | Respuesta incluye `stockTotal` |
| `GET` | `/api/depositos/valor-inventario` | **Endpoint nuevo** — params `depositoId`, `categoriaId` |

---

## Sin cambios (hallazgos que son solo frontend)

| Hallazgo | Por qué no hay cambio de API |
|----------|------------------------------|
| INVENTARIO-003 — Búsqueda de productos en CRUD | `GET /api/productos?busqueda=&categoriaId=` ya existía |
| INVENTARIO-007 — Filtro por categoría en CRUD | Mismo endpoint |
| STOCK-009 — Alta de depósitos | CRUD completo en `GET/POST/PUT/DELETE /api/depositos` ya existía |
