### Indicadores del proyecto

| Miembro del Equipo  | Horas | Commits  | LoC | Test  | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Brenes Lozano, Francisco José  | 16  | 6  | 161  | 7  | 0  | Implementación de la funcionalidad de Respuesta Si/No y sus correspondientes tests  |
| Luna Atienza, Ismael  | 15  | 4  | 155  | 2  | 0  | Implementación de la funcionalidad de Preguntas por Preferencia y sus correspondientes tests  |
| Paz Rivera, Roberto  | 14  | 1  | 138  | 3  | 0  | Implementación de la funcionalidad de Respuestas Múltiples y sus correspondientes tests  |
| Sánchez González, Rodrigo   | 15  | 4  | 412  | 3  | 0  | Implementación de la funcionalidad de Preguntas por Preferencia y sus correspondientes tests  |
| Rodríguez Terrón, Gonzalo  | 16  | 10  | 222 | 2  | 0  | Implementación de la funcionalidad de Respuestas Múltiples y sus correspondientes tests  |
| TOTAL | 46 | 25 | 1088 |	17 | 0 | Se han añadido nuevas funcionalidades a las votaciones como las respuestas múltiples, las preguntas ordenadas por preferencia y la respuesta si/no |

### Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

    - decide-part-mulhacen-1: añaden funcionalidad en el módulo de autenticación y realizan traducción de la aplicación.
    - decide-part-mulhacen-2: añaden nuevos métodos para el recuento de votos y mostrar el número de escaños asignados. Los cambios han afectado principalmente a los módulo de post procesado y visualización, aunque se han tenido que añadir algunas modificaciones en voting para que todo funcionara correctamente.
    - decide-part-mulhacen-3: añadimos 3 diferentes funcionalidades en el módulo de Votación acompañadas de sus interfaces del módulo de Cabina de Votación.

### Resumen ejecutivo 
En la realización de este proyecto hemos necesitado integrarnos con otros 2 grupos, para cubrir la totalidad de los módulos, debido a que decide es un proyecto con una arquitectura modular y cada apartado es completamente independiente del otro. Las primeras fases del proyecto se basaban en la comprensión del proyecto y en decidir sobre que módulo queríamos trabajar. Una vez decidido los módulos de trabajos, establecimos una estrategia de integración para que una vez realizadas las funcionalidades estas sean fáciles de integrar con los demás y tengamos los mínimos problemas posibles.

En nuestro grupo hemos tocado los módulos de votación y de cabina de votación:

Estos módulos tienen mucho que ver entre sí debido a que cabina de votación es la interfaz de votación, por ello nosotros realizamos 3 incrementos que tocan ambos módulos, que realmente son 6 incrementos. Realizamos la respuesta si/no y su respectiva interfaz, la opción de añadir varias preguntas en una misma votación y la opción de responder las preguntas por preferencia. Estos cambios en la aplicación nos dan mucho mas juego a la hora de crear votaciones de distintos tipos y sobre las que poder obtener resultados diversos y mas sesgados.

Mediante este proceso hemos ido realizando tests constantemente para comprobar el correcto funcionamiento de todas las funcionalidades que íbamos creando, ya que detectar los fallos a tiempo es muy importante en los proyectos software, para que su coste no aumente exponencialmente. Tuvimos que crear tests de todas nuestras funcionalidades, y de distintos tipos, y corregir los tests ya proporcionados por decide, debido a que con los cambios realizados estos se quedaron anticuados.
### Descripción del sistema 

El subsistema mejorado por nuestro equipo de trabajo es el módulo de votación y el módulo de cabina de votación (módulos voting y booth). En estos módulos se permite crear una pregunta, con diferentes opciones de respuesta, se permite crear una votación asignándole una pregunta creada y se permite votar si el usuario está asociado con el censo a una votación. Este sistema mantiene una relación directa con los subsistemas de censo y visualización. Los subsistemas que hemos elegido son muy importantes ya que son los que permiten la realización de una votación.
Nosotros realizaremos 6 incrementos en total, realizaremos 3 nuevos tipos de votación con su correspondiente interfaz.
Este subsistema contiene numerosos componentes, pero nuestro desarrollo se ha enfocado en dos de estos, se ha enfocado en el models.py de voting y en booth.html de booth. 
Cambios realizados en nuestro proyecto:

Votaciones
- Definición/Administración Votación Sí/No 
- Definición/Administración Varias preguntas en la misma votación 
- Definición/Administración Votación por preferencia, definir una ordenación

Cabina de votación
- Interfaz de Votación Sí/No
- Interfaz de Varias preguntas en la misma votación
- Interfaz de Votación por preferencia, definir una ordenación

