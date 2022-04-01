## dbExpression
dbExpression is a Microsoft SQL Server database connector that enables fluent composition and execution of type safe SQL queries directly within compiled code.

dbExpression was created to close the gap between application code and raw SQL, explicitly to help manage the [impedance mismatch](https://en.wikipedia.org/wiki/Object%E2%80%93relational_impedance_mismatch) between an RDBMS's native language (i.e. TSQL) and an object-oriented language like C#, bringing functionality specific to the RDBMS to .NET.  The original design emphasis behind dbExpression wasn't centered around object relational mapping (ORM) concepts, but instead focused on allowing you to write powerful type-checked SQL queries comparable to queries written directly in the target RDBMS language.

* **Extensible by design**
* **Fluent** query builder using natural SQL syntax
* **WYSIWYG** - What you write looks like SQL, what we execute looks like SQL
* **Compile-time checking** of SQL queries
* Build queries **without magic strings** or string interpolation
* Tooling to easily keep **application code in sync with database schema**
* **ORM features without the ORM handcuffs**

dbExpression tooling and workflows provide efficiencies, uniformity and consistency between database schema and your application code.   

- - -

With dbExpression, the code that handles the basics of pushing and pulling data in and out of your target database is generated via a CLI tool - the generated code is often referred to as "dbExpression scaffolding".  The dbExpression scaffolding contains all of the classes and functional plumbing necessary to insert, update, delete and query your data with expressions that live directly within your application code.  When you modify your target database in any way, regenerating the scaffolding exposes those changes to your application, keeping schema changes in sync with your application code.

With dbExpression, you can easily write queries in code like this:
```c#
//query composed and compiled in c#

IList<dynamic> purchases_shipped_by_year = await db.SelectMany(
        dbo.Person.Id,
        (dbo.Person.FirstName + " " + dbo.Person.LastName).As("CustomerName"),
        db.fx.Count(dbo.Purchase.ShipDate).As("ShippedCount"),
        db.fx.DatePart(DateParts.Year, dbo.Purchase.ShipDate).As("ShippedYear")
    )
    .From(dbo.Purchase)
    .InnerJoin(dbo.Person).On(dbo.Purchase.PersonId == dbo.Person.Id)
    .Where(dbo.Purchase.ShipDate != DBNull.Value)
    .GroupBy(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        db.fx.DatePart(DateParts.Year, dbo.Purchase.ShipDate)
    )
    .ExecuteAsync();
```
And here's the SQL statement dbExpression assembled and executed against the target database:
```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[Id]
	,(([dbo].[Person].[FirstName] + @P1) + [dbo].[Person].[LastName]) AS [CustomerName]
	,COUNT([dbo].[Purchase].[ShipDate]) AS [ShippedCount]
	,DATEPART(year, [dbo].[Purchase].[ShipDate]) AS [ShippedYear]
FROM
	[dbo].[Purchase]
	INNER JOIN [dbo].[Person] ON [dbo].[Purchase].[PersonId] = [dbo].[Person].[Id]
WHERE
	[dbo].[Purchase].[ShipDate] IS NOT NULL
GROUP BY
	[dbo].[Person].[Id]
	,[dbo].[Person].[FirstName]
	,[dbo].[Person].[LastName]
	,DATEPART(year, [dbo].[Purchase].[ShipDate])
;',N'@P1 char(1)',@P1=' '
```
- - -

dbExpression was designed to work in two distinct modes, singleton or instance based.  The decision for which is mode to use is typically based on the type of project, the team environment, and just what works best for you - it's your choice!
* Statically using static startup configuration and a static class to fluently build and execute queries.  This is great for environments or projects where this is all that is needed.
* Instance based via dependency injection where an instance of the representation of your database is used to fluently build and execute queries.  Perfect for environments that use dependency injection.

### Using dbExpression
dbExpression is quick and easy to get up and running using two packages available on NuGet:
1) [dbExpression Microsoft SQL Server package](https://www.nuget.org/profiles/HatTrickLabs)
2) [dbExpression dotnet CLI tool](https://www.nuget.org/profiles/HatTrickLabs)

Jump to [Getting Started](Getting-Started) for installation and configuration instructions and how to author and execute beautiful queries.
