*dbExpression is extensible by design*.  If you don't like the way dbExpression handles certain aspects of operation or you need to provide custom behavior, you can override runtime behavior through configuration.  The topics in this section discuss:
* [Runtime Configuration using Defaults](#runtime-configuration-using-defaults)
* [Providing Factory/Service Replacements](#providing-factory-replacements)
* [Default and Replacement Factory/Service Configuration Options](#default-and-replacement-factory-configuration-options)

## Runtime Configuration using Defaults
While dbExpression can operate "out of the box" using default implementations of factories/services, it still *requires* runtime configuration to function. At a minimum, it needs a connection string and the runtime version of Microsoft SQL Server.

dbExpression configuration is performed in the startup of your application (which has slightly different characteristics when running in an environment that uses dependency injection).  Let's discuss dbExpression configuration without the use of dependency injection for now - we'll cover it later in the [Dependency Injection](Dependency-Injection) section.

The most basic startup configuration:
```c#
using HatTrick.DbEx.MsSql.Configuration;
using HatTrick.DbEx.Sql;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using SimpleConsole.DataService;

#nullable enable

var config = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: false, reloadOnChange: false)
    .Build();

var services = new ServiceCollection();
dbExpression.Configure(
    dbex => dbex.AddMsSql2019Database<SimpleConsoleDb>(
        database => database.ConnectionString.Use(config.GetConnectionString("Default"))
    )
);
var provider = services.BuildServiceProvider();
provider.UseStaticRuntimeFor<SimpleConsoleDb>();
```
This example requires references to the Microsoft NuGet packages [Microsoft.Extensions.Configuration](https://www.nuget.org/packages/Microsoft.Extensions.Configuration), [Microsoft.Extensions.Configuration.Json](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Json) and [Microsoft.Extensions.DependencyInjection](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection).

We've included using statements for the required namespaces:
* ```HatTrick.DbEx.Sql``` [Optional] - dbExpression extension method that enables you to opt-in to using ```dbExpression``` statically (```UseStaticRuntimeFor<T>```).
* ```HatTrick.DbEx.MsSql.Configuration``` - namespace containing extension methods for configuring Microsoft SQL Server databases for use with dbExpression (```AddMsSql{version}Database<T>```).
* ```SimpleConsole.DataService``` - the namespace containing the (scaffolded) database ```SimpleConsoleDb```.

The configuration uses the static ```dbExpression``` class to configure a database for use with Microsoft SQL Server version 2019 (```AddMsSql2019Database```).  The ```SimpleConsoleDb``` database (the type name that is the name of your database or the value provided as an override for the database name) as provided in scaffolded code is configured via the provided delegate (```Action``` delegate named ```database```).  The delegate instructs dbExpression to use the connection string named "Default" from the ```appsettings.json``` file:
```json
{
    "ConnectionStrings": {
        "Default": "Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=SimpleConsoleDb;Integrated Security=true"
    }
}
```

*Why does it require the version of Microsoft SQL Server?*  By default, dbExpression uses version specific implementations of services that allow it to work with old and new versions of Microsoft SQL Server.

> By default, dbExpression uses Microsoft SQL Server version specific services to work with old and new versions of Microsoft SQL Server.

dbExpression is now ready to assemble and execute SQL statements against the target database.
 
## Providing Factory Replacements
dbExpression uses factories to retrieve the services it needs, where a factory is responsible for providing a service instance to perform a specific operation.

> Customization of default factories is typically far less effort than providing your own implementation.

The following is a list of the factories used by dbExpression:
* **SQL Statement Builder Factory** (```ISqlStatementBuilderFactory```) - creates instances of ```ISqlStatementBuilder```, which creates a SQL statement from a QueryExpression.
* **Element Appender Factory** (```IExpressionElementAppenderFactory```) - creates instances of ```IExpressionElementAppender```, which are used by an ```ISqlStatementBuilder``` to append elements of a QueryExpression to an ```IAppender```.
* **Mapper Factory** (```IMapperFactory```) - creates instances of an ```IEntityMapper<T>``` or an ```IExpandoObjectMapper```, which map rowset data returned from execution of a SQL statement to an instance of an entity of type ```T``` or to a ```dynamic``` object.
* **Entity Factory** (```IEntityFactory```) - creates instances of an ```IDbEntity```, which are the entities (POCOs) that rowset data is mapped to by an ```IEntityMapper<T>```.
* **Query Expression Factory** (```IQueryExpressionFactory```) - creates instances of an ```QueryExpression```, which is the "container" behind the fluent builder for QueryExpressions.
* **Value Converter Factory** (```IValueConverterFactory```) - creates instances of an ```IValueConverter```, which convert types as they are emitted to and read from the target database during SQL statement execution.
* **Execution Pipeline Factory** (```IExecutionPipelineFactory```) - creates instances of an ```IExecutionPipeline```, the "workflow" controllers that manage the order of operations once ```Execute()``` is called on a QueryExpression (assembling a SQL statement, executing the SQL statement, and mapping/converting rowset/scalar data).
* **SQL Connection Factory** (```ISqlConnectionFactory```) - creates instances of ```System.Data.IDbConnection```, which are used to create connections to the target database for SQL statement execution.
* **Connection String Factory** (```IConnectionStringFactory```) - provides connection strings as needed to connect to the target database.

Other services that aren't provided via a factory, but are resolved from the service provider as needed:
* **Appender** (```IAppender```) - used to write elements of a QueryExpression.  The default implementation of ```IAppender``` returns a ```StringBuilder``` backed implementation.
* **Parameter Builder** (```ISqlParameterBuilder```) - responsible for creating platform-specific SQL parameters.
* **SQL Statement Executor** (```ISqlStatementExecutor```) - executes SQL statements against a target database.

To replace a factory implementation, simply provide your implementation while providing runtime configuration.  For example, we'll provide our own implementation of an ```IAppender```:
```c#
...
public class MemoryStreamAppender : IAppender
{
    private readonly MemoryStream stream = new MemoryStream();
    
    public void Write(string value)
    {
        //implementation of writing to the memory stream
    }
    
    //other methods from IAppender interface...
    ... 
}
...
```
To configure this factory:
```c#
...
        services.AddDbExpression(
            dbex => dbex.AddMsSql2019Database<SimpleConsoleDb>(
                database => {
                    ...
                    database.SqlStatements.Assembly.StatementAppender.Use<MemoryStreamAppender>(); // <- dbExpression will use MemoryStreamAppenders to build SQL statements
                    ...
                }
            )
        );
...
```

## Default and Replacement Factory Configuration Options
The following section details the factories/services that dbExpression uses and the options to replace and/or configure these services.  These fall generally into the following categories:
* [Sql Statement Assembly](#Assembly)
* [Sql Statement Execution](#Execution)
* [Execution Events](#Events)

While factories can be completely replaced with your own implementations, a few of the default factories can be customized. Typically customization of a default implementation is far less effort than providing your own implementation.  For example, if initialization of an entity *prior* to mapping values from the database is required:  

```c#
...
        services.AddDbExpression(
            dbex => dbex.AddMsSql2019Database<SimpleConsoleDb>(
                database => {
                    ...
                    database.Entities.Creation.ForEntityTypes(
                        configureEntityFactory => configureEntityFactory.ForEntityType<Person>(() => new Person { CreditLimit = 1000 })
                    );
                    ...
                }
            )
        );
...
```

Most configuration options provide access to the service provider.  The example above could be re-written as follows:
```c#
...
        services.AddTransient<Person>(() => new Person { CreditLimit = 1000 });
        services.AddDbExpression(
            dbex => dbex.AddMsSql2019Database<SimpleConsoleDb>(
                database => {
                    ...
                    database.Entities.Creation.ForEntityTypes(
                        configureEntityFactory => configureEntityFactory.ForEntityType<Person>(sp => sp.GetRequiredService<Person>())
                    );
                    ...
                }
            )
        );
...
```
Although it is effectively the same thing as (the default entity factory tries to resolve entities from the service provider):
```c#
...
        services.AddTransient<Person>(() => new Person { CreditLimit = 1000 });
        services.AddDbExpression(
            dbex => dbex.AddMsSql2019Database<SimpleConsoleDb>(
                database => {
                    ...
                }
            )
        );
...
```

The following options are exposed through runtime configuration to enable replacement of a factory, and/or configuration of a factory:

### Assembly
#### QueryExpressions
Configure options for providing a QueryExpression for fluently building a SQL statement.
* ```ForQueryType<T>().Use<TQuery>()```: use the type ```TQuery```, for the query type ```T``` (SELECT, INSERT, UPDATE, DELETE, and Stored Procedure)
* ```ForQueryType.Use<T>(Func<TQuery> factory)```: use the provided delegate to provide an instance of an ```TQuery```, for the query type ```T``` (SELECT, INSERT, UPDATE, DELETE, and Stored Procedure)
* ```ForQueryType.Use<T>(Func<IServiceProvider,TQuery> factory)```: use the service provider to resolve an instance of an ```TQuery```, for the query type ```T``` (SELECT, INSERT, UPDATE, DELETE, and Stored Procedure)
#### SqlStatements.Assembly.StatementBuilder
Configure options for creating builders that turn a QueryExpression into a SQL statement for execution. *It is very rare, or very advanced use cases, that you would need to override the default implementations for building SQL statements*.
* ```Use<T>()```: use the type ```T```, which implements ```ISqlStatementBuilder```
* ```Use(Func<ISqlStatementBuilder> factory)```: use the provided delegate to resolve a statement builder
* ```Use(Func<IServiceProvider,ISqlStatementBuilder> factory)```: use the provided delegate to resolve a statement builder (that may use the service provider)

#### SqlStatements.Assembly.ElementAppenders
Configure options for creating appenders for appending QueryExpression elements to an appender.  Elements are the lowest building block of a QueryExpression.  For example with the QueryExpression  ```db.Select(dbo.Person.Id).From(dbo.Person)```; 'dbo' is a schema element, 'Person' is an entity element, and 'Id' is a field element.  Each of these elements will have an appender responsible for correctly emitting their state to the SQL statement appender.
* ```Use(Func<Type,IExpressionElementAppender> factory)```: use the provided delegate to provide an ```IExpressionElementAppender``` for the provided expression element type
* ```Use(Func<IServiceProvider,Type,IExpressionElementAppender> factory)```: use the provided delegate to provide an ```IExpressionElementAppender``` for the provided expression element type (that may use the service provider)
* ```Use<T>()```: use the type ```T```, which implements ```IExpressionElementAppenderFactory````
* ```Use(IExpressionElementAppenderFactory factory)```: use the provided factory
* ```Use(Func<IServiceProvider,IExpressionElementAppenderFactory> factory)```: use the service provider to resolve an ```IExpressionElementAppenderFactory```
* ```Use(Func<IServiceProvider,IExpressionElementAppenderFactory> factory, Action<IExpressionElementAppenderFactoryContinuationConfigurationBuilder<TDatabase>> configureElementTypes)```: use the service provider to resolve an ```IExpressionElementAppenderFactory``` and configure element appenders for specific element types (NOTE: the factory must support the configuration of specific element appenders - the default factory does)
* ```ForElementTypes(Action<IExpressionElementAppenderFactoryContinuationConfigurationBuilder<TDatabase>> configureElementTypes)```: using the default factory, configure element appenders for specific element types

#### SqlStatements.Assembly.StatementAppender
Configure options for creating appenders for appending elements of a QueryExpression to a stream.
* ```Use<T>()```: use the type ```T```, which implements ```IAppender```
* ```Use(Func<IAppender> factory)```: use the provided delegate to provide an instance of an ```IAppender```
* ```Use(Func<IServiceProvider,IAppender> factory)```: use the service provider to resolve an instance of an ```IAppender```

#### SqlStatements.Assembly.ParameterBuilder
Configure options for creating parameters for literal values for use with SQL commands.
* ```Use<T>()```: use the type ```T```, which implements ```ISqlParameterBuilder```
* ```Use(Func<ISqlParameterBuilder> factory)```: use the provided delegate to provide an instance of an ```ISqlParameterBuilder```
* ```Use(Func<IServiceProvider,ISqlParameterBuilder> factory)```: use the service provider to resolve an instance of an ```ISqlParameterBuilder```

#### SqlStatements.Assembly.ConfigureOutputSettings
Configure options for the styling of SQL statements.
* ```ConfigureOutputSettings(Action<SqlStatementAssemblyOptions> configure)```: use the provided delegate to configure the output settings while appending QueryExpression elements to the appender.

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

### Execution
#### SqlStatements.Execution.Executor
Configure options for executing SQL statements.
* ```Use<T>()```: use the type ```T```, which implements ```ISqlStatementExecutor```
* ```Use(Func<ISqlStatementExecutor> factory)```: use the provided delegate to provide an instance of an ```ISqlStatementExecutor```
* ```Use(Func<IServiceProvider,ISqlStatementExecutor> factory)```: use the service provider to resolve an instance of an ```ISqlStatementExecutor```

#### SqlStatements.Execution.Pipeline
Configure options for managing the workflow of assembling and executing SQL statements.  *It is very rare, or very advanced use cases, that you would need to override the default execution pipelines*.  The section on [Query Execution Pipelines](Query-Execution-Pipelines) details how QueryExpressions are assembled and executed.
* ```ForPipelineType.Use<T>()```: use the type ```T```, which implements ```IQueryExecutionPipeline```
* ```ForPipelineType.Use<T>(Func<T> factory)```: use the provided delegate to provide an instance of an ```T```, which is a ```IQueryExecutionPipeline``` for a specific query type (SELECT, INSERT, UPDATE, DELETE, and Stored Procedure)
* ```ForPipelineType.Use<T>(Func<IServiceProvider,T> factory)```: use the service provider to resolve an instance of an ```T```, which is a ```IQueryExecutionPipeline``` for a specific query type (SELECT, INSERT, UPDATE, DELETE, and Stored Procedure)

#### ConnectionString
Configure options to use the provided connection string or factory for providing a connection string as needed.
* ```Use(string connectionString)```: use the provided connection string
* ```Use(Func<string> factory)```: use the provided delegate to provide a connection string
* ```Use(Func<IServiceProvider, string> factory)```: use the provided delegate to provide a connection string (that may use the service provider)
* ```Use<T>()```: use the type ```T```, which implements ```IConnectionStringFactory```
* ```Use(IConnectionStringFactory factory)```: use the provided factory
* ```Use(Func<IServiceProvider,IConnectionStringFactory> factory)```: use the provided delegate to provide a connection string factory (that may use the service provider)

#### SqlStatements.Execution.Connection
Configure options for creating connections to the target database to execute SQL statements.
* ```Use<T>()```: use the type ```T```, which implements ```IDbConnectionFactory```
* ```Use(IDbConnectionFactory factory)```: use the provided factory to provide an ```IDbConnection```
* ```Use(Func<IServiceProvider,IDbConnectionFactory> factory)```: use the service provider to resolve an instance of a ```IDbConnectionFactory``` used to create an ```IDbConnection```
* ```Use(Func<IDbConnection> factory)```: use the provided delegate to provide an ```IDbConnection```
* ```Use(Func<IServiceProvider,IDbConnection> factory)```: use the service provider to resolve an instance of ```IDbConnection```

#### Conversions
Configure options for converting primitive values (and strings and byte arrays), enums, and reference types as they are sent to and read from the target database.
* ```Use(Func<Type,IValueConverter> factory)```: use the provided delegate to provide an ```IValueConverter```
* ```Use(Func<IServiceProvider,Type,IValueConverter> factory)```: use the service provider to resolve an ```IValueConverter``` for the provided data type
* ```Use<T>()```: use the type ```T```, which implements ```IValueConverterFactory````
* ```Use(IValueConverterFactory factory)```: use the provided factory
* ```Use(Func<IValueConverterFactory> factory)```: use the provided delegate to resolve an ```IValueConverterFactory```
* ```Use(Func<IServiceProvider,IValueConverterFactory> factory)```: use the service provider to resolve an ```IValueConverterFactory```
* ```Use(Func<IServiceProvider,IValueConverterFactory> factory, Action<IValueConverterFactoryContinuationConfigurationBuilder<TDatabase>> configureElementTypes)```: use the service provider to resolve an ```IValueConverterFactory``` and configure converters for specific data types (NOTE: the factory must support the configuration of specific value converters - the default factory does)
* ```Use(Func<IServiceProvider,Type,IValueConverter> factory, Action<IValueConverterFactoryContinuationConfigurationBuilder<TDatabase>> configureElementTypes)```: use the service provider to resolve an ```IValueConverter``` for the provided data type ```T``` and configure value converters for specific data types (NOTE: the factory must support the configuration of specific value converters - the default factory does)
* ```ForTypes(Action<IValueConverterFactoryContinuationConfigurationBuilder<TDatabase>> configureTypes)```: using the default factory, configure value converters for specific data types

#### Entities.Creation
Configure options for creating instances of entities (POCOs) prior to mapping rowset data returned from execution of a SQL statement.
* ```Use(Func<Type,IDbEntity> factory)```: use the service provider to resolve an ```IDbEntity``` for the provided data type
* ```Use(Func<IServiceProvider,Type,IDbEntity> factory)```: use the service provider to resolve an ```IDbEntity``` for the provided data type
* ```Use<T>()```: use the type ```T```, which implements ```IEntityFactory````
* ```Use(IEntityFactory factory)```: use the provided factory
* ```Use(Func<IServiceProvider,IEntityFactory> factory)```: use the service provider to resolve an ```IEntityFactory```
* ```Use(Func<IServiceProvider,IEntityFactory> factory, Action<IEntityFactoryContinuationConfigurationBuilder<TDatabase>> configureEntityTypes)```: use the service provider to resolve an ```IEntityFactory``` and configure factories for specific entity types (NOTE: the factory must support the configuration of specific entity factories - the default factory does)
* ```Use(Func<IServiceProvider,Type,IDbEntity> factory, Action<IEntityFactoryContinuationConfigurationBuilder<TDatabase>> configureEntityTypes)```: use the service provider to resolve an ```IDbEntity``` for the provided entity type ```T``` and configure factories for specific entity types (NOTE: the factory must support the configuration of specific entity factories - the default factory does)
* ```ForEntityTypes(Action<IEntityFactoryContinuationConfigurationBuilder<TDatabase>> configureEntityTypes)```: using the default factory, configure factories for specific entity types

#### Entities.Mapping
Configure options for mapping field level values from a rowset returned from the target database to an instance of an entity (POCO).
* ```Use(Func<Type,IEntityMapper> factory)```: use the service provider to resolve an ```IEntityMapper``` for the provided entity type
* ```Use(Func<IServiceProvider,Type,IEntityMapper> factory)```: use the service provider to resolve an ```IEntityMapper``` for the provided entity type
* ```Use<T>()```: use the type ```T```, which implements ```IMapperFactory````
* ```Use(IMapperFactory factory)```: use the provided factory
* ```Use(Func<IServiceProvider,IMapperFactory> factory)```: use the service provider to resolve an ```IMapperFactory```
* ```ForEntityType<T>(Action<ISqlFieldReader, T> mapping)```: for an entity of type ```T```, use the provided delegate to map rowset values from the database to the entity

#### Logging.ConfigureLoggingSettings
Configure options for logging, when logging is configured using Microsoft's logging framework ().
* ```ConfigureLoggingSettings(Action<LoggingOptions> configure)```: use the provided delegate to configure logging options. See [Logging](/Logging) for more details.

## Events
Subscribe to events that occur during the assembly and execution of SQL statements.  Events, and their relation to execution pipelines are discussed further in [Query Execution Pipelines](Query-Execution-Pipelines).  All events include asynchronous versions as well, those have been omitted for brevity.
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
                context => context.Expression.IsSelectQueryExpression() //<- execute only when the expression is SELECT
            );
            
            //log a message when a SELECT operation is executed when dbo.Person is in the FROM clause
            database.Events.OnBeforeSqlStatementExecution(
                context => logger.LogDebug("dbExpression is selecting {nameof(Person)} records."),
                context => context.Expression.IsSelectQueryExpression() && (context.Expression as SelectQueryExpression)?.From is PersonEntity //<- execute only when the expression is SELECT and the FROM is dbo.Person.  context.Expression may be a SelectSetQueryExpression, so using null coalescing
            );
        });
    }
```
