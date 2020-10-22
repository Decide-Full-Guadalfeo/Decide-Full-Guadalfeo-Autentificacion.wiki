### Usuario

Nombre de usuario por convención en postgres

**Usuario**: decide

**Password**: decide

**Database**: decidedb

**Comandos**:

```
psql -c "create user decide with password 'decide'"

psql -c "create databse decidedb with owner decide"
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

**Si quieres borrar un superusuario, desde el entorno virtual:**

```shell
python ./manage.py shell
```

```python

>> from django.contrib.auth.models import User

>> User.objects.get(username=NombreDeUsuarioABorrar , is_superuser=True).delete()
```

