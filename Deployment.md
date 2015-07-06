Ademas de la forma de instalación común, también ofrecemos un modo de crear
instancias de *staging* o *production* fácilmente.

## Dependencias

Son solo un par de dependencias que necesitaras para tener una instancia fresca
y lista para su uso.
Solo necesitas instalar las dependencias usando bundler¹:

**Nota:** Necesitas tener instalado bundler.

```console
bundle install
```

# Variables de entorno

Antes de crear una nueva instancia necesitamos agregar unas claves de terceros.
Para esto crea un archivo llamado urbem_keys.json en el directorio actual y
escribe el siguiente contenido en el archivo.

```json
{
  "id": "staging",
  "email": "",
  "facebook": {
    "secret": "",
    "key": ""
  },
  "twitter": {
    "key": "",
    "secret": "",
    "oauth_token": "",
    "oauth_token_secret": ""
  },
  "sendgrid": {
    "username": "",
    "password": ""
  },
  "coverall_token": ""
}
```

Coloca las claves correspondientes en cada campo y procede a cifrarlas de la
siguiente manera

```console
knife solo data bag create urbem keys --json-file urbem_keys.json --secret-file secret-file
```

Esto se debe a que queremos mantener cifradas nuestras claves y que no sean robadas
por extraños. Las claves solo serán descifradas en el momento de crear o actualizar una
instancia y solo dentro del servidor remoto.

## Servidor de Chef

El siguiente paso es instalar el servidor de Chef² en la instancia remota. Este
es el encargado de instalar todas las dependencias y servicios necesarios para
el correcto funcionamiento de la aplicación.

```console
knife solo prepare user@host
```

## Crear o actualizar la aplicación

Ahora podemos crear o actualizar nuestra aplicación con un sencillo comando:

```
knife solo cook user@host
```

Deberá de instalar todas las dependencias de la aplicación, activar servicios y
enlazar los contenedores. También verificara que los servicios estén activos
o actualizados. En caso contrario creara o actualizar los componentes que lo
necesiten.


***


  ¹ [**Bundler**](http://bundler.io/) Es un gestor de dependencias que permite tener
  uniformidad en distintos ambientes de desarrollo, staging y producción.

  ² [**Chef**](https://www.chef.io/chef/) Herramienta para construir, automatizar y
  administrar infraestructura.
