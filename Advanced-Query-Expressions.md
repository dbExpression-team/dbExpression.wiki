This section describes advanced usage scenarios of dbExpression.  Each example demonstrates the c# based dbExpression operation and the assembled SQL statement that would be sent to the database server for processing.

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
<summary>Left Join SQL Statement</summary>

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
```

<details>
<summary>Right Join SQL Statement</summary>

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
<summary>Inner Join SQL Statement</summary>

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
<summary>Full Join SQL Statement</summary>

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
<summary>Cross Join SQL Statement</summary>

```sql
SELECT
    ([p1].[Price] + [p2].[Price])
FROM
    [dbo].[Product] AS [p1]
    CROSS JOIN [dbo].[Product] AS [p2];
```
</details>

## Order By
```c#
//select all people ordered by last name desc
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(dbo.Person.LastName.Desc)
    .Execute();
```

<details>
<summary>Order By SQL Statement</summary>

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

## Group By
```c#
//select unique last names ordered asc
IList<string> uniqueLastNames = db.SelectMany(dbo.Person.LastName)
    .From(dbo.Person)
    .GroupBy(dbo.Person.LastName)
    .OrderBy(dbo.Person.LastName.Asc)
    .Execute();
```

<details>
<summary>Group By SQL Statement</summary>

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
<summary>Having Clause SQL Statement</summary>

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

## In Clause

```c#
//select records where the value matches one of the items in the list
IList<Purchase> purchases = db.SelectMany<Purchase>()
    .From(dbo.Purchase)
    .Where(
        dbo.Purchase.PaymentMethodType.In(PaymentMethodType.CreditCard, PaymentMethodType.ACH, PaymentMethodType.PayPal)
    )
    .Execute();
```

<details>
<summary>In Clause SQL Statement</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Purchase].[Id]
	,[dbo].[Purchase].[PersonId]
	,[dbo].[Purchase].[OrderNumber]
	,[dbo].[Purchase].[TotalPurchaseQuantity]
	,[dbo].[Purchase].[TotalPurchaseAmount]
	,[dbo].[Purchase].[PurchaseDate]
	,[dbo].[Purchase].[ShipDate]
	,[dbo].[Purchase].[ExpectedDeliveryDate]
	,[dbo].[Purchase].[TrackingIdentifier]
	,[dbo].[Purchase].[PaymentMethodType]
	,[dbo].[Purchase].[PaymentSourceType]
	,[dbo].[Purchase].[DateCreated]
	,[dbo].[Purchase].[DateUpdated]
FROM
	[dbo].[Purchase]
WHERE
	[dbo].[Purchase].[PaymentMethodType] IN (@P1,@P2,@P3)
;',N'@P1 varchar(20),@P2 varchar(20),@P3 varchar(20)',@P1='CreditCard',@P2='ACH',@P3='PayPal'
```
</details>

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
<summary>Top SQL Statement</summary>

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

## Top with Distinct

```c#
//select the top 5 distinct persons by name
IList<Person> persons = db.SelectMany(
        dbo.Person.FirstName,
        dbo.Person.LastName
    )
    .Top(expected)
    .Distinct()
    .From(dbo.Person)
    .OrderBy(
        dbo.Person.LastName.Asc, 
        dbo.Person.FirstName.Asc
    )
    .Execute();
```

<details>
<summary>Top SQL Statement</summary>

```sql
SELECT DISTINCT TOP(5)
	[dbo].[Person].[FirstName]
	,[dbo].[Person].[LastName]
FROM
	[dbo].[Person]
ORDER BY
	[dbo].[Person].[LastName] ASC
	,[dbo].[Person].[FirstName] ASC
;
```
</details>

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
<summary>Pagination with Offset and Limit SQL Statement</summary>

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

## Arithmetic
dbExpression supports server side arithmetic for the following arithmetic operators: 
* addition (```+```)
* subtraction (```-```)
* multiplication (```*```)
* division (```/```)
* modulus (```%```)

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
<summary>Arithmetic SQL Statement</summary>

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

## String Concatenation
```c#
//select person's full billing address 
string fullAddress = db.SelectOne(
        dbo.Address.Line1 + " " + db.fx.IsNull(dbo.Address.Line2, " ")
        + Environment.NewLine
        + dbo.Address.City + ", " + dbo.Address.State + " " + dbo.Address.Zip
    ).From(dbo.Address)
    .InnerJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
    .Where(dbo.PersonAddress.PersonId == 1 & dbo.Address.AddressType == AddressType.Billing)
    .Execute();
```

<details>
<summary>String Concatenation SQL Statement</summary>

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

## General Functions

dbExpression currently supports the following general Microsoft SQL Server functions:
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

These functions can be used in building QueryExpressions by using ```fx```, a member of the ```db``` database accessor class. So, accessing the ```GetDate``` function is simply ```db.fx.GetDate()```.

> Use ```db.fx``` to access database functions

```c#
//set year of last credit review equal current year
db.Update(
        dbo.Person.YearOfLastCreditLimitReview.Set(
            db.fx.DatePart(DateParts.Year, db.fx.GetDate()) // <- use db.fx to access the DatePart function
        )
    )
    .From(dbo.Person)
    .Where(dbo.Person.Id == 1)
    .Execute();

```

<details>
<summary>General Function SQL Statement</summary>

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

## Aggregate Functions

dbExpression currently supports the following aggregate functions:
* Sum
* Avg
* Min
* Max
* Count
* StDev
* StDevP
* Var
* VarP

