### Relaciones entre modelos

Para relacionar los modelos es necesario declarar en cada uno de ellos la relación respecto al otro, es decir, en el modelo películas definimos el método categoría y definimos la relación y lo que queremos que nos devuelva. Con ejemplos lo veremos más claro.



### Relaciones 1:N | belongsTo | hasMany | 

```php
// Ejemplo de relación entre categoría y película

class Category extends Model
{
    //Un curso
    public function films(){
        return hasMany(Film::class)->select('id', 'name', 'slug', 'launch_date', 'description', 'picture', 'subscription', 'sale_price', 'rent_price');
    }
}

// y en el modelo de película definiremos la relación con categoría, a cada película le corresponde una categoría

class Film extends Model
{
    public function category() {
        return $this->belongsTo(Category::class)->select('id', 'name');
    }
}
```



### Relaciones N:M | belonsToMany |

Las relaciones N:M se relalizan creando métodos en ambos modelos **belongsToMany**, como hemos creado una tabla intermedia para relacionar las ambos modelos, Eloquent sabrá cuando se encuentre en una relación de este tipo que tiene que buscar en la tabla de relación y no en la que pertenece a los modelos.

