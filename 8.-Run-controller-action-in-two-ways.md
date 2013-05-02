- at the browser, by calling the controller-action on sending the GET parameters to your request

```bash
/index.php?controller=blog&action=showentry
```
- at the command line interface by executing the command

```bash
php pimf blog:insert
```

Here you can see how they are defined at the blog-controller:

```php
 class MyFirstBlog_Controller_Blog
 extends Pimf_Controller_Abstract
 {
   public function showentryAction()
   {
     // ...
   }

   public function insertCliAction()
   {
    // ...
   }
 }
```

Maybe you wonder about that - but that is the easiest way to make some possibility for scaffolding or manipulating data without implementing a backend interface.
All methods at the controller who have the suffix "Action()" can be accessed only from the browser and methods who have the suffix "CliAction()" can be accessed only on the command line interface.
If you want to send message to you interface than throw Pimf_Controller_Exception. This will be printed out at the view.
