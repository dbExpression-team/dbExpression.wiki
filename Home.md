## Introduction
Hi...I'd like to whittle this entire home page down by at least 1/3rd.  *When* can probably be eliminated or listed, etc...

#### What is dbExpression?
dbExpression is a .NET SQL database connector that enables fluent composition of type safe sql expressions directly within compiled code.

#### Why was dbExpression created (what problem does it solve)?
dbExpression was created to close the gab between application code and raw sql.  The design emphasis behind dbExpression was not centered around object relational mapping, but instead focuses on allowing you to write powerful type checked SQL queries comparable to queries composed directly on the source database.  The dbExpression tooling provides a tight coupling between your database and your compiled code; schema modifications are seemlessly reflected in your code by re-scaffolding (re-generating scaffold code).

#### Who Can Use dbExpression?
Release X.XX+ of dbExpression targets Microsoft SQL Server.   The library provides SQL builders targeting SQL Server versions 2005 through 2019.  Although no official roadmap exists at the time of this writing, future plans include connectors and SQL builders for MySql, PostgressSQL and possibly Oracle (depended on interest and demand).

#### When was dbExpression Created?
Initial conception of dbExpression was back around ~2008.  The basic idea was implemented and utilized for private consulting projects.  The original code base and tooling remained private but gradually evolved.  In the eleven year period between 2008 and 2019, the tools have been used as the foundation to create data layers for dozens of applications large and small.  dbExpression has provided the data layer for a wide range of software domains: financial services, transaction processing, healthcare, education, non-profit, legal, underwriting, time tracking, issue racking, real estate, data migrations, data mining and manufacturing.  As the number of developers who work with dbExpression multiplied, there has been ever growing pressure to open source the library and tools.

#### How is dbExpression used?
Working with dbExpression requires two different components:
1) dbExpression nuget package - .NET projects consuming dbExpression require installation of the dbExpression nuget package.
2) dbExpression dotnet cli tool - Global install of the dotnet cli tool that enables database model extraction and scaffolding (code generation).

## Installation
 1) install the dbex nuget package (todo: link)
    ```Install-Package HatTrick.DbEx.MsSql``
 2) install the dotnet cli tool (todo: link)
    ```dotnet tool install --global dotnet-hattrick.dbex```

## Sync vs Async Execution
All dbExpression execution methods are exposed in synchronous and asynchronous variations.  To avoiding duplication, all the examples in this wiki will be presented with the synchronous api option.  Switching any example from sync to async is as simple as changing the ending *.Execute()* to *.ExecuteAsync()*.

#### Synchronous
```c#
var p = db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.Id == 1).Execute();
```

#### Asynchronous
```c#
var p = await db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.Id == 1).ExecuteAsync();
```