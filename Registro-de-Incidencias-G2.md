# Plantilla
### Id: Identificador de la incidencia. Seguirá el patrón I-xxx, siendo la primera I-001.
### Título: Descripción a alto nivel de la incidencia
### Contenido de la incidencia:
* Descripción: Descripción detallada del problema
* Recreación: pasos realizados que han dado lugar a encontrar la incidencia. Pueden aparecer capturas de pantalla para aclarar los pasos seguidos:
  * 1- ...
  * 2- ...
  * 3- ...
  
* Equipo: Equipo de los pertenecientes al proyecto al que se le asigna la incidencia. Dicho equipo es el encargado de resolver la incidencia.


# Ejemplo de incidencia
### Id: I-001
### Título: Fallo al iniciar sesión desde Heroku
### Contenido de la incidencia:
* Descripción: Al intentar iniciar sesión como administrador del sistema desplegado en Heroku, se produce un error de autenticación.
* Recreación:
  * 1- Abrir el sistema en Heroku
  * 2- Acceder a la sección /admin
  * 3- Introducir usuario y contraseña
  * 4- Aparición del error
* Equipo: G2


# Registro de incidencias
### Id: I-001
### Título: Tests del método "Imperiali"
### Contenido de la incidencia:
* Descripción: Cuando se intenta hacer un testeo del método "Imperiali" este devuelve un error al realizarse la carga de datos, estos no se cargan como es esperado, además es necesario incluir un punto en los numeros <999.
* Recreación:
  * 1- Creo un test del metodo imperiali en postproc
  * 2- Al compararlo no es igual el dato introducido al esperado
* Equipo: G2