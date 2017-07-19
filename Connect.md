~In Progress

```php
// Members
	private $config		= NULL					// Connection parameters object.
	private $connect	= NULL					// Database connection resource.

// Methods
	// *Magic
	public function __construct(ConnectConfig $connect = NULL)	// Opens connection to host.
	public function __destruct()					// Close connection.
		
	// *Accessors
	public function get_config()					// Return connection configuration object.
	public function get_connection()				// Return database connection resource.

	// *Mutators
	public function set_config(ConnectConfig $value)	        // Set config object.

	// *Class core
	public function close_connection()				// Close current connection.
	public function open_connection()				// Attempt database connection.
```