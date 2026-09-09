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
<img src="../img/usuarios_empleados/menu_gestion_administrativa_indice_empleados.png" width="500">

Luego hacer clic en e botón **Nuevo**.  
Completar la pantalla con los datos del empleado y presionar el botón **Siguiente**.  
<img src="../img/usuarios_empleados/modal_alta_usuario.png" width="500">  


Completar la pantalla con los datos del empleado y presionar el botón **Guardar**.  
<img src="../img/usuarios_empleados/modal_alta_usuario2.png" width="500">  

---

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

---

#### Asignar Especialidades
En la pantalla **Indice Empleados** se listan los empleados. Para filtrar solo los prfesionales, hacer clic en el botón <img src="../img/boton_tres_lineas.png" width="22"> y seleccionar la opción **Solo profesionales**.  
Luego, hacer clic en el botón **Acciones** de un profesional y elegir **Especialidades**.  

<img src="../img/usuarios_empleados/agregar_especialidades.png" width="">  

En la pantalla que se muestra a continuación, seleccionar la/las especialidad/es del profesional y guardar.

<img src="../img/usuarios_empleados/pantalla_seleccionar_especialidades.png" width="">  

---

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

## Editar Empleado
Para editar los datos de un empleado, ir al menú **Gestión Departamental** y elegir **Índice Empleados**  
<img src="../img/usuarios_empleados/menu_gestion_administrativa_indice_empleados.png" width="500">  

Se mostrará el listado de empleados existentes en el sistema, hacer clic en el botón de acciones del empleado a editar y seleccionar **Editar**.  
<img src="../img/usuarios_empleados/editar_empleado.png" width="500">  

---

## Alta de Usuario
Una vez que está creado el empleado, el siguiente paso es crear un usuario para el mismo. En la pantalla de Indice Empleados filtrar por el DNI o Nombre del empleado, hacer clic en el boton **Acciones** y elegir **Usuario**.  
![usuarios](img/usuarios_empleados/agregar_usuario.png) 

Completar la pantalla con los datos del usuario:   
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