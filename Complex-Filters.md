## Comparison Expressions
Comparison operations within dbExpression must follow the same type check constraints as the .NET CLR enforces for any other comprarison expression.  For example, if a dbExpresion field represents an integer column within your database, comparing that field to a string literal would raise a compile time error.
```c#
...Where(dbo.Person.Id == "4000")...
```
The above *Where* clause would cause a compilation error:  *CS0019	Operator '==' cannot be applied to operands of type 'PurchaseEntity.IdField' and 'string'*

## Comparison Operators
Available comparison operators:
 * ==   (Equal)
 * !=   (Not Equal)
 * <    (Less Than)
 * \>   (Greater Than)
 * <=   (Less Than or Equal)
 * \>=  (Greater Than or Equal)

## Logical Operators
Available logical operators:
* And   &
* Or    |
* Like  Like(...)
* Not   !

### Where Clause Filters
```c#
DateTimeOffset registration = db.SelectOne(dbo.Person.RegistrationDate)
    .From(dbo.Person)
    //int field to int literal comparison
    .Where(dbo.Person.Id == 1)
    .Execute();

var now = DateTime.Now.AddDays(-1);
var p = db.SelectMany<Person>()
    .From(dbo.Person)
    //DateTime field to DateTime comparison
    .Where(dbo.Person.UpdatedDate > now)
    .Execute();

var p1 = db.SelectMany<Person>()
    .From(dbo.Person)
    //string field to string literal comparison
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
    //decinal field to decimal literal comparison
    .Where(dbo.Purchase.TotalPurchaseAmount > 200.00m)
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
    //Aggregate result to int literal comparison
    .Having(db.fx.Count(dbo.Person.Id) > 1)
    .Execute();
```

## Precedence Control
Parenthesis can be used to control the evaluation order of a set of filter comparison operations  The following expression retieves results for males within zip codes 80456 or 94043 and females within zip codes 10002 or 02801:
```c#
var people = db.SelectMany<Person>()
    .From(dbo.Person)
    .InnerJoin(dbo.PersonAddress).On(dbo.PersonAddress.PersonId == dbo.Person.Id)
    .InnerJoin(dbo.Address).On(dbo.Address.Id == dbo.PersonAddress.AddressId)
    //evaluation precedence control via parenthesis
    .Where
    (
        (
            (dbo.Person.GenderType == GenderType.Male & (dbo.Address.Zip == "80456" | dbo.Address.Zip == "94043"))
            |
            (dbo.Person.GenderType == GenderType.Female & (dbo.Address.Zip == "10002" | dbo.Address.Zip == "02801"))
        )
    )
    .OrderBy(dbo.Person.GenderType.Asc)
    .Execute();
```