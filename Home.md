# CE vs Estudiantes
## Descripción del problema
Se debe desarrollar un juego en el lenguaje de programación C++, haciendo uso de OOP. Se deben implementar algoritmos genéticos, pathfinding así como backtracking. Es un juego estilo “Plants vs Zombies”, pero ajustada a la vida universitaria de los estudiantes de ingeniería en computadores. Se generarán oleadas de estudiantes, siendo estos ogros, elfos oscuros, harpías y mercenarios. Los estudiantes se enfrentarán a “cursos”, estos serían arqueros, magos, artilleros y lanza fuego (estos son torres). Después de cada oleada los estudiantes evolucionan, teniendo mejores condiciones para enfrentar los cursos.

## Planificación y administración del proyecto
### Lista de features
* Creación de una partida de aprobación individual
* Creación de una partida de aprobación colectiva
* Inicialización del juego
* Cargar el servidor de evolucionador universal
* Generar oleada de estudiantes.
* Colocar cursos en zona de validación (torres).
* Actualizar las estadísticas de los estudiantes
* Hacer upgrade a estudiantes y cursos

### Historias de usuario
* Como usuario espero que haya un menú sencillo para poder seleccionar el modo de juego.
* Como usuario espero poder crear una partida de aprobación individual para que sea un juego un poco más rápido
* Como usuario espero poder crear una partida de aprobación colectiva, con el fin de poder tener una partida más entretenida
* Como usuario espero que la partida cargue correctamente, para que no hayan confusiones al jugar.
* Como usuario espero que en cada oleada los estudiantes evolucionen, para así tener una partida más entretenida y retadora.
* Como usuario espero que cargue correctamente la oleada de estudiantes, para que no hayan confusiones.
* Como usuario espero que se puedan colocar cursos (torres) en la zona de validación, para que así sea más entretenido.
* Como usuario espero que se puedan quitar cursos de la zona de validación, y recuperar la mitad de su coste, para así tener partidas más dinámicas..
* Como usuario espero que los cursos realicen una evaluación correcta a cada estudiante para que haya una buena interacción entre las partes del juego.
* Como usuario espero poder ver las estadísticas del juego actual, para poder ver el estado actual del juego.
* Como usuario espero que se pueda hacer upgrade a los cursos, para así mejorar la eficacia en oleadas más altas.
* Como usuario espero que los estudiantes (zombies) busquen la ruta más corta al objetivo, para así tener partidas más entretenidas.
* Como usuario espero que haya un servidor de evolucionador universal, con el fin de que genere de manera correcta cada generación de estudiantes

