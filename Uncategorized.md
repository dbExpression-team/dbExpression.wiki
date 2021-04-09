## dbex "Helper" Class

### Coerce
Sometimes you can logically construct a query that returns a CLR type that is different than the one inferred by dbExpression.  For example, let's say there is a 'Person' table in the database with a 'BirthDate' column that has a sql DbType of DATETIMEOFFSET and allows null.  In this example, the following QueryExpression would return a value of type ```DateTime?```:
```c#
DateTime? birthDate = db.SelectOne(dbo.Person.BirthDate)
    .From(dbo.Person)
    .Execute();
```
  
Great, just what was expected.  But if you logically change the query to:
```c#
DateTime? birthDate = db.SelectOne(dbo.Person.BirthDate)
    .From(dbo.Person)
    .Where(dbo.Person.BirthDate != DBNull.Value)
    .Execute();
```
Note that we added a WHERE predicate that specifies the birth date can't be null.  But our return type is still ```DateTime?```, which still works, but we would like the return type to be the non-nullable version; i.e. ```DateTime```.  The reason it returns the nullable version is there is no correlation (and really can't be) between any WHERE predicates or JOIN conditions and the inferred return type.  So, you could handle the response in this way:

```c#
DateTime? nullableBirthDate = db.SelectOne(dbo.Person.BirthDate)
    .From(dbo.Person)
    .Where(dbo.Person.BirthDate != DBNull.Value)
    .Execute();
    
DateTime birthDate = nullableBirthDate.Value;
```
But we understand this may be less than ideal.  To account for this situation, dbExpression exposes a ```Coerce``` operation, which flips the data type from nullable to non-nullable (or vice versa).  Using the ```Coerce``` operation, we can simply return the preferred ```DateTime``` instead of a ```DateTime?```:
```c#
DateTime birthDate = db.SelectOne(dbex.Coerce(dbo.Person.BirthDate))
    .From(dbo.Person)
    .Where(dbo.Person.BirthDate != DBNull.Value)
    .Execute();
```

---

## DBNull vs null
With dbExpression, it is necessary to use the ```DBNull``` type in certain conditions.  This is because to the CLR, ```null``` can be just about anything, from any object to any nullable primitive.  For example, the following QueryExpression will not compile as the right side of the equality can be just about anything, and dbExpression constrains what is accepted to ensure valid SQL statements.
```c#
db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.LastLoginDate == null).Execute();
//generates the following compile error:
//CS0034 Operator '==' is ambiguous on operands of type 'PersonEntity.LastLoginDateField' and '<null>'
```
dbExpression requires clarity on types, therefore the use of ```null``` should be replaced with ```DBNull.Value``` when it is expected to produce a SQL statement with a server side ```NULL```.  While you can cast a ```null``` as a specific type, it is *preferable* to use ```DBNull.Value```.  The following expressions are both valid and produce identical SQL statements:
```c#
//it is known that the equality comparison is to a type of DateTime? as we are casting a CLR null to DateTime?
db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.LastLoginDate == (DateTime?)null).Execute();

//equality comparison is to a DBNull.Value, which is fully understood by dbExpression
db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.LastLoginDate == DBNull.Value).Execute();
```
<details>
<summary>SQL Statement</summary>

```sql
SELECT TOP(1)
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
	[dbo].[Person].[LastLoginDate] IS NULL
;
```
</details>

<br/>

> It is *preferable* to use ```DBNull.Value``` instead of a cast operation to ```null```.  In some cases, there is no choice but to use ```DBNull.Value```, the compiler will indicate when.

---
## Aliasing
Just as when writing raw SQL, sometimes aliasing columns and subqueries in QueryExpressions is required to eliminate ambiguity to the target database engine and/or mapping operations.  For example, the following QueryExpression would return two columns with a name of 'Id':

```c#
IList<dynamic> purchases = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.LastName,
        dbo.Purchase.Id,
        dbo.Purchase.TotalPurchaseAmount
    )
    .From(dbo.Purchase)
    .InnerJoin(dbo.Person).On(dbo.Purchase.PersonId == dbo.Person.Id)
    .Execute();
    
//execution of this would cause the following exception during mapping to a dynamic object:
//HatTrick.DbEx.Sql.DbExpressionException : An element with the same key 'Id' already exists in the ExpandoObject.
```
This can be corrected by providing a field-level alias on one (or more) of the 'Id' fields by using the ```As(string alias)``` method:
```c#
IList<dynamic> purchases = db.SelectMany(
        dbo.Person.Id.As("PersonId"),
        dbo.Person.LastName,
        dbo.Purchase.Id,
        dbo.Purchase.TotalPurchaseAmount
    )
    .From(dbo.Purchase)
    .InnerJoin(dbo.Person).On(dbo.Purchase.PersonId == dbo.Person.Id)
    .Execute();
```
This QueryExpression will execute without exception, and the returned dynamic objects will each of properties named ```PersonId``` and ```Id``` (and ```LastName``` and ```TotalPurchaseAmount```).

