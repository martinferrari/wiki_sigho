## Alta empleado y usuario
Diagrama de flujo  
<img src="../img/usuarios_empleados/flujo_empleado_usuario.png" width="900">

--- 

## Alta de Empleado

!!! note "Nota"
    Existen dos tipos de empleados:  
    -   Administrativos  
    -   Profesionales  

Ir al menú **Gestión Departamental** y elegir **Índice Empleados**  
<img src="../img/usuarios_empleados/menu_gestion_administrativa_indice_empleados.png" wfidth="500">

Luego hacer clic en e botón **Nuevo**.  
Completar el modal con los datos del empleado y presionar el botón **Siguiente**.  
<img src="../img/usuarios_empleados/modal_alta_usuario.png" width="500">  


Completar el modal con los datos del empleado y presionar el botón **Guardar**.  
<img src="../img/usuarios_empleados/modal_alta_usuario2.png" width="500">  


### Empleado Profesional
En la siguiente pantalla se muestran 4 pestañas con opciones configurables.  
- **General**, guarda los datos personales y administrativos. Se puede elegir la profesión del empleado.  
- **Datos de contacto** se guarda el número de telefono y domicilio.  
- **Datos laborales** se guardan los datos laborales del empleado.  
- **Profesional** se debe hacer clic en el botón **Habilitar como profesional** y completar los datos del profesional, por ejemplo si el médico puede atender **Atencion inmediata**, **Teleconsulta** y si cumple una función en **Quirófano** .  

=== "General"
    ![usuarios](img/usuarios_empleados/modal_alta_usuario3.png)  
=== "Datos contacto"
    ![usuarios](img/usuarios_empleados/modal_alta_usuario4.png)  
=== "Datos laborales"
    ![usuarios](img/usuarios_empleados/modal_alta_usuario5.png)      
=== "Profesional"
    ![usuarios](img/usuarios_empleados/modal_alta_usuario6.png)      

#### Asignar Especialidades
En la pantalla **Indice Empleados** se listan los empleados. Para filtrar solo los prfesionales, hacer clic en el botón <img src="../img/boton_tres_lineas.png" width="22"> y seleccionar la opción **Solo profesionales**.  
Luego, hacer clic en el botón **Acciones** de un profesional y elegir **Especialidades**.  

<img src="../img/usuarios_empleados/agregar_especialidades.png" width="">  

En el modal que se muestra a continuación, seleccionar la/las especialidad/es del profesional y guardar.

<img src="../img/usuarios_empleados/pantalla_seleccionar_especialidades.png" width="">  

### Empleado Administrativo
!!! note "Nota"
    Los empleados administrativos no deben habilitarse como profesionales. 

En la siguiente pantalla se muestran 4 pestañas con opciones configurables.  
- **General**, guarda los datos personales y administrativos. Se puede elegir la profesión del empleado.  
- **Datos de contacto** se guarda el número de telefono y domicilio.  
- **Datos laborales** se guardan los datos laborales del empleado.  
- **Profesional** no se debe habilitarlo como profesional.

=== "General"
    ![usuarios](img/usuarios_empleados/modal_alta_usuario3.png)  
=== "Datos contacto"
    ![usuarios](img/usuarios_empleados/modal_alta_usuario4.png)  
=== "Datos laborales"
    ![usuarios](img/usuarios_empleados/modal_alta_usuario5.png)      
=== "Profesional"
    ![usuarios](img/usuarios_empleados/modal_alta_no_prfesional.png)   

---

## Alta de Usuario
Una vez que está creado el empleado, el siguiente paso es crear un usuario para el mismo. En la pantalla de Indice Empleados filtrar por el DNI o Nombre del empleado, hacer clic en el boton **Acciones** y elegir **Usuario**.  
![usuarios](img/usuarios_empleados/agregar_usuario.png) 

Completar el modal con los datos del usuario:   
- El nombre de usuario debe ser único.  
- El email debe ser único.  
- Marcar  **Si** en la opción **Habilitado** y guardar.  
![usuarios](img/usuarios_empleados/modal_crear_usuario.png)   

