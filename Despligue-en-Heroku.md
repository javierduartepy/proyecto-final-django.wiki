### Pasos para el despliegue en Heroku

1. Instalación de gunicorn

Paquete para los comandos en el servidor de heroku

```
pip install gunicorn
```

2. Instalación de psycopg2

Paquete para la base de datos PostgresSQL

```
pip install psycopg2-binary
pip install psycopg2
```

3. Instalamos la librería dj-database-url

Para la base datos externa al proyecto que vamos a utilizar

```
pip install dj-database-url
```

4. Instalamos la librería de python-decouple
  Para la lectura de variables de entornos

```
pip install python-decouple
```
7. Instalamos whitenoise

Sirve para archivos estáticos en prod

```
pip install whitenoise
```

8. Creamos el archivo requirements.txt

```
pip freeze > requirements.txt
```

9. Modificamos en el Setting.py

```
DEBUG = False
ALLOWED_HOSTS = ['*']

# Comentamos la configuracion de SQLite3
# DATABASES = {
#     'default': {
#         'ENGINE': 'django.db.backends.sqlite3',
#         'NAME': BASE_DIR / 'db.sqlite3',
#     }
# }

# Base de datos para heroku
import dj_database_url
from decouple import config
DATABASES = {
 'default': dj_database_url.config(default=config('DATABASE_URL'))
}

# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/3.2/howto/static-files/
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
STATIC_URL = '/static/'

STATIC_DIRS = (os.path.join(BASE_DIR, 'static'),)

STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```
10. Agregamos un nuevo middleware para whitenoise

```
MIDDLEWARE = [
...
'whitenoise.middleware.WhiteNoiseMiddleware'
```

11. Modificamos el archivo urls.py

```
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('', core_views.inicio, name='inicio'),
    path('inicio/', core_views.inicio, name='inicio'),
    path('acercade/', core_views.acercade, name='acercade'),
    path('juego/', juego_views.juego, name='juego'),
    path('ayuda/', core_views.ayuda, name='ayuda'),
    path('miscelanea/', core_views.miscelanea, name='miscelanea'),
    path('categoria/', juego_views.categoria, name='categoria'),
    path('admin/', admin.site.urls)
] + static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
``` 

12. Creamos la carpeta `static` en el directorio raíz donde está el archivo manage.py

Dentro de esta carpeta creamos un archivo vacío llamado `.keep`

13. Creamos el archivo `Procfile` en el directorio raiz donde estaba el archivo manage.py

Agregamos el siguiente comando dentro de archivo

```
web: gunicorn QuizChacoApp.wsgi --log-file -
```

14. Instalamos Heroku CLI
https://devcenter.heroku.com/articles/heroku-cli
https://cli-assets.heroku.com/heroku-x64.exe

15. Nos loguemos Heroku

```
heroku login
```

16. Creamos un proyecto en Heroku con heroku cli

```
heroku create quizchacoapp
```

17. En el directorio raíz del proyecto donde está él .git indexamos nuestro repositorio con heroku

```
heroku git:remote -a quizchacoapp
```

18. Agregamos el addons para la base de datos

```
heroku addons:create heroku-postgresql:hobby-dev
```
Created postgresql-slippery-31315 as DATABASE_URL

19. Subimos nuestro proyecto al repo de heroku
Este proceso tarda un poco, 
```
git push heroku master
```
remote: Verifying deploy... done.
To https://git.heroku.com/quizchacoapp.git

20. Ejecutar las migraciones del proyecto en la base de datos

```
heroku run python manage.py migrate
```

21. Podemos ir heroku entramos a nuestro proyecto -> settings para encontrar la url

https://dashboard.heroku.com/apps -> Url de las apps
https://dashboard.heroku.com/apps/quizchacoapp -> url del proyecto
https://quizchacoapp.herokuapp.com/ -> url de la aplicacion desplegada

variable de la base de datos
`DATABASE_URL` : `postgres://wercnzhtlhbftj:6cf966ce71ade1920696370284938e4fb85803071026ea1dc51575add8ae361b@ec2-34-194-14-176.compute-1.amazonaws.com:5432/d3cpjjmj2i0d2v`

Tambien podemos ejecutar nuestra url usando el siguiente comando

```
heroku open
```

