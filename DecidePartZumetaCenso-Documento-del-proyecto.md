# Descripción del sistema
El sistema está desarrollado sobre el proyecto Decide basado en "agora-voting" a partir del proyecto en GitHub https://github.com/wadobo/decide/.
Decide es una plataforma electrónica de voto con voto seguro y criptográficamente seguro punto a punto. La funcionalidad principal del sistema general es que una serie de usuarios sean registrados en este y puedan realizar su voto en las votaciones que han sido creadas y están censados, posteriormente estos votos serán tratados de forma que se reflejen los resultados de cada una de estas votaciones de manera anónima.

Todas las acciones son desarrolladas en cada uno de los ocho subsistemas de los que se compone (autenticación, censo, votaciones, cabina de votación, almacenamiento de votos, recuento, postprocesado y visualización de resultados). Los subsistemas son más o menos independientes entre sí y estos se interconectan a través de una API general.
Decide está desarrollado en Django sobre un entorno virtual de Python, lenguaje utilizado en el sistema, utilizando para la gestión de la base de datos PostgreSQL.
Los módulos de los que se compone Decide y con los que trabajan los subsistemas son:
* base: contiene las funcionalidades básicas
* auth: gestiona la autenticación de los usuarios (votantes) a través de un login.
* census: almacena qué usuario puede votar en una determinada votación.
* voting: define las votaciones con sus respectivas preguntas.
* booth: es la cabina donde el votante censado emite su voto.
* mixnet: es el módulo encargado de la anonimación (encriptación) del voto emitido.
* store: almacenamiento de los votos una vez cifrados.
* postproc: encargado del recuento de los resultados de los votos almacenados aplicando a su vez las reglas necesarias para el procesado de estos.
* visualizer: es el módulo que ofrece la visualización de los resultados de las votaciones.

El equipo "decide-part-zumeta" está compuesto por tres subgrupos los cuales trabajan el incremento funcional de los subsistemas votaciones, censo y postprocesado. El objetivo que se ha de conseguir con el desarrollo de este proyecto es realizar una serie de incrementos funcionales sobre cada uno de los sistemas, que finalmente serán integrados entre ellos permitiendo así la comunicación entre estos tres subsistemas.

Se ha elegido esta integración debido a que los tres sistemas se complementan a la hora de la utilización del sistema por parte de los usuarios. En primer lugar, el subsistema de votaciones permitirá al administrador crear las respectivas votaciones con las preguntas pertinentes para cada una de ellas, posteriormente los votantes son censados de manera que se les permita realizar un voto sobre ellas, una vez son censados y han realizado los votos, el subsistema de postprocesado se encarga de procesar los votos de todos los usuarios y aplicar las reglas pertinentes para conseguir un resultado que permita valorar el resultado de esta votación.
Cada uno de los subgrupos se encarga del incremento de funcionalidades de su subsistema. En este documento en concreto, se detallará el trabajo realizado por parte del subgrupo "decide-part-zumeta-censo" en el subsistema de censo de la plataforma.
El subsistema del censo se encarga de almacenar quién puede votar o ha votado en las votaciones existentes en la base de datos del sistema de manera que se pueda así controlar el acceso de los usuarios de la plataforma a cada una de las votaciones trabajando con los datos proporcionados tanto por la votación como por los de los usuarios que se les permite votar. Es decir, un usuario que no esté censado en la votación, aunque tenga acceso al sistema, no podrá realizar ninguna acción sobre dicha votación.
Sobre el subsistema de censo ha realizado los siguientes cambios:
* Frontend de administración de censo: ...
* Grupos de censo para filtrado y agrupar: para este incremento funcional, ha sido necesario añadir dos propiedades al modelo de censo las cuales son mostradas tanto en el listado como en los detalles del censo: fecha en la que se ha creado el censo y la adscripción de este. En este cambio se ha modificado el único filtro con el que contaba el censo en el proyecto base, en vez de utilizar los id de las votaciones se utilizan los nombres de estas de manera que el filtrado es mucho más visual y no es necesario conocer cada uno de los id de las votaciones. Además se ha añadido filtrados a partir del nombre del votante, por la pregunta de la votación, por la fecha de creación del censo y por la adscripción. En cuanto al agrupado, los censos forman grupos según los votantes y según las votaciones que lo componen. Es decir, se formarán grupos de censos que compartan un mismo votante o votación además de grupos en los que se almacenan censos que han sido realizados en un mismo centro de adscripción o en un determinado periodo de tiempo. De esta manera, los censos creados pueden ser diferenciados de una manera más fácil para el administrador.
* Importación de censo desde excel: ...
* Exportación de censo: ...
* Reutilización de censo entre diferentes votaciones:...

