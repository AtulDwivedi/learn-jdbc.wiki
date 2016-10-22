* Images are stored in database as `BLOB`(i.e. binary large object)
* Below is the table to create table to save photo

```sql
CREATE TABLE PROFILE 
  ( 
     name  VARCHAR(40), 
     photo BLOB 
  ); 
```