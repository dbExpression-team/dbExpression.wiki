## Introduction to dbExpression
dbExpression is SQL database connector that enables fluent composition of type safe SQL expressions directly within compiled code.  The motivation behind dbExpression was a desire to bring the capabilities of the data persistence engine into the realm of the application developer.  With dbExpression, the code that handles the basics of pushing data into and pulling data out of your target database is generated via a dotnet cli tool.  We refer to this generated code as the dbExpression scaffolding.  The scaffolding contains all the classes and functional plumbing necessary to insert, update, delete and query your data with expressions that live directly within your application source code.  When you modify your target database in any way, regenerating the scaffolding exposes those changes to your application, keeping schema changes in sync with your application code.

 The data access code that enables the shuffling of data to and from the target database is monotonous, time consuming, and it is likely undergoing constant change.  If you add a table, you must then write some data access code to get data in and out of that table.  If you add a column to an existing table, you must modify the data access code that handles pushing and pulling data to and from that table.  If you delete a column from a table, you must modify the data access code.  If you split a table into two tables, you must modify the data access code.  If you change the data type of a column within a table, you must modify the data access code.

 What is all this data access code really doing? 
 * Opening (and hopefully) closing ADO.NET SqlConnections.
 * Intializing and configuring ADO.NET SqlCommands.
 * Initializing and configuring ADO.NET SqlParameters
 * Mapping runtime data structures into ADO.NET SqlParameters
 * Executing ADO.NET SqlCommands.
 * Beginning, committing and rolling back ADO.NET SqlTransactions.
 * Reading ADO.NET SqlDataReader data.
 * Properly casting and converting SqlDataReader data from DbType to .NET CLR type.
 * Mapping converted SqlDataReader data into runtime data structures.

Implementing dbExpression into your applications will eliminate 95% of the aforementioned coding tasks.

### Why dbExpression
dbExpression was created to close the gap between application code and raw sql, specifically to help manage the [impedance mismatch](https://en.wikipedia.org/wiki/Object%E2%80%93relational_impedance_mismatch) between an RDBMS's native language and an object-oriented language like C#.  The design emphasis behind dbExpression was not centered around object relational mapping (ORM) concepts, but instead focuses on allowing you to write powerful type checked SQL queries comparable to queries written directly in the target RDMBS language (i.e. TSQL).  The dbExpression tooling provides a tight coupling between your database and your compiled code; effectively exposing the database directly to your application code.

### Who is dbExpression For
Release 0.7+ of dbExpression is for application developers writing software targeting Microsoft SQL Server versions 2005 through 2019.  Although no official roadmap currently exists, future plans include connectors for MySql, PostgressSQL and possibly Oracle (contingent on interest and demand).

### When was dbExpression Created?
Initial conception of dbExpression was back around ~2008.  The basic idea was implemented and utilized for private consulting projects.  The original code base and tooling have gradually evolved over the past ten year period, the tools have been used as the foundation to create data layers for dozens of large and small scale applications covering a wide range of software domains: financial services, transaction processing, healthcare, education, non-profit, legal, underwriting, time tracking, issue tracking, real estate, data migrations, data mining and manufacturing.  As the number of developers using dbExpression grew, there has been ever increasing pressure to open source the library and tools.

### How is dbExpression used?
Working with dbExpression requires two different components:
1) [dbExpression nuget package](https://www.nuget.org/profiles/HatTrickLabs) - .NET projects consuming dbExpression require installation of the dbExpression nuget package.
2) [dbExpression dotnet cli tool](https://www.nuget.org/profiles/HatTrickLabs) - Global install of the dotnet cli tool that enables database model extraction and scaffolding (code generation).

Jump to the [Getting Started](/HatTrickLabs/db-ex/wiki/Getting-Started) section of this wiki for installation and setup instructions.

### Terminology
dbExpression uses specific terminology to identify the "nouns and verbs" and to provide clarity between concepts that are database engine specific, but have a dbExpression correlation to provide the functionality to the database engine.

* **Query Type** - the type of query executed against the database (one of SELECT, INSERT, UPDATE, and DELETE).
* **QueryExpression** - a compile-time expression constructed using the fluent builders provided by dbExpression that represents a query for execution against the target database. 
* **Expression element** - the abstract parts that are stitched together using fluent builders to form a complete QueryExpression.
* **SQL statement** - a QueryExpression rendered as a string for execution against a target database.
* **Execution Pipeline** - service that manages the process of assembling a QueryExpression into a SQL statement, executing against the target database, and optionally managing/mapping any returned rowset data.
