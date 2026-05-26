## Alta de Paciente

Ir al menú **Gestión Administrativa** y elegir **Índice Pacientes**  
![recupero](img/pacientes/menu_gestion_administrativa.png)   

Luego hacer clic en e botón **Nuevo**.  

Completar los datos del modal y presionar el boton **Iniciar búsqueda**  
!!! note "Nota"
    Todos los campos son requeridos

![recupero](img/pacientes/modal_nuevo_paciente.png)  

Luego de presionar el botón **Iniciar búsqueda**, el sistema verifica si el DNI ingresado ya se encuentra registrado.
En caso afirmativo, se muestra un modal con los datos del paciente correspondiente a ese DNI, con el fin de evitar la carga duplicada de registros.
![recupero](img/pacientes/modal_paciente_existente.png)  

Si el DNI ingresado no se encuentra registrado en el sistema, se abre un nuevo modal para la carga de los datos del paciente. Completar los campos y guardar.
![recupero](img/pacientes/modal_nuevo_paciente2.png)  

Luego de guardar se mostrará una pantalla con los detalles del paciente.
![recupero](img/pacientes/pantalla_paciente.png)  

## Asignar turno inmediato  
Para asignar un turno inmediato a un paciente, ir al menu **Gestión Administrativa** y elegir **Turnos**.  
<img src="../img/pacientes/menu_turnos.png" width="">  

Luego, buscar el paciente  
!!! note "Nota"
    Los pacientes pueden buscarse por Apellido o DNI  
<img src="../img/pacientes/turno_buscar_paciente.png" width="">  

En el modal de resultados, seleccionar el paciente deseado haciendo clic en **Seleccionar**.  
!!! note "Nota"
    Si el paciente no existe, se lo puede crear desde el boton **Nuevo** del modal.  
    Los pasos son los mismos descritos en el apartado [Alta de Paciente](#alta-de-paciente).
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

## Asignar turno programado
Para asignar un turno programado a un paciente, basado en una agenda, ir al menu **Gestión Administrativa** y elegir **Turnos**.
<img src="../img/pacientes/menu_turnos.png" width="">  

Luego, buscar el paciente  
!!! note "Nota"
    Los pacientes pueden buscarse por Apellido o DNI  
<img src="../img/pacientes/turno_buscar_paciente.png" width="">  

En el modal de resultados, seleccionar el paciente deseado haciendo clic en **Seleccionar**.  
!!! note "Nota"
    Si el paciente no existe, se lo puede crear desde el boton **Nuevo** del modal.  
    Los pasos son los mismos descritos en el apartado [Alta de Paciente](#alta-de-paciente).
<img src="../img/pacientes/turnos_seleccionar_paciente.png" width="">  

Luego de seleccionar un paciente se abre una pantalla donde se pueden actualizar los datos del paciente.  
Hacer clic en el botón **Guardar**.
<img src="../img/pacientes/actualizar_datos_paciente.png" width="">  

En la siguiente pantalla, hacer clic en el botón **Hospital** del apartado Solicitar nuevo turno programado. 
<img src="../img/pacientes/solicitar_turno_programado.png" width="">  

Se abrirá un modal con filtros por **Especialidad** (obligatorio), **Profesional**, **Estado**, **Modalidad** y **Fecha**.  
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

## Suspender turno
!!! note "Nota"
    Al suspender un turno, el paciente es notificado por email.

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

---

## Ver Consumos
Para visualizar los consumos cargados en un turno, ir al menu **Gestión Administrativa** y elegir **Turnos**.  
<img src="../img/pacientes/menu_turnos.png" width="">  

Luego, buscar el paciente  
!!! note "Nota"
    Los pacientes pueden buscarse por Apellido o DNI  
<img src="../img/pacientes/turno_buscar_paciente.png" width="">  

En el modal de resultados, seleccionar el paciente deseado haciendo clic en **Seleccionar**.  
<img src="../img/pacientes/turnos_seleccionar_paciente.png" width=""> 

En la siguiente pantalla hacer clic en **Consumos**.  
<img src="../img/pacientes/consumos.png" width="">  

En el modal que se abre se visualizan los consumos asociados al turno del paciente.  
<img src="../img/pacientes/consumos2.png" width="">  

---
## Agregar Consumos
### Agregar prácticas
Para agregar una práctica como consumo de un turno, ir a los consumos del turno de un paciente siguiendo los pasos descritos en [Ver Consumos](#ver-consumos).  
En el modal, hacer clic en el botón **Agregar** del apartado **Prácticas**.  
<img src="../img/pacientes/consumos_agregar_practica.png" width="">  
Luego, completar el modal completando los campos requeridos.

!!! note "Nota"
    El botón **Guardar y continuar** permite guardar la práctica cargada y seguir cargando otras. Es util cuando se desea cargar mas de una práctica.  
<img src="../img/pacientes/agregar_consumo_practica.png" width="">  

### Eliminar prácticas
Para eliminar una práctica de consumo de un turno, ir a los consumos del turno de un paciente siguiendo los pasos descritos en [Ver Consumos](#ver-consumos).  
En el modal, hacer clic en el botón **Eliminar** de la práctica que se desee eliminar en el apartado **Prácticas**.  
<img src="../img/pacientes/consumos_eliminar_practica.png" width="">  
