Hooks are used to extends or modify the behaviour of NexoPOS during the runtime. It consist of actions and filters. 

## How does the actions works

Actions occur when a specific event is triggered. This actions handler report to all subscribers that a specific event has occured on the system. It might be when a user sign up or when an order is saved. Tendoo has build-in actions, but you can create custom even as well.

## How does filters works

Filter provide a way to modify data used on system on run time. It might be used to add custom menus, change the redirection page, remove or add columns to a table and so on.

|                                                                                 |  |  |
|---------------------------------------------------------------------------------|--|--|
| [dashboard.menus](https://github.com/Tendoo/cms/wiki/_Filter-:-dashboard.menus) |  |  | 