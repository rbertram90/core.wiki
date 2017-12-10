## Summary
Provides access to models throughout the application without having to construct multiple instances of each

## Contents
Static Methods
 * [getInstance](#getinstance)

Public Methods
 * [get](#get)
 * [getDatabaseConnection](#getdatabaseconnection)

## Static Methods
### getInstance
Class implements a variation on the singleton pattern so cannot construct directly.
Can have one instance for each database app connects to
```php
rbwebdesigns\core\model\ModelManager getInstance(string $databaseName)
```

## Public Methods
### get
```php
mixed get(string $model)
```

### getDatabaseConnection
```php
rbwebdesigns/core/Database getDatabaseConnection()
```
