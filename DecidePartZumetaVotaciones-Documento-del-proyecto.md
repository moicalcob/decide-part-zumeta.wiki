 _   _       _             _                       
| | | |     | |           (_)                      
| | | | ___ | |_ __ _  ___ _  ___  _ __   ___  ___ 
| | | |/ _ \| __/ _` |/ __| |/ _ \| '_ \ / _ \/ __|
\ \_/ / (_) | || (_| | (__| | (_) | | | |  __/\__ \
 \___/ \___/ \__\__,_|\___|_|\___/|_| |_|\___||___/

## Indice
* [¿Quienes somos?](#decide-part-zumeta-votaciones)
* [Miembros del equipo](#miembros-del-equipo-en-orden-alfabético-según-apellido-escala-de-1-al-10-con-el-esfuerzo-hecho-en-el-proyecto-10-mayor-implicación-1-menor-implicación)
* [Enlaces de interés](#enlaces-de-interés)
* [Resumen-ejecutivo](#resumen-ejecutivo)
* [Visión global del proceso de desarrollo](#visión-global-del-proceso-de-desarrollo)
* [Entorno de desarollo](#entorno-de-desarollo)
* [Gestión de incidencias](#gestión-de-incidencias)
* [Gestión del código fuente](#gestión-del-código-fuente)
* [Gestión de liberaciones, despliegue y entregas](#gestión-de-liberaciones-despliegue-y-entregas)
* [Gestión de la construcción e integración continua](#gestión-de-la-construcción-e-integración-continua)
# Decide-part-zumeta-Votaciones

    grupo 2 
    Curso escolar: 2020/2021
    Asignatura: Evolución y gestión de la configuración
    Milestone en el que se entrega la documentación: M3/M4

##  Miembros del equipo (en orden alfabético según apellido): escala de 1 al 10 con el esfuerzo hecho en el proyecto (10 mayor implicación, 1 menor implicación)

    Delgado Serrano, Jose
    Fernández Manzano, Antonio
    González Díaz, Alejandro
    Hu, Chao
    Padilla Molina, Pedro
    Rodríguez Vidosa, Luis

### **Enlaces de interés:**
    sistema desplegado

##  **Resumen ejecutivo** 


| Miembro del equipo | Horas | Commits | LoC | Test | Issues |Incremento|
| ------------- | -----------|----------- | ----------- |----------- | ----------- |----------- |
| Delgado Serrano, Jose |X | X  | X  | X | X  |X  |
| Fernández Manzano, Antonio | X  | X  | X  | X | X  |X |
|  González Díaz, Alejandro | X  |X | X | X | X |X  |
|   Hu, Chao  | X  |X | X  | X  | X  |X  |
| Padilla Molina, Pedro | X | X | X  | X  |X |X  |
| Rodríguez Vidosa, Luis  |X  | X  | X | X| X  |X  |

## Visión global del proceso de desarrollo

Antes de empezar el proyecto tuvimos que crear dos grupos de la aplicación “WhatsApp” para la comunicación de los diferentes miembros que formamos el proyecto. El primer grupo era para discutir y comunicarse entre los diferentes equipos que constituían el proyecto, por lo que en este grupo estaban todos los integrantes de todos los equipos. Mientras que, en el segundo grupo sólo estaban los integrantes de nuestro equipo (decide-part-zumeta-votaciones) donde principalmente se debatían los problemas surgidos en el transcurso o se planificaba las diferentes fechas para realizar reuniones y revisiones.

Para realizar las reuniones y revisiones mencionadas anteriormente, se creó un servidor común para todos los miembros en la plataforma “Discord” y de allí se dividieron en un canal general para todos los miembros y otros tres canales donde cada uno pertenecería al canal de su equipo. Una vez dentro del canal es donde se realizaban las reuniones y actividades en conjunto. Para una organización más eficiente y organizada, se propuso la idea de escoger dos representantes por cada equipo ya que era muy difícil conseguir que todos los miembros estuvieran disponibles en la misma franja horaria y aunque se diera el caso, organizar una reunión con tantas personas es más fácil pisarse unos con otros y sería contraproducente. En caso de que alguno más quisiera estar en la reunión grupal, podría estar, pero cumpliría más la función de oyente.

Todos los miembros del equipo debíamos tener una configuración similar para trabajar en el mismo proyecto. Los miembros del equipo podían optar por diferentes opciones, la más recomendable y eficiente es partir de un sistema operativo Linux, otra opción muy acertada sería utilizar el subsistema de Windows para Linux, y por última opción se podría instalar una máquina virtual básica para el proyecto.

Para una buena integración con los diferentes equipos y mantener todos los miembros una misma estructura, se contempló una metodología basada en GitFlow. Donde existen dos ramas principales (master y develop), a partir de develop nos creamos una rama para cada equipo el cual en nuestro caso llamamos “decide-part-zumeta-votaciones” y a partir de allí se crearon las ramas a los correspondientes incrementos propuestos.

Una vez se contempla un posible incremento primero se identifica y se documenta como una “issue” del proyecto para que se quede reflejado, se diferencian entre sí dado que algunas tienen dependencias entre ellas o entre otros equipos. El cambio se le asignaría a uno o varios miembros del grupo y se establecería una fecha límite. Esta fecha puede variar dependiendo de su prioridad, es decir, si el cambio tiene dependencias con otras tareas también va a tener más prioridad y una fecha límite más cercana.

El cambio siempre es debatido y aprobado por los miembros del equipo antes de entrar en la fase de implementación. En esta fase es cuando se realizan los cambios pertinentes al código de las ramas predefinidas, una vez acabada se realizan tests sobre el código donde se comprueba que el incremento realizado cumple su función y no genera errores a la hora de ejecutar la aplicación. Después de comprobarlo todo se mergea la rama, donde se han ejercido los cambios, con la rama “decide-part-zumeta-votaciones” y a partir de ella se mergea con la rama “develop” del trabajo. A continuación, ya se seguiría la metodología de GitFLow. 


##  **Entorno de desarollo** 
Debido a que cada miembro del equipo trabaja con sus propios medios tenemos varios entornos de desarrollo diferente, todos ellos cuenta con Python. Por ello usamos : WSL2, Linux nativo y maquina virtual básica con putty. 

### **-WSL2**
Es un entorno que usan los miembros Jose Delgado y Chao Hu.

Para instalarlo tenemos que seguir los pasos del siguiente post de Microsoft https://docs.microsoft.com/es-es/windows/wsl/install-win10. También deberemos descargarnos desde la tienda de Microsoft la versión de Ubuntu deseada, en este caso hemos elegido Ubuntu 20.04 LTS, desde aquí https://www.microsoft.com/en-us/p/ubuntu-2004-lts/9n6svws3rx71?activetab=pivot:overviewtab. Todo esto también nos lo explican en el primer post de Microsoft 

Lo primero que tendremos que hacer es descargar [VisualCode](https://code.visualstudio.com/download). Una vez lo tengamos, instalamos la extensiones como el interprete de python además de aquellas que suelas utilizar por comodidad. En la esquina derecha de VsCode nos saldrá la opción de abrir el entorno de WSL2 y VsCode prepara el entorno para su correcto funcionamiento.

Nos dirigimos al directorio raíz y creamos una carpeta para meter el proyecto. Dentro de esa carpeta hacemos `git clone https://github.com/marcascal2/decide-part-zumeta.git`.