Todos los cambios detallados anteriormente se encuentran en el módulo de censo, ninguno de los otros módulos han sido modificados.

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


# Gestión de incidencias
El proceso de gestión de incidencias pasa primero por identificar qué tipo de incidencia es, una vez identificada esta seguirá de manera homogénea una plantilla hasta su resolución, donde pasará por una serie de estados, se le asignará un rol específico y una prioridad que dependerá de varios factores.
Podríamos clasificar las incidencias en internas y externas.

## Forma de gestionar incidencias internas
Las incidencias internas son las ocurridas dentro de nuestro equipo de desarrollo acometidas por las personas que lo conformamos. Dado el caso de que un miembro del equipo encuentre un problema en el código fuente de nuestro subsistema este seguirá el siguiente proceso para gestionar esa incidencia de forma segura y eficiente:
* 1. Un miembro descubre un fallo dentro del proyecto en cualquier tipo de situación, como es de nuestro propio subsistema esta incidencia se cataloga como interna, por lo tanto:
** 1.1.Se debe informar del error encontrado, su posición aproximada en el código o concreta si se pudiese (clase, método, línea, …) y a ser posible la traza del error que se haya imprimido en la consola o terminal. Mediante los canales disponibles para el equipo de nuestro subsistema (WhatsApp o Discord).

# Gestión de liberaciones, despliegue y entregas
## Gestión de liberaciones

## Gestión de despliegue

## Gestión de entregas
El Project Manager será el encargado de realizar las entregas pertinentes a través de la plataforma de Enseñanza Virtual en las fechas especificadas en este apartado, así como el registro del grupo en la plataforma especificada por los profesores para las defensas de este mismo proyecto. Todas las entregas deben incluir el avance en el desarrollo del producto junto a su correspondiente documentación y las actas de reuniones del diario de equipo. Los documentos serán entregados en la wiki del repositorio en GitHub del sistema del equipo “decide-part-zumeta”.
Desde el comienzo del desarrollo del producto hasta conseguir su versión final, se han de realizar cinco entregas en las fechas especificadas:
    • M0 (30 octubre 2020): en la primera de las entregas el equipo se ha de registrar en la plataforma de la asignatura de modo que se asigne un tutor de proyecto.
* M1 (6 noviembre 2020): esta entrega debe componerse del “Acta fundacional” en la que el equipo establece los acuerdos que van a guiar a los desarrolladores en el proceso, además de un vídeo que muestre el sistema Decide esté instalado en el equipo, desplegado y pasando todas las pruebas realizadas. Por último, el equipo debe haber decidido cual es el subsistema sobre el que va a trabajar y realizar los incrementos pertinentes.
* M2 (7 enero 2021): en el intervalo del 22 de diciembre al 1 de enero el Project Manager debe elegir una franja horaria en la que se realizará una defensa del proyecto en los horarios disponibles del tutor asignado en la primera de las entregas. Esto es un simple seguimiento del trabajo realizado por lo que no debe estar completo pero sí al menos haber desarrollado el 80% del trabajo final. De este modo, el equipo tendrá constancia de cuáles son los cambios que se tienen que realizar en caso de que haya alguno y conocer si el avance realizado por parte del equipo es el esperado.
* M3 (18-29 enero 2020): tras elegir una fecha en el horario disponible del tutor asignado en el intervalo del 11 de enero hasta el 14 de enero, se realiza la defensa final del proyecto completado al 100% y desplegado en la nube. Una vez realizada la entrega, no se podrá modificar nada sobre el proyecto. La defensa se realizará frente al tutor el cual puede realizar cualquier tipo de pregunta sobre el sistema que los desarrolladores deben contestar de manera correcta. Cada uno de los integrantes deberá tener en su máquina el sistema operativo y preparado para realizar las pruebas pertinentes.
* M4 (5 febrero 2021): este día tienen lugar las mejoras del proyecto, que coincide con la fecha de convocatoria oficial de febrero. En caso de no superar los requisitos mínimos del desarrollo del proyecto en la entrega anterior o querer mejorar este, se realizan ciertas mejoras en él de acuerdo a que los desarrolladores entreguen un producto de mejor calidad que el entregado en el M3.