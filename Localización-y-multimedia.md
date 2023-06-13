# Localización
Para el empleo de mapas usamos la API de los Servicios de Google Play. Para ello registramos nuestra aplicación en los servicios de Google Cloud y habilitamos la API del SDK de Maps para Android. Para visualizar el map dentro de la aplicación empleamos el Fragment proporcionado en el SDK de Maps llamado SupportMapFragment.
Las funciones de geolocalización implementadas son, en primer lugar, la selección de la posición de las protectoras en un mapa para poder así registrar la latitud y longitud de su ubicación.
La segunda funcionalidad será la de mostrar a un usuario todas las protectoras registradas y suposición mediante el uso de markers.

# Multimedia
Para el acceso a recursos multimedia como la galería y la cámara se uso:
* La librería Dexter para obtener permisos
* MediaStore para el acceso a una cámara simple y la galería

Además, también se cambió el AndroidManifest indicando que la aplicación emplea la cámara.