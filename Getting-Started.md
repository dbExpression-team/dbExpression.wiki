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
    	[FirstName] VARCHAR(100) NOT NULL,
    	[LastName] VARCHAR(100) NOT NULL,
    	[BirthDate] DATE NULL,
    	CONSTRAINT [PK_Person] PRIMARY KEY CLUSTERED ([Id]) 
    )
    GO
```
Next, create a .NET Console Application named *SimpleConsole* (we'll assume a path of ```c:\src``` for the rest of this section).

In the project root, add a file named *appsettings.json* and add a *ConnectionStrings* section with a connection string named *Default* with the value set to the connection string of the newly created *SimpleConsoleDb* database (your *Data Source* may be different):
```json
{
	"ConnectionStrings": {
		"Default": "Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=SimpleConsoleDb;Integrated Security=true"
	}
}
```
Ensure the ***Copy to Output Directory* property of *appsettings.json*** file is set to "Copy always" or "Copy if newer".

## Install Microsoft packages
 1. From the *Package Manager Console*, install the [Microsoft.Extensions.Configuration](https://www.nuget.org/packages/Microsoft.Extensions.Configuration) package into your project:
 
    ```PM> Install-Package Microsoft.Extensions.Configuration```
    
 2. Install the [Microsoft.Extensions.Configuration.Json](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Json) package into your project:
 
    ```PM> Install-Package Microsoft.Extensions.Configuration.Json```
    
3. Install the [Microsoft.Data.SqlClient](https://www.nuget.org/packages/System.Data.SqlClient) package (note the required version parameter)
 
    ```PM> Install-Package System.Data.SqlClient -Version 4.8.2```

## Install dbExpression
 1. Install the [dbExpression CLI tool](https://www.nuget.org/profiles/HatTrickLabs) into the *global* space:
 
    ```PM> dotnet tool install HatTrick.DbEx.Tools --global```
    
2. Install the [dbExpression Microsoft SQL Server](https://www.nuget.org/profiles/HatTrickLabs) package into your project:
 
    ```PM> Install-Package HatTrick.DbEx.MsSql```
 

## Scaffolding
The dbExpression CLI tool is used to generate code providing the foundation or 'scaffolding' that enables query expression composition and query execution.  The dbExpression CLI tool connects to your target database to extract the schema model, validate basic configuration requirements, apply configured model overrides and generate code into your project.

### Preparing Scaffold Generation
You will need a code generation configuration file *dbex.config.json* containing a valid connection string.  To get a basic *dbex.config.json* file, you can run the following dbExpression CLI command from your terminal:

```PM> dbex makeconfig```

(The ```?``` option provides usage instructions: ```dbex makeconfig -?```)

Change the ```rootNamespace``` property to a value of *SimpleConsole* and set the *connectionString* value to the same value used in the *appsettings.json* file.  Your configuration file should now resemble the following:

``` json
{
    "rootNamespace": "SimpleConsole",
    "source": {
        "type": "MsSql",
        "connectionString": {
        "value": "Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=SimpleConsoleDb;Integrated Security=true"
    }
  }
}
```

Default values will be used to generate the scaffolding code (defaults can be overridden in the configuration file, see the [Advanced Scaffold Generation](Advanced-Scaffold-Generation) topic to learn how to change default values and for other scaffolding topics).

### Generate the Scaffold Code
Once you have the *dbex.config.json* file, run the dbExpression CLI ```gen``` command to generate the scaffolding.  By default, the generated scaffold code is placed within a directory named 'DbEx' directly within your current working directory.

```PM> dbex gen```

(The ```-p``` option can be used if your *dbex.config.json* file resides in a directory different from your current working directory: ```C:\src\project> dbex gen -p {path to dbex.config.json}``` )

### What's Generated
The scaffolding process generates scaffolding for the following:
* **db** - *Database accessor* class.  The root object for fluently building SQL queries for the desired SQL operation - SELECT, INSERT, UPDATE, or DELETE.
* **Entities** - Data package classes (plain old class objects) that represent the tables and views within your target database.
* **Schema Expressions** - *Schema accessor* classes for each schema in your target database.
* **Entity Expressions** - *Entity accessor* classes for the tables and views within each schema.
* **Field Expressions** - *Field accessor* classes for the columns within each table and view.

### How does dbExpression use the generated code?
dbExpression uses the scaffolded code to enable fluent composition of SQL queries specific to your application's domain.  Some terminology establishing the "nouns and verbs" of dbExpression that we'll use throughout the docs: 

* **Query Type** - The type of query executed against the database (one of SELECT, INSERT, UPDATE, and DELETE).
* **QueryExpression** - A compile-time expression constructed using a dbExpression fluent builder that represents a query for execution against the target database.
* **Expression element** - The abstract parts that are stitched together using fluent builders to form a complete QueryExpression.  You'll see these via Intellisense when composing QueryExpressions.  They have types like ```AnyElement```, which is just about anything, and ```Int32Element```, which is anything typed as an ```int```; i.e. the integer result of a database function, integer arithmetic, or a database column typed as an *int*.  All .NET CLR primitives have a corresponding expression element type (plus strings and byte arrays).
* **SQL statement** - A QueryExpression rendered as a string for execution against a target database.
* **Execution Pipeline** - Manages the process of assembling a QueryExpression into a SQL statement, executing against the target database, and optionally managing/mapping any returned rowset data.

![Expression Composition](img/query-expression-composition.png)

## Configure your application
dbExpression requires minimal application startup configuration to operate.  Configuration of a database for use in your application starts with a Microsoft SQL Server version specific method and only requires a connection string so it can connect to the target database to execute SQL statements.

Replace the code in the ```Program.cs``` file in the *SimpleConsole* application to the following:
```c#
using HatTrick.DbEx.Sql;
using HatTrick.DbEx.MsSql.Configuration;
using HatTrick.DbEx.Sql.Configuration;
using Microsoft.Extensions.Configuration;
using SimpleConsole.DataService;
using SimpleConsole.dboData;
using SimpleConsole.dboDataService;
using System;

