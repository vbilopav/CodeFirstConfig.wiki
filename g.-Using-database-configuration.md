To use database configuration just pass `DbConfigOptions` type object to `Configure` method call. However, `DbConfigOptions` is abstract class and actual implementation must implement data access layer for specific database. There are two implementations included in package, one for SQL Server `SqlConfigOptions` and one SQL Server Compact Edition is separate assembly `SqlCeConfigOptions`.

### `SqlConfigOptions`

To configure `SqlConfigOptions`:

```csharp
public class MvcApplication : System.Web.HttpApplication
{
   static MvcApplication()
   {
      Configurator.ConfigureAsync(new SqlConfigOptions("connectionStringName"));
   }
...
```

Only parameter in `SqlConfigOptions` constructor is your connection string name.

This will in designated database check if schema with name `Config` exists and if not it will create the following:

- `Config` database schema.

- `Config.Values` database table. This table contains your configuration values. Keys are in unique ´Keys´ column, which is primary key, and values are in `Value` column. You may also designate to which application or application instance value applies. Just enter values into `ApplicationId` or `InstanceId` or leave them `null` if you want to apply values to all applications or to all instances. `ApplicationId` and `InstanceId` will match `App.Id` and `App.InstanceId` values in built-in `App` configurable class.

- `Config.Instances` database table

- `Config.Values_Select` stored procedure, used internally for selecting values.

- `Config.Instance_Insert` stored procedure, used internally for instance insertion.

> **Configuration values from database will always override any configuration values from configuration file with same keys!**


