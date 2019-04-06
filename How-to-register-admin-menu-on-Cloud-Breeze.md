Most of the time, you'll create Crud resource available on Cloud Breeze. In order to make it work with the application, you need to register the menu. This will show you how to create a menu on CB.

## Register a filter
The first step is to register a filter hook, which will handle menus. The registration is made like so : 

```php
use Tendoo\Core\Facades\Hook;
class MyClass 
{
    //... assuming you're on a class
    public function __construct()
    {
        Hook::addFilter( 'dashboard.menus', function( $menus ) {
            // register your menu here
            return $menus;
        });
    }
}
```

## Menu Configuration
The next step after having registered the filter, is to define the menu shape. Each menu elements are a set of `\stdClass`, but you can also define it as an array and convert it to a standard class. Here is the menu shape.

```php
$menu = new \stdClass;
$menu->text = __( 'Your menu text' );
$menu->namespace  = 'your-menu-namespace';
$menu->icon = 'home'; // a material icon name
$menu->href = '/path/to/a/component';
```
The namespace of a menu is used to get a menu and manipulate it or his sub menus. The filter will provide the current instance of the menus. Based on that, you'll be able to inject new menu on existing one like so.

```php
// assuming we're on a class
public function injectMenu( $menus )
{
    $menu = new \stdClass;
    $menu->text = __( 'Your menu text' );
    $menu->namespace  = 'your-menu-namespace';
    $menu->icon = 'home'; // a material icon name
    $menu->href = '/path/to/a/component';
    $menus[] = $menu;

    return $menus;
}
```