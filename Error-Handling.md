Errors in Yukon are handled at three levels, each optional.

1. Execution level. By default every action performed by Yukon is verified for errors. If errors occur, an exception will be thrown.
1. Internal catch. By default, Yukon will capture thrown exceptions, halt execution, and send resulting error attributes to the php error log.
1. Application level (recommended). You may wish to disable Yukon's internal exception catch and handle errors yourself at the application level.  A set of error code and message constants are provided (see error codes) to assist in building your own ```try...catch``` blocks.  

# Configuration
The error configuration object controls error handling behavior. See [[Configuration|Home#configuration]] for general configuration use.
```php
$error_config = new ErrorConfig();
```

## Ignore Error Codes
Some errors are unavoidable, in particular, warning type errors that are raised by the _sqlsrv_ driver in response to benign configuration changes. While the _sqlsrv_ driver does allow suppression of all warning type errors, you may instead want to avoid the shotgun approach and only suppress specific errors. 

To enable targeted error suppression, Error Config accepts a doubly linked list object of error codes.

1. Create a list object (See [here](http://php.net/manual/en/class.spldoublylinkedlist.php) if you are unfamiliar with the linked list data structure).

    ```php
    // New list for error codes.
    $codes = new SplDoublyLinkedList();
    ```

1. Push error codes you would like to ignore.

    ```php
    // Error codes to ignore.
    $codes->push(0);	// Cursor type changed.
    $codes->push(5701);	// Changed database context.
    $codes->push(5703);	// Changed language setting.
    ```

1. Pass the list object into error config.
        
    ```php
    $error_config->ignore_codes($codes);
    ```

Note: By default the error codes shown in this use case are already ignored. Create a blank list if you want all error codes to be detected.
```php
// New list for error codes.
$codes = new SplDoublyLinkedList();

// Error codes to ignore.
$codes->push(0);	// Cursor type changed.
$codes->push(5701);	// Changed database context.
$codes->push(5703);	// Changed language setting.

$error_config->ignore_codes($codes);
```


