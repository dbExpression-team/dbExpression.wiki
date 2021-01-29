## Insert a Record
```c#
db.Insert(p).Into(dbo.Person).Execute();
```

## Insert a Record Batch
```c#
db.InsertMany(p1, p2, p3).Into(dbo.Person).Execute();
```

## Update Record(s)
```c#
init affected = db.Update(dbo.Person.CreditLimit.Set(25000))
	.From(dbo.Person)
	.Where(dbo.Person.Id == 1)
	.Execute();
```

## Delete Record(s)
```c#
int affected = db.Delete().From(dbo.Address).Where(dbo.Address.Id == 1).Execute();
```

## Select One Entity
```c#
var p = db.SelectOne<Person>().From(dbo.Person).Where(dbo.Person.Id == 1).Execute();
```

## Select One Scalar Value
```c#
string firstName = db.SelectOne(dbo.Person.FirstName).From(dbo.Person).Where(dbo.Person.Id == 1).Execute();
```

## Select One Dynamic Projection
```c#
var rec = db.SelectOne(
		dbo.Person.Id, dbo.Person.FirstName, 
		dbo.Person.LastName
	)
	.From(dbo.Person)
	.Where(dbo.Person.Id == 3)
	.Execute();
```

## Select Many Entities
```c#
IList<Person> people = db.SelectMany<Person>()
	.From(dbo.Person)
	.Where(dbo.Person.LastName == "Cartman")
	.Execute();
```

## Select Many Scalar Values
```c#
IList<string> lastNames = db.SelectMany(dbo.Person.LastName)
	.From(dbo.Person)
	.Where(dbo.Person.DateCreated > DateTime.Now.AddDays(-1))
	.Execute();
```

## Select Many Dynamic Projections
```c#
var recs = db.SelectManyu(
			dbo.Person.Id, dbo.Person.FirstName, 
			dbo.Person.LastName
		)
		.From(dbo.Person)
		.Where(dbo.Person.DateCreated > DateTime.Now.AddDays(-1))
		.Execute();	
```