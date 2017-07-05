Errors are handled by a configurable catching object. 

## Configuration

To change error configuration, first create an error configuration object.

```php

$error_config = new ErrorConfig();
```

You may then set options accordingly.

### Ignored Error Codes
Some errors are unavoidable, in particular, warning type errors that are raised by the _sqlsrv_ driver in response to benign configuration changes. While the _sqlsrv_ driver does allow suppression of all warning type errors, you may instead want to avoid the shotgun approach and target specific errors.

1. Create a list object.
1. Push error codes you would like to ignore.
1. Pass the list object into error config.

Note: By default the error codes shown in this use case are already ignored. Create a blank list if you want all error codes to be detected.
```php

// New list for error codes.
$codes = new SplDoublyLinkedList();

$codes->push(0);	// Cursor type changed.
$codes->push(5701);	// Changed database context.
$codes->push(5703);	// Changed language setting.

$error_config->ignore_codes($codes);
```


