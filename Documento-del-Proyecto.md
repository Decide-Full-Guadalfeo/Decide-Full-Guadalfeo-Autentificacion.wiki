## Resumen Ejecutivo

El módulo presente, que se corresponde con la autenticación del sistema de votación "Decide", proporciona una vista principal que incluye un menú que permite el Login a través de diferentes tecnologías: Google, GitHub y LinkedIn; y Registro de un usuario. Además permite la funcionalidad de modificar el perfil del usuario y navegar a los diferentes módulos con los que se realizó la integración. Por último tenemos la funcionalida de completar el perfil de un usuario en caso que el Login sea a través de las tecnologías presentadas.

### Indicadores del proyecto

#### Leyenda

* **Commits:** solo contar los commits hechos por miembros del equipo, no los commits previos
* **LoC (líneas de código):** solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* **Test:** solo contar los tests nuevos realizados por el equipo 
* **Issues:** solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* **Incremento:** principal incremento funcional del que se ha hecho cargo el miembro del proyecto

#### Tablas de Indicadores

Para contabilizar correctamente el desempeño de cada miembro no es suficiente una tabla individual, ya que se ha realizado una implementación por parejas de modo que buena parte del trabajo es compartido. Por ello, se incluye una tabla individual, otra por parejas, y otra en la que se han procesado esos datos reflejando la realidad del proyecto.

##### Indicadores individuales sin procesar					

| Miembro del Equipo        | Horas | Commits | LoC | Test | Issues | Incremento |
|:--------------------------|:------|:--------|:----|:-----|:-------|:-----------|
| Alonso Díez, Jaime        |  12,3 |   22    | 148 |  12  |    0   |  Modelo Voting User, Login LinkedIn y vistas html |
| Fuentes Goméz, Alejandro  |  11,3 |    3    |  23 |  2   |    0   |  Login Github, modificar perfil y vistas Html y css |
| Moreno Olmo, Miguel Ángel |  22,4 |   13    | 295 |  10  |    2   |  Login Linkedin, modificar perfil y vistas Html y css|
| Muñoz Ramírez, Víctor     | 32,38 |   29    | 1842|  94  |    1   |  Login Google, Registro, Login con usuario registrado y completar perfil|
| Reina Gutiérrez, Enrique  | 40,35 |   129   |17779|   3  |   10   |  Login Google, Login Github, Registro, Login con usuario registrado y completar perfil|
| **TOTAL**                 |112,73 |   196   |20087| 121  |   13   |  - |

##### Indicadores por parejas					

| ID Pareja        | Commits | LoC | Test |
|:--------------------------|:------|:--------|:----|
| Pareja 1      |   38    | 466   |  24  |
| Pareja 2      |   164   | 19621 |  97  |
| **TOTAL**     |   196   | 20087 | 121  |

##### Indicadores individuales tras procesado				

| Miembro del Equipo        | Horas | Commits | LoC | Test | Issues |
|:--------------------------|:------|:--------|:----|:-----|:-------|
| Alonso Díez, Jaime        |  12,3 |   20    | 178 |  12  |    0   |
| Fuentes Goméz, Alejandro  |  11,3 |   13    |  83 |  2   |    0   |
| Moreno Olmo, Miguel Ángel |  22,4 |   20    | 295 |  10  |    2   |
| Muñoz Ramírez, Víctor     | 32,38 |   38    | 1900|  94  |    1   |
| Reina Gutiérrez, Enrique*  | 40,35 |   50   | 2100|   9**|   10   |
| **TOTAL**                 |112,73 |   141   | 4556|  118 |   13   |

*: Muchos commits son de una única linea modificando travis etc, aprox 67 commits útiles y LOC se aplica lo mismo mas reimport del proyecto entero, líneas útiles aprox. 2300

**: Revisión de tests que resultaron en elaborarlos de nuevo: 6 