!!! note "Nota"
    Luego de guardar, el sistema envía un email al usuario para que pueda loguearse y establecer su contraseña


--- 
## Asignar Efector y Grupo

!!! warning "Importante"
    Hasta que no se asigne un **Hospital** y un **Grupo** al usuario, el mismo no se podrá loguear en el sistema.  

Ir al menú **Configuración** y elegir **Seguridad/Usuarios de la red**  
<img src="../img/usuarios_empleados/menu_usuarios_red.png" width="400">

La pantalla **Usuarios de la red** tiene los siguientes campos para asignar un efector y un grupo al usuario:  
- **Usuario**: buscar el nombre del empleado.  
- **Hospital**: el hospital o centro de salud al que se va a relacionar.  
- **Grupo**: el tipo de usuario (Administrativo, Médico, etc).

Una vez completados los campos, hacer clic en el botón **Agregar a nuevo hospital**.  
![usuarios](img/usuarios_empleados/asignar_hospital.png)   

Se muestra la siguiente pantalla que tiene 4 pestañas con opciones configurables.
!!! note "Nota"
    Al hacer clic en el boton ![usuarios](img/btn_ayuda.png) se muestra la descripción de cada uno de los items.   
 
=== "Permisos"
    Muestra el listado de los permisos que puede tener el usuario.  
    ![usuarios](img/usuarios_empleados/pantalla_asignar_permisos.png)   
=== "Seguridad de empleado"
    Muestra el listado de las opciones de seguridad.  
    ![usuarios](img/usuarios_empleados/pantalla_seguridad_empleado.png)   
=== "Grupo"
    Muestra los grupos disponibles para asignar al usuario.    
    ![usuarios](img/usuarios_empleados/pantalla_grupo.png)   
=== "Informes permitidos"
    Muestra el listado de los informes para permitir asignar el usuario.  
    ![usuarios](img/usuarios_empleados/pantalla_informes.png)   


--- 

## Crear Agenda
Para crear una agenda a un medico ir al menú **Gestión Administrativa**, hacer clic en el botón de configuración  
<img src="../img/menu_gest_admin_config.png" width="400">    
Y elegir la opción **Agendas Hospital**.  
<img src="../img/usuarios_empleados/menu_agendas_hospital.png" width="400">  

En la pantalla **Agendas Hospital** utilizar los filtros de Especialidad, sub especialidad (si corresponde) y Profesional y presionar el botón **Nueva Agenda**.  
<img src="../img/usuarios_empleados/pantalla_agenda.png" width="">  

En la siguiente pantalla se deben completar los campos para crear la agenda.  
- El campo **Duración** indica cada cuanto tiempo inicia un turno. Por ejemplo, si se coloca 5 el médico tendrá los turnos a las 08:00, 08:05, 08:10, 08:15, etc.  
- El campo **Cupo** siempre es 1.  
- El campo **Tipo de turno** siempre es programado.  
- El campo **Modalidad** seleccionar Presencial.  

!!! warning "Importante"
    No se pueden crear agendas cuya ***Fecha Hasta*** esté pasada con respecto a la fecha actual.

<img src="../img/usuarios_empleados/pantalla_crear_agenda.png" width="">  

!!! note "Nota"
    En este ejemplo se creó una agenda para turnos programados. Si se desea crear una agenda de tipo Prácticas, en el campo **Tipo de turno** se debe seleccionar el valor **Práctica**.

Una vez creada la agenda, se muestra la siguiente pantalla:
<img src="../img/usuarios_empleados/pantalla_agenda_creada.png" width="">  

!!! note "Nota"
    En este ejemplo se definió una agenda para un médico que atiende de lunes a viernes de 08:00 a 12:00hs.  
    Si este médico también atendiera por la tarde, se debería definir una nueva agenda siguiendo los mismos pasos anteriores con los dias y horarios correspondientes.

