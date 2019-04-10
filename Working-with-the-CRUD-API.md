The CRUD API helps you create ready to use component which can proceed create, read, update and delete operation over a model on the database. Cloud Breeze ship a build-in CRUD component which can be used by any module within the dashboard or there is also a npm package that you can use on your Angular/Angular Material project.
This guide will help you to get started with the CRUD API.

## Creating a CRUD Class
In order to start using the CRUD API, you need to define the crud php class within your module. There is a build-in artisan command which help you to generate that class quickly.

`php artisan modules:crud foo_module`

This open the generation process. Make sure to replace `"foo_module"` by the actual namespace of your module. You'll then be
asked to provide : 
- the name of the resource. You can set any human name here
- the table which should be used for your crud class
- the route name. Here you can provide a URL like name for your crud class. for example : my-crud-class
- the namespace of your crud class. You can use the same value as the route name.
- the module class used or your crud class. For examle `MyModules\Foo\Bar\Models\MyModel`.
- the relationship with your crud and other tables. example : tendoo_users, id, user_id. This means, link the crud table to the table `"tendoo_users"` by using the `"id"` as a reference on the table `"tendoo_users"` which is linked to the column `"user_id"` on the crud table.
- the fillable columns. This will be used to secure which value could be filled by the crud class.