A continuación, vamos a explicar cómo hemos conseguido realizar estos incrementos.

Incremento de Votación Sí/No

Para realizar este incremento hemos implementado cambios en el modelo de voting(models.py). Hemos creado un atributo “sino” a la clase “Question”, este atributo será un boolean, que en principio estará establecido como “false”. Si este atributó es “false”, no afectará en nada. Sin embargo, si este atributo está en “true” porque lo hayamos marcado en la votación, no se podrá rellenar las opciones manualmente, sino que al darle a guardar pregunta se establecerán de forma automática las opciones “si” y “no”.

Incremento de varias preguntas en la misma votación

La forma de proceder con este incremento se puede resumir en dos pasos realizados, para el primero, en booth.html, hemos tenido que crear un bucle “for” que recorra todas las preguntas que haya en una votación, y como segundo paso hemos tenido que cambiar una relación que estaba establecida para que solo se pudiera crear una pregunta, ésta la hemos modificado para que se puedan crear varias, y así nos permita realizar este incremento.

Incremento de Votación por preferencia, definir una ordenación

Para realizar este incremento hemos tenido que realizar varias operaciones, para empezar, hemos implementado cambios en el modelo de voting(models.py). La primera acción que hemos realizado ha sido muy similar a la de nuestro primer incremento, el incremento de votación si/no, creado un atributo “preferences” a la clase “Question”, este atributo será un boolean, que en principio estará establecido como “false”. Si este atributó es “false”, no afectará en nada. Sin embargo, si este atributo está en “true” porque lo hayamos marcado en la votación, procedemos a rellenar las opciones de la misma forma en la que haríamos una votación normal. La diferencia con respecto a una votación normal es que, al proceder con la votación, una vez esté ya un usuario añadido en el censo de la votación y la votación este empezada, en vez de salirnos un formulario tipo “radio” nos saldrá una forma de votar en la cual podremos elegir por preferencia las distintas opciones. La segunda acción que hemos realizado ha sido, en el booth.html, hemos puesto un condicional para que si el atributo “preferences” está marcado como “false” se ejecute una votación normal, y si el campo “preferences” está marcado como “true” se ejecute la forma de votar por preferencia.

-Restricción de votación por preferencia y votación si/no

Tenemos una validación que impida que se pueda realizar una pregunta por preferencia y una pregunta si/no a la vez, es decir, que ambos atributos(sino y preferences) estén marcados como “true”, ya que no tendría mucho sentido el hecho de votar por preferencia las opciones “si” y “no”.

Aparte de realizar estos incrementos hemos seguido un desarrollo guiado por pruebas. Esto es debido a que el coste de un error de un proyecto aumenta exponencialmente conforme avanza el desarrollo del proyecto, por lo tanto, hemos realizado pruebas desde el primer momento. En nuestro caso hemos realizado pruebas unitarias de prácticamente todo lo que se ha desarrollado. Estas nos han servido para comprobar el correcto funcionamiento de nuestro proyecto. También fue necesario modificar algunas pruebas ya creadas en la aplicación, debido a que cambios en las relaciones los dejaron anticuados. Para realizar estos tests hemos trabajado sobre los incrementos realizados de votación si/no, preguntas múltiples y preguntas por preferencias, realizando también tests que incluyeran más de una funcionalidad para asegurarnos de la correcta integración de las distintas funcionalidades.

Hemos creado varios tests para cada incremento.
Tests incremento de Votación Sí/No
Para este incremento hemos realizado varios tests, entre ellos tenemos un test en el que creamos una votación con el campo “sino” en “true” y comprobamos que se cree correctamente, también tenemos otro test en el que marcamos el campo “sino” en “true” y rellenamos las opciones y comprobamos que de error ya que tenemos una validación en la que no permite que se rellenen las opciones cuando el campo “sino” tiene el valor “true”.


Tests incremento de varias preguntas en la misma votación 

Hemos realizado varios tests para realizar este incremento, entre estos tenemos  un test en el que creamos dos preguntas y se las añadimos a una sola votación, y comprobaremos que se crea bien la votación y que el número de preguntas seleccionadas es 2. Otro test que hemos realizado ha sido uno en el que creamos 3 preguntas, cada una con un tipo de forma de voto, una será normal, con el formulario tipo “radio”, otra será de voto por preferencia y otra será de voto si/no, y comprobaremos que el número de preguntas sea 3. 

Tests incremento de votación por preferencia, definir una ordenación

Para este incremento, hemos hecho numerosos tests, entre los cuales tenemos un test en el que simplemente creamos una pregunta por preferencia (marcando el campo “preferences” para que esté con valor “true”) y comprobamos que se guarde el valor true y un test en el que ponemos el campo preferences como false y luego lo cambiamos a true y comprobamos que el cambio esté guardado y el valor sea “true”.





