## Get and Manage a Connection
When executing a singulare expression, there is typically no need to manually manage the underying connection.  If you call *.Execute()* on any expression without providing a connection, the execution pipeline handles aquiring, opening, closing and disposing the underlying connection for you.  For instances where direct management of the connection is needed, you can retrieve an ISqlConnection from *db.GetConnection()*.
```c#
using (ISqlConnection c = db.GetConnection())
{
    c.Open();
    db.SelectOne(dbo.Person.LastName)
        .From(dbo.Person)
        .Where(dbo.Person.Id == 3)
        .Execute(c);
    c.Close(); //optional
}
```

The dbExpression execution pipeline is built directly on top of ADO.NET.  The *ISqlConnection* interface returned from the *db.GetConnection()* in the example above is an abastract representation of the underlying ADO.NET connection objects.  If for any reason you need one of the underlying types, you can easily get to them.
```c#
using (var c = db.GetConnection())
{
    SqlConnector sc = (SqlConnector)conn; //get the actual SqlConnector
    IDbConnection idbConn = conn.DbConnection; //get the underlying ADO.NET IDbConnection
    SqlConnection sqlConn = (SqlConnection)idbConn; //get the underlying ADO.NET SqlConnection
}
```


## Transactions
To execute multiple expressions within a transaction you can aquire a connection, open the connection, begin the transaction and pass the connection into each expression on execute.
```c#
var p = new Person() { ... };
var a = new Address() { ... }
using (ISqlConnection c = db.GetConnection())
{
    try
    {
        c.Open();
        c.BeginTransaction();

        db.Insert(p).Into(dbo.Person).Execute(c);
        db.Insert(a).Into(dbo.Address).Execute(c);
        var pa = new PersonAddress() { PersonId = p.id, AddressId = a.id };
        db.Insert(pa).Into(dbo.PersonAddress).Execute(c)

        c.CommitTransaction()
        c.Close(); //optional
    }
    catch
    {
        c.RollbackTransaction();
    }
}
```