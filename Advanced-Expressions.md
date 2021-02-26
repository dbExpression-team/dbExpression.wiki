## Joins
Supported join operations:

### Left
```csharp
//select count of peoplethat DO NOT have an associated address
int noAddressCount = db.SelectOne(db.fx.Count(db.Person.Id))
    .From(dbo.Person)
    .LeftJoin(dbo.PersonAddress).On(dbo.PersonAddress.PersonId == dbo.Person.Id)
    .Where(dbo.PersonAddress.Id == DBNull.Value)
    .Execute();
```

### Right
```csharp
//select a list of people within zip code 23242
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .RightJoin(dbo.PersonAddress).On(dbo.PersonAddress.PersonId == dbo.Person.Id)
    .RightJoin(dbo.Address).On(dbo.Address.Id == dbo.PersonAddress.AddressId)
    .Where(dbo.Address.Zip == "23242")
    .Execute();
```

### Inner
```csharp
//select all address records for person with id equal 1
IList<Address> addresses = db.SelectMany<Address>()
    .From(dbo.Address)
    .InnerJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
    .Where(dbo.PersonAddress.PersonId == 1)
    .Execute();
```

### Full
```csharp
//select data set for people's purchases
var purchases = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        dbo.Purchase.Id, 
        dbo.Purchase.OrderNumber,
        dbo.Purchase.PurchaseDate
    )
    .From(dbo.Person)
    .FullJoin(dbo.Purchase).On(dbo.Purchase.PersonId == dbo.Person.Id)
    .Execute();
```

### Cross  TODO: CrossJoin needs fix (should not allow an On clause)
```csharp
//select the avg random price of any 2 product order
// SELECT
// AVG(p1.Price + p2.Price) AS AvgTwoItemPurchasePrice
// FROM dbo.Product p1
// CROSS JOIN dbo.Product p2
```

## Order By
```csharp
//select all people ordered by last name desc
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(dbo.Person.LastName.Desc)
    .Execute();
```

## Group BY
```csharp
//select unique last names ordered asc
IList<string> uniqueLastNames = db.SelectMany(dbo.Person.LastName)
    .From(dbo.Person)
    .GroupBy(dbo.Person.LastName)
    .OrderBy(dbo.Person.LastName.Asc)
    .Execute();
```

## Top
```csharp
//select the top 5 purchases by dollar amount
IList<Purchase> purchases = db.SelectMany<Purchase>()
    .Top(5)
    .From(dbo.Purchase)
    .OrderBy(dbo.Purchase.TotalPurchaseAmount.Desc)
    .Execute();

//update the top 5 lowest credit limits to $1,000 where credit limit is currently less than $1,000
int affected = db.Update(dbo.Person.CreditLimit.Set(1000))
    .Top(5)
    .Where(dbo.Person.CreditLimit < 1000)
    .OderBy(dbo.Person.CreditLimt.Asc)
    .Execute();

//delete top 5 orphaned address records
int affected = db.Delete()
    .Top(5)
    .From(dbo.Address)
    .LeftJoin(dbo.PersonAddress).On(dbo.PersonAddress.AddressId == dbo.Address.Id)
    .Where(dbo.PersonAddress.Id == DBNull.Value)
    .Execute();
```

## Pagination with Skip and Limit
```csharp
IList<Person> people = db.SelectMany<Person>()
    .From(dbo.Person)
    .OrderBy(dbo.Person.DateCreated.Desc)
    .Skip(0)
    .Limit(10)
    .Execute();
```

## Aggregates
Sum, Avg, Min, Max, Count, StDev, StDevP, Var, VarP
```csharp
//select the avg total purchase amount
double avgSale = db.SelectOne(db.fx.Avg(dbo.Purchase.TotalPurchaseAmount))
    .From(dbo.Purchase)
    .Execute();

//select each persons max purchase amount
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
    .Execute();
```

## Having Clause
```csharp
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
        -   
## Arithmetic
+, -, *, /, %
```csharp
//select the product info (inventory on hand, price of inventory and projected margin on sales)
var inventoryStats = db.SelectMany(
        dbo.Product.Id,
        dbo.Product.Name,
        dbo.Product.Quantity.As("InventoryOnHand"),
        (dbo.Product.Quantity * dbo.Product.Price).As("InventoryCost"),
        ((dbo.Product.Quantity * dbo.Product.ListPrice) - (dbo.Product.Quantity * dbo.Product.Price)).As("ProjectedMargin")
    )
    .From(dbo.Product)
    .Execute();
```

## String Concatenation
```csharp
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

## Functions
Concat
Coalesce
IsNull
Current_Timestamp
Floor
Ceiling
***
Cast
DateAdd
DatePart
DateDiff
GetDate
GetUtcDate
SysDateTime
SysDateTimeOffset
SysUtcDateTime
NewId
```csharp
//select total purchase amounts for each person
var purchases = db.SelectMany(
        dbo.Person.Id,
        dbo.Person.FirstName,
        dbo.Person.LastName,
        db.fx.IsNull(db.fx.Sum(dbo.Purchase.TotalPurchaseAmount), 0.0).As("PurchaseAmount")
    )
    .From(dbo.Person)
    .LeftJoin(dbo.Purchase).On(dbo.Person.Id == dbo.Purchase.PersonId)
    .GroupBy(dbo.Person.Id, dbo.Person.FirstName, dbo.Person.LastName)
    .Execute();
```

## Aliasing
```csharp
//table aliasing
var p1 = db.SelectOne(
        dbo.Person.As("p1").Id, 
        dbo.Person.As("p1").FirstName)
    .From(dbo.Person.As("p1"))
    .Where(dbo.Person.As("p1").Id == 1)
    .Execute();

//column aliasing: select full year members
var fullYearMembers = db.SelectMany(
        dbo.Person.Id,
        (dbo.Person.FirstName + " " +  dbo.Person.LastName).As("FullName"),
        dbo.Person.RegistrationDate.As("MemberSince")
    )
    .From(dbo.Person)
    .Where(dbo.Person.RegistrationDate < DateTime.Now.AddYears(-1))
    .Execute();

//cross schema alias for identical table names
var secureData = db.SelectMany(
        dbo.Person.As("p1").Id,
        (dbo.Person.As("p1").LastName + ", " + dbo.Person.As("p1").FirstName).As("FullName"),
        sec.Person.As("p2").SSN.As("Social")
    )
    .From(dbo.Person.As("p1"))
    .InnerJoin(sec.Person.As("p2")).On(sec.Person.As("p2").Id == dbo.Person.As("p1").Id)
    .Execute();
```

## Subqueries
???