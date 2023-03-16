## Cómo acceder y ver tus tareas
Lo primero que tenemos que saber es qué tareas se nos han asignado. Para ello, una vez loggeados, pinchamos en el símbolo del gatito arriba a la izquierda en la pantalla, y se nos abrirá nuestra pantalla principal:

> ![image](https://user-images.githubusercontent.com/106676148/225614786-017849d2-f389-449b-b718-a39740e185f7.png)

En esa pantalla, a la izquierda, justo debajo del símbolo que acabamos de pinchar, nos aparecerá una lista con nuestros repositorios, y a los que tenemos acceso, como se puede ver en la imagen anterior. De esa lista, tenemos que pinchar en el que pone `Mel-Gr/DAW-Entornos-P10-Carol`, lo que nos llevará a la página principal del repositorio.

Otra alternativa para acceder sería meterse en el perfil de Mel-Gr y luego pinchar en repositorios, y luego en el repositorio `DAW-Entornos-P10-Carol`. Tambien podemos acceder al repositorio pinchando [aquí](Mel-Gr/DAW-Entornos-P10-Carol)

### Ver las tareas
Una vez hemos accedido al repositorio, veremos una página así:

> ![image](https://user-images.githubusercontent.com/106676148/225616971-b146b9c2-3c5b-4442-980e-faf32437bc80.png)

Esta es la página principal del repositorio, en la que tenemos un menú con 4 pestañas importantes para nuestro proyecto (marcadas en rojo). En la pestaña de `Code` tenemos las carpetas y ficheros del código, en la pestaña `Issues` tenemos las diferentes tareas a completar para el proyecto, en la pestaña `Project` tenemos el tablero Kanban con diferentes apartados para ver cómo avanza el proyecto, y en la pestaña `Wiki` tenemos, entre otras cosas, esta guía.

Para poder ver qué tareas tenemos asignadas y cuáles pendientes, tenemos que pinchar o bien en `Project` o bien en `Issues`. En este caso vamos a empezar por ver la pestaña `Project`. Cuando pinchemos en esta pestaña nos aparecerá un proyecto, y al pinchar en él, podremos acceder al tablero Kanban. En esta tablero, tenemos 4 columnas:

* To do: En esta columna están todas las tareas que quedan por hacer. En cada una de las tareas podemos ver a quién está asignada, ya que aparece su foto de perfil en ella.
* In porgress: En esta columna estarán todas las tareas en las que se esté trabajando en ese momento. Es muy importante **MOVER LAS TAREAS A ESTA COLUMNA** cuando se empiecen.
* Problemas: Si se encuentra algún problema con el código que no se sepa resolver, se moverá la tarea a esta columna para que la coordinadora pueda revisar el problema y si es necesario ayudar con el código para resolver dicho problema.
* Done: En esta columna estarán las tareas terminadas y cerradas (más adelante veremos cómo cerrarlas). Una vez completas y cierras una tarea, automáticamente GitHub la mueve a esta columna. Si por algún motivo no la ha movido, **HABRÁ QUE MOVER A ESTA COLUMNA TODAS LAS TAREAS COMPLETADAS**, junto con un pequeño comentario sobre la misma.

***

## Cómo trabajar en el proyecto
Como sabemos, nunca se debe trabajar sobre la rama master ni la rama dev. Para trabajar, debemos crear una nueva rama partiendo de la rama dev. ¿Cómo hacemos esto? Nos vamos a la pestaña `Issues` y allí veremos una lista de todas las tareas. Seleccionamos la tarea en la que queremos trabajar (de entre las que tenemos asignadas) y pinchamos en ella. Podremos ver una pantalla así:

> ![image](https://user-images.githubusercontent.com/106676148/225620944-0cf1d7bf-f306-4a45-8fa4-1fcfb3aa323f.png)

En esta pantalla podemos distinguir una parte principal y una barra lateral en la derecha. En la parte principal (marcada en verde), podemos ver lo que se ha hecho en esa tarea. En la barra lateral derecha podemos ver a quién está asignada (en rojo), y más abajo vemos que pone "crear rama" (marcado en azul). Para crear una rama y poder trabajar en esa tarea, tenemos que pinchar en ese enlace.

Cuando lo hagamos, veremos que se nos abre una ventanita con el siguiente contenido:

> ![image](https://user-images.githubusercontent.com/106676148/225621887-410e80a5-f580-49b7-afd2-f599c1d08d8c.png)

Es muy importante que antes de crear la rama, _**cambiemos la rama de la que sale**_, que por defecto es main, a dev.

> ![image](https://user-images.githubusercontent.com/106676148/225622134-57145e43-5ef6-4be6-a546-42eb4386506a.png)

Una vez le demos a "Create branch" ya tendremos nuestra rama creada. Para poder acceder a ella, tendremos que ir a la pestaña de `Code` y seleccionar la rama que hemos creado. Cuando importemos el trabajo a eclipse, podremos trabajar desde esta rama. [[Tutorial de eclipse y git](https://github.com/utnfrrojava/eclipse-git-tutorial)]




