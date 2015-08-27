Basic example demonstrates `CodeFirstConfig` usage via class inheritance. 

However, it is simply enough to access `ConfigManager<ConfigurableClass>.Config` static property. 
This of course, allows different class designs.

### Composit config 

For example, composit config design in classic c# style :
```csharp
public class CompositConfigModuleCs5
{
    public static CompositConfigModuleCs5 Config { get { return ConfigManager<CompositConfigModuleCs5>.Config; } }

    public string Value1 { get; set; }
    public int Value4 { get; set; }
    public DateTime Value7 { get; set; }
    public bool Value10 { get; set; }
      
    public CompositConfigModuleCs5()
    {
        this.Value1 = "Value1";        
        this.Value4 = 4;          
        this.Value7 = DateTime.Now.AddYears(1);          
        this.Value10 = false;        
    }
}
```
Or, if you prefer awesome new c# 6.0 new features:
```csharp
public class CompositConfigModuleCs6
{
    public static CompositConfigModuleCs6 Config => ConfigManager<CompositConfigModuleCs6>.Config;

    public string Value1 { get; set; } = "Value1";
    public int Value4 { get; set; } = 4;
    public DateTime Value7 { get; set; } = DateTime.Now.AddYears(1);
    public bool Value10 { get; set; } = false;
}

```

### POCO config 

Or, simply use direct access (bit or more typing) `ConfigManager<CompositConfigModuleCs6>.Config` for example above, 
so that you can have clean Plain-Old-Common language runtime-Object (POCO) class 
(or DTO as some refer like to refer - Data-Transfer-Object) completely uncoupled. 

Example of POCO class in c# 6.0 style :
```csharp
public class CompositConfigModuleCs6
{
    public string Value1 { get; set; } = "Value1";
    public int Value4 { get; set; } = 4;
    public DateTime Value7 { get; set; } = DateTime.Now.AddYears(1);
    public bool Value10 { get; set; } = false;
}

```
... and later just use this static object:
```csharp
ConfigManager<CompositConfigModuleCs6>.Config;
```
... and that is it.

Good ... but ... this kind of usage will enforce lazy configuration behavior. 
That means that whole configurable object will be configured once - on its very first usage.

## Configurable classes and eager configuration

`CodeFirstConfig` supports eager configuration. 
Thats means that all of your configurable objects in your solution can be configured at the same time, 
usually when application starts, preferably asynchronous - to ensure minimalistic impact to your application performance, 
and also to create custom configuration file if needed.

To use eager configuration - `ConfigManager` class should always inherited to use eager configuration on its generic, configurable class.
For example, following class `CompositConfigModule` can be preconfigured using eager configuration :
```csharp
public class CompositConfigModule1 : ConfigManager<CompositConfigModule1>
{
    public string Value1 { get; set; }
    public int Value4 { get; set; }
    public DateTime Value7 { get; set; }
    public bool Value10 { get; set; }
}
```
... or if you prefer composition over inheritance:
```csharp
public class CompositConfigModule2
{
    private class CompositConfigManager : ConfigManager<CompositConfigModule2> { }
    public static CompositConfigModule2 Config => CompositConfigManager.Config; // c# 6.0
    public string Value1 { get; set; }
    public int Value4 { get; set; }
    public DateTime Value7 { get; set; }
    public bool Value10 { get; set; }
}
```
... this design allows class inheritance using keyword `new`:
```csharp
public class CompositConfigModule3 : CompositConfigModule2
    {
    private class CompositConfigManager : ConfigManager<CompositConfigModule3> { }
    public static new CompositConfigModule3 Config => CompositConfigManager.Config; // c# 6.0

    public string Value100 { get; set; }
    public string Value200 { get; set; }    
}
```
... and, finally, clean POCO class that can be eagerly configured:
```csharp
public class PocoConfigModule
{   
    public string Value1 { get; set; }
    public int Value4 { get; set; }
    public DateTime Value7 { get; set; }
    public bool Value10 { get; set; }
}
...
public class PocoConfigManager : ConfigManager<PocoConfigModule> { }
```
... and thats it, just use manager class instead:
```csharp
PocoConfigManager.Config
```

[[see unit test for this example|https://github.com/vbilopav/CodeFirstConfig/blob/master/CodeFirstConfig.Tests/_CompositConfigExample-ExamplesWikiPage.cs]]