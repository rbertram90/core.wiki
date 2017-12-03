## Summary
Documentation for src/Request.php

## Contents
 * [method](#method)
 * [getInt](#getint)
 * [getString](#getstring)
 * [getUrlParameter](#geturlparameter)

## Public Methods

### method
Get the request method (GET/POST)
```php
string method(void)
```

### getInt
Get the value of a string integer variable
```php
int getInt($key [, $default = 0])
```

### getString
Get the value of a string request variable
```php
string getString($key [, $default = ''])
```

### getUrlParameter
Get the value of an argument passed through the URL by index
```php
string getUrlParameter(string $index [, $default = false])
```