Una vez aquí podemos crear el entorno virtual de Python, version-3.6, con el comando `python3 -m venv enviorement_name` y posteriormente lo lanzamos con `source enviorement_name/bin/activate`. A continuación buscamos el archivo requeriments.txt y pasamos a instalarlo con `pip3 install -r requeriments.txt`.

Cuando tengamos el entorno configurado necesitaremos la base de datos, para ello usaremos postgresSQ. Primero iniciamos el servidor con `sudo service postgresql start`, entramos en él con `sudo -su postgres` y creamos tanto la base de datos,`psql -c "create database decide owner decide"`, como el super usuario `psql -c "create user decide with password 'decide'"`.

Finalmente con todo listo hacemos la migración para preparar la base datos, para ellos vamos a la carpeta decide y ejecutamos `./manage.py migrate` y  lanzamos el proyecto con `./manage.py runserver`.

### **-Linux Nativo**
Es un entorno que usan los miembros Antonio Fernández, Luis Rodríguez Vidosa, Alejandro González Díaz

Para ello contamos con el sistema por defecto es Linux, en este caso ha sido la versión 20.04.1 LTS. Creamos una carpeta donde mejor nos convenga y dentro hacemos `git clone https://github.com/marcascal2/decide-part-zumeta.git`.

 Una vez aquí podemos crear el entorno virtual de  Python, version-3.6, con el comando `python3 -m venv enviorement_name` y posteriormente lo lanzamos con `source enviorement_name/bin/activate`. A continuación buscamos el archivo requeriments.txt y pasamos a instalarlo con `pip3 install -r requeriments.txt`.

