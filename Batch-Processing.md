There can be requirement where multiple times insert, update or delete operations are needed to be performed with database. In such case hitting database again and again causes database performance bottle neck. To overcome such problems `JDBC API` provides **batch processing** support that allows us to perform related operation all together in one shot.

### Batch processing in `Statement`
|Modifier and Type     |Method and Description|
|:---------------------|:---------------------|
|`void`|`addBatch(String sql)`<br /> Adds the given SQL command to the current list of commands for this Statement object.|
|`void`|`clearBatch()`<br /> Empties this Statement object's current list of SQL commands.|
|`int[]`|`executeBatch()`<br /> Submits a batch of commands to the database for execution and if all commands execute successfully, returns an array of update counts.|
|`default long[]`|`executeLargeBatch()`<br /> Submits a batch of commands to the database for execution and if all commands execute successfully, returns an array of update counts.|

### Batch processing in `PreparedStatement`
|Modifier and Type     |Method and Description|
|:---------------------|:---------------------|
|`void`|`addBatch()`<br /> Adds a set of parameters to this PreparedStatement object's batch of commands.|