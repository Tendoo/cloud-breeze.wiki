The module migration helps you to create database migration for a specific module. it can be acheive quickly using the Migration Generator Command on Artisan Console. Here is the basic schema of the artisan command : 

`module:migration {module namespace}  {--delete=}`

### Module Namepace
is a required feature which let you define on which module this migration will be created. The namespace should be written as it's defined on the module config.xml file.

### --delete option
If provided, this option let you delete all migrations available within the module migration folder.

