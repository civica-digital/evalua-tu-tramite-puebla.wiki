Comandos para configurar el proyecto.

## 1 Agregar archivos de configuración:
```
% touch config/database.yml
% touch config/env_variables.yml
```

[config/env_variables.yml](env_variables.yml)  
[config/database.yml](database.yml)  

## 2 Instalar gemas y correr migraciones

```
% bundle install
% rake db:setup
% rails s
```