[Gráficos para la visualización de los indicadores](https://docs.google.com/spreadsheets/d/1JXXYqzapzyFg1S55-9tzZnEHkOyWAeXv2fh1bFamJ84/edit?usp=sharing)

## Integración con otros equipos
* [Decide-Full-Guadalfeo-Cabina:](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina) Se incluyó el acceso a las vistas de votación desde la página principal tras logeo. Se añadieron dos metodos a la API del módulo para obtener un VotingUser a partir del token y para obtener el sexo de un VotingUser. Por último se añadió una visualización de las votaciones disponibles desde la página principal.
* [Decide-Full-Guadalfeo-Votaciones:](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones) Se incluyó que para los usuarios la posibilidad de elegir la candidatura a la que pertenecen.
* [Decide-Full-Guadalfeo-Visualización:](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion) Se actualizó el menú principal para que fuese consistente con el resto de módulos. Además, se subsanaron errores en el listado de votos debidos a nuestro módulo. Estos cambios están reflejados en nuestro repositorio, pero no es seguro que esté en el suyo ya que no lo comunicaron.

## Descripción del sistema


### Sistema Desarrollado: Autenticación

Listado de los incrementos

* Login con email o usuario y contraseña
* Login con email o usuario y contraseña
* Login con Google
* Login con GitHub
* Login con LinkedIn
* Logout
* Registro de Usuario
* Modificar Perfil
* Completar perfil
* Listado de la visualización de votaciones
* Listado de las candidaturas de los votos no cerrados
* Enlace a las cabinas

Como módulo de autenticación el trabajo a realizar consistía en explorar las diferentes alternativas a la hora de registrarse o iniciar sesión en la plataforma de votación decide.

De forma genérica, se ha definido un estilo sencillo, siguiendo la clásica estructura de menú junto con las posibles opciones: Login y Registro. Además de que la vista principal se encarga de redirigir a los diferentes módulo con los que ha sucedido la integración: cabinas y visualización.

Para el Login, se dispone de una vista sencilla que permite el Login tanto con Usuario como por correo electrónico. Además se ofrece la posibilidad de realizar el Login con una de las siguientes opciones en caso de no haberse registrado desde la misma plataforma: LinkedIn, Google y GitHub.

El Login mediante estas tecnologías crea un usuario pero no un VotingUser (modelo principal de autenticación, más información en la arquitectura) por lo que es necesario que posean de un VotingUser para poder participar en la candidatura y poder acceder a cabinas y votar. Por ello se tuvo que añadir un segundo paso de validación a la hora que denominamos en el proyecto como CompletarPerfil.

En cuanto a ModificarPerfil, se dispone de una vista que muestra la información más relevante con objeto de ser modificada.

Para el Registro, se han incluido los datos requerido por el resto de módulos: Un usuario base de Django junto con la información introducida en el modelo VotingUser: Edad, NIF, Candidatura (modelo creado por el módulo de votación)

### La Arquitectura

El sistema de autenticación se basa en una API sencilla junto a un modelo principal conocido como VotingUser, que tiene la siguiente estructura:

```python
class VotingUser(models.Model):

    user = models.OneToOneField(User, on_delete=models.CASCADE)

    dni = models.CharField(max_length=9, unique=True, validators=[
        RegexValidator(
            regex='^\d{8}[A-Z]{1}$',
            message='El formato debe ser 8 digitos y una letra mayuscula.'
        )
    ], verbose_name="NIF")

    Sexo_Enum = (
        ('Man', 'Man'),
        ('Woman', 'Woman'),
    )
    sexo = models.CharField(max_length=6, choices=Sexo_Enum, default='Woman', blank=False, verbose_name="Gender")

    Titulo_Enum = (
        ('Software', 'Software'),
        ('Computer Technology', 'Computer Technology'),
        ('Information Technology', 'Information Technology'),
        ('Health', 'Health'),
    )
    titulo = models.CharField(max_length=22, choices=Titulo_Enum, default='Software', blank=False, verbose_name="Grade")

    Curso_Enum = (
        ('First', 'First'),
        ('Second', 'Second'),
        ('Third', 'Third'),
        ('Fourth', 'Fourth'),
        ('Master', 'Master'),
    )

    curso = models.CharField(max_length=7, choices=Curso_Enum, default='First', blank=False, verbose_name="Year")
    candidatura = models.ForeignKey(Candidatura, blank=True, null=True, on_delete=models.SET_NULL, verbose_name="Candidature")

    edad = models.PositiveIntegerField(default=18, blank=False, null=False, validators=[MinValueValidator(17), MaxValueValidator(100)], verbose_name="age")

    def __str__(self):
        return self.user.__str__()
```
        
Tenemos la relación OneToOne al usuario de Django, que se encarga de incluir toda la información básica relacionada con un usuario genérico, además de ser compatible con los Forms que ya provee Django para las vistas de registro de Usuario.

El atributo DNI fue introducido por nuestro modulo, para poder así no solo diferenciar a las personas que posean el mismo nombre, sino que tengamos un mayor control respecto a los datos que vinculan a dicho usuario con la Universidad de Sevilla para así poder compara y contrastar información cuando sea necesario.

El atributo Sexo se introduce debido a un requisito funcional del proyecto decide, el cual impide que en la lista de hasta 10 personas de una votación,  puede haber más de 5 personas del mismo género.

El atributo Titulación se introduce debido a un requisito funcional del proyecto ya que se requiere del conocimiento de las titulaciones de los usuarios para poder efectuar la votación.

Al igual que Titulación, el atributo Curso es requerido debido a un requisito funcional del proyecto. Es necesario saber el curso al que pertenece el Usuario.

El atributo Edad fue requerido por el módulo de Visualización para poder elaborar filtrados de los votantes/usuarios por edad ademas del filtrado correspondiente a los atributos anteriores.

El atributo Candidatura se introduce debido a un requisito funcional del proyecto, ya que algunos usuarios pueden presentarse a las diferentes candidaturas. Simplemente es un ForeignKey hacia el modelo creado por el módulo de Votación que se conoce como Candidatura.

### Funcionalidad

Login es el hecho de hacer login en la aplicación, el cual se realiza a través de cuatro opciones diferentes:
      
    • Usuario o Correo y Contraseña de un perfil registrado
    • Login con Google
    • Login con LinkedIn
    • Login con GitHub
      
Para el Login con un perfil que nombraremos VotingUser (como el modelo), en el fichero views.py se crea haciendo uso del RestAPI Framework el controlador encaragdo de Login. 

Como cualquier otro login, si se hace una petición get, el sistema le devuelve la vista que facilita el acceso a la aplicación.

Para el caso de autenticarse (método post del login) pasamos el usuario o correo y contraseña y llamamos a los métodos ofrecidos por Django para realizar el login.

En el caso de que sea posible la autenticación, se le redirige a la vista de inicio con acceso a los elementos no disponible para el usuario sin loggear.

Para el Registro, al igual que con Login, en el fichero views.py se crea el controlador encargado del Registro.

En caso de una petición GET, se presentará el formulario de registro siempre y cuando sea un usuario sin loggear. En el caso de estar loggeado le informa de que ya está loggeado.

Para el caso de una petición POST, primero se comprueba que el formulario es válido. En caso de que sea válido se realiza el proceso de guardar el modelo del usuario en la base de datos.

Acto seguido, se hace un login y se le redirige a la vista de inicio para que pueda acceder a los elementos no disponibles para el usuario sin loggear.

Para la Modificación,  lo mismo que el resto de partes identificadas.

En el caso de una petición GET, se muestra el formulario con los datos a rellenar del usuario, que muestra únicamente lo datos considerados relevantes a modificar.

Para la petición POST simplemente comprobamos que el form sea válido y se actualizan los valores modificados.

Para CompletarPerfil, se limita a ser la mitad del formulario de registro, el cual esta compuesto por lo campos de User y VotingUser. El formulario de completar perfil consta de solo la parte de VotingUser.

El POST de esos datos funciona como se ha indicado en el resto de las funcionalidades explicadas.

Por último, la parte de Navegación. Esta recoge como se enlaza los diferentes módulos. Desde la vista principal alojada en http://BASEURL/, sin haber iniciado se muestra un listado de la visualización de las votaciones (estén cerradas o no) a las que si pinchas en el enlace  te redirecciona a la vista de visualización.

Al igual que con las visualizaciones, se muestran las candidaturas de las votaciones que no están cerradas, que muestra los usuarios que la conforman.

En cuanto a cabinas, simplemente al haber iniciado sesión, hay un enlace que simplemente lleva a una vista implementada por cabinas que se muestran las votaciones disponibles para votar.

### Relación con los otros sistemas

A parte de la navegación implementa en la vista principal, el menú que contiene las opciones de Login, Logout y Registro es compartido por todas las vistas (incluidas las pertenecientes a otros módulos).

Además, se han elaborado dos métodos de API para el módulo de cabinas: GetVotingUser que devuelve el usuario al que corresponde un token que pase en el cuerpo de la petición y GetGenresById, que devuelve el genero del usuario con el id que se pasa en el cuerpo de la petición.

## Visión Global del proceso de desarrollo

El proceso de desarrollo empieza con una lectura por parte de los requisitos del proyecto a realizar. De esta lectura, el jefe de proyecto realiza un desglose de los requisitos en tareas y hace una asignación preliminar entre los miembros del equipo. 

Tras esta asignación, se realiza una reunión con los miembros del equipo, para llegar a un consenso respecto a la división de trabajo propuesta junto con una fecha límite.

En caso de que el equipo no este de acuerdo, se discuten la posibles opciones hasta se llegue a un reparto aceptado por todo el equipo.

El jefe de proyecto genera las tareas en el repositorio de código de GitHub del proyecto y asigna el/los encargados de realizar esa tarea. 

Para el desarrollo de la tarea, el/los miembros del equipo encargados de realizarlo mueven la tarjeta a la columna de en desarrollo. Luego, se crean una rama a partir de la rama develop con el nombre de taskXX_Descripcion.

En cuanto el desarrollo de la tarea haya finalizado, se debe elaborar un informe de incremento que se guarda en Drive, haciendo uso de una plantilla que se puede encontrar en la página de la wiki de enlaces útiles.

Tras el informe, se informa al jefe del equipo el cual se encarga de desarrollar la revisión del trabajo realizado para comprobar que funciona correctamente. 

En caso de encontrar una incidencia, se elabora una tarjeta que registre la incidencia y se asigna a la tabla de incidencias de GitHub. Además se genera un informe de incidencia cuya plantilla se encuentra en Drive y registra esta. La plantilla queda incompleta hasta que se solucione la incidencia. El jefe de proyecto en función de la prioridad de la incidencia se elige quien resuelve la incidencia. El encargado de resolver la incidencia tras solucionar la incidencia, finaliza el informe de incidencia e incluye en este el commit que la resuelve.

Una vez finalizado el informe, se marca la incidencia como resuelta en el repositorio de GitHub que registra y se marca la tarea como resuelta y se mueve a la columna de realizada.

Si la tarea afecta a un módulo externo, se informa al módulo afectado que la tarea esta finalizada y se suben los cambios a la rama asignada al módulo que lo desarrolla al repositorio general compartido entre todos los módulos.

Como ejemplo, vamos a poner la propuesta de cambio de implementar Login con GitHub.

Asumimos el paso de haber tenido la reunión y la tarea  haya sido asignada y creada la tarea en el proyecto asignado al repositorio de código del módulo.

Primero nos creamos una rama que tenga como rama base la rama develop de github a través de github web o desde git. Principalmente nos basamos en GitFlow pero no se sigue tan estrictamente. Es en esta rama donde se integrarán todos lo cambios realizados durante el desarrollo del proyecto para la implementación de nuevas funcionalidades.

Realizamos la investigación pertinente para realizar el cambio. En este caso específico, tenemos que crear primero una app en github desde la configuración del repositorio en configuración de desarrollador donde nos creamos una Oauth app. 

Introducimos los datos deseados y desde django implementamos las url de redirect necesarias junto con la librería social-auth.

Modificamos las url para que exista una que se encargue de gestionar todo el tema de los login con diferentes tecnologías, en nuestro caso /social-auth.

Tras ello, se prueba el funcionamiento en local. Una vez se comprueba que funciona se realiza el informe respectivo de incremento haciendo uso de la plantilla de Drive ya comentada.

El jefe de proyecto revisa el trabajo realizado, y comprueba que la nueva funcionalidad hace lo que debe y no presenta punto débiles.

Al realizar las pruebas identifica que es necesario crear un VotingUser, ya que solo se crea un usuario. Por ello registra la incidencia y decide quien será quien la solucione en función de la prioridad y tipo.

Pongamos para este ejemplo que es el mismo jefe de proyecto. 

Este, en la misma rama de desarrollo de la tarea, resuelve el conflicto añadiendo una restricción que para seguir haciendo uso de la aplicación es necesario crear un VotingUser.

Una vez el fix este realizado y se pruebe, finaliza el informe de incidencias, actualiza el estado de la incidencia en github y sube los cambios al repositorio. Una vez subidos, se hace merge con la rama develop.

Además, se hara merge con la rama deploy que es la encargada de desplegar el sistema en la nube y ejecuta el Travis.

### Herramientas Usadas

En el caso comentado anteriormente no se cubren exactamente lo que viene a ser todo el proceso de desarrollo ya que faltarían las pruebas, de forma que incluimos aquí las herramientas necesarias para el desarrollo de estas.

Por lo general, las herramientas usadas son tanto GitHub Web para la gestión del repositorio como git consola o git de escritorio para trabajar en local. 

Por otro lado, se usa cualquier editor de texto que pueda tener un interpretador de Python como podría ser PyCharm, Visual Studio Code, Note++ y más. 

Para la integración continua se utiliza TravisCi. Es necesario tener en cuenta la configuración del proyecto, ya que esta afecta mucho a la posible ejecución en TravisCi.

Para el despliegue en la nube se usa Heroku. Este es un sistema remoto que ofrece un servicio de computación en la nube como se indica justo al principio y permite la integración continua con la herramienta comentada justo anteriormente, TravisCi.

Se usa otra herramienta que no está relacionada con la funcionalidad como tal pero mide la calidad del código y de las pruebas: codacy. Desde su página podemos ver una panel de configuración que nos muestra la información  relacionada con los bad smells, líneas de código duplicadas, cobertura de las pruebas y más.

Para las pruebas de vista se utiliza selenium y para las de carga, Locust. Selenium existe como addon para los diferentes navegadores que permiten registrar las acciones realizadas en los exploradores y secuenciarlas en sentencias que después pueden ser replicadas por código para poder elaborar como se indican las pruebas de vista. 

Por otro lado, Locust sirve para elaborar una gran cantidad de tráfico en tu servicio, donde indicas la cantidad de usario que quiere que haya como máximo y a que ritmo quieres que vayan incrementandose.

Para la base de datos, se usa postgres.

Por último pero no menos importante, también se usa docker para el despliegue de aplicación en contenedores.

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
  * La URL de _BASEURL_ con el valor que prefiramos, por ejemplo: _'http://localhost:8000'_, y colocarlo encima de _APIS_.
  * Las URLs de _APIS_ por _BASEURL_.
  * Dentro de _DATABASES_ hay que:
    * Cambiar el valor de _NAME_ a _'decidegeneral'_.
    * Añadir el valor de _PASSWORD_ igualado a _'decide'_.
    * Cambiar el valor de _USER_ a _'decide'_.
    * Cambiar el valor de _HOST_ a _'localhost'_.
* Migrar el proyecto a nuestra base de datos: `python ./manage.py migrate`
* Crear un superusuario (necesario para acceder a la parte de administración): `python ./manage.py createsuperuser`
(Las dos últimas acciones no será necesario realizarlas de nuevo a menos que hagamos un flush de la base de datos.)
* Lanzar la aplicación en local: `python ./manage.py runserver`

## Gestión de incidencias
### Proceso de gestión de incidencias internas
Las incidencias internas se deben crear cuando un miembro del equipo de desarrollo detecta una falla en una parte del proyecto en la que no ha participado perteneciente a su subsistema. Estas pasan por las siguientes etapas:
1. El miembro que detecto la falla lo notifica al jefe de proyecto usando los medios de comunicación establecidos.
2. El jefe de proyecto crea en el tablero Kanban del proyecto en la columna _Incidencias_ una tarjeta indicando en esta el título, una breve descripción, la prioridad y el tipo (este podrá ser _bug interno_ o _bug despliegue_), además de asignarle el estado de _identificada_.
3. El jefe de proyecto crea en el repositorio de Drive la copia de la plantilla correspondiente para que sea rellenada.
4. El miembro que detecto la falla rellena la parte a la descripción del problema y los detalles correspondientes a la identificación.
5. El jefe de proyecto actualiza el estado de la incidencia a _resolviendo_ y asigna la resolución de esta siguiendo la siguiente estrategia:
    * Si la incidencia tiene prioridad baja será resuelta por el miembro que la identificó.
    * Si la incidencia tiene prioridad media será resuelta por un miembro que haya participado en el desarrollo de esa parte del proyecto.
    * Si la incidencia tiene prioridad alta o es de tipo despliegue será resuelta por el jefe de proyecto.
6. El miembro asignado resuelve la incidencia realizando el correspondiente commit con los cambios, rellena la información correspondiente a la solución de la incidencia en la plantilla y notifica al jefe de proyecto de la resolución de la incidencia (si es necesario).
7. El jefe de proyecto revisa la resolución aprobándola o no. En caso de que no, se retroalimentará al miembro para que mejore la resolución hasta que sea aprobada actualizando el estado de esta a _resuelta_.
8. El miembro unifica los cambios con la rama de desarrollo del proyecto. 

### Proceso de gestión de incidencias externas
Las incidencias externas se deben crear cuando un miembro del equipo de desarrollo detecta una falla en una parte del proyecto en la que no ha participado perteneciente a otro subsistema o se notifica de una falla de nuestro subsistema que afecta a otro equipo.
#### Recibidas
Estas pasan por las siguientes etapas:
1. El jefe de proyecto crea en el tablero Kanban del proyecto en la columna _Incidencias_ una tarjeta indicando en esta el título, una breve descripción, la prioridad y el tipo (este será _bug integracion_), además de asignarle el estado de _identificada_.
2. El jefe de proyecto crea en el repositorio de Drive la copia de la plantilla correspondiente y rellena la parte de la descripción del problema y los detalles correspondientes a la identificación.
3. El jefe de proyecto actualiza el estado de la incidencia a _resolviendo_ y asigna la resolución de esta siguiendo la siguiente estrategia:
    * Si la incidencia tiene prioridad baja o media será resuelta por un miembro que haya participado en el desarrollo de esa parte del proyecto.
    * Si la incidencia tiene prioridad alta será resuelta por el jefe de proyecto.
4. El miembro asignado resuelve la incidencia realizando el correspondiente commit con los cambios, rellena la información correspondiente a la solución de la incidencia en la plantilla y notifica al jefe de proyecto de la resolución de la incidencia.
5. El representante del subsitema que notificó la falla revisa la resolución aprobándola o no. En caso de que no, se retroalimentará al jefe de proyecto para que mejore la resolución hasta que sea aprobada, tras lo cual este actualiza el estado de esta a _resuelta_.
6. El miembro unifica los cambios con la rama del otro subsistema correspondiente y con la rama de desarrollo. 

#### Identificadas
Estas pasan por las siguientes etapas:
1. El miembro que detecto la falla lo notifica al jefe de proyecto usando los medios de comunicación establecidos.
2. El jefe de proyecto crea en el tablero Kanban del proyecto en la columna _Incidencias_ una tarjeta indicando en esta el título, una breve descripción, la prioridad y el tipo (este será _bug integracion_), además de asignarle el estado de _identificada_.
3. El jefe de proyecto crea en el repositorio de Drive la copia de la plantilla correspondiente para que sea rellenada.
4. El miembro que detecto la falla rellena la parte a la descripción del problema y los detalles correspondientes a la identificación.
5. El jefe de proyecto se comunica con el representante del subsistema relacionada y le notifica el problema.
6. El representante del subsistema relacionado informa de la resolución de la incidencia.
7. El jefe de proyecto revisa la resolución aprobándola o no. En caso de que no, se retroalimentará al miembro para que mejore la resolución hasta que sea aprobada actualizando el estado de esta a _resuelta_.
8. El jefe de proyecto rellena la información correspondiente a la solución de la incidencia en la plantilla y unifica los cambios con la rama de desarrollo del proyecto. 

### Elementos de las incidencias
* **Título:** Seguirá el formato _I-XX: Descripción_ donde _XX_ es el número de la incidencia y _Descripción_ la aportada en el tablero Kanban. 
* **Descripción:** Descripción detallada de la falla detectada.
* **Estado.** Esta podrá tener los siguientes valores: 
  * **Identificada:** La falla ha sido detectada pero está sin asignar.
  * **Resolviendo:** La falla ha sido asignada y se está buscando una solución.
  * **Resuelta:** La falla ha sido resuelta y se ha completado el informe de incidencia.
* **Prioridad.** Esta podrá tener los siguientes valores: 
  * **Baja:** La falla detectada es estética o para mejorar la usabilidad de la aplicación.
  * **Media:** La falla detectada es afecta al correcto funcionamiento de un subsistema.
  * **Alta:** La falla detectada es afecta al correcto funcionamiento de uno o más subsistemas o es crítica para la aplicación al completo.
* **Tipo.** Este podrá tener los siguientes valores:
  * **Bug-Interno:** Falla perteneciente a nuestro subsistema.
  * **Bug-Integración:** Falla perteneciente a nuestro subsistema que afecta a otro o de otro subsistema que afecta al nuestro.
  * **Bug-Despliegue:** Falla perteneciente al despligue de la aplicación.
* **Solución:** Descripción detallada de la solución aplicada.
* **Archivos nuevos:** Listado de nuevos archivos creados para la resolución de la incidencia, incluyendo una breve explicación de estos si se considera necesario.
* **Archivos modificados:** Listado de archivos modificados para la resolución de la incidencia, incluyendo una breve explicación de estos si se considera necesario.
* **Detalles:** Fecha, hora e individuos que identificaron y resolvieron la incidencia, y commit de la resolución. 

### Plantilla
La plantilla utilizada para las incidencias se encuentra en el repositorio de Drive del proyecto: [Plantilla](https://docs.google.com/document/d/1Zk0EZuxoqgN3cozPhwKiPMpyD7n9paU6GFtWFdwYyVA/edit?usp=sharing)

### Ejemplos de incidencias
#### Incidencia interna
[Issue en GitHub](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion/issues/59)
[Informe de Incidencia](https://docs.google.com/document/d/1OkYNTmaMS1iw1SdqeQUsQi29m44sVbbDycZF-5kmQkg/edit?usp=sharing)

#### Incidencia externa recibida
[Issue en GitHub](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion/issues/58)
[Informe de Incidencia](https://docs.google.com/document/d/1BZxKIKbV-WB8jgyLpGy43VnzoqRzo-crSsh23SDjjAg/edit?usp=sharing)

## Gestión del código fuente
### Gestión del proyecto general
Al tratarse de un proyecto formado por cuatro subequipos coordinándose se ha optado por crear una organización en GitHub con un repositorio general más un repositorio individual por cada subequipo. En este repositorio general existe una rama para cada subsistema en la cual deberán subir los incrementos de su proyecto.
De esta manera, cada subsistema puede trabajar en sus incrementos de forma independiente al resto, además de respondiendo a las peticiones recibidas en las reuniones de representantes o a través de los medios de comunicación definidos.<br/>
Antes de la entrega del M3 todos los equipos deberán tener en sus respectivas ramas sus incrementos, de modo que sea posible realizar una reunión en la que se terminen de integrar los distintos subsistemas y tener margen suficiente para la subsanación de problemas.

### Gestión del subproyecto
#### Ramas principales
Nuestro subproyecto se inspira en la metodología de trabajo GitFlow con una serie de adaptaciones en cuanto a nomenclatura. De esta manera, encontraremos dos ramas principales:
* **Master:** En esta rama se encontrará la versión del proyecto en producción, de manera que toda funcionalidad presente en ella estará completada y habrá sido testeada adecuadamente.
* **Develop:** En esta rama se encontrará la versión del proyecto en desarrollo, de manera que las funcionalidades presentes en ella pueden no estar completadas o a la espera de realización de sus tests.

#### Ramas secundarias
##### Ramas de funcionalidad
El trabajo ha sido organizado en tareas asignadas a parejas de desarrollo, de modo que cada vez que se proceda a implementar una nueva funcionalidad es necesaria la creación de una nueva rama a partir de la última versión de _develop_ con la siguiente nomenclatura: _taskXX_NombreDeLaFuncionalidad_.<br/>En esta rama podremos implementar los cambios que sean necesarios. Una vez la funcionalidad ha sido completada y probada adecuadamente por la pareja se considerará completada y será mergeada a _develop_.

[Ejemplo de rama de funcionalidad](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion/tree/task06_LoginGithub)

##### Ramas de pruebas
Para la implementación de las pruebas se ha decidido implementar toda la funcionalidad en primer lugar, tras lo cual, identificar todas las pruebas que son necesarias; tanto unitarias, como de modelo, de APIs, de navegación y de carga.
<br/>Una vez estas son identificadas se reparten entre todos los miembros del equipo de manera que se realizaran una cantidad coherente de tests con respecto a la cantidad de funcionalidad implementada por cada miembro.
<br/>De esta manera, se creará una rama de pruebas a partir de la última versión de la rama _develop_ cada vez que se vayan a implementar tests siguiendo la nomenclatura: _test_título_. El título corresponderá al UVUS del miembro del equipo que desarrolla los tests o bien el nombre de la funcionalidad o tipo de test que se implemente.
<br/>Una vez que todos los tests asignados a dicha rama son completados, esta se mergeará a la rama _develop_.

[Ejemplo de rama de pruebas](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion/tree/test_vicmunram)

##### Ramas de despliegue
Para el despliegue de la aplicación se ha creado una rama con el nombre _deploy_ la cual contendrá la versión en producción del proyecto con la configuración necesaria para poder ser desplegada en Heroku.
<br/> En esta rama se realizarán todos los cambios realizados con el despliegue del proyecto, los cuales serán mergeados a _develop_ y _master_.

[Rama de despliegue](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion/tree/deploy)

##### Ramas de correciones
Para la subsanación de errores encontraremos dos situaciones posibles:
* Errores no críticos: Cuando los errores no requieran ser incorporados de inmediato a la versión en producción se reutilizarán en la medida de lo posible las ramas con la funcionalidad en la que se encontró el fallo. En caso de implicar a varias ramas se creará una nueva a partir de _develop_ siguiendo la siguiente nomenclatura: _fix_Titulo_.
* Errores críticos: Cuando los errores requieran ser incorporados de inmediato a la versión en producción se creará una nueva rama a partir de _master_ ya que ahí podemos encontrar la versión en producción. Una vez se hayan aplicado todos los cambios para subsanar el fallo encontrado, dicha rama se mergeará a _develop_, _master_ y _deploy_.

[Ejemplo de rama de correcciones](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion/tree/task_Candidaturas)

### Commits
Los commits se realizarán siempre que hayamos realizado un avance sustancial en alguna de las ramas secundarias, de modo que se puedan detectar mejor los posibles errores cometidos y quedé un registro de todos los cambios que se han realizado. Esto implica que se debe evitar en la medida de lo posible realizar commits de funcionalidades completas o de cambios leves a menos que sean requeridos de forma urgente.
<br/>Podremos encontrar dos tipos de commits, aquellos realizados por parejas y aquellos realizados individualmente. De esta forma se definen los siguientes formatos para los commits:

<br/>**Commit de una pareja**
> TITULO<br/>Descripción. Realizado por la pareja: UVUS de los miembros.

<br/>

[Ejemplo de commit de una pareja](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion/commit/7b927af0aba0e798890f574c7fd260ce37f25e77)

<br/>**Commit individual**
> TITULO<br/>Descripción.(Obligatorio) Realizado por: UVUS del miembro.(Opcional)

<br/>

[Ejemplo de commit individual](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion/commit/991127475352bcdef1d4ce42bb42109102e77f0f)

<br/>

* TITULO: Frase que deberá indicar brevemente el objeto del commit. Deberá estar en mayúsculas.
* Descripción: Pequeño párrafo que debe explicar los cambios que se han realizado con detalle, pero sin llegar al nivel de implementación.


## Gestión de la construcción e integración continua

El contexto en el que desarrolla el proyecto es el siguiente: Existen cuatros sub-equipos cada uno con un módulo: Autenticación, Cabinas, Votación y Visualización. 

Para poder gestionar los diferentes equipos, para mantener algún tipo de separación entre cada módulo de cara a la entrega, pero buscando también tener algo en común entre todo los módulos, el jefe de proyecto del módulo de Autenticación elaboro la Organización Decide-Full-Guadalfeo y creó un repositorio de código para cada equipo donde pudieran publicar todo su código con la libertad de seguir las estrategias que quisieran y tener su proyecto y wiki separado de el resto de módulos.

Además, también elaboró un repositorio de código general con 6 ramas: master, develop y cuatro ramas (una para cada módulo) para que fueran haciendo actualizaciones de su código en esas ramas.

El objetivo era que cada vez que el repositorio individual se hiciera una pull request a develop, se actualizara la rama correspondiente a cada módulo del repositorio general.

Para todo este proceso, como ya se comenta en otros apartado es GitHub para la gestión del código en la nube junto con las tareas del proyecto asociado al repositorio GitHub y para el trabajo en local se ha usado git y git de escritorio.

En nuestro repositorio privado se ha seguido parcialmente la estrategia de Git branch (ya explicada en la parte en la política de ramas).

Por lo general, todas las tareas se desarrollan  en sus ramas designadas a partir de la rama develop. Sin embargo, para la integración continua tenemos otra rama que definimos como deploy. Esta rama es la encarga de de desplegar el sistema funcionando en la nube haciendo a través de TravisCi elaborando un fichero específico conocido como travis.yml

Una característica curiosa es que empezamos usando travis-ci.com como sitio de integración continua al cabo del tiempo no quedamos sin créditos. Esto provocó que tuviéramos que migrar a travis-ci.org el cual funciona bastante más lento.

Hablando del fichero de travis, es también importante destacar la configuración del proyecto como tal para el correcto despliegue. 

Travis despliega su propia base de datos local que requiere su propia configuración por ello es necesario crear ficheros específicos que se transformen en los requeridos para travis.

Esto genera un conflicto en cuanto al lanzamiento de pruebas que requieran de elementos estáticos como css, ya que no funciona los import de heroku en el settings del proyecto junto con, en este escenario, las pruebas de vista de selenium.

Esto implica tener dos ficheros de configuración extra solo para que el travis sea capaz de ejecutar las pruebas y poder desplegar, sin embargo es necesario sacrificar el lanzamiento de las pruebas en local a no ser que se comenten ciertas línea del settings.py.

En el travis.yml, se incluye otro proceso de integración, ya comentado anteriormente, que es el Codacy. Esta es una herramienta sugerida por la asignatura. Sirve para generan un código de calidad que nos ayuda a controlar el estado del código y la calidad de este, intentando facilitar la compresión del código.

El problema es que también mide la cobertura de los tests y lo mide para todo el proyecto, por lo que en cuanto la cobertura el proyecto sale bastante pobre y el badge obtenido sale un nivel que puede que no represente el nivel real del módulo ya como decisión general de los diferentes módulos que se incluyan en cada repositorio propio únicamente las pruebas que les corresponden.

Una vez finalizado el travis, si todo ha ido bien y las pruebas se han ejecutado de forma correcta y la configuración es la correcta, este debería ser capaz de desplegar en heroku la aplicación.

### Construcción del software

Todo lo comentado anteriormente, sirve para elaborar un software. Para entenderlo, es necesario definir los procesos que lo definen:

1. Gestión de dependencias: Coordinar y proporcionar las librerías o paquetes que el código usará. La formas más modular de hacer esto es hacer uso de lo presentado en las prácticas. Nos montamos un entorno virtual haciendo uso de python-venv, para aislar las dependencias del proyecto. Incluimos en el proyecto un requirements.txt donde se indican todas la librerías que van a ser necesarias para ejecutar el proyecto.

Además también se proporciona docker que permite ejecutar la aplicación desde una imagen independiente al sistema operativo. Esto se hace llamando al commando docker-compose up, que permite lanzar la aplicación de forma independienre a su configuración local.

2. Empaquetado: Proceso de compilar el código junto a sus dependencias. El proyecto esta desarrollado en Django, un framework muy conocido de python. Al ser un lenguaje interpretado, es fácil importar las diferente librería que requiramos para su correcto funcionamiento. Sin embargo como se ha explicado anteriormente hay ciertas cosas que no se pueden automatizar comot al y requiere de la creación de ficheros de configuración para el travis y para el despliegue del proyecto en general como el local_settings.py y settings.py.

3. Versionado: EL versionado es necesario para poder identificar los diferentes estados por lo que pasa el proyecto y permite medir la evolución de este. Además permite identificar puntos claros de funcionalidad donde el proyecto funcionaba y permite la compatibilidad con los usuarios que usen versiones antiguas.

### Herramientas de soporte

Hagamos un breve resumen de las herramientas utilizadas que dan soporte a este proceso de integración, que ya hemos comentado:

* Heroku que ya se ha mencionado varias veces a lo largo del proyecto que sirve para el despliegue en la nube

* Travis para la integración continua

* Codacy para la calidad del código

* GitHub como repositorio de código

### Proceso de Integración

Basándonos en lo ya comentado, la estrategia usada para integrar con el resto de módulos, lo primero que hacemos realizar nuestro cambios siguiendo las estrategias de ramas. Por cada merge con develop, subimos a nuestra rama del repositorio de general nuestros cambios.

Una vez el resto de grupos subió ya todos los cambios propuestos, se hizo el merge de los diferentes módulos.

El primero fue cabinas con votación. Una vez se solucionaron los conflictos, se mergeo autenticación. Por último se mergeó con visualización.

Tras el mergeo, se probó desplegar y ejecutar las pruebas, donde cada equipo encontró diferente problemas de configuración y fallos de los distintos módulos, como es el caso de que heroku no tiene potencia suficiente para ejecutar el recuento de votos.

### Indicadores de Calidad

Los indicadores de calidad usados para las builds del proyecto son principalmente os ofrecidos por la herramienta Codacy:

Incidencias del código: Estilo del código, líneas duplicadas, seguridad, etc que son un 53%

Complejidad del código que resulta en un 4%

Duplicaciones que resultante en un 9%

Cobertura de tests que resultan en un 26%

Y un quinto que es el hecho que el travis sea capaz de superar las pruebas por lo que el buil de este resulte satisfactorio.


## Gestión de liberaciones, despliegue y entregas

### Proceso de liberación

La estrategia común usada en la liberación ha sido basada en gran medida en GitFlow. Como se ha explicado en varias ocasiones, todo código que funcione y este testeado va a la rama develop usando los pull requests.

Una vez estén todo los cambios en develop y esta sea comprobada, se hace un push a master del cual se crea una release o liberacón siguiendo las pautas del proceso de nombrado.

En cuanto a la licencia, el proyecto usado como base Decide, tiene un fork del proyecto base original que proviene de Wadobo. Este último repositorio posee la licencia GNU Affero General Public License 3.0 (AGPL-3.0). Esta licencia es copyleft por lo que cualquier continuación del desarrollo del código debe mantener dicha licencia, por lo que la licencia bajo la cual se libera nuestro código es AGPL-3.0.

### Proceso de nombrado

En cuanto al nombrado, hemos seguido un proceso adaptado de otras asignaturas haciendo uso, de algo que ya se ha comentado a lo largo de todo este documento, Git Flow.

Git Flow proporciona a parte de una estrategia de ramas un modelo de versionado para poder crear releases/liberaciones lógicas.

Una vez tenemos el incremento de lo que en scrum se conocería como un sprint, todo el codigo que teniamos en la rama de develop, se pasa a la rama master y se crea una primera versión del proyecto con el siguiente formato: X.Y.

* X: Versión mayor
* Y: Version menor
* Z: HotFix
      
La versión mayor solo se actualiza por cada sprint o iteración de desarrollo. La versión menor se actuliza cada vez que se añada una funcionalidad importante para el sistema y Z se actualiza por cada bus que se arregle del proyecto.

Por lo que la primera versión de release/liberación será la 1.0.0. Si se arreglará un bug, tendría que actualizarse esta a 1.0.1. Si se implementará funcionalidad nueva, pasaría a ser 1.1.0 y si se hiciera una release nueva, sería la 2.0.0.

### Proceso definido para las entregas

Para la realización de  la entrega, siempre se seguirá la misma estrategia con el fin de ser metódicos y eficientes, tratando se asegurar el proceso y que sea lo más cómodo posible.

Hacemos como ya hemos explicado muchas veces, haciendo uso de la estrategia de git flow obtenemos la versión última del proyecto. Se presupone que en este proceso ya ha ocurrido al integración de los diferentes módulos.

Una vez generada y comprobada que no falla nada, se hace la release.
Seguido, se comprueba que la documentación este actualizada y en caso de que no lo esté, el jefe de proyecto asigna a algún miembro del equipo para que la arregle.

Esta documentación se presenta siguiendo las plantilla generadas por la asignatura.

## Ejercicio de propuesta de cambio

Como propuesta de cambio existen dos peticiones más además de la seleccionada. Las podemos encontrar aquí: [Propuestas de mejoras](https://drive.google.com/drive/folders/1D27f56AmpxrGJGX9XQ_MOVqp0s-PENo3?usp=sharing).

La propuesta seleccionada es que el usuario facilite su correo y automáticamente se le genere una cuenta de usuario cuya contraseña se le notifique vía email.

Luego, al aceptar ese enlace, lo primero que hará será introducir una contraseña nueva para acabar de completar su perfil.

Para realizar todos estos cambios, el progreso a seguir sería el siguiente:

Obtenemos una rama que se llame _task_EmailLogin_ que tenga como base _develop_. A su vez, se creará la tarjeta correspondiente a la tarea y se asignará los encargados de realizar la tarea en el proyecto de GitHub.

Además, se generará ya el informe de incremento correspondiente en el repositorio de Drive del equipo.

Para realizar el cambio primero será necesario añadir un enlace en la vista de template de login.html la cual redirija a una vista con un formulario donde solo tenga de campo un email.

Luego, será necesario crear el controlador que gestione el comportamiento de la nueva funcionalidad.

Para ello en _views.py_ se crea una clase que extienda de API View y se creen sus respectivos métodos get y post.

El get simplemente se encarga de renderizar la vista y el post de crear el usuario y redireccionar a la vista main.
Para ser mas exactos, en post iría:

Necesitamos el siguiente import:

```python
from django.core.mail import send_mail
```

Dentro del método post algo parecido a esto:

```python
user = User.objects.create(
username=’username’+str(len(User.objects.all()),
email= form-cleamed_data[‘email’],
password = User.objects.make_random_password())
send_mail(
    'Subject here',
    'Here is the message.',
    'from@example.com',
    ['to@example.com'],
    fail_silently=False,)
````
Sería necesario incluir en las _urls.py_ la nueva clase que gestione la nueva funcionalidad.

Como modificación, interesaría añadir a la vista de modificar perfil de usuario el poder modificar la contraseña o crear una vista nueva que se encargue de modificar la contraseña.

Una vez el cambio esté realizado, se finaliza el informe de incremento y el jefe de proyecto revisa el trabajo realizado.

Cuando se compruebe que todo funciona, se sube a la rama _deploy_ para comprobar que funciona estando desplegado.

Si pasa el travis, se hace el merge de _deploy_ con _develop_ y se sube _develop_ a la rama de autenticación del repositorio general.

Ahí finalizaría todo el proceso de introducir esta mejora.


## Conclusiones y trabajo futuro
Tras todo el desarrollo del proyecto hemos alcanzado las siguientes conclusiones:
* Organizar un proyecto en módulos permite que cada subsistema sea capaz de desarrollar adecuadamente sus tareas evitándose conflictos con el resto de subsistemas siempre y cuando se mantenga una comunicación continua. 
* Es esencial requerir o realizar los cambios que nos pidan el resto de subsistemas con la mayor prontitud posible para evitar que los conflictos se acumulen y así no encontrarnos con situaciones en las que los subsistemas se encuentren en versiones incompatibles.
* La integración continua nos permite automatizar una gran cantidad de tareas pudiendo tener siempre disponible una versión estable y probada del proyecto tanto en nuestro repositorio como desplegado. Esto nos ayuda a coordinarnos con el resto de subsistemas de nuestro proyecto y poder resolver adecuadamente sus requerimientos.
* Configurar un entorno modular con máquinas virtuales o docker nos elimina una gran cantidad de dependencias ayudándonos así a poder trabajar en nuestro proyecto desde casi cualquier lugar o teniendo que realizar pocas modificaciones al sistema en el que nos encontremos.

### Mejoras para el futuro
* Sistema de registro y login con captcha
* Verificación en dos pasos con email
* Verificación en dos pasos con teléfono
