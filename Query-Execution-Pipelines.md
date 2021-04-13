When QueryExpressions are executed using one of the execute methods (```Execute``` or ```ExecuteAsync```), an execution pipeline is created that manages:
* Assembly - translating the QueryExpression created in code to a SQL statement to execute against the target database.
* Execution - acquiring a SQL connection, creating a SQL command, populating parameters, and executing the SQL statement against the target database.
* Conversion/Mapping - managing the returned data/rowsets and mapping to entities, scalar values, or dynamic objects.
* Event publishing - publishing events that are subscribed to (via configuration)l

> Certain aspects of query execution are global in nature, while others are specific to the executed QueryExpression.

## Execute and ExecuteAsync methods
The ```Execute``` and ```ExecuteAsync``` methods have several overloads, which enable custom behavior at the QueryExpression execution level.  These overloads include:

* ```commandTimeout``` - an integer value that represents the number of seconds a query operation can take before the query operation will timeout if it is not yet complete.
* ```connection``` - a SQL connection to use for query execution.  Using this parameter with a valid connection is the foundation of transaction support ([see Connections and Transactions](Connections-and-Transactions)).

The ```ExecuteAsync``` method also supports Task based usage and honors a ```CancellationToken``` if provided.  The remaining discussion and examples in this section omit discussion of these for brevity.

## Events
When a QueryExpression is executed by an execution pipeline, the execution pipeline raises events that enable the application of cross-cutting concerns across all queries.  An example use case would be setting an audit field value to a value from the current logged on user, or to log certain activities.  While all QueryExpressions are executed using ```Execute``` or ```ExecuteAsync```, the actual constructed execution pipeline is different based on whether the query is a SELECT, INSERT, UPDATE, or DELETE operation.  Each of these distinct execution pipelines raise different event types.  However, all execution pipelines raise the following events:
* ```OnBeforeSqlStatementAssembly``` - This event is fired *prior* to constructing a SQL statement from the QueryExpression.  The QueryExpression can be modified at this point.
* ```OnAfterSqlStatementAssembly``` - This event is fired *after* constructing a SQL statement from the QueryExpression.  At this stage, a SQL statement and all parameters have been constructed.
* ```OnBeforeSqlStatementExecution``` - This event is fired *just before* a SQL command is executed against the target database.
* ```OnAfterSqlStatementExecution``` - This event is fired *just after* a SQL command is executed against the target database.  At this stage, any output parameters are available.

### SELECT Query Execution Pipeline
For SELECT operations (including QueryExpressions with a Query Type of ```SelectOne``` or ```SelectMany```), the following pipeline is executed:

![Select Query Expression Pipeline](img/select-execution-pipeline.png)

When executing SELECT operations, the following additional events can be subscribed to:
* ```OnBeforeSelectQueryExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterSelectQueryExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.

In addition to ```commandTimeout``` and ```connection``` values that can be provided to the ```Execute``` and ```ExecuteAsync``` methods, execution of SELECT operations additionally support custom mapping via delegates:

* ```Func<ISqlFieldReader,TEntity>``` - when supplied, the delegate is responsible for mapping rowset values to and returning an entity.
```c#
var person = db.SelectOne(
        dbo.Person.Id,
        dbo.Person.FirstName
    )
    .From(dbo.Person)
    .Where(dbo.Person.Id == 3)
    .Execute(reader => new Person 
        { 
            Id = reader.ReadField().GetValue<long>(), 
            FirstName = reader.ReadField().GetValue<string>()
        });
                    
Console.WriteLine($"[{person.Id}]: Last Name: {person.LastName}, First Name: {person.FirstName}");
// [3]: Last Name: , First Name: Joe

```

* ```Action<ISqlFieldReader>``` - when supplied, the delegate is responsible for mapping rowset values and the execution will not return a value(s).
```c#
var person = new Person { Id = 3, LastName = "Smith" };
db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.Id == person.Id)
    .Execute(reader =>
        { 
            //the reader has all columns from [dbo].[Person], but only mapping [Id] and [FirstName]
            person.Id = reader.ReadField().GetValue<long>(), 
            person.FirstName = reader.ReadField().GetValue<string>()
        });
                    
Console.WriteLine($"[{person.Id}]: Last Name: {person.LastName}, First Name: {person.FirstName}");
// [3]: Last Name: Smith, First Name: Joe

```

* ```Func<ISqlFieldReader,T>``` - when supplied, the delegate will manage mapping a scalar value to a value that will be returned from execution.
```c#
var person = new Person { Id = 3, LastName = "Smith" };
var name = db.SelectOne(
        dbo.Person.FirstName,
        dbo.Person.LastName
    )
    .From(dbo.Person)
    .Where(dbo.Person.Id == person.Id)
    .Execute(reader => 
    {
        var firstName = reader.ReadField().GetValue<string>();
        firstName = firstName == "Joe" ? "Joseph" : firstName;
        return new { FirstName = firstName, LastName = reader.ReadField().GetValue<string>() };
    });
                
Console.WriteLine($"[{person.Id}]: Last Name: {name.LastName}, First Name: {name.FirstName}");
// [3]: Last Name: Smith, First Name: Joseph

```

* ```Action<object>``` - when supplied, the delegate will manage mapping the returned scalar value and execution will not return a value(s).
```c#
var person = new Person { Id = 3, LastName = "Smith" };
db.SelectOne(dbo.Person.FirstName)
    .From(dbo.Person)
    .Where(dbo.Person.Id == person.Id)
    .Execute(value => person.FirstName = value == "Joe" ? "Joseph" : value);
                
Console.WriteLine($"[{person.Id}]: Last Name: {person.LastName}, First Name: {person.FirstName}");
// [3]: Last Name: Smith, First Name: Joseph

```

### INSERT Query Execution Pipeline
For INSERT operations, the following pipeline is executed:

![Insert Query Expression Pipeline](img/insert-execution-pipeline.png)

When executing INSERT operations, the following additional events can be subscribed to:
* ```OnBeforeInsertQueryExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterInsertQueryExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.

### UPDATE Query Execution Pipeline
For UPDATE operations, the following pipeline is executed:

![Update Query Expression Pipeline](img/update-execution-pipeline.png)

When executing UPDATE operations, the following additional events can be subscribed to:
* ```OnBeforeUpdateQueryExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterUpdateQueryExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.

### DELETE Query Execution Pipeline
For DELETE operations, the following pipeline is executed:

![Delete Query Expression Pipeline](img/delete-execution-pipeline.png)

When executing DELETE operations, the following additional events can be subscribed to:
* ```OnBeforeDeleteQueryExecution``` - This event is fired *just before* the ```OnBeforeSqlStatementExecution``` event.
* ```OnAfterDeleteQueryExecution``` - This event is fired *just after* the ```OnAfterSqlStatementExecution``` event.