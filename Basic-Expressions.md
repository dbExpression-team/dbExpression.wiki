The topics in this section describe the basic usage scenarios for dbExpression.  Each example demonstrates the c# based dbExpression operation and the translated SQL equivalent that would be sent to the database server for processing.

## Update Record(s)
dbExpression allows you to compose direct update statements against your target database.  Unlike typical ORM style frameworks, it is not standard procedure to retrieve data in order to issue an update.  The following expression issues an update to the *Person* table where * Person.Id * is equal to 1 and sets that persons credit limit to 25,000.  Execution of an update statement returns the affected row count.  It is also possible to perform arithemetic on the target database within the *Set* operation; if you needed to increase the person's credit limit by n%, the adjustment could still be accomplished without data retreival by utilizing server side arithmetic.  See the [Arithmetic](/HatTrickLabs/db-ex/wiki/Advanced-Expressions#arithmetic) section of this wiki for details on server side arithmetic.

### Update Expression
```c#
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
```c#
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
Editors note:  This is where it all started...  In the beginning, there was data.   To house said data we created databases.  Within these databases we created schemas that contained tables, views and columns.  Columns were defined with data types, constraints, default values, etc.  To persist, modify or in any way work with the data stored within our database schemas we wrote code....We wrote lots and lots of code.  We not only wrote the code that molded, modeled or crunched our data, we also wrote the code that shuffled our data in and out of our databases.  The code that enables application developers to shuffle data to and fro the target database is monotonous, time consuming and undergoing contstant change.  Add a table, write some code to get the data in and out of that table.  Add a column to an existing table, modify the code that handles pushing and pulling data from that table.  Delete a column from a table, see previous point.  Split a table, see previous point.  Change a data type on a column within a table, modify the code that reads from said table or any view that is based on that table to account for the new datatype.  

### Select One Entity Expression
```c#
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
```c#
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
bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla.

### Select One Scalar Value Expression
```c#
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
```c#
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
aliasing... id's from multiple tables.
expando object ???
bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla.

### Select One Dynamic Projection Expression
```c#
var record = db.SelectOne(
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
```c#
var records = db.SelectMany(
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
A dbExpression insert relies on the data packages generated via the scaffolding process.

### Insert Expression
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
	DateCreated = DateTime.Now,
	DateUpdated = DateTime.Now
};

db.Insert(charlie).Into(dbo.Person).Execute();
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
	@P7='2021-02-23 15:30:13.8357909 -06:00',@P8=NULL
```
</details>

----------
<br/>


## Insert a Record Batch
bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla bla.

### Insert Many Expression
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
	DateCreated = DateTime.Now,
	DateUpdated = DateTime.Now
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
	DateCreated = DateTime.Now,
	DateUpdated = DateTime.Now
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
	DateCreated = DateTime.Now,
	DateUpdated = DateTime.Now
};

db.InsertMany(sally, linus, lucy).Into(dbo.Person).Execute();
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
	INSERTED.[DateUpdated];',N'@P1 varchar(20),@P2 varchar(20),@P3 date,@P4 int,@P5 int,@P6 int,@P7 datetimeoffset(7),
	@P8 datetimeoffset(7),@P9 varchar(20),@P10 varchar(20),@P11 date,@P12 int,@P13 datetimeoffset(7),@P14 datetimeoffset(7),
	@P15 varchar(20),@P16 date,@P17 datetimeoffset(7),@P18 datetimeoffset(7)',@P1='Sally',@P2='Brown',@P3='1959-05-26',@P4=2,@P5=42000,
	@P6=2021,@P7='2021-02-23 15:33:01.8936961 -06:00',@P8=NULL,@P9='Linus',@P10='van Pelt',@P11='1952-07-14',@P12=1,
	@P13='2021-02-23 15:33:01.8937051 -06:00',@P14=NULL,@P15='Lucy',@P16='1952-03-03',@P17='2021-02-23 15:33:01.8937064 -06:00',@P18=NULL
```
</details>