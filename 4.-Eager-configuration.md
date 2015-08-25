To configure all config objects use following line :

```csharp
Configurator.Configure();
```
or asynchronously:
```csharp
Configurator.ConfigureAsync();
```
Note that this will configure only classes which `ConfigManager` is overridden. 

For example:
```csharp
public class ComplexDataStructureManager : ConfigManager<ComplexDataStructuresModule> { }
```
Class `ComplexDataStructuresModule` will be configured. And class used only direct via `ConfigManager<>` will not.

Call `Configurator.Configure();` can be only called once per application domain. Every subsequent call should be:
```csharp
Configurator.Reconfigure();
```
or asynchronously:
```csharp
Configurator.ReconfigureAsync();
```

Differences between these two calls are:

1. `Configure` will configure only classes that are not previously configured (via lazy configuration), and `Reconfigure` will reconfigure all classes.

2. `Reconfigure` will refresh `appSetting` configuration section and `Configure` will not. 


Signature of `Configure` and `ConfigureAsync` static methods are following:
```csharp
IDictionary<string, object> Configure(ConfigSettings settings = null)
IDictionary<string, object> Configure(DbConfigOptions databaseOptions, ConfigSettings settings = null)
IDictionary<string, object> ConfigureAsync(ConfigSettings settings = null)
IDictionary<string, object> ConfigureAsync(DbConfigOptions databaseOptions, ConfigSettings settings = null)
```
Each method returns dictionary with configured objects. Each method has two optional parameters:

- `settings`: configuration settings. If not defined, default settings will be used.

- `databaseOptions`: database options, for configuration from database. If not defined, no database options will be used.

### Default configuration setting:

- `SaveConfigFile`: default value is true. Configuration file will be written.

- `ConfigFileName`: default config file name is `CodeFirstAppSettings.config` in your application root;

- `ConfigFileFormat`: default file format if xml configuration `appSettings`. Config file format can also be `json`.

- `WriteUnbinedAppSettings`: if true, values present in configuration and not binded to any config class will also be written (copied) to new config file. This is useful when newly created config is referenced from your main configuration `configSource="CodeFirstAppSettings.config"` and we wish to keep previous values. Applies only to `ConfigFileFormat`=`appSettings`. Default is true.

- `EnableFileWatcher`: if enabled every file change in your config file will trigger reconfiguration process. Note that after reconfiguration is done, file will be recreated again if `SaveConfigFile` is true. Default for this value is true.

- `EnableTimer`: enables timely reconfiguration periods. This is useful when using database configuration and we don't have access to application server to trigger reconfiguration usually by "touching" config file. Default for this value is false.

- `TimerMinutes`: number of minutes for timely reconfiguration periods. Default is 5 minutes.

- `ThrowOnConfigureException`: if enabled configuration and reconfigurations processes will throw exceptions when encounters errors. Otherwise exceptions are suppressed and default values are used. Eventual exceptions can be accessed through `Configuration.Exception` static property. Also, eventual exceptions on configuration and reconfiguration processes are written to config file in form of comment.  Default for this value is false.

