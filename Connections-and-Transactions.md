## Get and Manage a Connection
When executing a singular QueryExpression, there is typically no need to manually manage the underlying connection.  If you call ```Execute``` on any QueryExpression without providing a connection, the execution pipeline handles acquiring, opening, closing and disposing the underlying connection for you.  For instances where direct management of the connection is needed, you can retrieve an ISqlConnection from ```db.GetConnection()```.
```c#
using (ISqlConnection connection = db.GetConnection())
{
    connection.Open();
    db.SelectOne(dbo.Person.LastName)
        .From(dbo.Person)
        .Where(dbo.Person.Id == 3)
        .Execute(connection);
    connection.Close(); //optional when inside using
}
```

The dbExpression execution pipeline is built directly on top of ADO.NET.  The ```ISqlConnection``` interface returned from the ```db.GetConnection()``` in the example above is an abstract representation of the underlying ADO.NET connection objects.  If you need one of the underlying types, you can easily get to them.
```c#
using (ISqlConnection connection = db.GetConnection())
{
    SqlConnector sc = (SqlConnector)connection; //get the actual SqlConnector
    IDbConnection idbConn = connection.DbConnection; //get the underlying ADO.NET IDbConnection
    SqlConnection sqlConn = (SqlConnection)idbConn; //get the underlying ADO.NET SqlConnection
}
```


## Transactions
The example below demonstrates how to execute multiple QueryExpressions within a single transaction.  
```c#
var p = new Person() { ... };
var a = new Address() { ... }
using (ISqlConnection c = db.GetConnection()) //aquire a connection
{
    try
    {
        c.Open(); //open the connection
        c.BeginTransaction();// begin the transaction

        //the connection is provided on each expression exection
        db.Insert(p).Into(dbo.Person).Execute(c);
        db.Insert(a).Into(dbo.Address).Execute(c);
        var pa = new PersonAddress() { PersonId = p.id, AddressId = a.id };
        db.Insert(pa).Into(dbo.PersonAddress).Execute(c)

        c.CommitTransaction()// all is good, commit the transaction
        c.Close(); //optional when within using
    }
    catch
    {
        c.RollbackTransaction(); //something exploded, roll the entire transaction back
    }
}
```