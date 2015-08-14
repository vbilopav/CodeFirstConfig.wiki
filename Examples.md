#Examples

##Basic example

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>      
  <appSettings>
    <add key="Value1" value="Configured1" />
    <add key="Value2" value="Configured2" />
    <add key="Value3" value="4" />
  </appSettings>
</configuration>
```

```csharp
public class MyConfigurableModule : ConfigManager<MyConfigurableModule>
{
    public string Value1 { get; set; };
    public string Value2 { get; set; };
    public int Value3 { get; set; };

    public MyConfigurableModule()
    {
        this.Value1 = "Value1";
        this.Value2 = "Value2";
        this.Value3 = 3;
    }
}

Console.WriteLine(MyConfigurableModule.Config.Value1); //outputs "Configured1"
Console.WriteLine(MyConfigurableModule.Config.Value2); //outputs "Configured2"
Console.WriteLine(MyConfigurableModule.Config.Value3); //outputs "4"
```

Public writable properties and fields in class `MyConfigurableModule` are configured on first access of static property `MyConfigurableModule.Config`.