These functions can be used in building QueryExpressions by using ```fx```, a member of the ```db``` database accessor class. So, accessing the ```Sum``` function is simply ```db.fx.Sum(...)```.

```c#
//select the avg total purchase amount
double avgSale = db.SelectOne(db.fx.Avg(dbo.Purchase.TotalPurchaseAmount))
    .From(dbo.Purchase)
    .Execute();
```
<details>
<summary>Aggregate Function SQL Statement</summary>

```sql
SELECT TOP(1)
	AVG([dbo].[Purchase].[TotalPurchaseAmount])
FROM
	[dbo].[Purchase];
```
</details>

## Subqueries

dbExpression supports subqueries in QueryExpressions.  The general form of subqueries in a JOIN condition:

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
<summary>Subquery SQL statement</summary>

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

Subqueries are discussed in more detail in [Subquery Aliasing](Aliasing#subquery-aliasing)

## Null Handling
With dbExpression, use the ```System.DBNull``` type instead of ```null``` in most cases.  This is because to the CLR, ```null``` can be just about anything, from any object to any nullable primitive.  For example, the following QueryExpression will not compile as the right side of the equality can be just about anything, and dbExpression constrains what is accepted to ensure valid SQL statements.

```c#
db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.LastLoginDate == null).Execute();
//generates the following compile error:
//CS0034 Operator '==' is ambiguous on operands of type 'PersonEntity.LastLoginDateField' and '<null>'
```
> It is *preferable* to use ```DBNull.Value``` instead of "```null```" (or a cast operation to "```null```".  In some cases, there is no choice but to use ```DBNull.Value```, the compiler will indicate when.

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

## Multiple Schemas

dbExpression supports QueryExpressions using more than one schema when your database contains multiple schemas.  For example, the following QueryExpression uses fields from the 'dbo' and 'sec' schema:
```c#
IList<dynamic> purchases = db.SelectMany(
        sec.Person.Id,
        sec.Person.SocialSecurityNumber,            
        dbo.Purchase.PurchaseDate,
        dbo.Purchase.OrderNumber,
        dbo.Purchase.TotalPurchaseAmount
    )
    .From(sec.Person)
    .InnerJoin(dbo.Purchase).On(sec.Person.Id == dbo.Purchase.PersonId)
    .Execute();
```
<details>
<summary>SQL statement</summary>

```sql
SELECT
	[sec].[Person].[Id]
	,[sec].[Person].[SSN] AS [SocialSecurityNumber]
	,[dbo].[Purchase].[PurchaseDate]
	,[dbo].[Purchase].[OrderNumber]
	,[dbo].[Purchase].[TotalPurchaseAmount]
FROM
	[sec].[Person]
	INNER JOIN [dbo].[Purchase] ON [sec].[Person].[Id] = [dbo].[Purchase].[PersonId]
;
```
</details>

## Multiple Databases
Using multiple databases with dbExpression in a single code file is completely feasible.  There is nothing inherent to dbExpresssion that precludes the use of multiple databases.  However, namespace collisions are likely.  This is because (*by default*) scaffolding produces a database accessor named ```db``` to use to fluently build QueryExpressions.  If you have scaffolded more than one database, both databases will expose a ```db``` entry point for fluently building QueryExpressions.  The .NET compiler will not understand how to handle ```db``` originating from two distinct namespaces.  There are two solutions:
* *using alias directive(s)* at the top of any file that uses two or more databases
* Apply overrides to scaffolding to generate a different database accessor names, database names, and/or schema names for one (or more) of the databases.  This is global in nature, it is highly recommended this decision is made prior to authoring a lot of QueryExpressions using ```db```.  If you are using dbExpression to migrate data from one database to another where the schema (and/or database names) are identical, this is the viable solution.

### Using Alias Directive
For example, given two databases that have been scaffolded with ```rootNamespace``` values 'ACME.Customer' and 'ACME.Sales' ([see scaffold generation](Advanced-Scaffold-Generation#root-namespace)).  When scaffolded using the dbExpression CLI tool, both of these will contain a ```db``` class (```ACME.Customer.DataService.db``` and ```ACME.Sales.DataService.db```).  To use both of these in a single file and remove ambiguity to the compiler, add a *using alias directive* to the top of the file for each database accessor:

```c#
...
using ACME.Customer.DataService;
using ACME.Customer.dboData;
using ACME.Sales.DataService;
using ACME.Sales.dboData;
...

using customer_db = ACME.Customer.DataService.db; // <- using alias directive for 'Customer' database accessor
using sales_db = ACME.Sales.DataService.db; // <- using alias directive for 'Sales' database accessor

namespace ACME.CRM
{
    public (Customer, IList<Orders>) GetOrdersByCustomerId(int customerId)
    {
        Customer customer = customer_db.SelectMany<Customer>()  // <- 'customer_db' instead of 'db'
            .From(customer_db.dbo.Customer)  // <- qualify 'dbo' with the database accessor, 'customer_db'
            .Where(customer_db.dbo.Customer.Id == customerId)  // <- qualify 'dbo' with the database accessor, 'customer_db'
            .Execute();
            
        IList<Order> orders = sales_db.SelectMany<Order>())  // <- 'sales_db' instead of 'db'
            .From(sales_db.dbo.Order)  // <- qualify 'dbo' with the database accessor, 'sales_db'
            .Where(sales_db.dbo.Order.CustomerIdentifier == customer.Identifier)  // <- qualify 'dbo' with the database accessor, 'sales_db'
            .Execute();
            
        return (customer, orders);
    }
}
```

### Using Scaffolding Overrides
