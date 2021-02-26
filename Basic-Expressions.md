The topics in this section describe the basic usage scenarios for dbExpression.  Each example demonstrates the c# based dbExpression operation and the translated SQL equivalent that would be sent to the database server for processing.

## Update Record(s)
dbExpression allows you to compose direct update statements against your target database.  Unlike typical ORM style frameworks, it is not standard procedure to retrieve data in order to issue an update.  The following expression issues an update to the *Person* table where * Person.Id * is equal to 1 and sets that persons credit limit to 25,000.  Execution of an update statement returns the affected row count.  It is also possible to perform arithemetic on the target database within the *Set* operation; if you needed to increase the person's credit limit by n%, the adjustment could still be accomplished without data retreival by utilizing server side arithmetic.  See the [Arithmetic](/HatTrickLabs/db-ex/wiki/Advanced-Expressions#arithmetic) section of this wiki for details on server side arithmetic.

### Update Expression
```csharp
int affected = db.Update(dbo.Person.CreditLimit.Set(25000))
	.From(dbo.Person)
	.Where(dbo.Person.Id == 1)
	.Execute();
```

<details>
<summary>Update Expression SQL</summary>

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

---------------
<br/>


## Delete Record(s)
Similar to the update expressions described above, dbExpression allows you to compose and execute delete expressions without first retrieving the target records.  The following expression issues a delete to the *Purchase* table where *Purchase.Id* equals 9.  Execution of a delete expression returns the affected row count.

### Delete Expression
```csharp
int affected = db.Delete()
	.From(dbo.Product)
	.Where(dbo.Product.Id == 9)
	.Execute();
```

<details>
<summary>Delete Expression SQL</summary>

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

---------------
<br/>


## Select One or Many Entities
When we talk about entities ins dbExpression we are referring to the data package classes that are generated via the scaffolding process.  By default there is a data package class generated for every table and every view of the target database.  The *SelectOne* expression returns a single entity <T> on execution.  The *SelectMany* expression expects multiple results and returns an IList<T> on exection.  An explicit TOP(1) clause is appended to the resulting *SelectOne* SQL to ensure no more data is buffered for the data reader than the single result that was intended.

### Select One Entity Expression
```csharp
Person p = db.SelectOne<Person>()
	.From(dbo.Person)
	.Where(dbo.Person.Id == 1)
	.Execute();
```

<details>
<summary>Select One Entity Expression SQL</summary>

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

---------------
<br/>


### Select Many Entities Expression
```csharp
IList<Person> people = db.SelectMany<Person>()
	.From(dbo.Person)
	.Where(dbo.Person.LastName == "Cartman")
	.Execute();
```

<details>
<summary>Select Many Entities Expression SQL</summary>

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

---------------
<br/>


## Select One or Many Scalar Values
Returning the single column from a table or view is achieved by providing a single dbExpression field to the *SelectOne* or *SelectMany* expressions.  The rusult is a single <T> or an IList<T> where T is the .NET CLR type that maps to the SQL column type.

### Select One Scalar Value Expression
```csharp
string firstName = db.SelectOne(dbo.Person.FirstName)
	.From(dbo.Person)
	.Where(dbo.Person.Id == 1)
	.Execute();
```

<details>
<summary>Select One Scalar Value Expression SQL</summary>

```sql
exec sp_executesql N'SELECT TOP(1)
	[dbo].[Person].[FirstName]
FROM
	[dbo].[Person]
WHERE
	[dbo].[Person].[Id] = @P1;',N'@P1 int',@P1=1
```
</details>

---------------
<br/>


### Select Many Scalar Values Expression
```csharp
IList<string> firstNames = db.SelectMany(dbo.Person.FirstName)
	.From(dbo.Person)
	.Where(dbo.Person.LastName == "Cartman")
	.Execute();
```

<details>
<summary>Select Many Scalar Values Expression SQL</summary>

