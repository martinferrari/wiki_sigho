# Módulo de Internación

## Agregar Servicio

Ir al menú Configuración y elegir Servicios.  
![menu](img/internacion/int_serv_menu_servicios.png)  
En la pantalla de servicios, hacer clic en botón **Nuevo**.  
![int_pantalla_servicios](img/internacion/int_pantalla_servicios.png)

Completar los datos del modal.  
El campo **Descripción** es obligatorio ya que da nombre al servicio.  
El resto de los campos son opcionales.  
![int_modal_servicio](img/internacion/int_modal_servicio.png)

---
## Crear Áreas
??? note "Nota"
    Las áreas son habitaciones dentro de un servicio.  

Ir al menú **Configuración** y elegir **Áreas**.

![int_modal_area](img/internacion/int_serv_menu_areas.png)  
En la pantalla de áreas, hacer clic en botón **Nuevo**.  
![int_pantalla_servicios](img/internacion/int_pantalla_areas.png)

Completar la descripción y seleccionar el servicio creado anteriormente (Unidad Crítica CF).
![int_modal_servicio](img/internacion/int_modal_crear_area.png)


---

## Crear Relación Servicio/Área/Deposito
Ir a **Gestión Administrativa** y elegir **Configuración**.  
![int_modal_servicio](img/internacion/int_menu_gest_adm.png)   
Dentro de **Internación** ingresar a **Servicio/Área**.  
![int_modal_servicio](img/internacion/int_menu_serv_area.png)  
Luego, buscar el servicio “Unidad critica CF” y el área “Box 2 CF y hacer clic en botón **Nuevo**.   
![int_modal_servicio](img/internacion/int_serv_area.png)  
!!! note "Nota"
    Al hacer esto, se asocia un depósito al servicio.  

Completar los datos del modal.  
El campo **Área de internación** es opcional. Se utiliza para estadísticas.

![int_modal_servicio](img/internacion/int_modal_crear_ser_area.png)  

---

## Configuración de Camas
Para agregar camas al área creada ir al menú **Gestión Administrativa/Configuración/Internación/Camas**  
![int_modal_servicio](img/internacion/int_menu_conf_cama.png)  

En la pantalla de Camas, seleccionar el Servicio y Área creados anteriormente y hacer clic en el botón **Buscar**.
![int_modal_servicio](img/internacion/int_pantalla_camas.png)  

Se mostrarán las camas existentes del Servicio/Área.
![int_modal_servicio](img/internacion/int_pantalla_camas_existentes.png)  

--- 

## Crear cama
En la pantalla de camas, hacer clic en botón **Nuevo**.  
![int_modal_servicio](img/internacion/int_pantalla_crear_cama.png)  

Completar los campos del modal para crear una cama.  
![int_modal_servicio](img/internacion/int_modal_crear_cama.png)  

Es una buena práctica que el nombre de las camas esté numerado (Ejemplo: Cama 01, Cama 02, etc.) ya que luego las camas se muestran ordenadas alfabéticamente.
Los atributos son opcionales y sirven para indicar el tipo de cama.

!!! note "Nota"
    Por el momento no existe en el sistema un ABM de atributos.

En cuanto a los parámetros Activa y Bloquear, sirven para determinar si la cama se mostrará y si se puede asignar un paciente o no.
Si la cama está:  

- **Activa**: entonces se visualiza.  
- **Activa y bloqueada**: se visualiza, pero no se puede asignar un paciente.  
- **No activa**: directamente no se muestra.  

Si se selecciona **Bloquear**, se deberá seleccionar un motivo de bloqueo de cama.

![int_modal_servicio](img/internacion/int_modal_cama.png)  

!!! note "Nota"
    Los motivos de bloqueo de cama se pueden configurar desde su ABM ingresando a Gestión administrativa/Configuración/Internación/Motivo bloqueo camas.
    
---

## Internar paciente  
Para internar un paciente, ir a **Gestión Administrativa/Internación/Admisión**.  
![int_modal_servicio](img/internacion/int_menu_internar.png)  

Completar los filtros con el Servicio y Área deseado y hacer clic en el botón **Buscar**.  
!!! note "Nota"
    Si el servicio no tiene áreas con camas creadas, no se muestra en el formulario de búsqueda.

![int_modal_servicio](img/internacion/int_filtros_internar.png)  

Luego de buscar, se mostrarán las camas del Servicio/Área siempre y cuando estén Activas (las no activas no se muestran, las bloqueadas se muestran, pero no se puede asignar un paciente).  

![int_modal_servicio](img/internacion/int_camas.png)  

