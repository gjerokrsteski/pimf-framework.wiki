**Step 1.** Download PIMF

```php
git clone --recursive https://github.com/gjerokrsteski/pimf.git
```

**Step 2.** Extract the PIMF archive and upload the contents to your web server.

**Step 3.** Open the config.php file and set

```php
'environment' => 'production'
'local_temp_directory' => '/tmp/' //if necessary
```

**Step 4.** Go to your PIMF root directory and run the command:  

```cli
php pimf core:init
```

**Step 5.** Navigate to your application in a web browser.

If all is well, you should see a pretty PIMF splash page. Get ready - there is lot more to learn!
