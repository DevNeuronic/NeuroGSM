# Respuestas — 3 preguntas sobre la API PumaShop

---

## 1. ¿Existe un cliente "Consumidor Final" ya creado? ¿ID fijo?

**Sí existe, pero NO tiene ID fijo.**

El seed lo crea así:
```
Nombre: "Consumidor"  Apellido: "Final"  CategoriaCodigo: "CF"
```

El `id` es autoincremental (número entero), por lo que varía por entorno.

### ¿Cómo obtenerlo desde el POS?

Al iniciar sesión, hacer una sola llamada y guardar el ID en el store global:

```http
GET /api/clientes?porPagina=100
Authorization: Bearer <token>
```

Filtrar en el frontend el que tenga:
```json
{ "categoriaCodigo": "CF", "nombre": "Consumidor", "apellido": "Final" }
```

O si preferís ir más directo, el cliente CF seed no tiene documento asignado,
así que lo más seguro es listar y encontrarlo por `categoriaCodigo === "CF"` + `habilitado === true`.

### Recomendación práctica

Guardar el ID en el store al iniciar el POS (ej: `useVentaStore.clienteGenericoId`).
Para ventas sin cliente identificado, usar ese ID directamente sin pedir datos al usuario.

---

## 2. ¿`tipoComprobanteCodigo` siempre `"B"` o puede ser `"A"`?

**El backend acepta cualquier string — no valida el código.**

```csharp
// ValidacionFacturaService.cs
public Task ValidarAsync(string? tipoComprobanteCodigo)
{
    return Task.CompletedTask;  // ← sin lógica, pasa cualquier cosa
}
```

### Regla de negocio para el POS

| Cliente | Comprobante a usar |
|---------|-------------------|
| `CF` (Consumidor Final) | `"B"` |
| `RI` (Responsable Inscripto) | `"A"` |
| `M` (Monotributista) | `"B"` o `"C"` según acuerdo |
| Sin cliente / genérico | `"B"` |

**Para el POS básico: mandar siempre `"B"`.**
Si en el futuro se necesita `"A"`, alcanza con cambiar el string — el backend no lo rechaza.

---

## 3. `puntoVentaId` — ¿`null` o el ID de la terminal?

**Puede ir `null` sin problema.**

El comportamiento en el backend es:

```csharp
// ConfirmarAsync en FacturaService.cs
if (factura.PuntoVentaId.HasValue)
    factura.Numero = await _numeracion.GetProxNumeroAsync(factura.PuntoVentaId.Value);
// Si es null → Numero queda null, no se asigna número AFIP
```

### Tabla de decisión

| Escenario | `puntoVentaId` | Resultado |
|-----------|---------------|-----------|
| POS sin integración AFIP | `null` | Factura confirmada, `numero: null` |
| POS con integración AFIP | UUID de la sucursal | Factura confirmada, `numero: 1042` (correlativo AFIP) |

**Para el POS actual: mandar `null`.**

El `puntoVentaId` es el `id` de la **sucursal** (no de la terminal), y se usaría
solo cuando esté configurada la integración con AFIP para emitir comprobantes fiscales.

---

## Resumen ejecutivo

| Pregunta | Respuesta |
|----------|-----------|
| ID del CF | No es fijo — buscarlo al iniciar el POS y guardar en store |
| `tipoComprobanteCodigo` | Usar `"B"` siempre para el POS básico |
| `puntoVentaId` | Mandar `null` mientras no haya integración AFIP |
