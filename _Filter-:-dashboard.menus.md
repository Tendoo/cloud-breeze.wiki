This filter receive one paramter which has the current dahsboard menu. The return value should be an array of dashboard menu. It should be registered on the module main file.

*Example*

```php
use Tendoo\Core\Services\Hook
//...

Hook::addFilter( 'dashboard.menus', function( $menus ) {
    // let's push at the end a new menu
    $menu   = new stdClass;
    $menu->icon = 'fa fa-star';
    $menu->href = route( 'my-route' );
    $menu->namespace = 'sample-menu';
    $menu->text = __( 'Custom Menu' );
    // let's push the new menu to the menu collection
    $menus[]  = $menu;
    return $menus;
});
```

Path : src\resources\views\components\backend\master.blade.php:11