## Tipo de tareas en segundo plano
Todas las funcionalidades que requieren tareas en segundo plano dentro de la aplicación son peticiones HTTP al backend de PetMate. Las actividades y fragments que realizan algún tipo de petición son las siguientes:
1. RegisterUser: En esta actividad se realiza el registro de los usuarios normales. Para ello se realiza un POST enviando un JSON con el usuario y contraseña.
2. RegisterUserProtectora: En esta actividad se realiza el registro de los usuarios de tipo protectora. Para ello se realiza un POST enviando un JSON con el usuario y contraseña junto al resto de campos del formulario(correo, dirección, latitud, etc).
3. Login: En esta actividad se realiza el log in de los usuarios, tanto de los normales como de las protectoras. Para ello se envía un GET indicando en el body usuario y contraseña y se obtiene el token con el cual se realizaran el resto de peticiones. Junto a esta, se realiza una segunda petición en el que se devuelve el id del usuario y un flag en caso de que este sea protectora.
4. CreateAnimalActivity: En esta actividad se realiza el registro de un nuevo animal. Para ello se realiza un petición POST pasando en el body un JSON con toda su información.
5. AnimalsFragment: En este fragment se realiza una búsqueda de los animales según los inputs introducidos. Para ello, se envía un GET pasando como query params los campos de búsqueda.
6. DetailActivity: En esta actividad se muestra el detalle de un animal. Dentro de ella, se realizan multiples peticiones dependiendo de la interacción del usuario con la interfaz, por ejemplo, se realiza el marcado como favorito o el marcado como adoptado en caso de los usuarios protectoras.
7. FavsFragment: En este fragment se muestra los animales marcados como favoritos para el usuario. Para ello, se envía un GET indicando el id del usuario.
8. MapFragment: Dentro de este fragment se muestra las protectoras registradas en un mapa haciendo uso del SupportMapFragment proporcionado por Google. En esta se realiza una GET al back que devuelve todas las protectoras junto a su información de geoposición.
9. ProtectoraDetailFragment: En este fragment se muestra la información de una protectora, obtenida a través de una petición GET indicando el id de la protectora.

## Librerías usadas
Para la implementación de todas las peticiones citadas anteriormente se hizo uso de la librería Volley. Esta es una librería desarrollada por Google para optimizar el envío de peticiones Http desde las aplicaciones Android hacia servidores externos. Este componente actúa como una interfaz de alto nivel, liberandonos a los programadores de la administración de hilos y procesos tediosos de parsing, para permitir publicar fácilmente resultados en el hilo principal.

Las características más potentes que proporciona frente a otras alternativas son:
* Procesamiento concurrente de peticiones.
* Gestión automática de trabajos en segundo plano, dejando de lado la implementación manual de un framework de hilos.
* Capacidad de personalización de las peticiones.
* Cancelación de peticiones, evitando la presentación de resultados no deseados en el hilo principal.

Para poder optimizar la administración de las peticiones generadas, Volley emplea una cola de peticiones que recibe cada una de las peticiones generadas, donde son previamente priorizadas para su realización.
Para poder hacer un uso óptimo de esta cola Google aconseja hacer uso del patrón Singleton para crear una única instancia de la cola pero con alcance global dentro de toda la aplicación. Para ello, como podemos ver en la siguiente imagen, hacemos uso de un 'companion object' el cual proporciona para crear un instancia de la cola, y un método para añadir nuevas peticiones a esta.

![image](https://github.com/adrianmcastelo/PetMate/assets/72132311/fd8f573a-c546-4d79-abe3-2e1c5059f6f4)

Además de esta cola, Volley hace uso de un 'Cache Dispatcher', cuya función es comprobar si la respuesta de la petición actual puede ser obtenida de resultados previos guardados en caché. Si es así, entonces se pasa a parsear la respuesta almacenada y luego se presenta al hilo principal.
Luego entra en juego un componente llamado 'Network Dispatcher', el cual se encarga de seleccionar las peticiones pendientes de la cola. Si es necesario, las respuesta de estas peticiones se guardan en caché, luego se parsean y finalmente se publican en el hilo principal.


