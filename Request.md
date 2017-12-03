## Summary
Documentation for src/Request.php

## Contents
 * [method](#method)
 * [getInt](#getint)
 * [getString](#getstring)
 * [getUrlParameter](#geturlparameter)

## Public Properties
### isAjax
Is this request initiated by ajax? Defaults to false

## Public Methods
### method
Get the request method (GET/POST)
```php
string method(void)
```

### getInt
Get the value of a string integer variable
```php
int getInt(string $key [, int $default = 0])
```

### getString
Get the value of a string request variable
```php
string getString(string $key [, string $default = ''])
```

### getUrlParameter
Get the value of an argument passed through the URL by index
```php
string getUrlParameter(string $index [, mixed $default = false])
```