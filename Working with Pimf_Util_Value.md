A helper class that provides static methods to convert component property values to specific types. For example, a boolean-typed property setter method would be as follows:

```php
public function setPropertyName($value)
{
    $value = Pimf_Util_Value::ensureBoolean($value);
    // $value is now of type boolean
}
```

Properties can be of the following types with specific type conversion rules:

**booleans** string 'true' (case-insensitive) will be converted to true, string 'false' (case-insensitive) will be converted to false.

**arrays** string starting with '(' and ending with ')' will be considered as an array expression and will be evaluated. Otherwise,
an array with the value to be ensured is returned.