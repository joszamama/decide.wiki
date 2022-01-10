### Indicadores del proyecto

| Miembro del Equipo  | Horas | Commits  | LoC | Test  | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| José Antonio Zamudio Amaya  | 32 | 49 | +1800  | 0  | 9  | Entorno CICD opensource  |
| José Antonio Domínguez Quinta  | 53 | 19 | +1163 -716  | 9  | 9 | Login con correo electrónico. Registro de usuarios. Primera versión de acceso a votos desde el perfil del usuario, mostrando la primera votación asociada, accediendo con ella a cabina. Despliegue de decide con docker. Tests en relación a lo implementado. |
| Daniel Rodríguez Camacho  | 45| 11| +410 -190| 3  | 4  | Actualizar credenciales usuario. Test de la actualización de las credenciales de usuario. Acceso a votar desde la vista de profile, apareciendo todas las votaciones del usuario  |
| Pablo Mateos Alex | 48 | 9 | +683 -424 | 6 | 4 | Login mediante Redes Sociales, Twitter, Facebook y Twitch. Vista principal de autenticacion. Test Login mediante Selenium. Test Login Redes Sociales, Facebook, Twitter y Twitch |
| Adrián de las Heras Cózar | 41 | 8 | +418 -222 | 3 | 5 | Login mediante Google OAuth. CSS de la vista de login, de registro, de update y de profile. Test de login usando Google OAuth con un caso positivo y dos casos negativos.|
| TOTAL | 219 | 96| +4474 -1552| 21| 31 (26)| Autenticación que permite el acceso a cabina y a un perfil del usuario. Incremento completamente testeado y deplegado |

### Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

    Decide-part-mulhacen-2: breve descripción de la integración
    Decide-part-mulhacen-3: Se ha integrado con cabina teniendo acceso un usuario a esta desde su perfil, accediendo a sus votaciones asociadas.

### Resumen ejecutivo

El equipo G1 ha sido el encargado de implementar la parte de autenticación de la plataforma de voto electrónico, así como su integración con cabina, pudiendo ejercer de esta forma el voto. El objetivo se ha conseguido con la creación de un nuevo módulo, el cual, contiene una página principal la cual nos permitirá autenticarnos de diferentes formas.

La primera de ellas trata de un inicio de sesión tradicional en la que al usuario se le pedirá una dirección correo y una contraseña. Estos datos deberán haber sido previamente registrados mediante la página de registro, en la cual, el usuario deberá introducir un nombre de usuario, la dirección de correo previamente mencionada y una contraseña. Estas dos páginas se han conseguido mediante haciendo uso de formularios y vistas que nos permitían tener un control de los datos y almacenarlos, así como archivos HTML, que tras su renderizado permiten obtener la interfaz gráfica de cara al usuario. Otra forma diferente de autenticación es haciendo uso de Google o de las redes sociales Twitter, Facebook y Twitch, que mediante el uso de APIs, su configuración y sus respectivas llamadas en los distintos archivos permiten al usuario disfrutar esta funcionalidad.

Una vez autenticado el usuario el sistema los redigirá a su perfil en el cual se encontrarán en primer lugar sus datos, así como un botón que enlaza a una página donde podrá actualizar su dirección de correo y contraseña, así como, una serie de botones por cada una de las diferentes votación a las que estuviera asociado. Estos enlaces comunican con cabina, desde donde podrán ejecutar su voto.

Para el desarrollo de lo anteriormente descrito se han seguido una estrategia de ramas, la cual, desde máster extendía a una rama develop, que se dividía en 3 ramas por cada grupo. Estas subramas contenían otra rama develop con sus respectivas ramas destinadas a crear funcionalidades y demás pruebas. También se ha seguido una estrategia de commits la cual se puede encontrar el documento cuyo nombre lo indica, así como, una gestión de incidencias, la cual se describe en el correspondiente documento.

