## Execution Pipeline
When dbExpression expressions are executed using one of the various execute methods (```.Execute()``` or ```.ExecuteAsync()```), an execution pipeline is created that manages:
* Assembly - translating the dbExpression created in code to a sql statement to execute against the target database.
* Execution - acquiring a sql connection, creating a sql command, populating parameters, and executing the sql statement against the target database.
* Conversion/Mapping - managing the returned data/rowsets and mapping to POCOs and/or scalar values.

When a dbExpression expression is executed by an execution pipeline, the execution pipeline raises various events that enable the application of cross-cutting concerns across all queries.  An example case would be setting an audit field value to a value from the current logged on user, or when there are reasons to log certain activities.  While all dbExpression expressions are executed using ```.Execute()``` or ```.ExecuteAsync()```, the actual constructed execution pipeline is different based on whether the query is a SELECT, INSERT, UPDATE, or DELETE operation.  Each one of these distinct execution pipelines raise different event types.  However, all execution pipelines raise the following events:
* ```OnBeforeSqlStatementAssembly``` - This event is fired *prior* to constructing a sql statement from the dbExpression query expression.
* ```OnAfterSqlStatementAssembly``` - This event is fired *after* constructing a sql statement from the dbExpression query expression.  At this stage, a sql statement and all parameters have been constructed.
* ```OnBeforeSqlStatementExecution``` - This event is fired *just before* a sql command is executed against the target database.
* ```OnAfterSqlStatementExecution``` - This event is fired *just after* a sql command is executed against the target database.  At this stage, any output parameters are available.

### SELECT Query Execution Pipeline
When executing SELECT operations, the following additional events can be subscribed to:
* OnBeforeSelectQueryExecution
* OnAfterSelectQueryExecution
  
The order of events:

![Select Query Expression Pipeline](img/select-execution-pipeline.png)

### INSERT Query Execution Pipeline
When executing INSERT operations, the following additional events can be subscribed to:
* ```OnBeforeInsertQueryExecution```
* ```OnAfterInsertQueryExecution```
  
The order of events:

![Insert Query Expression Pipeline](img/insert-execution-pipeline.png)

### UPDATE Query Execution Pipeline
When executing UPDATE operations, the following additional events can be subscribed to:
* ```OnBeforeUpdateQueryExecution```
* ```OnAfterUpdateQueryExecution```
  
The order of events:

![Update Query Expression Pipeline](img/update-execution-pipeline.png)

### DELETE Query Execution Pipeline
When executing DELETE operations, the following additional events can be subscribed to:
* ```OnBeforeDeleteQueryExecution```
* ```OnAfterDeleteQueryExecution```
  
The order of events:

![Delete Query Expression Pipeline](img/delete-execution-pipeline.png)

### Event Configuration
To receive a specific event during execution of a dbExpression expression, you must subscribe to the event by providing a delegate to execute.  Each delegate receives a context object specific to the fired event.  This context allows you to change properties of the dbExpression expression, or perform any other activities.  Subscribing to events is done where dbExpression is initially configured; i.e. Program.cs or Startup.cs.

The following example logs a message when anyone performs a select query:
```c#
dbex.AddMsSql2019Database<NorthwindDatabase>(
        (serviceProvider, database) =>
        {
            database.ConnectionString.Use(Configuration.GetConnectionString("Default"));

            database.Events.OnBeforeSqlStatmentAssembly(context =>
                {
                    if (context.Expression is SelectQueryExpression)
                    {
                        logger.LogDebug("{Name} is selecting {Entity} records.", HttpContext.Current.User.Name, context.EntityType);
                    }
                }
            );
        });
    }
```

## Custom Mapping

## dbex "Helper" Class

### Coerce
Sometimes you can logically construct a query that returns a CLR type that is different than the one inferred by dbExpression.  For example, let's say there is a 'Person' table in the database with a 'BirthDate' column that has a sql DbType of DATETIMEOFFSET and allows null.  In this example, the following dbExpression expression would return a value of type ```DateTime?```:
```c#
DateTime? birthDate = db.SelectOne(dbo.Person.BirthDate)
    .From(dbo.Person)
    .Execute();
```
  
Great, just what was expected.  But if you logically change the query to:
```c#
DateTime? birthDate = db.SelectOne(dbo.Person.BirthDate)
    .From(dbo.Person)
    .Where(dbo.Person.BirthDate != DBNull.Value)
    .Execute();
```
Note that we added a WHERE predicate that specifies the birth date can't be null.  But our return type is still ```DateTime?```, which still works, but we would like the return type to be the non-nullable version; i.e. ```DateTime```.  The reason it returns the nullable version is there is no correlation (and really can't be) between any WHERE predicates or JOIN conditions and the inferred return type.  So, you could handle the response in this way:

```c#
DateTime? nullableBirthDate = db.SelectOne(dbo.Person.BirthDate)
    .From(dbo.Person)
    .Where(dbo.Person.BirthDate != DBNull.Value)
    .Execute();
    
DateTime birthDate = nullableBirthDate.Value;
```
But we understand this may be less than ideal.  To account for this situation, dbExpression exposes a ```Coerce``` operation, which flips the data type from nullable to non-nullable (or vice versa).  Using the ```Coerce``` operation, we can simply return the preferred ```DateTime``` instead of a ```DateTime?```:
```c#
DateTime birthDate = db.SelectOne(dbex.Coerce(dbo.Person.BirthDate))
    .From(dbo.Person)
    .Where(dbo.Person.BirthDate != DBNull.Value)
    .Execute();
```



## DBNull

## Runtime Configuration

## Dependency Injection