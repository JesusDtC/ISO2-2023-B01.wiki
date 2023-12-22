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
- Iteración 4: Corregir el apartado de [branching](https://github.com/JesusDtC/ISO2-2023-B01/wiki/Gestión-de-configuración-V2.0-🖥%EF%B8%8F#branching-)
***

# Listado de versionado 🚀 

![Desarrollo ágil](https://github.com/JesusDtC/ISO2-2023-B01/assets/115485888/9b0361d2-280e-4c7b-9568-e2abdfcfcff3)

Dentro de la versión podemos distinguir entre:
- Servidor **(s)**
- Docentes **(d)**
- Asistentes **(asis)**
- Personal Administrativo **(ad)**

| Iteración | Versión                             | Fecha      | Descripción                                                                |
|-----------|-------------------------------------|------------|----------------------------------------------------------------------------|
|     1     | 0.1.0s, 0.1.0d, 0.1.0asis, 0.1.0ad  | 02/11/23   | Grupo funcional 1: Compuesto por (RF1, RF8, RF16)                          |
|     2     | 0.2.0s, 0.2.0d, 0.2.0ad             | 09/11/23   | Grupo funcional 2: Compuesto por (RF2, RF17, RF18)                         |
|     3     | 0.3.0s, 0.2.0asis                   | 16/11/23   | Grupo funcional 3: Compuesto por (RF9, RF11, RF14)                         |
|     4     | 0.4.0s, 0.3.0d, 0.3.0asis           | 08/12/23   |  Grupo funcional 4: Compuesto por (RF3, RF10, RF12)                        |
|     5     | 0.5.0s, 0.4.0d                      | 20/12/23   | Grupo funcional 5: Compuesto por (RF4, RF6, RF7)                           |
|     6     | 0.6.0s, 0.5.0d, 0.4.0asis           | 29/12/23   | Grupo funcional 6: Compuesto por (RF5, RF13, RF15)                         |
|     7     | 0.7.0s, 0.3.0ad                     | 11/01/24   |  Grupo funcional 7: Compuesto por (RF19, RF20, RF21)                       |
|   Alpha   | v.1.0.0.s-alpha, v.1.0.0.d-alpha, v.1.0.0asis-alpha, v.1.0.0ad-alpha| 15/01/24   | Corrección de errores y bugs, todas las funcionalidades del sistema        |
|    Beta   | v.1.0.0s-beta, v.1.0.0d-beta, v.1.0.0ad-beta, v.1.0.0asis-beta| 17/01/24   | Reparación de errores encontrados, funcionalidad completa, libre de bugs   |
|   Final   | v.1.0.0                             | 19/01/24   | Versión final entregada al cliente                                         |
***

# Branching 🌲

> IMPORTANTE: Tener en cuenta a partir de la iteración 4, en las anteriores no se sigue el mismo branching.

Tenemos las siguiente distribución de ramas: 
- Hemos decidido tener una rama por sistema:
   - [Servidor](https://github.com/JesusDtC/ISO2-2023-B01/tree/Servidor)
   - [Docentes](https://github.com/JesusDtC/ISO2-2023-B01/tree/Docente)
   - [Asistentes](https://github.com/JesusDtC/ISO2-2023-B01/tree/Asistente)
   - [Personal Administrativo](https://github.com/JesusDtC/ISO2-2023-B01/tree/Administrativo)
      - En cada una de estas ramas tendremos subramas compuestas por la versión del sistema en un momento dado.
   - Una rama [Gestión de configuración](En cada una de estas ramas tendremos subramas compuestas por la versión del sistema en un momento dado.)
- Una rama para la versión Alpha.
- Una rama para la versión Beta.
- Rama [Main/Master](https://github.com/JesusDtC/ISO2-2023-B01) en la que convergirán el resto de ramas que compondrán la versión final.

![Branches drawio](https://github.com/JesusDtC/ISO2-2023-B01/assets/39058929/f631b936-0c34-4abf-b327-41bed8cb821c)

Además también hemos creado estas ramas en visual paradigm, a partir de la iteración 5 ya que hasta el momento no sabíamos como realizarlo. Queda de la siguiente forma como podemos observar en la siguiente imagen.
![image](https://github.com/JesusDtC/ISO2-2023-B01/assets/148382926/4f8e6c7a-0d59-4cf0-b6b3-3ca391ef8dda)


# Proceso de Gestión de Cambios :twisted_rightwards_arrows:
La gestión del cambio tiene que asegurar que la evolución del sistema sea un proceso gestionado en el que se da prioridad a los cambios más urgentes.

![GestionCambio](https://github.com/JesusDtC/ISO2-2023-B01/assets/39058929/57e77538-387a-4cfc-a43f-a7954cf76d4f)

