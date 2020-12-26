# Descripción del sistema

# Visión global del proceso de desarrollo

Nuestro proyecto está formado por los subsistemas de censo, post-procesado y votaciones. Inicialmente cabe destacar, como visión global del proyecto entero del equipo Zumeta, el trabajo en equipo y la organización por parte de todos los miembros que conforman los distintos subgrupos del equipo. 

Lo primero de todo fue crear un grupo de Whatsapp para los equipos y poder mantenernos, así, en contacto continuo. Debido a la necesidad de una buena coordinación por parte de los tres grupos decidimos empezar por determinar una organización interna que nos ayudase a tomar decisiones de una manera eficaz y rápida. Por ello, cada grupo nombró dos representantes que asistirían a las reuniones generales y tomarían las decisiones comunes. Algunas de estas decisiones pueden ser, por ejemplo, el uso de un repositorio compartido por todos los grupos, la creación de la rama Develop para proteger la rama Máster y, también, seguir la misma nomenclatura todos para la creación de las ramas correspondientes a cada equipo, es decir, hacer uso de una metodología de trabajo sistemática, asegurando orden y un mejor avance. 

Estas reuniones mencionadas anteriormente se llevaban a cabo a través del servidor de Discord creado para el desarrollo de nuestro sistema. Éste cuenta con tres canales de voz y de texto diferentes para cada equipo y un canal de voz y de texto general para la información común. 
Además, cada subgrupo cuenta con su tablero de proyecto en GitHub y se organiza de forma interna como considera oportuno de cara al reparto de tareas y creación de columnas de trabajo. La wiki del repositorio también queda dividida en nueve páginas, tres de cada grupo correspondientes a Home, documentación y diario de equipo.

La forma de trabajar en común ha consistido en la creación de una rama develop a partir de la rama master para realizar todos los cambios sobre ella y así proteger la rama principal. Además, en GitHub se aplicó la regla de que nadie podría realizar un push sobre la rama master, evitando cualquier conflicto o equivocación. Una vez que cada grupo hubiera realizado sus correspondientes tareas de implementación, nos reuniríamos para unir en la rama master todos estos cambios desde las ramas creadas para cada grupo a partir de la rama develop.

Una vez que cada equipo ha completado sus correspondientes implementaciones en sus respectivas ramas, estas se revisan en común con los representantes de cada grupo y se unen a la rama develop. Cuando todo está unido a la rama develop y se ha comprobado que no surge ningún tipo de conflicto, se prueba la funcionalidad completa del sistema y se ejecutan todas las pruebas que se han ido desarrollando por parte de cada miembro. Si todo va bien, el último paso cosiste en unir esta rama a la principal (la rama master).

Pasando, ahora, a la organización interna del equipo de censo, habría que destacar el hecho de haber trabajado anteriormente como grupo en otras asignaturas y que conocemos las aptitudes de cada uno y la manera de trabajar que se sigue siempre como equipo. 

Tras esto, pasamos a describir en profundidad la metodología de trabajo de nuestro equipo.

Se concierta al inicio de cada sprint una reunión de planificación, en la que se especifican las tareas a realizar a lo largo de todo el intervalo de tiempo que dura el sprint. Una vez quedan determinadas las tareas, se marca el nivel de dificultad de cada una a criterio del equipo haciendo uso de las herramientas que ofrece GitHub como son, en este caso, las etiquetas (labels). El nivel de dificultad marcado nos ayuda a realizar un reparto equitativo de tareas entre todos los miembros, para que, si, por ejemplo, una primera persona cuenta con una tarea de dificultad 2 (mayor) y una segunda con una de dificultad 1 (menor), si queda por repartir una tarea de dificultad 1, sea asignada a la segunda, quedando una persona con una tarea que requerirá más tiempo o esfuerzo y la otra con dos más sencillas. Finalmente, una vez se hayan repartido todas las tareas, se establecen milestones con las fechas límites para cada parte, tanto funcionalidad como documentación. 

Al final de la iteración, se convoca una reunión de revisión para revisar todo el trabajo realizado por cada miembro y unir cada parte. Esta reunión suele ser más larga que la reunión de planificación, puesto que se revisa, paso a paso, cada tarea realizada y una vez comprobado que se ha completado con eficacia, se cierra en GitHub.

