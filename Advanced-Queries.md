The topics in this section describe advanced usage scenarios for dbExpression.  Each example demonstrates the c# based dbExpression operation and the translated SQL equivalent that would be sent to the database server for processing.

See the [examples project](https://github.com/HatTrickLabs/db-ex/blob/release/0.7/samples/mssql/NetCoreConsoleApp/Examples/AdvancedExpressions) for the examples included below and additional examples demonstrating advanced usage of dbExpression.

## Joins
dbExpression supports the following join operations: 
* Left Join
* Right Join
* Inner Join
* Full Join

### Left Join
```c#
//select all people who do not have an address
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .LeftJoin(dbo.PersonAddress).On(dbo.PersonAddress.PersonId == dbo.Person.Id)
    .Where(dbo.PersonAddress.Id == DBNull.Value)
    .Execute();
```

<details>
<summary>Left Join SQL</summary>

```sql
SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	[dbo].[Person].[BirthDate],
	[dbo].[Person].[GenderType],
	[dbo].[Person].[CreditLimit],
	[dbo].[Person].[YearOfLastCreditLimitReview],
	[dbo].[Person].[RegistrationDate],
	[dbo].[Person].[LastLoginDate],
	[dbo].[Person].[DateCreated],
	[dbo].[Person].[DateUpdated]
FROM
	[dbo].[Person]
	LEFT JOIN [dbo].[Person_Address] ON [dbo].[Person_Address].[PersonId] = [dbo].[Person].[Id]
WHERE
	[dbo].[Person_Address].[Id] IS NULL;
```
</details>

---------------
<br/>


### Right Join
```c#
//get person credit limit info for people in zip 94043
var info = db.SelectMany(
    dbo.Person.Id,
    dbo.Person.FirstName,
    dbo.Person.LastName,
    dbo.Person.CreditLimit,
    dbo.Person.YearOfLastCreditLimitReview
).From(dbo.Address)
.RightJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
.RightJoin(dbo.Person).On(dbo.Person.Id == dbo.PersonAddress.PersonId)
.Where(dbo.Address.Zip == zip & dbo.Address.AddressType == AddressType.Billing)
.Execute();

return info;
```

<details>
<summary>Right Join SQL</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	[dbo].[Person].[CreditLimit],
	[dbo].[Person].[YearOfLastCreditLimitReview]
FROM
	[dbo].[Address]
	RIGHT JOIN [dbo].[Person_Address] ON [dbo].[Person_Address].[AddressId] = [dbo].[Address].[Id]
	RIGHT JOIN [dbo].[Person] ON [dbo].[Person].[Id] = [dbo].[Person_Address].[PersonId]
WHERE
	[dbo].[Address].[Zip] = @P1
	AND
	[dbo].[Address].[AddressType] = @P2;',N'@P1 varchar(10),@P2 int',@P1='94043',@P2=2
```
</details>

---------------
<br/>


### Inner Join
```c#
//select all address records for person with id equal 1
IList<Address> addresses = db.SelectMany<Address>()
    .From(dbo.Address)
    .InnerJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
    .Where(dbo.PersonAddress.PersonId == 1)
    .Execute();
```

<details>
<summary>Inner Join SQL</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Address].[Id],
	[dbo].[Address].[AddressType],
	[dbo].[Address].[Line1],
	[dbo].[Address].[Line2],
	[dbo].[Address].[City],
	[dbo].[Address].[State],
	[dbo].[Address].[Zip],
	[dbo].[Address].[DateCreated],
	[dbo].[Address].[DateUpdated]
FROM
	[dbo].[Address]
	INNER JOIN [dbo].[Person_Address] ON [dbo].[Person_Address].[AddressId] = [dbo].[Address].[Id]
WHERE
	[dbo].[Person_Address].[PersonId] = @P1;',N'@P1 int',@P1=1
```
</details>

---------------
<br/>


### Full Join
```c#
//select data set for people's purchases
var purchases = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        dbo.Purchase.OrderNumber,
        db.fx.IsNull(dbo.Purchase.TotalPurchaseAmount, 0.0).As("TotalPurchaseAmount")
    )
    .From(dbo.Person)
    .FullJoin(dbo.Purchase).On(dbo.Purchase.PersonId == dbo.Person.Id)
    .Execute();
```

<details>
<summary>Full Join SQL</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	[dbo].[Purchase].[OrderNumber],
	ISNULL([dbo].[Purchase].[TotalPurchaseAmount], @P1) AS [PurchaseAmount]
FROM
	[dbo].[Person]
	FULL JOIN [dbo].[Purchase] ON [dbo].[Purchase].[PersonId] = [dbo].[Person].[Id];',N'@P1 float',@P1=0
```
</details>

---------------
<br/>


### Cross Join
```c#
//select all 2 product combinations price totals
IList<double> prices = db.SelectMany(
        (dbo.Product.As("p1").Price + dbo.Product.As("p2").Price)
    )
    .From(dbo.Product.As("p1"))
    .CrossJoin(dbo.Product.As("p2"))
    .Execute();
```

<details>
<summary>Cross Join SQL</summary>

```sql
SELECT
	([p1].[Price] + [p2].[Price])
FROM
	[dbo].[Product] AS [p1]
	CROSS JOIN [dbo].[Product] AS [p2];
```
</details>

---------------
<br/>


## Order By
```c#
//select all people ordered by last name desc
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(dbo.Person.LastName.Desc)
    .Execute();
```

<details>
<summary></summary>

```sql
SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	[dbo].[Person].[BirthDate],
	[dbo].[Person].[GenderType],
	[dbo].[Person].[CreditLimit],
	[dbo].[Person].[YearOfLastCreditLimitReview],
	[dbo].[Person].[RegistrationDate],
	[dbo].[Person].[LastLoginDate],
	[dbo].[Person].[DateCreated],
	[dbo].[Person].[DateUpdated]
FROM
	[dbo].[Person]
ORDER BY
	[dbo].[Person].[LastName] DESC;
```
</details>

---------------
<br/>


## Group BY
```c#
//select unique last names ordered asc
IList<string> uniqueLastNames = db.SelectMany(dbo.Person.LastName)
    .From(dbo.Person)
    .GroupBy(dbo.Person.LastName)
    .OrderBy(dbo.Person.LastName.Asc)
    .Execute();
```

<details>
<summary></summary>

```sql
SELECT
	[dbo].[Person].[LastName]
FROM
	[dbo].[Person]
GROUP BY
	[dbo].[Person].[LastName]
ORDER BY
	[dbo].[Person].[LastName] ASC;
```
</details>

---------------
<br/>


## Top

```c#
//select the top 5 purchases by dollar amount
IList<Purchase> purchases = db.SelectMany<Purchase>()
    .Top(5)
    .From(dbo.Purchase)
    .OrderBy(dbo.Purchase.TotalPurchaseAmount.Desc)
    .Execute();
```

<details>
<summary>Top SQL</summary>

```sql
SELECT TOP(5)
	[dbo].[Purchase].[Id],
	[dbo].[Purchase].[PersonId],
	[dbo].[Purchase].[OrderNumber],
	[dbo].[Purchase].[TotalPurchaseQuantity],
	[dbo].[Purchase].[TotalPurchaseAmount],
	[dbo].[Purchase].[PurchaseDate],
	[dbo].[Purchase].[ShipDate],
	[dbo].[Purchase].[ExpectedDeliveryDate],
	[dbo].[Purchase].[TrackingIdentifier],
	[dbo].[Purchase].[PaymentMethodType],
	[dbo].[Purchase].[PaymentSourceType],
	[dbo].[Purchase].[DateCreated],
	[dbo].[Purchase].[DateUpdated]
FROM
	[dbo].[Purchase]
ORDER BY
	[dbo].[Purchase].[TotalPurchaseAmount] DESC;
```
</details>

---------------
<br/>


## Pagination with Offset and Limit
```c#
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(dbo.Person.DateCreated.Desc)
    .Offset(10)
    .Limit(10)
    .Execute();
```

<details>
<summary>Pagination with Offset and Limit SQL</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	[dbo].[Person].[BirthDate],
	[dbo].[Person].[GenderType],
	[dbo].[Person].[CreditLimit],
	[dbo].[Person].[YearOfLastCreditLimitReview],
	[dbo].[Person].[RegistrationDate],
	[dbo].[Person].[LastLoginDate],
	[dbo].[Person].[DateCreated],
	[dbo].[Person].[DateUpdated]
FROM
	[dbo].[Person]
ORDER BY
	[dbo].[Person].[DateCreated] DESC
	OFFSET @P1 ROWS
	FETCH NEXT @P2 ROWS ONLY;',N'@P1 int,@P2 int',@P1=10,@P2=10
```
</details>

---------------
<br/>


## Having Clause

```c#
var maxPurchases = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName, 
        dbo.Person.LastName,
        db.fx.Max(dbo.Purchase.TotalPurchaseAmount).As("MaxPurchaseAmt")
    )
    .From(dbo.Person)
    .InnerJoin(dbo.Purchase).On(dbo.Purchase.PersonId == dbo.Person.Id)
    .OrderBy(dbo.Person.LastName.Asc)
    .GroupBy(dbo.Person.Id, dbo.Person.FirstName, dbo.Person.LastName)
    .Having(db.fx.Max(dbo.Purchase.TotalPurchaseAmount) >= 18.00)
    .Execute();
```

<details>
<summary>Having Clause SQL</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	MAX([dbo].[Purchase].[TotalPurchaseAmount]) AS [MaxPurchaseAmt]
FROM
	[dbo].[Person]
	INNER JOIN [dbo].[Purchase] ON [dbo].[Purchase].[PersonId] = [dbo].[Person].[Id]
GROUP BY
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName]
HAVING
	MAX([dbo].[Purchase].[TotalPurchaseAmount]) >= @P1
