# Gestión de Issues 🔢 

- Documentación: Aquí se tratan de temas de documentación principalmente, relacionados con planificación y respecto a la calidad.
- Tarea de iteración: Estarán relacionado con el nivel correspondiente de la iteración 1 hasta la iteración 9.
- Bug: Relacionados con los posibles problemas.
- Question: Aquí se responde las posibles preguntan que aparecen según vamos avanzando en el proyecto.

# Gestión de problemas/cambios ✅ 

Los principales cambios que hemos aprobado en el proyecto son dar la prioridad a los cambios más urgentes. Para que nuestro proyecto sea viable y beneficioso. Reduciendo coste, como son los ejemplos siguientes:

- Iteración 2: Mala priorización en el Caso de Uso 5 con una prioridad no adecuada que será pospuesta para una futura iteración. [Reunión ](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Reuniones-%F0%9F%93%8A#cuarta-reuni%C3%B3n-3)
- Iteración 3: Hemos detectado un fallo, donde deberíamos haber creado un fichero general de configuración de versionado, donde ir incluyendo los módulos que vamos generando en cada iteración. 
[Cuarta Reunión](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Reuniones-%F0%9F%93%8A#quinta-reuni%C3%B3n-4)
- Iteración 3: Nos damos cuenta de que nos falta trabajar más en la parte de maven para generar correctamente los módulos. [Cuarta Reunión](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Reuniones-%F0%9F%93%8A#quinta-reuni%C3%B3n-4)
- Iteración 3: Detectamos otro error que los modulos de las diferentes iteraciones deben incluirse en un POM 
[Quinta Reunión](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Reuniones-%F0%9F%93%8A#quinta-reuni%C3%B3n-4)

- Iteración 4: Problema en la planificación incicial, con ello creamos una planificación 2.0 manteniendo la planificación inicial pero con los cambios de la planificación 2.0.
[Planificación 2.0](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Planificaci%C3%B3n-2.0)
- Iteración 4: Corregir el apartado de branching de la wiki [Ramas ](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Gesti%C3%B3n-de-configuraci%C3%B3n-V2.0-%F0%9F%96%A5%EF%B8%8F#ramas-)
***

# Listado de versionado 🚀 

![Desarrollo ágil](https://github.com/JesusDtC/ISO2-2023-B01/assets/115485888/167ff3d1-ddfa-4120-999b-1ae49b148737)

- Beta release: ◀️ v.1.0.0-beta
> Posteriormente una vez ya corregido los errores encontrados en la versión alpha, lanzamos esta versión el día XX/12/23 con el objetivo de reparar de los errores encontrados en la última versión, donde tendrá la funcionalidad completa de los sistemas y estará libre bugs.
- Final release:◀️ v.1.0.0
> Será la versión final entregada a nuestro cliente, la salida a la luz de esta versión será 

Dentro de la versión podemos distinguir entre:
- s: Servidor
- d: Docentes
- asis: Asistentes
- ad: Personal Administrativo

| Iteración | Versión                             | Fecha      | Descripción                                                                |
|-----------|-------------------------------------|------------|----------------------------------------------------------------------------|
|     1     | 0.1.0s, 0.1.0d, 0.1.0asis, 0.1.0ad  |            | Grupo funcional 1: Compuesto por (RF1, RF8, RF16)                          |
|     2     | 0.2.0s, 0.2.0d, 0.2.0ad             |            | Grupo funcional 2: Compuesto por (RF2, RF17, RF18)                         |
|     3     | 0.3.0s, 0.2.0asis                   |            | Grupo funcional 3: Compuesto por (RF9, RF11, RF14)                         |
|     4     | 0.4.0s, 0.3.0d, 0.3.0asis           |            |  Grupo funcional 4: Compuesto por (RF3, RF10, RF12)                        |
|     5     | 0.5.0s, 0.4.0d                      |            | Grupo funcional 5: Compuesto por (RF4, RF6, RF7)                           |
|     6     | 0.6.0s, 0.5.0d, 0.4.0asis           |            | Grupo funcional 6: Compuesto por (RF5, RF13, RF15)                         |
|     7     | 0.7.0s, 0.3.0ad                     |            |  Grupo funcional 7: Compuesto por (RF19, RF20, RF21)                       |
|   Alpha   | v.1.0.0-alpha                       |            | Corrección de errores y bugs, todas las funcionalidades del sistema        |
|    Beta   | v.1.0.0-beta                        |            | Reparación de errores encontrados, funcionalidad completa, libre de bugs   |
|   Final   | v.1.0.0                             |            | Versión final entregada al cliente                                         |
***

# Ramas 🌲

> IMPORTANTE: Tener en cuenta a partir de la iteración 4, en las anteriores no se sigue el mismo branching.

Tenemos las siguiente distribución de ramas: 
- Hemos decidido tener una rama para:
   - Servidor
   - Docentes
   - Asistentes
   - Personal Administrativo
- Una rama para la versión Alpha.
- Una rama para la versión Beta.
- Rama Main/Master en la que convergirán el resto de ramas que compondrán la versión final.

![Diagrama sin título drawio](https://github.com/JesusDtC/ISO2-2023-B01/assets/39058929/1ce784ff-32ef-43db-a2ec-17e59713b6f2)
 
Además también hemos creado estas ramas en visual paradigm, a partir de la iteración 5 ya que hasta el momento no sabíamos como realizarlo. Queda de la siguiente forma como podemos observar en la siguiente imagen.
![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/148382926/a409a8d4-4b05-4ec2-be23-5db9369814e2)



