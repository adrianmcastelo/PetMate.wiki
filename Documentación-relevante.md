# Target

Podemos distinguir dos tipos de target para esta aplicación.
* ### Protectoras
La app está destinada a centralizar los datos de la protectora, ayudarla en la publicación de sus anuncios para nuevos animales y notificar las necesidades de esta a los usuarios. Por lo que uno de los principales _target_ de la aplicación son las protectoras que quieran mejorar en estos aspectos. Así mismo, consideramos que supondrá una gran ayuda para cualquier protectora independientemente de su situación.
* ### Usuarios
Los usuarios emplearán la app para consultar qué animales están en adopción o cómo ayudar a sus protectoras locales. Por esto mismo, la aplicación se dirige al público general. Siendo más específicos, el principal _target_ de la aplicación serán las personas con ingresos propios, suficientes para mantener una nueva mascota o aportar ayudas a las protectoras. Definiendo una granja de edad, esta sería la definida entre los 20 y 50 años, personas que disponen de recursos y, un factor importante, a día de hoy están familiarizadas con el uso de aplicaciones móviles.

# Estudio de mercado

# Arquitectura de comunicaciones

La arquitectura de esta aplicación no será muy compleja. Podremos dividirla principalmente en 4 bloques, conectados entre sí, serán los siguientes:
* **Aplicación cliente**, será una aplicación móvil, desarrollada en **Kotlin**, que facilitará una interfaz con la que el usuario interactuará.
* **Servidor**, será el encargado de recibir las peticiones por parte de la aplicación cliente, gestionarlas y persistir los datos en base de datos, el framework empleado para su desarrollo será **Django**.
* **Base de datos**, guardará todos los datos de la aplicación, la tecnología usada será **PostgreSQL**.
* **APIs Externas**, el servicio contactará con estas para subir publicaciones de las protectoras cuando añadan un nuevo animal, entre las APIs empleadas se encuentran **Twitter**, **Meta** o **Instagram**. 

![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/f2dbc279-5ebf-4303-8863-3298ba93308a)
