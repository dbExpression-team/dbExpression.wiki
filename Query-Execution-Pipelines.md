When QueryExpressions are executed using one of the execute methods (```Execute``` or ```ExecuteAsync```), an execution pipeline is created that manages the assembly, execution, and conversion/mapping of data to and from the database.  This section covers how a QueryExpression is assembled and executed against the target database:
* [Execute and ExecuteAsync](#execute-and-executeasync)
* [Execution Pipeline Events](#execution-pipeline-events)
* [SELECT Execution Pipeline](#select-execution-pipeline)
* [INSERT Execution Pipeline](#insert-execution-pipeline)
* [UPDATE Execution Pipeline](#update-execution-pipeline)
* [DELETE Execution Pipeline](#delete-execution-pipeline)
* [Stored Procedure Execution Pipeline](#stored-procedure-execution-pipeline)

> Some aspects of query execution are global in nature, while others are specific to the executed QueryExpression.

## Execute and ExecuteAsync
The ```Execute``` and ```ExecuteAsync``` methods have several overloads with varying method parameters, which enable custom behavior at the QueryExpression execution level.  Parameters include:

* ```commandTimeout``` - an integer value that represents the number of seconds a query operation can take before the query operation will timeout if it is not yet complete.
* ```connection``` - a SQL connection to use for query execution.  Using this parameter with a valid connection is the foundation of transaction support ([see Connections and Transactions](Connections-and-Transactions)).

*The ```ExecuteAsync``` method also supports Task based usage and honors a ```CancellationToken``` if provided.  The remaining discussion and examples in this section omit discussion of these for brevity*.

## Execution Pipeline Events
When a QueryExpression is executed by an execution pipeline, the execution pipeline raises events that enable the application of cross-cutting concerns across all queries.  Example use cases: setting an audit field value to a value from the current logged on user, logging activities, ensuring multi-tenancy aspects of a query.  While all QueryExpressions are executed using ```Execute``` or ```ExecuteAsync```, the actual constructed execution pipeline is different based on whether the query is a SELECT, INSERT, UPDATE, or DELETE operation.  Each of these distinct execution pipelines raise different event types.  However, all execution pipelines raise the following events:
* ```OnBeforeSqlStatementAssembly``` - This event is fired *prior* to constructing a SQL statement from the QueryExpression.  The QueryExpression can be modified at this point.
* ```OnAfterSqlStatementAssembly``` - This event is fired *after* constructing a SQL statement from the QueryExpression.  At this stage, a SQL statement and all parameters have been constructed.
* ```OnBeforeSqlStatementExecution``` - This event is fired *just before* a SQL command is executed against the target database.
* ```OnAfterSqlStatementExecution``` - This event is fired *just after* a SQL command is executed against the target database.  At this stage, any output parameters are available.

Subscribing to events is discussed in more detail in the [Advanced Runtime Configuration](Advanced-Runtime-Configuration#events) section.

### SELECT Execution Pipeline
For SELECT operations (including QueryExpressions with a Query Type of ```SelectOne``` or ```SelectMany```), the following pipeline is executed:

![Select Query Expression Pipeline](img/select-execution-pipeline.png)

When executing SELECT operations, the following additional events can be subscribed to:
* ```OnBeforeSelectQueryExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterSelectQueryExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.

In addition to ```commandTimeout``` and ```connection``` values that can be provided to the ```Execute``` and ```ExecuteAsync``` methods, execution of SELECT operations additionally support custom mapping via delegates:

* ```Func<ISqlFieldReader,TEntity>``` - when supplied, the delegate is responsible for mapping rowset values to and returning an entity.
```c#
Person? person = db.SelectOne(
        dbo.Person.Id,
        dbo.Person.FirstName
    )
    .From(dbo.Person)
    .Where(dbo.Person.Id == 3)
    .Execute(row => new Person 
        { 
            Id = row.ReadField()!.GetValue<long>(), 
            FirstName = row.ReadField()!.GetValue<string>()
        });
                    
Console.WriteLine($"[{person.Id}]: Last Name: {person.LastName}, First Name: {person.FirstName}");
// [3]: Last Name: , First Name: Joe

```

* ```Action<ISqlFieldReader>``` - when supplied, the delegate is responsible for mapping rowset values and the execution will not return a value(s).
```c#
Person person = new Person { Id = 3, LastName = "Smith" };
db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.Id == person.Id)
    .Execute(row =>
        { 
            //the row has all columns from [dbo].[Person], but only mapping [Id] and [FirstName]
            person.Id = row.ReadField()!.GetValue<long>(), 
            person.FirstName = row.ReadField()!.GetValue<string>()
        });
                    
Console.WriteLine($"[{person.Id}]: Last Name: {person.LastName}, First Name: {person.FirstName}");
// [3]: Last Name: Smith, First Name: Joe

```

* ```Func<ISqlFieldReader,T>``` - when supplied, the delegate will manage mapping a scalar value to a value that will be returned from execution.
```c#
Person person = new Person { Id = 3, LastName = "Smith" };
dynamic? name = db.SelectOne(
        dbo.Person.FirstName,
        dbo.Person.LastName
    )
    .From(dbo.Person)
    .Where(dbo.Person.Id == person.Id)
    .Execute(row =>
    {
        var firstName = row.ReadField()!.GetValue<string>();
        firstName = firstName == "Joe" ? "Joseph" : firstName;
        return new { FirstName = firstName, LastName = row.ReadField()!.GetValue<string>() };
    });
                
Console.WriteLine($"[{person.Id}]: Last Name: {name.LastName}, First Name: {name.FirstName}");
// [3]: Last Name: Smith, First Name: Joseph

```

* ```Action<object>``` - when supplied, the delegate will manage mapping the returned scalar value and execution will not return a value(s).
```c#
Person person = new Person { Id = 3, LastName = "Smith" };
db.SelectOne(dbo.Person.FirstName)
    .From(dbo.Person)
    .Where(dbo.Person.Id == person.Id)
    .Execute(value => person.FirstName = value == "Joe" ? "Joseph" : value);
                
Console.WriteLine($"[{person.Id}]: Last Name: {person.LastName}, First Name: {person.FirstName}");
// [3]: Last Name: Smith, First Name: Joseph

```

### INSERT Execution Pipeline
For INSERT operations, the following pipeline is executed:

![Insert Query Expression Pipeline](img/insert-execution-pipeline.png)

When executing INSERT operations, the following additional events can be subscribed to:
* ```OnBeforeInsertSqlStatementAssembly``` - This event is fired *just after* the ```OnBeforeSqlStatementAssembly``` event.
* ```OnBeforeInsertQueryExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterInsertQueryExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.

### UPDATE Execution Pipeline
For UPDATE operations, the following pipeline is executed:

![Update Query Expression Pipeline](img/update-execution-pipeline.png)

When executing UPDATE operations, the following additional events can be subscribed to:
* ```OnBeforeUpdateSqlStatementAssembly``` - This event is fired *just after* the ```OnBeforeSqlStatementAssembly``` event.
* ```OnBeforeUpdateQueryExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterUpdateQueryExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.

### DELETE Execution Pipeline
For DELETE operations, the following pipeline is executed:

![Delete Query Expression Pipeline](img/delete-execution-pipeline.png)

When executing DELETE operations, the following additional events can be subscribed to:
* ```OnBeforeDeleteQueryExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterDeleteQueryExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.

### Stored Procedure Execution Pipeline
For execution of stored procedures, the following pipeline is executed:

![Stored Procedure Expression Pipeline](img/stored-procedure-execution-pipeline.png)

When executing stored procedures, the following additional events can be subscribed to:
* ```OnBeforeStoredProcedureExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterStoredProcedureExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.