Con respecto a las pruebas, estas son de tipo funcionales unitarias, donde se ha hecho uso de Selenium, comprobando con un cierto nivel de detalle las distintas partes que componen nuestra parte del sistema. Las técnicas de diseño de casos de prueba que hemos seguido en el proyecto son Particiones equivalentes dividiendo el espacio de prueba en clases equivalentes y Pair-wise y error conocido.

Un usuario podrá acceder y disfrutar de la aplicación de diferentes formas. La primera es desplegando en un dispositivo local, también podrá desplegarlo con Docker, así como también tendrá acceso a una url donde el proyecto se ha desplegado en Heroku.


### Descripción del sistema

El objetivo de este proyecto es implementar una plataforma de voto electrónico seguro, que cumpla una serie de garantías básicas, como la anonimicidad y el secreto del voto.

Decide se trata de un proyecto educativo, pensado para el estudio de sistemas de votación, por lo que prima la simplicidad por encima de la eficiencia cuando sea posible. Por lo tanto se asumen algunas carencias para permitir que sea entendible y extensible.

El proyecto se divide en subsistemas, los cuales estarán desacoplados entre ellos. El subsistema mejorado por nuestro equipo de trabajo es el módulo de autenticación, que es el primer módulo del sistema Decide e imprescindible ya que la funcionalidad del sistema empieza aquí. En una votación debemos autenticar a los votantes y asegurarnos de que no se vota más de una vez o de que el votante puede votar en esa votación. Para ello debemos autenticar a la persona y esta autenticación ha de ser segura, de tal forma que se reduzca la posibilidad de fraude, suplantación de identidad, etc. Este sistema mantiene una relación directa con los subsistemas de cabina y censo ya que, es necesario estar loggeado y autenticado para poder ser añadido al censo y así poder participar en una votación. Nuestro incremento ha consistido en crear un nuevo módulo account, en el que podemos iniciar sesión con Google, con Facebook, con Twitter, con Twitch y con nuestro correo electrónico. Además, podemos registrarnos en Decide como usuarios sin necesidad de ser administradores. También, una vez loggeados, podemos actualizar nuestros datos y ver las votaciones en las que tenemos derecho a votar ya que estamos dentro del censo. Además, a parte de decorar y estilizar la aplicación añadiéndole CSS externo, hemos añadido un ciclo de integración continua que detallaremos después.

Este subsistema contiene múltiples componentes, pero hemos enfocado principalmente nuestro desarrollo en dos de ellos, los templates y test.py. Los 4 templates que hemos creado son: login.html, update.html, profile.html y signup.html. En test.py comprobamos el correcto funcionamiento de los métodos implementados, mediante las pruebas unitarias asociadas a cada incremento.

En el framework de Django los views.py llevan a cabo el procesamiento de datos y la lógica de negocio, comunicándose a su vez con los archivos models.py encargados de funcionar como interfaz entre la aplicación y la base de datos.

Se ha realizado un proceso de builds e integración continua mediante la aplicación de Jenkins, notificándose de cada nuevo cambio en cualquier rama del proyecto al administrador y realizándose tests automáticos por cada build. Para la gestión del código fuente y la integración entre grupos hemos usado GitHub, el cual nos dota de herramientas de ramificación de proyecto para así poder trabajar los diferentes subgrupos bajo un mismo repositorio común.

Para trabajar en nuestro grupo, cada miembro ha utilizado un IDE a su elección, siendo el más elegido Visual Studio Code. Para realizar reuniones a tiempo real, y evitando el contacto en persona por la situación actual, hemos usado Discord. A través de esta herramienta hemos hecho varias reuniones de seguimiento y de puesta en marcha.