Cuando tengamos el entorno configurado necesitaremos la base de datos, para ello usaremos postgresSQ. Primero iniciamos el servidor con `sudo service postgresql start`, entramos en él con `sudo -su postgres` y creamos tanto la base de datos,`psql -c "create database decide owner decide"`, como el super usuario `psql -c "create user decide with password 'decide'"`.

Finalmente con todo listo hacemos la migración para preparar la base datos, para ellos vamos a la carpeta decide y ejecutamos `./manage.py migrate` y  lanzamos el proyecto con `./manage.py runserver`.

### **-Maquina virtual básica con putty**
Este entorno de desarrollo ha sido usado por el miembro Pedro Padilla.

Para este entorno hemos requerido de maquinas virtuales, que en nuestro caso a sido gracias VirtualBox, con putty y una carpeta compartida. Primero instalamos [VirtualBox](https://www.virtualbox.org/) con la versión 6.0, también necesitaremos la imagen del sistema que en este caso será [Ubuntu 20.04 server](https://ubuntu.com/download/server). Con todo esto preparado creamos una máquina virtual en VirtualBox con al menos un 1GB de RAM y 20GB de almacenamiento, pasamos a añadirle la unidad óptica de Ubuntu y dejamos marcada la opción de instalar un servidor openSHH.

A continuación descargamos [Putty](https://www.putty.org/), abrimos la configuración de puertos de VirtualBox donde abriremos el puerto SHH y el 8000 para posteriormente desplegar decide. Desde Putty ingresamos la configuración Host: localhost y Port:"pondremos el puerto SHH".

Por último pasamos a compartir una carpeta con la máquina virtual. Desde VirtualBox habilitamos esta opción y creamos esa carpeta, despues desde la maquina con SHH ejecutamos los siguientes comandos `sudo apt-get update`, `sudo apt-get install virtualbox-guest-dkms`, `sudo apt-get install virtualbox-guest-utils` y añadimos el usuario `usermod -aG vboxsf username`. Finalmente reiniciamos y ya todo debería funcionar, ahora todo cambio realizado se verá reflejado en ambos lados.

Ahora pasamos a usar [VisualCode](https://code.visualstudio.com/download) donde abriremos la carpeta compartida con la maquina virtual donde ya podremos realizar nuestras modificaciones.

Una veza ahí nos dirigimos al directorio raíz y creamos una carpeta para meter el proyecto. Dentro de esa carpeta hacemos `git clone https://github.com/marcascal2/decide-part-zumeta.git`.

Una vez aquí podemos crear el entorno virtual de Python, version-3.6, con el comando `python3 -m venv enviorement_name` y posteriormente lo lanzamos con `source enviorement_name/bin/activate`. A continuación buscamos el archivo requeriments.txt y pasamos a instalarlo con `pip3 install -r requeriments.txt`.

Cuando tengamos el entorno configurado necesitaremos la base de datos, para ello usaremos postgresSQ. Primero iniciamos el servidor con `sudo service postgresql start`, entramos en él con `sudo -su postgres` y creamos tanto la base de datos,`psql -c "create database decide owner decide"`, como el super usuario `psql -c "create user decide with password 'decide'"`.

Finalmente con todo listo hacemos la migración para preparar la base datos, para ellos vamos a la carpeta decide y ejecutamos `./manage.py migrate` y  lanzamos el proyecto con `./manage.py runserver`.

## **Gestión de incidencias**
Para la gestión de incidencias distinguimos entre dos apartados: incidencias internas (las de nuestro equipo de trabajo) e incidencias externas (las que afectan a otros subsistemas). Para ambos tipos de incidencias usaremos el tablero de Zenhub que es especialmente útil y representativo para saber si ha ocurrido algún problema con las tareas repartidas. En este tablero añadimos las tareas tanto de documentación como de programación. También contamos con dos grupos de WhatsApp: uno general para todos los subgrupos y uno específico para las votaciones y con un servidor de Discord con varios canales: un canal de texto y voz general y canales de voces y texto específicos para cada subgrupo. Ambas herramientas las usaremos para notificar las incidencias que vayamos encontrando y solucionando a lo largo del proyecto como viene definido en los procesos de los siguientes apartados.

[Zenhub](https://github.com/marcascal2/decide-part-zumeta#workspaces/egc-team-5fe47760151ba8000e4fe367/board?repos=323886598)

### **Incidencias internas**
Cuando tengamos que gestionar una incidencia, si el fallo es debido a algún miembro del equipo de desarrollo, crearemos una nueva "Issue" donde se especificarán los miembros relacionados con la incidencia. 

A continuación se detalla el proceso que se debe seguir para una incidencia que afecte a nuestro subsistema:

* Primero: un miembro descubre un fallo que afecta a nuestro subsistema, independientemente de si es un fallo en la aplicación o los test de Travis, el usuario creará una "Issue" en el Zenhub del repositorio "decide-part-zumeta" con el título "Error Votaciones" o asignarlo en el milestone del grupo correspondiente con una breve descripción del problema ocurrido. Esta descripción vendrá seguida del error que aparece y, si la hubiese, una posible solución al problema.
* Segundo: se les notificará por el grupo de WhatsApp (el del subgrupo) y por el Discord (en el canal de texto del subgrupo votaciones) a las personas encargadas de resolver este fallo, normalmente la/s persona/s seleccionadas serán las que han producido o descubierto el fallo en cuestión y contarán con la "Issue" en Zenhub para guiarse (donde podrán ver el error que produce el fallo en la mayoría de ocasiones).
* Tercero: estas personas intentarán solucionar el problema en cuestión y una vez resuelto, avisarán al resto del equipo para que revisen si se ha solucionado correctamente.
* Cuarto: si estas personas no son capaces de solucionar el fallo, tendrán que notificarlo al subgrupo por WhatsApp o Discord y se les buscará ayuda (más personas que se añaden a las que lo estaban resolviendo anteriormente o se sustituyen las personas que estaban solucionando el fallo por otras)
* Quinto: una vez estas personas hayan solucionado el problema, se cerrará la "Issue" y se le añadirá la solución que se ha usado para resolver el problema, bien en la descripción de la "Issue", o bien en el commit donde se haya solucionado el problema. 
* Sexto: se notificará al resto del subgrupo por WhatsApp o Discord de que el problema ya ha sido solucionado.

A continuación se detalla el proceso que se debe seguir para una incidencia que afecte a nuestro subsistema que nos haya derivado otro subgrupo:

* Primero: un miembro de otro subgrupo descubre un fallo que afecta a nuestro subsistema, independientemente de si es un fallo en la aplicación o los test de Travis, el usuario creará una "Issue" en el Zenhub del repositorio "decide-part-zumeta" con el título "Error Votaciones" o asignarlo en el milestone del grupo correspondiente con una breve descripción del problema ocurrido. Esta descripción vendrá seguida del error que aparece y, si la hubiese, una posible solución al problema.
* Segundo: se les notificará por el grupo de WhatsApp (el del subgrupo) y por el Discord (en el canal de texto del subgrupo votaciones) a nuestro subgrupo y seleccionaremos de nuestro subgrupo a la/s persona/s que serán las encargadas de solucionar el fallo en cuestión y contarán con la "Issue" en Zenhub para guiarse (donde podrán ver el error que produce el fallo en la mayoría de ocasiones).
* Tercero: estas personas intentarán solucionar el problema en cuestión y una vez resuelto, avisarán a su subgrupo para que revisen si se ha solucionado correctamente, también avisarán al subgrupo que encontró el fallo para que revisen si les continua ocurriendo.
* Cuarto: si estas personas no son capaces de solucionar el fallo, tendrán que notificarlo al subgrupo por WhatsApp o Discord y se les buscará ayuda (más personas que se añaden a las que lo estaban resolviendo anteriormente o se sustituyen las personas que estaban solucionando el fallo por otras)
* Quinto: una vez estas personas hayan solucionado el problema, se cerrará la "Issue" y se le añadirá la solución que se ha usado para resolver el problema, bien en la descripción de la "Issue", o bien en el commit donde se haya solucionado el problema.
* Sexto: se notificará al subgrupo que encontró el fallo y al propio por WhatsApp o Discord de que el problema ya ha sido solucionado.

### **Incidencias externas**
La forma de gestionar las incidencias externas no difiere mucho de la anterior. Teniendo en cuenta que compartimos repositorio con el resto de grupos "decide-part-zumeta", podemos crear "Issues" que afecten a varias personas de grupos distintos. De esta forma se puede conocer los miembros del grupo con los que hay problemas y, de la misma manera, los subgrupos afectados en estos. 

A continuación se detalla el proceso que se debe seguir para una incidencia que involucra a varios subgrupos:

* Primero: un miembro descubre un fallo que involucra a varios subgrupos, este miembro creará una "Issue" en el Zenhub del respositorio "decide-part-zumeta" con el título "Error Votaciones-XXXX", siendo XXXX el otro subgrupo afectado por el problema (Censo o Postprocesado) o asignarlo en los milestone de los grupos correspondientes, con una breve descripción del problema ocurrido. Esta descripción vendrá seguida del error que aparece y, si la hubiese, una posible solución al problema.
* Segundo: se les notificará por el grupo de WhatsApp (el general, no el del subgrupo) y por el Discord (en el canal de texto general) a las personas encargadas de resolver este fallo, normalmente la/s persona/s seleccionadas serán las que han producido o descubierto el fallo en cuestión y contarán con la "Issue" en Zenhub para guiarse (donde podrán ver el error que produce el fallo en la mayoría de ocasiones).
* Tercero: estas personas intentarán solucionar el problema en cuestión y una vez resuelto, avisarán al equipo completo del proyecto para que revisen si se ha solucionado correctamente. 
* Cuarto: si estas personas no son capaces de solucionar el fallo, tendrán que notificarlo al equipo completo por WhatsApp o Discord y se les buscará ayuda (más personas que se añaden a las que lo estaban resolviendo anteriormente o se sustituyen las personas que estaban solucionando el fallo por otras).
* Quinto: una vez estas personas hayan solucionado el problema, se cerrará la "Issue" y se le añadirá la solución que se ha usado para resolver el problema, bien en la descripción de la "Issue", o bien en el commit donde se haya solucionado el problema.
* Sexto: se notificará al resto del grupo completo por WhatsApp o Discord de que el problema ya ha sido solucionado.

A continuación se detalla el proceso a seguir para una incidencia relativa a otro subgrupo que no sea el de "Votaciones":

* Primero: un miembro descubre un fallo que involucra a otro subgrupo, este miembro creará una "Issue" en el Zenhub del respositorio "decide-part-zumeta" con el título "Error XXXX", siendo XXXX el subgrupo afectado por el problema (Censo o Postprocesado) o asignarlo en el milestone del grupo correspondiente, con una breve descripción del problema ocurrido. Esta descripción vendrá seguida del error que aparece y, si la hubiese, una posible solución al problema.
* Segundo: se les notificará por el grupo de WhatsApp (el general, no el del subgrupo) y por el Discord (en el canal de texto general) al subgrupo involucrado en este fallo, el subgrupo en cuestión seleccionará a la/s persona/s que se encargarán de solucionar el fallo en cuestión y contarán con la "Issue" en Zenhub para guiarse (donde podrán ver el error que produce el fallo en la mayoría de ocasiones).
* Tercero: estas personas intentarán solucionar el problema en cuestión y una vez resuelto, avisarán a su subgrupo para que revisen si se ha solucionado correctamente, también avisarán al subgrupo que encontró el fallo para que revisen si les continua ocurriendo el fallo encontrado. 
* Cuarto: si estas personas no son capaces de solucionar el fallo, tendrán que notificarlo al subgrupo por WhatsApp o Discord y se les buscará ayuda (más personas que se añaden a las que lo estaban resolviendo anteriormente o se sustituyen las personas que estaban solucionando el fallo por otras).
* Quinto: una vez estas personas hayan solucionado el problema, se cerrará la "Issue" y se le añadirá la solución que se ha usado para resolver el problema, bien en la descripción de la "Issue", o bien en el commit donde se haya solucionado el problema.
* Sexto: se notificará al subgrupo que encontró el fallo y al propio por WhatsApp o Discord de que el problema ya ha sido solucionado.

Un ejemplo de una "Issue" creada para una incidencia, en este caso una incidencia interna:

[Ejemplo issue incidencia](https://github.com/marcascal2/decide-part-zumeta/issues/67)

##  **Gestión del código fuente** 

### **Gestión global**
El equipo decide-part-zumeta decidió en consensos realizar un repositorio común para los tres grupos que trabajarán juntos. El código se gestionará utilizando metodología GitFlow de la siguiente forma:
* Se creará una rama develop a partir de la cual se usará para las distintas modificaciones e incrementos que cada grupo crea necesario realizar.
* Se creará una rama principal para cada grupo a partir de la rama develop, como una rama develop secundaria. Esta rama llevará el nombre del equipo en cuestión. En nuestro caso, la rama se llama decide-part-zumeta-votaciones.
* Se crearán las distintas ramas que cada grupo necesite a partir de la rama principal de cada proyecto. El formato a utilizar para las ramas lo decide cada equipo.

Una vez todos los equipos terminen sus tareas, se mergeará todo el código a las ramas principales de cada equipo y se comprobará que no aparentan fallos. Desde cada rama, se mergeará a la rama develop previa subida a la rama master como código final. En caso de necesitar arreglar algún fallo, se creará una rama para cada bug encontrado que presente una magnitud elevada, dejando a cada equipo su manejo y control.

### **Gestión interna**
En cuanto al equipo de Votaciones en cuestión, se trabará utilizando en la medida de lo posible _pair programming_, es decir, programación en parejas. Se ha utilizado una metodología de nombramiento de ramas que sigue la siguiente estructura:
* task/XXX/personasimplicadas.

Siendo _XXX _el número de la tarea, y _personasimplicadas_ las iniciales de las personas que realizarán dichas tareas. El nombre de la rama debe coincidir con las issues creadas para un mejor control y conocimiento sobre qué se esta realizando en dicha rama. 

Como hemos comentado anteriormente, para cada funcionalidad se creará una rama. **¿Cuándo realizar un commit en esa rama?**

El equipo de Votaciones ha fijado que, para realizar un commit, el incremento que desee subir debe estar al 80% de su implementación y no debe tener fallos que puedan afectar al proyecto.
En el caso de las tareas que hayan sido asignadas a una pareja, los commit quedan a disposición de dicha pareja que organizará y gestionará su uso.
Se utilizará una plantilla de commits definida y subida al repositorio que muestra la siguiente estructura:
* (TIPO)Título descriptivo (no más de 50 palabras)
* Cuerpo del commit donde se explica por qué y para qué se realiza el commit. Conveniente también indicar qué partes del código se ha modificado.

Finalmente, para cada rama debe haber una Issue previamente creada que seguirá la misma metodología de nombramiento que las ramas. Cada Issue debe estar asignada a un milestone y al proyecto del equipo correspondiente.
Una Issue creada correctamente debe incorporar también una estimación acorde a su dificultad, una etiqueta acorde a su funcionalidad y las personas asignadas que coincidirá con las personas que realicen commits a dichas ramas.
Las Issues deberán estar en Sprint Backlog inicialmente, y se deberán mover a la columna In progress para un mejor control de las implementaciones.

### **Gestión de integración con otros equipos**
Para integrar una funcionalidad que dependa de otra funcionalidad de otro equipo, se gestionará siguiendo los pasos siguientes:
1. Acuerdo entre ambos equipos sobre qué tarea tiene prioridad
2. Creación de Issue y rama para la primera tarea. Esta rama e Issue seguirá la nomenclatura fijada por el equipo que la cree.
3. Realización de la tarea en el tiempo fijado por el equipo dependiente.
4. Los miembros del equipo dependiente crearán una rama a partir de la rama de la tarea finalizada. Esta rama se utilizará para realizar la implementación necesaria que complemente la integración.
5. Una vez terminada la integración, se mergeará todo a una sola rama, y cada equipo hará un merge a la rama principal de cada uno.
6. Se cierran las Issues creadas.

### **Ejemplos**
Un ejemplo de la gestión del equipo de Votaciones podemos verla en el commit https://github.com/marcascal2/decide-part-zumeta/commit/1ee193deec3126ad70f0c516a1fb770b81bc4c8b donde Jose Delgado Serrano realizó un commit utilizando la plantilla especificando el tipo de commit que realizaba (BUG) y una breve descripción del mismo. Como vemos también, este commit se realizó en la rama task/009/josAnt, una rama para la tarea por parejas de Jose Delgado y Antonio Fernández, en la que ambos realizaron commits. La Issue task/009/josAnt describe la funcionalidad que se implementa en esta rama.

## Gestión de liberaciones, despliegue y entregas
En este apartado se detallan los procesos a seguir para la gestión de las liberaciones, despliegue y entregas que se realizarán en el proyecto.

### Gestión de liberaciones y despliegue
Para la gestión de las liberaciones y despliegue se usará la herramienta Heroku, la cual nos ofrece "Plataformas como servicios" y es bastante intuitiva permitiéndonos despreocuparnos de cualquier tarea de mantenimiento de infraestructura.

[Información Heroku](https://www.heroku.com/about)

Licencia de Heroku: usa el sistema operativo basado en Debian Ubuntu. Soporta PHP, Java, Python y otros lenguajes de programación. Para desplegar nuestro proyecto funcionando correctamente, la herramienta nos da "piezas fundamentales" para el modelo llamadas "Dynos". Cada "dyno" se aisla del resto por lo que los comandos que se ejecutan no afectan a otros. Todo esto se almacena en un archivo denominado "_Procfile _". Usaremos para nuestro proyecto una gama de productos que nos ayudarán en el despliegue, en concreto nosotros usaremos "Heroku Postgres" que es necesario para nuestra base de datos.

Fases para el despliegue en Heroku:

* Primero: mergeamos todas las ramas del proyecto en la rama "decide-part-zumeta" y, una vez registrados en la web, iniciaremos sesión en la plataforma y veremos los proyectos que tenemos desplegados.

Si queremos desplegar la aplicación desde la web:

* Segundo: creamos la nueva aplicación desde la web asociando nuestra cuenta de "GitHub" y seleccionamos el proyecto "decide-part-zumeta". Podemos usar una opción que permita esperar a que se hayan pasado todas las pruebas de integración continua, para nosotros las pruebas de "Travis".

Si queremos desplegar la aplicación desde el terminal:

* Segundo: usamos el comando "heroku create NOMBRE_APLICACION", donde "NOMBRE_APLICACION" es el nombre que queremos para la nueva aplicación.
* Tercero: usamos el comando "heroku git:remote -a NOMBRE_APLICACION", donde "NOMBRE_APLICACION" es el nombre que hemos usado antes para crear nuestra aplicación
* Cuarto: con estos comandos ya se ha creado nuestra aplicación y solo nos falta crear un archivo llamado "_Procfile_" en nuestro proyecto donde se definen varias partes importantes de nuestro proyecto.
* Quinto: debemos modificar el archivo "settings.py" añadiendo la url de la aplicación en heroku.
* Sexto: tenemos que añadir las dependencias con heroku en el archivo "requirements.txt".
* Séptimo: usamos el comando "git push heroku master" para enviar el despliegue.
* Octavo: para conectarnos a la app usamos el comando: "heroku run -a NOMBRE_APLICACION", para que este comando funcione correctamente debemos crear un superuser que nos permita hacer nuestra labor de administrador.

Para las pruebas usamos "Travis", con lo mencionado anteriormente ya estará configurado para funcionar adecuadamente con Heroku y realizar las pruebas directamente.

[Travis](https://travis-ci.org/)

### Gestión de entregas
El equipo en su conjunto será el encargado de llevar las entregas al día, será el Project Manager el encargado de realizarlas a través de la Enseñanza virtual en las fechas que serán detalladas más abajo. Las entregas deben tener el avance que ha realizado el equipo para el proyecto junto con la documentación, que incluyen las actas de reuniones. Estos documentos vienen especificados en la "Wiki" del repositorio de "Github" llamado "decide-part-zumeta".

[Enseñanza Virtual Universidad de Sevilla](https://ev.us.es/)

[Github - Wiki - decide-parte-zumeta](https://github.com/marcascal2/decide-part-zumeta/wiki)

Se han de realizar cinco entregas detalladas a continuación:
* Milestone cero (M0): la fecha es el 30 de octubre de 2020. En esta primera entrega los miembros del equipo se registran en la plataforma de la asignatura como grupo para que se les asigne un tutor de proyecto así como para empezar a concretar que trabajaríamos en la parte de decide de votaciones.
* Milestone uno (M1): la fecha es el 6 de noviembre de 2020. En esta segunda entrega se creará el "Acta fundacional" donde el equipo pone las condiciones que se acuerdan entre los desarrolladores de cara al proyecto. También se crea un vídeo donde se muestra el proyecto instalado en el equipo, en nuestro caso el sistema Decide desplegado y pasando las pruebas. El equipo debe decidir finalmente la parte de Decide sobre la que va a trabajar, en nuestro caso desde el "Milestone cero" ya teníamos más o menos claro que sería sobre la parte de "Votaciones". Para terminar, planificamos y realizamos los incrementos correspondientes.
* Milestone dos (M2): la fecha es el 7 de enero de 2021. Este milestone es un seguimiento del trabajo realizado y este no debe estar completo pero si se debe haber desarrollado el ochenta por ciento del trabajo final de los incrementos. Con este seguimiento el equipo conocerá cuáles deben ser los cambios que deben realizar y las partes que deben mejorar de cara al entregable final. También el equipo sabrá si el avance es el adecuado o van retrasados.
* Milestone tres (M3): la fecha es entre el 18 y el 29 de enero de 2021. Entre el 11 de enero hasta el 14 de enero, se realiza la defensa final del proyecto que debe estar terminado y desplegado en la nube, el día de la defensa será en un horario disponible del tutor asignado al proyecto. Cuando se entregue el proyecto no se podrá modificar nada hasta la defensa. Esta defensa consistirá en una prueba en la que el tutor podrá realizar cualquier preguntar sobre el sistema a la que los desarrolladores deben contestar de manera correcta. Todos los integrantes tendrán en su máquina el sistema funcionando y preparado para realizar cualquier tipo de prueba.
* Milestone cuatro (M4): la fecha es el 5 de febrero de 2021. Es el día de la convocatoria oficial de febrero de la asignatura en la cual tienen lugar las mejoras del proyecto. Si no se superan los requisitos mínimos del desarrollo del proyecto en la entrega anterior o querer mejorarlo se realizan cambios en él para que los miembros del equipo entreguen un proyecto y, por lo tanto, un producto de mejor calidad que el que se entregó en el "Milestone tres".

Usaremos la nomenclatura "vX.Y.Z" en GitHub, donde X, Y, Z son tres números que identifican la versión en la que se encuentra el proyecto.

## Gestión de la construcción e integración continua

Respecto a la construcción del proyecto cabe mencionar las tres ramas de cada equipo creadas a partir de la rama develop (decide-part-zumeta-votaciones, decide-part-zumeta-censo y decide-part-zumeta-post procesado). Una vez que estas tres ramas tengan sus respectivas funcionalidades implementados y funcionando. Éstas se mergean en develop, se comprueba entre todos los miembros y posteriormente se mergea develop con master.
Respecto a la integración continua la herramienta utilizada es Travis CI, dado que proporciona el servicio de integración continua para proyectos software ubicados en GitHub. Éste comprueba que los tests de la aplicación se realizan correctamente cada vez que se realice alguna modificación en la rama correspondiente. Con ello se obtiene estos datos de forma continua y se facilita el trabajo de encontrar bugs o fallos del programa. Así se simplifican procesos posteriores ya que encontrar y resolver un fallo siempre es más conveniente que se realice en una fase temprana del proyecto, obteniendo una mejora en el uso de los recursos y del tiempo empleado. Teniendo cierta seguridad en el funcionamiento del código a la hora de realizar un “build”, y ya desde allí podríamos saber si dicho build tuvo éxito o no.

### Indicadores de calidad

1. No se encuentra código muerto: no debe haber imports, variables o funciones que no se utilicen 
2. No se encuentra código duplicado: no debe haber dos sitios donde se realice la misma función, es decir, se extrae para crear una función donde posteriormente se llamará desde el sitio donde se necesite. Así se evita códigos ilegibles o difíciles de comprender.
3. Intentar declarar las variables antes de entrar en un bucle, para así no crearlo en cada iteración del bucle.
4. Éxito en superar los tests predefinidos y los nuevos creados, los miembros del equipo han creado nuevos tests para comprobar las nuevas funcionalidades que se han creado de los incrementos.
5. Intentar no aumentar la complejidad cilomática del proyecto inicial, para   un mejor rendimiento del código.