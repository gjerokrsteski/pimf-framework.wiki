Wrapper for Lightweight Directory Access Protocol and for a access to "Directory Servers".

For use please add the following to the end of the [config.app.php](https://github.com/gjerokrsteski/pimf-blog/blob/master/app/config.app.php) file:
```php
'ldap' => array(

   //Hostname of the domain controller
   'host' => 'dc',

   // The domain name
   'domain' => 'example.com',

   // Optionally require users to be in this group
   //'group' => 'AppUsers',

   // Domain credentials the app should use to validate users
   // This user does not need any privileges - it's just used to connect to the DC.
   'user' => 'ldap-user_here',
   'password' => 'ldap-password-here',
),
```

### Usage of Pimf\Util\Ldap

Retrieve the current user of the application.
```php
$ldap = new Pimf\Util\Ldap();
$user = $ldap->retrieve($token);
```

Attempt to log a user into the application.
```php
$user = $ldap->attempt($username, $password);
```

Checks group membership of the user, searching in the specified group and its children (recursively)
```php
$user = $ldap->checkGroup($userDN, $groupDN);
```

Fetch user by DN
```php
$user = $ldap->getUser($userDN)
```