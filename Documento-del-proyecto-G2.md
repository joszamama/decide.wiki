# DECIDE PART-MULHACÉN-2


* Grupo 1
* Curso escolar: 2021/2022
* Asignatura: Evolución y Gestión de la Configuración


## Miembros del equipo

Miembro  | Implicación [1-10]
------------- | -------------
Carrasco Merino, Daniel  |  10
Escalante Castro, Álvaro  |  10
Ferreira Jiménez, Paula  |  10
Flores Rodríguez, Román  |  10
Llamas Sainz-Pardo, Beatriz María  |  10
Piqueras Rodríguez, Aureliano  |  10

 

## Enlaces de interés

* Repositorio de código: https://github.com/joszamama/decide.git
* Sistema desplegado en Heroku:  https://decide-mulhacen-2.herokuapp.com

## Indicadores del proyecto

| Miembro del Equipo  | Horas | Commits  | LoC | Test  | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Carrasco Merino, Daniel  | 15  | 12  | 340  | 6  | 6  | Implementación del método Sainte Lague para el recuento de votos. |
| Escalante Castro, Álvaro  | 14,5  | 11  | 206  | 6  | 6  | Implementación del método Hamilton para el recuento de votos.  |
| Ferreira Jiménez, Paula  | 14,25  | 16  | 477  | 10  | 6  | Implementación del método Imperiali para el recuento de votos y un test para comprobrar su funcionamiento. Añadidos tests negativos al resto de incrementos que comprueban que al introducir datos inválidos los métodos devuelven como resultado 0.  |
| Flores Rodríguez, Román   | 16  | 28| 849 | 20  | 7  | Implementación del método Huntington-Hill para el recuento de votos y sus correspondientes tests. Implementación del atributo de escaños (seats) en las votaciones para repartir estos escaños. Implementación de test extra a los métodos de votación.|
| Llamas Sainz-Pardo, Beatriz María  | 14.4  | 5  | 206  | 6  | 6  | Implementación del método D’Hont para el recuento de votos. Creación de varios tests.  |
| Piqueras Rodríguez, Aureliano  | 12.5  | 18  | 254  | 7  | 10  | Implementación del método Bipartitanship, tests para otros métodos de conteo de votos.  |
| TOTAL | 86.65 | 85 | 2332 |	55 | 41 | Se han añadido nuevos métodos para el recuento de votos en el módulo de post procesado, además se muestra el número de escaños asignados y método seleccionado en el módulo de visualización tras realizar una votación. |

### Enlaces a evidencias
 * Daniel Carrasco Merino: https://clockify.me/shared/61db0343560323066494cc99
 * Álvaro Escalante Castro: https://clockify.me/shared/61db04dcc37dac6fb4548506
 * Paula Ferreira Jiménez: https://clockify.me/shared/61db0199c37dac6fb4548501
 * Román Flores Rodríguez: https://clockify.me/shared/61db079f560323066494cc9b
 * Beatriz María Llamas Sainz-Pardo: https://clockify.me/shared/61db019a560323066494cc96
 * Aureliano Piqueras Rodríguez: https://clockify.me/shared/61db018c560323066494cc95

Común: https://github.com/romflorod/decide/graphs/contributors

## Integración con otros equipos

Nos hemos integrado 3 equipos a la hora de realizar el proyecto y cada uno ha trabajado distintos módulos de Decide, de forma que el proyecto completo quedara cubierto entre todos.

Los cambios añadidos por cada equipo son los siguientes:

    DECIDE-PART-MULHACÉN-1: añaden funcionalidad en el módulo de autenticación y realizan traducción de la aplicación.
    DECIDE-PART-MULHACÉN-2: añadidos nuevos métodos para el recuento de votos en el módulo de post procesado y se muestra el número de escaños asignados en el módulo de visualización.
    DECIDE-PART-MULHACÉN-3: añadimos 3 diferentes funcionalidades en el módulo de Votación acompañadas de sus interfaces del módulo de Cabina de Votación.

## Resumen ejecutivo 

Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

