### Error ejecutar valet open

Si cuando ejecutamos el comando:

```sh
valet open
```

cuando hemos creado un proyecto nuevo, es posiblemente porque hemos tenido que usar los permisos de **superusuario** en la instalación.

Para poder resolver este conflito podemos acceder al directorio:

```sh
cd ~/.composer/

# ejecutar lo siguiente
sudo chown -R $(whoami) vendor
```

Esto asignará los permisos que se le hayan dado al superusuario a nuestro usuario actual en cada uno de los archivos dentro del directorio **vendor**.



### Errores con MySQL

Para hacer una instalación limpia de MySQL cuando nos da problemas:

```php
# Instalamos mysql para el usuario

brew uninstall mysql
rm -Rf /usr/local/var/mysql
brew install mysql
mysql.server start
```

**Versión 8.0+ de MySQL**

En esta versión nos encontramos con conflictos para la autenticación a la BD debido a que se ha cambiado la encriptación de los passwords.

Podemos conectarnos mediante bash cuando hayamos instalado mysql mediante brew y ejecutar `mysql.server start`, depués ejecutar el comando `sudo mysql -u root` y una vez dentro creamos los usuarios de la siguiente forma.

```sql
/*
Modificamos user por el usuario que vamos a crear y password por el password que le vamos a asignar.

No es necesario ejecutar las dos consultas, posiblemente con la primera todo funcione correctamente
*/

CREATE USER 'user'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
GRANT ALL PRIVILEGES ON *.* TO 'user'@'localhost' WITH GRANT OPTION;

CREATE USER 'user'@'%' IDENTIFIED WITH mysql_native_password BY 'password';
GRANT ALL PRIVILEGES ON *.* TO 'user'@'%' WITH GRANT OPTION;
```



Cuando ejecutamos mysql de manera local en lugar de utilizar MAMP, XAMP, etc.. si surgen errores debemos de modificar el archivo `/usr/local/etc/my.conf` para definir exactamente en que puerto y socket se va a ejecutar y cual es el archivo de socket a utilizar.



### Errores relacionados con node

* Error al ejecutar npm run watch:
  Normalmente se soluciona eliminando la carpeta node_modules y volviendo a ejecutar el comando **yarn** para reinstalar dependencias y actualizarlas.

