# Estructuración de actividades y fragments
Los componentes de la aplicación se estructurarán de la forma mostrada en el siguiente diagrama:

![Diagrama estructura](https://github.com/adrianmcastelo/PetMate/assets/72299953/4c4bbc3b-dcda-4b50-b44a-a81a5aa154c3)

## Actividades
La aplicación cuenta con las siguientes actividades
* **StartApp**
Esta será la actividad de inicio de la aplicación, permitirá al usuario registrarse o acceder usando su cuenta. Una vez el usuario pulse el botón de registro accederá a la actividad de RegisterUser. Si el usuario pulsa el botón de acceder, dará paso a la actividad de Login.

* **Login**
Esta actividad permitirá acceder a la aplicación usando una cuenta ya existente. Cuenta con dos campos de entrada de texto, uno para el nombre de usuario y otro para la contraseña, una vez introducidos estos, podrá acceder a la actividad de MainApp pulsando el botón de acceso.

* **RegisterUser**
La actividad de RegisterUser permitirá a los usuarios indicar su nombre de usuario y contraseña con los que se quieren registrar. Una vez introducidos estos datos, pulsando el botón se creará su cuenta y accederán a la actividad MainApp.
En el caso de querer registrar una protectora se deberá marcar esta opción, lo que nos llevará a la actividad de RegistrarProtectora.

* **RegsterProtectora**
Actividad que cuenta con varios campos de texto para introducir los distintos datos de una protectora. También cuenta con un campo para capturar una fotografía o seleccionarla de la galería. Para seleccionar la ubicación de la protectora se lanzará la actividad RegisterProtectoraMap.

* **RegisterProtectoraMap**
Actividad que muestra un mapa y nos permite seleccionar las coordenadas de la protectora a registrar seleccionando un punto de este mapa.

* **MainApp**
Actividad base de la aplicación. Crea el menú inferior y le asigna a cada botón de este un fragment que se mostrará al pulsar el botón correspondiente.

* **ProtectoraDetail**
Esta actividad será la encargada de llamar al fragment ProtectoraDetailFragment para mostrar los datos de la protectora en detalle.

* **DetailActivity**
Esta actividad comenzará una vez se haga click en un animal de la lista, mostrará toda la información de ese animal; imagen, nombre, estado, edad, etc. Además, contará con un botón que permitirá añadir o quitar un animal a favoritos en caso de ser un usuario. Las protectoras también podrán visitar esta actividad pero este botón servirá para cambiar el estado del animal.

* **CreateAnimalActivity**
Sólo las protectoras podrán acceder a esta actividad para registrar a un nuevo animal. Contará con varios campos de texto, uno para seleccionar una imagen de la galería o capturar una nueva, un campo de seleccion de fecha y varios chips seleccionables, también permitirá a la protectora subir un tweet avisando de la inclusión de este animal.

## Fragments

* **ProtectoraDetailFragment**
Fragment que mostrará toda la información de una protectora; su imagen, nombre, ubicación, descripción y demás datos.

* **AnimalsFragment**
Fragment que contendrá el listado de animales. Mostrará información básica de los animales y permitirá acceder a la actividad de DetailActivity para ver el detalle de un animal. También contará con dos botones, uno de filtrado que desplegará el fragment FilterDialog y otro para añadir animales que desplegará la actividad CreateAnimalActivity. Este último solo se mostrará si se accede como protectora.

* **FilterDialog**
Fragment que contiene el dialogo que se mostrará al pulsar el botón de filtrado en el fragment AnimalsFragment, permitirá marcar los criterios deseados por el usuario y realizar la nueva petición.

* **MapFragment**
Fragment que contiene un mapa, en este se mostrarán indicadores que señalarán la ubicación de las distintas protectoras registradas. Al clickar en una de estas protectoras se accederá a la actividad de ProtectoraDetail.

* **FavsFragment**
Fragment que contiene una lista de los animales favoritos del usuario con la información básica de estos, al clickar un animal se accederá a la actividad DetailActivity.
