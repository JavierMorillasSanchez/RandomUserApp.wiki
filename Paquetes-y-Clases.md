# Paquetes

Siguiendo la arquitectura MVVM, los paquetes y las clases de este proyecto se han organizado de la siguiente manera:
* **calls**: en este paquete se engloban las clases y demás paquetes para el funcionamiento interno de la app.
* **features**: en este paquete encontramos las funcionalidades de la app.
* **utils**: aquí encontraremos archivos de utilidades.

En el paquete calls, podremos encontrar: 
* **data**: aquí se engloban las clases y paquetes que están relacionados con los datos. Dentro de este paquete tendremos Database, Network y Model 
* **di**: estas son las siglas de dagger injection y tendremos los modulos para Retrofit y Room. 
* **domain**: aquí está la llamada en sí a la api [RandomUser](https://randomuser.me/).

En el paquete features, podremos encontrar: 
* **listOfUsers**: aquí encontraremos el código para la funcionalidad que muestra el listado de usuarios. Dentro de las mismas clases del paquete encontraremos el código para el caso en el que los usuarios se obtengan mediante las llamadas a la api y para el caso de que se obtengan de la base de datos. 
* **selectNumberOfUsers**: aquí encontraremos el código para obtener el permiso de internet, para recoger el número de usuarios que queremos mostrar y para la navegación a la pantalla del listado de usuarios. 
* **userDetail**: aquí encontraremos el código del fragment que muestra la información ampliada del usuario que hayamos pulsado. 

Puedes visitar la página [Flujo de la aplicación](https://github.com/JavierMorillasSanchez/RandomUserApp/wiki/Flujo-de-la-aplicaci%C3%B3n) para ver la representación visual del paquete features.

# Clases

Las clases en este proyecto son autoexplicativas pero cabe destacar la distinción entre: 
* **RandomUser**
* **RandomUserModel**
* **RandomUserEntity**

 