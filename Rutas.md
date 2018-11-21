Las raiz de las rutas que declaramos en el archivo **routes/web.php** es el directorio **Http/Controllers**, teniendo esto en cuenta vamos a ver un ejemplo:

##### routes/web.php

```php
Route::get('login/{social_network_name}', 'Auth\LoginController@redirectToProvider')->name('social_auth');
```

##### resources/views/partials/social_login.blade.php

```html
<a href="{{ route('social_auth', ['social_network_name' => 'google']) }}"
         class="btn btn-google btn-lg btn-block"  
      >
```



