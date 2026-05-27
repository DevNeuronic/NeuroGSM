---
title: Diferencia consolidada + Formato Concepto canónico
status: pendiente
fecha: 2026-05-20
owner: Leandro
alcance: frontend (puma-stg) + backend (puma-pos-backend)
---

# Plan — Bugs Apertura/Diferencia + Formato Concepto Comprobante

## Contexto

Dos bugs reportados sobre el módulo de Caja/Turnos:

1. **Bug 1 — Apertura → Diferencia consolidada.** En el listado de turnos del POS ([/pos/turnos](../../src/app/(app)/pos/turnos/page.tsx)) hoy se muestra el monto de apertura del turno, que aporta poco valor operativo cuando lo que importa es saber si hubo descuadre al cerrar. El reporte pide reemplazarlo por la **diferencia consolidada** entre lo declarado por el cajero y lo que el sistema esperaba, sumando todos los medios de pago.

2. **Bug 2 — Formato canónico del Concepto.** Cuando los movimientos de caja y los movimientos de cuenta corriente referencian un comprobante (legal o interno), el string que se persiste hoy es `"Venta - A 154"`. El reporte exige que se persista/muestre con la máscara canónica `{Letra}-{PV:4 dígitos}-{Numero:8 dígitos}` (ej: `RX-0001-00000067`, `A-0001-00000130`). Esto facilita búsqueda, ordenamiento y consistencia con el resto del sistema.

**Repo split:**
- Frontend Next.js: `d:\dev\puma-stg` (rama base: `staging`)
- Backend .NET: `d:\dev\puma-pos-backend`

**Decisiones tomadas:**
- Bug 1, turnos en estado `ABIERTA`: mostrar guión / "En curso" (no calcular diferencia parcial en vivo)
- Bug 2: **sin migración de datos históricos** — fix aplica solo a movimientos generados desde el deploy en adelante. Los movimientos viejos quedan con el formato `"Venta - A 154"`
- Alcance: implementar ambos repos (frontend + backend)

---

## Bug 1 — Apertura → Diferencia consolidada (frontend-only)

El backend ya devuelve `montoCierreReal` y `montoCierreSistema` en el `CajaTurnoDto` del listado, así que **no requiere cambios de backend**.

### Archivos a tocar