Para la realización del proyecto nos hemos integrado con otros dos equipos, de forma que pudiéramos abarcar prácticamente todos los módulos de Decide sin muchos problemas. Tras entender bien y controlar el uso del sistema que se nos ofrece para mejorar, decidimos que trabajaríamos distintos módulos por equipo. 
A pesar de esto, hemos tenido que llevar a cabo una buena y constante integración entre todos los equipos del proyecto, ya que para que todo lo implementado en nuestros equipos funcionara correctamente, ha sido necesario tocar otros módulos, teniendo cuidado de no pisar el trabajo hecho por los miembros de otros equipos.

Nuestro equipo de trabajo se ha encargado de mejorar los módulos de post procesado y visualización, ambos módulos muy importantes en Decide a la hora de realizar las votaciones.

El módulo de post procesado, también conocido como cabina, es la interfaz desde la que se vota. Dicho subsistema es el encargado de mostrar todo lo relacionado con la votación como tal y mientras más intuitiva sea su interfaz más facilitará su uso.
En este módulo hemos añadido nuevos métodos para el recuento de votos, de forma que hubiera más variedad al hacer nuevas votaciones.

El módulo de visualización se encarga de usar los datos generados por post procesado tras hacer una votación para mostrarlos de distintas formas, como tablas y gráficas.
En nuestro caso, nosotros hemos hecho que, tras hacer una votación, se muestre el número de escaños asignados y el método de recuento de votos que se ha seleccionado.

### Descripción del sistema

Decide, es una plataforma de voto, este es un proyecto realizado de manera educativa por la Universidad de Sevilla, en la asignatura Evolución y Gestión de la configuración.
Este proyecto está basado en el lenguaje de programación Python, construido bajo el Framework proporcionado por Django, este se basa en una arquitectura en base de datos(esta base de datos es aportada por postgres) conectada de manera bidireccional con los modelos, los cuales interactúan con las vistas de manera bidireccional ya que estas también influirán en el modelo, y con las plantillas que aportan la funcionalidad y se comunica con el buscador web y este con las vistas.
Se ha realizado un proceso de builds e integración continua mediante la aplicación de jenkins, notificándose de cada nuevo cambio en cualquier rama del proyecto al administrador y realizandose tests automáticos por cada build.
Para la gestión del código fuente y la integración entre grupos hemos usado github, el cual nos dota de herramientas de ramificación de proyecto, así hemos podido trabajar los diferentes subgrupos bajo un mismo repositorio común. También hemos usado sus herramientas de mergeo para poder unificar las funcionalidades añadidas, y la herramienta de clonación para hacer testeos en otro repositorio sin generar problemas de dependencias en el repositorio común. También hemos usado las herramientas de estadísticas ofrecidas por github para hacer un análisis cuantitativo de la importancia individual y el impacto de cada miembro en el código. El análisis de horas realizadas en el proyecto se ha realizado con herramientas externas de conteo de tiempo como Clockify.
La aplicación Decide tiene diferentes módulos para realizar el proceso de votación(votings, postproc, visualicer, admin ...), todos estos a su vez tienen submódulos donde se crea la funcionalidad según el modelo de Django.

Nuestro subgrupo de trabajo propuso la idea de realizar nuevos métodos de conteo de votos y un muestreo de estos resultados a tiempo real. Esto se traduce en que solo hemos tenido que modificar los módulos de "Votings", "Postproc" y "Visualizer.
Para trabajar entre nuestro subgrupo hemos usado la misma tecnologia que la explicada previamente, añadiendo que para realizar reuniones a tiempo real, y evitando el contacto en persona por la situación actual hemos usado Discord. 
A través de esta herramienta hemos hecho varias reuniones de seguimiento y de puesta en marcha.
En la puesta en marcha decidimos documentarnos sobre que métodos de conteo de votaciones podíamos añadir y/o crear algún nuevo método de votación.

