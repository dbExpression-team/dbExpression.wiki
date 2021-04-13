## Installation
 1) install the [dbExpression nuget package](https://www.nuget.org/profiles/HatTrickLabs) into your project:
 
    ```Install-Package HatTrick.DbEx.MsSql```
    
 2) install the [dbExpression CLI tool](https://www.nuget.org/profiles/HatTrickLabs) into the *global* space:
 
    ```dotnet tool install --global dotnet-hattrick.dbex```

## Scaffolding
The dbExpression CLI tool is used to generate a thin layer of code providing the foundation or 'scaffolding' that enables expression composition and entity mapping.
Given a simple json config file, the dbExpression CLI tool connects to your target database, extracts the schema model, validates basic configuration requirements,
applies configured model overrides and generates source code scaffolding into your target project.

At a high level, the scaffold code contains a .NET C# representation of the schemas and entities in your target database.

## Preparing Scaffold Generation
At a minimum, you will need a code generation configuration file *dbex.config.json* containing a valid connection string.  To get a basic *dbex.config.json* file, you can run the following dbExpression CLI command from your terminal:

``` dbex makeconfig ```

Run *dbex makeconfig -?* for usage instructions.

In it's simplest form, your configuration file should resemble the following:
``` json
{
  "source": {
    "type": "MsSql",
    "connectionString": {
      "value": "... a valid connection string ..."
    }
  }
}
```

## Generate the Scaffold Code
Once you have a valid connection string within your *dbex.config.json* file you run the dbExpression CLI *gen* command to generate the scaffolding.  By default, the generated scaffold code is placed within a directory named DbEx directly within your current working directory.

``` dbex gen -p {path to dbex.config.json}```

The *-p* option can be excluded if your *dbex.config.json* file resides in your current working directory.

### What code is generated
The scaffolding process generates classes for all of the following:
* db - Database accessor class.  The root accessor for all your database expressions.
* Query Types - the SQL operation to perform, one of SELECT (with selecting one or many variations), INSERT, UPDATE, or DELETE.
* Entities - Data package classes (plain old class objects) that represent the tables and views within your target database.
* Schema Expressions - Schema accessor classes for each schema within your target database.
* Entity Expressions - Accessor classes for the tables and views within each schama.
* Field Expressions - Accessor classes for the columns within each table and view.

![Expression Composition](img/query-expression-composition.png)

The default root namespace for the generated code is ```DbEx```.  This default can be overridden in the *dbex.config.json* configuration file.   See the [Advanced Scaffold Generation](Advanced-Scaffold-Generation) section for advanced scoffolding topics.

## Configure your application

dbExpression requires minimal application startup configuration to function:
* A connection string so it can connect to the target database to execute SQL statements .
* The runtime version of Microsoft SQL Server.

The most basic startup configuration (console/daemon application):
```c#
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
The configuration uses the static ```dbExpression``` class to configure the ```SimpleConsoleDb``` database (the type name that is the name of your database or the value provided as an override for the database name) as provided in scaffolded code.  In this configuration, dbExpression will be configured to execute SQL statements against Microsoft SQL Server version 2019 and will use the connection string named 'Default' from the ```appsettings.json``` file:
```json
{
	"ConnectionStrings": {
		"Default": "Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=SimpleConsoleDb;Integrated Security=true"
	}
}
```
See the [Advanced Runtime Configuration](/HatTrickLabs/db-ex/wiki/Advanced-Runtime-Configuration) section for advanced configuration topics.  Configuration has slightly different characteristics when running in an environment that uses dependency injection.  See the [Dependency Injection](/HatTrickLabs/db-ex/wiki/Dependency-Injection) section for discussion on configuring dbExpression with Microsoft's Dependency Injection.

## Query Execution

To execute a QueryExpression, simply add ```Execute()``` or ```ExecuteAsync()``` to the QueryExpression:

![Expression Composition](img/query-expression-execution.png)

Execution of this QueryExpression will select a single rows from the ```[dbo].[Person]``` table in the target database and map all values to an instance of a ```Person``` entity.

```c#
Person person = db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.Id == 3)
    .Execute();
```
The QueryExpression assembled as a SQL statement:
```sql
exec sp_executesql N'SELECT TOP(1)
	[dbo].[Person].[Id]
	,[dbo].[Person].[FirstName]
	,[dbo].[Person].[LastName]
	,[dbo].[Person].[BirthDate]
	,[dbo].[Person].[GenderType]
	,[dbo].[Person].[CreditLimit]
	,[dbo].[Person].[YearOfLastCreditLimitReview]
	,[dbo].[Person].[RegistrationDate]
	,[dbo].[Person].[LastLoginDate]
	,[dbo].[Person].[DateCreated]
	,[dbo].[Person].[DateUpdated]
FROM
	[dbo].[Person]
WHERE
	[dbo].[Person].[Id] = @P1
;',N'@P1 int',@P1=3
```
And a little ```Console.WriteLine``` action, and we can see the values of the ```Person``` entity:
```c#
Console.WriteLine($"{person.FirstName} {person.LastName} was born on {person.BirthDate.Value.ToShortDateString()}.");
//OUTPUT:
//Kyle Broflovski was born on 3/1/1996.
```

## Sync vs Async Execution
All dbExpression execution methods are exposed in synchronous and asynchronous variations.  To avoiding duplication, all the examples will be presented with the synchronous API option.  Switching any example from sync to async is as simple as changing the ending *.Execute()* to *.ExecuteAsync()* as in the examples below.

#### Synchronous
```c#
Person p = db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.Id == 1)
    .Execute();
```

#### Asynchronous
```c#
Person p = await db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.Id == 1)
    .ExecuteAsync();
```

## Examples
The examples throughout the remainder of this wiki assume the existance of scaffolding code generated with the dbExpression CLI tool.  The CLI tool generates all the code necessary to write and execute expressions against your source database.  To build a local copy of the database and follow along with the examples:
* Create an empty database named *MsSqlDbExTest* and build schema with the [script file in the GitHub repo](/HatTrickLabs/db-ex/blob/release/0.7/test/HatTrick.DbEx.MsSql.Test.Database/schema.sql).
* Load the database with data using the [script file in the GitHub repo](/HatTrickLabs/db-ex/blob/release/0.7/test/HatTrick.DbEx.MsSql.Test.Database/data.sql). 
* (Optionally) add some binary images to the database using the [script file in the GitHub repo](/HatTrickLabs/db-ex/blob/release/0.7/test/HatTrick.DbEx.MsSql.Test.Database/images.sql).