## Up and running with dbExpression in 10 minutes
1. [Create a Database and Console Application](#create-a-database-and-console-application)
2. [Install dbExpression](#installing-dbexpression)
3. [Scaffold code using dbExpression CLI tool](#scaffolding)
4. [Configure your application](#configure-your-application)
5. [Execute a query](#execute-a-query)

## Create a Database and Console Application
Let's start by creating an empty database named *SimpleConsoleDb* and add a table named *Person*:
```sql
    CREATE TABLE [dbo].[Person](
    	[Id] INT IDENTITY(1,1) NOT NULL,
    	[FirstName] VARCHAR(20) NOT NULL,
    	[LastName] VARCHAR(20) NOT NULL,
    	[BirthDate] DATE NULL,
    	CONSTRAINT [PK_Person] PRIMARY KEY CLUSTERED ([Id]) 
    )
    GO
```
Next, create a .NET Console Application named *SimpleConsole* (we'll assume a path of ```c:\src``` for the rest of this section).

## Install dbExpression
 1) Install the [dbExpression Microsoft SQL Server NuGet package](https://www.nuget.org/profiles/HatTrickLabs) into your project:
 
    ```C:\src\simpleconsole> Install-Package HatTrick.DbEx.MsSql```
    
 2) Install the [dbExpression CLI tool](https://www.nuget.org/profiles/HatTrickLabs) into the *global* space:
 
    ```C:\src\simpleconsole> dotnet tool install --global dotnet-hattrick.dbex```

## Scaffolding
The dbExpression CLI tool is used to generate code providing the foundation or 'scaffolding' that enables expression composition and query execution.  Given a simple json config file, the dbExpression CLI tool connects to your target database, extracts the schema model, validates basic configuration requirements, applies configured model overrides and generates source code scaffolding into your target project.

### Preparing Scaffold Generation
At a minimum, you will need a code generation configuration file *dbex.config.json* containing a valid connection string.  To get a basic *dbex.config.json* file, you can run the following dbExpression CLI command from your terminal:

```C:\src\project> dbex makeconfig ```

Run *dbex makeconfig -?* for usage instructions.

Add the *rootNamespace* property with a value of *SimpleConsole*.  Your configuration file should now resemble the following:
``` json
{
  "source": {
    "type": "MsSql",
    "rootNamespace": "SimpleConsole",
    "connectionString": {
      "value": "... connection string to 'SimpleConsoleDb' database..."
    }
  }
}
```

Default values (other than *rootNamespace*) will be used to generate scaffold code.  Defaults can be overridden in the configuration file, see the [Advanced Scaffold Generation](Advanced-Scaffold-Generation) topic for how to change default values and for other scaffolding topics.

### Generate the Scaffold Code
Once you have the *dbex.config.json* file, run the dbExpression CLI ```gen``` command to generate the scaffolding.  By default, the generated scaffold code is placed within a directory named 'DbEx' directly within your current working directory.

```C:\src\project> dbex gen```

The *-p* option can be used if your *dbex.config.json* file resides in a directory different from your current working directory:

```C:\src\project> dbex gen -p {path to dbex.config.json}```

### What's Generated
The scaffolding process generates classes for all of the following:
* **db** - *Database accessor* class.  The root object for fluently building SQL queries for the desired SQL operation - SELECT, INSERT, UPDATE, or DELETE.
* **Entities** - Data package classes (plain old class objects) that represent the tables and views within your target database.
* **Schema Expressions** - *Schema accessor* classes for each schema in your target database.
* **Entity Expressions** - *Entity accessor* classes for the tables and views within each schema.
* **Field Expressions** - *Field accessor* classes for the columns within each table and view.

### How does dbExpression use the generated code?
dbExpression uses the scaffolded code to enable fluently building SQL queries specific to your application's domain.  dbExpression uses some unfamiliar terminology to identify the "nouns and verbs" and to ensure clarity between concepts that are database engine specific, but have a direct dbExpression correlation.

* **Query Type** - The type of query executed against the database (one of SELECT, INSERT, UPDATE, and DELETE).
* **QueryExpression** - A compile-time expression constructed using a fluent builder provided by dbExpression that represents a query for execution against the target database.

![Expression Composition](img/query-expression-composition.png)

* **Expression element** - The abstract parts that are stitched together using fluent builders to form a complete QueryExpression for execution.  You'll see these via Intellisense when composing QueryExpressions.  They have types like ```AnyElement```, which is just about anything, to ```Int32Element```, which is anything typed as an ```int```.  For example, the integer result of a database function, integer arithmetic, database column typed as int, etc.  Most .NET CLR primitives have a corresponding expression element type.
* **SQL statement** - A QueryExpression rendered as a string for execution against a target database.
* **Execution Pipeline** - Manages the process of assembling a QueryExpression into a SQL statement, executing against the target database, and optionally managing/mapping any returned rowset data.

## Configure your application
dbExpression requires minimal application startup configuration to function.  Basically, a connection string so it can connect to the target database to execute SQL statements and the runtime version of Microsoft SQL Server.

Add the following to the ```Program.cs``` file in the *SimpleConsole* application:
```c#
using System;
using HatTrick.DbEx.MsSql.Configuration;
using HatTrick.DbEx.Sql.Configuration;
using Microsoft.Extensions.Configuration;
using SimpleConsole.Data;
using SimpleConsole.DataService;

namespace SimpleConsole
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
Typically for startup configuration of dbExpression, you'll need these using statements:
* ```HatTrick.DbEx.Sql.Configuration``` - contains the static ```dbExpression``` class, used to start fluent configuration of dbExpression.
* ```HatTrick.DbEx.MsSql.Configuration``` - enables fluent configuration of dbExpression for use with one or more Microsoft SQL Server databases.
* ```SimpleConsole.Data``` - the namespace in code created through scaffolding containing the entities representing the tables and views in the database referenced by the connection string in *dbex.config.json* (namespace should contain a single entity - *Person*).
* ```SimpleConsole.DataService``` - the namespace in code created through scaffolding that contains the all the bits and pieces dbExpression needs to connect to the *SimpleConsoleDb* database.

You'll also need the ```Microsoft.Extensions.Configuration``` and ```Microsoft.Extensions.Configuration.Json``` packages to read from the *appsettings.json* file.

Startup configuration uses the static ```dbExpression``` class to configure the *SimpleConsoleDb* database.  dbExpression is configured to execute SQL statements against Microsoft SQL Server version 2019 and will use the connection string named 'Default' from the *appsettings.json* file:
```json
{
	"ConnectionStrings": {
		"Default": "Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=SimpleConsoleDb;Integrated Security=true"
	}
}
```
See the [Advanced Runtime Configuration](/HatTrickLabs/db-ex/wiki/Advanced-Runtime-Configuration) section for instructions and usage examples of all runtime configuration options.  Configuration has slightly different characteristics when running in an environment that uses dependency injection.  See the [Dependency Injection](/HatTrickLabs/db-ex/wiki/Dependency-Injection) section for discussion on configuring dbExpression with Microsoft's Dependency Injection.

## Execute a Query
To execute a QueryExpression, simply add the ```Execute``` or ```ExecuteAsync``` method to the QueryExpression:

![Expression Composition](img/query-expression-execution.png)

Let's add additional methods to ```Program.cs``` to insert and query from the *Person* table:
```c#
using System;
using HatTrick.DbEx.MsSql.Configuration;
using HatTrick.DbEx.Sql.Configuration;
using Microsoft.Extensions.Configuration;
using SimpleConsole.Data;
using SimpleConsole.DataService;

namespace SimpleConsole
{
    static Person charlieBrown;
    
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
        
        InsertAPerson();
        SelectAPerson();
    }
    
    static void InsertAPerson()
    {
        charlieBrown = new Person
        {
            FirstName = "Charlie",
            LastName = "Brown",
            BirthDate = new DateTime(1959, 6, 15)
        };
        
        db.Insert(charlieBrown)
            .Into(dbo.Person)
            .Execute();
    }
    
    static void SelectAPerson()
    {
        Person person = db.SelectOne<Person>()
            .From(dbo.Person)
            .Where(dbo.Person.Id == charlieBrown.Id)
            .Execute();
            
        Console.WriteLine($"{person.FirstName} {person.LastName} was born on {person.BirthDate.Value.ToShortDateString()}.");
    }
}
```

Execution of this QueryExpression will select a single row from the *Person* table in the *SimpleConsoleDb* database and map all values to an instance of a ```Person``` entity.

The QueryExpression assembled as a SQL statement:
```sql
exec sp_executesql N'SELECT TOP(1)
    [dbo].[Person].[Id]
    ,[dbo].[Person].[FirstName]
    ,[dbo].[Person].[LastName]
    ,[dbo].[Person].[BirthDate]
FROM
    [dbo].[Person]
WHERE
    [dbo].[Person].[Id] = @P1
;',N'@P1 int',@P1=3
```
Running the application emits the following from ```Console.WriteLine```:
```c#
Charlie Brown was born on 6/15/1959.
```

You have successfully written and executed a couple of queries using dbExpression!  Refer back to this section at any time and adapt the steps to your environment to start using dbExpression to write queries in your applications.

## Sync vs Async Execution
All dbExpression execution methods are exposed in synchronous and asynchronous variations.  To avoid duplication, all examples will be presented with the synchronous API option.  Switching any example from sync to async is as simple as changing the ending ```Execute``` to ```ExecuteAsync```:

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
The examples throughout the remainder of this documentation assume the existence of scaffolding code generated with the dbExpression CLI tool.  To build a local copy of the database and follow along with the examples:
* Create an empty database named *MsSqlDbExTest* and build schema with the [script file in the GitHub repo](/HatTrickLabs/db-ex/blob/release/0.7/test/HatTrick.DbEx.MsSql.Test.Database/schema.sql).
* Load the database with data using the [script file in the GitHub repo](/HatTrickLabs/db-ex/blob/release/0.7/test/HatTrick.DbEx.MsSql.Test.Database/data.sql). 
* Add some images (binary data) to the database using the [script file in the GitHub repo](/HatTrickLabs/db-ex/blob/release/0.7/test/HatTrick.DbEx.MsSql.Test.Database/images.sql).