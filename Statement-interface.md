* Represents object that is used for executing a static SQL statement and returning the results it produces
* Connection.createStement() creates a Statement object for sending SQL statements to the database
* SQL Statements without parameters are normally executed using Statement Objects
* In case if same SQL statement is executed many times, it may be more efficient to use PreparedStatement object
* Statement.execute, Statement.executeUpdate and Statement.executeQuery methods used to execute static SQL statement
*  ResultSet object is returned as result which static SQL statement produces while execution
* By default, only one ResultSet object per Statement object can be open at the same time
* All execution methods in the Statement interface implicitly close a current ResultSet object of the statement if an open one exists
* Reading one ResultSet object long with another, each must have been generate by different Statement objects

### Commonly used methods of Statement interface
|Modifier and Type|Method and Description|
|:----------------|:---------------------|