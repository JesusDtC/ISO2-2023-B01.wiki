# [Requisitos](https://github.com/JesusDtC/ISO2-2023-B01/issues/1) 📌 

> Como primera prioridad de nuestro proyecto desarrollaremos nuestro caso de uso 1, que se basa en el desarrollo de dos sistemas (cliente-servidor). Hemos identificado que en función de quién esté iniciando sesión los potenciales actores pueden ser: Docentes, Personal de Administración y Asistentes. De la misma forma hemos identificado varias interfaces que es lo primero que implementaremos para validar y dar acceso a los usuarios al resto de funcionalidades que se irán implementando.
La aplicación debe gestionar información importante, que se almacenará en una base de datos siguiendo el modelo relacional. Elegimos MySQL. Para interactuar con la base de datos, usaremos JDBC en lugar de capas de abstracción como ORM. En cuanto a la interfaz de usuario, optamos por Java Swing y utilizaremos el complemento WindowBuilder en Eclipse para agilizar el desarrollo.


El usuario debe poder:
- Registrarse
- Acceder
- Validar sus credenciales
- Recuperar credenciales

> Dependiendo de quién inicia sesión, identificamos los siguientes actores:
 1. [Asistentes 👤:](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Planificaci%C3%B3n-%F0%9F%93%83#asistentes-)
 2. [Personal Administrativo 👤:](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Planificaci%C3%B3n-%F0%9F%93%83#personal-administrativo-)
 3. [Docentes 👤 :](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Planificaci%C3%B3n-%F0%9F%93%83#docentes--)

![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/148382926/67acbb18-4a9c-40c4-859a-affa923ef8d2)


***

# [Análisis](https://github.com/JesusDtC/ISO2-2023-B01/issues/2)  📌

- Desde el punto de vista del análisis estático obtenemos el siguiente diagrama:
- Donde por un lado el usuario podrá hacer login en la interfaz de usuario,  y por otro el control de registro se encargara de recuperar credenciales y validarlos. Y esto dará acceso al usuario.

![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/148382926/bd234efc-fe30-465c-a2ba-e6c4706e1dd7)

>[!Note]
> Aquí el archivo de requisitos y análisis 📲  [IT_1_Req&Ana.vpp](https://github.com/JesusDtC/ISO2-2023-B01/blob/main/IT_1_Req%26Ana.vpp)
***

# [Diseño](https://github.com/JesusDtC/ISO2-2023-B01/issues/3)  📌

- Todos los usuarios son agrupados en la misma clase Usuario cuyos objetos pueden ser de diferente tipoUsuario.
- El registro y validación de los usuarios seria mediante la clase RegistroUsuario y se muestran en la misma pantalla.
- Estas especificaciones se ajustan al siguiente diagrama:

![it1](https://github.com/JesusDtC/ISO2-2023-B01/assets/114737693/a9fc5f8b-4585-4b59-908e-e1db569b748c)
***
# [Implementación](https://github.com/JesusDtC/ISO2-2023-B01/issues/4)  📌
Se ha creado el proyecto en maven con el arquetipo basico maven-archetype-quickstart y se ha seguido el desarrollo a partir de las clases de la etapa de diseño

***
# [Pruebas](https://github.com/JesusDtC/ISO2-2023-B01/issues/5)  📌
Se ha realizado las pruebas con la herramienta maven en eclipse
[test1](https://ibb.co/ZBdSX0Y)

***
