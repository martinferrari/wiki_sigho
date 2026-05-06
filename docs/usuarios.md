## Alta empleado y usuario
Diagrama de flujo  
<img src="../img/seguridad/flujo_empleado_usuario.png" width="900">

--- 

## Alta de Empleado

!!! note ""
    Existen dos tipos de empleados:  
    -   Administrativos  
    -   Profesionales  

Ir al menú **Gestión Departamental** y elegir **Índice Empleados**  
<img src="../img/seguridad/menu_gestion_administrativa_indice_empleados.png" width="500">

Luego hacer clic en e botón **Nuevo**.  
Completar el modal con los datos del empleado y presionar el botón **Siguiente**.  
<img src="../img/seguridad/modal_alta_usuario.png" width="500">  


Completar el modal con los datos del empleado y presionar el botón **Guardar**.  
<img src="../img/seguridad/modal_alta_usuario2.png" width="500">  


### Empleado Profesional
Dentro de la pestaña **General**, se puede elegir la profesión del empleado.  
En la pestaña **Profesional** hacer clic en el botón **Habilitar como profesional** y completar los datos del profesional.   

=== "General"
    ![usuarios](img/seguridad/modal_alta_usuario3.png)  
=== "Datos contacto"
    ![usuarios](img/seguridad/modal_alta_usuario4.png)  
=== "Datos laborales"
    ![usuarios](img/seguridad/modal_alta_usuario5.png)      
=== "Profesional"
    ![usuarios](img/seguridad/modal_alta_usuario6.png)      

#### Asignar Especialidades
En la pantalla **Indice Empleados** se listan los empleados. Para filtrar solo los prfesionales, hacer clic en el botón <img src="../img/boton_tres_lineas.png" width="22"> y seleccionar la opción **Solo profesionales**.  
Luego, hacer clic en el botón **Acciones** de un profesional y elegir **Especialidades**.  

<img src="../img/seguridad/agregar_especialidades.png" width="">  


09:39


### Empleado Administrativo

---

## Alta de Usuario
Una vez que tenemos un empleado creado le siguiente paso es crear un usuario para el mismo. En la pantalla de Indice Empleados filtrar por el DNI o Nombre del empleado, hacer clic en el boton **Acciones** y elegir **Usuario**.  
![usuarios](img/seguridad/agregar_usuario.png) 

Completar el modal con los datos del usuario, elegir **Si** en la opción **Habilitado** y guardar.  
!!! note ""
    Luego de guardar, el sistema envía un email al usuario para que pueda loguearse y establecer su contraseña
![usuarios](img/seguridad/modal_crear_usuario.png)   


--- 
## Asignar Efector y Permisos
Ir al menú **Configuración** y elegir **Seguridad/Usuarios de la red**  
<img src="../img/seguridad/menu_usuarios_red.png" width="400">


La pantalla Usuarios de la red tiene los siguientes campos:   
- **Usuario**: buscar el nombre del empleado.  
- **Hospital**: el centro de salud al que se va a relacionar.  
- **Grupo**: el tipo de usuario (Administrativo, Médico, etc).

Una vez completados los campos, hacer clic en el botón **Agregar a nuevo hospital**.  
![usuarios](img/seguridad/asignar_hospital.png)   

En la siguiente pantalla se muestran 4 tabs con opciones configurables.
!!! note ""
    Al hacer clic en el boton ![usuarios](img/btn_ayuda.png) se muestra la descripción de cada uno de los items.   
 
=== "Permisos"
    Permite definir los permisos del usuario
    ![usuarios](img/seguridad/pantalla_asignar_permisos.png)   
=== "Seguridad de empleado"
    Permite determinar opciones de seguridad
    ![usuarios](img/seguridad/pantalla_seguridad_empleado.png)   
=== "Grupo"
    Permite establecer el grupo
    ![usuarios](img/seguridad/pantalla_grupo.png)   
=== "Informes permitidos"
    Permite determinar que informes tiene permitidos el usuario
    ![usuarios](img/seguridad/pantalla_informes.png)   

!!! note ""
    Hasta que el usuario no tenga asignado un efector, no se podrá loguear en el sistema.  

09:25