### Indicadores del proyecto

| Miembro del Equipo  | Horas | Commits  | LoC | Test  | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| José Antonio Zamudio Amaya  | 32 | 49 | +1800  | 0  | 9  | Entorno CICD opensource  |
| TOTAL | tHH | tXX | tYY |	tZZ | tII | Descripción breve |

### Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

    Decide-part-mulhacen-2: breve descripción de la integración
    Decide-part-mulhacen-3: breve descripción de la integración

### Resumen ejecutivo (800 palabras aproximadamente)

Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

### Descripción del sistema (1.500 palabras aproximadamente)

se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente.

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


### Arranque del sistema:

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
[Guía Raspberry](https://1984.lsi.us.es/wikiegc/index.php/Gu%C3%ADa_para_la_Instalaci%C3%B3n_de_eNtorno_de_CI/CD_en_Rasperry_Pi)
***

Lo que hace este sistema es que a través de un webhook en GitHub detecta automáticamente los push, merges y pull requests que se hacen al repositorio en las ramas G1, G2, G3 y master. Se baja el proyecto de la rama correspondiente y se buildea y se pasan los tests correspondientes a cada una de las ramas.

* G1: account
* G2: visualizar y postproc
* G3: booth
* Master: todos los anteriores

Además, con la ayuda de la herramienta NGROK hemos desplegado G1 y Master en Heroku. 

### Despliegue de las prácticas:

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

se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

### Conclusiones y trabajo futuro

se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega

