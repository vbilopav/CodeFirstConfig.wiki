`CodeFirstConfig` contains one configurable utility class - `App`. It is used to identify application or application instance, but it also have some other useful properties:

- `InstanceHash` static, string, readonly - Unique hash string per application instance.

- `IsWebApp` static, bool, readonly - True if application running under web context.

- `IsDebugConfiguration` static, bool, readonly - True if application was built under debug configuration

- `Debugging` static, bool, readonly - True if debugger is currently attached.

- `Testing` static, bool, readonly - True if testing session is in progress.

- `BinFolder` static, string, readonly - Binary folder.
                       
- `Name` configurable string - Application name. Default is short main entry assembly name.

- `Id` configurable string - Application Id. Used by database configuration to identify application. Default is application name or last entry in name if using dotted naming convention,

- `InstanceId` configurable string - Instance Id. Used by database configuration to identify application instance. Default is id with instance hash.

- `Folder` configurable string - Application folder. Default is application base directory.

- `DataFolder` configurable string - Application data folder. Default is folder with `Data` (or `App_data` for web applications) subfolder.

- `Version` configurable string - Application version. Default is main entry assembly version.