Los cambios desarrollados para el proyecto son los siguientes:
1. Registro de usuarios: El incremento ha consistido en implementar un registro de usuarios donde se recogían los datos del formulario y se guardaban en la base de datos. Esto permite al usuario acceder fácilmente a la aplicación o realizar un registro previo bastante sencillo, pudiendo ser este utilizado también por los administradores de la web a la hora de registrar usuarios. Este incremento ha sido testeado mediante un test unitario basado en Selenium que ha comprado exitosamente su comportamiento.
2. Actualizar credenciales: El incremento ha consistido en permitir a un usuario actualizar sus credenciales en la base de datos, pudiendo cambiar el email y la contraseña si así lo desea. Este incremento ha sido testeado mediante un test unitario basado en Selenium que ha comprado exitosamente su comportamiento.
3. Login con email y contraseña: El incremento se hizo a partir del modelo User y la descripción de sus campos en un form así como la utilización de archivos .html que permiten renderizar la vista realizada con Python que recogía las respuestas del formulario. Hizo falta el uso de un archivo backends que permite a un usuario iniciar sesión con un par de correo electrónico/contraseña. Este incremento ha sido testeado mediante un test unitario basado en Selenium que ha comprado exitosamente su comportamiento.
4. Votaciones de un usuario: El incremento consiste en hacer que aparezcan las votaciones en las que está censado ese usuario, y poner un botón que lo redirija a dicha votación. Todo esto aporta que pueda ver las votaciones en las que está censado de una manera rápida. Desde la vista del perfil el usuario tendrá acceso a las votaciones a las que esté asociado pudiendo de esta forma ejercer su voto. Esto se implementó recuperando de que le llega a las view filtrando las votaciones de la base de dato por el id de ese usuario y mostrando la lista de estas en el perfil. Configurando las url y el html permite al usuario acceder a las votaciones. Este incremento ha sido testeado mediante un test unitario basado en Selenium que ha comprado exitosamente su comportamiento.
5. Login con redes sociales: La implementación del login mediante redes sociales ha sido realizada haciendo uso de Python Social Auth, el cual facilita la implementación de diversos mecanismos de autenticacion como OAuth. Esto nos ha permitido desarrollar el inicio de sesion mediante Twitter, Facebook y Twitch. Todo ello ha aportado al proyecto un aspecto mas actualizado respecto al uso de las redes sociales hoy en dia, asi como un  acceso mas simple para los usuarios al evitar la necesidad de un registro especifico para nuestra aplicacion. Este incremento ha sido testeado mediante un test unitario basado en Selenium que ha comprado exitosamente su comportamiento.
6. Login con Google: La implementación del login mediante Google OAuth ha sido realizada haciendo uso de Python Social Auth, el cual facilita la implementación de diversos mecanismos de autenticacion. Esto nos ha permitido desarrollar el inicio de sesion mediante Google. Todo ello ha aportado al proyecto un aspecto mas actualizado respecto al uso de las redes sociales hoy en dia, asi como un acceso mas simple para los usuarios al evitar la necesidad de un registro especifico para nuestra aplicacion. Este incremento ha sido testeado mediante un test unitario basado en Selenium que ha comprado exitosamente su comportamiento.
7. CSS: El incremento consiste en dotar de apariencia y minimalismo a nuestro módulo. Esto aporta ventajas como la separación del contenido y presentación, flexibilidad, unificar el diseño de las páginas de inicio, optimizar los tiempos de carga, accesibilidad y estructura, limpieza del código fuente y continuidad.
8. CI con herramientas open source: El incremento ha consistido en crear un entorno de CI/CD sin utilizar servicios externos y solo herramientas open source, como Jenkins y Nginx. El sistema está corriendo en una Raspberry que permite a través de esta URL acceder tanto a Decide como al panel de control de Jenkins. Desde aquí podemos acceder a las builds, que corren las 3 ramas GX y Master. A todas les pasamos los tests cuando se detecta una pull request, merge o push, y además en master se despliega en heroku. 
Entre otras, he utilizado proxys inversos, Nginx, Jenkins, Heroku, ngrok, y creación de servicios automáticos en la máquina como el despliegue de G1. Con esto se ha logrado un sistema funcional que gestiona la integración y despliegue de cualquier proyecto software, con código reutilizable e independiente de terceros todo gestionado de forma interna y con librerías open source. Se ha creado una guía paso por paso en la enseñanza virtual en la carpeta prácticas 2021 servidor raspberry CICD donde se detallan todos los pasos a seguir. Esta aportación no sólo es útil para decide, sino para cualquier otro proyecto software y la facilidad de rehacer los pasos con la guía facilita el proceso completo guiando al usuario en todas las etapas.

