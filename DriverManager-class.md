* `DriverManager` class acts as basic service for managing a set of JDBC drivers
* `DriverManager.getConnection` methods returns the `Connection` object to the supplied database
* `DriverManager` attempts to select an appropriate driver from the set of registered JDBC drivers
* Driver must be present in the classpath so that it can be loaded using `Class.forName(driverClassName)`
* Since JDBC 4.0, Applications no longer need to explicitly load JDBC drivers using `Class.forName()`
* Existing programs which currently load JDBC drivers using `Class.forName()` will continue to work without modification

### Commonly used methods of DriverManager class

|Modifier and Type|Method and Description|
|:----------------|:---------------------|
|`static void`|`registerDriver(Driver driver)`<br /> Registers the given driver with the DriverManager.|
|`static void`|`deregisterDriver(Driver driver)`<br />Removes the specified driver from the DriverManager's list of registered drivers.|
|`static Connection`|`getConnection(String url)`<br />Attempts to establish a connection to the given database URL.| 
|`static Connection`|`getConnection(String url, Properties info)`<br />Attempts to establish a connection to the given database URL.|
|`static Connection`|`getConnection(String url, String user, String password)`<br />Attempts to establish a connection to the given database URL.|
|`static Driver`|`getDriver(String url)`<br />Attempts to locate a driver that understands the given URL.|
|`static Enumeration<Driver>`|`getDrivers()'<br />Retrieves an Enumeration with all of the currently loaded JDBC drivers to which the current caller has access.|
