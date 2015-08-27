### ConfigSetting class

- `SaveConfigFile`: default value is true. Configuration file will be written.

- `ConfigFileName`: default config file name is `CodeFirstAppSettings.config` in your application root;

- `ConfigFileFormat`: default file format if xml configuration `appSettings`. Config file format can also be `json`.

- `WriteUnbinedAppSettings`: if true, values present in configuration and not binded to any config class will also be written (copied) to new config file. This is useful when newly created config is referenced from your main configuration `configSource="CodeFirstAppSettings.config"` and we wish to keep previous values. Applies only to `ConfigFileFormat`=`appSettings`. Default is true.

- `EnableFileWatcher`: if enabled every file change in your config file will trigger reconfiguration process. Note that after reconfiguration is done, file will be recreated again if `SaveConfigFile` is true. Default for this value is true.

- `EnableTimer`: enables timely reconfiguration periods. This is useful when using database configuration and we don't have access to application server to trigger reconfiguration usually by "touching" config file. Default for this value is false.

- `TimerMinutes`: number of minutes for timely reconfiguration periods. Default is 5 minutes.

- `ThrowOnConfigureException`: if enabled configuration and reconfigurations processes will throw exceptions when encounters errors. Otherwise exceptions are suppressed and default values are used. Eventual exceptions can be accessed through `Configuration.Exception` static property. Also, eventual exceptions on configuration and reconfiguration processes are written to config file in form of comment.  Default for this value is false.

