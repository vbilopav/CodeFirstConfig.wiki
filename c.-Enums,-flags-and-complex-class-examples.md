### Enums

`CodeFirstConfig` also supports `Enum` types, for example:

```csharp
public enum MyEnum { Enum1, Enum2, Enum3 }
   
public class MyConfigurableEnumModule : ConfigManager<MyConfigurableEnumModule>
{
    public MyEnum Value1 { get; set; }
    public MyEnum? Value2 { get; set; }
    public MyEnum? Value3 { get; set; }

    public MyConfigurableEnumModule()
    {
        this.Value1 = MyEnum.Enum1;
        this.Value2 = MyEnum.Enum2;
        this.Value3 = null;
    }
}
```
```xml
<?xml version="1.0" encoding="utf-8"?>
<appSettings>
  <add key="Value1" value="Enum2" />
  <add key="Value2" value="null" />
  <add key="Value3" value="Enum1" />  
</appSettings>

```
... and then test:
```csharp
Assert.AreEqual(MyEnum.Enum2, MyConfigurableEnumModule.Config.Value1);
Assert.AreEqual(null, MyConfigurableEnumModule.Config.Value2);
Assert.AreEqual(MyEnum.Enum1, MyConfigurableEnumModule.Config.Value3);
```

[[see unit test for this example|https://github.com/vbilopav/CodeFirstConfig/blob/master/CodeFirstConfig.Tests/_EnumsAndFlagsExample-ExamplesWikiPage.cs]]

### Flags
Flags are also supported:
```csharp
[Flags]
public enum MyFlags { Flag1 = 1, Flag2 = 2, Flag3 = 4 }

public class MyConfigurableFlagsModule : ConfigManager<MyConfigurableFlagsModule>
{
    public MyFlags Value4 { get; set; }
    public MyFlags? Value5 { get; set; }
    public MyFlags? Value6 { get; set; }

    public MyConfigurableFlagsModule()
    {
        this.Value4 = MyFlags.Flag1 | MyFlags.Flag2;
        this.Value5 = MyFlags.Flag2 | MyFlags.Flag3;
        this.Value6 = null;
    }
}
```
```xml
<?xml version="1.0" encoding="utf-8"?>
<appSettings>
  <add key="Value4" value="Flag2, Flag3" />
  <add key="Value5" value="null" />
  <add key="Value6" value="Flag1, Flag2, Flag3" /> 
</appSettings>

```
... and then test:
```csharp
Assert.AreEqual(MyFlags.Flag2 | MyFlags.Flag3, MyConfigurableEnumModule.Config.Value4);
Assert.AreEqual(null, MyConfigurableEnumModule.Config.Value5);
Assert.AreEqual(MyFlags.Flag1 | MyFlags.Flag2 | MyFlags.Flag3, MyConfigurableEnumModule.Config.Value6);
```

[[see unit test for this example|https://github.com/vbilopav/CodeFirstConfig/blob/master/CodeFirstConfig.Tests/_EnumsAndFlagsExample-ExamplesWikiPage.cs]]

### Complex types

`CodeFirstConfig` also supports any other complex type. Deseralization is achieved using json deserialization. 
Example :
```csharp
public class ComplexClass
{
    public string Value1 { get; set; }
    public int Value2 { get; set; }
    public bool Value3 { get; set; }
}

public class ComplexDataStructuresModule
{
    public int[] IntArray { get; set; }
    public string[] StringArray { get; set; }
    public IEnumerable<string> StringEnumerable { get; set; }
    public IDictionary<string, string> StringStringDictionary { get; set; }
    public IDictionary<int, string> IntStringDictionary { get; set; }
    public ComplexClass ComplexClass1 { get; set; }
    public ComplexClass ComplexClass2 { get; set; }
    public IEnumerable<ComplexClass> ComplexClassEnumerable { get; set; }
}

public class ComplexDataStructureManager : ConfigManager<ComplexDataStructuresModule> { }

```
```xml
<?xml version="1.0" encoding="utf-8"?>
<appSettings>
  <add key="IntArray" value="[1, 2, 3]" />  
  <add key="StringArray" value="['first', 'second', 'third']" />  
  <add key="StringEnumerable" value="['first', 'second', 'third', 'fourth']" />
  <add key="StringStringDictionary" value="{'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}" />  
  <add key="IntStringDictionary" value="{1: 'value1', 2: 'value2', 3: 'value3'}" />  
  <add key="ComplexClass1" value="null" />
  <add key="ComplexClass2" value="{Value1: 'value1', Value2: 1, Value3: true}" />  
  <add key="ComplexClassEnumerable" value="[{Value1: 'value1', Value2: 1, Value3: true}, {Value1: 'value2', Value2: 2, Value3: false}, {Value1: 'value3', Value2: 3, Value3: true}]" />  
</appSettings>

```
... and then test:
```csharp
var c = ComplexDataStructureManager.Config;

Assert.AreEqual(3, c.IntArray.Length);
Assert.AreEqual(1, c.IntArray[0]);
Assert.AreEqual(2, c.IntArray[1]);
Assert.AreEqual(3, c.IntArray[2]);

Assert.AreEqual(3, c.StringArray.Length);
Assert.AreEqual("first", c.StringArray[0]);
Assert.AreEqual("second", c.StringArray[1]);
Assert.AreEqual("third", c.StringArray[2]);

Assert.AreEqual(4, c.StringEnumerable.Count());
Assert.AreEqual("first", c.StringEnumerable.ElementAt(0));
Assert.AreEqual("second", c.StringEnumerable.ElementAt(1));
Assert.AreEqual("third", c.StringEnumerable.ElementAt(2));
Assert.AreEqual("fourth", c.StringEnumerable.ElementAt(3));

Assert.AreEqual(3, c.StringStringDictionary.Count());
Assert.AreEqual("value1", c.StringStringDictionary["key1"]);
Assert.AreEqual("value2", c.StringStringDictionary["key2"]);
Assert.AreEqual("value3", c.StringStringDictionary["key3"]);

Assert.AreEqual(3, c.IntStringDictionary.Count());
Assert.AreEqual("value1", c.IntStringDictionary[1]);
Assert.AreEqual("value2", c.IntStringDictionary[2]);
Assert.AreEqual("value3", c.IntStringDictionary[3]);

Assert.AreEqual(null, c.ComplexClass1);

Assert.AreEqual("value1", c.ComplexClass2.Value1);
Assert.AreEqual(1, c.ComplexClass2.Value2);
Assert.AreEqual(true, c.ComplexClass2.Value3);

Assert.AreEqual(3, c.ComplexClassEnumerable.Count());
Assert.AreEqual("value1", c.ComplexClassEnumerable.ElementAt(0).Value1);
Assert.AreEqual(1, c.ComplexClassEnumerable.ElementAt(0).Value2);
Assert.AreEqual(true, c.ComplexClassEnumerable.ElementAt(0).Value3);
Assert.AreEqual("value2", c.ComplexClassEnumerable.ElementAt(1).Value1);
Assert.AreEqual(2, c.ComplexClassEnumerable.ElementAt(1).Value2);
Assert.AreEqual(false, c.ComplexClassEnumerable.ElementAt(1).Value3);
Assert.AreEqual("value3", c.ComplexClassEnumerable.ElementAt(2).Value1);
Assert.AreEqual(3, c.ComplexClassEnumerable.ElementAt(2).Value2);
Assert.AreEqual(true, c.ComplexClassEnumerable.ElementAt(2).Value3);
```

[[see unit test for this example|https://github.com/vbilopav/CodeFirstConfig/blob/master/CodeFirstConfig.Tests/_EnumsAndFlagsExample-ExamplesWikiPage.cs]]
