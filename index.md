This is the only access point of the project, as foreseen by the monolithic application architecture. This file provides for the initialization of the framework, the possible start up of the API functions, the management of user sessions, the loading of any shared libraries and finally the start of the module according to the [Model-View-Controller](https://en.wikipedia.org/wiki/Model-View-Controller) schema.

The following code allows to specify a module by its name that could be run by outside the authenticated area. Name of the module is `cronjob` in the example.

```php
// guest module
$app->setGuestModule('cronjob');
```


