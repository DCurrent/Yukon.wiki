Errors in Yukon are handled by a catching object. By default, any detected error will throw an exception, halt all execution and send results to the PHP log. For your own applications, you will want to turn off internal error handling and use your own ```try...catch``` blocks. Error code and default message constants are provided to assist in writing your blocks.

# Configuration
The error configuration object controls error handling behavior. See [[Configuration|Home#configuration]] for general configuration use.
```php
$error_config = new ErrorConfig();
```

## Ignore Error Codes
Some errors are unavoidable, in particular, warning type errors that are raised by the _sqlsrv_ driver in response to benign configuration changes. While the _sqlsrv_ driver does allow suppression of all warning type errors, you may instead want to avoid the shotgun approach and target specific errors.

1. Create a list object.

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


