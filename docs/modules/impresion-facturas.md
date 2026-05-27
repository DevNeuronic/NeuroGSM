## **Requerimiento Funcional: Componente de Impresión de Facturas (A y B)**

### **1\. Objetivo**

Desarrollar un componente de vista previa e impresión que renderice dinámicamente comprobantes Tipo A y Tipo B, asegurando que la disposición de los elementos cumpla con las normativas fiscales y sea legible en papel térmico de 80mm.

### **2\. Lógica de Visualización Condicional (Factura A vs. B)**

El componente debe alternar elementos visuales clave basándose en el atributo tipo\_comprobante:

* **Encabezado Letra:** Mostrar un recuadro central superior con la letra **"A"** (Cod. 001\) o **"B"** (Cod. 006\) según corresponda.  
* **Desglose de IVA:**  
  * **Factura B:** Los precios unitarios y subtotales se muestran **con IVA incluido**. Solo se añade una leyenda informativa al pie sobre el "IVA Contenido".  
  * **Factura A:** Los precios unitarios se muestran **Netos (sin IVA)**. Es obligatorio incluir un cuadro de totales que detalle: Neto Gravado, alícuotas (10.5%, 21%), monto de IVA por alícuota y Total.  
* **Datos del Receptor:**  
  * **Factura B:** Si el monto es menor al tope legal, puede decir "A Consumidor Final".  
  * **Factura A:** Es obligatorio mostrar CUIT, Razón Social y Condición de IVA del cliente.

### **3\. Especificaciones del Layout de Impresión**

#### **A. Sección de Identificación (Header)**

* **Logo:** Alineado a la izquierda o centro.  
* **Bloque Emisor:** Razón Social, CUIT, IIBB, Inicio de Actividades y Domicilio.  
* **Bloque Ticket:** Número de Comprobante, Fecha, Hora, Punto de Venta y Número de Transacción/Cajero.

#### **B. Grilla de Artículos (Body)**

* **Columnas requeridas:** Descripción, Cantidad, Precio Unitario (Neto o Final según tipo), y Subtotal.  
* **Soporte de Texto:** La descripción debe permitir "text-wrap" para nombres largos (ej: "TAB CHOCO LECHE Y ALM 100G").  
* **Líneas de Descuento:** Deben aparecer inmediatamente debajo del artículo afectado con un prefijo "-" o leyenda de beneficio (ej: "REINT. BENEF.").

#### **C. Pie de Comprobante (Footer)**

* **Totales:** Campo resaltado con el "TOTAL" final y desglose de ahorro/descuentos generales.  
* **Información de Pago:** Detalle del medio utilizado (ej: "Visa \- 1 Cuota").  
* **Bloque Fiscal Obligatorio:**  
  * **Código QR:** Centrado y con dimensiones mínimas de 3x3 cm.  
  * **CAE:** Número y Fecha de Vencimiento visibles en la base.  
  * **Leyendas Legales:** "Régimen de Transparencia Fiscal" (Ley 27.743) y datos de Defensa al Consumidor.

### **4\. Requerimientos Técnicos (Front-End) \- Validar con Leandro**

* **Media Queries:** Configurar @media print para ocultar botones de navegación y ajustar márgenes a 0mm para ticketeadoras.  
* **Tipografía:** Utilizar fuentes monoespaciadas o sans-serif de alta legibilidad en tamaños pequeños (8pt a 10pt).  
* **Formato de Datos:** \* Cantidades: Mínimo 3 decimales para pesables.  
  * Moneda: Símbolo "$" siempre presente con 2 decimales.