ORDER BY
	[dbo].[Person].[LastName] ASC;',N'@P1 float',@P1=18
```

</details>
  
---------------
<br/>


## Arithmetic
dbExpression supports server side arithmetic for the following arithmetic operators: ```+```, ```-```, ```*```, ```/```, ```%```

```c#
//select the product info (inventory on hand, price of inventory and projected margin on sales)
var inventoryStats = db.SelectMany(
        dbo.Product.Id,
        dbo.Product.Name,
        dbo.Product.Quantity.As("QuantityOnHand"),
        (dbo.Product.Quantity * dbo.Product.Price).As("InventoryCost"),
        ((dbo.Product.Quantity * dbo.Product.ListPrice) - (dbo.Product.Quantity * dbo.Product.Price)).As("ProjectedMargin")
    )
    .From(dbo.Product)
    .Execute();
```

<details>
<summary>Arithmetic SQL</summary>

```sql
SELECT
	[dbo].[Product].[Id],
	[dbo].[Product].[Name],
	[dbo].[Product].[Quantity] AS [QuantityOnHand],
	([dbo].[Product].[Quantity] * [dbo].[Product].[Price]) AS [InventoryCost],
	(([dbo].[Product].[Quantity] * [dbo].[Product].[ListPrice]) - ([dbo].[Product].[Quantity] * [dbo].[Product].[Price])) AS [ProjectedMargin]
