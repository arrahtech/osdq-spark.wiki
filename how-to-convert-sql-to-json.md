How to convert SQL to JSON using osDQ-Spark

- Add datasource for each original tables. Derived tables can be build during data processing phase
- Whichever columns you need you can put in selectedColumns -  [] means all or it can be comma separated
- Joins and Filters can be added in JSON transformation
- Derivative columns are not supported in join conditions to first add columns with derivatives then join
- selectExpr block can be from File. Similarly column header can be taken from file. This files can be multiline. It has a predefined format

> FROM (select * from schema.tablename WHERE FCUR <> 'EUR') tablename    

__Equivalent JSON__

```json
"datasources": [
    {
      "name": "tablename",
      "location":"/path/to/tablename.csv",
      "locationType": "static",
      "format": "csv",
      "selectedColumns": []
    }
```
OR (if it is database)

```json
{
  "name": "tablename",
  "format": "jdbc", 
  "jdbcparam":"url,jdbc:mysql://localhost:3306/mysql,driver,com.mysql.jdbc.Driver,user,root,password,root,dbtable,(select * from schema.tablename WHERE FCUR <> 'EUR') AS T,partitionColumn,parent_category_id,lowerBound,0,upperBound,10000,numPartitions,10",
  "selectedColumns": []
}
```

We have several other examples of different kind or queries, please refer our [wiki](/sample-sql-to-json) page for details.
