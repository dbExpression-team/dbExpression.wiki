This section covers advanced topics of dbExpression QueryExpressions.  Advanced topics include:
* [Arithmetic](#arithmetic)
* [String Concatenation](#string-concatenation)
* [Database Functions](#database-functions)
* [Aggregate Database Functions](#aggregate-database-functions)
* [Subqueries](#subqueries)
* [Views](#views)
* [Null Handling](#null-handling)
* [Using Enums](#using-enums)
* [Multiple Schemas](#multiple-schemas)
* [Multiple Databases](#multiple-databases)

Examples in this section demonstrate the C# QueryExpression and the SQL statement assembled and sent to the database server for processing. See the sample [console application](https://github.com/HatTrickLabs/dbExpression/tree/master/samples/mssql/NetCoreConsoleApp) for these and additional examples demonstrating advanced queries.

## Arithmetic
Arithmetic expressions are used to specify arithmetic calculations that are performed by the database engine - not in compiled code.  Arithmetic expressions are created by using one of the following operators between two (or more) expression elements and/or literal values:

| Operator | Description                |
|:--------:|----------------------------|
|   +      | Addition                   |
|   -      | Subtraction                |
|   *      | Multiplication             |
|   /      | Division                   |
|   %      | Modulus                    |

```c#
//double field expression subtracted from a double field expression
dbo.Product.ListPrice - dbo.Product.Price
 ```
The left argument in the expression above is a field expression, the right argument is another field expression.  Arithmetic can be performed on field expressions, the result of any other expression composition, or any CLR literal - provided the data types can be used together for arithmetic.  For example, the following is not a valid arithmetic expression:
```c#
//double field expression multiplied by a string field expression
dbo.Purchase.TotalPurchaseAmount * dbo.Person.FirstName
```
This would cause a compilation error:  ```CS0019 Operator '*' cannot be applied to operands of type 'PurchaseEntity.TotalPurchaseAmountField' and 'PersonEntity.FirstNameField'```

The following demonstrate arithmetic expressions using different types of arithmetic operators:
```c#
//double field expression divided by literal value
dbo.Purchase.TotalPurchaseAmount / 2

//double field expression multiplied by an int field expression
dbo.Product.Price * dbo.Product.Quantity

//decimal function expression multiplied by decimal function expression
db.fx.IsNull(dbo.Product.Height, 0) * db.fx.IsNull(dbo.Product.Width, 0)

//decimal function expressions multiplied
db.fx.IsNull(dbo.Product.Height, 0) * db.fx.IsNull(dbo.Product.Width, 0) * db.fx.IsNull(dbo.Product.Depth, 0)
```

An example QueryExpression using arithmetic expressions to select data calculated by the database engine:
```c#
//select the product info (inventory on hand, price of inventory and projected margin on sales)
IList<dynamic> inventoryStats = db.SelectMany(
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
<summary>SQL statement</summary>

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

Arithmetic expressions are also useful for filtering data retrieved from the database, see [Filters](Filters) for using arithmetic expressions in Where (and other) clauses.

## String Concatenation
```c#
//select person's full billing address 
string? fullAddress = db.SelectOne(
        dbo.Address.Line1 + " " + db.fx.IsNull(dbo.Address.Line2, " ")
        + Environment.NewLine
        + dbo.Address.City + ", " + dbo.Address.State + " " + dbo.Address.Zip
    ).From(dbo.Address)
    .InnerJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
    .Where(dbo.PersonAddress.PersonId == 1 & dbo.Address.AddressType == AddressType.Billing)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT TOP(1)
	([dbo].[Address].[Line1] + @P1 + ISNULL([dbo].[Address].[Line2], @P2) + @P3 + [dbo].[Address].[City] + @P4 + [dbo].[Address].[State] + @P5 + [dbo].[Address].[Zip])
FROM
	[dbo].[Address]
	INNER JOIN [dbo].[Person_Address] ON [dbo].[Person_Address].[AddressId] = [dbo].[Address].[Id]
WHERE
	[dbo].[Person_Address].[PersonId] = @P6
	AND
	[dbo].[Address].[AddressType] = @P7;',N'@P1 char(1),@P2 char(1),@P3 char(2),@P4 char(2),@P5 char(1),@P6 int,@P7 int',@P1=' ',@P2=' ',@P3='
',@P4=', ',@P5=' ',@P6=1,@P7=2
```
</details>

String concatenation can also be accomplished using the ```Concat``` database function.

## Database Functions

dbExpression currently supports the following database functions in QueryExpressions:
* Concat
* Coalesce
* [Trim](#trim-database-function)
* RTrim
* LTrim
* [Len](#len-database-function)
* [PatIndex](#patindex-database-function)
* [CharIndex](#charindex-database-function)
* Left
* Right
* Substring
* Replace
* IsNull
* Abs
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
* Round

These functions can be used in building QueryExpressions by using ```fx```, a member of the ```db``` database accessor class (or the name of the property representing the database injected using dependency injection). So, accessing the ```GetDate``` function is simply ```db.fx.GetDate()```.

> Use the ```fx``` property of the database accessor to use database functions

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
<summary>SQL statement</summary>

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

### Trim Database Function
Microsoft Sql Server natively supports the ```Trim``` function from versions 2017 forward.  Prior to version 2017, Microsoft Sql Server only supported the ```LTrim``` and ```RTrim``` functions.  Using a combination of these two is effectively the same as ```Trim```.  When dbExpression is configured for a runtime version prior to 2017, **dbExpression will translate any use of the ```Trim``` function to a combination of ```LTrim``` and ```RTrim```**.

Version 2017 forward:
```c#
//select some combination of address fields
IList<string> addresses = db.SelectMany(
        db.fx.Trim(dbo.Address.Line1 + " " + db.fx.IsNull(dbo.Address.Line2, "") + " " + dbo.Address.City)
    ).From(dbo.Address)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
	TRIM(([dbo].[Address].[Line1] + @P1 + ISNULL([dbo].[Address].[Line2], @P2) + @P3 + [dbo].[Address].[City]))
FROM
	[dbo].[Address];',N'@P1 char(1),@P2 varchar(1),@P3 char(1)',@P1=' ',@P2='',@P3=' '
```
</details>

Prior to version 2017:
```c#
//select some combination of address fields (same as previous example)
IList<string> addresses = db.SelectMany(
        db.fx.Trim(dbo.Address.Line1 + " " + db.fx.IsNull(dbo.Address.Line2, "") + " " + dbo.Address.City)
    ).From(dbo.Address)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
	LTRIM(RTRIM(([dbo].[Address].[Line1] + @P1 + ISNULL([dbo].[Address].[Line2], @P2) + @P3 + [dbo].[Address].[City])))
FROM
	[dbo].[Address];',N'@P1 char(1),@P2 varchar(1),@P3 char(1)',@P1=' ',@P2='',@P3=' '
```
</details>

### Len Database Function
Microsoft Sql Server returns ```bigint``` if expression is of the ```varchar(max)```, ```nvarchar(max)``` or ```varbinary(max)``` data types; otherwise, ```int```.  dbExpression generally maps these to CLR types ```long``` and ```int``` respectively.  As the dbExpression implementation for ```Len``` works with the CLR type ```string``` (values and expressions), there is no way to effect a different return type based on the length of the provided ```string``` (value or expression).  Therefore, ```Len``` in dbExpression *always* returns ```long``` (or ```long?``` for expressions that reference a nullable column/value).

```c#
//select all persons with full name longer than 10 characters
IList<Person> persons = db.SelectMany<Person>()
    .From(dbo.Person)
    .Where(db.fx.Len(dbo.Person.FirstName + " " + dbo.Person.LastName) > 10)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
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
	LEN((([dbo].[Person].[FirstName] + @P1) + [dbo].[Person].[LastName])) > @P2;',N'@P1 char(1),@P2 bigint',@P1=' ',@P2=10
```
</details>

### PatIndex Database Function
Microsoft Sql Server returns ```bigint``` if expression is of the ```varchar(max)``` or ```nvarchar(max)``` data types; otherwise, ```int```.  dbExpression generally maps these to CLR types ```long``` and ```int``` respectively.  As the dbExpression implementation for ```PatIndex``` works with the CLR type ```string``` (values and expressions), there is no way to effect a different return type based on the length of the provided ```string``` (value or expression) for the ```element``` method parameter.  Therefore, ```PatIndex``` in dbExpression *always* returns ```long``` (or ```long?``` for expressions that reference a nullable column/value).

```c#
//select all persons whose name starts with the letter 'K'
IList<Person> persons = db.SelectMany<Person>()
    .From(dbo.Person)
    .Where(db.fx.PatIndex("K%", dbo.Person.FirstName) == 1)
    .Execute();
```

<details>
<summary>SQL statement</summary>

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
WHERE
	PATINDEX(@P1, [dbo].[Person].[FirstName]) = @P2;',N'@P1 char(2),@P2 bigint',@P1='K%',@P2=1'
```
</details>

### CharIndex Database Function
Microsoft Sql Server returns ```bigint``` if expression is of the ```varchar(max)```, ```varbinary(max)```, or ```nvarchar(max)``` data types; otherwise, ```int```.  dbExpression generally maps these to CLR types ```long``` and ```int``` respectively.  As the dbExpression implementation for ```CharIndex``` works with the CLR type ```string``` (values and expressions), there is no way to effect a different return type based on the length of the provided ```string``` (value or expression) for the ```element``` method parameter.  Therefore, ```CharIndex``` in dbExpression *always* returns ```long``` or ```long?```.

```c#
//select all persons whose name starts with the letter 'K'
IList<Person> persons = db.SelectMany<Person>()
    .From(dbo.Person)
    .Where(db.fx.CharIndex("K", dbo.Person.FirstName) == 1)
    .Execute();
```

<details>
<summary>SQL statement</summary>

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
WHERE
	CHARINDEX(@P1, [dbo].[Person].[FirstName]) = @P2;',N'@P1 char(2),@P2 bigint',@P1='K',@P2=1'
```
</details>

## Aggregate Database Functions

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

These functions can be used in building QueryExpressions by using ```fx```. So, accessing the ```Sum``` function is simply ```db.fx.Sum(...)```.

```c#
//select the avg total purchase amount
double avgSale = db.SelectOne(db.fx.Avg(dbo.Purchase.TotalPurchaseAmount))
    .From(dbo.Purchase)
    .Execute();
```
<details>
<summary>SQL statement</summary>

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
IList<dynamic> vips = db.SelectMany(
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
<summary>SQL statement</summary>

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

Subqueries are discussed in more detail in [Subquery Aliasing](Aliasing#subquery-aliasing).

## Views
QueryExpressions can also be composed with database views.  Given the following QueryExpression which selects aggregated data for a person:
```c#
IList<dynamic> aggregates = db.SelectOne(
    dbo.Person.Id,
    db.fx.Sum(dbo.Purchase.TotalPurchaseAmount).As("TotalAmount"),
    db.fx.Count(dbo.Purchase.Id).As("TotalCount")
)
.From(dbo.Person)
.InnerJoin(dbo.Purchase).On(dbo.Purchase.PersonId == dbo.Person.Id)
.GroupBy(
    dbo.Person.Id
)
```

<details>
<summary>SQL statement</summary>

```sql
SELECT        
	[dbo].[Person].[Id], 
	SUM([dbo].[Purchase].[TotalPurchaseAmount]) AS [TotalAmount],
	COUNT([dbo].[Purchase].[Id]) AS [TotalCount]
FROM            
	[dbo].[Person] 
	INNER JOIN [dbo].[Purchase] ON [dbo].[Purchase].[PersonId] = [dbo].[Person].[Id]
GROUP BY 
	[dbo].[Person].[Id]
```
</details>

We can materialize this into a database view named *PersonTotalPurchasesView*:
```sql
CREATE VIEW [dbo].[PersonTotalPurchasesView]
AS
SELECT        
	[dbo].[Person].[Id], 
	SUM([dbo].[Purchase].[TotalPurchaseAmount]) AS [TotalAmount],
	COUNT([dbo].[Purchase].[Id]) AS [TotalCount]
FROM            
	[dbo].[Person] 
	INNER JOIN [dbo].[Purchase] ON [dbo].[Purchase].[PersonId] = [dbo].[Person].[Id]
GROUP BY 
	[dbo].[Person].[Id]

GO
```

Regenerating code using the dbExpression CLI tool (```dbex gen```), the code will now contain a database entity (POCO) named ```PersonTotalPurchasesView```, which can be used in any query operation that supports views.  For example, to retrieve view data for a single person:
```c#
//return a PersonTotalPurchasesView, where the person's id is 1.
PersonTotalPurchasesView person_total = db.SelectOne<PersonTotalPurchasesView>()
    .From(dbo.PersonTotalPurchasesView)
    .Where(dbo.PersonTotalPurchasesView.Id == 1)
    .Execute();
```
<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT TOP(1)
	[dbo].[PersonTotalPurchasesView].[Id],
	[dbo].[PersonTotalPurchasesView].[TotalAmount],
	[dbo].[PersonTotalPurchasesView].[TotalCount]
FROM
	[dbo].[PersonTotalPurchasesView]
WHERE
	[dbo].[PersonTotalPurchasesView].[Id] = @P1;',N'@P1 int',@P1=1
```
</details>

This returns an instance of ```PersonTotalPurchasesView``` with properties ```PersonId```, ```TotalAmount```, and ```TotalCount``` properties.

To retrieve view data for many:
```c#
//return a list of PersonTotalPurchasesView, where the list contains any person who has a sum of purchases exceeding $2,500.
IList<PersonTotalPurchasesView> people_totals = db.SelectMany<PersonTotalPurchasesView>()
    .From(dbo.PersonTotalPurchasesView)
    .Where(dbo.PersonTotalPurchasesView.TotalAmount > 2500)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[PersonTotalPurchasesView].[Id],
	[dbo].[PersonTotalPurchasesView].[TotalAmount],
	[dbo].[PersonTotalPurchasesView].[TotalCount]
FROM
	[dbo].[PersonTotalPurchasesView]
WHERE
	[dbo].[PersonTotalPurchasesView].[TotalAmount] > @P1;',N'@P1 money',@P1=$2500.0000
```
</details>

Using a view to update records:
```c#
//update any person's credit limit by 10% (rounding down to the nearest integer) who has spent more than $2,500 and a credit limit exists
int affectedCount = db.Update(
        dbo.Person.CreditLimit.Set(db.fx.Cast(db.fx.Floor(dbo.Person.CreditLimit * 1.1)).AsInt())
    )
    .From(dbo.Person)
    .InnerJoin(dbo.PersonTotalPurchasesView).On(dbo.Person.Id == dbo.PersonTotalPurchasesView.Id)
    .Where(dbo.PersonTotalPurchasesView.TotalAmount > 2500)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'UPDATE
	[dbo].[Person]
SET
	[CreditLimit] = CAST(FLOOR(([CreditLimit] * @P1)) AS Int)
FROM
	[dbo].[Person]
	INNER JOIN [dbo].[PersonTotalPurchasesView] ON [dbo].[Person].[Id] = [dbo].[PersonTotalPurchasesView].[Id]
WHERE
	[dbo].[PersonTotalPurchasesView].[TotalAmount] > @P2;
SELECT @@ROWCOUNT;',N'@P1 float,@P2 money',@P1=1.1000000000000001,@P2=$2500.0000
```
</details>

Using a view to delete records:
```c#
//delete persons who haven't made any purchases
int affectedCount = db.Delete()
    .From(dbo.Person)
    .LeftJoin(dbo.PersonTotalPurchasesView).On(dbo.Person.Id == dbo.PersonTotalPurchasesView.Id)
    .Where(dbo.PersonTotalPurchasesView.Id == dbex.Null)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
DELETE
	[dbo].[Person]
FROM
	[dbo].[Person]
	LEFT JOIN [dbo].[PersonTotalPurchasesView] ON [dbo].[Person].[Id] = [dbo].[PersonTotalPurchasesView].[Id]
WHERE
	[dbo].[PersonTotalPurchasesView].[Id] IS NULL;
SELECT @@ROWCOUNT;
```
</details>

## Null Handling
With dbExpression use the helper method ```dbex.Null``` [(See dbex)](dbex#null) instead of ```null```.  dbExpression requires clarity on types, therefore the use of ```null``` should be replaced with ```dbex.Null``` when it is expected to produce a SQL statement with a server side ```NULL```.  This is because to the CLR, ```null``` can be just about anything, from any object to any nullable primitive.  For example, the following QueryExpression will not compile as the right side of the equality can be just about anything, and dbExpression constrains what is accepted to ensure valid SQL statements.

```c#
db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.LastLoginDate == null)
    .Execute();
```

This would cause a compilation error:  ```CS0034 Operator '==' is ambiguous on operands of type 'PersonEntity.LastLoginDateField' and '<null>'```

> It is *preferable* to use ```dbex.Null``` instead of "```null```" (or a cast operation to "```null```").  In some cases, there is no choice but to use ```dbex.Null```, the compiler will indicate when.

 While you can cast a ```null``` as a specific type, it is *preferable* to use ```dbex.Null```.  The following expressions are both valid and produce identical SQL statements:

```c#
//it is known that the equality comparison is to a type of DateTime? as we are casting a CLR null to DateTime?
db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.LastLoginDate == (DateTime?)null)
    .Execute();

//equality comparison to a NullElement provided by dbex.Null, which is fully understood by dbExpression
db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.LastLoginDate == dbex.Null)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
SELECT TOP(1)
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
WHERE
	[dbo].[Person].[LastLoginDate] IS NULL;
```
</details>

## Using Enums
Enums are fully supported in dbExpression with the appropriate scaffold and runtime configuration (see [Advanced Runtime Configuration](Advanced-Runtime-Configuration#enum-configuration) and [Enums](enums)).

Using enums in QueryExpressions is like using any other data type.  In the sample [console application](https://github.com/HatTrickLabs/dbExpression/blob/master/samples/mssql/NetCoreConsoleApp/Data/_TypeCode.cs),  we have a few enums defined, let's look at one of these, ```AddressType```:
```c#
public enum AddressType : int
{
    [Display(Name = "Shipping", Description = "Shipping Address")]
    Shipping = 0,
    [Display(Name = "Mailing", Description = "Mailing Address")]
    Mailing = 1,
    [Display(Name = "Billing", Description = "Billing Address")]
    Billing = 2,
}
```

Some examples of how to use enums in QueryExpressions, starting with a few SELECT operations using the ```AddressType``` enum:

```c#
IList<Address> billing_addresses = db.SelectMany<Address>()
    .From(dbo.Address)
    .Where(dbo.Address.AddressType == AddressType.Billing)
    .Execute();
```

<details>
<summary>SQL statement</summary>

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
WHERE
	[dbo].[Address].[AddressType] = @P1;',N'@P1 int',@P1=2
```
</details>

With an ```In``` clause:
```c#
IList<Address> billing_and_mailing_addresses = db.SelectMany<Address>()
    .From(dbo.Address)
    .Where(dbo.Address.AddressType.In(AddressType.Billing, AddressType.Mailing))
    .Execute();
```
<details>
<summary>SQL statement</summary>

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
WHERE
	[dbo].[Address].[AddressType] IN (@P1,@P2);',N'@P1 int,@P2 int',@P1=2,@P2=1
```
</details>

In a ```GroupBy``` clause:
```c#
IList<dynamic> count_by_address_type = db.SelectMany(
        dbo.Address.AddressType,
        db.fx.Count(dbo.Address.Id).As("AddressCount")
    )
    .From(dbo.Address)
    .GroupBy(dbo.Address.AddressType)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
SELECT
	[dbo].[Address].[AddressType]
	,COUNT([dbo].[Address].[Id]) AS [AddressCount]
FROM
	[dbo].[Address]
GROUP BY
	[dbo].[Address].[AddressType];
```
</details>

In an ```IsNull``` database function:
```c#
IList<AddressType> address_types = db.SelectMany(
        db.fx.IsNull(dbo.Address.AddressType, AddressType.Billing)
    )
    .From(dbo.Address)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
	ISNULL([dbo].[Address].[AddressType], @P1)
FROM
	[dbo].[Address];',N'@P1 int',@P1=2
```
</details>

Using the ```AddressType``` enum in an UPDATE operation:
```c#
db.Update(
        dbo.Address.AddressType.Set(AddressType.Mailing)
    )
    .From(dbo.Address)
    .Where(dbo.Address.AddressType == dbex.Null)
    .Execute();
```                

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'UPDATE
	[dbo].[Address]
SET
	[AddressType] = @P1
FROM
	[dbo].[Address]
WHERE
	[dbo].[Address].[AddressType] IS NULL;
SELECT @@ROWCOUNT;',N'@P1 int',@P1=1
```
</details>

Let's look at another enum from the sample [console application](https://github.com/HatTrickLabs/dbExpression/blob/master/samples/mssql/NetCoreConsoleApp/Data/_TypeCode.cs), ```PaymentMethodType```:
```c#
public enum PaymentMethodType : int
{
	[Display(Name = "Credit Card", Description = "Credit Card")]
	CreditCard = 1,
	[Display(Name = "ACH", Description = "ACH")]
	ACH = 2,
	[Display(Name = "Pay Pal", Description = "Pay Pal")]
	PayPal = 3
}
```
  
This enum has been configured (in scaffolding configuration) similar to configuring the ```AddressType``` enum.  We have also indicated that we desire to persist the enum using it's string value as detailed in [Advanced Runtime Configuration](Advanced-Runtime-Configuration#enum-configuration).  The *PaymentMethodType* column in the *Purchase* table has a database type of *VARCHAR(20)*.  Using this in QueryExpressions is *exactly* the same as those persisted using their numeric value.  For example:

```c#
IList<Purchase> credit_card_purchases = db.SelectMany<Purchase>()
    .From(dbo.Purchase)
    .Where(dbo.Purchase.PaymentMethodType == PaymentMethodType.CreditCard)
    .Execute();
```

SQL statement

```sql
exec sp_executesql N'SELECT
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
WHERE
	[dbo].[Purchase].[PaymentMethodType] = @P1;',N'@P1 varchar(20)',@P1='CreditCard'
```

Note that in the SQL statement the parameter value (```@P1```) used in the where clause is the string value of the ```PaymentMethodType``` enum.

## Multiple Schemas

dbExpression supports QueryExpressions using more than one schema.  For example, the following QueryExpression uses fields from the *dbo* and *sec* schema:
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
	[sec].[Person].[Id],
	[sec].[Person].[SSN] AS [SocialSecurityNumber],
	[dbo].[Purchase].[PurchaseDate],
	[dbo].[Purchase].[OrderNumber],
	[dbo].[Purchase].[TotalPurchaseAmount]
FROM
	[sec].[Person]
	INNER JOIN [dbo].[Purchase] ON [sec].[Person].[Id] = [dbo].[Purchase].[PersonId];
```
</details>

## Multiple Databases

***This section applies when dbExpression is used in static mode.  This section is not applicable if you are using [Dependency Injection](Dependency-Injection)***.

Using multiple databases with dbExpression in a single code file is completely feasible - there is nothing inherent to dbExpresssion that precludes the use of multiple databases.  However, namespace collisions are likely.  This is because (*by default*) scaffolding produces a database accessor named ```db``` to use for fluently building QueryExpressions (unless overridden in scaffolding).  If you have scaffolded more than one database, both databases will expose a ```db``` entry point for fluently building QueryExpressions.  The .NET compiler will have ambiguity in the ```db``` originating from two different namespaces.  There are two solutions:
* *using alias directive(s)* at the top of any file that uses two or more databases
* Apply overrides to scaffolding to generate different database accessor names, database names, and/or schema names for one (or more) of the databases.  *This approach is global in nature*, it is highly recommended this decision is made prior to authoring a lot of QueryExpressions using ```db```.  If you are using dbExpression to migrate data from one database to another where the schema (and/or database names) are identical, this is the viable solution.

### Using Alias Directive
For example, given two databases that have been scaffolded with ```rootNamespace``` values 'ACME.Customer' and 'ACME.Sales' (see [Advanced Scaffold Generation](Advanced-Scaffold-Generation#root-namespace)).  When scaffolded using the dbExpression CLI tool, both of these will contain a ```db``` class (```ACME.Customer.DataService.db``` and ```ACME.Sales.DataService.db```).  To use both of these in a single file and remove ambiguity to the compiler, add a *using alias directive* to the top of the file for each database accessor:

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
    public class CustomerService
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
}
```

### Using Scaffolding Overrides
Continuing the "ACME" example from above, to disambiguate the ```db``` accessor from two different databases in a single code file, an alternative is to change the code through scaffolding.  In the configuration file used for scaffolding the *Customer* database (i.e. ```dbex.config.json```), ensure the following configuration:
```json
{
    ...
    "databaseAccessor": "customer_db"
    ...
    "overrides [...]"
}
```
Scaffold the code using the dbExpression CLI tool (```dbex gen```).

In the configuration file used for scaffolding the *Sales* database (i.e. ```dbex.config.json```), ensure the following configuration:
```json
{
    ...
    "databaseAccessor": "sales_db"
    ...
    "overrides [...]"
}
```
Scaffold the code using the dbExpression CLI tool (```dbex gen```).

Now, the same code sample above becomes:
```c#
...
using ACME.Customer.DataService;
using ACME.Customer.dboData;
using ACME.Sales.DataService;
using ACME.Sales.dboData;
...

namespace ACME.CRM
{
    public class CustomerService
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
}
```

The only difference is the removal of the *using alias directive(s)* at the top, as now the need for these are mitigated by the different database accessor names in the scaffold code.
