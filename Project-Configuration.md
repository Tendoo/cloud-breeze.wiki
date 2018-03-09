Before starting with the installation, some configuration might be made to the Laravel project where Tendoo CMS is installed as a package.

## 1 - Changing the User Model
Tendoo CMS has his own User Model build-in. In order for some feature to work properly, you need to configure the default User Model used on the Laravel Project at `config/auth.php`.

You'll then have to change the providers key on the auth configuration like so : 

```php
<?php
return [
    /**
     * ... Ignore previous keys
    **/
    'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => Tendoo\Core\Models\User::class
        ],
     ],
]
```

## Error Handling
Tendoo CMS has his own way to handle errors. This error handler has been made to display errors for production projects and to display a more accurate details for the system errors.

In order to add support for theses errors, your `App\Http\Exceptions\Handler` must extends `Tendoo\Core\Exceptions\TendooHandler` which already extends `Illuminate\Foundation\Exceptions\Handler`.

```php
<?php
namespace App\Exceptions;

use Exception;
use Tendoo\Core\Exceptions\TendooHandler;

class Handler extends TendooHandler
{
    // ... 
```