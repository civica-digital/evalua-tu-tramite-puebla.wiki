Gracias al modelo de contenedores podemos agregar nuevos componentes con tareas especificas sin alterar el comportamiento de la aplicación. 

El backup se aprovecha de este modelo permitiendo ligar las base de datos y realizar la extracción de datos y al finalizar subir esta información cifrada a algún proveedor de almacenamiento. 
En *Urbem* hacemos uso de S3 y debido a esto podemos optamos por usar S3 para el backup reutilizando las claves provistas.

Suponiendo que tenemos activa una instancia funcional de *Urbem*, obtendremos del registro la imagen `civicadigital/backup`.

```console
docker pull civicadigital/backup
```

Ahora podemos ligarla a la base de datos creando una instancia de la imagen `backup`.

```console
docker run --rm --env-file keys.env civicadigital/backup
```

La imagen `backup` depende de 4 variables:

- **POSTGRES_PASSWORD**: Necesita tener acceso a la base de datos.
- **AWS_KEY** y **AWS_SECRET**: Necesarias para poder acceder y administrar los archivos en S3.
- **S3_BUCKET**: Necesaria para saber donde colocar el archivo de respaldo.