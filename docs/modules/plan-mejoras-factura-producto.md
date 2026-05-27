# Plan: Mejoras en Facturas y Alta de Producto

## 1. Comprobante con formato ARCA en grilla de Facturas/Historial

**Estado actual:** Muestra `FACT 00000001` (tipo + número)
**Esperado:** `B-0001-00000154` (Letra - Punto de Venta - Número)

### Archivos a modificar
- `src/app/(app)/admin/facturas/page.tsx` — grilla admin
- `src/app/(app)/pos/historial/page.tsx` — grilla POS

### Qué se necesita
- La **letra** del comprobante (A, B, C) — verificar si viene en `tipoComprobanteCodigo` o hay que resolverla
- El **punto de venta** (4 dígitos) — verificar si viene en la factura o hay que traerlo
- El **número** (8 dígitos, zero-padded) — ya existe en `factura.numero`

### Formato
```
{letra}-{puntoVenta.padStart(4,'0')}-{numero.padStart(8,'0')}
```

### Pendiente de confirmar
- [ ] ¿De dónde sale la letra? ¿Viene del backend o se infiere del tipo de comprobante?
- [ ] ¿El punto de venta viene como número en la factura? Actualmente `puntoVentaId` es un GUID

---

## 2. Mostrar nombre del cliente en grilla de Facturas/Historial

**Estado actual:** Muestra solo `ID: {clienteId}`
**Esperado:** Mostrar ID + Apellido y Nombre / Razón Social

### Archivos a modificar
- `src/app/(app)/admin/facturas/page.tsx` — grilla admin
- `src/app/(app)/pos/historial/page.tsx` — grilla POS

### Qué se necesita
- Que el endpoint de listado de facturas incluya `clienteNombre` o `clienteRazonSocial` en la respuesta
- Si no viene del backend, hay que pedirlo al equipo de backend

### Pendiente de confirmar
- [ ] ¿El backend ya devuelve el nombre del cliente en el listado de facturas?
- [ ] Si no, ¿hay un endpoint de clientes para resolver el nombre por ID?

---

## 3. Quitar Punto de Venta (GUID) del Resumen General de factura

**Estado actual:** En la solapa "Resumen General" se muestra `puntoVentaId` (un GUID)
**Esperado:** Eliminar ese campo

### Archivo a modificar
- `src/components/facturas/FacturaDetalleView.tsx` — línea ~182-183

### Cambio
Eliminar el bloque que muestra "Punto de Venta" con el valor de `factura.puntoVentaId`.

---

## 4. Preasignar depósito por defecto al crear producto

**Estado actual:** El select de depósito empieza en "No asignar stock"
**Esperado:** Preasignar el depósito marcado como "por defecto"

### Archivo a modificar
- `src/app/(app)/admin/inventory/new/page.tsx` — líneas ~374-393

### Qué se necesita
- Identificar cuál depósito es el "por defecto" — verificar si el backend marca un depósito como default
- Al cargar el formulario, setear `depositoId` con el ID del depósito por defecto

### Implementación
```typescript
// Al cargar depósitos, buscar el default
const depositoDefault = depositos?.find(d => d.esPorDefecto) || depositos?.[0];

// Setear como valor inicial del form
useEffect(() => {
  if (depositoDefault) {
    setValue('depositoId', depositoDefault.id);
  }
}, [depositoDefault]);
```

### Pendiente de confirmar
- [ ] ¿El backend marca un depósito como "por defecto"? ¿Qué campo es?
- [ ] ¿O se usa siempre el primero de la lista?

---

## Estado

| Cambio | Estado | Notas |
|--------|--------|-------|
| Comprobante formato ARCA | Pendiente backend | Falta letra y PV numérico en el DTO |
| Nombre cliente en grilla | Pendiente backend | Falta nombre en listado de facturas |
| Quitar PV GUID | Hecho | Eliminado de FacturaDetalleView.tsx |
| Depósito por defecto | Hecho | Usa useDepositoDefault() en form de alta |
