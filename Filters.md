## Supported Filter Operators

| Operator | Type        | Description                |
|:--------:|-------------|----------------------------|
|   ==     | Comparison  | Is equal to                |
|   !=     | Comparison  | Is not equal to            |
|   >      | Comparison  | Is greater than            |
|   <      | Comparison  | Is less than               |
|   >=     | Comparison  | Is greater than or equal to|
|   <\=    | Comparison  | Is less than or equal to   |
|   &      | Logical     | AND                        |
|   \      | Logical     | OR                         |
|   Like   | Logical     | Like(...)                  |
|   !      | Logical     | Negation                   |
|   +      | Arithmetic  | Addition                   |
|   -      | Arithmetic  | Subtraction                |
|   *      | Arithmetic  | Multiplication             |
|   /      | Arithmetic  | Division                   |
|   %      | Arithmetic  | Modulus                    |

## Comparison Expressions
Comparison operations within a QueryExpression must follow the same type check constraints the .NET CLR enforces for any other comparison expression.  For example, if a QueryExpression field represents an integer column within your database, comparing that field to a string literal would raise a compile time error.
```c#
...Where(dbo.Person.Id == "4000")...
```
This would cause a compilation error:  ```CS0019 Operator '==' cannot be applied to operands of type 'PurchaseEntity.IdField' and 'string'```

## Filter Expression Composition
The most basic filter expression is a single comparison operation.  
```c#
 dbo.Person.Id == 3 
 ```
The left operand in the expression above is a dbExpression field, the right operand is a numeric literal.  Filters can be written using 1-n comparison operations.  Operands of each comparison can be dbExpression fields, any type of CLR literal or the result of any other expression.  The examples below represent comparisons using different types of operands.

```c#
//string field to string literal
dbo.Person.LastName == "Broflovski"

//int field to int literal
dbo.Person.Id == 3

//DateTime field to DateTime field
dbo.Person.DateCreated == dbo.Person.DateUpdated

//arithmetic expression result to double literal
(dbo.Purchase.TotalPurchaseAmount * 2) < 100.0

//aggregate function expression result to double literal
db.fx.Sum(dbo.Purchase.TotalPurchaseAmount) >= 2500
```

You can combine comparison operations using logical operators.
```c#
//logical AND
dbo.Person.DateCreated >= DateTime.Now.AddYears(-1) & dbo.Peson.CreditLimit > 100000

//logical OR
dbo.Address.Zip == "75000" | dbo.Address.Zip == "76000"

//Logical negation ... NOT either of these zip codes
!(dbo.Address.Zip == "75000" | dbo.Address.Zip == "76000")

//Logical Like() ... LastName starts with 'E' AND CreditLimit <= 15,000
dbo.Person.LastName.Like("E%") & dbo.Person.CreditLimit <= 15000
```

Comparison operation precedence can be controlled with parenthesis.  The following expression retrieves results for males within zip codes 80456 or 94043 and females within zip codes 10002 or 02801.
```c#
//( (Male AND (reside in Zip 80456 OR Zip 94043))  OR (Female AND (reside in Zip 10002 OR Zip 02801)) )
 (
    (dbo.Person.GenderType == GenderType.Male & (dbo.Address.Zip == "80456" | dbo.Address.Zip == "94043"))
    |
    (dbo.Person.GenderType == GenderType.Female & (dbo.Address.Zip == "10002" | dbo.Address.Zip == "02801"))
)
```

## Filter Usage Contexts
Filter expressions can be used with three QueryExpression clauses: Where, On and Having.  The following examples demonstrate QueryExpressions for each of the different clause types.

### Where Clause Filters
```c#
DateTimeOffset registration = db.SelectOne(dbo.Person.RegistrationDate)
    .From(dbo.Person)
    //int field to int literal
    .Where(dbo.Person.Id == 1)
    .Execute();

var now = DateTime.Now.AddDays(-1);
var p = db.SelectMany<Person>()
    .From(dbo.Person)
    //DateTime field to DateTime
    .Where(dbo.Person.UpdatedDate > now)
    .Execute();

var p1 = db.SelectMany<Person>()
    .From(dbo.Person)
    //string field to string literal
    .Where(dbo.Person.LastName == "Cartman")
    .Execute();

var p2 = db.SelectMany<Person>()
    .From(dbo.Person)
    //logical And
    .Where(
        dbo.Person.YearOfLastCreditReview > DateTime.Now.AddYears(-1) & dbo.Person.CreditLimit >= 25000
    )
    .Execute();

var p3 = db.SelectMany<Person>()
    .From(dbo.Person)
    //logical Or
    .Where(
        dbo.Person.LastName == "Broflovski" | dbo.Person.LastName = "Cartman" | dbo.Person.LastName = "McCormick"
    )
    .Execute();

var p4 = db.SelectMany<Person>()
    .From(dbo.Person)
    //Negation via ! (NOT)
    .Where(
        !(dbo.Person.LastName == "Broflovski" | dbo.Person.LastName = "Cartman" | dbo.Person.LastName = "McCormick")
    )
    .Execute();
```

### On Clause Filters
```c#
IList<string> zipCodes = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.LastName,
        dbo.Peson.CreditLimit
        db.fx.Sum(dbo.Purchase.TotalPurchaseAmount)
    )
    .From(dbo.Person)
    //int field to int field comparison
    .InnerJoin(dbo.Purchase).On(dbo.Purchase.PersonId == dbo.Person.Id)
    .Execute();
```

### Having Clause Filters
```c#
var people = db.SelectMany(
        dbo.Person.LastName,
        db.fx.Count(dbo.Person.Id)
    )
    .From(dbo.Person)
    .GroupBy(dbo.Person.LastName)
    //Aggregate result to int literal
    .Having(db.fx.Count(dbo.Person.Id) > 1)
    .Execute();
```