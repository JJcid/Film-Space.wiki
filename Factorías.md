Las **factorías nos permiten generar datos aleatorios** con el tipo de dato que con la que está definida cada columna de nuestras tablas. Es un método increíblemente práctico para comprobar como se va a comportar nuestra aplicación cuando le insertemos datos reales.



### Faker

Con la dependencia **[Faker]()** de Laravel y sus métodos es con lo que vamos a generar los datos en las factorías.



##### Generación de imagenes

```sh
# En la siguiente url podermos ver que parámetros debemos de pasar al método estático image, como la catégoría.

# https://github.com/fzaninotto/Faker/blob/master/src/Faker/Provider/Image.php

#Ejemplo de generación de imagen con faker llamando a un método estático de la propia clase de FAKER

'picture' => \Faker\Provider\Image::image(storage_path() . '/app/public/courses', 600, 350, 'business', false)
```

