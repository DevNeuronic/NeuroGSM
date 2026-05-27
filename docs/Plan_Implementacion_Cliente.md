# Plan de Implementación — Puma POS
**Propuesta para el cliente · Mayo 2026**

---

## ¿Qué es lo que vamos a instalar?

Puma POS es un sistema de punto de venta que funciona **dentro de su local**, sin depender de internet. Toda la operación —apertura de caja, ventas, cierre de turno— corre en un servidor propio instalado en el negocio, al que acceden los cajeros desde cualquier computadora de la red interna.

Esto significa que **si se cae internet, el sistema sigue funcionando** sin interrupciones.

---

## Cómo funciona el día a día

Cuando un cajero registra una venta:

1. La operación se procesa en el servidor del local (milisegundos).
2. La venta queda guardada de forma permanente en el disco del servidor.
3. El cajero recibe confirmación inmediata.

Todos los datos viven en el servidor del cliente. **Nadie externo tiene acceso a esa información.**

---

## Resguardo de la información (backups)

> **Nota:** El equipo de infraestructura del cliente es quien mejor conoce sus necesidades y políticas de resguardo. La estrategia final queda a criterio de dicho equipo.

---

## Plan de implementación

### Fase 1 — Preparación interna
**Equipo de desarrollo**

Ajustes finales del sistema para conectarlo correctamente con la base de datos del cliente. Incluye pruebas de integración antes de pasar al servidor real.

---

### Fase 2 — Equipamiento necesario
**A cargo del cliente**

| Elemento | Descripción | Costo estimado |
|---|---|---|
| Servidor on-site | Computadora dedicada para alojar el sistema | A cotizar |

#### Especificaciones recomendadas para el servidor on-site

Para garantizar un funcionamiento fluido del sistema y los contenedores Docker que lo alojan, recomendamos un equipo con las siguientes características mínimas:

| Componente | Mínimo recomendado | Notas |
|---|---|---|
| Procesador | Intel Core i5 (10ª gen o superior) o AMD Ryzen 5 5000 | Debe soportar virtualización (VT-x / AMD-V) |
| Memoria RAM | 8 GB | 16 GB si se planea correr múltiples contenedores o crecer en el futuro |
| Almacenamiento | SSD de 256 GB | SSD es obligatorio; disco mecánico no es adecuado para base de datos |
| Red | Puerto Ethernet (cable de red) | No se recomienda WiFi para el servidor |
| Sistema operativo | Linux (Ubuntu 22.04 LTS o superior) | |

Un equipo tipo **mini-PC** (Intel NUC, Beelink, GEEKOM o similares) con estas características cumple perfectamente la función, es compacto, silencioso y de bajo consumo eléctrico. Su precio en el mercado ronda los **$250–450 USD** dependiendo del modelo.

---

### Fase 3 — Instalación del servidor
**Medio día · Equipo técnico (presencial o remoto)**

- Configuración del sistema operativo y medidas de seguridad básicas
- Instalación del sistema Puma POS
- Configuración de la conexión segura para los cajeros
- Primera prueba de venta completa

> **Instalación remota disponible:** si el equipo técnico no puede asistir en persona, la instalación puede realizarse de forma remota mediante herramientas de acceso a distancia (Parsec o RustDesk). Solo se requiere que el servidor esté encendido y conectado a internet al momento de la sesión.

---

## Requerimientos de infraestructura para el equipo de desarrollo

Para poder desarrollar, mantener y dar soporte al sistema, el equipo de desarrollo necesita que el cliente provea acceso a los siguientes ambientes. Cada uno corre la aplicación dentro de **contenedores Docker**, lo que garantiza que el sistema se comporte de forma idéntica en todos los entornos y simplifica los despliegues y actualizaciones.

---

### Ambiente de desarrollo

Es el entorno donde el equipo construye y prueba nuevas funcionalidades en el día a día. Corre localmente en los equipos de los desarrolladores y no requiere infraestructura del cliente. Se incluye aquí para dar visibilidad completa del flujo.

---

### Ambiente de staging

Primera instancia compartida fuera del equipo de desarrollo. Se utiliza para integrar los cambios de todos los desarrolladores y detectar conflictos o errores antes de avanzar. Es el primer entorno que requiere servidores del cliente.

---

### Ambiente de pre-producción

Réplica fiel del entorno productivo, utilizada para la validación final de cada cambio antes de que llegue a los usuarios reales. Aquí es donde el cliente puede ver y aprobar novedades con total seguridad, ya que cualquier problema detectado en este punto no afecta la operación.

Este ambiente debería contar con una copia reciente de los datos de producción para que las pruebas sean lo más realistas posible.

---

### Ambiente de producción

El entorno en vivo, donde corre la aplicación real con los datos del negocio. El equipo de desarrollo accede a este ambiente exclusivamente para realizar actualizaciones, diagnosticar incidentes y verificar que los backups del servidor PumaShop se estén realizando correctamente.

---

### Acceso VPN

Para conectarse de forma segura a los ambientes de staging, pre-producción y producción, el equipo de desarrollo necesita acceso VPN provisto por el cliente. Esto aplica tanto para soporte como para los deployments y actualizaciones del sistema.

> La configuración de la VPN y la provisión de credenciales queda a cargo del equipo de infraestructura del cliente.

---

*Documento preparado por el equipo de desarrollo · Mayo 2026*
