Errors are handled by a configurable catching object. 

Configuration

To change error configuration, first create an error configuration object.

```php

$error_config = new ErrorConfig();
```

You may then set options accordingly.

Ignore error codes. By creating a linked list, you may instruct the error handler to ignore specific error codes.
```php

// New list for error codes.
$codes = new SplDoublyLinkedList();

$codes->push(0);	// Cursor type changed.
$codes->push(5701);	// Changed database context.
$codes->push(5703);	// Changed language setting.

$error_config->ignore_codes($codes);
```


