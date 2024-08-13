# Arquitectura MVVM

La arquitectura utilizada es MVVM, que son las siglas para referirse a Model-View-ViewModel. Mediante esta arquitectura, separamos el código en 3 capas: 
* Modelo: en esta capa tendremos todos datos y lógica de negocio necesarias para que nuestra app funcione. 
* Vista: en esta capa tendremos todos los elementos de UI para que el usuario pueda interactuar con la app. 
* ViewModel: esta es una capa intermedia que hace las veces de puente entre la capa Modelo y la capa Vista. 

![MVVM esquema](https://github.com/user-attachments/assets/f50fce06-7640-4e00-a9a8-81515a98f042)

Mediante esta arquitectura, obtenemos una diferenciación clara de capas y responsabilidades de cada clase, haciendo que el desarrollo, la modificación y los test sean más fácilmente gestionables.

En este proyecto se han dividido los paquetes y clases para seguir esta arquitectura de modo que sea sostenible y escalable. 

![estructura paquetes](https://github.com/user-attachments/assets/99c5d1d8-18ed-4a88-9c8f-204c8c72a592)

# Recursos

La imagen de la arquitectura MVVM está sacada del artículo **Understanding MVVM Architecture in Android** que puedes leer [aqui](https://medium.com/swlh/understanding-mvvm-architecture-in-android-aa66f7e1a70b)