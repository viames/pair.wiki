# Pair framework: index.php

This is the only access point of the project, as foreseen by the monolithic application architecture. This file provides for the initialization of the framework, the possible start up of the API functions, the management of user sessions, the loading of any shared libraries and finally the start of the module according to the [Model-View-Controller](https://en.wikipedia.org/wiki/Model-View-Controller) schema.

The following code allows to specify a module by its name that could be run by outside the authenticated area. Name of the module is `catalog` in the example.

```php
// guest module
$app->setGuestModule('catalog');
```

A default start file of a Pair application contains the following lines:

```php
<?php

use Pair\Core\Application;

// custom user class (optional)
define ('PAIR_USER_CLASS', 'CustomUser');

// initialize composer
require dirname(__DIR__) . '/vendor/autoload.php';

// start the Application
$app = Application::getInstance();

// oAuth2 token creation (optional)
$app->setGuestModule('oauth2');

// initialize project classes
require APPLICATION_PATH . '/classes/classLoader.php';

// any API requests (optional)
$app->runApi();

// any session
$app->manageSession();

// start controller and then display
$app->startMvc();
```