```sql
exec sp_executesql N'SELECT
	[dbo].[Person].[FirstName]
FROM
	[dbo].[Person]
WHERE
	[dbo].[Person].[LastName] = @P1;',N'@P1 varchar(20)',@P1='Cartman'
```
</details>

---------------
<br/>


## Select One or Many Dynamic Projections
We are using the term *dynamic projection* to describe an expression resulting in the selection of one or many sets of fields for which no first class container exists.  Execution of the *SelectOne* or *SelectMany* expressions results in *dynamic* or *IList<dynamic>*.  The properties of the dynamic objects created in the expressions below will match the field names of the columns selected (Id, FirstName and LastName).  More advanced projections can be assembled using field aliasing and join expressions.
TODO: link to the aliasing section and the join section...

### Select One Dynamic Projection Expression
```csharp
dynamic record = db.SelectOne(
		dbo.Person.Id, 
		dbo.Person.FirstName, 
		dbo.Person.LastName
	)
	.From(dbo.Person)
	.Where(dbo.Person.Id == 1)
	.Execute();
```

<details>
<summary>Select One Dynamic Projection Expression SQL</summary>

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

---------------
<br/>


### Select Many Dynamic Projections Expression
```csharp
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
<summary>Select One Dynamic Projection Expression SQL</summary>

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

---------------
<br/>


## Insert a Record
A dbExpression insert relies on the data packages generated via the scaffolding process.  In the example below, we load the *Person* object with data and pass it to the *Insert* expression.  The dbExpression framework handles the mapping and parametarization of the data and sends it to the target database as a *Merge* statement.  The Merge statement returns as output all the resulting columns, which are mapped back onto the person object.  This process allows us to return any data related to columns with an identity specification, computed column values, or data created with a server side default constraint.

### Insert Expression
```csharp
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
//The peson table relies on an identity specification for the Id field (PK).  Here charlie.Id will be 0
//Person also contains a DateCreated columns that is controlled with a server side default binding of: GETDATE()
db.Insert(charlie).Into(dbo.Person).Execute();
//after the insert is executed, charlie.Id will contain the identity generated on the database server
//charlie.DateCreated will contain the result of the default constraint applied to the column
```

<details>
<summary>Insert Record Expression SQL</summary>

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

----------
<br/>


## Insert a Record Batch
You can insert a batch of records with a single *InsertMany* expression.  *InsertMany* utilizes the same insert strategy as *InsertOne* described above.  Upon return of the the *InsertMany* execution all the suppied objects will have identity, computed and defaulted properties populated.

### Insert Many Expression
```csharp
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
	LastName = "van Pelt",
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
<summary>Insert Many Expression SQL</summary>

```sql
exec sp_executesql N'SET NOCOUNT ON;
MERGE [dbo].[Person] USING (
VALUES
	(@P1, @P2, @P3, @P4, @P5, @P6, @P7, @P8, 0), 
	(@P9, @P10, @P11, @P12, @P5, @P6, @P13, @P14, 1), 
	(@P15, @P10, @P16, @P4, @P5, @P6, @P17, @P18, 2)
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
	INSERTED.[DateUpdated];',N'@P1 varchar(20),@P2 varchar(20),@P3 date,@P4 int,
	@P5 int,@P6 int,@P7 datetimeoffset(7),@P8 datetimeoffset(7),@P9 varchar(20),
	@P10 varchar(20),@P11 date,@P12 int,@P13 datetimeoffset(7),@P14 datetimeoffset(7),
	@P15 varchar(20),@P16 date,@P17 datetimeoffset(7),@P18 datetimeoffset(7)',
	@P1='Sally',@P2='Brown',@P3='1959-05-26',@P4=2,@P5=42000,@P6=2021,@P7='2021-02-25 10:52:43.7210927 -06:00',@P8=NULL,
	@P9='Linus',@P10='van Pelt',@P11='1952-07-14',@P12=1,@P13='2021-02-25 10:52:43.7211017 -06:00',@P14=NULL,
	@P15='Lucy',@P16='1952-03-03',@P17='2021-02-25 10:52:43.7211025 -06:00',@P18=NULL
```
</details>