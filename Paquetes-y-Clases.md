Siguiendo la arquitectura MVVM, los paquetes y las clases de este proyecto se han organizado de la siguiente manera:
* **calls**: en este paquete se engloban las clases y demás paquetes para el funcionamiento interno de la app. Dentro de este paquete tendremos: 
> **data**: aquí se engloban las clases y paquetes que están relacionados con los datos. Dentro de este paquete tendremos Database, Network y Model 
> **di**: estas son las siglas de dagger injection y tendremos los modulos para Retrofit y Room. 
> **domain**: aquí está la llamada en sí a la api [RandomUser](https://randomuser.me/).
* **features**
* **utils**