### Visión global del proceso de desarrollo

Para gestionar la organización del trabajo, nos dividimos cada uno para realizar un incremento funcional. En este caso, no ha habido la necesidad de tener un Project Manager ya que hemos sabido repartirnos la tarea bien entre todos. 
Para la integración continua hemos utilizado Jenkins, que es un servidor open source para CI. Se han creado 4 proyectos correspondientes a las ramas G1,G2,G3 y Master. Con la ayuda de un webhook se detecta automáticamente cuando se hace push y pull request y automáticamente se construye la rama correspondiente. Por ejemplo, si se hace un commit en G1 se construye en G1, si se hace una pull request de G1 a master se construye en master.
El script que se ha usado es el siguiente:
-	En G1 se testea account y se despliega el proyecto en remoto
-	En G2 se testea Visualizer y PostProc
-	En G3 se testea Booth
-	En master se pasa todo los test correspondientes y se monta el proyecto en Heroku
       
Para el análisis de código intentamos enlazar Codacy con Jenkins, pero nos fue imposible poder arreglar los fallos que teníamos, y sumado a que teníamos que realizar otras tareas, decidimos no incluir análisis de código en nuestro proyecto.

Para hacer un seguimiento del trabajo de cada uno, hemos utilizado Clockify, que es una herramienta que permite ver las horas que ha trabajado cada integrante del grupo. 

Para comunicarnos entre nosotros hemos utilizado principalmente Discord, que es un servicio de mensajería instantánea de chat de voz donde realizábamos reuniones periódicas para ver el estado del proyecto y comprobar las cosas que quedaban por realizar.  También utilizábamos esta herramienta para enseñar la pantalla e intentar arreglar cualquier fallo que tuviéramos.

Además, hemos usado la aplicación WhatsApp para acordar las fechas de las reuniones y para alertar sobre el fallo de alguno de los incrementos realizados.

Para realizar la documentación, hemos utilizado la herramienta Google Drive, que nos permite trabajar de manera síncrona, pudiendo trabajar varias personas a la vez en el mismo documento, y viendo los cambios que realiza cada uno de los miembros al instante. 

Para la gestión del código hemos utilizado un repositorio Github donde se almacenaba todo el código del proyecto y veíamos la evolución de cada una de las funcionalidades del proyecto mediante la realización de commits. En dicho repositorio hemos seguido la una estrategia de ramas en la cuál desde master salió una rama develop, la cuál a su vez se dividió en tres ramas, una por cada grupo. De cada una de estas ramas salía una rama develop a la que porseguían ramas de feature y test. Para cada funcionalidad se creó una rama. También se estableció una plantilla de commit:
feat(): Titulo descriptivo
Descripción

A continuación mostraremos un ejemplo de proceso llevado a cabo para realizar cada uno de los incrementos funcionales de un Milestone:

1.	Primero se crea la incidencia en GitHub, se le asignan las etiquetas correspondientes, se crea la rama correspodiente a la tarea y se le asigna a uno o a varios miembros del grupo, que serán los encargados de resolverlo. Se coloca en la columna To Do
2.	Una vez se empieza a trabajar en la tarea, se pasa a la columna In Progress, donde permanecerá mientras no se acabe la tarea. Cuando se concluya, se pasa a la columna In Review, donde permanecerá hasta que un miembro la revise.
3.	Se comunica al resto del grupo que la tarea está finalizada, procediendo algún miembro del grupo a la revisión de la misma. Una vez que se comprueba que funciona bien, se pasa la tarea a la columna Done, y se mergea dicha rama a la rama G1-Develop
4.	Cuando están todos los cambios mergeados en la rama G1-develop, se comprueba que funciona bien y se mergea primero a la rama develop(que es compartida con el resto de grupos del proyecto), y posteriormente se pasa a la rama master. 
5.	Con esto, todos los cambios a implementar en el Milestone quedarían visibles en la rama Master.


