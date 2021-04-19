Enums are fully supported in dbExpression. Enums are challenging in the context of SQL queries, as they are almost always defined within an application domain and have to be "translated" to their numeric or string equivalent for persistence in the target database.  dbExpression itself doesn't (and can't) understand something like ```MySuperDuperEnum``` that is defined in your code. To use enums, you must tell dbExpression a little about them:

* The fully qualified type name of your enum
* Where you plan to use them
* How you would like to convert them to and from the target database

## Scaffolding Enums
To scaffold enums, the *dbex.config.json* file must list the fully qualified type names of each enum.  Given the enums in the [sample project](https://github.com/HatTrickLabs/db-ex/blob/release/0.7/samples/mssql/NetCoreConsoleApp/Data/_TypeCode.cs), we'll list those in the ```enums``` array of the configuration file (see [scaffold generation for enums](Advanced-Scaffold-Generation#enum-declaration) for more information):
```json
{
...
"enums": [
        "SimpleConsole.Data.AddressType",
        "SimpleConsole.Data.GenderType",
        "SimpleConsole.Data.ProductCategoryType",
        "SimpleConsole.Data.PaymentMethodType",
        "SimpleConsole.Data.PaymentSourceType",
        "SimpleConsole.Data.AccessAuditResult"
    ]
...
}
```

The scaffolding process needs to know where you would like to use one of the enum types instead of the inferred default mapping.  For example, if the *AddressType* column in the *Address* table has a DbType of ```int``` and allows null, the scaffolded property of the ```Address``` entity would contain a property named ```AddressType``` with a CLR type of ```int?```.  To change this property type from the CLR type ```int?``` to ```AddressType?```, an override must be provided in the *dbex.config.json* configuration file:
```json
{
    ...
    {
        "apply": {
            "clrType": "SimpleConsole.Data.AddressType?",
            "to": {
                "path": "dbo.Address.AddressType"
            }
        }
    }
    ...
}
```
This configuration indicates that for the column *dbo.Address.AddressType* the scaffolded property type will be the CLR type ```AddressType?``` for the property named ```AddressType``` on the ```Address``` entity when code is scaffolded.

*This is all you need to do if the enum is stored as it's numeric enum value.*

## Persisting Enum Values as Strings
To persist enum values as strings, additional configuration is required.  This configuration is provided in the startup of your application (see [runtime configuration for data type conversions](Advanced-Runtime-Configuration#conversions) for more context):

```c#
dbExpression.Configure(
    dbex => {

        dbex.AddMsSql2019Database<SimpleConsoleDb>(
            database => {
                ...
                database.Conversions.UseDefaultFactory(defaultFactory =>
                    defaultFactory
                        .OverrideForEnumType<AddressType>().PersistAsString()
                        .OverrideForEnumType<PaymentMethodType>().PersistAsString()
                );
                ...
            }
        );
    }
);
```

This runtime configuration specifies that **all** uses of ```AddressType``` and ```PaymentMethodType``` CLR type are persisted as the string value of the enum.

**At this time, dbExpression does not support persisting an enum type as a string in one table and it's numeric value in another table.  Configuration to persist an enum type as a string is global.**
                
