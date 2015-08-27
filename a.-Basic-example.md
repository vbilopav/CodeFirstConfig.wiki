This example demonstrates basic usage with most primitive types.

Here we have configurable class with some default values in constructor:
```csharp
public class MyConfigurableBasicModule : ConfigManager<MyConfigurableBasicModule>
{
    public string Value1 { get; set; }
    public string Value2 { get; set; }
    public string Value3 { get; set; }

    public int Value4 { get; set; }
    public int? Value5 { get; set; }
    public int? Value6 { get; set; }

    public DateTime Value7 { get; set; }
    public DateTime? Value8 { get; set; }
    public DateTime? Value9 { get; set; }

    public bool Value10 { get; set; }
    public bool? Value11 { get; set; }
    public bool? Value12 { get; set; }

    public double Value13 { get; set; }
    public double? Value14 { get; set; }
    public double? Value15 { get; set; }

    public decimal Value16 { get; set; }
    public decimal? Value17 { get; set; }
    public decimal? Value18 { get; set; }

    public MyConfigurableBasicModule()
    {
        this.Value1 = "Value1";
        this.Value2 = "Value2";
        this.Value3 = null;

        this.Value4 = 4;
        this.Value5 = 5;
        this.Value6 = null;

        this.Value7 = DateTime.Now.AddYears(1);
        this.Value8 = DateTime.Now.AddYears(10);
        this.Value9 = null;

        this.Value10 = false;
        this.Value11 = true;
        this.Value12 = null;

        this.Value13 = 1.234;
        this.Value14 = 3.456;
        this.Value15 = null;

        this.Value16 = 1.234M;
        this.Value17 = 3.456M;
        this.Value18 = null;
    }
}
```
Ok, let's make some changes through config file:
```xml
<?xml version="1.0" encoding="utf-8"?>
<appSettings>
  <add key="Value1" value="Configured1" />
  <add key="Value2" value="null" />
  <add key="Value3" value="Configured3" />
  
  <add key="Value4" value="-2" />  
  <add key="Value5" value="null" />
  <add key="Value6" value="-4" />
  
  <add key="Value7" value="1977-05-19" />
  <add key="Value8" value="null" />
  <add key="Value9" value="17.8.2015" />

  <add key="Value10" value="false" />
  <add key="Value11" value="null" />
  <add key="Value12" value="true" />
  
  <add key="Value13" value="5.678" />
  <add key="Value14" value="null" />
  <add key="Value15" value="9.123" />

  <add key="Value16" value="5.678" />
  <add key="Value17" value="null" />
  <add key="Value18" value="9.123" />
</appSettings>
```

`MyConfigurableBasicModule.Config` will always hold values from configuration files:

```csharp
Assert.AreEqual("Configured1", MyConfigurableBasicModule.Config.Value1);
Assert.AreEqual(null, MyConfigurableBasicModule.Config.Value2);
Assert.AreEqual("Configured3", MyConfigurableBasicModule.Config.Value3);

Assert.AreEqual(-2, MyConfigurableBasicModule.Config.Value4);
Assert.AreEqual(null, MyConfigurableBasicModule.Config.Value5);
Assert.AreEqual(-4, MyConfigurableBasicModule.Config.Value6);

Assert.AreEqual(new DateTime(1977, 5, 19), MyConfigurableBasicModule.Config.Value7);
Assert.AreEqual(null, MyConfigurableBasicModule.Config.Value8);
Assert.AreEqual(new DateTime(2015, 8, 17), MyConfigurableBasicModule.Config.Value9);

Assert.AreEqual(false, MyConfigurableBasicModule.Config.Value10);
Assert.AreEqual(null, MyConfigurableBasicModule.Config.Value11);
Assert.AreEqual(true, MyConfigurableBasicModule.Config.Value12);

Assert.AreEqual(5.678, MyConfigurableBasicModule.Config.Value13);
Assert.AreEqual(null, MyConfigurableBasicModule.Config.Value14);
Assert.AreEqual(9.123, MyConfigurableBasicModule.Config.Value15);

Assert.AreEqual(5.678M, MyConfigurableBasicModule.Config.Value16);
Assert.AreEqual(null, MyConfigurableBasicModule.Config.Value17);
Assert.AreEqual(9.123M, MyConfigurableBasicModule.Config.Value18);
```

In this example `MyConfigurableBasicModule.Config` is configured on first access. 

However, `CodeFristConfig` can work differently. 
All configurable classes (derived from `ConfigManager`) can configured at the same time synchronously or asynchronously.
Configuration process can be triggered from code or on file change.

This example shows usage of only few primitive types, `CodeFirstConfig` supports all of available primitive types (nullable or non nullable).
`NULL` value is indicated by literal "null" value (case insensitive), so, only limitation is literal "null" string.



[[see unit test for this example|https://github.com/vbilopav/CodeFirstConfig/blob/master/CodeFirstConfig.Tests/_BasicExample-ExamplesWikiPage.cs]]