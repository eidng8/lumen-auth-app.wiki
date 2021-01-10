## General

* Eloquent must be enabled.
* Enabling facades is not required.


## Provider resolutions

### `Tymon\JWTAuth\Providers\AbstractServiceProvider`

This is the base class of `jwt-auth` service providers. It is extended by `LaravelServiceProvider` and `LumenServiceProvider`.

##### Aliases

In the `registerAliases()` method, following aliases are registered:

```php
        $this->app->alias('tymon.jwt', JWT::class);
        $this->app->alias('tymon.jwt.auth', JWTAuth::class);
        $this->app->alias('tymon.jwt.provider.jwt', JWTContract::class);
        $this->app->alias('tymon.jwt.provider.jwt.namshi', Namshi::class);
        $this->app->alias('tymon.jwt.provider.jwt.lcobucci', Lcobucci::class);
        $this->app->alias('tymon.jwt.provider.auth', Auth::class);
        $this->app->alias('tymon.jwt.provider.storage', Storage::class);
        $this->app->alias('tymon.jwt.manager', Manager::class);
        $this->app->alias('tymon.jwt.blacklist', Blacklist::class);
        $this->app->alias('tymon.jwt.payload.factory', Factory::class);
        $this->app->alias('tymon.jwt.validators.payload', PayloadValidator::class);
```

### `Tymon\JWTAuth\Blacklist` (alias `tymon.jwt.blacklist`)

It stores blacklisted tokens in cache backed by `tymon.jwt.provider.storage`. The actual cache storage driver is appointed in `config/jwt.php`, by the
key `providers.storage`. It defaults to `Tymon\JWTAuth\Providers\Storage\Illuminate` that in turn is an `Illuminate\Contracts\Cache\Repository` implementation. It seems possible to distribute this cache storage across multiple servers through a centralized `redis` or `memcached` service.


## Claims

### `Tymon\JWTAuth\Claims\Factory` (alias `tymon.jwt.claim.factory`)

Handles general aspects of claims. Can be obtained by `app('tymon.jwt.claim.factory')`. Specific claim handlers are declared as:

```php
    private $classMap = [
        'aud' => Audience::class,
        'exp' => Expiration::class,
        'iat' => IssuedAt::class,
        'iss' => Issuer::class,
        'jti' => JwtId::class,
        'nbf' => NotBefore::class,
        'sub' => Subject::class,
    ];
```

`app('tymon.jwt.claim.factory')->extend($name, $classPath)` can be used to replace or add custom claims. However, there is no method to remove claims.
More over, overwriting the above built-in claims must be done inside application service provider, by overloading the `registerClaimFactory()` method.
Inside the overload, `parent::registerClaimFactory()` cannot be used, since some resolutions weren't ready yet. Content of the original
`registerClaimFactory()` method must be copied over, then making changes inside the callback function.
Check out [this line](https://github.com/eidng8/lumen-auth-app/blob/09d648bc42d292fb534de3e210228323b694b9c6/app/Providers/AppServiceProvider.php#L49) here.

### `iss` claim

The `iss` claim is set to the URL of current request. To overwrite this default value, a user model implementing `Tymon\JWTAuth\Contracts\JWTSubject`
must be provided. The `getJWTCustomClaims()` method should return an array overwriting the `iss` value. e.g.

```php
    public function getJWTCustomClaims(): array
    {
        return ['iss' => 'a custom issuer'];
    }
```

However, this custom value only applies to claims created with user data (e.g. after login). Refreshing a token will always use the request URL. To work
around this problem, the `iss` claim must be added to `persistent_claims` config in `config/jwt.php`, so that it will not change after intial creation.