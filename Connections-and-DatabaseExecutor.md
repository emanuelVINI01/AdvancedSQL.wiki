## Creating a SQLite connection

```java

DatabaseType sqliteDatabase = new SQLiteDatabaseType(new File("example.db"));
Connection connection = sqliteDatabase.connect();
```

## Creating a MySQL connection

```java

DatabaseType mysqlDatabase = new MySQLDatabaseType("localhost:3000", "root", "", "testing"); // Host, username, password, database
Connection connection = mysqlDatabase.connect();
```

## Creating the DatabaseExecutor

```java

DatabaseExecutor = new DatabaseExecutor(connection);
databaseExecutor.update("CREATE TABLE IF NOT EXISTS test (id INT)"); //Run a update query
```

