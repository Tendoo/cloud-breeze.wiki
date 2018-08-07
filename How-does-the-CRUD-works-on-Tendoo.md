The CRUD API helps you to create quick CRUD interfaces with "Create", "Read", "Update" and "Delete" permissions. 

### How to register a CRUD component
It's registered using the filter `register.crud` like so : 

```php
//...
Hook::addFilter( 'register.crud', function( $namespace ){
    if ( $namespace === 'mycrud' ) {
        return \Modules\MyModule\Crud\ExampleCrud::class;
    }
})
```

This will bind a class for a specific crud namespace : "mycrud". 

### Create controllers for a CRUD component

The CRUD API doesn't create routes for you. You have the capacity to define the shape of the route you want for your CRUD component. However, you have the capacity to use the build-in interfaces to generate a CRUD layout. Let's assume we want out crud to display the list of entries on the following route : `dashboard/customers`. Then on the module route, we'll create a route like so.

`Modules\FooModule\Routes\Web.php`
```php
// note that 'CustomerController' is available on Modules\FooModule\Http\Controllers
Route::get( '/dashboard/customers', 'CustomerController@list' );
```

Now on the controller `Modules\FooModule\Http\Controllers\CustomerController`, you'll be able to use an interface (GUI) like so :

`Modules\FooModule\Http\Controller\CustomerController`
```php
namespace Modules\EnvatoChecker\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\View;
use Tendoo\Core\Http\Controllers\DashboardController as Controller;
use Tendoo\Core\Facades\Helper;

class NexoPOSController extends Controller
{
    public function list()
    {
        $this->setTitle( __( 'Customers List' ) ); // set a title
        return Helper::LoadInterface( 'backend.crud-create', [ 'namespace' => 'mycrud' ]); // where 'mycrud' is the crud namespace
    }
}
```