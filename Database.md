## Summary
Documentation for src/Database.php

## Contents
* [connect](#connect)
* [getConnection](#getconnection)
* [getLastInsertID](#getlastinsertid)
* [query](#query)
* [runPreparedStatement](#runpreparedstatement)
* [selectSingleRow](#selectsinglerow)
* [selectMultipleRows](#selectmultiplerows)
* [selectAllRows](#selectallrows)
* [countRows](#countrows)
* [insertRow](#insertrow)
* [updateRow](#updaterow)
* [deleteRow](#deleterow)

## Public Methods

### connect
Supply connection information and get database connection object in return
```php
PDO connect(string $server, string $name, string $user, string $password)
```

### getConnection
Get the current database connection object - connect() must have already been called
```php
PDO getConnection()
```

### getLastInsertID
Get the ID of the last insert into the database. _Note - has limited use as a public method as needs to be called within database transaction._
```php
int getLastInsertID()
```

### query
Run a raw sql string - recommended to use the helper functions for simple queries and this for more complicated ones 
```php
PDOStatement query(string $queryString)
```

### runPreparedStatement
Run prepared statement SQL (that is already formatted with placeholders) with $values to pass through.
Returns the result of the execution
```php
PDOStatement runPreparedStatement(string $queryString, array $values)
```

### selectSingleRow
Select a single row from database as an associative array
$columnsToSelect can be passed as an array or a string (e.g. '*')
```php
array selectSingleRow(string $tableName, mixed $columnsToSelect, array $where[, string $strOrderBy = '' [, string $strLimit='']])
```

### selectMultipleRows
Select multiple rows from database as a multi-dimentional associative array
$columnsToSelect can be passed as an array or a string (e.g. '*')
```php
array selectMultipleRows(string $tableName, mixed $columnsToSelect, array $where, [string $strOrderBy = '' [, string $strLimit='']])
```

### selectAllRows
Shorthand method for selecting all rows in a table
```php
array selectAllRows(string $tableName, mixed $columnsToSelect, [string $strOrderBy = ''])
```

### countRows
Get a row count
```php
int countRows(string $tableName, array $where='')
```

### insertRow
Insert a new row into a database table. Returns true if successful, false otherwise
```php
bool insertRow(string $tableName, array $values)
```

### updateRow
Update existing row(s) in a database table. Returns true if successful, false otherwise
```php
bool updateRow(string $tableName, array $where, array $values)
```

### deleteRow
Delete row(s) in a database table
```php
PDOStatement deleteRow(string $tableName, array $where)
```