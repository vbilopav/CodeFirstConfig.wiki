#Examples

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

Assert.AreEqual("Configured1", MyConfigurableModule.Config.Value1); //ok
Assert.AreEqual(-2, MyConfigurableModule.Config.Value2); //ok
Assert.AreEqual(null, MyConfigurableModule.Config.Value3); //ok
Assert.AreEqual(new DateTime(1977, 5, 19), MyConfigurableModule.Config.Value4); //ok
Assert.AreEqual(null, MyConfigurableModule.Config.Value5); //ok
Assert.AreEqual(MyEnum.Enum2, MyConfigurableModule.Config.Value6); //ok
```

Public writable properties and fields in class `MyConfigurableModule` are configured on first access of static property `MyConfigurableModule.Config`.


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


Console.WriteLine(FirstConfigurableModule.Config.Value1); //outputs "Configured1"
Console.WriteLine(SecondConfigurableModule.Config.Value1); //outputs "Configured1"
Console.WriteLine(FirstConfigurableModule.Config.Value2); //outputs "FirstConfigurableModule.Configured2"
Console.WriteLine(SecondConfigurableModule.Config.Value2); //outputs "SecondConfigurableModule.Configured2"
```