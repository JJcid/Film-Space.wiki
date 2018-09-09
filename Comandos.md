###Laravel

```sh
# Nos muestra la lista de comandos de laravel
# Hay que ejecutarlo en la carpeta de un proyecto lavavel

php artisan
```



```sh
# Creamos la migración en BD

php artisan migrate
```



```sh
# Hacemos un rollback de la última migración

php artisan migrate:rollback
```



```sh
# Elimina todo en la BD y vuelve a ejecutar las migraciones

php artisan migrate:fresh
```



```sh
# Muestra las rutas de nuestra aplicación

php artisan route:list
```



```sh
# Crea un link a la carpeta public/storage

php artisan storage:link


#de esta forma luego podemos acceder a nuestros assets de la siguiente manera:

echo asset('films/' . $this->picture);

```



##Yarn

```sh
# Instala todas las dependencias
yarn
```



```sh
# arranca un watcher que transpila scss a css, entre otras cosas
npm run watch
```

