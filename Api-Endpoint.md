This guide will let you know how to expose an API endpoint on Tendoo CMS.

### What is an api endpoint ?
An api endpoint is a unique url which represent an object or a collection of object, by which it can be managed in various ways. The most common way an API endpoint is managed is to create a CRUD resource (Create, Read, Update, Delete).

### How to register an endpoint ?
Before registering an endpoint, the developper should first register endpoint scopes. This will help to restrict usage of an endpoint to only all applications which has requested that scope.

```php
namespace Modules\Foo;

use Tendoo\Core\Facades\Hook; // <= requesting Hook Class
use Tendoo\Core\Services\TendooModule; <= requesting Tendoo Module Service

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