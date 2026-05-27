# Flujo de prueba — Demo Crystal

> Solo visible con `NEXT_PUBLIC_ENABLE_DEMO_CRYSTAL=true` en `.env.local`.
> Los ítems crystal aparecen en violeta en el sidebar.

---

## Setup local

```bash
# 1. Levantar backend + db
cd c:\dev\puma-stack
docker compose up -d --build

# 2. Levantar frontend
cd c:\dev\puma-pos
pnpm dev
```

Abrí `http://localhost:3000`.

---
cecilia trevisono
## Flujo A — Ventas (punta a punta)

### 1. Presupuesto
1. Sidebar → **Presupuestos** → **Nueva**
2. Seleccioná cliente (autocomplete por nombre)
3. Agregá productos con cantidad, precio y descuento opcional
4. **Crear** → queda en estado `Borrador`
5. Botón **Enviar** → pasa a `Enviado`
6. Botón **Confirmar** → pasa a `Confirmado` y se crea automáticamente una **Nota de Pedido**
7. Si querés rechazar: botón **Rechazar** → ingresá el motivo → queda en `Rechazado` con el motivo visible

### 2. Stock reservado
- Al confirmar el presupuesto, el sistema reserva el stock disponible automáticamente
- Sidebar → **Stock** → la columna **Reservado** muestra la cantidad comprometida en naranja
- El stock reservado no se usa para planificación de producción

### 3. Nota de Pedido
1. Sidebar → **Notas Pedido** → abrí la que se creó desde el presupuesto
2. **Caso A — hay stock:** avanzá el estado a `En Preparación` manualmente
3. **Caso B — sin stock:** se creó una **Orden de Producción** automáticamente
   - Sidebar → **Producción** → abrí la OP → avanzala a `En Proceso` → `Terminada`
   - Volvé a la NP → avanzala a `En Preparación`

### 4. Remito (despacho total o parcial)
1. Sidebar → **Remitos** → **Nuevo**
2. Seleccioná la Nota de Pedido (solo aparecen las que están `En Preparación`)
3. Elegí depósito origen y transporte (opcional)
4. Checkbox **Bajar stock al emitir** (por defecto activo)
5. En la tabla de ítems, ajustá la columna **A despachar** por producto:
   - Dejá el máximo para despacho total
   - Bajá la cantidad para despacho parcial (el resto queda pendiente en la NP)
6. **Emitir remito** → se crea el remito
   - Si despachaste todo: la NP pasa a `Despachado`
   - Si fue parcial: podés crear otro remito más adelante con el resto
7. Desde el detalle del remito podés:
   - **Descargar PDF** → se descarga `remito-{numero}.pdf`
   - **Enviar mail** → simulación: aparece confirmación de envío por 3 segundos
   - Navegar a la NP

### 5. Factura desde remito
1. Abrí el detalle de un remito en estado `Emitido`
2. Botón **Emitir Factura** (visible solo si no tiene factura asociada)
3. Ingresá el monto cobrado y si querés bajar stock con la factura
4. **Confirmar factura** → el remito pasa a `Facturado` y aparece el link **Ver Factura →**

---

## Flujo B — Compras (independiente)

### 1. Solicitud de Cotización
1. Sidebar → **Cot. Compras** → **Nueva solicitud**
2. Completá fecha límite de respuesta (opcional) y agregá productos a cotizar con cantidad y unidad
3. **Crear solicitud** → queda en estado `Abierta`

### 2. Cargar cotizaciones de proveedores
1. Abrí la solicitud → botón **Agregar** en la sección "Agregar cotización de proveedor"
2. Seleccioná el proveedor, completá validez y condiciones
3. Ingresá el precio unitario para cada producto
4. Repetí para cada proveedor (mínimo 2 para ver la comparativa)
5. Botón **Cerrar para evaluación** → pasa a `En Evaluación`

### 3. Comparativa
- Con 2+ cotizaciones cargadas aparece automáticamente la tabla comparativa
- El precio más bajo de cada fila se resalta en verde/primario

### 4. Adjudicar → Orden de Compra
1. En la sección "Adjudicar y generar Orden de Compra"
2. Seleccioná la cotización ganadora y fecha de entrega estimada
3. **Adjudicar y crear OC** → redirige al detalle de la Orden de Compra

### 5. Recepcionar mercadería
1. Sidebar → **Órdenes Compra** → abrí la OC
2. En la sección "Recepcionar mercadería" ajustá las cantidades recibidas (puede ser parcial)
3. **Confirmar recepción** → la OC pasa a `Recepcionada`

---

## Informes

### Pendientes de recepción
1. Sidebar → **Órdenes Compra** → botón **Pendientes de recepción**
2. Tabla con todos los productos de OCs en estado `Emitida` con cantidades pedidas, recibidas y pendientes
3. Click en el número de OC para ir al detalle

### Ventas por vendedor
1. Sidebar → **Remitos** → botón **Ventas por vendedor**
2. Filtrá por rango de fechas (opcional)
3. Tabla ordenada por total vendido con cantidad de remitos y porcentaje del total

---

## Errores conocidos / troubleshooting

| Síntoma | Causa | Fix |
|---|---|---|
| Página crystal devuelve 404 | Flag no activo | Verificar `NEXT_PUBLIC_ENABLE_DEMO_CRYSTAL=true` y reiniciar `pnpm dev` |
| ERR_CACHE_MISS en Network | Service Worker de otra app | DevTools → Application → Service Workers → Unregister + Clear site data |
| 500 al crear entidad | Backend no levantado | `docker compose up -d` en `puma-stack` |
| Puerto 3000 ocupado | Otro proceso node | `netstat -ano \| findstr :3000` → taskkill /PID xxxx /F |
| Enums llegan como número | Falta `JsonStringEnumConverter` | Ya corregido en Program.cs |
| Error DateTime Unspecified | Npgsql strict mode | Ya corregido con `EnableLegacyTimestampBehavior` |
| PDF no descarga | Backend no corriendo | Verificar `docker compose ps` en `puma-stack` |
