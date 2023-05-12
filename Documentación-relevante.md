# Target

Podemos distinguir dos tipos de target para esta aplicación.
### Protectoras
La app está destinada a centralizar los datos de la protectora, ayudarla en la publicación de sus anuncios para nuevos animales y notificar las necesidades de esta a los usuarios. Por lo que uno de los principales _target_ de la aplicación son las protectoras que quieran mejorar en estos aspectos. Así mismo, consideramos que supondrá una gran ayuda para cualquier protectora independientemente de su situación.
### Usuarios
Los usuarios emplearán la app para consultar qué animales están en adopción o cómo ayudar a sus protectoras locales. Por esto mismo, la aplicación se dirige al público general. Siendo más específicos, el principal _target_ de la aplicación serán las personas con ingresos propios, suficientes para mantener una nueva mascota o aportar ayudas a las protectoras. Definiendo una franja de edad, esta sería entre los 20 y 50 años, personas que disponen de recursos y, un factor importante, a día de hoy están familiarizadas con el uso de aplicaciones móviles.

# Estudio de mercado

Tras realizar un pequeño estudio de mercado para contemplar las soluciones similares a la propuesta, expondremos sus características y lo que puede ofrecer nuestra aplicación a mayores. Encontramos las siguientes aplicaciones para adopción de animales:

## Miwuki Pet Shelter
Una de las aplicaciones más descargadas del mercado, promocionada por conocidas marcas relacionadas con el cuidado de mascotas.
Entre sus funcionalidades más destacables están el poder consultar los animales que se encuentran en adopción, de forma similar a lo diseñado para nuestra aplicación, permite ver qué animales se encuentran en adopción, qué casos son más urgentes, así como acceder al detalle de estos.

![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/37a6c8a3-1007-4c6b-8c4f-e5082647266c) 
![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/c2730d70-e272-4784-af4e-fec6c411454f)

Una vez en el detalle de un animal permite contactar con las protectoras dejándoles un mensaje con nuestros datos para poder adoptar al animal.

![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/7a075c24-cdd7-4a1b-b6f6-9dc34b437e74)

Cabe destacar la posibilidad de compartir un animal por redes sociales para ayudar en la adopción de este.

![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/b48dae93-ee42-493d-9b22-9ddd4e882c4d)
![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/9c8eced5-876b-423f-8a30-4122b65396ab)

Y, por último, permite consultar datos de las protectoras y hacer donaciones a estas.


Además de las funcionalidades ya contempladas en el diseño inicial de nuestra aplicación, poder dejar un mensaje con los datos del cliente a una protectora resulta interesante y puede ser una buena funcionalidad a implementar en un futuro, del mismo modo que compartir el animal en las demás redes sociales para ayudar en la difusión.

Presenta importantes puntos fuertes pero las protectoras se ven obligadas a gestionar la aplicación y sus redes sociales al mismo tiempo, teniendo así que publicar varias veces los anuncios al tener varias plataformas, lo que puede resultar en un mayor abandono de la aplicación.

## Adoptame
Esta es otra popular aplicación de este ámbito. Al igual que en la mayoría de aplicaciones similares, permite visualizar la lista de animales. En este caso permite filtrar en la lista según la especie del animal o su estado. Desde la vista de detalle de un animal permite solicitar la adopción de un animal, del mismo modo que la anterior aplicación.

![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/94b27efe-26a4-4392-abda-35ff729942eb)
![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/88c0edb2-6b00-49a1-8606-5688b3dc2330)
![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/d5c4cf21-73fd-4c85-8076-2c5356302f09)

Presenta una interfaz bastante simple y poco decorada, lo que la hace poco atraciva para el usuario final.

Ofrecer funcionalidades muy básicas junto con su pobre estética no la hacen la aplicación más amigable de este ámbito.

## KLYGO
Esta aplicación se centra en dar visibilidad a los animales.
Sus principales funcionalidades son el listado de animales el adopción y el uso de un mapa para ubicar las protectoras más cercanas al usuario. Destaca la posiblidad de abrir un chat con una protectora para concretar una adopción. 

![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/0e2d764d-872f-433e-9306-9432cc6ceab7)
![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/4ffbc158-c637-4d1c-b913-1308cb7d322b)
![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/8973f961-c477-44f1-a10e-4a98d11c0e84)

Del mismo modo que nuestra aplicación mostrará un listado de animales y un mapa de protectoras. La principal diferencia es el enfoque de la aplicación, KLYGO solo busca la difusión de los distintos animales en adopción, mientras la nuestra, además de esto, trata de aportar un sistema de gestión de protectoras.



# Arquitectura de comunicaciones

La arquitectura de esta aplicación no será muy compleja. Podremos dividirla principalmente en 4 bloques, conectados entre sí, serán los siguientes:
* **Aplicación cliente**, será una aplicación móvil, desarrollada en **Kotlin**, que facilitará una interfaz con la que el usuario interactuará.
* **Servidor**, será el encargado de recibir las peticiones por parte de la aplicación cliente, gestionarlas y persistir los datos en base de datos, el framework empleado para su desarrollo será **Django**.
* **Base de datos**, guardará todos los datos de la aplicación, la tecnología usada será **PostgreSQL**.
* **APIs Externas**, el servicio contactará con estas para subir publicaciones de las protectoras cuando añadan un nuevo animal, entre las APIs empleadas se encuentran **Twitter**, **Meta** o **Instagram**. 

![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/f2dbc279-5ebf-4303-8863-3298ba93308a)
