It is a simple and fast instant caching into a file at you local system. We recommend you to use it for
generating static HTML pages.

Write and read temporary data to cache files:
```php
  $html = 'some sample data here, as string, array or object!';
  $cache_id = '/path/to/directory/'.'my-data-cache-id.html';

  \Pimf\Util\Cache::put($cache_id, $html, '+2 minutes');

  $hasData = \Pimf\Util\Cache::retrieve($cache_id);

  if ($hasData !== null) {
     $html = $hasData
  }
```

Deleting cache file:
```php

  $cache_id = '/path/to/directory/'.'my-data-cache-id.html';

  $deleted = \Pimf\Util\Cache::forget($cache_id);

```
