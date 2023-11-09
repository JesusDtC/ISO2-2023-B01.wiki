# Requisitos 📌 
En primer lugar nuestro intención para realizar en la iteración 2 eran hacer los casos de usos siguientes:
>- ✔️UC2 (Añadir, editar, borrar, mostrar información y planificar horarios de sus eventos), 
>- ✔️ UC15 (Asignar alumnos a una asignatura), 
>- ✔️UC16(Asignar Profesores a una asignatura)  
>- ✔️UC4 (Generar número, código QR o Bluetooth para los asistentes)
Pero nos hemos dado cuenta que en realidad el caso de uso 4 no tiene tanta prioridad como los otros, por tanto hemos decidido cambiar este caso de uso a una iteración posterior. 

***

# Análisis  📌

***
# Diseño  📌

En esta iteración 2 hemos añadido dentro del dominio del servidor los tipos de usuario: 
- Docente
- Asistente 
- Administrador 

Además de esto, hemos creado las clases:
- La clase **evento** 📆 , juntos a sus clases necesarias obtenidas de la fase de análisis y requisitos (controlEvento....) 
- La clase **asignatura** 📝 , al igual con sus clases correspondientes en el dominio del servidor y en el dominio de cliente, que será utilizada para ser asignada una asignatura a un profesor, al igual que a los docentes.
![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/148382926/7e52e4eb-47e0-4333-863e-95423d66352b)



***
# Implementación  📌

Se ha continuado el proyecto en maven con el arquetipo basico maven-archetype-quickstart y se ha seguido el desarrollo a partir de las clases de la etapa de diseño
***
# Pruebas  📌

Se ha realizado las pruebas con la herramienta maven en eclipse

![test2](https://github.com/JesusDtC/ISO2-2023-B01/assets/114737693/b0ab2dd5-3bdc-40ad-ba40-111814748f7b)


***