### Distribución de historias de usuario por criticalidad
![](https://github.com/paola0298/CEvsEstudiantes/blob/master/Documentacion/DeepinScreenshot_select-area_20191026160745.png)

### Descomposición de historias de usuario en tareas
* Como usuario espero que haya un menú sencillo para poder seleccionar el modo de juego.
   * Creación de ventana inicial para seleccionar el modo de juego. P
   * Mostrar la ventana de juego principal. P
* Como usuario espero poder crear una partida de aprobación individual para que sea un juego un poco más rápido.
   * Creación del modo de juego “aprobación individual”. M
   * Creación de la ventana de juego principal. M 
* Como usuario espero poder crear una partida de aprobación colectiva, con el fin de poder tener una partida más entretenida.
   * Creación del modo de juego “aprobación colectiva”. P
* Como usuario espero que la partida cargue correctamente, para que no hayan confusiones al jugar.
   * Cargar clases necesarias para el juego. M
   * Cargar recursos necesarios para el juego. M
   * Inicializar la partida con el modo de juego seleccionado. P
   * Cargar el algoritmo genético para la generación de oleadas de estudiantes. P
* Como usuario espero que en cada oleada los estudiantes evolucionen, para así tener una partida más entretenida y retadora.
   * Creación del algoritmo genético para la generación de oleadas de estudiantes. M
   * Creación de la clase base de estudiante. P
* Como usuario espero que cargue correctamente la oleada de estudiantes, para que no hayan confusiones.
   * Lanzar la oleada inicial al cargar la partida. M
   * Lanzar las siguientes oleadas cada cierto intervalo de tiempo. M
* Como usuario espero que se puedan colocar cursos (torres) en la zona de validación, para que así sea más entretenido.
   * Mostrar el campo (cuadrícula) de juego. P
   * Permitir insertar cursos (torres) a la cuadrícula. P
   * Creación de la clase base de curso. M
* Como usuario espero que se puedan quitar cursos de la zona de validación, y recuperar la mitad de su coste, para así tener partidas más dinámicas.
   * Permitir eliminar cursos colocados. M 
* Como usuario espero que los cursos realicen una evaluación correcta a cada estudiante para que haya una buena interacción entre las partes del juego.
   * Balancear el nivel de los cursos con el nivel de los estudiantes. P
* Como usuario espero poder ver las estadísticas del juego actual, para poder ver el estado actual del juego.
   * Mostrar la generación actual. M
   * Mostrar los atributos de cada estudiante de la oleada. P
   * Mostrar estadísticas del algoritmo genético. P
* Como usuario espero que se pueda hacer upgrade a los cursos, para así mejorar la eficacia en oleadas más altas.
   * Permitir hacer upgrade a los cursos (torres). M
   * Mejorar los atributos de los cursos en cada upgrade. M
* Como usuario espero que los estudiantes (zombies) busquen la ruta más corta al objetivo, para así tener partidas más entretenidas.
   * Implementación del backtracking para seguir la ruta más corta. P
   * Implementación del algoritmo A* para un número reducido de estudiantes por oleada. M
* Como usuario espero que haya un servidor de evolucionador universal, con el fin de que genere de manera correcta cada generación de estudiantes

### Asignación de tareas a cada miembro del equipo
* Marlon
   * Creación del modo de juego “aprobación individual”. M
   * Creación de la ventana de juego principal. M 
   * Cargar clases necesarias para el juego. M
   * Cargar recursos necesarios para el juego. M
   * Creación del algoritmo genético para la generación de oleadas de estudiantes. M
   * Lanzar la oleada inicial al cargar la partida. M
   * Lanzar las siguientes oleadas cada cierto intervalo de tiempo. M
   * Creación de la clase base de curso. M
   * Permitir eliminar cursos colocados. M 
   * Mostrar la generación actual. M
   * Permitir hacer upgrade a los cursos (torres). M
   * Mejorar los atributos de los cursos en cada upgrade. M
   * Implementación del algoritmo A* para un número reducido de estudiantes por oleada. M

* Paola
   * Creación de ventana inicial para seleccionar el modo de juego. P
   * Mostrar la ventana de juego principal. P
   * Creación del modo de juego “aprobación colectiva”. P
   * Inicializar la partida con el modo de juego seleccionado. P
   * Cargar el algoritmo genético para la generación de oleadas de estudiantes. P
   * Creación de la clase base de estudiante. P
   * Mostrar el campo (cuadrícula) de juego. P
   * Permitir insertar cursos (torres) a la cuadrícula. P
   * Balancear el nivel de los cursos con el nivel de los estudiantes. P
   * Mostrar los atributos de cada estudiante de la oleada. P
   * Mostrar estadísticas del algoritmo genético. P
   * Implementación del backtracking para seguir la ruta más corta. P

## Diagrama de clases

## Descripción de las estructuras de datos desarrolladas
En esta tarea programada se hizo uso de las estructuras de datos que provee el lenguaje C++, como es el array y el vector.

## Descripción detallada de los algoritmos desarrollados
Se desarrollo el algoritmo de A* para que sea utilizado por el 10% de los estudiantes por cada ola, así como también se desarrolló el algoritmo de Backtracking, para que sea utilizado por el resto de los estudiantes.
También se desarrolló un algoritmo genético para ir evolucionando los estudiantes en sus diferentes atributos.

## Problemas encontrados en forma de bugs de github
Ver en el repositorio la pestaña Issues.