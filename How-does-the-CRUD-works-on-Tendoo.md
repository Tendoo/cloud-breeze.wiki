The CRUD API helps you to create quick CRUD interfaces with "Create", "Read", "Update" and "Delete" permissions. 

### How to register a CRUD resource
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

### Create controllers for a CRUD resource

The CRUD API doesn't create routes for you. You have the capacity to define the shape of the route you want for your CRUD resource. However, you have the capacity to use the build-in interfaces to generate a CRUD layout. Let's assume we want out crud to display the list of entries on the following route : `dashboard/customers`. Then on the module route, we'll create a route like so.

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

### How to configure a CRUD Object
Usually a crud object can be generated using the Command `module:crud {namespace}`. This will generate a CRUD file on the CRUD directory of the module crud folder : `Modules\FooModule\Crud`
Let's see in details the usefulness of each properties and methods.

#### `protected $table (string)`
this protected property hold the table name, subject of the CRUD resource.

#### `protected $mainRoute (string)`
this property hold the base route to the list of entries.

#### `protected $namespace (string)` 
this property hold the name of the crud resouce. This should be unique.

#### `protected $model (string)`
this property hold the class name of the model used by the crud resource.

#### `public $relations`
this property hold the join relationship with othes tables. it's build like so :

```php
public $relations = [
    [ "foreign table name", "local table key", "=", "foreign table key" ]
]
```
using that property, you can build as many relationship as you want.

#### `public $fillable`
This property define the fillable fields for the crud resource.

#### `public function __construct()`
It's the place where the titles and descriptions are defined. It's also the place where the actions of the list are defined.

```php
public function __construct()
{
    parent::__construct();

    $this->list_title           =   __( 'Customers List' );
    $this->list_description     =   __( 'List all customers' );  
    $this->edit_title           =   __( 'Edit a customer' );
    $this->edit_description     =   __( 'Edit a customer details' );  
    $this->create_title         =   __( 'Create a customer' );
    $this->create_description   =   __( 'Create a new customer.' );

    Hook::addFilter( 'crud.entry', [ $this, 'setActions' ], 10, 2 );
}
```
