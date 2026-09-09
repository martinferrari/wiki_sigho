# Turnos

## Agendas
Tipos de agendas  
<img src="../img/turnos/tipos_de_agendas.png" width="400">  

--- 
### Crear

!!! warning "Importante"
    Para crear una agenda a un médico el primer paso es que el médico tenga especialidades asociadas.
    Ver como <a href="../usuarios#asignar-especialidades" target="_blank">Asociar Especialidad a un médico</a>.  

ir al menú **Gestión Administrativa**, hacer clic en el botón de configuración.  
<img src="../img/menu_gest_admin_config.png" width="400">    
Y elegir la opción **Agendas Hospital**.  
<img src="../img/usuarios_empleados/menu_agendas_hospital.png" width="400">  

En la pantalla **Agendas Hospital** utilizar los filtros de Especialidad, sub especialidad (si corresponde) y Profesional y presionar el botón **Nueva Agenda**.  
<img src="../img/usuarios_empleados/pantalla_agenda.png" width="">  

En la siguiente pantalla se deben completar los campos para crear la agenda.  
- El campo **Duración** indica cada cuanto tiempo inicia un turno. Por ejemplo, si se coloca 5 el médico tendrá los turnos a las 08:00, 08:05, 08:10, 08:15, etc.  
- El campo **Cupo** siempre es 1.  
- El campo **Tipo de turno** (programado o práctica).  
- El campo **Modalidad** seleccionar Presencial.  


