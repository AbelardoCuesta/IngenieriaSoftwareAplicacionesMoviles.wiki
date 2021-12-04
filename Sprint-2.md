## Retrospectiva Sprint 2:
Enlace: https://miro.com/app/board/o9J_lj8ns6c=/?invite_link_id=233122664858

## Reflexión de la estimación de la iteración del Sprint 1 - Velocidad de la iteración 1:
De acuerdo al desempeño y velocidad del equipo, se concluye que la estimación realizada fue acorde a lo que la realidad demostró. Por ello, se considera que el tiempo y esfuerzo invertido fue preciso a lo esperado. A continuación se muestra la velocidad de la iteración 1:

![BurnDownChart](https://user-images.githubusercontent.com/78747930/142560175-8cf551e5-0383-4fef-8870-e0ea23dbbe48.JPG)

## Evidencia reunión - quinta semana:
Enlace: https://uniandes-my.sharepoint.com/:b:/g/personal/j_cuestaa_uniandes_edu_co/EWQEr6-VakJGk3sGjP_lv9wBEqEgRvFwZRq_jJ5i0OMEhA?e=IsrRzN

## Evidencia reunión - sexta semana:
Enlace: https://uniandes-my.sharepoint.com/:b:/g/personal/j_cuestaa_uniandes_edu_co/EZE1BVcTzX9MkIjXY3qUI_MBKes6qnFIR7vdddUMRTbU9g?e=ddk3re

## Arquitectura de Vinilos Mobile - Sprint 2: 
### Vista Funcional - Modelo Componentes-Conector
![ComponenteConector](https://user-images.githubusercontent.com/78747930/140448700-7b30d4d0-ce55-4f8a-a45e-e90ff62f4941.JPG)

### Vista Funcional - Modelo de paquetes
![DiagramaPaquetesVinilos vpd (2)](https://user-images.githubusercontent.com/78747930/142537648-fd5bad19-1ef9-43dd-aba3-c7b2e5bae99f.jpg)

### Vista de Información- Modelo de clases
![DiagramaClases](https://user-images.githubusercontent.com/78747930/140448695-b7e86d1e-e739-4abd-91c4-f7713455fbaf.JPG)

### Prácticas para evitar ANRs - Reducir consumo CPU
Se utilizó corrutinas para evitar ANRs en las 5 historias de usuarios desarrolladas, con el fín de realizar las consultas de la información a los servicios web de forma eficiente, a la vez que se preserva la estabilidad de la aplicación. Estas corrutinas se lanzan desde los viewmodels. A continuación se muestra dos ejemplos de su implementación en las historias de usuario Listar album y Ver detalle de un album:

![Corrutinas2](https://user-images.githubusercontent.com/78747930/142553902-93d03d74-c379-4115-842c-1068abc63f82.JPG)
![Corrutinas](https://user-images.githubusercontent.com/78747930/142553906-ad8358de-87ae-4e16-82b6-8a2ceeeb18ab.JPG)

 ### Prácticas para reducir consumo de Memoria Ram
Se implementó estrategias de caché y obtención de la información desde el repositorio de una aplicación con la arquitectura de Jetpack y MVVM. Utilizando la estrategia Cache falling back to network, el almacenamiento local se hará por medio de Shared Preferences, y dada la baja tasa de actualización no se manejará un tiempo de vigencia para los datos almacenados. A continuación, se muestra un ejemplo de la implementación en el repositorio de la historia de usuario Ver el detalle de un album:
![MemoriaReduccion](https://user-images.githubusercontent.com/78747930/142555602-bf0b4c96-1fd5-4534-bfbe-585226404896.JPG)

### Micro-Optimizaciones
Se alicó micro-optimizaciones para mejorar el desempeño de la app. Utilizando la herramienta de análisis estático Lint para detectar oportunidades de mejora a nivel del código. En el siguiente enlace se comparte el commit que hace referencia a dichas mejoras: https://github.com/AbelardoCuesta/IngenieriaSoftwareAplicacionesMoviles/commit/302ea8babfbecca58b1ecd3a0bf5fed2a509b822

En conclusión estas micro-optimizaciones correspondieron a eliminación de código muerto y de objetos sin uso alguno. En las siguientes imágenes se señala con rojo algunas de las eliminaciones para lograr las mejoras:
![Microoptimizacion1](https://user-images.githubusercontent.com/78747930/142766522-f74ea236-7093-4b32-8fa0-089e02df380f.JPG)
![Microoptimizacion2](https://user-images.githubusercontent.com/78747930/142766559-271ca252-4f68-44e9-92ef-cf9dfd83d7e5.JPG)
![Microoptimizacion3](https://user-images.githubusercontent.com/78747930/142766604-bb1a1d1d-29dd-4f26-80ee-955867b80b7c.JPG)

## Documento de estrategia de pruebas:
La documentación de la estrategia se encuentra en el siguiente enlace: https://uniandes-my.sharepoint.com/:b:/g/personal/j_cuestaa_uniandes_edu_co/ERXJnySfBcRGsNOWGV6EnogBLYcRPgsHNFuAQK_wRbhQcA?e=oURp6A

## Resultados pruebas:
En el siguiente enlace se documenta los resultados de las pruebas de perfilamiento, automatizadas con Espresso, aleatorias y análisis estático con Lint
Enlace: https://uniandes-my.sharepoint.com/:b:/g/personal/k_correa_uniandes_edu_co/EbgI2qE0DPlKiqgsXWm1MIoB7XV8L3v2ngX_ecbQgKQXsw?e=fJnAs4

## Prueba de perfilamiento:
En el siguiente enlace se detalla las pruebas de perfilamiento realizadas en la aplicación Vinilos, esto con el objetivo de monitorear y optimizar los recursos computacionales que consume la App.
Enlace: https://youtu.be/nJvkaZZmKTs

