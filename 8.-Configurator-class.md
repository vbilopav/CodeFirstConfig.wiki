Configurator class exposes functionality of `CodeFirstConfig`. It defines following static public properties and methods:

- `Action<ConfigAfterSetEventArgs> OnAfterSet` - Gets or sets event which is triggered after value is set as defined by `ConfigSettingsAttribute` atrribute.

- `Action<ConfigBeforeSetEventArgs> OnBeforeSet` - Gets or sets event which is triggered before value is set as defined by `ConfigSettingsAttribute` atrribute. This also allows cancellation via event arguments.

- `Action<ModelConfiguredEventArgs> OnModelConfigured` - Gets or sets event which is triggered after particular is configured.

- `Action<ConfigErrorEventArgs> OnError`- Gets or sets event which is triggered on error during configuration process.

- `ConfigSettings ConfigSettings` - Gets current configuration settings instance. You can set configuration settings via this property is you are using lazy configuration.

- `AggregateException Exception` - Gets exceptions occurred during last configuration process.

- `IDictionary<string, object> Current`  - Gets current configuration dictionary.

- `void SetConfigTypesFunc(Func<IEnumerable<Type>> func)` - Sets custom delegate function which returns all configurable types in your application used for eager configuration. Default is all types in current domain in all assemblies not in global assembly cache and not signed, and where type is derived from generic `ConfigManager<>`.

- `string SerializeCurrent()` - Serializes current dictionary to string using format from configuration settings.

- `void SerializeCurrent(TextWriter writer)` - Serializes current dictionary to given text writer using format from configuration settings.

- `string SerializeCurrent(ConfigFormat format)` - Serializes current dictionary to string in given format. 

- `void SerializeCurrent(TextWriter writer, ConfigFormat format)` - Serializes current dictionary to givent text writer in given format.

- `IDictionary<string, object> Configure(ConfigSettings settings = null)` - Configures all configurable types in project which are not yet configured. Uses default configuration settings if optional parameter for configuration settings is not used. Returns configuration dictionary.

- `IDictionary<string, object> Configure(DbConfigOptions databaseOptions, ConfigSettings settings = null)` - Configures all configurable types in solution which are not yet configured with given database options. Uses default configuration settings if optional parameter for configuration settings is not used. Returns configuration dictionary.

- `async Task<IDictionary<string, object>> ConfigureAsync(ConfigSettings settings = null)` - Async version.

- `async Task<IDictionary<string, object>> ConfigureAsync(DbConfigOptions databaseOptions, ConfigSettings settings = null)` - Async version.

- `void SetDatabaseOptions(DbConfigOptions databaseOptions)` - Sets database options. If you are not using eager configuration (`Configure` method), you may want to set database configuration options with this method.

- `IDictionary<string, object> Reconfigure()` - Reconfigures all configurable types in solution. Returns configuration dictionary.

- `async Task<IDictionary<string, object>> ReconfigureAsync()` - Async version.