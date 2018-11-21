### Creación de un modelo

Para **crear un modelo** con artisan ejecutamos en consola:

```php
# Role es el nombre de la tabla
# El comando -f indica que además vamos a crear una factoría
php artisan make:model Role -f
```

**Las factorías nos permiten generar datos aleatorios en nuestra base de datos** mientras desarrollamos, en cada columna se generarán datos del tipo que sea el dato en la migración

También podemos **crear la migración y la factoría junto con el modelo** con un solo comando

```php
php artisan make:model Role -mf
```

***

### Creación de una migración

##### `Para crear una tabla con relación N:M no creamos un modelo, creamos una migración`

```php
php artisan make:migration create_table_course_student
```

Esta tabla no tendrá modelo y solo tendrá migración dado que es una tabla de relación N:M.

**¡ IMPORTANTE !**

`Cuando creamos la migración debemos de tener en cuenta en la definición de la función 'create' que debemos de poner el nombre de las dos tablas en singular, separadas por una barra baja '_' y en orden alfabético, Laravel necesita esta sintáxis para encontrar la tabla y relacionar correctamente los modelos de las dos tablas en esta tabla de relación`

```php
# Nombres en singular
# Unidos por _
# Orden alfabético

Schema::created('course_student', function(Blueprint $table){ ... });
```



***



### Creación de la autenticación (Auth)

```php
# Crea el scaffolding de autenticación

php artisan make:auth
```

Cuando creamos el Scaffolding de autenticación se genera en nuestra aplicación:

* Las rutas necesarias para registrarnos, iniciar sesión y recuperación de contraseña.(Home)

* HomeController

* Vistas auth y home 



***



### Creación de un Middleware

```sh
#Crea un middleware

php artisan make:middleware nombre_del_middleware
```

Para que un middleware se ejecute en cada petición, debemos introducir la clase en el atributo **middlewareGroups['web']** del archivo \app\Http\Middleware\ **Kernel.php**.



### Creación de políticas de acceso

```php
#Crea un policy

php artisan make:policy FilmPolicy --model=Film
```