En nuestro caso, se le ha otorgado el cargo de Project manager a Antonio Germán Márquez Trujillo. Sin embargo, hemos considerado que la asistencia a las reuniones globales puede ser atendida por cualquier miembro que esté disponible en ese momento, ya que consideramos que todo el grupo cuenta con las aptitudes necesarias para tomar decisiones importantes en algún punto del proyecto y nos mantenemos en constante comunicación.

Además, el reparto de funcionalidades no se ha realizado de manera aleatoria como el de documentación. En este caso, cada pareja de trabajo estimó la preferencia entre las distintas opciones, y se asignaron atendiendo a dichas preferencias, para que todos trabajáramos en algo que realmente nos llamaba la atención.

Por último, se procede a poner un ejemplo del protocolo seguido para la realización de un cambio propuesto para el sistema y cómo se ha abordado durante todo el ciclo hasta completar dicha funcionalidad.

Como hemos especificado anteriormente, el primer paso consiste en estipular la tarea en el tablero de GitHub y asignarla a sus correspondientes miembros. Una vez hecho esto, los responsables de dicha tarea comienzan a investigar el código necesario y relacionado con ella. La investigación es la parte más importante de este ciclo, puesto que hasta que no se tiene claro qué hay que hacer y cómo se debe hacer, no se puede empezar a realizar dicho incremento. Posteriormente viene la parte de realización de código y sus correspondientes pruebas. Puede que no sea la parte más importante, pero si puede ser la parte más costosa y en la que se dedica más tiempo, ya que, aunque se tenga conocimiento del código y un buen manejo del proyecto, hay que enfrentarse a los posibles errores que puedan surgir y solucionarlos, además de conseguir que el sistema cumpla con los requisitos que implica la tarea. 

Una vez se ha conseguido todo esto, se realiza una ‘pull request’ de la rama correspondiente a la rama develop, después del push necesario. Esta pull es revisada por una pareja ajena a la implementación en cuestión, que pueda aportar un análisis objetivo del trabajo completado por los compañeros del grupo, asegurando, por tanto, que todo está correcto y se puede unir confiando en el código. Tras esto, se realiza el merge de la rama que corresponde a la issue en la rama que pertenece al trabajo del grupo respectivo. Todo este proceso conlleva que los responsables de esta tarea muevan en el tablero la issue entre las correspondientes columnas, que son To do, In progress, Review y Done, atendiendo al estado en el que se encuentre en cada momento. Solo una vez que la tarea es revisada y unida, se cierra y se mueve automáticamente a la columna Done.



# Gestión de liberaciones, despliegue y entregas
## Gestión de liberaciones

## Gestión de despliegue

## Gestión de entregas
El Project Manager será el encargado de realizar las entregas pertinentes a través de la plataforma de Enseñanza Virtual en las fechas especificadas en este apartado. Todas las entregas deben incluir el avance en el desarrollo del producto junto a su correspondiente documentación.
Desde el comienzo del desarrollo del producto hasta conseguir su version final, se han de realizar cinco entregas:
* **M0 (30 octubre 2020):** en la primera de las entregas el equipo se ha de registrar en la plataforma de la asignatura de modo que se asigne un tutor de proyecto.
* **M1 (6 noviembre 2020):** esta entrega debe componerse del “Acta fundacional” en la que el equipo establece los acuerdos que van a guiar a los desarrolladores en el proceso, además de un video que muestre el sistema Decide esté instalado en el equipo, desplegado y pasando todas las pruebas realizadas. 
* **M2 (7 enero 2021):** se debe elegir una franja horaria en la que se realizará una defensa del proyecto. Esto es un simple seguimiento del trabajo realizado por lo que no debe estar completo pero sí al menos haber desarrollado el 80% del trabajo final. De este modo, el equipo tendrá constancia de cuáles son los cambios que se tienen que realizar en caso de que haya alguno.
* **M3 (18-29 enero 2020):** tras elegir una fecha en el horario del tutor asignado, se realiza la defensa final del proyecto completado al 100% y desplegado en la nube. Esta defensa se realizará frente al tutor el cual puede realizar cualquier tipo de pregunta sobre el sistema que los desarrolladores deben contestar de manera correcta.
* **M4 (5 febrero 2021):**  este día tienen lugar las mejoras del proyecto. En caso de no superar los requisitos mínimos del desarrollo del proyecto o querer mejorar este, se realizan ciertas mejoras en él de acuerdo a que los desarrolladores entreguen un producto de mejor calidad que el entregado en el M3.