Sometimes the queries have enough complexity where field-level aliasing will not suffice.  Specifically with subqueries. Let's look at the following (fairly) complex QueryExpression:

```c#
int year = 2021;
int purchaseCount = 3;  //any person making 3 or more purchases in a calendar year are considered VIP customers

db.SelectMany(
        dbo.Person.Id.As("PersonId"),
        (dbo.Person.FirstName + " " + dbo.Person.LastName).As("FullName"),
        dbex.Alias("vips", "PurchaseCount"),
        dbex.Alias("vips", "PurchaseYear")
    )
    .From(dbo.Person)
    .InnerJoin(
        db.SelectMany(
            dbo.Purchase.PersonId,
            db.fx.DatePart(DateParts.Year, dbo.Purchase.PurchaseDate).As("PurchaseYear"),
            db.fx.Count(dbo.Purchase.Id).As("PurchaseCount")
        )
        .From(dbo.Purchase)
        .GroupBy(
            dbo.Purchase.PersonId,
            db.fx.DatePart(DateParts.Year, dbo.Purchase.PurchaseDate)
        )
        .Having(
            db.fx.Count(dbo.Purchase.PurchaseDate) >= purchaseCount
            & db.fx.DatePart(DateParts.Year, dbo.Purchase.PurchaseDate) == year
        )
    ).As("vips").On(dbo.Person.Id == dbex.Alias("vips", "PersonId"))
    .OrderBy(
        dbo.Person.LastName,
        dbo.Person.FirstName,
        dbex.Alias("vips", "PurchaseCount").Desc
    );

```
This query is retrieving a list of persons (customers) who have made 3 or more purchases in the year 2021 - these are considered "vip" customers in this example.

The "outer" ```SelectMany```
```
...
    dbo.Person.Id.As("PersonId"),
    (dbo.Person.FirstName + " " + dbo.Person.LastName).As("FullName"),
    dbex.Alias("vips", "PurchaseCount"),
    dbex.Alias("vips", "PurchaseYear")
...
```

uses simple field-level aliasing to alias 'Id' as 'PersonId' and the concatenation of 'FirstName' and 'LastName' as 'FullName', but to return values from subqueries, the use of the special ```dbex.Alias``` method is required.  In the "first" INNER JOIN, we join an aggregation query that gets a count of purchases by person by year.

```
...
    dbo.Purchase.PersonId,
    db.fx.DatePart(DateParts.Year, dbo.Purchase.PurchaseDate).As("PurchaseYear"),
    db.fx.Count(dbo.Purchase.Id).As("PurchaseCount")
...
```
The selected fields use a simple field-level alias to alias these as ```PurchaseYear``` and ```PurchaseCount```.  The subquery is aliased using an ```As(string alias)``` method to alias the subquery as 'vips'.The join condition between the "outer" query and the subquery uses ```dbex.Alias``` to ensure an appropriate ON condition:
```
...
    .On(dbo.Person.Id == dbex.Alias("vips", "PersonId"))
...
```
The subquery alias of 'vip' enables the aliasing of the subquery fields in the "outer" ```SelectMany```:
```
...
    dbex.Alias("vips", "PurchaseCount"),
    dbex.Alias("vips", "PurchaseYear")
...
```
The outer query is wrapped up by ordering by 'LastName' and 'FirstName' ascending, and using ```dbex.Alias``` to order by the 'PurchaseCount' field descending.

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[Id] AS [PersonId]
	,(([dbo].[Person].[FirstName] + @P1) + [dbo].[Person].[LastName]) AS [FullName]
	,[vips].[PurchaseCount]
	,[vips].[PurchaseYear]
FROM
	[dbo].[Person]
	INNER JOIN (
		SELECT
			[dbo].[Purchase].[PersonId]
			,DATEPART(year, [dbo].[Purchase].[PurchaseDate]) AS [PurchaseYear]
			,COUNT([dbo].[Purchase].[Id]) AS [PurchaseCount]
		FROM
			[dbo].[Purchase]
		GROUP BY
			[dbo].[Purchase].[PersonId]
			,DATEPART(year, [dbo].[Purchase].[PurchaseDate])
		HAVING
			COUNT([dbo].[Purchase].[PurchaseDate]) >= @P2
			AND
			DATEPART(year, [dbo].[Purchase].[PurchaseDate]) = @P3
	) AS [vips] ON [dbo].[Person].[Id] = [vips].[PersonId]
ORDER BY
	[dbo].[Person].[LastName] ASC
	,[dbo].[Person].[FirstName] ASC
	,[vips].[PurchaseCount] DESC
;',N'@P1 char(1),@P2 int,@P3 int',@P1=' ',@P2=3,@P3=2019
```