FROM
	[dbo].[Product];
```
</details>
  
---------------
<br/>


## String Concatenation
```c#
//select person's full billing address 
string fullAddress = db.SelectOne(
        dbo.Address.Line1 + " " + dbo.Address.Line2
        + Environment.NewLine
        + dbo.Address.City + ", " + dbo.Address.State + " " + dbo.Address.Zip
    ).From(dbo.Address)
    .InnerJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
    .Where(dbo.PersonAddress.PersonId == 1 & dbo.Address.AddressType == AddressType.Billing)
    .Execute();
```

<details>
<summary></summary>

```sql
exec sp_executesql N'SELECT TOP(1)
	(((((((([dbo].[Address].[Line1] + @P1) + ISNULL([dbo].[Address].[Line2], @P2)) 
    + @P3) 
    + [dbo].[Address].[City]) + @P4) + [dbo].[Address].[State]) + @P5) + [dbo].[Address].[Zip])
FROM
	[dbo].[Address]
WHERE
	[dbo].[Address].[Id] = @P6;',
    N'@P1 char(1),@P2 char(1),@P3 char(2),@P4 char(2),@P5 char(1),@P6 int',@P1=' ',@P2=' ',@P3='
    ',@P4=', ',@P5=' ',@P6=10
```
</details>
  
---------------
<br/>


## General Functions
dbExpression currently supports the following general functions:

* Concat
* Coalesce
* IsNull
* Floor
* Ceiling
* Cast
* Current_Timestamp
* DateAdd
* DatePart
* DateDiff
* GetDate
* GetUtcDate
* SysDateTime
* SysDateTimeOffset
* SysUtcDateTime
* NewId

These functions are used in building expressions by using the special ```fx``` class, which is a member of the ```db``` database class. So, accessing the ```GetDate``` function is simply:
```db.fx.GetDate()```

```c#
//set year of last credit review equal current year
db.Update(
	    dbo.Person.YearOfLastCreditLimitReview.Set(
			db.fx.DatePart(DateParts.Year, db.fx.GetDate())
		)
	)
	.From(dbo.Person)
	.Where(dbo.Person.Id == 1)
	.Execute();

