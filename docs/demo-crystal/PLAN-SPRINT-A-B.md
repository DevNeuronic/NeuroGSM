# Plan — Crystal Ice: Sprint A + B

## Scope
7 features para completar el flujo demo punta a punta.

## ✅ Ya implementado
- Motivo de rechazo en presupuesto (UI y backend ya funcionan)

## Sprint A — Flujo ventas completo

| # | Feature | Est. | Toca no-crystal |
|---|---------|------|-----------------|
| A1 | Stock reservado visual | 35 min | ⚠️ stock page |
| A2 | Remito parcial por ítem | 40 min | ❌ |
| A3 | PDF del remito | 80 min | ❌ |
| A4 | Simulación mail | 15 min | ❌ |
| A5 | Factura desde remito | 150 min | ⚠️ FacturaService |

## Sprint B — Informes

| # | Feature | Est. |
|---|---------|------|
| B1 | Pendientes de recepción (compras) | 60 min |
| B2 | Ventas por vendedor | 60 min |

## Notas clave
- No se necesita ninguna migración de BD (todas las columnas ya existen)
- `DepositoProducto.StockReservado` ya existe, solo falta exponerlo en el DTO
- `Remito.FacturaId` ya existe (preparado para A5)
- QuestPDF ya instalado y licenciado
- El mail (A4) es simulación UI, sin backend