Para asignar un paciente a una cama hay dos alternativas.  
1. Desde el botón **+** en el encabezado de la cama.   
2. Desde el botón **Ingresos pendientes** (previa atención del paciente por consultorio y derivación a internación)  

Si se desea internar un paciente haciendo clic en el botón          de la cama, se abre un modal vacío para buscar el paciente.  

![int_modal_servicio](img/internacion/int_buscar_pacientes.png)  

Si se desea internar un paciente haciendo clic en el botón **Ingresos Pendientes** se abre un modal mostrando los pacientes que fueron derivados a internación. 
Para seleccionar un paciente, hacer clic en el botón **Acciones** y elegir la opción **Seleccionar**.  
![int_modal_servicio](img/internacion/int_modal_ingresos_pendientes.png)  

---

## Mover paciente
Para intercambiar pacientes o mover un paciente de una cama a otra, en la pantalla de internación hacer clic en el botón **Detalles** de la cama.  
![int_modal_servicio](img/internacion/int_cama_detalle.png)  

Para intercambiar pacientes ir a la pestaña **Ocupación** y hacer clic en el checkbox **Intercambiar**. A continuación se muestra un combo con el listado de camas ocupadas. Allí se puede seleccionar el paciente con el que se va a intercambiar el paciente actual.  
![int_modal_servicio](img/internacion/int_modal_intercambiar.png)  

Para mover un paciente de una cama a otra, el checkbox **Intercambiar** debe quedar desmarcado y se debe seleccionar una cama del combo **Cama** el cual lista todas las camas libres.

![int_modal_servicio](img/internacion/int_modal_cambiar_cama.png)  

---

## Asociar Familiar al paciente

En la pestaña **Acompañante / Social** se puede agregar un familiar al paciente haciendo clic en **Nuevo Familiar**.  
![int_modal_servicio](img/internacion/int_modal_familiar.png)  

Completar el modal con los datos del familiar.  
![int_modal_servicio](img/internacion/int_modal_familiar2.png)  

---

## Alta Médica
Para dar el alta médica ir a Gestión Médica/Escritorio Médico/Atención Internados.  
![int_modal_servicio](img/internacion/int_menu_alta.png)  

Filtrar por **Servicio** y **Área** para ver los pacientes y luego clic en botón **Atender** del paciente que se desea dar el alta.  
![int_modal_servicio](img/internacion/int_atencion_internados.png)  

En la pantalla de Atención Internados.  
![int_modal_servicio](img/internacion/int_atender.png)  

Hacer clic en el botón ![int_modal_servicio](img/internacion/boton_acciones.png) y luego clic en el botón ![int_modal_servicio](img/internacion/boton_alta_medica.png)  

Completar el diagnóstico en el modal.  
![int_modal_servicio](img/internacion/int_modal_crear_diagnostico.png)  

!!! note "Nota"
    El diagnóstico es obligatorio para el alta.

Seleccionar el motivo y guardar.  
![int_modal_servicio](img/internacion/int_modal_alta_medica.png)  

Luego, en la siguiente pantalla hacer clic en el botón **Acciones / Epicrisis**.  
![int_modal_servicio](img/internacion/int_pantalla_boton_epicrisis.png)  

Todos los ítems que estén en el listado "Incluidos en el Informe", se mostrarán en el informe de Epicrisis.  
![int_modal_servicio](img/internacion/int_modal_epicrisis.png)  

Si se desea quitar un ítem, seleccionarlo y presionar el botón ![int_modal_servicio](img/internacion/boton_flechas_derecha.png) para que pase al listad de "No incluidos en el informe".
A continuación presionar el botón **Generar Informe de Epicrisis**.

A continuación se muestra una previsualización del informe.
![int_modal_servicio](img/internacion/int_modal_informe_epi.png)  

Para finalizar, presionar el botón **Guardar Informe de Epicrisis**.

---

## Alta Administrativa
Ir a Gestión Administrativa/Internación/Egresos  
![int_modal_servicio](img/internacion/int_menu_egresos.png)  

En esta pantalla se muestran los pacientes con Alta Médica.  
![int_modal_servicio](img/internacion/int_pantalla_egresos.png)  

Hacer clic en el botón **Acciones** del paciente que se desea dar de alta y seleccionar **Alta administrativa**.

Seleccionar fecha y hora y luego guardar.  
![int_modal_servicio](img/internacion/int_modal_alta_admin.png)  

!!! note "Nota"
    La fecha y hora de alta de ocupación siempre deberá ser mayor a la del alta médica.

