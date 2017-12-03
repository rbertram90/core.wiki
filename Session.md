## Summary
Documentation for src/Session.php

## Contents
 * [get](#get)
 * [set](#set)
 * [addMessage](#addmessage)
 * [getMessage](#getmessage)
 * [getAllMessages](#getallmessages)

## Public Methods
### get
Get a session variable
```php
mixed get(string $name [, string $default = ''])
```

### set
Set a session variable
```php
void set(string $name, mixed $value)
```

## Static Methods
### addMessage
Add a flash message to show to the user on next page view
```php
void addMessage(string $message [, string $type = 'info'])
```

### getMessage
Get & remove the first message
```php
string getMessage(void)
```

### getAllMessages
Get all messages & empty
```php
array getAllMessages(void)
```