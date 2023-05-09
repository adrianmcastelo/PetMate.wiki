# Target

# Estudio de mercado

# Arquitectura de comunicaciones

La arquitectura de esta aplicación no será muy compleja. Podremos dividirla principalmente en 4 bloques, conectados entre sí, serán los siguientes:
* **Aplicación cliente**, será una aplicación móvil, desarrollada en **Kotlin**, que facilitará una interfaz con la que el usuario interactuará.
* **Servidor**, será el encargado de recibir las peticiones por parte de la aplicación cliente, gestionarlas y persistir los datos en base de datos, el framework empleado para su desarrollo será **Django**.
* **Base de datos**, guardará todos los datos de la aplicación, la tecnología usada será **PostgreSQL**.
* **APIs Externas**, el servicio contactará con estas para subir publicaciones de las protectoras cuando añadan un nuevo animal, entre las APIs empleadas se encuentran **Twitter**, **Meta** o **Instagram**. 

![image](https://github.com/adrianmcastelo/PetMate/assets/72299953/f2dbc279-5ebf-4303-8863-3298ba93308a)
