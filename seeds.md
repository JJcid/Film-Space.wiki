Un seed básicamente lo que hace es insertar datos en nuestra base de datos. 

Si hemos creado las migraciones correctamente, se habrán creado nuestras tablas, el tipo de dato de cada columna y el método de faker correspondiente para generar datos aleatorios, pues en el archivo **seeds/DatabaseSeeder.php** definimos que datos vamos a introducir en nuestras tablas de manera aleatoria, pudiendo también definir si queremos datos que necesitemos. 

Lo que definamos en este archivo **prevalecerá frente a lo definido en las factorías**, es decir, aunque hayamos definido el campo nombre de películas con un $faker->name, si creamos una película definiendo los campos, cada campo que hayamos definido en el seed sobrescribirá lo que haya generado faker. (mirar creación de admin o user).

Un ejemplo:

```php
//Cada vez que ejecutemos php artisan migrate --seed sucederá lo siguiente:


//Se eliminarán y crearán los directorios films y users 
Storage::deleteDirectory('films');
Storage::deleteDirectory('users');

Storage::makeDirectory('films');
Storage::makeDirectory('users');


//se insertará en la tabla roles el rol admin y user
factory(\App\Role::class, 1)->create(['name' => 'admin']);
factory(\App\Role::class, 1)->create(['name' => 'user']);

//Se crearán los tipo de transacción Venta, Alquiler y Suscripción
factory(\App\Transaction_type::class, 1)->create(['name' => 'Sale']);
factory(\App\Transaction_type::class, 1)->create(['name' => 'Rent']);
factory(\App\Transaction_type::class, 1)->create(['name' => 'Subscription']);

//Se crearán 5 categorías aleatorias de las definidas previamente en la migración
factory(\App\Category::class, 5)->create();

//Se crearán 200 películas
factory(\App\Film::class, 200)->create();

//Se creará el usuario admin con los parámetros definidos
factory(\App\User::class, 1)->create([
    'name' => 'admin',
    'email' => 'admin@email.com',
    'password' => bcrypt('secret'),
    'role_id' => \App\Role::ADMIN
]);

//Se creará el usuario user con los parámetros definidos
factory(\App\User::class, 1)->create([
    'name' => 'user',
    'email' => 'user@email.com',
    'password' => bcrypt('secret'),
    'role_id' => \App\Role::USER
]);

//Se crearán 50 usuarios aleatorios con rol usuario
factory(\App\User::class, 50)->create(['role_id' => \App\Role::USER]);
```