## Resumen Ejecutivo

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
| Alonso Díez, Jaime        |  12,3 |   22    | 148 |  12  |    0   |  2       |
| Fuentes Goméz, Alejandro  |  11,3 |    3    |  23 |  2   |    0   |  0        |
| Moreno Olmo, Miguel Ángel |  22,4 |   13    | 295 |  10  |    2   |  3        |
| Muñoz Ramírez, Víctor     | 26,38 |   29    | 1842|  39  |    1   |  3        |
| Reina Gutiérrez, Enrique  | 40,35 |   129   |17779|   3  |   10   |  3        |
| **TOTAL**                 |112,73 |   196   |20087|  66  |   13   |  11       |

##### Indicadores por parejas					

| ID Pareja        | Commits | LoC | Test |
|:--------------------------|:------|:--------|:----|
| Pareja 1      |   38    | 466   |  24  |
| Pareja 2      |   158   | 19621 |  42  |
| **TOTAL**     |   196   | 20087 |  66  |

##### Indicadores individuales tras procesado				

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
### Proceso de gestión de incidencias internas
Las incidencias internas se deben crear cuando un miembro del equipo de desarrollo detecta una falla en una parte del proyecto en la que no ha participado perteneciente a su subsistema. Estas pasan por las siguientes etapas:
1. El miembro que detecto la falla lo notifica al jefe de proyecto usando los medios de comunicación establecidos.
2. El jefe de proyecto crea en el tablero Kanban del proyecto en la columna _Incidencias_ una tarjeta indicando en esta el título, una breve descripción, la prioridad y el tipo (este podrá ser _bugInterno_ o _despliegue_), además de asignarle el estado de _identificada_.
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
1. El jefe de proyecto crea en el tablero Kanban del proyecto en la columna _Incidencias_ una tarjeta indicando en esta el título, una breve descripción, la prioridad y el tipo (este será _bugIntegración_), además de asignarle el estado de _identificada_.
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
2. El jefe de proyecto crea en el tablero Kanban del proyecto en la columna _Incidencias_ una tarjeta indicando en esta el título, una breve descripción, la prioridad y el tipo (este será _bugIntegración_), además de asignarle el estado de _identificada_.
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
  * **BugInterno:** Falla perteneciente a nuestro subsistema.
  * **BugIntegración:** Falla perteneciente a nuestro subsistema que afecta a otro o de otro subsistema que afecta al nuestro.
  * **Despliegue:** Falla perteneciente al despligue de la aplicación.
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

## Gestión de liberaciones, despliegue y entregas

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro