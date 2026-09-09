## Alta de Paciente

Ir al menú **Gestión Administrativa** y elegir **Índice Pacientes**  
![recupero](img/pacientes/menu_gestion_administrativa.png)   

Luego hacer clic en e botón **Nuevo**.  

Completar los datos del modal y presionar el botón **Iniciar búsqueda**  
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

---

## Ver medicamentos dispensados
Para visualizar los medicamentos dispensados a los pacientes, ir al menu **Gestión Departamental** y elegir **Dispensación a Pacientes**.
<img src="../img/pacientes/menu_dispensacion.png" width="">  
Luego, filtrar por paciente (puede ser por apellido y nombre o DNI)
<img src="../img/pacientes/dispensa_medicamentos.png" width="">   
Luego, para ver las ultimas entregas, presionar el botón **Ultimas Entregas**. 
<img src="../img/pacientes/ultimas_entregas.png" width="">   