### Visión global del proceso de desarrollo 

Visión global del proceso de desarrollo: Hemos realizado el desarrollo del proyecto a partir de la creación de espacio virtual. En primer lugar creamos un espacio virtual con el comando source -m venv <Nombre>, y accedemos a él mediante el comando source <Nombre>/bin/activate. Una vez en el, desarrollamos un documento de requirements, que ejecutamos con pip install -r requirements, creamos un usuario en la base de datos llamado decide y una base de datos llamada decide usando sudo -su postgres y psql -c, configuramos el archivo local_settings.py y ejecutamos el proyecto. Para el desarrollo del código hemos usado la herramienta visual studio code, que tiene integraciones con git. Para el proceso de desarrollo creemos que es necesario explicar la estrategia de ramas que hemos seguido. Al hacer el desarrollo en conjunto con demás grupos, en un principio surgieron dudas de cómo realizar el proyecto, si en distintos repositorios (uno por grupo) o en un mismo repositorio. Finalmente decidimos realizarlo todo en un mismo repositorio, con una rama master común a todos los grupos, en la que se subirán los cambios una vez integrados. A master se suben los cambios a partir de develop, qué es la rama en la que se integran los cambios de los distintos grupos. A develop se suben los cambios a partir de G1, G2 y G3, que son las ramas principales de cada grupo, podríamos considerarlas como la master de cada grupo. En estas ramas se suben los cambios integrados de cada grupo. Estos cambios han sido subido e integrados previamente en G1develop, … que tienen la misma función que develop, pero existiendo una por cada grupo y no una común para todos. Por debajo de esta rama solo estaría la rama de features. Hemos decidido la creación de una rama por funcionalidad. En esta rama participarán todas las personas que participen en la funcionalidad.

Para la creación de commits no hemos establecido una periodicidad, si no que hemos establecido que cada miembro suba los commits una vez finalizado el trabajo. Las subidas de g1-develop a g1 se establece por los miembros de G1, y las subidas de GX a develop, y de esta a master se establece por consenso de todos los miembros del grupo. En cuanto a la estructura de los commits, hemos utilizado la estructura de “Karma” la cual tenía la siguiente forma: type scope: subject donde el type puede ser feat, fix, test…, scope es el módulo de la aplicación que se ha modificado en el commit, y finalmente subject que es el título del commit.

También es importante la realización de test. Nuestro proyecto ha seguido un desarrollo guiado por test. Sabemos que el coste de un error de un proyecto aumenta exponencialmente conforme avanza el desarrollo del proyecto, por lo tanto hemos realizado pruebas desde el primer momento. En nuestro caso hemos realizado pruebas unitarias de prácticamente todo lo que se ha desarrollado. Estas nos han servido para comprobar el correcto funcionamiento de nuestro proyecto. También fue necesario modificar algunos test ya creados en la aplicación, debido a que cambios en las relaciones los dejaron anticuados.

Ejemplo: Vamos a explicar el desarrollo de la feature creación de pregunta si/no. En primer lugar se asigna la feature a un miembro del grupo, que crea la rama Feature-G3/PreguntaSiNo a partir de master y a su vez, también crea la issue. Una vez creada la rama, realiza un git remote update origin, y un git checkout Feature-G3/PreguntaSiNo para entrar a esa rama. Una vez ahí comienza el desarrollo del software para realizar la feature. Una vez realizada la feature, esta es subida a G3-Develop nada mas realizarla, y es necesario crear una nueva rama llamada Feature-G3/TestPreguntaSiNo en la que se desarrollaran los test pertinentes. Estos test no tienen que cubrir únicamente la funcionalidad desarrollada, sino que también será necesario crear test que comprueben la integración con las demás funcionalidades del proyecto. Después de esto, y una vez que todos los miembros del grupo 3 lo concensuen (debido a la acumulación de varias funcionalidades o al acercamiento de un seguimiento del proyecto), G3-Develop se mergeará con G3, y esta será subida a develop. Una vez que todos los miembros del proyecto lo acuerden, develop será subida a master, pudiendo tener implicaciones en el versionado.

En cuanto a las herramientas usadas para el desarrollo, hemos realizado la instalación de ubuntu, el uso de espacios virtual, visual studio code, git, Jenkins y Codacy.

