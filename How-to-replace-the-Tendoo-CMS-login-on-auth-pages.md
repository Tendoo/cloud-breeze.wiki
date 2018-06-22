If you're using Tendoo CMS for as a Serivce Provider, it might be more appropriate to display your brand instead of the Tendoo CMS name on the auth pages. By auth page, we mean :

- Login page
- Oauth page
- Register page
- Password recovery page

All theses pages use the filter `"auth.logo"`, which return a path the the view which should be used for the logo. Here is an example of overriding the default logo : 

```php
namespace Modules\Foo;
use Tendoo\Core\Services\TendooModule;
use Tendoo\Core\Facades\Hook;

class FooModule extends TendooModule
{
    public function __construct()
    {
        parent::__construct( __FILE__ );
        Hook::addFilter( 'auth.logo', function(){
            return '<h1>Hello World</h1>';
        });
    }
}
```