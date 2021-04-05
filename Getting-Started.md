## Installation
 1) install the dbex nuget package into your project:
    ```Install-Package HatTrick.DbEx.MsSql``
 2) install the dotnet cli tool into the *global* space:
    ```dotnet tool install --global dotnet-hattrick.dbex```

## Scaffolding
The dbExpression dotnet cli tool is used to generate a thin layer of code providing the foundation or 'scaffolding' that enables expression composition and entity mapping.
Provided a simple json config file, the dbex CLI tool connects to your target database, extracts the schema model, validates basic configuration requirements,
applies configured model overrides and generates source code scaffolding into your target project.

At a high level, the scaffold code contains .NET C# representation of the entities within your target database.  The scaffold code contains data packages that represent your tables and views and all the plumbing necessary to build expressions and map data to and from the underlying ADO .NET database connector.

## Preparing Scaffold Generation
At a minimum, you will need a code generation configuration file *dbex.config.json* containing a valid connection string.  To get a basic *dbex.config.json* file you can run the following dbex cli command from your terminal:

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
Once you have a valid connection string within your *dbex.config.json* file you run the dbex cli *gen* command to generate the scaffolding.  By default, the generated scaffold code is placed within a directory named DbEx directly within your current working directory.  Run *dbex gen -?* for usage instructions.  The *-p* option can be excluded if your *dbex.config.json* file resides in your current working directory.

``` dbex gen -p {path to dbex.config.json}```

### What code is generated
The scaffolding process generates classes for all of the following:
* db - Database accessor class.  The root accessor for all your database expressions.
* Entities - Data packages classes (plain old calss objects) that represent the tables and views within your target database.
* Expression schemas - Schema accessor classes for each schema within your target database.
* Expression entities - Accessor classes for the tables and views within each schama.
* Expression fields - Accessor classes for the columns within each your tables and views.

![Expression Composition](img/expr-comp.png)

The default root namespace for the generated code is *DbEx*.  This default is overrideable in the *dbex.config.json* configuration file.   See the [Advanced Scaffold Generation](/HatTrickLabs/db-ex/wiki/Advanced-Scaffold-Generation) section of this wiki for advanced scoffolding topics.

## Examples
The examples throughout the remainder of this wiki assume the existance of scaffolding code generated with the dbExpression dotnet cli tool.  The cli tool generates all the code necessary to write and execute expressions against your source database.  To build a local copy of the database used for these examples you can create an empty database named *MsSqlDbExTest* and build the schema with the file found [here](/HatTrickLabs/db-ex/blob/release/0.7/test/HatTrick.DbEx.MsSql.Test.Database/schema.sql) and load the sample database with the script found [here](/HatTrickLabs/db-ex/blob/release/0.7/test/HatTrick.DbEx.MsSql.Test.Database/data.sql).

## Sync vs Async Execution
All dbExpression execution methods are exposed in synchronous and asynchronous variations.  To avoiding duplication, all the examples in this wiki will be presented with the synchronous API option.  Switching any example from sync to async is as simple as changing the ending *.Execute()* to *.ExecuteAsync()* as in the examples below.

#### Synchronous
```c#
Person p = db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.Id == 1).Execute();
```

#### Asynchronous
```c#
Person p = await db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.Id == 1).ExecuteAsync();
```