**[src/app/(app)/pos/turnos/page.tsx:219-223](../../src/app/(app)/pos/turnos/page.tsx#L219-L223)**

Hoy:
```tsx
<div className="text-right">
  <p className="text-label font-bold text-brand-primary/40 uppercase tracking-widest">Apertura</p>
  <p className="font-mono font-bold text-foreground">{ars(t.montoApertura)}</p>
</div>
```

Cambio:
- Label: `"Apertura"` → `"Diferencia"`
- Valor:
  - `t.estado === 'ABIERTA'` → mostrar `—` con `text-foreground-muted`
  - Caso contrario: calcular `diferencia = (t.montoCierreReal ?? 0) - (t.montoCierreSistema ?? 0)` y mostrarlo con `ars(diferencia)`
  - Colorear según signo: `text-pumas-red` si `diferencia !== 0`, `text-brand-primary` si `diferencia === 0`
  - Mantener `font-mono`

No hace falta crear helper — la resta se hace inline en el JSX.

### Tests

- Verificar si hay test e2e en [e2e/](../../e2e/) que asserte "Apertura"; si lo hay, actualizar
- No agregar tests nuevos (cambio cosmético sin lógica compleja)

---

## Bug 2 — Formato canónico del Concepto (backend + migración)

El frontend renderiza `m.concepto` tal como viene del backend, sin transformación. El fix está enteramente en el backend.

### Helper C# reutilizable

`d:\dev\puma-pos-backend\src\PumaShop.Api\Services\SimpleFe\SimpleFeMapeos.cs` ya contiene `LetraDesdeCodigo(string tipoComprobanteCodigo)` que mapea `"A"|"NC"|"ND" → "A"`, `"B"|"NCB" → "B"`, etc. Agregar en ese mismo archivo:

```csharp
public static string FormatarComprobante(string? letra, int? puntoVenta, long? numero)
{
    if (!numero.HasValue) return string.Empty;
    var pv = puntoVenta?.ToString("D4") ?? "0000";
    var nro = numero.Value.ToString("D8");
    return $"{letra ?? "X"}-{pv}-{nro}";
}
```

Equivalente a `formatComprobante()` en [src/lib/utils/format.ts:43-52](../../src/lib/utils/format.ts#L43-L52) del frontend.

### Cambios en services

**1. `d:\dev\puma-pos-backend\src\PumaShop.Api\Services\Ventas\PagoService.cs:101-103`**

Hoy:
```csharp
var conceptoVenta = factura.Numero.HasValue
    ? $"Venta - {factura.TipoComprobanteCodigo} {factura.Numero}"
    : $"Venta - Factura {factura.Id}";
```

Cambio:
```csharp
var letra = SimpleFeMapeos.LetraDesdeCodigo(factura.TipoComprobanteCodigo);
var conceptoVenta = factura.Numero.HasValue
    ? $"Venta - {SimpleFeMapeos.FormatarComprobante(letra, factura.PuntoVenta?.PuntoVentaAfip, factura.Numero)}"
    : $"Venta - Factura {factura.Id}";
```

⚠️ **Importante:** verificar que `factura.PuntoVenta` esté cargado (eager load). Si no, agregar `.Include(p => p.PuntoVenta)` en la query que carga `factura` aguas arriba en este service.

**2. `d:\dev\puma-pos-backend\src\PumaShop.Api\Services\CuentasCorrientes\CuentaCorrienteService.cs:21-22`**

Hoy:
```csharp
TipoComprobante  = factura.TipoComprobanteCodigo,
CodigoComprobante = factura.Numero?.ToString(),
```

Cambio (mantener `TipoComprobante` para no romper consultas existentes, y poner el formato canónico en `CodigoComprobante`):
```csharp
var letra = SimpleFeMapeos.LetraDesdeCodigo(factura.TipoComprobanteCodigo);
TipoComprobante  = factura.TipoComprobanteCodigo,
CodigoComprobante = SimpleFeMapeos.FormatarComprobante(letra, factura.PuntoVenta?.PuntoVentaAfip, factura.Numero),
```

Verificar también que `factura.PuntoVenta` se carga eagerly.

### Tests del helper

Crear en el proyecto de tests del backend (carpeta `tests/` o equivalente) un `SimpleFeMapeosTests.cs` con casos:

| Input | Esperado |
|---|---|
| `FormatarComprobante("A", 1, 154)` | `"A-0001-00000154"` |
| `FormatarComprobante("RX", 4001, 67)` | `"RX-4001-00000067"` |
| `FormatarComprobante("B", null, 100)` | `"B-0000-00000100"` |
| `FormatarComprobante("A", 1, null)` | `""` |
| `FormatarComprobante(null, 1, 100)` | `"X-0001-00000100"` |

---

## Plan de ramas y commits

Dos PRs independientes, una por repo. Ambos van a `staging` (no a `main`/`dev`) según convención.

| Repo | Branch | Commits sugeridos |
|---|---|---|
| `puma-stg` | `fix/turnos-diferencia-consolidada` | `fix(turnos): reemplazar columna apertura por diferencia consolidada` |
| `puma-pos-backend` | `fix/concepto-comprobante-canonico` | `feat(comprobantes): helper FormatarComprobante`<br/>`fix(pagos): persistir concepto con formato canonico`<br/>`fix(cuenta-corriente): persistir codigoComprobante con formato canonico` |

---

## Verificación end-to-end

### Bug 1
1. Levantar el stack: `cd d:\dev\puma-stack && docker compose up` (o el comando habitual del proyecto)
2. Abrir un turno, cerrarlo declarando un monto distinto al esperado → en `/pos/turnos` ver la columna **Diferencia** con el delta correcto y signo
3. Verificar que un turno ABIERTA muestre "—" en la columna
4. Verificar que un turno cerrado con diferencia = 0 se vea con `text-brand-primary` (neutro)

### Bug 2
1. Generar una venta nueva en el entorno con el backend ya deployado → en `/pos/turnos` (expandir el turno) ver que el nuevo movimiento muestra `"Venta - A-0001-00000154"` (formato canónico)
2. Confirmar que los movimientos **viejos** siguen con el formato anterior (`"Venta - A 154"`) — eso es esperado, no hubo migración
3. Verificar en cuenta corriente (cuando el backend deje de devolver mocks) que `CodigoComprobante` use el formato canónico en los registros nuevos
4. Tests unitarios del helper: `dotnet test --filter SimpleFeMapeosTests` debe pasar
5. Tests del frontend (no debería romperse nada): `cd d:\dev\puma-stg && npm test`

---

## Archivos críticos (resumen)

**Frontend (`d:\dev\puma-stg`):**
- [src/app/(app)/pos/turnos/page.tsx:219-223](../../src/app/(app)/pos/turnos/page.tsx#L219-L223) — columna a reemplazar
- [src/lib/api/caja-turnos.ts:21-38](../../src/lib/api/caja-turnos.ts#L21-L38) — DTO ya trae los datos necesarios (`montoCierreReal`, `montoCierreSistema`)
- [src/lib/utils/format.ts:43-52](../../src/lib/utils/format.ts#L43-L52) — helper `formatComprobante` ya existe (referencia para el equivalente en C#)

**Backend (`d:\dev\puma-pos-backend`):**
- `src/PumaShop.Api/Services/SimpleFe/SimpleFeMapeos.cs` — agregar `FormatarComprobante`
- `src/PumaShop.Api/Services/Ventas/PagoService.cs:101-103` — usar helper
- `src/PumaShop.Api/Services/CuentasCorrientes/CuentaCorrienteService.cs:21-22` — usar helper
- `src/PumaShop.Api/Migrations/{timestamp}_FixConceptosComprobantesCanonicos.cs` — migration SQL nueva
