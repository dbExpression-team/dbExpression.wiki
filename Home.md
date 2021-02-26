## Introduction
This is where it all started...  In the beginning, there was data.   To house said data we created databases.  Within these databases we created schemas that contained tables, views and columns.  Columns were defined with data types, constraints, lengths, default values, identity specifications and even computed specifications.  To insert, update, query or delete the data stored within our database schemas we wrote code....We wrote lots and lots of code.  We not only wrote the code that molded, modeled or crunched our data, we also wrote the code that shuffled our data in and out of our databases.  The code that enables application developers to shuffle data to and fro the target database is monotonous, time consuming and undergoing constant change.  If you add a table, you must then write some code to get the data in and out of that table.  If you add a column to an existing table, you must modify the code that handles pushing and pulling data from that table.  If you delete a column from a table, you must modify the code.  If you split a table into two tables, you must modify the code.  If you change the data type of a column within a table, you must modify the code that reads from or writes to that table.

With dbExpression, the code that handles the basics of pushing data to and pulling data from your target database is generated via the dotnet cli tool.  We refer to this generated code as the dbExpression scaffolding.  The scaffolding contains all the classes and functional plumbing necessary to insert, update, delete and query your data with expressions that live directly within your application source code.  When you modify your target database schema in any way, regenerating the scaffolding exposes those changes to your application without hand writing any code.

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