### Entorno de desarrollo

Para la ejecución del proyecto todos los miembros del equipo “decide-part-mulhacen-1” han utilizado el siguiente entorno de desarrollo:

Herramientas obligatorias:

* IDE: Visual Studio Code 1.62.3 + Python 3.9.7 64 bits
* Gestión del código: Git 2.34.1 & GitHub.com
* SO: Ubuntu 20.04.3 LTS

Herramientas opcionales:

* Putty 0.76: La hemos usado para realizar conexiones con el servidor CICD en raspberry
* VNCViewer 6.21.1109:  La hemos usado para realizar conexiones con el servidor CICD en raspberry
* Raspberry: R4 Model B 8GB, en Raspbian OS 2021-07-15.

(Para poder desplegar la aplicación deberemos tener instalado Ubuntu y cumplir una serie de pasos para que funcione el sistema al completo)


### Arranque del sistema

1. Clonamos el repositorio https://github.com/joszamama/decide en nuestra máquina.
2. Con la terminal accedemos al directorio donde la hayamos descargado, y creamos un entorno virtual con los siguientes pasos:

`$ python3 -m venv decide-env (creamos)`
`$ source decide-env/bin/activate (accedemos)`
`$ sudo pip install -r requirements.txt (instalamos las dependencias)`
`$ cd decide && sudo nano local_settings.py (configuramos la base del proyecto)`
`$ sudo su – postgres`
`$ psql -c "create user master with password ‘decide’"`
`$ psql -c "create database master owner master"`
`$ exit`
`$ ./manage.py migrate && ./manage.py createsuperuser`
`$ ./manage.py runserver`

Con estos comandos hemos creado un entorno virtual llamado decide-env activado y con todos los requisitos instalados para correr satisfactoriamente el proyecto decide. Además, hemos realizado las migraciones de la base de datos, creado el superusuario que gestionará decide y la base de datos necesaria para el proyecto. Para finalizar, ejecutamos el proyecto para poder ver su contenido.

Ahora ya podemos realizar todos los ajustes y cambios necesarios al proyecto decide, trabajando con Git y GitHub como gestor de código. Todos los cambios realizados al repositorio deberán seguir la estrategia de ramas y de plantilla de commits que se facilitan en la wiki del proyecto G1, creando las issues correspondientes al grupo de trabajo y asignándolas, transfiriéndola a través de los diferentes estados y marcándolas con las etiquetas necesarias.

### Sistema en Raspberry:

Hemos convertido una raspberry en un servidor CICD al que nos conectamos desde VNCViewer. He creado una guía de instalación y configuración del entorno en: 

