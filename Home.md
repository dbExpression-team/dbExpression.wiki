## Introduction to dbExpression
dbExpression is SQL database connector that enables fluent composition of type safe SQL expressions directly within compiled code.  The motivation behind dbExpression was a desire to bring the capabilities of the data persistence engine into the realm of the application developers.  With dbExpression, the code that handles the basics of pushing data into and pulling data out of your target database is generated via a dotnet cli tool.  We refer to this generated code as the dbExpression scaffolding.  The scaffolding contains all the classes and functional plumbing necessary to insert, update, delete and query your data with expressions that live directly within your application source code.  When you modify your target database in any way, regenerating the scaffolding exposes those changes to your application without hand writing any of the monotonous data access code.

 The data access code that enables application developers to shuffle data to and from the target database is monotonous, it is time consuming, and it is undergoing constant change.  If you add a table, you must then write some data access code to get data in and out of that table.  If you add a column to an existing table, you must modify the data access code that handles pushing and pulling data to and from that table.  If you delete a column from a table, you must modify the data access code.  If you split a table into two tables, you must modify the data access code.  If you change the data type of a column within a table, you must modify the data access code.

 What is all this data access code really doing? 
 * Opening and hopefully closing ADO.NET SqlConnections.
 * Intializing and configuring ADO.NET SqlCommands.
 * Initializing and configuring ADO.NET SqlParameters
 * Mapping runtime data structures into ADO.NET SqlParameters
 * Executing ADO.NET SqlCommands.
 * Beginning, committing and rolling back ADO.NET SqlTransactions.
 * Reading ADO.NET SqlDataReader data.
 * Properly casting and converting SqlDataReader data from DbType to CLR type.
 * Mapping converted SqlDataReader data into runtime data structures.

Implementing dbExpression into your applications will eliminate 95% of the aformationed coding tasks.

#### Why dbExpression
dbExpression was created to close the gap between application code and raw sql.  The design emphasis behind dbExpression was not centered around object relational mapping, but instead focuses on allowing you to write powerful type checked SQL queries comparable to queries composed directly on the source database.  The dbExpression tooling provides a tight coupling between your database and your compiled code; schema modifications are seemlessly reflected in your code by re-scaffolding (re-generating scaffold code).

#### Who is dbExpression For
Release 0.7+ of dbExpression targets Microsoft SQL Server.  The library provides SQL builders targeting SQL Server versions 2005 through 2019.  Although no official roadmap exists at the time of this writing, future plans include connectors and SQL builders for MySql, PostgressSQL and possibly Oracle (contingent on interest and demand).

#### When was dbExpression Created?
Initial conception of dbExpression was back around ~2008.  The basic idea was implemented and utilized for private consulting projects.  The original code base and tooling remained private but gradually evolved.  In the eleven year period between 2008 and 2019, the tools have been used as the foundation to create data layers for dozens of applications large and small.  dbExpression has provided the data layer for a wide range of software domains: financial services, transaction processing, healthcare, education, non-profit, legal, underwriting, time tracking, issue racking, real estate, data migrations, data mining and manufacturing.  As the number of developers who work with dbExpression multiplies, there has been ever growing pressure to open source the library and tools.

#### How is dbExpression used?
Working with dbExpression requires two different components:
1) dbExpression nuget package - .NET projects consuming dbExpression require installation of the dbExpression nuget package.
2) dbExpression dotnet cli tool - Global install of the dotnet cli tool that enables database model extraction and scaffolding (code generation).

Jump to the [Getting Started](/HatTrickLabs/db-ex/wiki/Getting-Started) section of this wiki for installation and setup instructions.
