#### Datatables

Requiere que añadamos en `config/app.php` en el apartatado `"aliases"` un nuevo alias.

```php
'DataTables' => Yajra\DataTables\Facades\DataTables::class
```



#### Laravel-lang

Una vez hayamos lo hayamos instalado, vamos al directorio `vendor/caouecs/laravel-lang/src` y copiamos el directorio/s con los lenguajes que vayamos a usar en nuestra aplicación al directorio `resources/lang`.

Para definir el lenguaje por defecto de la aplicación lo haremos en `config/app.php` definiendo las dos variables que existen de localización a nuestro lenguaje por defecto.

