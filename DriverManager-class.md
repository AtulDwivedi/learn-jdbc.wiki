* `DriverManager` class acts as basic service for managing a set of JDBC drivers.
* `DriverManager.getConnection` returns `Connection` object to the specified database.
* Applications no longer need to explicitly load JDBC drivers using `Class.forName()` from JDBC 4.
* Existing programs which currently load JDBC drivers using `Class.forName()` will continue to work without modification. 