```

<details>
<summary>General Function SQL</summary>

```sql
exec sp_executesql N'UPDATE
	[dbo].[Person]
SET
	[YearOfLastCreditLimitReview] = DATEPART(year, GETDATE())
FROM
	[dbo].[Person]
WHERE
	[dbo].[Person].[Id] = @P1; 
SELECT @@ROWCOUNT;',N'@P1 int',@P1=4
```
</details>

---------------
<br/>


## Aggregate Functions
dbExpression currently supports the following aggregage functions:
* Sum
* Avg
* Min
* Max
* Count
* StDev
* StDevP
* Var
* VarP

These functions are used in building expressions by using the special ```fx``` class, which is a member of the ```db``` database class. So, accessing the ```Sum``` function is simply:
```db.fx.Sum(...)```

```c#
//select the avg total purchase amount
double avgSale = db.SelectOne(db.fx.Avg(dbo.Purchase.TotalPurchaseAmount))
    .From(dbo.Purchase)
    .Execute();
```
<details>
<summary>Aggregate Function SQL</summary>

```sql
SELECT TOP(1)
	AVG([dbo].[Purchase].[TotalPurchaseAmount])
FROM
	[dbo].[Purchase];
```
</details>

---------------
<br/>


## Table Aliasing
```c#
//table aliasing
var p1 = db.SelectOne(
        dbo.Person.As("p1").Id, 
        dbo.Person.As("p1").FirstName)
    .From(dbo.Person.As("p1"))
    .Where(dbo.Person.As("p1").Id == 1)
    .Execute();
```

<details>
<summary>Table Aliasing SQL</summary>

```sql
exec sp_executesql N'SELECT TOP(1)
	[p1].[Id],
	[p1].[FirstName]
FROM
	[dbo].[Person] AS [p1]
WHERE
	[p1].[Id] = @P1;',N'@P1 int',@P1=1
```
</details>
  
---------------
<br/>


## Column Aliasing
```c#
var result = db.SelectOne(
			dbo.Purchase.PersonId,
			dbo.Purchase.Id.As("PurchaseId"),
			dbo.Purchase.TotalPurchaseAmount.As("PurchaseAmount")
		)
	.From(dbo.Purchase)
	.Where(dbo.Purchase.PersonId == 9)
	.Execute();
```

<details>
<summary>Column Aliasing SQL</summary>

```sql
exec sp_executesql N'SELECT TOP(1)
	[dbo].[Purchase].[PersonId],
	[dbo].[Purchase].[Id] AS [PurchaseId],
	[dbo].[Purchase].[TotalPurchaseAmount] AS [PurchaseAmount]
FROM
	[dbo].[Purchase]
WHERE
	[dbo].[Purchase].[PersonId] = @P1;',N'@P1 int',@P1=9
```
</details>
  
---------------
<br/>


## Subqueries

```c#
var vips = db.SelectMany(
	dbo.Person.Id, 
	dbo.Person.FirstName, 
	dbo.Person.LastName,
	dbex.Alias("t0", "TotalPurchase")
	)
.From(dbo.Person)
.InnerJoin(
	db.SelectMany(
		dbo.Purchase.PersonId,
		db.fx.Sum(dbo.Purchase.TotalPurchaseAmount).As("TotalPurchase")
		)
	.Top(100)
	.From(dbo.Purchase)
	.GroupBy(dbo.Purchase.PersonId)
	.Having(db.fx.Sum(dbo.Purchase.TotalPurchaseAmount) > 25)
	.OrderBy(db.fx.Sum(dbo.Purchase.TotalPurchaseAmount).Desc)
).As("t0")
.On(dbex.Alias("t0", "PersonId") == dbo.Person.Id)
.Execute();
```

<details>
<summary>Subquery SQL</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName],
	[t0].[TotalPurchase]
FROM
	[dbo].[Person]
	INNER JOIN (
		SELECT TOP(100)
			[dbo].[Purchase].[PersonId],
			SUM([dbo].[Purchase].[TotalPurchaseAmount]) AS [TotalPurchase]
		FROM
			[dbo].[Purchase]
		GROUP BY
			[dbo].[Purchase].[PersonId]
		HAVING
			SUM([dbo].[Purchase].[TotalPurchaseAmount]) > @P1
		ORDER BY
			SUM([dbo].[Purchase].[TotalPurchaseAmount]) DESC
	) AS [t0] ON [t0].[PersonId] = [dbo].[Person].[Id];',N'@P1 float',@P1=25
```
</details>
  
---------------
<br/>

