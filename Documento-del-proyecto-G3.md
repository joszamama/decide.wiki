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

### Resumen ejecutivo (800 palabras aproximadamente)

En la realización de este proyecto hemos necesitado integrarnos con otros 2 grupos, para cubrir la totalidad de los módulos, debido a que decide es un proyecto con una arquitectura modular y cada apartado es completamente independiente del otro. Las primeras fases del proyecto se basaban en la comprensión del proyecto y en decidir sobre que módulo queríamos trabajar. Una vez decidido los módulos de trabajos, establecimos una estrategia de integración para que una vez realizadas las funcionalidades estas sean fáciles de integrar con los demás y tengamos los mínimos problemas posibles.

En nuestro grupo hemos tocado los módulos de votación y de cabina de votación:

Estos módulos tienen mucho que ver entre sí debido a que cabina de votación es la interfaz de votación, por ello nosotros realizamos 3 incrementos que tocan ambos módulos, que realmente son 6 incrementos. Realizamos la respuesta si/no y su respectiva interfaz, la opción de añadir varias preguntas en una misma votación y la opción de responder las preguntas por preferencia. Estos cambios en la aplicación nos dan mucho mas juego a la hora de crear votaciones de distintos tipos y sobre las que poder obtener resultados diversos y mas sesgados.

Mediante este proceso hemos ido realizando tests constantemente para comprobar el correcto funcionamiento de todas las funcionalidades que íbamos creando, ya que detectar los fallos a tiempo es muy importante en los proyectos software, para que su coste no aumente exponencialmente. Tuvimos que crear tests de todas nuestras funcionalidades, y de distintos tipos, y corregir los tests ya proporcionados por decide, debido a que con los cambios realizados estos se quedaron anticuados.
### Descripción del sistema (1.500 palabras aproximadamente)

se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente.

### Entorno de desarrollo (800 palabras aproximadamente)

Para llevar a cabo este proyecto, hemos usado varias aplicaciones para el correcto funcionamiento y despliegue de nuestra aplicación. En primer lugar, para la instalación de Ubuntu, hemos usado particiones de disco duro, ya sea usando discos externos o el interno, ya que es la forma más óptima de realizar la instalación de Ubuntu, para que luego las aplicaciones funcionen correctamente. Una vez instalado Ubuntu en nuestros equipos, pasamos a instalar el proyecto de decide y comprobar que funcionan a la perfección, tanto el proyecto como la base de datos correspondientes. 

Cuando tenemos instalado decide, seleccionamos nuestro entorno de desarrollo, que en nuestro caso ha sido Visual Studio Code, de la que usamos la versión 1.63.2, mediante esto podemos realizar los cambios en decide y crear las funcionalidades requeridas para nuestro incremento. Una vez que tenemos los cambios, usamos GitHub para el repositorio y la gestión del código fuente, aquí usamos una estrategia de ramas, mediante la cuál realizamos la integración con los demás grupos, usaremos la plantilla Karma para la realización de commits, que seguirá el modelo <type>(<scope>): <subject>, en la que tendremos distintos tipos dependiendo de cómo sea el commit.

Con las funcionalidades creadas, llega el momento de desplegar la aplicación, en nuestro caso contamos con 3 despliegues. El despliegue en local, que es el que nos proporciona la aplicación de decide, con el ./manage.py runserver. El despliegue en una máquina virtual, para el que usamos Vagrant, mediante el cual el fichero proporcionado por la aplicación decide, cambiando algunos parámetros de Vagrantfile, una vez realizamos estos cambios, con el comando vagrant up realizamos el despliegue en la maquina virtual. En último lugar, realizamos el despliegue en Heroku, mediante el cual lanzamos la aplicación a la web, esto lo hemos realizado creando la aplicación, luego de esto hacemos un remote y un push con lo que ya tendríamos la aplicación desplegada en la red y completamente funcional

### Ejercicio de propuesta de cambio

se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

### Conclusiones y trabajo futuro

se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega
