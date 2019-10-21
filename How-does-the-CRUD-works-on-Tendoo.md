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

This will bind a class for a specific crud namespace: "mycrud". 

### How to configure a CRUD Object
Usually, a crud object can be generated using the Command `module:crud {namespace}`. This will generate a CRUD file on the CRUD directory of the module: `Modules\FooModule\Crud`
Let's see in detail the usefulness of each property and method.

#### `protected $table (string)`
this protected property holds the table name, subject of the CRUD resource.

#### `protected $mainRoute (string)`
this property holds the base route to the list of entries.

#### `protected $namespace (string)` 
this property holds the name of the crud resource. This should be unique.

#### `protected $model (string)`
this property holds the class name of the model used by the crud resource.

#### `public $relations`
this property holds the join relationship with others tables. it's built like so :

```php
public $relations = [
    [ "foreign table name", "local table key", "=", "foreign table key" ]
]
```
using that property, you can build as many relationships as you want.

#### `public $fillable`
This property defines the fillable fields for the crud resource.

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
