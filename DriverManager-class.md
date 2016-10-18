* `DriverManager` class acts as basic service for managing a set of JDBC drivers
* `DriverManager.getConnection` returns `Connection` object to the specified database
* Database specific driver must be register before making connection
  * `Class.forName(driverName)` loads the specified driver (earlier than JDBC 4)
  * Applications no longer need to explicitly load JDBC drivers using `Class.forName()` from JDBC 4
  * Existing programs which currently load JDBC drivers using `Class.forName()` will continue to work without modification

<a href="https://docs.oracle.com/javase/8/docs/api/java/sql/DriverManager.html" target="_blank">Learn More...</a>