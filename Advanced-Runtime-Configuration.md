*dbExpression is extensible by design*.  If you don't like the way dbExpression handles certain aspects of operation or you need to provide custom behavior, you can override runtime behavior through configuration.  The topics in this section discuss:
* [Runtime Configuration using Defaults](#runtime-configuration-using-defaults)
* [Providing Factory Replacements](#providing-factory-replacements)
* [Default and Replacement Factory Configuration Options](#default-and-replacement-factory-configuration-options)

## Runtime Configuration using Defaults
While dbExpression can operate "out of the box" using default implementations of factories/services, it *requires* runtime configuration to function. At a minimum, it needs a connection string and the runtime version of Microsoft SQL Server.

dbExpression configuration is performed in the startup of your application (which has slightly different characteristics when running in an environment that uses dependency injection).  Let's discuss dbExpression configuration without the use of dependency injection for now - we'll cover it later in the [Dependency Injection](Dependency-Injection) section.

The most basic startup configuration:
```c#
using HatTrick.DbEx.MsSql.Configuration;
using HatTrick.DbEx.Sql.Configuration;
using Microsoft.Extensions.Configuration;
using SimpleConsole.DataService;

class Program
{
    static void Main(string[] args)
    {
        var config = new ConfigurationBuilder()
            .AddJsonFile("appsettings.json", optional: false, reloadOnChange: false)
            .Build();

        dbExpression.Configure(
            dbex => dbex.AddMsSql2019Database<SimpleConsoleDb>(
                database => database.ConnectionString.Use(config.GetConnectionString("Default"))
            )
        );
    }
}
```
(This example requires references to the Microsoft configuration NuGet packages [Microsoft.Extensions.Configuration](https://www.nuget.org/packages/Microsoft.Extensions.Configuration) and [Microsoft.Extensions.Configuration.Json](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Json))

We've included using statements for the required namespaces:
* ```HatTrick.DbEx.Sql.Configuration``` - namespace containing static ```dbExpression``` class for configuring one or more databases for use with dbExpression.
* ```HatTrick.DbEx.MsSql.Configuration```- namespace containing extension methods for configuring Microsoft SQL Server databases for use with dbExpression (```AddMsSql{version}Database<T>```).
* ```Microsoft.Extensions.Configuration``` - namespace containing services to read configuration files, and the ```ConfigurationBuilder``` class
* ```SimpleConsole.DataService``` - the namespace containing the (scaffolded) database ```SimpleConsoleDb```.

The configuration uses the static ```dbExpression``` class to configure a database for use with Microsoft SQL Server version 2019 (```AddMsSql2019Database```).  The ```SimpleConsoleDb``` database (the type name that is the name of your database or the value provided as an override for the database name) as provided in scaffolded code is configured via the provided delegate (```Action``` delegate named ```database```).  The delegate instructs dbExpression to use the connection string named "Default" from the ```appsettings.json``` file:
```json
{
    "ConnectionStrings": {
        "Default": "Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=SimpleConsoleDb;Integrated Security=true"
    }
}
```

> *Why does it require the version of Microsoft SQL Server?*  By default, dbExpression uses version specific implementations of services.

dbExpression is now ready to assemble and execute SQL statements against the target database.
 
## Providing Factory Replacements
dbExpression uses factories to retrieve the services it needs, where a factory is responsible for providing a service instance to perform a specific operation.

> Customization of default factories is typically far less effort than providing your own implementation.

The following is a list of the factories used by dbExpression:
* **SQL Statement Builder Factory** (```ISqlStatementBuilderFactory```) - creates instances of ```ISqlStatementBuilder```, which creates a SQL statement from a QueryExpression.
* **SQL Statement Assembler Factory** (```ISqlStatementAssemblerFactory```) - creates instances of ```ISqlStatementAssembler```, which are used by an ```ISqlStatementBuilder``` to assemble a query type (SELECT, INSERT, UPDATE, DELETE) a QueryExpression into a SQL statement.
* **Element Appender Factory** (```IExpressionElementAppenderFactory```) - creates instances of ```IExpressionElementAppender```, which are used by an ```ISqlStatementAssembler``` to append elements of a QueryExpression to an ```IAppender```.
* **Appender Factory** (```IAppenderFactory```) - creates instances of ```IAppender```, which are used to write elements of a QueryExpression to a stream.  The default implementation of ```IAppenderFactory``` returns a ```StringBuilder``` backed implementation.
* **Parameter Builder Factory** (```ISqlParameterBuilderFactory```) - creates instances of an ```ISqlParameterBuilder```, which are responsible for creating SQL parameters.
* **SQL Statement Executor Factory** (```ISqlStatementExecutorFactory```) - creates instances of ```ISqlStatementExecutor```, which execute SQL statements against a target database.
* **Mapper Factory** (```IMapperFactory```) - creates instances of an ```IEntityMapper<T>``` or an ```IExpandoObjectMapper```, which map rowset data returned from execution of a SQL statement onto an instance of an entity of type ```T``` or to a ```dynamic``` object.
* **Entity Factory** (```IEntityFactory```) - creates instances of an ```IDbEntity```, which are the entities (POCOs) that rowset data is mapped to by an ```IEntityMapper<T>```.
* **Query Expression Factory** (```IQueryExpressionFactory```) - creates instances of an ```QueryExpression```, which is the "container" behind the fluent builder for QueryExpressions.
* **Value Converter Factory** (```IValueConverterFactory```) - creates instances of an ```IValueConverter```, which convert types as they are emitted to and read from the target database during SQL statement execution.
* **Execution Pipeline Factory** (```IExecutionPipelineFactory```) - creates instances of an ```IExecutionPipeline```, the "workflow" controllers that manage the order of operations once ```Execute()``` is called on a QueryExpression (assembling a SQL statement, executing the SQL statement, and mapping/converting rowset/scalar data).
* **SQL Connection Factory** (```ISqlConnectionFactory```) - creates instances of ```System.Data.IDbConnection```, which are used to create connections to the target database for SQL statement execution.
* **Connection String Factory** (```IConnectionStringFactory```) - provides connection strings as needed to connect to the target database.

To replace a factory implementation, simply provide your implementation while providing runtime configuration.  For example, we'll provide our own implementation of an ```IAppenderFactory```:
```c#
...
public class MemoryStreamAppenderFactory : IAppenderFactory
{
    public IAppender CreateAppender() => new MemoryStreamAppender();
}

public class MemoryStreamAppender : IAppender, IDisposable
{
    private readonly MemoryStream stream = new MemoryStream();
    
    public void Write(string value)
    {
        //implementation of writing to the memory stream
    }
    
    //other methods from IAppender and IDisposable interfaces...
    ... 
}
...
```
To configure this factory:
```c#
...
        dbExpression.Configure(
            dbex => dbex.AddMsSql2019Database<SimpleConsoleDb>(
                database => {
                    database.ConnectionString.Use(config.GetConnectionString("Default"));
                    //configure the runtime to use MemoryStreams for building SQL statements
                    database.SqlStatements.Assembly.StatementAppender.Use<MemoryStreamAppenderFactory>(); // <- dbExpression will use MemoryStreamAppenders to build SQL statements
                }
            )
        );
...
```

## Default and Replacement Factory Configuration Options
While factories can be completely replaced with your own implementations, a few of the default factories can be customized. Typically customization of a default implementation is far less effort than providing your own implementation.  For example, if initialization of an entity *prior* to mapping values from the database is required:  

```c#
...
        dbExpression.Configure(
            dbex => dbex.AddMsSql2019Database<SimpleConsoleDb>(
                database => {
                    database.ConnectionString.Use(config.GetConnectionString("Default"));
                    //configure the runtime to use the default entity factory, but ensure all Person entities have a default credit limit
                    database.Entities.Creation.UseDefaultFactory(
                        configureEntityFactory => configureEntityFactory.OverrideForEntity<Person>(() => new Person { CreditLimit = 1000 })
                    );
                }
            )
        );
...
```
The following options are exposed through runtime configuration to enable replacement of a factory, and/or configuration of a factory:

### ConnectionString
Configure options to use the provided connection string or factory for providing a connection string as needed.
* ```Use(string connectionString)```: use the provided connection string
* ```Use(Func<string> factory)```: use the provided delegate to provide a connection string
* ```Use<T>()```: use the type ```T```, which implements ```IConnectionStringFactory```
* ```Use(IConnectionStringFactory factory)```: use the provided factory

### SqlStatements.Assembly.StatementBuilder
Configure options for creating builders that turn a QueryExpression into a SQL statement for execution. *It is very rare, or very advanced use cases, that you would need to override the default implementations for building SQL statements*.
* ```UseDefaultFactory()```: use the default factory
* ```Use(Func<RuntimeSqlDatabaseConfiguration,QueryExpression,ISqlStatementBuilder> factory)```: use the provided delegate to provide an ```ISqlStatementBuilder```
* ```Use<T>()```: use the type ```T```, which implements ```ISqlStatementBuilderFactory```
* ```Use(ISqlStatementBuilderFactory factory)```: use the provided factory

### SqlStatements.Assembly.StatementAssembler
Configure options for creating an assembler that is responsible for assembling a SQL statement.  Statement assemblers differ from element appenders in that a statement appender is responsible for the entire statement; i.e. the entire SELECT, INSERT, UPDATE, and/or DELETE statements.  **By default, dbExpression uses Microsoft SQL Server version specific statement assemblers**.
* ```UseDefaultFactory()```: use the default factory
* ```Use(Func<RuntimeSqlDatabaseConfiguration,QueryExpression,ISqlStatementBuilder> factory)```: use the provided delegate to provide an ```ISqlStatementBuilder```
* ```Use<T>()```: use the type ```T```, which implements ```ISqlStatementBuilderFactory```
* ```Use(ISqlStatementBuilderFactory factory)```: use the provided factory

### SqlStatements.Assembly.ElementAppenders
Configure options for creating appenders for appending QueryExpression elements to an appender.  Elements are the lowest building block of a QueryExpression.  For example with the QueryExpression  ```db.Select(dbo.Person.Id).From(dbo.Person)```; 'dbo' is a schema element, 'Person' is an entity element, and 'Id' is a field element.  Each of these elements will have an appender responsible for correctly emitting their state to the SQL statement appender.
* ```UseDefaultFactory()```: use the default factory
* ```Use(Func<Type,IExpressionElementAppender> factory)```: use the provided delegate to provide an ```IExpressionElementAppender``` for the provided expression element type
* ```Use<T>()```: use the type ```T```, which implements ```IExpressionElementAppenderFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```IExpressionElementAppenderFactory``` and configure the factory using the provided delegate
* ```Use(IExpressionElementAppenderFactory factory)```: use the provided factory

### SqlStatements.Assembly.StatementAppender
Configure options for creating appenders for appending elements of a QueryExpression to a stream.
* ```UseDefaultFactory()```: use the default factory
* ```Use(Func<IAppender> factory)```: use the provided delegate to provide an ```IAppender```
* ```Use<T>()```: use the type ```T```, which implements ```IAppenderFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```IAppenderFactory``` and configure the factory using the provided delegate
* ```Use(IAppenderFactory factory)```: use the provided factory

### SqlStatements.Assembly.ParameterBuilder
Configure options for creating parameters for literal values for use with SQL commands.
* ```Use(Func<ISqlParameterBuilder> factory)```: use the provided delegate to provide an ```ISqlParameterBuilder```
* ```Use<T>()```: use the type ```T```, which implements ```ISqlParameterBuilderFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```ISqlParameterBuilderFactory``` and configure the factory using the provided delegate
* ```Use(ISqlParameterBuilderFactory factory)```: use the provided factory

### SqlStatements.Assembly.ConfigureOutputSettings
Configure options for the styling of SQL statements.
* ```ConfigureOutputSettings(Action<SqlStatementAssemblerConfiguration> configure)```: use the provided delegate to configure the output settings while appending QueryExpression elements to the appender.
* ```IncludeSchemaName``` - whether to emit the schema name with SQL statements.

<details>
<summary>Example</summary>

A value of ```true``` would emit:
    
```sql
SELECT 
    [dbo].[Person].[Id] 
FROM 
    [dbo].[Person]
```
While a value of ```false``` would emit:

```sql
SELECT 
    [Person].[Id] 
FROM 
    [Person]
```
</details>

* ```PrependCommaOnSelectClause``` - whether to emit commas at the beginning of a line in a SQL statement instead of at the end.

<details>
<summary>Example</summary>

A value of ```true``` would emit:
```sql
SELECT
    [dbo].[Person].[Id]
    ,[dbo].[Person].[FirstName]
    ,[dbo].[Person].[LastName]
FROM
    [dbo].[Person]
```
while a value of ```false``` would emit:
```sql
SELECT
    [dbo].[Person].[Id],
    [dbo].[Person].[FirstName],
    [dbo].[Person].[LastName]
FROM
    [dbo].[Person]
```
</details>

* ```IdentifierDelimiter.Begin``` and  ```IdentifierDelimiter.End``` - the character separators that delimit various elements.

<details>
<summary>Example</summary>

A value of ```[``` for ```Begin``` and ```]``` for ```End``` (the default values for Microsoft SQL Server) would emit:
```sql
SELECT
    [dbo].[Person].[Id]
FROM
    [dbo].[Person]
```
while a value of "'" (single apostrophe) would emit:
```sql
SELECT
    'dbo'.'Person'.'Id',
    'dbo'.'Person'.'FirstName',
    'dbo'.'Person'.'LastName'
FROM
    'dbo'.'Person'
```
</details>

### SqlStatements.Execution.Executor
Configure options for executing SQL statements.
* ```UseDefaultFactory()```: use the default factory
* ```Use(Func<QueryExpression,ISqlStatementExecutor> factory)```: use the provided delegate to provide an ```ISqlStatementExecutor``` for the provided QueryExpression
* ```Use<T>()```: use the type ```T```, which implements ```ISqlStatementExecutorFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```ISqlStatementExecutorFactory``` and configure the factory using the provided delegate
* ```Use(ISqlStatementExecutorFactory factory)```: use the provided factory

### SqlStatements.Execution.Pipeline
Configure options for managing the workflow of assembling and executing SQL statements.  *It is very rare, or very advanced use cases, that you would need to override the default execution pipelines*.  The section on [Query Execution Pipelines](/query-execution-pipelines) details how QueryExpressions are assembled and executed.
* ```UseDefaultFactory()```: use the default factory
* ```Use<T>()```: use the type ```T```, which implements ```IExecutionPipelineFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```IExecutionPipelineFactory``` and configure the factory using the provided delegate
* ```Use(IExecutionPipelineFactory factory)```: use the provided factory

### SqlStatements.Execution.Connection
Configure options for creating connections to the target database to execute SQL statements.
* ```Use(Func<string,IDbConnection> factory)```: use the provided delegate to provide an ```IDbConnection``` for the provided connection string
* ```Use<T>()```: use the type ```T```, which implements ```ISqlConnectionFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```ISqlConnectionFactory``` and configure the factory using the provided delegate
* ```Use(ISqlConnectionFactory factory)```: use the provided factory

### SchemaMetadata
Configure options for providing schema metadata for the execution of SQL statements.  Schema metadata provides column types, whether columns allow null, etc that are used to construct parameters.  *It is very rare that you would not use the metadata provider that was generated as part of scaffolding using the dbExpression CLI tool*.
* ```Use<T>()```: use the type ```T```, which implements ```ISqlDatabaseMetadataProvider```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```ISqlDatabaseMetadataProvider``` and configure the factory using the provided delegate
* ```Use(ISqlDatabaseMetadataProvider provider)```: use the supplied provider

### QueryExpressions
Configure options for providing a QueryExpression for fluently building a SQL statement.
* ```UseDefaultFactory()```: use the default factory
* ```Use<T>()```: use the type ```T```, which implements ```IQueryExpressionFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```IQueryExpressionFactory``` and configure the factory using the provided delegate
* ```Use(IQueryExpressionFactory factory)```: use the provided factory

### Conversions
Configure options for converting primitive values (and strings and byte arrays) as they are sent to and read from the target database.
* ```UseDefaultFactory()```: use the default factory
* ```UseDefaultFactory(Action<T> configureFactory)```: use the default factory and configure the factory using the provided delegate
* ```Use(Func<Type,IValueConverter> factory)```: use the provided delegate to provide an ```IValueConverter``` for the provided type
* ```Use<T>()```: use the type ```T```, which implements ```IValueConverterFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```IValueConverterFactory``` and configure the factory using the provided delegate
* ```Use(IValueConverterFactory factory)```: use the provided factory

### Entities.Creation
Configure options for creating instances of entities (POCOs) prior to mapping rowset data returned from exeuction of a SQL statement.
* ```UseDefaultFactory()```: use the default factory
* ```UseDefaultFactory(Action<T> configureFactory)```: use the default factory and configure the factory using the provided delegate
* ```Use(Func<Type,IDbEntity> factory)```: use the provided delegate to provide an ```IDbEntity``` for the provided type
* ```Use<T>()```: use the type ```T```, which implements ```IEntityFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```IEntityFactory``` and configure the factory using the provided delegate
* ```Use(IEntityFactory factory)```: use the provided factory

### Entities.Mapping
Configure options for mapping field level values from a rowset returned from the target database to an instance of an entity (POCO).
* ```UseDefaultFactory()```: use the default factory
* ```UseDefaultFactory(Action<T> configureFactory)```: use the default factory and configure the factory using the provided delegate
* ```Use(Func<Type,IEntityMapper> factory)```: use the provided delegate to provide an ```IEntityMapper``` for the provided type
* ```Use<T>()```: use the type ```T```, which implements ```IMapperFactory```
* ```Use<T>(Action<T> configureFactory)```: use the type ```T```, which implements ```IMapperFactory``` and configure the factory using the provided delegate
* ```Use(IMapperFactory factory)```: use the provided factory

### Events
Subscribe to events that occur during the assembly and execution of SQL statements.  Events, and their relation to execution pipelines are discussed further in [Query Execution Pipelines](Query-Execution-Pipelines) in greater detail.  All events include asynchronous versions as well, those have been omitted for brevity.
* ```OnBeforeSqlStatementAssembly(Action<BeforeAssemblyPipelineExecutionContext> action)``` - execute the provided delegate *before* a SQL statement is assembled for any SQL operation (SELECT, UPDATE, INSERT, DELETE).
* ```OnBeforeSqlStatementAssembly(Action<BeforeAssemblyPipelineExecutionContext> action, Predicate<BeforeAssemblyPipelineExecutionContext> predicate)``` - execute the provided delegate *before* a SQL statement is assembled for any SQL operation (SELECT, UPDATE, INSERT, DELETE) when the predicate condition evaluates to true.
* ```OnAfterSqlStatementAssembly(Action<AfterAssemblyPipelineExecutionContext> action)``` - execute the provided delegate *after* a SQL statement is assembled for any SQL operation (SELECT, UPDATE, INSERT, DELETE).
* ```OnAfterSqlStatementAssembly(Action<AfterAssemblyPipelineExecutionContext> action, Predicate<AfterAssemblyPipelineExecutionContext> predicate)``` - execute the provided delegate *after* a SQL statement is assembled for any SQL operation (SELECT, UPDATE, INSERT, DELETE) when the predicate condition evaluates to true.
* ```OnBeforeInsertQueryExecution(Action<BeforeInsertPipelineExecutionContext> action)``` - execute the provided delegate *before* a SQL statement is executed for the SQL operation INSERT.
* ```OnBeforeInsertQueryExecution(Action<BeforeInsertPipelineExecutionContext> action, Predicate<BeforeInsertPipelineExecutionContext> predicate)``` - execute the provided delegate *before* a SQL statement is executed for the SQL operation INSERT when the predicate condition evaluates to true.
* ```OnAfterInsertQueryExecution(Action<AfterInsertPipelineExecutionContext> action)``` - execute the provided delegate *after* a SQL statement is executed for the SQL operation INSERT.
* ```OnAfterInsertQueryExecution(Action<AfterInsertPipelineExecutionContext> action, Predicate<AfterInsertPipelineExecutionContext> predicate)``` - execute the provided delegate *after* a SQL statement is executed for the SQL operation INSERT when the predicate condition evaluates to true.
* ```OnBeforeUpdateQueryExecution(Action<BeforeUpdatePipelineExecutionContext> action)``` - execute the provided delegate *before* a SQL statement is executed for the SQL operation UPDATE.
* ```OnBeforeUpdateQueryExecution(Action<BeforeUpdatePipelineExecutionContext> action, Predicate<BeforeUpdatePipelineExecutionContext> predicate)``` - execute the provided delegate *before* a SQL statement is executed for the SQL operation UPDATE when the predicate condition evaluates to true.
* ```OnAfterUpdateQueryExecution(Action<AfterUpdatePipelineExecutionContext> action)``` - execute the provided delegate *after* a SQL statement is executed for the SQL operation UPDATE.
* ```OnAfterUpdateQueryExecution(Action<AfterUpdatePipelineExecutionContext> action, Predicate<AfterUpdatePipelineExecutionContext> predicate)``` - execute the provided delegate *after* a SQL statement is executed for the SQL operation UPDATE when the predicate condition evaluates to true.
* ```OnBeforeDeleteQueryExecution(Action<BeforeDeletePipelineExecutionContext> action)``` - execute the provided delegate *before* a SQL statement is executed for the SQL operation DELETE.
* ```OnBeforeDeleteQueryExecution(Action<BeforeDeletePipelineExecutionContext> action, Predicate<BeforeDeletePipelineExecutionContext> predicate)``` - execute the provided delegate *before* a SQL statement is executed for the SQL operation DELETE when the predicate condition evaluates to true.
* ```OnAfterDeleteQueryExecution(Action<AfterDeletePipelineExecutionContext> action)``` - execute the provided delegate *after* a SQL statement is executed for the SQL operation DELETE.
* ```OnAfterDeleteQueryExecution(Action<AfterDeletePipelineExecutionContext> action, Predicate<AfterDeletePipelineExecutionContext> predicate)``` - execute the provided delegate *after* a SQL statement is executed for the SQL operation DELETE when the predicate condition evaluates to true.
* ```OnBeforeSelectQueryExecution(Action<BeforeSelectPipelineExecutionContext> action)``` - execute the provided delegate *before* a SQL statement is executed for the SQL operation SELECT.
* ```OnBeforeSelectQueryExecution(Action<BeforeSelectPipelineExecutionContext> action, Predicate<BeforeSelectPipelineExecutionContext> predicate)``` - execute the provided delegate *before* a SQL statement is executed for the SQL operation SELECT when the predicate condition evaluates to true.
* ```OnAfterSelectQueryExecution(Action<AfterSelectPipelineExecutionContext> action)``` - execute the provided delegate *after* a SQL statement is executed for the SQL operation SELECT.
* ```OnAfterSelectQueryExecution(Action<AfterSelectPipelineExecutionContext> action, Predicate<AfterSelectPipelineExecutionContext> predicate)``` - execute the provided delegate *after* a SQL statement is executed for the SQL operation SELECT when the predicate condition evaluates to true.
* ```OnBeforeSqlStatementExecution(Action<BeforeExecutionPipelineExecutionContext> action)``` - execute the provided delegate *before* a SQL statement is executed for any SQL operation (SELECT, UPDATE, INSERT, DELETE).
* ```OnBeforeSqlStatementExecution(Action<BeforeExecutionPipelineExecutionContext> action, Predicate<BeforeExecutionPipelineExecutionContext> predicate)``` - execute the provided delegate *before* a SQL statement is executed for any SQL operation (SELECT, UPDATE, INSERT, DELETE) when the predicate condition evaluates to true.
* ```OnAfterSqlStatementExecution(Action<AfterExecutionPipelineExecutionContext> action)``` - execute the provided delegate *after* a SQL statement is executed for any SQL operation (SELECT, UPDATE, INSERT, DELETE).
* ```OnAfterSqlStatementExecution(Action<AfterExecutionPipelineExecutionContext> action, Predicate<AfterExecutionPipelineExecutionContext> predicate)``` - execute the provided delegate *after* a SQL statement is executed for any SQL operation (SELECT, UPDATE, INSERT, DELETE) when the predicate condition evaluates to true.

> You can subscribe to multiple event types, and even the same event multiple times.

When subscribing to events, you can provide a sync version, async version of your delegate, or both.  dbExpression will manage making a sync version of an async delegate, or an async version of a sync delegate for you.  When a QueryExpression is executed using ```Execute``` or ```ExecuteAsync```, all subscribed events will receive the event.  So, you can subscribe to an event by providing an async delegate and QueryExpressions (matching event type and any supplied predicate) executed using the ```Execute``` method will receive the published event.  When subscribing to events, use whichever type (sync or async) makes sense in the context of the delegate.

> When subscribing to events, use whichever type (sync or async) makes sense in the context of the delegate.

To subscribe to a specific event during execution of a QueryExpression, you must provide a delegate to execute.  Each delegate receives a context object specific to the published event.  This context allows you to change properties of the QueryExpression, or perform any other activities.  Subscribe to events where dbExpression is initially configured; i.e. ```Program.cs``` or ```Startup.cs```.

The following example subscribes to the ```OnBeforeSqlStatmentExecution``` event (twice):
```c#
dbex.AddMsSql2019Database<NorthwindDatabase>(
        (serviceProvider, database) =>
        {
            database.ConnectionString.Use(Configuration.GetConnectionString("Default"));

            //log a message when a SELECT operation is executed
            database.Events.OnBeforeSqlStatementExecution(
                context => logger.LogDebug("{Name} is selecting {Entity} records.", HttpContext.User.Name, context.EntityType), 
                context => context.Expression is SelectQueryExpression //<- execute only when the expression is SELECT
            );
            
            //log a message when a SELECT operation is executed when dbo.Person is in the FROM clause
            database.Events.OnBeforeSqlStatementExecution(
                context => logger.LogDebug("dbExpression is selecting {nameof(Person)} records."),
                context => context.Expression is SelectQueryExpression select && select.BaseEntity is PersonEntity //<- execute only when the expression is SELECT and the FROM is dbo.Person
            );
        });
    }
```