***
[Guía Raspberry](https://1984.lsi.us.es/wiki-egc/index.php/Gu%C3%ADa_para_la_Instalaci%C3%B3n_de_entorno_de_CI/CD_en_Rasperry_Pi)
***

Lo que hace este sistema es que a través de un webhook en GitHub detecta automáticamente los push, merges y pull requests que se hacen al repositorio en las ramas G1, G2, G3 y master. Se baja el proyecto de la rama correspondiente y se buildea y se pasan los tests correspondientes a cada una de las ramas.

* G1: account
* G2: visualizar y postproc
* G3: booth
* Master: todos los anteriores

Además, con la ayuda de la herramienta NGROK hemos desplegado G1 y Master en Heroku. 

### Despliegue de las prácticas

Para desplegar el proyecto en Heroku y Docker se han realizado la guía íntegra de las prácticas 4 y 6, y los archivos relevantes de configuración son los siguientes:

### Requirements.txt

`Django==2.0`
`pycryptodome==3.6.6`
`djangorestframework==3.7.7`
`django-cors-headers==2.1.0`
`requests==2.18.4`
`django-filter==1.1.0`
`psycopg2==2.8.4`
`django-rest-swagger==2.2.0`
`coverage==4.5.2`
`django-nose==1.4.6`
`jsonnet==0.12.1`
`django-heroku`
`gunicorn`
`django-sslserver`
`social-auth-app-django`

### Local_settings.py

`ALLOWED_HOSTS = ["*"]`

`# Modules in use, commented modules that you won't use`
`MODULES = [`
    `'authentication',`
    `'account',`
    `'base',`
    `'booth',`
    `'census',`
    `'mixnet',`
    `'postproc',`
    `'store',`
    `'visualizer',`
    `'voting',`
`]`
`BASEURL = 'http://localhost:8000/'`

`APIS = {`
    `'authentication': BASEURL,`
    `'account': BASEURL,`
    `'base': BASEURL,`
    `'booth': BASEURL,`
    `'census': BASEURL,`
    `'mixnet': BASEURL,`
    `'postproc': BASEURL,`
    `'store': BASEURL,`
    `'visualizer': BASEURL,`
    `'voting': BASEURL,`
`}`

`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.db.backends.postgresql',`
        `'NAME': 'master',`
        `'USER': 'master',`
        `'HOST': '127.0.0.1',`
        `'PASSWORD': 'decide',`
        `'PORT': '5432',`
    `}`
`}`

`# number of bits for the key, all auths should use the same number of bits`
`KEYBITS = 256`


### Enlaces de descarga:
* Git: https://git-scm.com/downloads
* Visual Code Studio: https://code.visualstudio.com/
* Ubuntu: https://ubuntu.com/download/desktop 
* Putty: https://www.putty.org/
* Python: https://www.python.org/downloads/
* Raspbian: https://www.raspbian.org/
* VNCViewer: https://www.realvnc.com/es/connect/download/viewer/

### Ejercicio de propuesta de cambio

Implementaremos una nueva autenticacion mediante redes sociales, en este caso GitHub.

Primero crearemos la issue asociada a dicha nueva tarea, en la que describiremos en su titulo
brevemente en que consiste para posteriormente en el cuerpo de la tarea describir mas en profundidad
que debe implementar este nuevo cambio, asi como le asignaremos una etiqueta de "enhacemente" y la correspondiente
a la prioridad de la misma. Una vez creada y asignada a la(s) persona(s) responsables
de la misma procederemos a crear una nueva rama desde G1-develop, la cual tendrá el nombre de 
G1-feature/LoginGitHub. Una vez comencemos a realizar la implementación pasaremos la tarea en el tablero
de "To do" a "In progress", entonces, en local, haremos un git pull para actualizar nuestro árbol de ramas para 
posteriormente mediante un git checkout G1-feature/LoginGitHub acceder a la misma. 

Ya situados en nuestra rama de trabajo realizaremos los cambios pertinentes en los archivos necesarios 
para implementar este nuevo login, para realizar los distintos commits que sean pertinentes, cada vez que 
se realice uno de ellos, realizaremos un "git add ." para añadir a la fase de stage todos los cambios realizados
hasta el momento, seguido de un git commit el cual rellenaremos en la primera linea con 
el titulo compuesto por feat(LoginGitHub): <Breve descripcion de que añade el commit>, un espacio en blanco
y continuaremos enumerando aquellos cambios o implementaciones que se realicen asi como donde se han hecho,
tras esto al salir del editor de texto se realizará el commit en cuestion y haremos un git push para subir los
cambios al repositorio remoto. Repetiremos este proceso tantas veces como commits realicemos durante la implementación.
Cuando demos por completada la implementación pasaremos la tarea en el tablero a "In review", y procederemos a 
realizar una pull request a nuestra rama G1-develop desde la interfaz web de GitHub.
Cuando esta pull request sea aceptada moveremos la tarea a "Done" y cerraremos la misma.

A continuacion crearemos una nueva tarea asociada a los test de la misma siguiendo el mismo procedimiento que al principio 
pero asignadole una etiqueta de "test" y la prioridad de esta. Crearemos una nueva rama desde 
G1-develop con nombre G1-feature/TestLoginGitHub, realizaremos los mismos pasos que anteriormente para cambiar a esta rama
en local, crearemos las pruebas pertinentes y se realizaran los commits que sean necesarios siguiendo el mismo
procedimiento. Una vez finalizados moveremos nuestra tarea de test a "In review" y crearemos la pull request desde esta rama 
a la rama G1-develop. Una vez esta sea aceptada se moverá la tarea a "Done" y se cerrará.

Cuando tengamos nuestras tareas finalizadas y correctamente implementadas, solicitaremos la pull request a nuestra rama principal
G1, donde se comprobarán todos los test desde nuestro sistema de CI, si estos pasan correctamente se desplegará el contenido de dicha
rama en remoto. Una vez todo se encuentre bien implementado junto a los incrementos de los compañeros, en dicha rama, se realizará una pull 
request de esta a la rama "develop", desde donde se implementará correctamente junto con las ramas de los demas grupos.
Una vez todas las ramas esten correctamente implementadas, procederemos a realizar una pull request final a master, desde donde 
tras realizarse los test, se desplegará en heroku.


### Conclusiones y trabajo futuro

Gracias a la utilización de la plataforma Linux y el modelo de desarrollo de código abierto (Open Source), hemos llevado a cabo la implementación de software robusto siguiendo principios de diseño de un sistema crítico y de bajo costo de construcción en software. Usar Ubuntu ha sido todo un desafío que nos ha supuesto horas de aprendizaje para llegar a dominarlo y exprimir todo su potencial. La curva de aprendizaje ha sido lenta pero ha merecido la pena, ya que la experiencia de usar un entorno Linux debe ser obligatoria para cualquier Ingeniero de Software.

También hemos reforzado conocimientos ya antes adquiridos como el uso de GitHub para el almacenamiento y gestión de nuestro código. Nos ha ayudado a integrarnos perfectamente con el resto de grupos, estableciendo una estrategia de ramas que hemos seguido a raja table y ha sido todo un éxito. Además, hemos fomentado varias soft skills así como el trabajo en equipo y entre equipos que nunca antes habíamos practicado. También hemos potenciado nuestros conocimientos en la creación de la documentación del proyecto.

Se puede decir que con la integración continua garantizamos la calidad del producto, ya que al aplicarla día a día es la mejor decisión que puede llegar a tener cualquier equipo de desarrollo. De esta manera se evitan grandes problemas en la elaboración o desarrollo de los productos. Esto es fundamental para cualquier proyecto ya que se vuelven competitivos, con mayor eficiencia.

Para terminar, creemos que EGC nos ha aportado mucho como estudiantes de último año, ya que durante el grado se nos enseña habilidades matemáticas y de diseño de algoritmos, dejando atrás algunas competencias tan importantes como aprender a gestionar el código, a gestionar un repositorio, a integrar funcionalidades con otros equipos y a desplegar nuestrar propias aplicaciones. Además, aprender a utilizar nuevos programas siempre nos aporta un plus en nuestros conocimientos y experiencia, ya que ampliamos el abanico de tecnologías utilizadas.

Respecto al trabajo futuro, creemos que hay varios puntos a mejorar. El primero sin lugar a dudas sería el diseño de la página, que a nuestro parecer es muy básico y podría estar más cuidado. Además, sería ideal que la aplicación se pudiera usar en más idiomas y que contara con una interfaz traducible. Entrando en funcionalidades, cuesta entender que algunos procesos no estén automatizados, ya que se cae en la redundancia. Por ejemplo, al crear una votación sería muy práctica tener la opción de añadir a todos los usuarios en el censo, sin necesidad de tener que introducirlos manualmente.
Respecto al módulo de cabina, sería todo un avance que existiera una pestaña para la vista de cabina desde la vista admin y se pudiera seleccionar desde ahí la votación deseada. Así nos ahorraríamos tener que acceder a booth desde la URL. Para finalizar, en el módulo de voting, el botón de stop y el de recuento deberían unificarse. Es decir, hacer el recuento automáticamente después de hacer una votación.
