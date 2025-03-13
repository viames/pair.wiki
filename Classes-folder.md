# Pair framework: Classes folder

Contains all the custom classes of the project. These are loaded automatically, so it is preferable to insert in it the classes whose methods must be available throughout the project. Even the classes that extend Pair should be placed in here.

The classes that must be loaded before the others can be indicated in the `classLoader.php` file by entering the name of each class as a string in this variable:

```PHP
$preload = array('className.php','anotherClassName.php');
```

It is suggested to call each class file with the name of the class itself. Please use [PascalCase](https://en.wikipedia.org/wiki/Camel_case) for all project class names.