The dbExpression CLI tool generates a static model representing your database - including stored procedures.  This section covers how to construct QueryExpressions to execute stored procedures, how to work with stored procedure parameters, and how to return (or not) data from execution of a stored procedure.

* [Stored Procedure QueryExpression](#stored-procedure-queryexpression)
* [Input Parameters](#input-parameters)
* [Output Parameters](#output-parameters)
* [Execution and Returning Data](#execution-and-returning-data)
* [Execution and Reading Data via a Delegate](#execution-and-reading-data-via-a-delegate)
* [Execution without Returning Data](#execution-without-returning-data)

Building a QueryExpression to execute a stored procedure is slightly different than building a QueryExpression for query operations like SELECT, UPDATE, INSERT, and DELETE.  To build a QueryExpression for a stored procedure, use ```sp```, a member of the ```db``` database accessor class.

> Use the ```sp``` property of the database accessor to execute stored procedures

## Stored Procedure QueryExpression
* **Database Accessor** - The root accessor class for building SQL queries.
* **Stored Procedures Accessor** - The accessor class for all stored procedures in the target database.
* **Schema Accessor** - Classes that represent each schema in your target database.
* **Stored Procedure Method** - The scaffolded method representing the stored procedure in the target database.
* **Input Parameter(s)** - Method parameters that align to the input parameters of the stored procedure.
* **Output Parameter(s)** - The delegate that will receive a list of all output parameters after execution of the stored procedure.
* **Return Type** - Definition of the type of data that will be returned from execution of the stored procedure.

![Expression Composition](img/sproc-expression-execution.png)

As with all other QueryExpression execution methods, execution of a stored procedure uses the synchronous or asynchronous variations ```Execute``` or ```ExecuteAsync``` to execute the stored procedure against the target database.

## Input Parameters
dbExpression exposes a stored procedure's input parameters as method parameters of the scaffolded method.  Parameters with a direction of ```InputOutput``` are exposed as method parameters and are additionally exposed for reading/retrieval via a delegate provided as a method parameter.

For example, let's define a stored procedure named ```GetPersonsWithCreditLimitGreaterThan``` as follows:
```sql
CREATE PROCEDURE [dbo].[GetPersonsWithCreditLimitGreaterThan]
    @CreditLimit INT
AS
    SELECT  
    	[Id]
    FROM 
    	[dbo].[Person]
    WHERE 
    	[dbo].[Person].[CreditLimit] > @CreditLimit;
```
The dbExpression CLI tool would scaffold a method signature for the stored procedure that looks like:
```c#
public static StoredProcedureContinuation GetPersonsWithCreditLimitGreaterThan(int CreditLimit)
{
    ...
}
```

Building a QueryExpression to execute this stored procedure would look like the following: 
```c#
db.sp.dbo.GetPersonsWithCreditLimitGreaterThan(10000) ...
```

### Output Parameters
Parameters with a direction of ```Output``` are exposed for reading/retrieval via a delegate provided as a method parameter after all input parameters.  Again, parameters with a direction of ```InputOutput``` are exposed as method parameters and are additionally exposed for reading/retrieval via a delegate provided as a method parameter.

Let's modify the stored procedure from above and add an ```Output``` parameter:
```sql
CREATE PROCEDURE [dbo].[GetPersonsWithCreditLimitGreaterThan]
    @CreditLimit INT,
    @MaxCreditLimit INT OUTPUT
AS
    SELECT  
    	[Id]
    FROM 
    	[dbo].[Person]
    WHERE 
    	[dbo].[Person].[CreditLimit] > @CreditLimit;
    	
    SELECT
        @MaxCreditLimit = MAX([dbo].[Person].[CreditLimit])
    FROM
        [dbo].[Person]
```
The dbExpression CLI tool would scaffold a method signature for this stored procedure that looks like:
```c#
public static StoredProcedureContinuation GetPersonsWithCreditLimitGreaterThan(int CreditLimit, Action<ISqlOutputParameterList> outputParameters)
{
    ...
}
```

Building a QueryExpression for this stored procedure would look like the following: 
```c#
int maxCreditLimit = 0;

db.sp.dbo.GetPersonsWithCreditLimitGreaterThan(10000, outParams => maxCreditLimit = outParams[nameof(maxCreditLimit)]) ...

//or alternatively using the 'FindByName' method to access the output parameter:
db.sp.dbo.GetPersonsWithCreditLimitGreaterThan(10000, outParams => maxCreditLimit = outParams.FindByName(nameof(maxCreditLimit))) ...

```
## Execution and Returning Data
To indicate that a stored procedure returns data, the type of each item, and whether the stored procedure returns one or more items, use one of these methods while building the stored procedure QueryExpression:
* ```GetValue<T>()``` - execution of the stored procedure returns a scalar value with type ```T```.
* ```GetValues<T>()``` - execution of the stored procedure returns a list of scalar values with type ```T```.
* ```GetValue<T>(Func<ISqlFieldReader,T>)``` - execution of the stored procedure returns an object of type ```T```.
* ```GetValues<T>(Func<ISqlFieldReader,T>)``` - execution of the stored procedure returns a list of objects with type ```T```.
* ```GetValue()``` - execution of the stored procedure returns a single ```dynamic``` object, where the properties of the dynamic object are determined by the returned rowset.
* ```GetValues()``` - execution of the stored procedure returns a list of ```dynamic``` objects, where the properties of each dynamic object are determined by the returned rowset(s).

### Returning a scalar value
To return a scalar value from execution of a stored procedure, use the generic ```GetValue<T>``` method, where ```T``` is the desired return type.  For example, using a stored procedure defined as follows:
```sql
CREATE PROCEDURE [dbo].[GetMaxCreditLimitLessThan]
    @CreditLimit INT
AS
    SELECT
        MAX([dbo].[Person].[CreditLimit])
    FROM
        [dbo].[Person]
    WHERE
        [dbo].[Person].[CreditLimit] < @CreditLimit
```

```c#
//get the max credit limit for all persons when the credit limit is less than 1,000,000.
int maxCreditLimt = db.sp.dbo.GetMaxCreditLimitLessThan(1000000).GetValue<int>().Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec [dbo].[GetMaxCreditLimitLessThan] @CreditLimit=1000000;
```
</details>

### Returning a list of scalar values
To return a list of scalar values from execution of a stored procedure, use the generic ```GetValues<T>``` method, where ```T``` is the desired return type.  Using a stored procedure defined as follows:
```sql
CREATE PROCEDURE [dbo].[GetPersonsWithCreditLimitLessThan]
    @CreditLimit INT
AS
    SELECT
        [dbo].[Person].[Id]
    FROM
        [dbo].[Person]
    WHERE
        [dbo].[Person].[CreditLimit] < @CreditLimit
```

```c#
//get all person ids where the person has a credit limit less than 20000
IList<int> personIds = db.sp.dbo.GetPersonsWithCreditLimitLessThan(20000).GetValues<int>().Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec [dbo].[GetPersonsWithCreditLimitLessThan] @CreditLimit=20000;
```
</details>

### Returning an object
To return an object from execution of a stored procedure, use the generic ```GetValue<T>``` method with a mapping delegate (```Func<ISqlFieldReader,T>```).  The mapping delegate defines the type (```T```) returned from the method, and the function used to read fields from a row and map to a ```T```.  For example, using a stored procedure defined as follows:
```sql
CREATE PROCEDURE [dbo].[GetPersonById]
    @Id INT
AS
    SELECT
        [dbo].[Person].[Id],
        [dbo].[Person].[FirstName],
        [dbo].[Person].[LastName]
    FROM
        [dbo].[Person]
    WHERE
        [dbo].[Person].[Id] = @Id
```
This stored procedure can be executed with a mapping delegate to read the values from the row and map to an instance of a class of type ```Person```:

```c#
Person person = db.sp.dbo.GetPersonById(1).GetValue(
    row => new Person 
    { 
        Id = row.ReadField().GetValue<int>(),
        FirstName = row.ReadField().GetValue<string>(),
        LastName = row.ReadField().GetValue<string>()
    }).Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec [dbo].[GetPersonById] @Id=1;
```
</details>

### Returning a list of objects
To return a list of objects from execution of a stored procedure, use the generic ```GetValues<T>``` method with a mapping delegate (```Func<ISqlFieldReader,T>```).  The mapping delegate defines the type (```T```) returned from the method, and the function used to read fields from a row and map to a ```T```.  For example, using a stored procedure defined as follows:
```sql
CREATE PROCEDURE [dbo].[GetPersonsWithCreditLimitLessThan]
    @CreditLimit INT
AS
    SELECT
        [dbo].[Person].[Id],
        [dbo].[Person].[FirstName],
        [dbo].[Person].[LastName]
    FROM
        [dbo].[Person]
    WHERE
        [dbo].[Person].[CreditLimit] < @CreditLimit
```

```c#
IList<Person> persons = db.sp.dbo.GetPersonById(1).GetValues(
    row => new Person 
    { 
        Id = row.ReadField().GetValue<int>(),
        FirstName = row.ReadField().GetValue<string>(),
        LastName = row.ReadField().GetValue<string>()
    }).Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec [dbo].[GetPersonsWithCreditLimitLessThan] @CreditLimit=20000;
```
</details>

### Returning a dynamic object
To return a ```dynamic``` object from execution of a stored procedure, use the ```GetValue``` method.  For example, using a stored procedure defined as follows:
```sql
CREATE PROCEDURE [dbo].[GetMaxCreditLimitLessThan]
    @CreditLimit INT
AS

    SELECT
        MAX([dbo].[Person].[CreditLimit]) AS [MaxCreditLimit],
        COUNT([dbo].[Person].[Id]) AS [PersonCount]
    FROM
        [dbo].[Person]
    WHERE
        [dbo].[Person].[CreditLimit] < @CreditLimit
```
*Note the aliasing of each field, which is required to successfully create and map data to a dynamic object.*

```c#
//get all persons where the person has a credit limit less than 20000
IList<dynamic> persons = db.sp.dbo.GetPersonsWithCreditLimitLessThan(20000).GetValues().Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec [dbo].[GetPersonsWithCreditLimitLessThan] @CreditLimit=20000;
```
</details>

### Returning a list of dynamic objects
To return a list of ```dynamic``` objects from execution of a stored procedure, use the ```GetValues``` method.  For example, using a stored procedure defined as follows:
```sql
CREATE PROCEDURE [dbo].[GetPersonsWithCreditLimitLessThan]
    @CreditLimit INT
AS
    SELECT
        [dbo].[Person].[Id],
        [dbo].[Person].[FirstName],
        [dbo].[Person].[LastName]
    FROM
        [dbo].[Person]
    WHERE
        [dbo].[Person].[CreditLimit] < @CreditLimit
```

```c#
//get all persons where the person has a credit limit less than 20000
IList<dynamic> persons = db.sp.dbo.GetPersonsWithCreditLimitLessThan(20000).GetValues().Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec [dbo].[GetPersonsWithCreditLimitLessThan] @CreditLimit=20000;
```
</details>

## Execution and Reading Data via a Delegate
Similar to the methods used to return data from a stored procedure, a method is available that expects data to be returned from the target database, but doesn't return data from execution of the method (method return type is ```void```).  This method is useful when it is preferable to handle each row as it is read from the target database instead of waiting for the full data set as a return from the method.  Example use cases may be when you are working with very large data sets, streaming data directly to a file, publishing to an event sink or posting to a data pipeline.  This method has a delegate parameter that is executed as each row is read from the target database.  The ```ISqlFieldReader``` is just an abstraction over a ```DataReader```.  The method has the following signature:
* ```MapValues(Action<ISqlFieldReader>)``` - the stored procedure returns data, but each row read from the target database is passed to the delegate.

For example, using a stored procedure defined as follows:
```sql
CREATE PROCEDURE [dbo].[GetPersonsWithCreditLimitLessThan]
    @CreditLimit INT
AS
    SELECT
        [dbo].[Person].[Id],
        [dbo].[Person].[FirstName],
        [dbo].[Person].[LastName]
    FROM
        [dbo].[Person]
    WHERE
        [dbo].[Person].[CreditLimit] < @CreditLimit
```

While the following code example loads all data into memory similar to the use of ```GetValues```, the purpose is to demonstrate how to use the ```MapValues``` method with a delegate to handle each row as it is read from the target database.
```c#
var persons = new Dictionary<int,string>();

db.sp.dbo.GetPersonsWithCreditLimitLessThan(20000).MapValues(
    row =>
    {
        var id = row.ReadField().GetValue<int>();
        var firstName = row.ReadField().GetValue<string>();
        var lastName = row.ReadField().GetValue<string>();
        persons.Add(id, $"{firstName} {lastName}");
    }
).Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec [dbo].[GetPersonsWithCreditLimitLessThan] @CreditLimit=20000;
```
</details>

## Execution without Returning Data
For stored procedures that do not return data, omit the "GetXXX" and "MapXXX" methods discussed above.
```sql
CREATE PROCEDURE [dbo].[SetCreditLimitForPerson]
    @Id INT,
    @CreditLimit INT
AS
    UPDATE
        [dbo].[Person]
    SET
        [dbo].[Person].[CreditLimit] = @CreditLimit
    WHERE
        [dbo].[Person].[Id] = @Id
```
```c#
//update the person with an id of 1 to have a credit limit of 20,000
db.sp.dbo.SetCreditLimitForPerson(1, 20000).Execute();
```

<details>
<summary>SQL statement</summary>

```sql
exec [dbo].[SetCreditLimitForPerson] @Id=1, @CreditLimit=20000;
```
</details>