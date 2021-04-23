dbExpression supports [runtime configuration](/Runtime-Configuration) using dependency injection via the NuGet package [HatTrick.DbEx.MsSql.Extensions.DependencyInjection](https://www.nuget.org/profiles/HatTrickLabs).  When dbExpression is configured via extension methods on ```IServiceCollection```, all default services and factories used by dbExpression are added to and retrieved from the service collection.  The configuration delegate for configuring a runtime database will additionally include the service provider, which can be used to get services necessary to configure dbExpression.

See ```Startup.cs``` in the [server side blazor sample](https://github.com/HatTrickLabs/db-ex/blob/master/samples/mssql/ServerSideBlazorApp/Startup.cs) for example configuration using dependency injection.

The following is the basic boilerplate code from an ASP.NET Core web application (note the subtle difference of the use of ```services.AddDbExpression``` in contrast to ```dbExpression.Configure``` discussed in [Advanced Runtime Configuration](Advanced-Runtime-Configuration)):

```c#
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfiguration Configuration { get; }

    // This method gets called by the runtime. Use this method to add services to the container.
    // For more information on how to configure your application, visit https://go.microsoft.com/fwlink/?LinkID=398940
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
    
    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        //if you have middleware that uses dbExpression, ensure they are listed with their "Use<Middelware>()" equivalent AFTER UseDbExpression.
        app.UseDbExpression();
    }
}
```
Also note the addition of ```app.UseDbExpression()``` in the ```Configure``` method.  This line is ***required*** and must be listed before any other middleware that executes queries using dbExpression.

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
            return new AuthenticatedUpdateQueryExpression { Principal = HttpContext.User };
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