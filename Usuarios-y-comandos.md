### Usuario

Nombre de usuario por convención en postgres

**Usuario**: decide

**Password**: complexpassword

**Database**: decidedb

**Comandos**:

```
psql -c "create user decide with password 'complexpassword'"

psql -c "create database decidedb with owner decide"
```

***


### Super Usuario:

**Usuario**: admin

**Correo**: admin@alum.us.es

**Password**: admin12345

**Comando**:

`./manage.py createsuperuser`

***


### Comandos útiles:

**Si quieres ver un listado de las bases de datos en postgres**

`psql -c "select datname from pg_database";`

**Si quieres ver un listado de los usuario en postgres**

`psql -c "select usename from pg_catalog.pg_user";`

**Si quieres borrar un usuario en postgres:**

`psql -c "drop user NombreDeUsuario"`

**Si quieres borrar una base de datos en postgres:**

`psql -c "drop database NombreDeBaseDeDatos"`

**Si quieres borrar un superusuario:**

`python ./manage.py shell`

```python

>> from django.contrib.auth.models import User

>> User.objects.get(username=NombreDeUsuarioABorrar , is_superuser=True).delete()
```