Se decidió usar los siguientes métodos:

 * **Método de la ley D`Hont**: La ley d'Hondt es una compleja fórmula matemática que reparte los escaños dentro de una circunscripción de manera proporcional. Para formar parte de ese reparto, y según la ley electoral española (la Loreg), las candidaturas deben haber obtenido al menos un tres por ciento del voto total en dicha demarcación.
Si no lo alcanzan, son excluidas.
Una vez finalizada la votación y realizado el recuento, comienza el reparto de escaños siguiendo el sistema d'Hondt. Las candidaturas se ordenan de mayor a menor según el número de votos y excluyendo a aquellas que no han conseguido superar la barrera del tres por ciento. Después, ese número total de votos de cada candidatura se divide por 2, por 3, por 4 y así sucesivamente, tantas veces como escaños haya. Los cocientes más altos serán aquellos a los que se les asigne un escaño. En nuestro caso no hemos tenido en cuenta que haya que tener un mínimo para que las distintas opciones puedan obtener escaños.

 * **Método de Sainte Lague**: Usado en países como Alemania, Noruega, Suecia o Dinamarca, el método Sainte-Laguë o método Webster asigna escaños de manera similar a la Ley D'Hondt, es decir, divide el número de votos emitidos para cada partido entre el número de cargos electos con los que cuenta cada circunscripción, pero en este caso sólo utiliza como divisores los número impares (1, 3, 5...). De esta manera, la preponderancia de los partidos con más votos a medida que consiguen escaños no es tan drástica como en el caso de la Ley D'Hondt. Así habría sido el reparto de escaños en las pasadas elecciones generales siguiendo el método de los divisores impares.


 * **Método de Imperiali**: La cuota Imperiali es una fórmula utilizada en sistemas de representación proporcional que representa el número de votos requeridos para obtener un escaño. Se utiliza en sistemas electorales de voto único transferible o en sistemas de representación proporcional por listas electorales que utilizan el método del resto mayor. 

Los métodos de resto mayor  son un conjunto de  fórmulas electorales utilizadas para asignar escaños en sistemas de representación proporcional por listas electorales.

Para ello, primero es necesario determinar la cifra electoral de cada lista. Esta cifra se obtiene sumando todos los votos válidos para una lista determinada La oficina electoral luego divide esos votos por el número de escaños a repartir más 2,  llamaremos a este número cuota. De esa manera obtenemos los primeros escaños a repartir para cada opción. Luego los votos restantes se calculan restando a los votos iniciales la cuota por el número de escaños de cada opción. Esos votos se ordenan de mayor a menor y quien tenga más votos residuos se le suma un escaño.
Este proceso se repite hasta que están todos los escaños repartidos.
Países que han usado este método son Italia en las elecciones parlamentaria entre 1956 y 1991, Ecuador desde 2004 y en la comunidad de Cataluña se usó en después de las elecciones autonómicas de 2021

 * **Método de Hamilton**: El Método de Hamilton o Método de Vinton es un método que se emplea para repartir los escaños de un Parlamento o Asamblea. Se trata de un método no proporcional, ya que dependiendo de la provincia se necesitará un número diferente de votos para obtener un escaño. Funciona de la siguiente forma: Se reparten los escaños de manera proporcional al número de votos de cada participante. Una vez repartidos, lo normal es que sobren escaños. Para estos sobrantes, los vamos repartiendo en base al resto de votos de cada uno de los participantes en la votación.

 * **Método de Huntington Hill**: El método de reparto de Huntington-Hill asigna escaños al encontrar un divisor D modificado tal que el cociente de prioridad de cada distrito (su población dividida por D ), utilizando la media geométrica de la cuota inferior y superior para el divisor, arroje el número correcto de escaños que minimiza las diferencias porcentuales en el tamaño de los distritos electorales. 
Cuando se visualiza como un sistema electoral proporcional , es efectivamente un método de promedios más altos de representación proporcional de listas de partidos en el que los divisores están dados por { D = { sqrt {n (n + 1)}}} , siendo n el número de escaños que se asigna actualmente a un estado o partido en el proceso de reparto (la cuota inferior) y n  + 1 es el número de escaños que tendría el estado o partido si se le asignara a la lista del partido (la cuota superior ). Aunque ninguna legislatura utiliza este método de distribución para asignar escaños a los partidos después de una elección, se consideró para las elecciones de la Cámara de los Lores en virtud del desafortunado proyecto de ley de reforma de la Cámara de los Lores .
Metodo de Hamilton: El Método de Hamilton o Método de Vinton es un método que se emplea para repartir los escaños de un Parlamento o Asamblea. Se trata de un método no proporcional, ya que dependiendo de la provincia se necesitará un número diferente de votos para obtener un escaño.
En España, para el Congreso de los Diputados es necesario repartir proporcionalmente 248 escaños entre las provincias del país, según su población (véase Asignación de escaños).

 En las elecciones del 3 de marzo de 1996 el censo total de España fue de 31.955.956 habitantes con derecho a voto. El censo de votantes de Madrid era de 4.145.316 La porción representativa de Madrid es:
4.145.316/31.955.956=0.1297
Para repartir 248 escaños, a Madrid le corresponderían 0,1297×248 = 32.17 escaños.

 Una vez realizada esta primera asignación, repartiríamos los escaños restantes empezando por aquellas provincias en las que la parte decimal de la división sea mayor, hasta alcanzar los 248 escaños totales.

 * **Método Bipartitanship**: El bipartidismo, tal como su nombre indica es un sistema de partidos que favorece la aparición de dos grupos parlamentarios (gobierno y oposición) y excluye a las opciones minoritarias o menos votadas, realizando el reparto de escaños entre estas dos opciones y dejando al resto fuera del reparto. Existen dos tipos de bipartidismo: 
   * Perfecto: se obtiene representación de dos grupos políticos y excluye a terceros mediante la asignación de votos. Ejemplo: Estados Unidos
   * Imperfecto: dos grupos políticos van alternando su posición como gobierno y oposición cada cierto tiempo, pero terceros partidos pueden tener relevancia, aunque no lleguen a tener poder. Ejemplo: España (1989-2015). 

 El modelo de bipartidismo imperfecto es un ejemplo típico de la aplicación de la ley d'Hondt de recuento de votos, por lo que en este método simularemos el bipartidismo perfecto.
Para ello, en primer lugar se ordenan los votos obtenidos por cada opción de mayor a menor, para posteriormente obtener la proporción de peso de cada voto dividiendo el número de escaños a repartir entre la suma de votos de las dos primeras opciones de la lista (opciones mayoritarias). 
 Una vez obtenidos el número de votos de cada una de estas opciones y la proporción de peso se multiplican para obtener el número de escaños a asignar. A continuación se realiza la asignación de escaños y se comprueba que no quede ninguno sin asignar, en cuyo caso se le otorga a la opción mas votada.
De esta manera nos aseguramos que todos los votos estén asignados, que la primera opción tenga mayoría sobre la segunda y que el resto de opciones no obtengan ningún escaño.


Estos métodos se crean dentro de postprocesado y se elevan a la vista de votings añadiendo los nuevos tipos al modelo para que aparezcan los nuevos métodos de conteo.


Para la parte de visualización, el trabajo ha sido más rápido, dentro de visualizer queríamos que apareciesen el numero de votos que se han hecho, como ha sido el reparto de escaños(esto es ha añadido como un atributo más al modelo de votings) y que método se ha utilizado.
Solo hemos tenido que añadir en el modelo de visualización los atributos que previamente añadimos a votings por lo tanto mostrarlo en su visualización ha sido fácil.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente.

Para la organización de la integración, elegimos a un coordinador. Su trabajo es hablar con el resto de grupos de la integración, y luego transmitir al equipo lo que se haya hablado con ellos. Así reducimos la cantidad de conflictos que puedan surgir y tenemos un medio de comunicación muy claro.

Para el despliegue de la aplicación, utilizamos Heroku. Este servicio se encarga de desplegar la aplicación directamente desde GitHub cada vez que se modifica la rama de master. Escogimos este servicio debido a que es gratuito, y además funciona con Git Actions, lo cual facilita el trabajo.

Una vez se ha desplegado la aplicación, comenzamos con el análisis del código y los tests. Esto lo hacemos con un workflow en Git Actions, el cual buildea el sistema, ejecuta los tests, y analiza el código mediante Codacy. Nuevamente, esto se ejecuta cuando hay un cambio en la rama de master.


También utilizamos otra herramienta llamada Docker. Docker es un proyecto de código abierto que automatiza el despliegue de aplicaciones dentro de contenedores de software, proporcionando una capa adicional de abstracción y automatización de virtualización de aplicaciones en múltiples sistemas operativos. La usamos para hacer otro tipo de despliegue, ya que tenemos en local, en servicio, y queríamos desplegar la aplicación como contenedor. Para ello, creamos un archivo docker-compose.yml. Una vez lo creamos, utilizamos el comando docker-compose up, y ya lo tendríamos desplegado.

Para la contabilización de horas, hemos utilizado la herramienta clockify. Esta funciona como un contador de tiempo que se activa cuando el usuario lo pulsa manualmente. También, en caso de que a algún miembro se le haya olvidado activarlo algún día, siempre se puede poner manualmente la fecha y las horas. Además de contar horas, puedes crear proyectos y asignarle una tarea a esas horas. La herramienta incluye un sistema que permite sacar reportes y gráficas de todo el proyecto y de los miembros que tú escojas en varios formatos.

Para la comunicación, empleamos una aplicación llamada Discord. En esta hacíamos reuniones virtuales, ya que no hemos podido realizar ninguna presencial. Es una herramienta que nos permite tener canales de texto, canales de voz, y además se puede compartir pantalla, lo cual es muy útil cuando alguien tiene algún problema o está haciendo pruebas y los demás le están ayudando. Las reuniones virtuales son necesarias debido al contexto de pandemia en la que nos encontramos.

Para coordinar las fechas de las distintas reuniones, decidimos utilizar la plataforma Whatsapp, ya que es la más accesible para todos. También disponemos de un grupo con el resto de coordinadores de los grupos con los que decidimos integrarnos.

Para realizar la documentación utilizamos Google Drive, ya que la hemos utilizado para más proyectos, podemos escribir todos a la vez, y lo más importante de todo, podemos escribir sin pisarnos entre nosotros. En la wiki de GitHub, a la hora de escribir, si guardas mientras otra persona está también escribiendo, seguramente tu progreso se vaya a perder ya que el otro miembro también guardará al terminar. De esta forma el trabajo se vuelve más eficiente, ya que podemos hacer un reparto de puntos sin tener conflictos.

Usamos GitHub como herramienta para el control de versiones. Con ella tenemos control del repositorio y de los commits realizados por cada usuario. Hay un único repositorio para los 3 grupos de la integración. Para la estrategia de ramas, hay un único master y un develop, de develop sale una rama para cada grupo. La rama saliente para cada grupo sería nuestro "master", de ella sale GX-develop, y a partir de ahí son GX-features o GX-tests. Hemos decidido organizarnos así ya que es más sencillo de registrar los cambios realizados. Si hubiesemos utilizado el uvus de cada miembro del equipo, no sabríamos concretamente qué _issue _están cubriendo solo con mirar el nombre de las ramas, y ya que somos 3 equipos en el mismo repositorio, hay que dejarlo todo lo más claro posible. La rama de master está integrada con jenkins, con lo cual hay que arreglar todos los fallos antes de subir algo.
Se ha realizado la integración continua mediante github actions, esto nos permite siempre tener un build de cada nueva feature que se le añada a nuestro proyecto, y un control de auto testeo de cual es el estado actual de nuestra aplicación.

Vamos a explicar como es el proceso de plantear un cambio y realizarlo en nuestro proyecto:

 1-Se plantea el cambio a realizar y se estudia cual es su impacto en código y cuales serían las dependencias.

 2-Se comunica al grupo que feature se piensa añadir y se realiza una aprobación entre todos los miembros del grupo.

 3-Se crea una Issue en el tablero de github y se asigna(n) el(los) miembro(s) para la realización de la tarea.

 4-Se le añade a la vista correspondiente la nueva feature, con el objetivo de poder pasar el nuevo atributo a la funcionalidad y poder empezar a trabajar con el.

 5-Se estudia si es necesario añadir este atributo a algún otro modelo relacionado.

 6-Se añade la funcionalidad en el modelo y sus dependencias necesarias.

 7-Se cambia el estado de trabajo en el tablero de github.

 8-Se añade una tarea de testeo para el nuevo método, asignando a un miembro diferente al que realizó la funcionalidad.

 9-El miembro tester deberá realizar los tests, el minimo numero sera de 5, y el minimo coverage del 70%, buscandose probar casos positivos y casos negativos.

10-Una vez realizados los tests y dando los resultados esperados podremos dar por realizado finalmente el trabajo


### Entorno de desarrollo (800 palabras aproximadamente)

Como se mencionó previamente el sistema decide está basado en python, concretamente la versión 3.8 y bajo la versión 3.7.7 del framework django. 
Para trabajar en este proyecto se ha usado el IDE Visual Studio Code, que con las extensiones GitHub Code y GitHub Pull Request and Issues, permite realizar los comandos git desde la terminal proporcionada por el IDE.
Para instalar el sistema decide lo primero sería abrir un terminal para instalar python en nuestros ordenadores. Una vez instalado, se creará un entorno virtual con el comando “python -m venv ve-example”. Este entorno será muy útil a la hoar de desplegar Decide de manera local. 
Para entrar en el entorno virtual ejecutaremos el comando source ve-example/bin/activate. Una vez dentro de nuestro entorno virtual creamos una carpeta con el nombre por ejemplo proyecto-decide. Entramos en dicha carpeta y clonamos el repositorio en el que vamos a trabajar. 
Una vez que hemos clonado el repositorio entramos en él y escribimos el comando “pip install -r requirements.txt”. Esto instalará las dependencias del proyecto sólo en el entorno virtual en el que nos encontramos. Cuando las dependencias están instaladas debemos de crear la base de datos y el usuario. Con el comando “sudo su - postgres” accederemos a postgres y con ”psql -c "create user decide with password 'decide' ” "psql -c "create database decide owner decide"” crearemos el super usuario y la base de datos respectivamente.
Otro cambio que debemos hacer es en el fichero local_settings.py dónde debemos cambiar la base url por http://localhost:8000.
Una vez realizados todos estos cambios podremos desplegar el sistema ejecutando los comandos “./manage.py migrate” ,“./manage.py createsuperuser”; tras este habrá que definir un usuario y contraseña para el administrador del sistema y por último “./manage.py runserver” para ejecutar el sistema por completo.
Para la ejecución en Windows lo primero que habría que hacer es actualizar wsl a wsl2 para después instalar los paquetes de Linux web, Django y activar el hyper-v de Windows.
Una vez estén todos los prerrequisitos instalados solo tenemos que destruir el pg_cluster 12 a través de la orden “sudo pg_cluster12 -r”. A partir de ahí tenemos una instalación en Windows con las mismas funcionalidades de Ubuntu, con la diferencia de que para hacer pruebas de carga tenemos que instalar un hipervisor linkearlo al puerto que queramos y se realizarán en una segunda pantalla encapsulada.
Para desplegar el sistema en heroku, lo primero es instalar Heroku CLI e iniciar sesión en heroku con nuestra cuenta. 
Crearemos una app mediante el comando “heroku create "decide-app"” y entramos en el repositorio clonado para conectar la app a decide con “heroku git:remote -a "decide-app"”.
Después en la carpeta decide creamos un archivo Procfile con la siguiente líneas “release: sh -c 'cd decide && python manage.py migrate'” y “web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'”. También editaremos el fichero settings.py y añadiremos “import django_heroku” y “django_heroku.settings(locals())”. Además en ese mismo fichero cambiaremos la base url por la de la app de heroku y añadiremos un apartado APIS. En el archivo requirements.txt debemos añadir las dependencias django-heroku y gunicorn. Por último crearemos un fichero llamado runtime.txt al que le añadiremos la versión de python 3.7 para que Decide use esa versión en el despliegue en heroku.
Para ejecutarlo finalmente escribiremos el comando “heroku run  -a decide-app "sh -c 'cd decide && python manage.py createsuperuser'"”. Con el último comando crearemos el super usuario administrador y ya sólo quedaría acceder a través de la url generada por heroku. 
Sin embargo no podremos realizar votaciones pues el plan gratuito no soporta esta acción.
Por último para el despliegue en docker habría que instalar Docker mediante el y después configurar los archivos de la carpeta docker para los datos de nuestro proyecto.
El primer fichero que debemos modificar es docker-compose.yml al que le modificaremos la línea 7 en la que actualizaremos la imagen a image: postgres:10.15-alpine y debajo de networks añadiremos enviroment al mismo nivel que este último y en la siguiente línea, con una indentación escribiremos - POSTGRES_PASSWORD=postgres.
El siguiente fichero es el Dockerfile que cambiaremos la url del repositorio por la de nuestro proyecto.
Después en el docker-settings.py en DABASES añadimos el parámetro PASSWORD con las contraseña escrita en el docker-compose.yml
Por último volvemos al fichero requirements.txt y especificando que la versión de psycopg2 binaria cambiando la dependencia de esta manera: psycopg2-binary==2.7.4.
Por último solo haría falta ejecutar el comando docker-compose up -d estando dentro de la carpeta docker del documento.
Esto sería todo lo necesario para instalar nuestro sistema Decide con 3 posibles métodos de despliegue.


### Ejercicio de propuesta de cambio

Implementar un nuevo método de conteo de votos.

Pasos para realizar el ejercicio:

Para seguir nuestro proceso de integración, gestión de código e incidencias en primer lugar se debe crear una Issue que incluya detalladamente el método a implementar. Se creará una rama (git branch) con el nombre feature(Nombre del método) en el que se realizará la implementación.

Esta debe incluir el código del método en el archivo views.py de postproc, éstos métodos reciben los datos recogidos al crear una votación y en nuestro proyecto ya tienen definido un parámetro número de escaños, por lo que al realizar el postprocesado de una votación utilizaremos la votación en sí, los votos obtenidos por cada opción, el número de escaños y el tipo de votación elegida.

Para que esta opción al crear una votación esté disponible, a continuación hay que añadir este tipo a la clase Voting dentro del archivo models.py en la carpeta de voting.

El código generado se subirá a esta rama (feature(Nombre del método)) haciendo git commit.

Una vez realizados estos cambios, si se corre esta rama localmente ya será posible acceder a una votación y cambiar el método de conteo al nuevo elegido.
A continuación se crea una rama nueva llamada test(nombre del método) donde se realizan los tests necesarios para cubrir el máximo de opciones y límites posibles conocidos para este método en concreto, como pueden ser: número muy bajo de votos o escaños, número muy alto, etc. Los tests unitarios se realizarían dentro del archivo tests.py de la carpeta postproc, al ser un método de postprocesado.

El código generado para los test se subirá a esta rama y se realizarán las pruebas en el entorno local haciendo ./manage.py test postproc (-v 2 si queremos una salida en texto de consola).

Una vez confirmados los cambios realizados tanto en la rama de feature como en la rama de tets se procedería a realizar un merge de ambas ramas en la rama de feature(postproc) donde se encuentran todos los cambios realizados sobre este módulo de la aplicación.

A continuación se realiza una fusión (mergeo) de esta rama a la rama master, lo que a través de la API de github actions lanzaría a continuación los trabajos de build y deploy especificados para heroku, pudiendo ver de esta manera desde este panel de github si han tenido éxito, por lo que se habría implementado correctamente.


### Conclusiones y trabajo futuro

Durante la realización hemos aprendido entre cosas a hacer uso de varias aplicaciones bastante útiles y que en un futuro podría servirnos,entre ellas se encuentran Heroku, para el desarrollo, creación y ejecución de aplicaciones completamente en la nube. Codacy para automatizar las revisiones de código y supervisar la calidad del mismo.GitHub Actions para integración continua que comprueba el funcionamiento de nuestra aplicación desarrollada mediante la simulación en el entorno.

También hemos reforzado conocimientos ya antes adquiridos como el uso de GitHub para el almacenamiento y administración de nuestro código así como el trabajo en un equipo y entre equipos que nunca antes habíamos practicado.También hemos mejorado en la creación de la documentación del proyecto como puede ser las gestiones de incidencias.  

Para concluir comentar que esta asignatura será muy útil para un futuro cuando tengamos que trabajar con grupos más grandes y entre otros grupos mejorando la comunicación y el trabajo entre todos.Las herramientas utilizadas serán muy útiles para un futuro en que tengamos que hacer dessarrollo de alguna aplicación.


