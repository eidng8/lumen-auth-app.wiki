### `config/swoole_http.php`


#### `providers`

Remeber to add the following two providers. Otherwise `auth()` and all related stuff will not return the proper user for current request.

```php
[
    // ...

    'providers' => [
        Illuminate\Pagination\PaginationServiceProvider::class,

        // Tells swoole to build flash instances these providers on every request.
        Illuminate\Auth\AuthServiceProvider::class,
        Tymon\JWTAuth\Providers\LumenServiceProvider::class,
    ],
   
    // ...
]
```