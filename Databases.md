# User database

As said before, Microsoft Azure SQL server was chosen as a host for all databases. A basic database containing username, password, API key etc. was created.  
## Dependencies
   * [MySQL Connector](https://mvnrepository.com/artifact/mysql/mysql-connector-java)
   * [Microsoft JDBC Driver For SQL Server](https://mvnrepository.com/artifact/com.microsoft.sqlserver/mssql-jdbc)
   * [Apache Commons Lang](https://mvnrepository.com/artifact/org.apache.commons/commons-lang3)

## UI diagram
<p align="center">
    <img src="https://github.com/MSrica/sCrypto/blob/simpleUserDatabase/documentation/diagrams/userDatabase.png" width="500">
</p>
The above diagram shows actions taken by the user in regard of the actions taken by the database. A couple of checking algorithms were used to ensure no data is equal.

## Example
```
protected static boolean addUserData(User user){
    final String addUser = "INSERT INTO " + Constants.tableName + "(USERNAME, PASS, EMAIL, API_KEY, API_SECRET, TAAPI_KEY)\n" +
            "VALUES ('" + user.username + "', '" + Arrays.toString(user.password) + "', '" +
                        user.email + "', '" + user.apiKey + "', '" + user.apiSecret  + "', '" +
                       Arrays.toString(user.taapiKey) + "')";
    try (Connection conn = DriverManager.getConnection(Constants.databaseUrl, Constants.adminUsername, Constants.adminPassword);
        PreparedStatement ps = conn.prepareStatement(addUser)){
        ps.executeUpdate();
        return true;
    } catch (Exception e){
        e.printStackTrace();
    }
    return false;
}
```
The code shown above represents adding user values to a table. Normal SQL query is always used which executes after the connection to said database. All connections were done in the try-catch statement in order to throw exception if it happens. In some cases a ResultSet was used to list trough query results.  
All the actions in the testing phase were tested by entering numbers as actions, a method that was later changed by using GUI.


# Transaction database

Work pending