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
            return 'Foo::custom-view'; 
            // where Foo is your module namespace and "custom-view" 
            // is the view file with the "Views" folder which should be used.
        });
    }
}
```

Now here is how the "custom-view" file looks like : 

```html
<div class="col-md-12 mb-4 d-flex justify-content-center">
    <h1>Hello World</h1>
</div>
```

For the following result.

![screenshot-laravels go-2018 06 22-11-21-08](https://user-images.githubusercontent.com/5265663/41771879-839f35d4-760e-11e8-8f33-ab3a383d77d6.png)
