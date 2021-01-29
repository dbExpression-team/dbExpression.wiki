## Installation
 1) install the dbex nuget package (todo: link)
    ```Install-Package HatTrick.DbEx.MsSql``
 2) install the dotnet cli tool (todo: link)
    ```dotnet tool install --global dotnet-hattrick.dbex```

## Sync vs Async Execution
All dbExpression execution methods are exposed in synchronous and asynchronous variations.  To avoiding duplication, all the examples in this wiki will be presented with the synchronous api option.  Switching any example from sync to async is as simple as changing the ending *.Execute()* to *.ExecuteAsync()*.

#### Synchronous
```c#
var p = db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.Id == 1)
    .Execute();
```

#### Asynchronous
```c#
var p = await db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.Id == 1)
    .ExecuteAsync();
```