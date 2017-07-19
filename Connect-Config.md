~In Progress

# Class synopsis
```php
// Members
	private $charset;	// Character set.
	private $error;         // Internal exception handling toggle.
	private $host;	        // Server name or address.
	private $name;	        // Database name.
	private $password;	// Password for user to access database.
        private $user;	        // User name to access database.

// Methods
	// *Magic
	public function __construct(ConnectConfig $connect = NULL)
	
	// *Constructors
	private function construct_error(Error $value = NULL)
		
	// *Accessors
	public function get_charset();		// Return character set.
	public function get_error();		// Return error handler.
	public function get_host();		// Return host name.
	public function get_name();		// Return logical database name.
	public function get_password();		// Return password.
	public function get_user();		// Return user.

	// *Mutators
	public function set_error($value);	// Set error handler.
	public function set_host($value);	// Set host name.
	public function set_name($value);	// Set logical database name.
	public function set_password($value);	// Set password.
        public function set_user($value);	// Set user.
```