This section details how to fluently build strongly-typed QueryExpressions for execution against the target database using dbExpression.  Topics include:
* [Select](#select)
* [Update](#update)
* [Delete](#delete)
* [Insert](#insert)
* [Join Clause](#join-clause)
* [Order By Clause](#order-by-clause)
* [Group By Clause](#group-by-clause)
* [Having Clause](#having-clause)
* [In Clause](#in-clause)
* [Top](#top)
* [Offset and Limit (Pagination)](#offset-and-limit-pagination)
* [Union and Union All](#union-and-union-all)

Each example demonstrates the QueryExpression and the assembled SQL statement.

## Select
### Select One or Many Entities
Entities in dbExpression refer to the data package classes (POCOs) that are generated via the scaffolding process.  Data package classes are generated for all tables and views in the target database (by default).  The ```SelectOne``` query type returns a single entity (type defined by the provided generic parameter ```<T>```).  The ```SelectMany``` query type expects multiple results and returns an ```IList<T>```.  

> To ensure no additional data is buffered for the data reader beyond the single result that was intended, an explicit *TOP(1)* clause is appended to all SQL statements assembled using the ```SelectOne``` query type.

#### Select One Entity
To select a single entity, use the ```SelectOne``` query type (```db.SelectOne<T>```) when building a QueryExpression, where ```T``` is the entity type.
```c#
Person? person = db.SelectOne<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.Id == 1)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT TOP(1)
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
    [dbo].[Person].[Id] = @P1;',N'@P1 int',@P1=1
```
</details>

#### Select Many Entities
To select a list of entities, use the ```SelectMany``` query type (```db.SelectMany<T>```) when building a QueryExpression, where ```T``` is the entity type.
```c#
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .Where(dbo.Person.LastName == "Cartman")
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
    [dbo].[Person].[LastName] = @P1;',N'@P1 varchar(20)',@P1='Cartman'
```
</details>

### Select One or Many Scalar Values
Returning a single column value from a table or view is achieved by providing a single field expression (or any valid expression element) to the ```SelectOne``` or ```SelectMany``` method.  The result is a single ```T``` or an ```IList<T>``` where ```T``` is the .NET CLR type that maps to the SQL column type.

#### Select One Scalar Value
```c#
string? firstName = db.SelectOne(dbo.Person.FirstName)
    .From(dbo.Person)
    .Where(dbo.Person.Id == 1)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT TOP(1)
    [dbo].[Person].[FirstName]
FROM
    [dbo].[Person]
WHERE
    [dbo].[Person].[Id] = @P1;',N'@P1 int',@P1=1
```
</details>

#### Select Many Scalar Values
```c#
IList<string> firstNames = db.SelectMany(dbo.Person.FirstName)
    .From(dbo.Person)
    .Where(dbo.Person.LastName == "Cartman")
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
    [dbo].[Person].[FirstName]
FROM
    [dbo].[Person]
WHERE
    [dbo].[Person].[LastName] = @P1;',N'@P1 varchar(20)',@P1='Cartman'
```
</details>

### Select One or Many Dynamic Projections
*dynamic projection* describes a constructed QueryExpression resulting in the selection of more than one field for which no first class data package class exists.  Execution of the ```SelectOne``` or ```SelectMany``` query types results in ```dynamic``` or ```IList<dynamic>```.  Execution of the QueryExpression will create properties on each dynamic object that match the field names of the columns selected (*Id*, *FirstName*, *LastName*, etc.).

> Field names from resulting rowsets are used to create the properties on dynamic objects, so ensure field names (or aliased field names) are specified to create C# language supported property names. 

#### Select One Dynamic Projection
To select a single dynamic object, provide more than one field expression (or any other valid expression element) to the ```SelectOne``` method.
```c#
dynamic? record = db.SelectOne(
    	dbo.Person.Id, 
    	dbo.Person.FirstName, 
    	dbo.Person.LastName
    )
    .From(dbo.Person)
    .Where(dbo.Person.Id == 1)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT TOP(1)
    [dbo].[Person].[Id],
    [dbo].[Person].[FirstName],
    [dbo].[Person].[LastName]
FROM
    [dbo].[Person]
WHERE
    [dbo].[Person].[Id] = @P1;',N'@P1 int',@P1=1
```
</details>

#### Select Many Dynamic Projections
To select a list of dynamic objects, provide more than one field expression (or any other valid expression element) to the ```SelectMany``` method.
```c#
IList<dynamic> records = db.SelectMany(
        dbo.Person.Id, 
        dbo.Person.FirstName, 
        dbo.Person.LastName
    )
    .From(dbo.Person)
    .Where(dbo.Person.LastName == "Cartman")
    .Execute();	
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
    [dbo].[Person].[Id],
    [dbo].[Person].[FirstName],
    [dbo].[Person].[LastName]
FROM
    [dbo].[Person]
WHERE
    [dbo].[Person].[LastName] = @P1;',N'@P1 varchar(20)',@P1='Cartman'
```
</details>

## Update
dbExpression allows you to compose and execute direct updates against the target database.  Unlike some ORM frameworks, it's not standard or required to retrieve data in order to execute an update.  

To update a field value, use the ```Set``` method of the field expression. The following QueryExpression issues an update to the *Person* table where *Person.Id* is equal to the literal value ```1``` and sets that person's credit limit to the literal value ```25,000```.

```c#
int affected = db.Update(dbo.Person.CreditLimit.Set(25000))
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
    [CreditLimit] = @P1
FROM
    [dbo].[Person]
WHERE
    [dbo].[Person].[Id] = @P2;
SELECT @@ROWCOUNT;',N'@P1 int,@P2 int',@P1=25000,@P2=1
```
</details>

> Execution of an update QueryExpression returns the affected row count.  

It's also possible to perform arithmetic on the target database within the ```Set``` method; for example, if you needed to increase the list price of products in a specific category by n%, the adjustment is accomplished (without data retrieval) using server side arithmetic.

```c#
int affected = db.Update(
        dbo.Product.ListPrice.Set(dbo.Product.ListPrice * 1.1)
    )
    .From(dbo.Product)
    .Where(dbo.Product.ProductCategoryType == ProductCategoryType.Books)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'UPDATE
    [dbo].[Product]
SET
    [ListPrice] = ([ListPrice] * @P1)
FROM
    [dbo].[Product]
WHERE
    [dbo].[Product].[ProductCategoryType] = @P2;
SELECT @@ROWCOUNT;',N'@P1 float,@P2 int',@P1=1.1000000000000001,@P2=3
```
</details>

See [Advanced Queries (Arithmetic)](Advanced-Query-Expressions#arithmetic) section for more detail on using server side arithmetic.
  
## Delete
dbExpression allows you to compose and execute deletes against your target database without first retrieving affected records.  The following expression issues a delete to the *Purchase* table where *Purchase.Id* equals ```9```.

```c#
int affected = db.Delete()
    .From(dbo.Product)
    .Where(dbo.Product.Id == 9)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'DELETE
    [dbo].[Product]
FROM
    [dbo].[Product]
WHERE
    [dbo].[Product].[Id] = @P1;
SELECT @@ROWCOUNT;',N'@P1 int',@P1=9
```
</details>

> Execution of a delete QueryExpression returns the affected row count.

## Insert
An insert QueryExpression relies on the data packages generated via the scaffolding process.  In the example below, we set properties of the ```Person``` entity instance and pass it to the ```Insert``` method.  dbExpression handles the mapping and parameterization of the data and sends it to the target database as a *Merge* statement.  The *Merge* statement returns (as output) all the resulting columns, which are mapped back onto the person entity instance.  This process allows for the return of data created by your target database platform: columns with an identity specification, computed column values and columns with server side default constraints.

```c#
var charlie = new Person()
{
    FirstName = "Charlie",
    LastName = "Brown",
    BirthDate = new DateTime(1950, 10, 2),
    GenderType = GenderType.Male,
    CreditLimit = 45000,
    YearOfLastCreditLimitReview = 2021,
    RegistrationDate = DateTimeOffset.Now,
    LastLoginDate = null,
};
//The person table relies on an identity specification for the Id field (PK).  At this point, charlie.Id will be 0
//Person also contains a DateCreated column that is set via a server side default binding of: GETDATE()

db.Insert(charlie).Into(dbo.Person).Execute();

//after the insert is executed, charlie.Id will contain the identity generated on the database server
//charlie.DateCreated will contain the result of the default constraint applied to the column
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SET NOCOUNT ON;
MERGE [dbo].[Person] USING (
VALUES
	(@P1, @P2, @P3, @P4, @P5, @P6, @P7, @P8, 0)
) AS [__values] (
	[FirstName], 
	[LastName], 
	[BirthDate], 
	[GenderType], 
	[CreditLimit], 
	[YearOfLastCreditLimitReview], 
	[RegistrationDate], 
	[LastLoginDate], 
	[ordinal]
) ON 1 != 1
WHEN NOT MATCHED THEN
INSERT (
	[FirstName], 
	[LastName], 
	[BirthDate], 
	[GenderType], 
	[CreditLimit], 
	[YearOfLastCreditLimitReview], 
	[RegistrationDate], 
	[LastLoginDate]
) VALUES (
	[__values].[FirstName], 
	[__values].[LastName], 
	[__values].[BirthDate], 
	[__values].[GenderType], 
	[__values].[CreditLimit], 
	[__values].[YearOfLastCreditLimitReview], 
	[__values].[RegistrationDate], 
	[__values].[LastLoginDate]
)
OUTPUT
	__values.[ordinal], 
	INSERTED.[Id], 
	INSERTED.[FirstName], 
	INSERTED.[LastName], 
	INSERTED.[BirthDate], 
	INSERTED.[GenderType], 
	INSERTED.[CreditLimit], 
	INSERTED.[YearOfLastCreditLimitReview], 
	INSERTED.[RegistrationDate], 
	INSERTED.[LastLoginDate], 
	INSERTED.[DateCreated], 
	INSERTED.[DateUpdated];',
	N'@P1 varchar(20),@P2 varchar(20),@P3 date,@P4 int,@P5 int,@P6 int,@P7 datetimeoffset(7),
	@P8 datetimeoffset(7)',@P1='Charlie',@P2='Brown',@P3='1950-10-02',@P4=1,@P5=45000,@P6=2021,
	@P7=NULL,@P8=NULL
```
</details>

#### Insert a Record Batch
To insert a batch of records, use the ```InsertMany``` query type while building a QueryExpression.  ```InsertMany``` utilizes the same insert strategy as ```Insert``` described above.  Upon return from execution of the ```InsertMany```, all the supplied objects will have identity values, computed values and defaulted values.

```c#
var sally = new Person()
{
    FirstName = "Sally",
    LastName = "Brown",
    BirthDate = new DateTime(1959, 5, 26),
    GenderType = GenderType.Female,
    CreditLimit = 42000,
    YearOfLastCreditLimitReview = 2021,
    RegistrationDate = DateTimeOffset.Now,
    LastLoginDate = null,
};

var linus = new Person()
{
    FirstName = "Linus",
    LastName = "van Pelt",
    BirthDate = new DateTime(1952, 7, 14),
    GenderType = GenderType.Male,
    CreditLimit = 42000,
    YearOfLastCreditLimitReview = 2021,
    RegistrationDate = DateTimeOffset.Now,
    LastLoginDate = null,
};

var lucy = new Person()
{
    FirstName = "Lucy",
    LastName = "Van Pelt",
    BirthDate = new DateTime(1952, 3, 3),
    GenderType = GenderType.Female,
    CreditLimit = 42000,
    YearOfLastCreditLimitReview = 2021,
    RegistrationDate = DateTimeOffset.Now,
    LastLoginDate = null,
};

db.InsertMany(sally, linus, lucy).Into(dbo.Person).Execute();

//all properties based on identity column specifications, default constraints or computed columns 
//will be populated on execution.
```

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SET NOCOUNT ON;
MERGE [dbo].[Person] USING (
VALUES
	(@P1, @P2, @P3, @P4, @P5, @P6, @P7, NULL, 0), 
	(@P8, @P9, @P10, @P11, @P5, @P6, @P12, NULL, 1), 
	(@P13, @P14, @P15, @P16, @P5, @P6, @P17, NULL, 2)
) AS [__values] (
	[FirstName], 
	[LastName], 
	[BirthDate], 
	[GenderType], 
	[CreditLimit], 
	[YearOfLastCreditLimitReview], 
	[RegistrationDate], 
	[LastLoginDate], 
	[__ordinal]
) ON 1 != 1
WHEN NOT MATCHED THEN
INSERT (
	[FirstName], 
	[LastName], 
	[BirthDate], 
	[GenderType], 
	[CreditLimit], 
	[YearOfLastCreditLimitReview], 
	[RegistrationDate], 
	[LastLoginDate]
) VALUES (
	[__values].[FirstName], 
	[__values].[LastName], 
	[__values].[BirthDate], 
	[__values].[GenderType], 
	[__values].[CreditLimit], 
	[__values].[YearOfLastCreditLimitReview], 
	[__values].[RegistrationDate], 
	[__values].[LastLoginDate]
)
OUTPUT
	[__values].[__ordinal], 
	[inserted].[Id], 
	[inserted].[FirstName], 
	[inserted].[LastName], 
	[inserted].[BirthDate], 
	[inserted].[GenderType], 
	[inserted].[CreditLimit], 
	[inserted].[YearOfLastCreditLimitReview], 
	[inserted].[RegistrationDate], 
	[inserted].[LastLoginDate], 
	[inserted].[DateCreated], 
	[inserted].[DateUpdated];',N'@P1 varchar(20),@P2 varchar(20),@P3 date,@P4 int,@P5 int,@P6 int,@P7 datetimeoffset(7),@P8 varchar(20),@P9 varchar(20),@P10 date,@P11 int,@P12 datetimeoffset(7),@P13 varchar(20),@P14 varchar(20),@P15 date,@P16 int,@P17 datetimeoffset(7)',@P1='Sally',@P2='Brown',@P3='1959-05-26',@P4=2,@P5=42000,@P6=2021,@P7='2022-06-10 10:23:59.1748700 -05:00',@P8='Linus',@P9='van Pelt',@P10='1952-07-14',@P11=1,@P12='2022-06-10 10:23:59.1750456 -05:00',@P13='Lucy',@P14='Van Pelt',@P15='1952-03-03',@P16=2,@P17='2022-06-10 10:23:59.1750510 -05:00'
```
</details>

## Join Clause
dbExpression supports the following join types in QueryExpressions: 
* Left Join
* Right Join
* Inner Join
* Full Join
* Cross Join

### Left Join
```c#
//select all people who do not have an address
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .LeftJoin(dbo.PersonAddress).On(dbo.PersonAddress.PersonId == dbo.Person.Id)
    .Where(dbo.PersonAddress.Id == dbex.Null)
    .Execute();
```

<details>
<summary>SQL statement</summary>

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
IList<dynamic> info = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        dbo.Person.CreditLimit,
        dbo.Person.YearOfLastCreditLimitReview
    )
    .From(dbo.Address)
    .RightJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
    .RightJoin(dbo.Person).On(dbo.Person.Id == dbo.PersonAddress.PersonId)
    .Where(dbo.Address.Zip == zip & dbo.Address.AddressType == AddressType.Billing)
    .Execute();
```

<details>
<summary>SQL statement</summary>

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
	INNER JOIN [dbo].[Person_Address] ON [dbo].[Person_Address].[AddressId] = [dbo].[Address].[Id]
WHERE
	[dbo].[Person_Address].[PersonId] = @P1;',N'@P1 int',@P1=1
```
</details>

### Full Join
```c#
//select data set for people's purchases
IList<dynamic> purchases = db.SelectMany(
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
<summary>SQL statement</summary>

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
//select all product combinations price totals
IList<double> prices = db.SelectMany(
        (dbo.Product.As("p1").Price + dbo.Product.As("p2").Price)
    )
    .From(dbo.Product.As("p1"))
    .CrossJoin(dbo.Product.As("p2"))
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
SELECT
    ([p1].[Price] + [p2].[Price])
FROM
    [dbo].[Product] AS [p1]
    CROSS JOIN [dbo].[Product] AS [p2];
```
</details>

## Order By Clause
Results can be ordered either ascending or descending by using the ```Asc``` or ```Desc``` properties of a field expression (or any valid expression element).  When not provided, order defaults to ascending.  dbExpression supports ordering by any number of expression elements.
```c#
//select all people ordered by last name descending
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(dbo.Person.LastName.Desc)
    .Execute();
```

<details>
<summary>SQL statement</summary>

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

```c#
//select all people ordered by gender type ascending and last name ascending
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(
        dbo.Person.GenderType,
        dbo.Person.LastName
    )
    .Execute();
```

<details>
<summary>SQL statement</summary>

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
    [dbo].[Person].[GenderType] ASC,
    [dbo].[Person].[LastName] ASC;
```
</details>

## Group By Clause
Results can be grouped by using the ```GroupBy``` method while composing a QueryExpression. dbExpression supports grouping by any number of expression elements.

```c#
//select the count of records grouped by last name
IList<dynamic> averages = db.SelectMany(
        dbo.Person.LastName,
        db.fx.Count(dbo.Person.LastName).As("LastNameCount")
    )
    .From(dbo.Person)
    .GroupBy(dbo.Person.LastName)
    .Execute();
```

<details>
<summary>SQL statement</summary>

```sql
SELECT
	[dbo].[Person].[LastName],
	COUNT([dbo].[Person].[LastName]) AS [LastNameCount]
FROM
	[dbo].[Person]
GROUP BY
	[dbo].[Person].[LastName];
```
</details>

Group by is typically used with aggregation functions, but also works as a means to select distinct items.

```c#
//select unique last names ordered ascending
IList<string> uniqueLastNames = db.SelectMany(dbo.Person.LastName)
    .From(dbo.Person)
    .GroupBy(dbo.Person.LastName)
    .OrderBy(dbo.Person.LastName.Asc)
    .Execute();
```

<details>
<summary>SQL statement</summary>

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
Aggregated results can be filtered by using the ```Having``` method while composing a QueryExpression.
```c#
IList<dynamic> maxPurchases = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName, 
        dbo.Person.LastName,
        db.fx.Max(dbo.Purchase.TotalPurchaseAmount).As("MaxPurchaseAmt")
    )
    .From(dbo.Person)
    .InnerJoin(dbo.Purchase).On(dbo.Purchase.PersonId == dbo.Person.Id)
    .OrderBy(dbo.Person.LastName.Asc)
    .GroupBy(
	dbo.Person.Id, 
	dbo.Person.FirstName, 
	dbo.Person.LastName
    )
    .Having(
	db.fx.Max(dbo.Purchase.TotalPurchaseAmount) >= 18.00
    )
    .Execute();
```
<details>
<summary>SQL statement</summary>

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

The having clause is discussed in greater detail in [Filters](Filters).

## In Clause
Results can be filtered by using the ```In``` method of a field expression while composing a QueryExpression.
```c#
//select records where the value matches one of the items in the list
IList<Purchase> purchases = db.SelectMany<Purchase>()
    .From(dbo.Purchase)
    .Where(
        dbo.Purchase.PaymentMethodType.In(
            PaymentMethodType.CreditCard, 
            PaymentMethodType.ACH, 
            PaymentMethodType.PayPal
        )
    )
    .Execute();
```

<details>
<summary>SQL statement</summary>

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
	[dbo].[Purchase].[PaymentMethodType] IN (@P1,@P2,@P3)
;',N'@P1 varchar(20),@P2 varchar(20),@P3 varchar(20)',@P1='CreditCard',@P2='ACH',@P3='PayPal'
```

Note the above sql statement uses the string values of the enum values.  This is due to the settings provided in startup configuration that indicated the type ```PaymentMethodType``` should be persisted as it's string value (see [Enums](Enums) for more detail).
</details>


## Top
Use the ```Top``` method while composing a QueryExpression to limit the number of results affected/returned from execution.

```c#
//select the top 5 purchases by dollar amount
IList<Purchase> purchases = db.SelectMany<Purchase>()
    .Top(5)
    .From(dbo.Purchase)
    .OrderBy(dbo.Purchase.TotalPurchaseAmount.Desc)
    .Execute();
```

<details>
<summary>SQL statement</summary>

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

```Top``` can also be used in conjunction with the ```Distinct``` method.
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
<summary>SQL statement</summary>

```sql
SELECT DISTINCT TOP(5)
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName]
FROM
	[dbo].[Person]
ORDER BY
	[dbo].[Person].[LastName] ASC,
	[dbo].[Person].[FirstName] ASC
;
```
</details>

## Offset and Limit (Pagination)
Use the ```Offset``` and ```Limit``` methods while composing a QueryExpression to return a window of results from execution of a QueryExpression.
```c#
//skip the first 10 matched records, and only return 10 records
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(dbo.Person.DateCreated.Desc)
    .Offset(10)
    .Limit(10)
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
ORDER BY
    [dbo].[Person].[DateCreated] DESC
    OFFSET @P1 ROWS
    FETCH NEXT @P2 ROWS ONLY;',N'@P1 int,@P2 int',@P1=10,@P2=10
```
</details>

```c#
//skip the first record, and return all remaining records
IList<Person> notTheLastPersonToRegister = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(dbo.Person.RegistrationDate.Desc)
    .Offset(1)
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
ORDER BY
    [dbo].[Person].[RegistrationDate] DESC
    OFFSET @P1	 ROWS
;',N'@P1 int',@P1=1
```
</details>

## Union and Union All

Use the ```Union``` and ```Union All``` methods while composing a QueryExpression to append 
multiple select statements and return a single rowset.

```c#
IList<dynamic> results = db.SelectMany(
            dbo.Person.Id,
            dbo.Person.FirstName,
            dbo.Person.LastName
        )
        .From(dbo.Person)
        .Union()
        .SelectMany(
            dbo.Address.Id,
            dbo.Address.Line1,
            dbo.Address.Line2
        )
        .From(dbo.Address);
```

<details>
<summary>SQL statement</summary>

```sql
SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName]
FROM
	[dbo].[Person]
UNION
SELECT
	[dbo].[Address].[Id],
	[dbo].[Address].[Line1],
	[dbo].[Address].[Line2]
FROM
	[dbo].[Address];
```
</details>

```c#
IList<dynamic> results = db.SelectMany(
            dbo.Person.Id,
            dbo.Person.FirstName,
            dbo.Person.LastName
        )
        .From(dbo.Person)
        .UnionAll()
        .SelectMany(
            dbo.Address.Id,
            dbo.Address.Line1,
            dbo.Address.Line2
        )
        .From(dbo.Address);
```

<details>
<summary>SQL statement</summary>

```sql
SELECT
	[dbo].[Person].[Id],
	[dbo].[Person].[FirstName],
	[dbo].[Person].[LastName]
FROM
	[dbo].[Person]
UNION ALL
SELECT
	[dbo].[Address].[Id],
	[dbo].[Address].[Line1],
	[dbo].[Address].[Line2]
FROM
	[dbo].[Address];
```
</details>

*Union* and *Union All* can be used in conjunction with other database functions, grouping, ordering, etc.  For example, the following pivots data using different database functions,  and aggregation, finally ordering the result set (purely for example, we know there's a better way):

```c#
IList<dynamic> results = db.SelectMany(
            dbex.Alias<string>("Pivot", "State"),
            db.fx.Sum(("Pivot", "ShippingCount")).As("Shipping"),
            db.fx.Sum(("Pivot", "MailingCount")).As("Mailing"),
            db.fx.Sum(("Pivot", "BillingCount")).As("Billing")
        ).From(
            db.SelectMany(
                dbo.Address.State,
                db.fx.Count().As("ShippingCount"),
                dbex.Null.As("MailingCount"),
                dbex.Null.As("BillingCount")
            ).From(dbo.Address)
            .Where(dbo.Address.AddressType == AddressType.Shipping)
            .GroupBy(dbo.Address.State)
            .UnionAll()
            .SelectMany(
                dbo.Address.State,
                dbex.Null,
                db.fx.Count(),
                dbex.Null
            ).From(dbo.Address)
            .Where(dbo.Address.AddressType == AddressType.Mailing)
            .GroupBy(dbo.Address.State)
            .UnionAll()
            .SelectMany(
                dbo.Address.State,
                dbex.Null,                        
                dbex.Null,
                db.fx.Count()
            ).From(dbo.Address)
            .Where(dbo.Address.AddressType == AddressType.Billing)
            .GroupBy(dbo.Address.State)
        ).As("Pivot")
        .GroupBy(dbex.Alias("Pivot", "State"))
        .OrderBy(dbex.Alias("Pivot", "State"));
```
Note the use of tuples to define the alias in the outer select clause's *Sum* function.  This requires an additional namespace in a using statement ```HatTrick.DbEx.Sql.Builder.Alias```, see [Aliasing](#composition-with-other-elements) for more details.

<details>
<summary>SQL statement</summary>

```sql
exec sp_executesql N'SELECT
	[Pivot].[State],
	SUM([Pivot].[ShippingCount]) AS [Shipping],
	SUM([Pivot].[MailingCount]) AS [Mailing],
	SUM([Pivot].[BillingCount]) AS [Billing]
FROM
(
	SELECT
		[dbo].[Address].[State],
		COUNT(@P1) AS [ShippingCount],
		NULL AS [MailingCount],
		NULL AS [BillingCount]
	FROM
		[dbo].[Address]
	WHERE
		[dbo].[Address].[AddressType] = @P2
	GROUP BY
		[dbo].[Address].[State]
	UNION ALL
	SELECT
		[dbo].[Address].[State],
		NULL,
		COUNT(@P3),
		NULL
	FROM
		[dbo].[Address]
	WHERE
		[dbo].[Address].[AddressType] = @P4
	GROUP BY
		[dbo].[Address].[State]
	UNION ALL
	SELECT
		[dbo].[Address].[State],
		NULL,
		NULL,
		COUNT(@P5)
	FROM
		[dbo].[Address]
	WHERE
		[dbo].[Address].[AddressType] = @P6
	GROUP BY
		[dbo].[Address].[State]
) AS [Pivot]
GROUP BY
	[Pivot].[State]
ORDER BY
	[Pivot].[State] ASC;',N'@P1 nchar(1),@P2 int,@P3 nchar(1),@P4 int,@P5 nchar(1),@P6 int',@P1=N'*',@P2=0,@P3=N'*',@P4=1,@P5=N'*',@P6=2
```
</details>
