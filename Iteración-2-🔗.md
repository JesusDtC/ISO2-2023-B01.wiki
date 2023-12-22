# [Requisitos](https://github.com/JesusDtC/ISO2-2023-B01/issues/7) 📌 
En primer lugar nuestro intención para realizar en la iteración 2 eran hacer los casos de usos siguientes:
>- ✔️UC2 (Añadir, editar, borrar, mostrar información y planificar horarios de sus eventos), 
>- ✔️ UC15 (Asignar alumnos a una asignatura), 
>- ✔️UC16(Asignar Profesores a una asignatura)  
>- ✔️UC4 (Generar número, código QR o Bluetooth para los asistentes)
Pero nos hemos dado cuenta que en realidad el caso de uso 4 no tiene tanta prioridad como los otros, por tanto hemos decidido cambiar este caso de uso a una iteración posterior. 

En estos casos de uso hemos identificado una diferencia significativa con el caso de uso de la iteración 1 siendo que en estos casos solo uno de los roles puede realizarlos, específicamente el caso de uso 2 solo puede ser realizado por docentes o organizadores de eventos, resultando en el siguiente modelo en el que el docente puede alterar completamente los eventos ya sea añadiéndolos, borrándolos editándolos etc.

![WhatsApp Image 2023-11-10 at 10 52 38](https://github.com/JesusDtC/ISO2-2023-B01/assets/146983233/677134ac-430f-426d-98fd-2f6d858b48c3)



Y para los casos de uso 15 y 16 han de ser realizados por el personal administrativo donde estos incorporaran tanto al alumnado como a los docentes en clases.
 
![WhatsApp Image 2023-11-10 at 11 01 12](https://github.com/JesusDtC/ISO2-2023-B01/assets/146983233/5a7198bb-b747-4dee-a788-a6b1b06a2899)


***

# [Análisis](https://github.com/JesusDtC/ISO2-2023-B01/issues/8)  📌
- En cuanto al análisis podemos diferenciar dos diagramas pues el caso de uso 15 y 16 son prácticamente idénticos.
- El primer diagrama seria el siguiente, en este el docente a través de una interfaz altera los datos de los eventos los cuales son revisados para asegurarnos que sean viables y luego son almacenados en la base de datos.

![WhatsApp Image 2023-11-15 at 12 50 52](https://github.com/JesusDtC/ISO2-2023-B01/assets/146983233/d2ad2d43-b907-4836-8556-2d865d403551)

- El segundo diagrama funcionaria de una manera similar solo que en este caso el administrativo alteraría los listados de las clases específicamente sus integrantes.

![WhatsApp Image 2023-11-15 at 12 53 39](https://github.com/JesusDtC/ISO2-2023-B01/assets/146983233/6d503826-e7d3-4cd9-bffc-c9296b12f70f)

***
# [Diseño](https://github.com/JesusDtC/ISO2-2023-B01/issues/9)  📌

En esta iteración 2 hemos añadido dentro del dominio del servidor los tipos de usuario: 
- Docente
- Asistente 
- Administrador 

Además de esto, hemos creado las clases:
- La clase **evento** 📆 , juntos a sus clases necesarias obtenidas de la fase de análisis y requisitos (controlEvento....) 
- La clase **asignatura** 📝 , al igual con sus clases correspondientes en el dominio del servidor y en el dominio de cliente, que será utilizada para ser asignada una asignatura a un profesor, al igual que a los docentes.
![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/148382926/7e52e4eb-47e0-4333-863e-95423d66352b)



***
# [Implementación](https://github.com/JesusDtC/ISO2-2023-B01/issues/10)  📌

Se ha continuado el proyecto en maven con el arquetipo basico maven-archetype-quickstart y se ha seguido el desarrollo a partir de las clases de la etapa de diseño
***
# [Pruebas](https://github.com/JesusDtC/ISO2-2023-B01/issues/11)  📌

Se ha realizado las pruebas con la herramienta maven en eclipse

![test2](https://github.com/JesusDtC/ISO2-2023-B01/assets/114737693/b0ab2dd5-3bdc-40ad-ba40-111814748f7b)


***