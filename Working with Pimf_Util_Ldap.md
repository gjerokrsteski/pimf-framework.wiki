Wrapper for Lightweight Directory Access Protocol and for a access to "Directory Servers".

For use please add the following to the end of the *config.app.php* file:

```php
'ldap' => array(

   // where in the directory tree to be started for specific objects searching (is optional)
   'basedn' => 'dc=example,dc=com'

   // hostname of the domain controller
   'host' => 'dc',

   // the domain name
   'domain' => 'example.com',

   // optionally require users to be in this group
   'group' => 'AppUsers',

   // domain credentials the app should use to validate users
   // this user does not need any privileges - it's just used to connect to the DC.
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