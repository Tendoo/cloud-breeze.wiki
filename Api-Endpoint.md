This guide will let you know how to expose an API endpoint on Tendoo CMS.

### What is an api endpoint ?
An api endpoint is a unique url which represent an object or a collection of object, by which it can be managed in various ways. The most common way an API endpoint is managed is to create a CRUD resource (Create, Read, Update, Delete).

### How to register an endpoint ?
Before registering an endpoint, the developper should first register endpoint scopes. This will help to restrict usage of an endpoint to only all applications which has requested that scope.

```php
namespace Modules\Foo;

use Tendoo\Core\Facades\Hook; // <= requesting Hook Class
use Tendoo\Core\Services\TendooModule; // <= requesting Tendoo Module Service

class FooModule extends TendooModule
{
    public function __construct()
    {
          Hook::addFilter( 'api.scopes', function( $scopes ) {
               $scopes[ 'custom-scope' ] = [
                    'title' => __( 'Read Email' ),
                    'description' => __( 'Grant the access to your email.' )
               ];
               return $scopes;
          });
    }
}
```
Once registered, when the application would like to request this permission, the scope must be included on the request uri like so : 

`http://yourapiserver.com/oauth?scopes=custom-scope,another-scope&client_key=[some key]&client_secret[some secret]`

As you can notice, the client_key and the client_secret are also required. It's also possible to request more than one scope, by separating scope name by a coma. If all requested scopes are available, the request screen will look similar to this : 

![Oauth Request Page](https://drive.google.com/uc?export=download&id=1dGOFGegNnKcQ_Rd5dsX9GZ4rszp8pn7a)

Here is how to register an endpoint

```php
// this snippets might be included on the Module main class (__construct).
Hook::addFilter( 'load.api', function( $object, $namespace ) {
    if ( $namespace == 'envato-licences' ) {
        $stdClass           =   new \stdClass;
        $stdClass->model    =   Models\EnvatoLicence::class; // <= this point to a model (which should be used on top)
        $stdClass->where    =   [
            'user_id'       =>  Auth::id() // <= the system automatically log in the users which has granted the oauth request
        ];
        $stdClass->scope    =   'envato-licences'; // <= mentionning the scope of the endpoint is required.
        return $stdClass;
    }
    return $object;
}, 10, 2 );
```

