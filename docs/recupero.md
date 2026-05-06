## Configuración de convenios con Obras Sociales

Ir al menú **Gestión Financiera** ![recupero](img/recupero/menu_gestion_financiera.png)  
Ir a **Configuración** y elegir la opción **Convenios Obras Sociales**.  
![recupero](img/recupero/menu_convenios.png)  

### Tipos de Convenios
Los convenios se pueden ser:  
- Globales: para todos los hospitales y todas las obras sociales.  
- Específico para un hospital.  
- Específico para un hospital y una obra social.  
- Específico para un hospital, una obra social y tipo de plan.  

---

## Crear Convenio
En la pantalla de convenios, hacer clic en el botón **Nuevo**.
![recupero](img/recupero/pantalla_convenios.png)  

Completar los campos del formulario y guardar.
Si el campo Hospital se deja en blanco, el convenio se aplicará a todos los Hospitales.  
Si el campo Obra Social se deja en blanco, el convenio se aplicará a todas los Obras Sociales.  
Si el campo Plan se deja en blanco, el convenio se aplicará a todos los Planes.  
![recupero](img/recupero/modal_crear_convenio.png)  

Luego de guardar se abre el modal "Conceptos asociados".   
Inicialmente estará listo para agregar **Medicamentos**, **Prácticas** y **Dia de Internación** desde el botón Agregar.  
![recupero](img/recupero/modal_conceptos_asociados.png)  

--- 
## Agregar Medicamentos por Vademécum
Para agregar todos los medicamentos de un vademécum, hacer clic en el botón **Agregar** elegir la opción **Vademécum**.
![recupero](img/recupero/modal_conceptos_asociados_vademecum.png)  

En el siguiente modal, seleccionar el Vademécum del cual se agregarán todos sus medicamentos al convenio.  
![recupero](img/recupero/modal_agregar_vademecum.png)  

La opción de sincronización define cómo se gestionarán los medicamentos que se incorporen en el sistema a futuro.  

Si se selecciona **"Sí"**, los nuevos medicamentos que se den de alta para el vademécum elegido se incluirán automáticamente en el convenio.  
Si se selecciona **"No"**, dichos medicamentos no serán incorporados al convenio.  

----
## Agregar Medicamentos individuales

Para agregar un medicamento específico de un vademécum, hacer clic en el botón **Agregar** elegir la opción **Medicamentos**.  
![recupero](img/recupero/modal_conceptos_asociados_medicamentes.png)  

En el siguiente modal, seleccionar el Vademécum del cual se quiere agregar un medicamento y luego elegir el medicamento.  
![recupero](img/recupero/modal_agregar_concepto_medicamento.png)  

Primero se debe seleccionar el vademécum y luego el medicamento.  
Se puede agregar   
- Uno o varios medicamentos de un vademécum.  
- Uno o varios medicamentos de varios vademécums.  

Luego de agregar medicamentos y guardar se muestra la siguiente pantalla la cual muestra los medicamentos agregados al convenio.  
Desde aquí se puede seguir editando los medicamentos del convenio, por ejemplo, si se agregaron medicamentos por vademécum se pueden eliminar algunos medicamentos o agregar otros de manera individual.  
![recupero](img/recupero/modal_conceptos_asociados_cargados.png)  

---

## Agregar Prácticas por Nomenclador
En el modal de Conceptos Asociados, hacer clic en el botón **Acciones** y elegir **Nomenclador**.  
![recupero](img/recupero/modal_conceptos_asociados_nomenclador.png)  

En el siguiente modal, seleccionar el **Nomenclador** y los **Capítulos** deseados.  
![recupero](img/recupero/modal_agregar_nomenclador.png)  

La opción de sincronizar tiene el mismo comportamiento que al agregar medicamentos por vademécum, es decir, si luego de agregar el nomenclador al convenio se agregan prácticas al nomenclador, éstas se incorporarán automáticamente.  

---

## Agregar Prácticas Individuales
En el modal de Conceptos Asociados, hacer clic en el botón **Acciones** y elegir **Prácticas**.  
![recupero](img/recupero/modal_conceptos_asociados_practicas.png)  

En el siguiente modal, seleccionar el **Nomenclador**, el **Capítulo** y la **Práctica**.
![recupero](img/recupero/modal_agregar_concepto_practica.png)  

---

## Agregar Dia de Internación
En el modal de Conceptos Asociados, hacer clic en el botón **Acciones** y elegir **Dia de Internación**.  
![recupero](img/recupero/modal_conceptos_asociados_dia.png)   

Seleccionar el **Servicio** y el **Área** para que al momento de realizar una interacción se tome ese convenio.  
![recupero](img/recupero/modal_agregar_concepto_inter.png)   


---

## Configuración de Precios

En el modal **Conceptos Asociados** se muestra el listado de conceptos del convenio.  
Para configurar los precios de los **Medicamentos**, **Prácticas** y **Dia de internación**, hacer clic en **Precios**.
![recupero](img/recupero/modal_conceptos_precios.png)   

Se abre un modal mostrando los precios existentes si es que hubiera.  
Para cargar uno nuevo, hacer clic en el botón **Nuevo**.

![recupero](img/recupero/modal_precio.png)   

Completar el formulario con la fecha en que entra en vigencia el precio y si requiere **autorización**.  
Si no se selecciona un **ámbito**, el precio regirá para todos los ámbitos.  
Se puede indicar un **Copago** que es el precio que debe pagar el paciente.  
Los **Gastos** y **Honorarios** son los que se facturarán a la obra social.
![recupero](img/recupero/modal_agregar_precio.png)   

Luego de guardar, se muestra el detalle del precio recién creado  
![recupero](img/recupero/modal_precio2.png)  