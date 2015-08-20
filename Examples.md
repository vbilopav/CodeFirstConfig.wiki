# Examples

##Basic example

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>      
  <appSettings>
    <add key="Value1" value="Configured1" />
    <add key="Value2" value="-2" />
    <add key="Value3" value="null" />
    <add key="Value4" value="19.5.1977" />
    <add key="Value5" value="null" />
    <add key="Value6" value="Enum2" />
  </appSettings>
</configuration>
```

```csharp
public enum MyEnum { Enum1, Enum2, Enum3 }

public class MyConfigurableModule : ConfigManager<MyConfigurableModule>
{
    public string Value1 { get; set; }
    public int Value2 { get; set; }
    public int? Value3 { get; set; }
    public DateTime Value4 { get; set; }
    public DateTime? Value5 { get; set; }
    public MyEnum Value6 { get; set; }

    public MyConfigurableModule()
    {
        this.Value1 = "Value1";
        this.Value2 = 2;
        this.Value3 = 3;
        this.Value4 = DateTime.Now.AddYears(1);
        this.Value5 = DateTime.Now.AddYears(10);
        this.Value6 = MyEnum.Enum1;
    }
}
...
WriteLine(MyConfigurableModule.Config.Value1); //outputs "Configured1"
WriteLine(MyConfigurableModule.Config.Value2); //outputs "-2"
WriteLine(MyConfigurableModule.Config.Value3); //outputs "" (value is null)
WriteLine(MyConfigurableModule.Config.Value4.ToString("s")); //outputs "1977-05-19T00:00:00"
WriteLine(MyConfigurableModule.Config.Value5); //outputs "" (value is null)
WriteLine(MyConfigurableModule.Config.Value6); //outputs "Enum2"
```
Public writable properties and fields in class `MyConfigurableModule` are configured on first access of static property `MyConfigurableModule.Config`.

Default values set in constructor are overriden by configuration.


## Naming conflict example

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>      
  <appSettings>
    <add key="Value1" value="Configured1" />
    <add key="Value2" value="Configured2" />
    <add key="FirstConfigurableModule.Value2" value="FirstConfigurableModule.Configured2" />
    <add key="SecondConfigurableModule.Value2" value="SecondConfigurableModule.Configured2" />
  </appSettings>
</configuration>
```
```csharp    
public class FirstConfigurableModule : ConfigManager<FirstConfigurableModule>
{
    public string Value1 { get; set; }
    public string Value2 { get; set; }

    public FirstConfigurableModule()
    {
        this.Value1 = "FirstConfigurableModule.Value1";
        this.Value2 = "FirstConfigurableModule.Value2";
    }
}

public class SecondConfigurableModule : ConfigManager<SecondConfigurableModule>
{
    public string Value1 { get; set; }
    public string Value2 { get; set; }

    public SecondConfigurableModule()
    {
        this.Value1 = "SecondConfigurableModule.Value1";
        this.Value2 = "SecondConfigurableModule.Value2";
    }
}
...
WriteLine(FirstConfigurableModule.Config.Value1); //outputs "Configured1"
WriteLine(SecondConfigurableModule.Config.Value1); //outputs "Configured1"
WriteLine(FirstConfigurableModule.Config.Value2); //outputs "FirstConfigurableModule.Configured2"
WriteLine(SecondConfigurableModule.Config.Value2); //outputs "SecondConfigurableModule.Configured2"
```
Both classes share two properties with same name: `Value1` and `Value2`. Property `Value1` is set from configuration to both classes with property `Value1` (defaults are overriden). Value `Configured2` from configuration key `Value2` is ignored since both classes have configuration keys with longer, more specific key names: `FirstConfigurableModule.Value2` and `SecondConfigurableModule.Value2`. Key names with longer, more specific names have higher priority. Key names can include full class name including full namespace.

## Plain-Old-CLR-Object example

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>      
  <appSettings>
    <add key="Value1" value="Configured1" />
    <add key="Value2" value="-2" />
    <add key="Value3" value="null" />
    <add key="Value4" value="19.5.1977" />
    <add key="Value5" value="null" />
    <add key="Value6" value="Enum2" />
  </appSettings>
</configuration>
```
```csharp    
public class MyPocoConfigurableModule
{
    public string Value1 { get; set; }
    public int Value2 { get; set; }
    public int? Value3 { get; set; }
    public DateTime Value4 { get; set; }
    public DateTime? Value5 { get; set; }
    public MyEnum Value6 { get; set; }       
}

public class MyConfigManager : ConfigManager<MyPocoConfigurableModule> { }
...
WriteLine(MyConfigManager.Config.Value1); //outputs "Configured1"
WriteLine(MyConfigManager.Config.Value2); //outputs "-2"
WriteLine(MyConfigManager.Config.Value3); //outputs "" (value is null)
WriteLine(MyConfigManager.Config.Value4.ToString("s")); //outputs "1977-05-19T00:00:00"
WriteLine(MyConfigManager.Config.Value5); //outputs "" (value is null)
WriteLine(MyConfigManager.Config.Value6); //outputs "Enum2"
```