#  From 3.4.x to 3.5.0

* Issue #1017/PR  #1337: Requires changes to all JDBC database connection files: 
    * change class name from `org.apache.commons.dbcp.BasicDataSource` to `org.apache.commons.dbcp2.BasicDataSource`
    * change connection property `maxActive` to `totalActive`