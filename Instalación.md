### Antes de empezar

Antes de instalar Laravel es necesario instalar [Composer](https://getcomposer.org/download/) y [Homebrew (MacOS)](https://brew.sh/index_es).

Ahora vamos a instalar un entorno de desarrollo exclusivo de MacOS llamado [Valet](https://laravel.com/docs/5.6/valet) que requiere tener instalado Homebrew, PHP 7+ y Mysql.



#### Instalar Valet

* Actualizamos Homebrew

```js
brew update
```

* Instalamos PHP 7.2

```js
brew install php@7.2
```

* Instalamos Mysql

```js
brew install mysql
```

* Añadimos el PATH necesario para continuar la instalación

```sh
nano ~/.bash_profile
#Abre el archivo y añadimos la siguiente línea
export PATH="$PATH:$HOME/.composer/vendor/bin"
```

* Instalamos **Valet**

```sh
# ejecutamos:
composer global require laravel/valet

# Cuando termine ejecutamos:
valet install
```

### Crear nuestro proyecto

Creamos el directorio donde vamos a crear nuestro primer proyecto e instalamos Laravel.

```sh
sudo composer create-project --prefer-dist laravel/laravel nombre_del_proyecto
```



### Crear un enlace simbólico y añadir certificado SSL

Cuando ya hemos creado nuestro proyecto y tenemos todo preparado ejecutamos los siguientes comandos:

```sh
# Nos permite crear una url con el nombre del proyecto, ejem: learning.dev
valet link

# Nos crea un certificado de seguridad para acceder a nuestra página por https
valet secure
```

Ahora está totalmente configurado nuestro proyecto.

Para terminar lo lanzamos desde valet y se abrirá en una nueva pestaña de nuestro navegador.

```sh
valet open
```



Ahora vamos a instalar las dependencias [**mirar dependencias**].















