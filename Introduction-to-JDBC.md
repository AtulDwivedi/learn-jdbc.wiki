JDBC stands for **Java Database Connectivity**. Java provides JDBC API as a part of it's JSE implementation. The JDBC API is a Java API that can access any kind of tabular data, especially data stored in a **Relational Database**(Oracle, MySQL, SQL Server etc.).  
### JDBC helps to perform below operation with data sources:  
1. Establishing connection with data source like database  
2. Executing queries to the database  
3. Retrieving and processing result received from database as a result of query execution in step 2  

### Basic code snippet to perform above mentioned steps  
    public void connectToAndQueryDatabase(String username, String password) {

    Connection con = DriverManager.getConnection(
                         "jdbc:myDriver:myDatabase",
                         username,
                         password);

    Statement stmt = con.createStatement();
    ResultSet rs = stmt.executeQuery("SELECT a, b, c FROM Table1");

    while (rs.next()) {
        int x = rs.getInt("a");
        String s = rs.getString("b");
        float f = rs.getFloat("c");
    }
    }