namespace SimpleConsole
{
    class Program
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
            
        }

        static void SelectAPerson()
        {
            
        }
    }
}
```
In the ```Main``` method, startup configuration uses the static ```dbExpression``` class to configure the *SimpleConsoleDb* database.  dbExpression is configured to execute SQL statements against Microsoft SQL Server version 2019 and will use the connection string named 'Default' from the *appsettings.json* file.

Typically for dbExpression startup configuration, you'll need these using statements:
* ```HatTrick.DbEx.Sql``` - dbExpression classes and extension methods to execute QueryExpressions.
* ```HatTrick.DbEx.Sql.Configuration``` - contains the static ```dbExpression``` class, used to begin fluent configuration of dbExpression.
* ```HatTrick.DbEx.MsSql.Configuration``` - enables fluent configuration of dbExpression for use with one or more Microsoft SQL Server databases.
* ```{database name}.DataService``` - the namespace (created through scaffolding) that contains the *database accessor* to fluently build QueryExpressions for the *SimpleConsoleDb* database.
* ```{database name}.dboData``` - the namespace (created through scaffolding) containing the entities representing the tables and views in the *dbo* schema in the database (your scaffolded code in this namespace should contain a single entity - *Person*).
* ```{database name}.dboDataService``` - the namespace (created through scaffolding) that contains all *schema accessor* classes to fluently build QueryExpressions for entities in the *dbo* schema.
* ```Microsoft.Extensions.Configuration``` - the namespace containing ```ConfigurationBuilder```.
* ```Microsoft.Extensions.Configuration.Json``` the namespace containing classes to read the *appsettings.json* file.

See the [Advanced Runtime Configuration](/HatTrickLabs/db-ex/wiki/Advanced-Runtime-Configuration) section for instructions and usage examples of all runtime configuration options.  Configuration has slightly different characteristics when running in an environment that uses dependency injection (see the [Dependency Injection](/HatTrickLabs/db-ex/wiki/Dependency-Injection) section for discussion on configuring dbExpression with Microsoft's Dependency Injection).

## Execute a Query
To execute a QueryExpression, simply add the ```Execute``` or ```ExecuteAsync``` method to the QueryExpression:

![Expression Composition](img/query-expression-execution.png)

Let's provide some code in the ```InsertAPerson``` and ```SelectAPerson``` methods to insert and query from the *Person* table and add a breakpoint on the line containing ```Console.WriteLine```:
```c#
using HatTrick.DbEx.Sql;
using HatTrick.DbEx.MsSql.Configuration;
using HatTrick.DbEx.Sql.Configuration;
using Microsoft.Extensions.Configuration;
using SimpleConsole.DataService;
using SimpleConsole.dboData;
using SimpleConsole.dboDataService;
using System;

namespace SimpleConsole
{
    class Program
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

            Console.WriteLine($"{person.FirstName} {person.LastName} was born on {person.BirthDate.Value.ToShortDateString()}."); //<- set a breakpoint on this line
        }
    }
}
```

Execution of the QueryExpression in the ```InsertAPerson``` method will insert ```charlieBrown``` in the database.  In the ```SelectAPerson``` method, a QueryExpression selects a single row from the *Person* table in the *SimpleConsoleDb* database and maps all values to an instance of a ```Person``` entity.

Now run the application, and you should see the following from ```Console.WriteLine```:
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