The api server is compatible with CRUD component which should be defined using a specific shape. Note that, every installed module could hook into the event process of Tendoo CMS in order to inject or change a behaviour.

Defining a CRUD component start by hooking to an event "register.crud", which is, to be more precise, a filter. Here is an example : 

```php
Hook::addFilter( 'register.crud', function( $namespace ) {
   if ( $namespace === 'envato-licences' ) {
      return \Modules\MyModule\Crud\TheCrud::class;
   }
   return $namespace;         
}, 10, 1 );
```
Once the crud has been defined, let's configure it by providing some useful resources.
### Defining the labels
The label should be defined under a method called "getLabels". This provide a visual text for the current crud resource, allowing to customize the text used on crud resource. This method should then return an associative array with the localized text as follow : 

```php
public function getLabels()
{
   return [
       'list_title' => __( 'Your text here' ),
       'no_entry' => __( 'Your text here' ),
       'create_new' => __( 'Your text here' ),
       'create_title' => __( 'Your text here' ),
       'create_description' => __( 'Your text here' ),
       'edit_title' => __( 'Your text here' ),
       'edit_description' => __( 'Your text here' ),
       'back_to_list' => __( 'Your text here' ),
   ];
}
```

### Defining the URL
the url are used to ensure the navigation throughout the crud component. This should be configured from the method "getLinks" which belongs to the crud instance. This method should then return an associative array with the following shape : 

```php
public function getLinks()
{
    return [
        'create'    =>  '/dashboard/crud/envato-licences/create',
        'list'    =>  '/dashboard/crud/envato-licences',
        'edit'    =>  '/dashboard/crud/envato-licences/edit/#',
    ];
}
```

### Defining the fields
You can choose to handle the field within the class (Crud) or save it elsewhere. Usually, the fields are saved within a separate class responsible of serving the fields. However, you should have a method `getFields` within your crud class which receive 1 optional parameter. That optional parameter could be `null` or an instance of the module of the crud and return an array of fields.
This module is transfered to the class responsible of the field which will populate the form accordingly.

```php
/**
 * Fields
 * @param  object/null
 * @return  array of field
 */
public function getFields( EnvatoLicence $entry = null ) 
{
    $fields     =   app()->make( Field::class );
    return $fields->get( YourField::class, 'get', $entry );
}
```
We do assume `YourField` and `Field` are imported on the top of the crud resource.

### Restricing an access to a resource
Every action which should be taken to a crud entity goes through an access verification. This is performed to proceed a verification before a crud interface loads. For example, if a user attempt to a edit something and don't have access to that privilege, before loading the edit ui, an error will be throwed.

```php
public function canAccess( $fields )
{
    if ( /** if the user has access **/ ) {
        return [
            'status'    =>  'success',
            'message'   =>  __( 'The access is granted.' )
        ];
    }

    throw new AccessDeniedException( __( 'You don\'t have access to that ressource' ) );
}
```
The `canAccess` method accepts an array with 3 keys : `namespace`, `type` and `id`.
- `namespace` is a string of the current crud resource. It mean to be unique and always provided.
- `type` is a string of the current ui the user attempt to access. It could be "crud.create" or "crud.edit"
- `id` is a number of the current entry which will be edited. This id is a `number` only while editing a resource. Otherwise it's `null`.
Don't forget to import : `Tendoo\Core\Exceptions\AccessDeniedException` on top of the crud class.

### Catch an form request : while creating and editing
You could perform additionnal actions while creating or editing a crud entity. This could respectively be made with the method : `filterPostInputs` and `filterPutInputs`. These two method receive the current form data (as an array) and you could perform any kind of modification you wants over it. Make sure to return the `$inputs` provided as a parameter.

```php
/**
 * Filter POST input fields
 * @param array of fields
 * @return array of fields
 */
public function filterPostInputs( $inputs )
{
    return $inputs;
}
```