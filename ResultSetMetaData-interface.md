* An object that can be used to get information about the types and properties of the columns in a ResultSet object.
* The following code fragment 
  * creates the ResultSet object rs,
  * creates the ResultSetMetaData object rsmd, and
  * uses rsmd to find out how many columns rs has and whether the first column in rs can be used in a WHERE clause. 

```java
     ResultSet rs = stmt.executeQuery("SELECT a, b, c FROM TABLE2");
     ResultSetMetaData rsmd = rs.getMetaData();
     int numberOfColumns = rsmd.getColumnCount();
     boolean b = rsmd.isSearchable(1);
```

### Commonly used methods of ResultSetMetaData interface
|Modifier and Type|Method and Description|
|:----------------|:---------------------|
|`String`|`getSchemaName(int column)`<br />Get the designated column's table's schema.|
|`String`|`getTableName(int column)`<br />Gets the designated column's table name.|
|`String`|`getColumnName(int column)`<br />Get the designated column's name.|
|`String`|`getColumnTypeName(int column)`<br />Retrieves the designated column's database-specific type name.|
|`int`|`getColumnCount()`<br />Returns the number of columns in this ResultSet object.|

