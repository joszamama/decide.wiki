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


### Descripción del sistema (1.500 palabras aproximadamente)

se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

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
