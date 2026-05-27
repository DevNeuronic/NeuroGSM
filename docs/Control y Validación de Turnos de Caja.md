# **Requerimiento Funcional: Control y Validación de Turnos de Caja**

Este documento presenta las reglas de negocio, criterios de aceptación y notas de análisis técnico-operativo para el módulo de control de turnos de caja en el Shop.

## **📖 Historia de Usuario**

**Como** Administrador del Sistema / Cajero

**Quiero** que el sistema controle estrictamente la apertura, cierre, reapertura y vigencia de los turnos de caja

**Para** garantizar la consistencia del dinero en caja, evitar ventas fuera de turno y permitir correcciones operativas controladas en un entorno auditable.

## **🛑 Reglas de Negocio (BR)**

* **BR-01: Turnos Permitidos** El sistema solo habilitará los turnos **"Turno Mañana"** y **"Turno Tarde"**.  
  *El "Turno Noche" queda eliminado de la selección.* \* **BR-02: Unicidad y Reapertura de Turnos** Solo se permite **una (1) apertura y un (1) cierre** dentro del mismo día calendario. Se permitirá la **reapertura** de un turno previamente cerrado siempre y cuando **no exista un turno posterior activo o ejecutado** en el mismo día calendario.  
* **BR-03: Restricción de Ventas** Para procesar y confirmar cualquier venta en el Shop, se requiere obligatoriamente que exista un turno **abierto y vigente** en el día actual.  
* **BR-04: Bloqueo por Turnos Pendientes** No se permitirá abrir ningún turno nuevo (Mañana o Tarde) si existen turnos de **días anteriores sin cerrar** (estado "Abierto").  
* **BR-05: Preselección y Bloqueo de Turno Mañana** Cuando se realice el alta de un turno de caja en el día calendario actual y no exista ningún turno previo para ese día, el sistema debe fijar por defecto el **"Turno Mañana"**, bloqueando el campo sin posibilidad de modificación por parte del usuario.  
* **BR-06: Preselección y Bloqueo de Turno Tarde** Cuando se realice el alta de un turno de caja en el día calendario actual y ya exista un turno previo (abierto o cerrado) para ese día, el sistema debe fijar por defecto el **"Turno Tarde"**, bloqueando el campo sin posibilidad de modificación por parte del usuario.

## **✅ Criterios de Aceptación**

### **Escenario 1: Selección de turnos disponibles al abrir caja**

* **Dado** que el usuario inicia el proceso de apertura de caja  
* **Cuando** el sistema despliega las opciones de turno  
* **Entonces** solo mostrará "Turno Mañana" y "Turno Tarde"  
* **Y** no debe figurar la opción "Turno Noche".

### **Escenario 2: Intento de duplicar un turno en el mismo día (Turno Mañana)**

* **Dado** que el "Turno Mañana" ya fue abierto y cerrado el día de hoy  
* **Cuando** el usuario intenta realizar una **nueva apertura inicial** del "Turno Mañana" hoy  
* **Entonces** el sistema bloqueará la acción  
* **Y** mostrará el mensaje de error: *"El Turno Mañana ya fue cerrado el día de hoy. Utilice la opción de Reapertura si corresponde."*

### **Escenario 3: Intento de duplicar un turno en el mismo día (Turno Tarde)**

* **Dado** que el "Turno Tarde" ya fue abierto y cerrado el día de hoy  
* **Cuando** el usuario intenta realizar una **nueva apertura inicial** del "Turno Tarde" hoy  
* **Entonces** el sistema bloqueará la acción  
* **Y** mostrará el mensaje de error: *"El Turno Tarde ya fue cerrado el día de hoy. Utilice la opción de Reapertura si corresponde."*

### **Escenario 4: Bloqueo de ventas sin turno activo**

* **Dado** que no hay ningún turno abierto para el día de hoy  
* **Cuando** el cajero intenta confirmar una venta en el Shop  
* **Entonces** el sistema impedirá la transacción  
* **Y** mostrará el mensaje: *"No es posible realizar la operacion: Requiere un turno abierto para el día de hoy."*

### **Escenario 5: Impedimento de apertura por arrastre de turnos viejos**

* **Dado** que existe un turno del día de ayer que quedó en estado "Abierto"  
* **Cuando** el usuario intenta abrir el "Turno Mañana" o "Turno Tarde" hoy  
* **Entonces** el sistema bloqueará la apertura  
* **Y** mostrará el mensaje: *"No es posible abrir un turno. Existen turnos pendientes de cierre de días anteriores."*

### **Escenario 6: Reapertura exitosa de Turno Mañana (Sin turno posterior)**

* **Dado** que el "Turno Mañana" del día de hoy ya fue cerrado  
* **Y** el "Turno Tarde" del día de hoy aún **no** ha sido aperturado  
* **Cuando** el usuario solicita la reapertura del "Turno Mañana"  
* **Entonces** el sistema permitirá la acción cambiando el estado del turno a "Abierto"  
* **Y** registrará el evento en el historial de auditoría.

### **Escenario 7: Bloqueo de reapertura por existencia de turno posterior**

* **Dado** que el "Turno Mañana" del día de hoy fue cerrado  
* **Y** el "Turno Tarde" del día de hoy ya fue aperturado (o ya se cerró)  
* **Cuando** el usuario intenta reaperturar el "Turno Mañana"  
* **Entonces** el sistema bloqueará la acción  
* **Y** mostrará el mensaje de error: *"No es posible reaperturar el Turno Mañana porque ya existe un turno posterior iniciado o procesado."*

### **Escenario 8: Determinación y bloqueo automático del Turno Mañana**

* **Dado** que se va a dar de alta un turno para el día calendario actual  
* **Y** no existe ningún turno previo registrado para el día de hoy  
* **Cuando** el usuario accede a la pantalla de alta de turno  
* **Entonces** el sistema debe fijar el **"Turno Mañana"** por defecto de manera automática  
* **Y** el selector de turno debe estar deshabilitado (bloqueado) imposibilitando cualquier modificación por el usuario.

### **Escenario 9: Determinación y bloqueo automático del Turno Tarde**

* **Dado** que se va a dar de alta un turno para el día calendario actual  
* **Y** ya existe un turno previo (por ejemplo, el "Turno Mañana") registrado para el día de hoy  
* **Cuando** el usuario accede a la pantalla de alta de turno  
* **Entonces** el sistema debe fijar el **"Turno Tarde"** por defecto de manera automática  
* **Y** el selector de turno debe estar deshabilitado (bloqueado) imposibilitando cualquier modificación por el usuario.