!!! warning "Importante"
    Si un profesional ya tiene una agenda, el sistema no permite crear otra agenda con los mismos valores de fechas y horas en otros centros de salud.

--- 

## Editar Agenda
Para editar los datos de un dia de una agenda, se debe hacer clic en el dia que se desea editar.
<img src="../img/usuarios_empleados/editar_dia_agenda.png" width="">  

---

## Suspender Agenda   
Para suspender la agenda de un profesional ir al menú **Gestión Administrativa**, hacer clic en el botón de configuración.  
<img src="../img/menu_gest_admin_config.png" width="400">    
Y elegir la opción **Agendas Hospital**.  
<img src="../img/usuarios_empleados/menu_agendas_hospital.png" width="400">  

En la pantalla **Agendas Hospital** utilizar los filtros de Especialidad, sub especialidad (si corresponde) y Profesional para mostrar la agenda del profesional y luego presionar el botón **Nuevo Bloqueo**.  
<img src="../img/usuarios_empleados/nuevo_bloqueo.png" width="">  

Se podrá bloquear (suspender) la agenda:  
- Por rango de fecha.  
- Para todos los dias presionando el botón **Todos** o seleccionando que dia o dias de la semana se quiere bloquear.  
- En que rango de horarios.  
- Por que motivo.  
Luego de completar los campos del modal, hacer clic en el botón **Aceptar** para efectivizar el bloqueo de la agenda.  
<img src="../img/usuarios_empleados/bloquear_agenda.png" width="700">  

A continuación se muestra la pantalla de agenda con los bloqueos existentes.  
<img src="../img/usuarios_empleados/bloqueos.png" width="700">  

!!! note "Nota"
    Si para las fechas bloqueadas existieran turnos agendados, los pacientes serán notificados por correo electrónico de la suspensión de sus respectivos turnos.  
---

## Reasignar Turnos
Si una agenda contaba con turnos pero fue suspendida o bloqueada, dichos turnos podrán ser reasignados.  
Para ello, ir al menú

---


## Extender Agenda
Para extender una agenda, basta con editar la ***Fecha Hasta*** del período de la agenda deseada.   
Para ello, en la pantalla de ***Agendas Hospital*** hacer clic en un dia de la agenda.  
<img src="../img/usuarios_empleados/extender_agenda.png" width="">  
Y en el campo ***Fecha Hasta*** seleccionar la fecha de finalización de esa agenda y guardar.  
<img src="../img/usuarios_empleados/extender_agenda2.png" width="">  

!!! note "Nota"
    Solo se modifica la fecha hasta del dia seleccionado. Para extender todos los dias de la agenda se debe modificar uno a uno los dias o bien crear una nueva agenda.  

---

## Eliminar Agenda
Para eliminar un dia de una agenda, se debe hacer clic en el boton **Eliminar**.  
!!! warning "Importante"
    Un dia de la agenda se puede eliminar siempre y cuando no tenga turnos ya asignados.  

<img src="../img/usuarios_empleados/eliminar_dia_agenda.png" width="">  

---

## Crear Sobreturno
Para crear un sobreturno posicionarse en el dia que se hará el sobreturno y hacer clic en el botón indicado.   
<img src="../img/usuarios_empleados/crear_sobreturno.png" width="">    

Completar los datos del modal, indicando desde que hora se crean los sobreturnos para la fecha seleccionada y que cantidad de sobreturnos tendrá esa fecha. Luego guardar.  
!!! note "Nota"
    Los sobreturnos se crean por fecha, asi que en el modal que se muestra se deberá seleccionar la fecha especifica del/los sobreturno/s.
<img src="../img/usuarios_empleados/modal_sobreturno.png" width="600">    
A continuación, posicionarse en la siguiente pagina de la agenda para visualizar el sobreturno recién creado.
<img src="../img/usuarios_empleados/sobreturno.png" width="">    

A partir de las 09:52hs es asignar turno a paciente