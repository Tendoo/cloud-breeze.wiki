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
       'back_to_list' => __( 'Your text here' ),
   ];
}
```