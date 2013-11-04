Creates ad-hoc object as data container, using fluent interface, for any purpose you need. Implements tons of magic methods.

Create a new fluent container with attributes
```php
$model = new Pimf\Util\Fluent(array('name' => 'Lammy'));
```

Fluently set the value of a few attributes
```php
$model->name('Lammy')->age(25);
```

Or set the value of an attribute to null.
```php
$model->nullable();
```

Here how it looks inside the $model and the result by retrieving the properties data
```php
'Lammy' === $model->name
25      === $model->age
null    === $model->nullable
```

Yes, you can retrieve the properties also in a old-school way - as a array!
```php
'Lammy' === $model['name']
25      === $model['age']
null    === $model['nullable']
```