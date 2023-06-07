# Integrantes:

### Conformación del Grupo para este Sprint:
* CARRAZÁN, María José
* DI BELLA, Maximiliano Dante
* SOLER, Ignacio
* SOLER, Lucía


***

# Sprint 3 
Fecha Inicio = 22/05/2023 -  Fecha de Fin = 04/06/2023 

# Objetivos
## Frontend:
-Incorporar formularios reactivos de Registro y Login para la autenticación y formularios para la manipulación (Alta) de servicios/productos/suscripción, según el caso con sus respectivas validaciones. 
Diseño de los formularios:
- Deberán estar conformados por input types acorde al dato que se va a ingresar (https://developer.mozilla.org/es/docs/Web/HTML/Element/input)
- Deberán informar al usuario mediante mensajes personalizados (Validaciones)
- Deberán respetar los colores semánticos que propone Bootstrap, https://getbootstrap.com/docs/5.0/utilities/borders/ Por ej. 
<span class="border border-success"></span>
<span class="border border-danger"></span>
Conexión con el backend para el registro e inicio de sesión.
Conexión con backend para almacenar los datos de los productos/servicios y detalles de producto/servicios en la DB a través del modelo en Django.
Opcional: Agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado. Ej. para acceder al tablero de control o bien, para acceder al registro de productos/servicios.

## Backend
Definición de la Api Rest y los endpoints necesarios para las funcionalidades de:

Registro de usuarios.
Login de usuarios.
Registro / Alta de al menos 3 productos/servicios/suscripción ( solo desde el rol Administrador, mediante su panel de control).
Tablero de control (Gestión) o Dashboard con módulos planteados en la maquetación del FrontEnd según proyecto: 
El rol ADMIN pueda ver la lista de usuarios registrados y el listado de los productos/servicios/suscripción según corresponda.
El rol USUARIO registrado solo que pueda ver su Dashboard para editar su perfil.
Los datos serán consumidos desde la Base de datos MySQL.
OPCIONAL: Token validación del login con JWT.


## Gestión de Proyecto:
Subir al repo grupal en GitHub, mediante comandos GIT desde el local, pueden crearla en una branch por desarrollador para que cada uno tenga una copia, o directamente crear una branch FEATURE, para actualizar los cambios que no se encuentran aún en condiciones de incorporarse a la branch DEVELOP.

En GitHub, mediante la sección WIKI deben reflejar los avances individuales y de equipo en relación a Scrum (Ceremonias, roles, historias de usuarios, etc). Actualizar IEEE830.

 “FEATURE” son las branchs en las que se trabaja la mayor parte del tiempo. Cuando no se utilizan más se borran.
 “DEVELOP" es la branch donde se mantiene la versión de desarrollo más estable y reciente. La que es candidata para pasar a ser la principal (MAIN).
La branch “MAIN” o “MASTER” es la que suele usarse para mantener las versiones estables (productivas) de nuestros proyectos. Listas para salir a producción. Se supone que en cada cierre de Sprint, queda lo solicitado en esa condición, por lo que:
Para el cierre de cada SPRINT si deberá realizarse un MERGE a la rama MAIN/MASTER como constancia que está completo dicho Sprint para la Review (en producción)***
Estas son algunas CONVENCIONES más usadas para trabajar con branchs en proyectos de desarrollo de software.

*** NOTA: para agilizar la vista del proyecto y simular una presentación de una "Demo" será necesario que el grupo completo realice una presentación del producto (MVP) con las funcionalidades incorporadas hasta el momento del cierre de Sprint.


***

## Integrantes:

### Conformación del Grupo para este Sprint:
* CARRAZÁN, María José
* DI BELLA, Maximiliano Dante
* SOLER, Ignacio
* SOLER, Lucía


***

## Reuniones:

### Reunión 29/05/2023
En en esta reunión nos pusimos al día con las tareas del sprint e hicimos ajustes en cuanto a la repartición de las mismas.
 
![reunion29-5](https://github.com/ignaciojsoler/proyecto_ispc_2023/assets/95719903/a4a925fa-a6bf-40a6-9ec2-89c969b80536)

### Reunión 01/06/2023
En esta reunión aprovechamos para compartir nuestros avances y sacar dudas con respecto a tareas del proyecto. 

![reunion2](https://github.com/ignaciojsoler/proyecto_ispc_2023/assets/95719903/a9f1549c-714f-46d2-9247-8f6043125013)




