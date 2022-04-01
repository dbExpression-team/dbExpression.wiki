The aliasing of columns, tables, and subqueries in QueryExpressions is required when a QueryExpression results in a SQL statement that is ambiguous to the target database engine and/or mapping operations with returned rowsets.  dbExpression supports field aliasing, table aliasing, and subquery aliasing to help with these situations.

This section details how to use aliasing when composing dbExpression QueryExpressions:
* [Column Aliasing](#column-aliasing)
* [Table Aliasing](#table-aliasing)
* [Subquery Aliasing](#subquery-aliasing)
* [Composition With Other Elements](#composition-with-other-elements)

### Column Aliasing
Column aliasing in dbExpression is used to eliminate ambiguity in identical column names in a returned rowset, or to simply change the name of a column in a returned rowset.  For example, the following QueryExpression would return two columns with a name of ```Id```:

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
```
Execution of this would cause the following runtime exception during mapping to a dynamic object:  ```HatTrick.DbEx.Sql.DbExpressionException : An element with the same key 'Id' already exists in the ExpandoObject.```

This is corrected by providing a field-level alias on one (or more) of the ```Id``` fields by using the ```As(alias)``` method:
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
<details>
<summary>SQL statement</summary>

```sql
SELECT
	[dbo].[Person].[Id] AS [PersonId],
	[dbo].[Person].[LastName],
	[dbo].[Purchase].[Id],
	[dbo].[Purchase].[TotalPurchaseAmount]
FROM
	[dbo].[Purchase]
	INNER JOIN [dbo].[Person] ON [dbo].[Purchase].[PersonId] = [dbo].[Person].[Id]
;
```
</details>

This QueryExpression will execute without exception, and the returned ```dynamic``` objects will each of properties named ```PersonId``` and ```Id``` (and ```LastName``` and ```TotalPurchaseAmount```).

### Table Aliasing
Table aliasing in dbExpression eliminates ambiguity in identical table names in a SQL statement.  For example, the following QueryExpression would fail during execution as the database engine cannot process the SQL statement with two tables with the same name of *Person*:

```c#
IList<dynamic> persons = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        sec.Person.SocialSecurityNumber
    )
    .From(dbo.Person)
    .InnerJoin(sec.Person).On(dbo.Person.Id == sec.Person.Id)
    .Execute();
```

Execution of this would cause the following runtime exception during execution of the SQL statement:  ```System.Data.SqlClient.SqlException : The objects "sec.Person" and "dbo.Person" in the FROM clause have the same exposed names. Use correlation names to distinguish them.```

By aliasing one of the tables, the query will execute without exception:

```c#
IList<dynamic> persons = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        sec.Person.As("secure").SocialSecurityNumber // <- use table alias for sec.Person to retrieve column
    )
    .From(dbo.Person)
    .InnerJoin(sec.Person.As("secure")) // <- establish table alias for sec.Person
        .On(dbo.Person.Id == sec.Person.As("secure").Id)  // <- use table alias for sec.Person in join condition
    .Execute();
```
<details>
<summary>SQL statement</summary>

```sql
SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	[secure].[SSN] AS [SocialSecurityNumber]
FROM
	[dbo].[Person]
	INNER JOIN [sec].[Person] AS [secure] ON [dbo].[Person].[Id] = [secure].[Id]
;
```
</details>

The QueryExpression can be simplified by using a variable to reference the table alias (produces an identical SQL statement):
```c#
var secPerson = sec.Person.As("secure");

IList<dynamic> persons = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        secPerson.SocialSecurityNumber
    )
    .From(dbo.Person)
    .InnerJoin(secPerson).On(dbo.Person.Id == secPerson.Id)
    .Execute();
```
Another alternative is to use the ```dbex.Alias``` method to create an alias for the *sec.Person* table, and select the *SSN* field using the created alias:
```c#
IList<dynamic> persons = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        dbex.Alias<string?>("secPerson", "SSN")
    )
    .From(dbo.Person)
    .InnerJoin(sec.Person.As("secPerson")).On(dbo.Person.Id == dbex.Alias("secPerson", "Id"))
    .Execute();
```
If the **right-side** of the join condition creates the alias, a tuple can be used instead of the ```dbex.Alias``` method:
```c#
IList<dynamic> persons = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        dbex.Alias<string?>("secPerson", "SSN")
    )
    .From(dbo.Person)
    .InnerJoin(sec.Person.As("secPerson")).On(dbo.Person.Id == ("secPerson", "Id")) //<- using a tuple for the alias
    .Execute();
