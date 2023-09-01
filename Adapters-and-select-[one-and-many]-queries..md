# Creating a adapter

```java

class MyAdapter implements ISQLResultAdapter<Integer> {
  

   public Integer adapt(ISimpleResultSet resultSet) {
      return resultSet.get("id");
   }

}
```

# Using the adapter

```java

MyAdapter myAdapter = new MyAdapter();

int queryOne = databaseExecutor.selectOne("SELECT * FROM testing WHERE id = 1", myAdapter);

```