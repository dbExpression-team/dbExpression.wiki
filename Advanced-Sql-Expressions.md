## Joins
Supported join operations:
* Left
```c#
//retrieve count of Person records that DO NOT have an Address association
int noAddressCount = db.SelectOne(db.fx.Count(db.Person.Id))
    .From(dbo.Person)
    .LeftJoin(dbo.PersonAddress).On(dbo.PersonAddress.PersonId == dbo.Person.Id)
    .Where(dbo.PersonAddress.Id == DBNull.Value)
    .Execute();
```

* Right
```c#
???  WHO USES RIGHT JOINS ???
```

* Inner
```c#
//retrieve all Address records for Person.Id == 1
IList<Address> addresses = db.SelectMany<Address>()
    .From(dbo.Address)
    .InnerJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
    .Where(dbo.PersonAddress.PersonId == 1)
    .Execute();
```

* Full
```c#
???  WHO USES FULL JOINS ???
```

* Cross
```c#
???  WHO USES CROSS JOINS ???
```

## Order By

## Group BY

## Top
select example, update example, delete example

## Pagination
Skip/Limit

## Aggregates
Sum, Avg, Min, Max, Count, StDev, StDevP, Var, VarP

## Having Clause

## Arithmetic
+, -, *, /, %

## String Concatenation
field + literal, field + field, field + literal + field
provide the select full address example...

## Functions
IsNull, Coalesce, Concat, Current_Timestamp, Floor, Ceiling

## Aliasing
Column, Table

## Subqueries
???