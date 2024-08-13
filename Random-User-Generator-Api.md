# Overview

Como recurso, se ha utilizado [Random User Generator Api](https://randomuser.me/), una api de código abierto que nos muestra un usuario construido con información aleatoria. 

![Random User Generator](https://github.com/user-attachments/assets/08776ccf-b6fa-4d82-bae5-fb3ec699418d)

# Uso dentro de la aplicación

Esta api es utilizada para evitar desarrollar un backend y centrar el desarrollo en el frontend. Con cada llamada al endpoint [https://randomuser.me/api/](https://randomuser.me/api/) obtenemos un JSON construido a partir de datos randomizados que luego utilizaremos para mostrarlo en pantalla. 

Al obtener un único usuario con cada llamada se ha construido dicha llamada a la api de forma que se ejecuta varias veces para obtener así un listado de varios usuarios; además, dado que la api devuelve un usuario con una amplia información, se ha implementado un fragment en el que se puede observar información adicional a la celda de dicho usuario dentro del listado. 

Puedes comprobar el estado de la información en pantalla visitando la página [Flujo de la aplicación](https://github.com/JavierMorillasSanchez/RandomUserApp/wiki/Flujo-de-la-aplicaci%C3%B3n) y la implementación de la llamada en la página [Paquetes y Clases](https://github.com/JavierMorillasSanchez/RandomUserApp/wiki/Paquetes-y-Clases)

# Información Adicional

Para obtener más información sobre esta api, puedes visitar la [documentación oficial](https://randomuser.me/documentation). 