Git nos es de gran utilidad, ya que su uso es imprescindible para seguir correctamente la estrategia de ramas, y de ella depende parte del desarrollo como la creación de commits, los merge y la resolución de conflictos. 
Hemos usado Jenkins para la automatización de test. Una vez que los cambios eran subidos G1, G2 o G3, a develop y  master, automáticamente se ejecutaban todos los test referentes a la rama (Si se subía a G1 solo los test de G1, y si se sube a master o develop se ejecutarán todos los test). 
Hemos usado Codacy para el análisis de calidad del código. Una vez que se va a realizar un pull request de develop a master, antes de confirmar la pull request se presenta un resumen del código subido que se mergeará con master, mostrando en un pequeño de resumen distintos fallos de código que van desde bad smells hasta fallos críticos como usar una entidad antes de definirla.


### Entorno de desarrollo (800 palabras aproximadamente)

Para llevar a cabo este proyecto, hemos usado varias aplicaciones para el correcto funcionamiento y despliegue de nuestra aplicación. En primer lugar, para la instalación de Ubuntu, hemos usado particiones de disco duro, ya sea usando discos externos o el interno, ya que es la forma más óptima de realizar la instalación de Ubuntu, para que luego las aplicaciones funcionen correctamente. Una vez instalado Ubuntu en nuestros equipos, pasamos a instalar el proyecto de decide y comprobar que funcionan a la perfección, tanto el proyecto como la base de datos correspondientes. 

Cuando tenemos instalado decide, seleccionamos nuestro entorno de desarrollo, que en nuestro caso ha sido Visual Studio Code, de la que usamos la versión 1.63.2, mediante esto podemos realizar los cambios en decide y crear las funcionalidades requeridas para nuestro incremento. Una vez que tenemos los cambios, usamos GitHub para el repositorio y la gestión del código fuente, aquí usamos una estrategia de ramas, mediante la cuál realizamos la integración con los demás grupos, usaremos la plantilla Karma para la realización de commits, que seguirá el modelo type scope: subject, en la que tendremos distintos tipos dependiendo de cómo sea el commit. Esto será controlado por Codacy, por el cual si algún commit no sigue esta plantilla, nos dará un aviso de que no la estamos siguiendo

Con las funcionalidades creadas, llega el momento de desplegar la aplicación, en nuestro caso contamos con 3 despliegues. El despliegue en local, que es el que nos proporciona la aplicación de decide, con el ./manage.py runserver. El despliegue en una máquina virtual, para el que usamos Vagrant, mediante el cual el fichero proporcionado por la aplicación decide, cambiando algunos parámetros de Vagrantfile, una vez realizamos estos cambios, con el comando vagrant up realizamos el despliegue en la maquina virtual. En último lugar, realizamos el despliegue en Heroku, mediante el cual lanzamos la aplicación a la web, esto lo hemos realizado creando la aplicación, luego de esto hacemos un remote y un push con lo que ya tendríamos la aplicación desplegada en la red y completamente funcional.

Para la automatización de los tests hemos usado Jenkins, que al realizar pull requests a la rama master y develop se ejecutan todos los tests del proyecto, y al hacer pull request a las ramas principales de cada grupo, se ejecutan los tests de ese grupo.

### Ejercicio de propuesta de cambio

Vamos a realizar el cambio de crear una URL personalizable para la votación, para ver los pasos a seguir que usamos en el proyecto cuando creamos una funcionalidad. 

En primer lugar, creamos una rama con el nombre G3-feature/UrlPersonalizable, en la cual tendremos que trabajar, hacemos git checkout G3-feature/UrlPersonalizable, para trabajar en esta rama en Visual Studio. Una vez que estamos aquí realizamos los cambios que sean necesarios para que nuestra funcionalidad vaya correctamente, cuando terminamos esto debemos hacer git add y git commit, para que los cambios se suban a nuestra rama. Con los cambios subidos a nuestra rama, esta debe de integrarse en G3-develop, mediante un pull request, para los cambios realizados integrarlos con los demás y ver que no tenemos ningún error y solucionarlo en caso de que los haya. Cuando se comprueba el correcto funcionamiento se hace un pull request hacia G3, que sería la versión final de nuestra parte del proyecto, para luego integrarlo en develop y comprobar si tenemos algun error y solucionarlo, y al subirlo a master es la versión final del proyecto.

### Conclusiones y trabajo futuro

Este proyecto nos ha servido para entender diversas aplicaciones que sirven para ver como se realizaría un proyecto en grupo, cuando debemos integrar muchas funcionalidades creadas por distintas personas, ya que los proyectos deben crearse muchas funcionalidades a la vez, no ir terminando una y empezando otra, si no nunca se terminarían, por lo tanto, nos parece un trabajo interesante en el aspecto de la integración continua, y de gran utilidad en el futuro en nuestra vida laboral.
