It is a simple and fast instant caching into a file at you local system. We recommend you to use it for generating static HTML pages.

Reads/writes temporary data to cache files:
```php
$data    = 'some sample data here, as string, array or object';
$cacheId = 'my.data.cache.id';

Pimf_Cache::cache($cacheId, $data);

$hasData = Pimf_Cache::cache($cacheId);

if ($hasData !== null) {
  $data = $hasData
}
```