```
> When using the ```dbex.Alias``` utility method to select a field in a result set, the return type must be specified via the generic constraint.  The type specified determines the value converter that will be used when reading the field value from a data reader. *The type provided in the generic constraint should typically be the expected return type.*

In the following example, the scaffold generation specified the column values for *dbo.Purchase.PaymentMethodType* should be converted to the Enum type ```PaymentMethodType```.  By using the generic type ```string``` when selecting the field, the dynamic object type for the field ```PaymentMethodType``` is a ```string``` type, not a ```PaymentMethodType``` type.
```c#
dynamic? first_person = db.SelectOne(
    dbo.Person.Id,
    (dbo.Person.FirstName + " " + dbo.Person.LastName).As("FullName"),
    dbex.Alias<string?>("payment_type_counts", "PaymentMethodType") // <- use the registered value converter for type 'string'
)
.From(dbo.Person)
.InnerJoin(db.SelectMany(
        dbo.Purchase.PersonId,
        dbo.Purchase.PaymentMethodType
    ).From(dbo.Purchase)
    .GroupBy(
        dbo.Purchase.PersonId,
        dbo.Purchase.PaymentMethodType
    )
    .Having(
        db.fx.Count(dbo.Purchase.PaymentMethodType) > 1
    )
).As("payment_type_counts").On(dbo.Person.Id == ("payment_type_counts", "PersonId"))
.Execute();

//first_person.PaymentMethodType = "ACH"
//first_person.PaymentMethodType != PaymentMethodType.ACH
```

### Subquery Aliasing
When using subqueries, providing an alias for the subquery is required.  dbExpression supports the aliasing of subqueries to enable both simple and complex QueryExpressions. Let's look at the following (fairly) complex QueryExpression:

In the example below, ```dbex.Alias<int>("vips", "PurchaseCount")``` will attempt to convert the field to a type of ```int```.

```c#
int year = 2021;
int purchaseCount = 3;  //any person making 3 or more purchases in a calendar year are considered VIP customers

IList<dynamic> person_stats = db.SelectMany(
        dbo.Person.Id.As("PersonId"),
        (dbo.Person.FirstName + " " + dbo.Person.LastName).As("FullName"),
        dbex.Alias<int>("vips", "PurchaseCount"),
        dbex.Alias<int>("vips", "PurchaseYear")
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
            db.fx.Count(dbo.Purchase.Id) >= purchaseCount
            & db.fx.DatePart(DateParts.Year, dbo.Purchase.PurchaseDate) == year
        )
    ).As("vips").On(dbo.Person.Id == ("vips", "PersonId"))
    .OrderBy(
        dbo.Person.LastName,
        dbo.Person.FirstName,
        dbex.Alias("vips", "PurchaseYear"),
        dbex.Alias("vips", "PurchaseCount").Desc
    );

```
This query is retrieving a list of persons (customers) who have made 3 or more purchases in the year 2021 - these are considered "VIP" customers in this example.

The "outer" ```SelectMany```

```c#
...
    dbo.Person.Id.As("PersonId"),
    (dbo.Person.FirstName + " " + dbo.Person.LastName).As("FullName"),
    dbex.Alias<int>("vips", "PurchaseCount"),
    dbex.Alias<int>("vips", "PurchaseYear")
...
```

uses field aliasing to alias *Id* as *PersonId* and the concatenation of *FirstName* and *LastName* as *FullName*.  To return columns from the subquery, the use of the ```dbex.Alias``` utility method is required.

In the "first" ```INNER JOIN```, we join an aggregation query that gets a count of purchases by person by year.

```c#
...
    dbo.Purchase.PersonId,
    db.fx.DatePart(DateParts.Year, dbo.Purchase.PurchaseDate).As("PurchaseYear"),
    db.fx.Count(dbo.Purchase.Id).As("PurchaseCount")
...
```

The selected fields use field aliasing to alias columns in the SQL statement as *PurchaseYear* and *PurchaseCount*.  The subquery is aliased using ```As(alias)``` method to alias the subquery as *vips*.  The join condition between the "outer" query and the subquery uses the ```dbex.Alias``` utility method to ensure a valid ON condition:

```c#
...
    .As("vips").On(dbo.Person.Id == ("vips", "PersonId")) // <- using a tuple for the alias
...
```

The subquery alias of *vips* enables the aliasing of the subquery fields in the "outer" ```SelectMany```:

```c#
...
    dbex.Alias<int>("vips", "PurchaseCount"),
    dbex.Alias<int>("vips", "PurchaseYear")
