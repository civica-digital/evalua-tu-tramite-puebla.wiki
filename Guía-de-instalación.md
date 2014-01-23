_Reporte Ciudadano_ es una aplicación desarrollada con Ruby on Rails sencilla de instalar. 

Para comenzar con la instalación es importante clonar el proyecto por medio del comando: 

```console
git clone git@github.com:CodeandoMexico/reporte-ciudadano.git
```

Una vez descargado el proyecto es necesario ejecutar el siguiente comando dentro de la carpeta donde se encuentra la aplicación para instalar los _gems_ necesarios: 

```console
bundle install
```

Agregamos el archivo de configuración de la base de datos y editarlo con los contenidos del siguiente archivo de ejemplo [config/database.yml](database.yml)  

```console
touch config/database.yml
```

Creamos nuestra base de datos y cargamos la información de prueba

```console
rake db:setup
```

Agregamos archivo con las llaves secretas y agregamos la información correspondiente de cada llave que se ocupa generar ([archivo de ejemplo](https://github.com/CodeandoMexico/reporte-ciudadano/wiki/application.yml))

```console
touch config/application.yml
```

¡Listo!
```console
rails server
```
