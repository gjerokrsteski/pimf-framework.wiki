A well-known object that other objects can use to find common objects and services. Acts also as a dependency injection container.
Note that storing resources in a registry is not permitted!

Common access
```php
 $registry = new Pimf_Registry();
 $registry->your_key = "123";
```

Static access
```php
 Pimf_Registry::set('your_key', "123")
 Pimf_Registry::get('your_key')
```