...
```

The outer query is completed by ordering by *LastName* and *FirstName* ascending, and using the ```dbex.Alias``` utility method to order by the *PurchaseYear* virtual column ascending and the *PurchaseCount* virtual column descending:

```c#
...
    .OrderBy(
        dbo.Person.LastName,
        dbo.Person.FirstName,
        dbex.Alias("vips", "PurchaseYear"),
        dbex.Alias("vips", "PurchaseCount").Desc
    );
...
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[Id] AS [PersonId]
	,(([dbo].[Person].[FirstName] + @P1) + [dbo].[Person].[LastName]) AS [FullName]
	,[vips].[PurchaseYear]
	,[vips].[PurchaseCount]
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
			COUNT([dbo].[Purchase].[Id]) >= @P2
			AND
			DATEPART(year, [dbo].[Purchase].[PurchaseDate]) = @P3
	) AS [vips] ON [dbo].[Person].[Id] = [vips].[PersonId]
ORDER BY
	[dbo].[Person].[LastName] ASC
	,[dbo].[Person].[FirstName] ASC
	,[vips].[PurchaseYear] ASC
	,[vips].[PurchaseCount] DESC
;',N'@P1 char(1),@P2 int,@P3 int',@P1=' ',@P2=3,@P3=2019

```
</details>

### Composition With Other Elements
When using aliased fields with other elements like functions, you can use the ```dbex.Alias``` helper, but in most cases you can use a tuple representing the alias to improve readability.  Database functions accepting tuples that represent derived tables have been implemented as extension methods and are in a different namespace than the core methods of the database functions.  Use the namespaces ```HatTrick.DbEx.Sql.Expression.Alias``` and ```HatTrick.DbEx.MsSql.Expression.Alias``` to access database functions that accept tuples.  Implementation as extension methods was chosen as it is not common to use derived tables that require aliasing.  Having all of the methods signatures that accept tuples mixed in with the core method signatures heavily polluted the method overload list for some database functions.  So, using tuples for aliasing with functions is an "opt-in" feature via using statements.  

> Database functions accepting tuples that represent derived tables have been implemented as extension methods and are in a different namespace than the base methods of the database functions.  Use the namespaces ```HatTrick.DbEx.Sql.Expression.Alias``` and ```HatTrick.DbEx.MsSql.Expression.Alias``` to access method signatures for database functions that accept tuples.

The following example uses a tuple with the ```IsNull``` function:

```c#
IList<dynamic> address_stats = db.SelectMany(
        dbo.Person.FirstName,
        dbo.Person.LastName,
        db.fx.IsNull(("Address", "Type"), AddressType.Shipping).As("AddressType"),
        dbex.Alias<int>("Address", "Count")
    )
    .From(dbo.Person)
    .InnerJoin(
        db.SelectMany(
            dbo.PersonAddress.PersonId,
            dbo.Address.AddressType.As("Type"),
            db.fx.Count().As("Count")
        ).From(dbo.Address)
        .InnerJoin(dbo.PersonAddress).On(dbo.Address.Id == dbo.PersonAddress.AddressId)
        .GroupBy(
            dbo.PersonAddress.PersonId,
            dbo.Address.AddressType
        )
    ).As("Address").On(dbo.Person.Id == ("Address", "PersonId"))
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	ISNULL([Address].[Type], @P1) AS [AddressType],
	[Address].[Count]
FROM
	[dbo].[Person]
	INNER JOIN (
		SELECT
			[dbo].[Person_Address].[PersonId],
			[dbo].[Address].[AddressType] AS [Type],
			COUNT(@P2) AS [Count]
		FROM
			[dbo].[Address]
			INNER JOIN [dbo].[Person_Address] ON [dbo].[Address].[Id] = [dbo].[Person_Address].[AddressId]
		GROUP BY
			[dbo].[Person_Address].[PersonId],
			[dbo].[Address].[AddressType]
	) AS [Address] ON [dbo].[Person].[Id] = [Address].[PersonId]
;',N'@P1 bigint,@P2 char(1)',@P1=0,@P2='*'

```
</details>

The use of aliasing with the ```IsNull``` function above could have been specified using the ```dbex.Alias``` helper method:
```c#
//using dbex.Alias<AddressType> for specifying the aliased field
db.fx.IsNull(dbex.Alias<AddressType>("Address", "Type"), AddressType.Shipping).As("AddressType")

//using a tuple for specifying the aliased field
db.fx.IsNull(("Address", "Type"), AddressType.Shipping).As("AddressType")
```
The two are functionally equivalent and produce the same sql statement, but the later provides better readability.
