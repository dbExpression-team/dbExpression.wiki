## Why dbExpression?
* Fluently build **strongly-typed** queries with a strong focus on **WYSIWYG**
* Get **compile-time checking** of SQL queries!
* Build queries without using magic strings or string interpolation!
* **Extensible by design**
* Tooling to easily keep **application code and schema in sync**
* ORM-like functionality without the ORM handcuffs

dbExpression was created to close the gap between application code and raw SQL, specifically to help manage the [impedance mismatch](https://en.wikipedia.org/wiki/Object%E2%80%93relational_impedance_mismatch) between an RDBMS's native language and an object-oriented language like C#.  The design emphasis behind dbExpression isn't centered around object relational mapping (ORM) concepts, but instead focuses on allowing you to write powerful *type-checked* SQL queries comparable to queries written directly in the target RDMBS language (i.e. TSQL).  dbExpression tooling and workflows provides efficiencies, uniformity and consistency between your database and your application code.

## What is dbExpression?
dbExpression is SQL database connector that enables fluent composition and execution of type safe SQL queries directly within compiled code.  

With dbExpression, you can easily write queries like this:
```c#
dynamic purchases_shipped_by_year = await db.SelectMany(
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
Which looks like this when executed using dbExpression:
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

With dbExpression, the code that handles the basics of pushing and pulling data in and out of your target database is generated via a CLI tool - the generated code is often referred to as the dbExpression scaffolding.  The scaffolding contains all of the classes and functional plumbing necessary to insert, update, delete and query your data with expressions that live directly within your application code.  When you modify your target database in any way, regenerating the scaffolding exposes those changes to your application, keeping schema changes in sync with your application code.

### How do I use dbExpression?
dbExpression is quick and easy to get up and running using two components available on NuGet:
1) [dbExpression Microsoft SQL Server package](https://www.nuget.org/profiles/HatTrickLabs)
2) [dbExpression dotnet CLI tool](https://www.nuget.org/profiles/HatTrickLabs)

Jump to [Getting Started](/HatTrickLabs/db-ex/wiki/Getting-Started) for complete installation and configuration instructions, and how to use it to author and execute beautiful queries.
