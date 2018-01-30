## Summary
Documentation for src/Request.php

## Contents
Constructor


Public Properties
* [isAjax](#isajax)

Public Methods
 * [method](#method)
 * [getInt](#getint)
 * [getFloat](#getfloat)
 * [getString](#getstring)
 * [getControllerName](#getcontrollername)
 * [getUrlParameter](#geturlparameter)

## Constructor
```php
new Request([array $options = array()]);

// Request requires following structure:
//   index.php?p=controller&query=content/123
// Likely to have been redirected from:
//   /controller/content/123
// Name of controller request parameter key can be changed (defaults to 'p')

$options = [
    'controllerName' => 'p'
];
```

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
Get sanitized value of a integer request variable
```php
int getInt(string $key [, int $default = 0])
```

### getFloat
Get sanitized value of a float request variable
```php
int getFloat(string $key [, float $default = 0.0])
```

### getString
Get sanitized value of a string request variable
```php
string getString(string $key [, string $default = ''])
```

### getControllerName
Get the name of the controller to be used to handle request
```php
string getControllerName()
```

### getUrlParameter
Get the value of an argument passed through the URL by index
```php
string getUrlParameter(string $index [, mixed $default = false])
```