!!! warning "Turnos de tipo Prácticas"
    Para crear agendas con tipo de turno Prácticas, se debe asociar primero la practica a la especialidad.
    Ver como [Asociar Práctica a una Especialidad](../configuracion#asociar-practica-a-especialidad).  


!!! note "Nota"
    No se pueden crear agendas cuya ***Fecha Hasta*** sean fechas pasadas con respecto a la fecha actual.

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
### Editar
!!! note "Nota"
    Las agendas se editan dia por dia

Para editar una agenda, se debe hacer clic en el dia que se desea editar.
<img src="../img/turnos/editar_agenda.png" width="">  

Se mostrará la siguiente pantalla para modificar los datos deseados. Luego de editar los datos, guardar para confirmar los cambios.
<img src="../img/turnos/editar_dia_agenda.png" width="">  

--- 
### Suspender / Bloquear
Para suspender o bloquear la agenda de un profesional ir al menú **Gestión Administrativa**, hacer clic en el botón de configuración.  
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
    Si para las fechas bloqueadas existieran turnos agendados, los mismos serán suspendidos y los pacientes serán notificados por correo electrónico de la suspensión de sus respectivos turnos.

---
### Eliminar bloqueo de agenda { data-toc-label="Eliminar bloqueo" }
Para eliminar un bloqueo de agenda, en el apartado **Bloqueos** se debe hacer clic en el cesto de basura del dia bloqueado.   
<img src="../img/turnos/eliminar_bloqueo.png" width="">  
Y luego en el modal que se muestra, hacer clic en el botó **Eliminar**.
<img src="../img/turnos/eliminar_bloqueo2.png" width="">   

---
### Extender
Para extender una agenda, basta con editar la **Fecha Hasta** del período de la agenda deseada.   
Para ello, en la pantalla de **Agendas Hospital** hacer clic en un dia de la agenda.  
<img src="../img/usuarios_empleados/extender_agenda.png" width="">  
Y en el campo ***Fecha Hasta*** seleccionar la fecha de finalización de esa agenda y guardar.  
<img src="../img/usuarios_empleados/extender_agenda2.png" width="">  

!!! note "Nota"
    Solo se modifica la fecha hasta del dia seleccionado. Para extender todos los dias de la agenda se debe modificar uno a uno los dias o bien crear una nueva agenda.  

---
### Eliminar
Para eliminar un dia de una agenda, se debe hacer clic en el boton **Eliminar**.  
!!! warning "Importante"
    Un dia de la agenda se puede eliminar siempre y cuando no tenga turnos ya asignados.  

<img src="../img/usuarios_empleados/eliminar_dia_agenda.png" width="">  

---

## Crear Sobreturno
Para crear un sobreturno, primero abrir la agenda de un profesional, posicionarse en el dia que se hará el sobreturno y hacer clic en el botón indicado (ícono calendario).   
<img src="../img/usuarios_empleados/crear_sobreturno.png" width="">    

Completar los datos del modal, indicando desde que hora se crean los sobreturnos para la fecha seleccionada y que cantidad de sobreturnos tendrá esa fecha. Luego guardar.  
!!! note "Nota"
    Los sobreturnos se crean por fecha, asi que en el modal que se muestra se deberá seleccionar la fecha especifica del/los sobreturno/s.
<img src="../img/usuarios_empleados/modal_sobreturno.png" width="600">    
A continuación, posicionarse en la siguiente pagina de la agenda para visualizar el sobreturno recién creado.
<img src="../img/usuarios_empleados/sobreturno.png" width="">    

--- 

## Eliminar Sobreturno
Para eliminar un sobreturno, primero abrir la agenda de un profesional, identificar el sobreturno el cual se especifica en la columna **Tipo de turno** y hacer clic en el botón indicado (ícono cesto de basura).  
<img src="../img/turnos/eliminar_sobreturno.png" width="">    
---

## Asignar Turno Inmediato { data-toc-label="Turno Inmediato" }

Para asignar un turno inmediato a un paciente, ir al menu **Gestión Administrativa** y elegir **Turnos**.  
<img src="../img/pacientes/menu_turnos.png" width="">  

Luego, buscar el paciente  
!!! note "Nota"
    Los pacientes pueden buscarse por Apellido o DNI  
<img src="../img/pacientes/turno_buscar_paciente.png" width="">  

En el modal de resultados, seleccionar el paciente deseado haciendo clic en **Seleccionar**.  
!!! note "Nota"
    Si el paciente no existe, se lo puede crear desde el boton **Nuevo** del modal.  
    Los pasos son los mismos descritos en el apartado
    <a href="../pacientes/#alta-de-paciente" target="_blank">
      Alta de Paciente
    </a>


<img src="../img/pacientes/turnos_seleccionar_paciente.png" width="">  

Luego de seleccionar un paciente se abre una pantalla donde se pueden actualizar los datos del paciente.  
Hacer clic en el botón **Guardar**.
<img src="../img/pacientes/actualizar_datos_paciente.png" width="">  

En la siguiente pantalla, hacer clic en el botón **Ambulatorio** del apartado Solicitar nuevo turno inmediato. 
<img src="../img/pacientes/turno_inmediato.png" width="">  

En la siguiente pantalla seleccionar:  
- Especialidad.  
- Profesional.  
- Obra Social.  
Confirmar.
<img src="../img/pacientes/turno_inmediato2.png" width="">  

En el siguiente modal, completar los datos de email y celular del paciente y luego hacer clic en el botón **Crear turno inmediato**.  
!!! note "Nota"
    Los campos **email** y **Tel. celular** no son requeridos, pero es importante cargarlos para que el paciente reciba la información del turno y el resumen de atención.
<img src="../img/pacientes/turno_inmediato3.png" width="600">  

A continuación se mostrará el detalle de la pantalla con la información del turno recientemente creado en el apartado **Turnos del dia**.  
<img src="../img/pacientes/turno_inmediato4.png" width="">  

---

## Eliminar Turno Inmediato { data-toc-label="Eliminar Turno Inmediato" }
Dado que los turnos inmediatos se otorgan al paciente que acude al centro de salud en el momento en que desea ser atendido, estos turnos inician con el estado "Admisionado". Debido a esto el sistema no permite suspender el turno, en cambio, si se puede eliminar.  

Esto es util en casos en que el paciente se retira del centro de salud antes de ser atendido.   
Para eliminar un turno inmediato, ingresar a **Gestión Administrativa** y elegir **Turnos**.  
<img src="../img/pacientes/menu_turnos.png" width="">  

Filtrar por especialidad y profesional y luego hacer clic en el botón de acciones y seleccionar **Estado**.  
<img src="../img/turnos/eliminar_turno_inmediato.png" width="">  

---

## Turno Programado
### Asignar
Para asignar un turno programado a un paciente, basado en una agenda, ir al menu **Gestión Administrativa** y elegir **Turnos**.  
<img src="../img/pacientes/menu_turnos.png" width="">  

Luego, buscar el paciente  
!!! note "Nota"
    Los pacientes pueden buscarse por Apellido o DNI  
<img src="../img/pacientes/turno_buscar_paciente.png" width="">  

En el modal de resultados, seleccionar el paciente deseado haciendo clic en **Seleccionar**.  
!!! note "Nota"
    Si el paciente no existe, se lo puede crear desde el boton **Nuevo** del modal.  
    Los pasos son los mismos descritos en el apartado [Alta de Paciente](pacientes.md/#alta-de-paciente).
<img src="../img/pacientes/turnos_seleccionar_paciente.png" width="">  

Luego de seleccionar un paciente se abre una pantalla donde se pueden actualizar los datos del paciente.  
Hacer clic en el botón **Guardar**.
<img src="../img/pacientes/actualizar_datos_paciente.png" width="">  

En la siguiente pantalla, hacer clic en el botón **Hospital** del apartado Solicitar nuevo turno programado. 
<img src="../img/pacientes/solicitar_turno_programado.png" width="">  

Se mostrará una pantalla **Especialidad** (obligatorio), **Profesional**, **Estado**, **Modalidad** y **Fecha**.  
Luego de completar los filtros hacer clic en el botón **Buscar**.  
Si no se filtra por un profesional específico, se mostrarán los profesionales que disponen de turnos para la fecha seleccionada con sus respectivos horarios.  
<img src="../img/pacientes/modal_seleccionar_turno.png" width="">  

Para seleccionar un turno, hacer clic en alguno de los horarios disponibles y luego clic en el botón **Confirmar turnos**.  
<img src="../img/pacientes/seleccionar_turno.png" width="">  

Se muestra la siguiente pantalla para confirmar el turno, completar los datos de contacto y hacer clic en el botón **Aceptar**.  
<img src="../img/pacientes/confirmar_turno.png" width="">  

A continuación se muestra la información del turno agendado.
<img src="../img/pacientes/turno_guardado.png" width="">  


---
### Asignar turno bloqueado
Para poder eliminar el bloqueo de un turno y que éste pueda ser asignado a un paciente, se deben repetir los pasos para asignar un turno programado a un paciente, pero se debe habilitar la opción **Bloqueados** del apartado **Estado** en la pantalla de asignación de turnos.  
<img src="../img/turnos/bloqueados.png" width="">    

Al habilitar esta opción, se mostrarán, además de los turnos disponibles, los turnos que se encuentren bloqueados. Los mismos se muestran en color rojo.  
<img src="../img/turnos/bloqueados2.png" width="">    

Para asignar un turno bloqueado, primero se deberá desbloquearlo, haciendo clic en el turno deseado.
<img src="../img/turnos/bloqueados3.png" width="">    

Desbloquearlo presionando el botón **Desbloquear**.  
<img src="../img/turnos/bloqueados4.png" width="">    

Y una vez desbloqueado, el slot del turno pasará a estar disponible para ser asignado como se vió anteriormente.
<img src="../img/turnos/bloqueados5.png" width="">  

---

## Suspender turno
Para suspender un turno a un paciente, ir al menu **Gestión Administrativa** y elegir **Turnos**.  
<img src="../img/pacientes/menu_turnos.png" width="">  

Luego, buscar el paciente y seleccionarlo.  
<img src="../img/pacientes/buscar_paciente.png" width="">  

En la pantalla de turnos del paciente, hacer clic en **Suspender** dentro del apartado **Turnos Agendados**.    
<img src="../img/pacientes/suspender_turno.png" width="">  
Y luego hacer clic en **Aceptar**.    
<img src="../img/pacientes/suspender_turno2.png" width="">  
A continuación se mostrará el turno suspendido del paciente.  
<img src="../img/pacientes/turno_suspendido.png" width="">  

!!! note "Nota"
    Al suspender un turno, el paciente es notificado por email.
---

## Reasignar Turno Programado { data-toc-label="Reasignar Turno" }
Un turno puede quedar suspendido si:  
- Una agenda contaba con turnos pero fue suspendida o bloqueada.  
- Un turno fue suspendido manualmente por personal administrativo.

En esos casos, los  turnos deberán ser reasignados. Para ello, ir al menú **Gestión Administrativa** y elegir **Lista de Espera**.  
<img src="../img/turnos/menu_lista_espera.png" width="">   

A continuación seleccionar la opción **Turnos fuera de agenda**.  
<img src="../img/turnos/turnos_fuera_agenda.png" width="">   
Esta pantalla muestra todos los pacientes cuyos turnos se encuentran fuera de agenda y deben ser reasignados.  
Para asignar un turno, hacer clic en el botón **Acciones** del paciente deseado y elegir la opción **Asignar turno**.  
<img src="../img/turnos/asignar_turno.png" width="">   

Se mostrará una pantalla con filtros por **Especialidad** (obligatorio), **Profesional**, **Estado**, **Modalidad** y **Fecha**.  
Luego de completar los filtros hacer clic en el botón **Buscar**.  
Si no se filtra por un profesional específico, se mostrarán los profesionales que disponen de turnos para la fecha seleccionada con sus respectivos horarios.  
<img src="../img/pacientes/modal_seleccionar_turno.png" width="">  

Para seleccionar un turno, hacer clic en alguno de los horarios disponibles y luego clic en el botón **Confirmar turnos**.  
<img src="../img/pacientes/seleccionar_turno.png" width="">  

Se muestra la siguiente pantalla para confirmar el turno, completar los datos de contacto y hacer clic en el botón **Aceptar**.  
<img src="../img/pacientes/confirmar_turno.png" width="">  

A continuación se muestra la información del turno agendado.
<img src="../img/pacientes/turno_guardado.png" width="">  

--- 


## Diagnostico por Imagenes { data-toc-label="Diagnóstico por Imágenes" }
Para realizar estudios de Diagnóstico por Imágenes, ir al menú **Gestión Administrativa** y elegir **Diagnóstico por Imágenes/Gestión de turnos**
<img src="../img/turnos/menu_diag_imag.png" width="">   
En la siguiente pantalla, hacer clic en el botón **Diag. por Imagenes**.  
<img src="../img/turnos/turno_diag_imag.png" width="">   
Seleccionar la especialidad **Diagnóstico Por Imágenes** y el profesional que realizará la atención y luego clic en el botón **Confirmar**.  
<img src="../img/turnos/turno_diag_imagen.png" width="">   
Luego de confirmar el turno, se muestra el portal del paciente. Allí se deben cargar consumos que corresponden a las prácticas de diagnóstico por imagenes. Para ello, hacer clic en **Consumos**.    
<img src="../img/turnos/diag_imag_consumo.png" width="">   
En el modal que se muestra, dentro del apartado de **Prácticas**, hacer clic en el botón **Agregar**.   
<img src="../img/turnos/diag_imag_practicas.png" width="">   
Luego, completar el modal con los siguientes datos:  
-- Nomenclador: Diagnóstico por Imágenes.  
-- Capítulo: el que corresponda (radiografía, tomografía, etc.).  
-- Práctica: la que corresponda.  
-- Cantidad: 1.
-- Duarción: el tiempo estimado del estudio.

!!! warning "Importante"
    El botón **Aplicado** debe estar activado.

!!! note "Nota"
    Si se desea realizar mas de una práctica se debe presionar el botón **Guardar y continuar**.

<img src="../img/turnos/diag_imag_agregar_practica.png" width="">   

Una vez que esten cargadas todas las prácticas, presionar el botón **Enviar a Servicio de Imágenes**.
!!! warning "Importante"
    Por cada turno se realiza un solo envío a Servicio de Imágenes. Entonces, antes de hacer el envío, asegurarse de que todas las prácticas estén cargadas.

<img src="../img/turnos/diag_imag_guardar.png" width="">   
