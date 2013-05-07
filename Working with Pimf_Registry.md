A well-known object that other objects can use to find common objects and services. Acts also as a dependency injection container. **Note that storing resources in a registry is not permitted!**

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
### Following objects are directly accessible and came out of the box:

**conf** that repressnts the configuration list.
```php
 $conf = Pimf_Registry::get('conf')
```

**env** that represents [Pam_Environment](https://github.com/gjerokrsteski/pimf/blob/master/core/Pimf/Environment.php) object which delivers methods for server and execution environment information.
```php
 $env = Pimf_Registry::get('env')
```

**logger** that represents [Pam_Logger](https://github.com/gjerokrsteski/pimf/blob/master/core/Pimf/Logger.php) object which delivers methods for common logging options into a file.
```php
 $logger = Pimf_Registry::get('logger')
```

**em** that represents [Pimf_EntityManager](https://github.com/gjerokrsteski/pimf/blob/master/core/Pimf/EntityManager.php) object which delivers methods for data persistence and object relational mapping.
```php
 $em = Pimf_Registry::get('em')
```