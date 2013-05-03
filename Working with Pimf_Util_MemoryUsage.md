Sometimes you want to have the 'PHP Memory Usage Information' of your script. PIMF delivers a util class, which can be used to collect
the PHP script memory usage information.

```php
  // Create new MemoryUsageInformation class
  $memoryUsage = new Pimf_Util_MemoryUsage(true);
  // Set start
  $memoryUsage->setStart();
  // Set memory usage before loop
  $memoryUsage->setMark('Before Loop');

     // Create example array
     $a = array();

     // logic, logic, logic like fill array with uniqids.
     for($i = 0; $i < 100000; $i++) {
        $a[$i] = uniqid();
     }

  // Set memory usage after loop
  $memoryUsage->setMark('After Loop');

     // Unset array
     unset($a);

  // Set memory usage after unset
  $memoryUsage->setMark('After Unset');
  // Set end
  $memoryUsage->setEnd();
  // Print memory usage statistics
  $memoryUsage->printInformation();
```

The output will be:
```cli
 // Example Output of Memory Usage Information class.
 Time: 1334563829 | Memory Usage: 512.00 KB | Info: Initial Memory Usage
 Time: 1334563829 | Memory Usage: 512.00 KB | Info: Before Loop
 Time: 1334563829 | Memory Usage: 17.25 MB | Info: After Loop
 Time: 1334563829 | Memory Usage: 1.00 MB | Info: After Unset
 Time: 1334563829 | Memory Usage: 1.00 MB | Info: Memory Usage at the End

 Peak of memory usage: 17.25 MB
```
