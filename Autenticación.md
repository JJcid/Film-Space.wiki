### Crear el sistema de autenticación

Laravel viene por defecto con un sistema de autenticación a prueba de CRSF, sistema de recuperación de contraseñas, registro y login.

#### Instalación

El siguiente comando no creará todas las dependecias en nuestro proyecto para poder realizar una autenticación completa.
Generará los controladores, modelos y vistas que se requieran para el sistema de autenticación.

```php
php artisan make:auth
```



#### Autenticación desde terceros  y redes sociales

Laravel puede instalar la dependencia **Socialite** que permite que se puedan autenticar en nuestra aplicación con los credenciales de las redes sociales o terceros, como google.

Para instalar socialite ejecutamos el siguiente comando en consola:

```sh
composer require laravel/socialite
```



Una vez instalado, debemos de introducir los tokens requeridos para un sistema de autenticación **OAUTH** que nos los proveerán los servicios de terceros que deseemos integrar en nuestra aplicación.

Los tokens necesarios para la integración serán **client_id** y el **client_secret**, ellos a su vez nos pedirán la url de la aplicación y la url del callback.

En Laravel además hay que añadir ciertas directivas en algunos de sus archivos de configuración.

```sh
# /.env

# Socialite

GOOGLE_CLIENT_ID=517400909289-v1r3dnp9l1onnxxxxxxxlntqim8pd91r.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=KbMgKdXxxxxxxNuNhGfbFL
GOOGLE_REDIRECT=https://ecurshop.dev/login/google/callback

GITHUB_CLIENT_ID=38a0f7ba41db56516xxxx
GITHUB_CLIENT_SECRET=9c79d5b2f9dc276de8xxxxxx
GITHUB_REDIRECT=https://ecurshop.dev/login/github/callback

FACEBOOK_CLIENT_ID=1514589189xxxxxx
FACEBOOK_CLIENT_SECRET=93e00cb41e1bxxxxxx
FACEBOOK_REDIRECT=https://ecurshop.dev/login/facebook/callback

TWITTER_CLIENT_ID=EuiFxjsDxxxxxI1gyXAnwDk
TWITTER_CLIENT_SECRET=nxTjM0WonuMjMxJPhwxfbGTIMnxxxxx
TWITTER_REDIRECT=https://ecurshop.dev/login/twitter/callback
```

```sh
# /config/services

# Socialite

    'google' => [
        'client_id' => env('GOOGLE_KEY'),
        'client_secret' => env('GOOGLE_SECRET'),
        'redirect' => env('GOOGLE_REDIRECT_URI'),
    ],

    'facebook' => [
        'client_id' => env('FACEBOOK_KEY'),
        'client_secret' => env('FACEBOOK_SECRET'),
        'redirect' => env('FACEBOOK_REDIRECT_URI'),
    ],

    'github' => [
        'client_id' => env('GITHUB_KEY'),
        'client_secret' => env('GITHUB_SECRET'),
        'redirect' => env('GITHUB_REDIRECT_URI'),
    ],

    'twitter' => [
        'client_id' => env('TWITTER_KEY'),
        'client_secret' => env('TWITTER_SECRET'),
        'redirect' => env('TWITTER_REDIRECT_URI'),
    ]
```







