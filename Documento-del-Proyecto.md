# Decide-Full-Guadalfeo-Autenticación
* **Grupo:** 1
* **Curso escolar:** 2020/2021
* **Asignatura:** Evolución y gestión de la configuración
* **Milestone en el que se entrega la documentación:** M3/M4

# Miembros del equipo (en orden alfabético según apellido): escala de 1 al 10 con el esfuerzo hecho en el proyecto (10 mayor implicación, 1 menor implicación):
* Alonso Díez, Jaime: 9
* Fuentes Goméz, Alejandro: 7
* Moreno Olmo, Miguel Ángel: 8 
* Muñoz Ramírez, Víctor: 10
* Reina Gutiérrez, Enrique: 10

# Enlaces de interés
* [Repositorio de código](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion)
* [Sistema desplegado](https://decide-full-guadalfeo-auth.herokuapp.com/)
* [Repositorio de Drive](https://drive.google.com/drive/folders/1iEMSawpNrVm-pF0W8jufhzuvyAllUhWg?usp=sharing)

## Resumen Ejecutivo

## Indicadores del proyecto

### Leyenda

* **Commits:** solo contar los commits hechos por miembros del equipo, no los commits previos
* **LoC (líneas de código):** solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* **Test:** solo contar los tests nuevos realizados por el equipo 
* **Issues:** solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* **Incremento:** principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Tablas de Indicadores

Para contabilizar correctamente el desempeño de cada miembro no es suficiente una tabla individual, ya que se ha realizado una implementación por parejas de modo que buena parte del trabajo es compartido. Por ello, se incluye una tabla individual, otra por parejas, y otra en la que se han procesado esos datos reflejando la realidad del proyecto.

#### Indicadores individuales sin procesar					

| Miembro del Equipo        | Horas | Commits | LoC | Test | Issues | Incremento |
|:--------------------------|:------|:--------|:----|:-----|:-------|:-----------|
| Alonso Díez, Jaime        |  12,3 |   22    | 148 |  12  |    0   |  2       |
| Fuentes Goméz, Alejandro  |  11,3 |    3    |  23 |  2   |    0   |  0        |
| Moreno Olmo, Miguel Ángel |  22,4 |   13    | 295 |  10  |    2   |  3        |
| Muñoz Ramírez, Víctor     | 26,38 |   29    | 1842|  39  |    1   |  3        |
| Reina Gutiérrez, Enrique  | 40,35 |   129   |17779|   3  |   10   |  3        |
| **TOTAL**                 |112,73 |   196   |20087|  66  |   13   |  11       |

#### Indicadores por parejas					

| ID Pareja        | Commits | LoC | Test |
|:--------------------------|:------|:--------|:----|
| Pareja 1      |   38    | 466   |  24  |
| Pareja 2      |   158   | 19621 |  42  |
| **TOTAL**     |   196   | 20087 |  66  |

#### Indicadores individuales tras procesado				

| Miembro del Equipo        | Horas | Commits | LoC | Test | Issues | Incremento |
|:--------------------------|:------|:--------|:----|:-----|:-------|:-----------|
| Alonso Díez, Jaime        |  12,3 |   20    | 178 |  12  |    0   |  2       |
| Fuentes Goméz, Alejandro  |  11,3 |   13    |  83 |  2   |    0   |  0        |
| Moreno Olmo, Miguel Ángel |  22,4 |   20    | 295 |  10  |    2   |  3        |
| Muñoz Ramírez, Víctor     | 26,38 |   38    | 1900|  39  |    1   |  3        |
| Reina Gutiérrez, Enrique*  | 40,35 |   50   | 2100|   9**  |   10   |  3        |
| **TOTAL**                 |112,73 |   141   | 4556|  63  |   13   |  11       |

*: Muchos commits son de una única linea modificando travis etc, aprox 67 commits útiles y LOC se aplica lo mismo mas reimport del proyecto entero, líneas útiles aprox. 2300

**: Revisión de tests que resultaron en elaborarlos de nuevo: 6 

## Integración con otros equipos
* [Decide-Full-Guadalfeo-Cabina:](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina) Se incluyó el acceso a las vistas de votación desde la página principal tras logeo. Se añadieron dos metodos a la API del módulo para obtener un VotingUser a partir del token y para obtener el sexo de un VotingUser. Por último se añadió una visualización de las votaciones disponibles desde la página principal.
* [Decide-Full-Guadalfeo-Votaciones:](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones) Se incluyó que para los usuarios la posibilidad de elegir la candidatura a la que pertenecen.
* [Decide-Full-Guadalfeo-Visualización:](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion) Se actualizó el menú principal para que fuese consistente con el resto de módulos. Además, se subsanaron errores en el listado de votos debidos a nuestro módulo. Estos cambios están reflejados en nuestro repositorio, pero no es seguro que esté en el suyo ya que no lo comunicaron.

## Descripción del sistema

## Visión Global del proceso de desarrollo

## Entorno de desarrollo
### Entornos utilizados por el equipo

#### Aspectos generales
* Todos los miembros han utilizado la versión de Python 3.8.5 como lenguaje.

#### Aspectos individuales
* Hay un integrante del grupo, Enrique Reina Gutiérrez, que ha realizado una partición en su dispositivo y ha utilizado Ubuntu 20.04 de forma nativa en su ordenador, utilizando PyCharm para programar.

* Hay un integrante del grupo, Alejandro Fuentes Gómez, que ha utilizado una máquina virtual para el desarrollo del proyecto, en concreto VirtualBox 6.1 con Ubuntu 20.04 LTS, utilizando Visual Studio Code para programar.

* El resto de integrantes han utilizado una máquina virtual para el desarrollo del proyecto, en concreto VirtualBox 6.1 con Ubuntu 20.04 liver server, utilizando Visual Studio Code para programar.

### Dependencias

Para el correcto funcionamiento de la aplicación, poder trabajar con el código, implementar las extensiones planificadas, integrar los cambios de otros modulos, probar la aplicación de forma completa y exhaustiva comprobando la cobertura de las pruebas, así como el despliegue en local y en Heroku; ha sido necesaria la instalación de las siguientes dependencias:
* Django versión 2.0
* Pycryptodome versión 3.6.6
* Django REST Framework versión 3.7.7
* Django Cors Headers versión 2.1.0
* Requests versión 2.18.4
* Django Filter versión 1.1.0
* Pyscopg2 Binary versión 2.7.4
* Django REST Swagger versión 2.2.0
* Coverage versión 4.5.2
* Django Nose versión 1.4.6
* Jsonnet versión 0.12.1
* Django Allauth versión 0.44.0
* Django Social Auth App versión 4.0.0
* Parameterized versión 0.8.1
* Selenium
* Django Heroku
* Gunicorn
* Python Telegram Bot

De forma adicional a estas dependencias será necesaria la instalación de otras herramientas:
* Extensión de Selenium IDE para nuestro navegador (Implementación de pruebas de interfaz de usuario)
* Navegador Chromium y chromedriver (Ejecución de pruebas de interfaz de usuario)
* Locust (Ejecución de pruebas de carga)
* Docker y Docker Compose (Despliegue en contenedores)

### Proceso de instalación

#### Sistema y preparación del entorno
En caso de querer trabajar en una máquina virtual será necesaria la versión de VirtualBox 6.1 con la imagen de Ubuntu 20.04 live server o Ubuntu 20.4 LTS instalada. En caso de querer trabajar de forma nativa deberemos tener un dispositivo o partición de uno con el sistema operativo Ubuntu 20.4 LTS. 

Una vez tengamos nuestro sistema Ubuntu lo primero que deberemos hacer será instalar las siguientes herramientas:
* Git (Control de versiones)
* Pip (Gestión de paquetes Python)

Tras esto, clonaremos el repositorio del proyecto a nuestro sistema a través del siguiente enlace:<br/>[https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-General.git](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-General.git)

A continuación, crearemos un entorno virtual: `python3 -m env nombreEntorno`

Una vez haya sido creado accederemos a él: `source nombreEntorno/bin/activate`

Para instalar las dependencias antes mencionadas deberemos ir a la carpeta de nuestro proyecto clonado donde se encuentre el archivo requirements.txt.
<br/>Desde ahí ejecutaremos el siguiente comando para instalarlas: `pip install -r requirements.txt`

#### Creación y configuración de la base de datos
En primer lugar, desde nuestro entorno deberemos instalar la siguiente herramienta:
* Postgres (Gestión de la base de datos)

Tras esto deberemos realizar las siguientes acciones:

* Acceder a postgres: `sudo su - postgres`
* Crear el usuario de la aplicación: `psql -c "create user decide with password 'decide'"`
* Crear la base datos y asociarla a nuestro usuario: `psql -c "create database decidegeneral owner decide"`
* Dar permisos al usuario para crear bases de datos (necesario para la ejecución de tests): `psql -c "ALTER USER decide CREATEDB"`
* Salir de postgres: `exit`

#### Despliegue en local
Para este tipo de despliegue deberemos entrar en la carpeta decide donde se encuentra el archivo manage.py. Una vez dentro ejecutaremos las siguientes acciones:

* Crear un archivo _local_settings.py_ a partir de _local_settings.example.py_. En este archivo será necesario modificar:
  * La URL de _BASEURL_ con el valor que prefiramos, por ejemplo: _'http://localhost:8000'_.
  * Las URLs de _APIS_ por _BASEURL_.
  * El valor de _NAME_ a _'decidegeneral'_.
  * El valor de _PASSWORD_ a _'decide'_.
  * El valor de _USER_ a _'decide'_.
  * El valor de _HOST_ a _'localhost'_.
* Migrar el proyecto a nuestra base de datos: `python ./manage.py migrate`
* Crear un superusuario (necesario para acceder a la parte de administración): `python ./manage.py createsuperuser`
(Las dos últimas acciones no será necesario realizarlas de nuevo a menos que hagamos un flush de la base de datos.)
* Lanzar la aplicación en local: `python ./manage.py runserver`

## Gestión de incidencias

## Gestión del código fuente

## Gestión de la construcción e integración continua

## Gestión de liberaciones, despliegue y entregas

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro