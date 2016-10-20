In order to access database and perform operations using **JDBC API**, you can follow below steps:  

1. [Establishing a connection](#establishing-a-connection)
2. [Create a statement](#create-a-statement)
3. [Execute the query](#execute-the-query)
4. [Process the result](#process-the-result)
5. [Close the connections](#close-the-connections)

### Establishing a connection
**DriverManager** class lets Java Application to connect to a data source. JDBC drivers need to be added before establishing the data base connection. If you are using JDBC 4.0 or later, drivers found within the classpath, will be automatically loaded by `DriverManager` class.

**Syntax**:

```java
Connection conn = DriverManager.getConnection(url, user, password);
```

`DriverManager` class provides three ways to connect to the database.

1. `getConnection(String url)` - connects to database pointing to `url`
2. `getConnection(String url, Properties info)` - connects to database pointing to `url` by using passed properties
3. `getConnection(String url, String user, String password)` - connects to database pointing to `url`, `user` and `password`

**Note**: 

* All above three methods returns reference to `Connection` type object
* `DriverManager.getConnection()` throws `SQLException`

Below is the code snippet of how to establish connection to the database:

```java
    public Connection getConnection() throws SQLException {

		Connection conn = null;
		String url = "jdbcURL";
		String user = "username";
        String password = "password";
		
                 conn = DriverManager.getConnection(url, user, password);

		System.out.println("Connected to database");
		return conn;
	}
```

**URL**  
* A database connection URL is a string that your DBMS JDBC driver uses to connect to a database. 
* It can contain information such as where to search for the database, the name of the database to connect to, and configuration properties. 
* The exact syntax of a database connection URL is specified by your DBMS. Below are the some examples of **URLs**  
  * MySQL: jdbc:mysql://localhost:3306/  
  * Java DB: jdbc:derby:testdb;create=true  
  * H2: jdbc:h2:~/test  

### Create a statement
A `Statement` is an interface which represents SQL statement. You need connection object to create a `Statement` object. This `Statement` object executes and returns `ResultSet` object, which is a table of data representing a database result set.  

**Syntax**:

    Statement stmt = con.createStatement();

There are mainly three type of statements:  

1. `Statement`: Used to implement simple SQL statements with no parameters.
2. `PreparedStatement`
  * Extends `Statement`
  * Used for precompiling SQL statements that might contain input parameters
3. `CallableStatement`
  * Extends `PreparedStatement`
  * Used to execute stored procedures that may contain both input and output parameters

### Execute the query
To execute a query, an `execute` method can be called using `Statement `object.

**Syntax**:

    ResultSet rs = stmt.executeQuery(query);

There are mainly three methods that helps to execute SQL queries.

1. `execute`:  
  * Returns `true `if the first object that the query returns is a `ResultSet`object. 
  * Use this method if the query could return one or more `ResultSet` objects. 
  * Retrieve the `ResultSet` objects returned from the query by repeatedly calling `Statement.getResultSet`.
2. `executeQuery`: Returns one `ResultSet` object.
3. `executeUpdate`:  
  * Returns an integer representing the number of rows affected by the SQL statement. 
  * Use this method if you are using INSERT, DELETE, or UPDATE SQL statements.

### Process the result
`ResultSet` object obtained after executing SQL query contains results returns from the database. You can iterate over result set using cursor pointer. Initially this cursor points before first row, `ResultSet` provides various methods to move the cursor eg: `ResultSet.next()` method.

Below is the code snippet to retrieve and process the result from database:

	try {
		stmt = con.createStatement();

		rs = stmt.executeQuery("SELECT * FROM LEARN_JDBC");
		while (rs.next()) {
		System.out.print(rs.getInt(1));
		System.out.print(" ");
		System.out.println(rs.getString(2));
	}
        //...

**Note**:
* This cursor is not database cursor

### Close the connections
When you are done with using `ResultSet`, `Statement` and/or `Connection`, call respective `close` method to immediately release the resources it is using.

**Syntax**:

    } finally {
        if (stmt != null) { stmt.close(); }
    }

**and**

    } finally {
        if (conn!= null) { conn.close(); }
    }

**Note**:
* When you call `Statement.close` method, its `ResultSet` objects are closed
* `ResultSer.close`, `Statement.close` and `Connection.close` throws `SQLException`
* While calling `close` methods you need to either add `throws SQLException` clause to your method or just surround this code snippet with `try` and `catch` like given below:  

**Catch the SQLException while closing the resources**:  

	finally {
		if (conn != null) {
			try {
				conn.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
	}