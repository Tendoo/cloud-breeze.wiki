Most of the time, you'll create Crud resource available on Cloud Breeze. In order to make it work with the application, you need to register the menu. This will show you how to create a menu on CB.

## Register a filter
The first step is to register a filter hook, which will handle menus. The registration is made like so : 

```php
use Tendoo\Core\Facades\Hook
//... assuming you're on a class
public function __construct()
{
    Hook::addFilter( 'dashboard.menus', function( $menus ) {
        // register your menu here
        return $menus;
    });
}
```