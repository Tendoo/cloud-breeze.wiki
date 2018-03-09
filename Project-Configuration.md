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