#### Intervention image

```sh
composer require intervention/image
```



#### Debug bar

```sh
composer require barryvdh/laravel-debugbar --dev
```



#### Laravel cashier

```sh
composer require "laravel/cashier":"~7.0"
```



#### Datatables

```sh
# Requiere configuración adicional [mirar configuraciones]

composer require yajra/laravel-datatables-oracle:^8.4
```



#### IDE Helper

```sh
# Recomendado para PHP Storm. Genera autocompletado y documentación adicional
composer require barryvdh/laravel-ide-helper

php artisan ide-helper:generate
php artisan ide-helper:models
php artisan ide-helper:meta
```



#### Laravel Lang

[Laravel-lang](https://github.com/caouecs/Laravel-lang) traducciones de la interfaz de laravel

```sh
# Mirar apartado configuraciones 
composer require caouecs/laravel-lang:~3.0
```



#### Laravel socialite

Nos permite autenticarnos a través de redes sociales

```sh
composer require laravel/socialite
```



#### Yarn

Es un gestor de dependencias que compilará, minificará y ofuscará el código, obteniendo una build del proyecto en la carpeta public cuando hagamos cambios en la carpeta de resources. Esto es que si modificamos los archivos scss o js automáticamente los transpilará a un código legible por el navegador, lo que nos permitirá trabajar con las últimas versiones de javascript o scss en los estilos sin preocuparnos de la compatibilidad.

```sh
brew install yarn

# una vez que instalamos yarn lo ejecutamos para que instale todas las dependencias

yarn
```







