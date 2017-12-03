## Summary
Documentation for src/Response.php

## Contents
 * [setVar](#setvar)
 * [writeTemplate](#writetemplate)
 * [write](#write)
 * [setTitle](#settitle)
 * [setDescription](#setdescription)
 * [setBody](#setBody)
 * [addScript](#addscript)
 * [addStylesheet](#addstylesheet)
 * [redirect](#redirect)

## Public Methods
### setVar
Add a variable accessible in the response template
```php
void setVar(string $name, mixed $value)
```

### writeTemplate
Output the site php template file from file path
```php
void writeTemplate(string $templatePath)
```

### write
Output a php content template file from file path
```php
void write(string $templatePath)
```

### setTitle
Set the page meta title
```php
void write(string $title)
```

### setDescription
Set the meta description for the page
```php
void setDescription(string $description)
```

### setBody
Manually set the raw response body output - useful for ajax requests that doen't require a template
```php
void setBody(string $output)
```

### addScript
Add a file to be included as a javascript file import (relative to public directory)
```php
void addScript(string $filePath)
```

### addStylesheet
Add a file to be included as a css file import (relative to public directory)
```php
void addStylesheet($filePath)
```

### redirect
Redirect elsewhere with optional message
```php
void redirect(string $location, [string $message = '' [, string $messageType = 'info']])
```