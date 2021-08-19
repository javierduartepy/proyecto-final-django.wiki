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

5. Creamos el archivo requirements.txt

```
pip freeze > requirements.txt
```



