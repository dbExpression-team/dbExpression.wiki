dbExpression supports both synchronous and asynchronous assembly and execution of QueryExpressions.  The difference is simply using the ```Execute``` vs ```ExecuteAsync``` methods.  For example the following QueryExpression is executed synchronously:

```c#
db.SelectMany<Person>().From(dbo.Person).Execute();
```

and the corresponding async version:

```c#
await db.SelectMany<Person>().From(dbo.Person).ExecuteAsync();
```

The ```Execute``` (and ```ExecuteAsync```) method has several overloads, which enable custom behavior for the query that is executed.

commandTimeout

connection

Func<ISqlFieldReader, TEntity> map

Action<ISqlFieldReader> read