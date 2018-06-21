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
               $scopes[ 'custom.scope.namespace' ] = [
                    'title' => __( 'Read Email' ),
                    'description' => __( 'Grant the access to your email.' )
               ];
               return $scopes;
          });
    }
}
```
Once registered, when the application would like to request this permission, the scope must be included on the request uri like so : 

`http://yourapiserver.com/oauth?scopes=custom.scope.namespace,another.scope.namespace&client_key=[some key]&client_secret[some secret]`

As you can notice, the client_key and the client_secret are also required. It's also possible to request more than one scope, by separating scope name by a coma. If all requested scopes are available, the request screen will look similar to this : 

![Oauth Request Page](https://drive.google.com/uc?export=download&id=1dGOFGegNnKcQ_Rd5dsX9GZ4rszp8pn7a)

### How to protect an endpoint ?

By convention, all api routes should be prefixed with a `"api/"` slug. This route should then be linked to a controller which extends the controller `Tendoo\Core\Http\Controllers\ApiController` and should be added under the middleware `"api.guard"`, which basically proceed to a verification of the API keys available on the HTTP header.

On a module, the protection should be implemented like so : 
```php
Route::middleware([ 'api.guard' ])->group( function(){
    Route::get( '/api/foo/bar', 'FooController@barMethod' );
});
```
Once protected, the method `"barMethod"` should check if the current request has access to the current route according to the scope defined. You can then protect your route (or rather your method) using the property `"requireScope"` available as a method of the `"ApiController"` controller, parent of the controller `"FooController"`.

```php
class FooController
{
    // constructor
    public function __construct()
    {
        parent::__construct();
    }

    // bar method
    public function barMethod()
    {
        $this->requireScope( 'custom.scope.namespace' );
        return [ 1, 2, 3, 4 ];
    }
}
```
