Además de la forma recomendad para el deployment en la cual se emplea Chef, tenemos otras dos opciones
para crear nuevas instancias de nuestra aplicación.

## Deployment con Docker

Esta es la capa base para crear una instancia usando Chef y Compose.
El repositorio mantiene un archivo *Dockerfile*, el cual extiende a la imagen [*phusion/passenger-ruby22*](https://registry.hub.docker.com/u/phusion/passenger-ruby22/).

Es importante conocer que *Urbem* extiende la funcionalidad de la imagen, ya que esta incluye un 
servidor *nginx* y un servidor de aplicaciones llamado (*pushion passenger*)[https://www.phusionpassenger.com/]. 

*Phusion passenger* nos provee mayor facilidad al hacer deployment de aplicaciones, además de mayor velocidad, seguridad cuando sirve nuestra aplicación.

### Construcción de imagen

Tenemos que crear la imagen de *Urbem* basado en la especifiación de archivo `Dockerfile`, iniciar la base de datos y crear una instancia nueva.

```console
# docker build -t urbem-puebla --rm .
```

Le indicamos que en el directorio actual esta el archivo *Dockerfile*. También indicamos que el nombre de la imagen es `urbem-puebla` y que no mantenga los layers intermedios.

### Bases de datos

Antes de crear nuestra nueva instancia de *Urbem*, necesitamos crear instancias de la base de datos que depende.

Crearemos una instancia común de *redis*:

```console
# docker run -d --name redis redis:2
```

Creamos el servicio para ejecutarse en background y le damos un nombre para identificarlo facilmente.

Ahora necesitamos una instancia de *postgres*:

```console
# docker run -d --name postgres -e "POSTGRES_PASSWORD=password" postgres:9.4
```

En este caso es el mismo paso que crees una instancia de *redis*, a excepción de que le indicamos mediante la variable de ambiente `POSTGRES_PASSWORD` la contraseña para el acceso a la base de datos.

Ahora creemos e iniciemos la base de datos y sus tablas:

```console
docker run --rm --link postgres:postgres --link redis:redis --env-file keys.env rake urbem-puebla db:create
```

Con la opción `--link`, enlazamos los contenedores antes creados a este contenedor temporal. El efecto de esta opción no es más que insertar nuevas variables de entorno que nos indican la ip y el puerto de las bases de datos para que nos permitan acceder a ellas.

También pasamos la opción `env-file` donde pasamos como argumento la ruta a un archivo que mantiene las variables de entorno que necesita *Urbem*.

**Nota**: Puedes encontrar un ejemplo de estas variables en el archivo *keys.env.example* en la carpeta *Docker*.

Ahora procedemos a hacer una migración de el esquema de la base de datos:

```console
docker run --rm --link postgres:postgres --link redis:redis --env-file keys.env rake urbem-puebla db:migrate
```

### Crear instancia

Por ultimo podemos crearemos la instancia de *Urbem* y ligarla con con redis y postgres.

```console
docker run -d --env-file keys.env --link postgres:postgres --link redis:redis --name urbem -e POSTGRES_PASSWORD=password -p 8080:80 urbem-puebla
```

Ahora puedes consultar en el navegador la dirección `0.0.0.0:8080`.


## Compose

Conociendo lo anterior usar *compose* nos da mayor rapidez y facilidad. Esto nos permite crear conjuntos de servicios y administrarlos como si se tratara de uno solo.

Todo lo que hicimos anterior mente se resume en dos pasos: Construcción y Ejecución.

### Construcción

Tuvimos como primer paso en la sección anterior el construir la imagen y para muchos es muy verboso pero
con compose podemos reducirlo:

```console
docker-compose build
```

Eso es todo lo que necesitamos ya que en el archivo `docker-compose.yml` tiene los valores predefinidos  para la construcción.

### Ejecución

Desde este momento podemos empezar a iniciar la base de datos:

```console
docker-compose run urbem rake db:create
```

y 

```console
docker-compose run urbem rake db:migrate
```

Y creamos nuestra aplicación:

```console
docker-compose run -d urbem
```

Este ultimo comando crea o inicia los contenedores de las bases de datos y cualquier otros servicio que declaremos como dependencia de el servicio de `urbem`.

*Compose* no solo es útil para quitar lo verboso y reducir el numero de pasos. También nos permite crear 
conjuntos de servicios y administrar sus dependencias.