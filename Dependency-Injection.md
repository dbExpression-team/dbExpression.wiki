dbExpression supports runtime configuration using dependency injection via the NuGet package [HatTrick.DbEx.MsSql.Extensions.DependencyInjection](https://www.nuget.org/profiles/HatTrickLabs).  When dbExpression is configured via extension methods on ```IServiceCollection```, all default services and factories used by dbExpression are registered with the service collection.  The configuration delegate for configuring a runtime database will additionally include the service provider, which can be used to get services necessary to configure dbExpression.

See ```Startup.cs``` in the [server side blazor sample](https://github.com/HatTrickLabs/dbExpression/blob/master/samples/mssql/ServerSideBlazorApp/Startup.cs) for example configuration using dependency injection.

The following is the basic boilerplate code from an ASP.NET Core web application (note the subtle difference of the use of ```services.AddDbExpression``` in contrast to ```dbExpression.Configure``` discussed in [Advanced Runtime Configuration](Advanced-Runtime-Configuration)):

```c#
public class Startup
{
    ...

    public void ConfigureServices(IServiceCollection services)
    {
        //add dbExpression dependencies to the service collection.  Note in the configuration of a specific database,
        //the delegate contains the ServiceProvider, which can be used to resolve services
        services.AddDbExpression(
            dbex => dbex.AddMsSql2019Database<CRMDatabase>(
                    (serviceProvider, database) =>
                        database.ConnectionString.Use(Configuration.GetConnectionString("Default"))
                )
            );
    }
    
    ...
}
```

The ```CRMDatabase``` can now be used in any services depending on it.  For example, here is a service/facade that has a constructor argument typed as the ```CRMDatabase```:

```c#
...

public class CustomerService
{
    private readonly CRMDatabase db;
    
    public CustomerService(CRMDatabase db)
    {
        this.db = db ?? throw new ArgumentNullException(nameof(db));
    }
    
    public async Task<IList<Customer>> GetCustomersAsync(int offset, int limit)
    {
        return await db.SelectMany<Customer>()
            .From(dbo.Customer)
            .OrderBy(
                dbo.Customer.LastName, 
                dbo.Customer.FirstName
            )
            .Offset(offset)
            .Limit(limit)
            .ExecuteAsync();
    }
}

...

```

## Database Lifetime
When registering a database with the service collection via the Add method, a method parameter exists that accepts a lifetime of the database.  Each call to retrieve an instance of the runtime database will honor this lifetime.  By default, all services are registered as Singletons.  Singletons work the best for most cases, don't change it unless you have a real reason to.  To add a database with a Transient lifetime:
```c#
...
services.AddDbExpression(
            dbex => dbex.AddMsSql2019Database<CRMDatabase>(
                    (serviceProvider, database) =>
                        database.ConnectionString.Use(Configuration.GetConnectionString("Default")),
                    lifetime: ServiceLifetime.Transient //<- every call to the service provider for a runtime database will get a new instance
                )
            );
 ...
 ```

## Registering Custom Services
To register your own implementation of a service, simply add a registration for the service (either before or after the call to ```AddDbExpression```).  For example, given the following code which stores the current Principal with the QueryExpression (to be accessed in events, element appenders, etc):

```c#
public class AuthenticatedUpdateQueryExpression : UpdateQueryExpression
{
    public ClaimsPrincipal Principal { get; set; }
}
```
and the factory to create instances:
```c#
public class AuthenticatedQueryExpressionFactory : QueryExpressionFactory
{
    public override T CreateQueryExpression<T>()
    {
        if (typeof(T) == typeof(UpdateQueryExpression))
        {
            //some valid context accessor, this is used solely for demonstration
            return new AuthenticatedUpdateQueryExpression { Principal = HttpContext.User };
        }

        return base.CreateQueryExpression<T>();
    }
}
```

This factory can then be registered with the service collection:

```c#
...
    services.AddSingleton<IQueryExpressionFactory,AuthenticatedQueryExpressionFactory>();
    
    services.AddDbExpression(
        dbex => dbex.AddMsSql2019Database<CRMDatabase>(
                (serviceProvider, database) =>
                    database.ConnectionString.Use(Configuration.GetConnectionString("Default"))
            )
        );
...
```

Now, all QueryExpressions for UPDATE operations will be backed by an instance of your custom ```AuthenticatedUpdateQueryExpression```.

## Registering Custom Services per Database
When working with multiple databases in the same project, it is sometimes necessary to register services for use with dbExpression that are database specific.  For this case, the ```AddDbExpression``` method includes a parameter that enables these database specific registrations. 

> Note that the provided implementation does not use child containers (the correct way) as Microsoft does not support child containers.  So while you can register database specific services, the registered concrete implementations MUST be different types.  If you register the same implementation type globally and with one or more databases, the last registration wins.

For example, given the following startup using two distinct databases:
```c#
public class Startup
{
    ...

    public void ConfigureServices(IServiceCollection services)
    {
        //add dbExpression dependencies to the service collection.  Note in the configuration of a specific database,
        //the delegate contains the ServiceProvider, which can be used to resolve services
        services.AddDbExpression(
        
            dbex => dbex.AddMsSql2019Database<CRMDatabase>(
                    (serviceProvider, database) =>
                        database.ConnectionString.Use(Configuration.GetConnectionString("CRM"))
                ),
             
            dbex => dbex.AddMsSql2014Database<SalesDatabase>(
                    (serviceProvider, database) =>
                        database.ConnectionString.Use(Configuration.GetConnectionString("Sales"))
                )
            );
    }
    
    ...
}
```

Following the example from above, let's say the ```AuthenticatedQueryExpressionFactory``` only has relevance in the "CRM" database.  In this case, instead of registering the service "outside" of the dbExpression configuration delegate, use the overload for adding a specific database to register the service for that database only:

```c#
public class Startup
{
    ...

    public void ConfigureServices(IServiceCollection services)
    {
        //add dbExpression dependencies to the service collection.  Note in the configuration of a specific database,
        //the delegate contains the ServiceProvider, which can be used to resolve services
        services.AddDbExpression(
        
            dbex => dbex.AddMsSql2019Database<CRMDatabase>(
                    (serviceProvider, database) =>
                        database.ConnectionString.Use(Configuration.GetConnectionString("CRM")),
                        
                    databaseServiceCollection: s => s.AddSingleton<IQueryExpressionFactory, AuthenticatedQueryExpressionFactory>()
                ),
                
            dbex => dbex.AddMsSql2014Database<SalesDatabase>(
                    (serviceProvider, database) =>
                        database.ConnectionString.Use(Configuration.GetConnectionString("Sales"))
                )
            );
    }
    
    ...
}
```
Now, all QueryExpressions for UPDATE operations for the "CRM" database will be backed by an instance of your custom ```AuthenticatedUpdateQueryExpression```, while UPDATE operations for the "Sales" database will use the default instance of ```IQueryExpressionFactory```.