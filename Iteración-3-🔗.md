# [Requisitos](https://github.com/JesusDtC/ISO2-2023-B01/issues/15) 📌 
En primer lugar, en esta iteración 3 trabajaremos los casos de usos siguientes:
>- ✔️ UC8 (Consultar eventos), 
>- ✔️ UC10 (Registrarse en un evento), 
>- ✔️UC13(Realizar consulta)  

En estos casos de uso identificamos la siguiente diferencia significativa respecto a los anteriores, siendo que en estos casos solo pueden ser desarrollados por los roles de docente (Registrar evento) y Asistente (Realizar consulta, añadir evento).

![It3R](https://github.com/JesusDtC/ISO2-2023-B01/assets/114737693/eb00d314-258d-48d1-9f1a-6e67905e1341)

***

# [Análisis](https://github.com/JesusDtC/ISO2-2023-B01/issues/16)  📌

- Desde el punto de vista del análisis estático obtenemos el siguiente diagrama:

- Donde los usuarios pueden acceder a la información de sus eventos y gestionar los mismos

![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/114737693/4fc6d1bd-2401-4bf0-80a5-f8220dd01a3d)

***
# [Diseño](https://github.com/JesusDtC/ISO2-2023-B01/issues/17)  📌

- En esta iteración hemos añadido una nueva clase en la capa de presentación para realizar consultas y hemos añadido una nueva funcionalidad en la capa de dominio para poder registrarse en los eventos

![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/127775042/fe06c40d-a335-41f6-97d0-183941c4adb0)

***
# [Implementación](https://github.com/JesusDtC/ISO2-2023-B01/issues/18)  📌
En primer lugar en la fase de iteración 3, el grupo de implementación creó las nuevas clases necesarias para implementar las funcionalidades de los casos de usos incluidos en esta iteración, como se muestra en el diagrama para que la nueva funcionalidad funcione.

![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/148382926/703b4b85-9051-4afb-b4e7-fa2513ce6cad)

> Así quedaría dividido el lado del servidor y el lado del cliente

***
# [Pruebas](https://github.com/JesusDtC/ISO2-2023-B01/issues/19)  📌
Y esta última fase de pruebas hemos añadido la dependencia de Junit en el pom.xml de la iteración 3 para los test, como se puede ver a continuación en la siguiente imagen:

![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/148382926/31d8fcff-da91-4907-a905-98244c312033)

***