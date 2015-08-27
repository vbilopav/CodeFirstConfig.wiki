Let's assume we have a web application called `WebExample`. This web application have standard `appSetting` configuration section:

```xml
  <appSettings>
    <add key="webpages:Version" value="3.0.0.0" />
    <add key="webpages:Enabled" value="false" />
    <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
  </appSettings>
```

and in it, we have one configurable class with various types (for demonstration purpose):

```csharp
    public enum TestEnum { Enum1, Enum2, Enum3 }

    public class SampleClass
    {
        public string StringValue1 { get; set; } = "StringValue1";
        public string StringValue2 { get; set; }

        public int? IntValue1 { get; set; } = 1;
        public int? IntValue2 { get; set; }

        public TestEnum EnumValue1 { get; set; } = TestEnum.Enum2;
        public TestEnum? EnumValue2 { get; set; } = null;

        public DateTime DateTimeValue1 { get; set; } = DateTime.Now;
        public DateTime? DateTimeValue2 { get; set; } = DateTime.Now;
    }

    public class SampleClassConfigManager : ConfigManager<SampleClass> {}
```

To create configuration file, all we have to do is add following line to beggining of our application: 

```csharp
public class MvcApplication : System.Web.HttpApplication
{
   static MvcApplication()
   {
      Configurator.ConfigureAsync();
   }
...
```

This line will execute inside static constructor of your `MvcApplication` only once per application and before `Application_Start` event starts - asynchronously. Now, if `Application_Start` needs any of configuration values, it will have to wait until asynchronous process is over, since values ares locked, and, it usually is since process is pretty fast.

If it is used with default settings, like in example above, it will create file `CodeFirstAppSettings.config` in you application root. This file will contain all of your configured values in your application as well as unbinded values from your `appSetting` configuration section. File will look like this:

```xml
<!--
Timestamp: 2015-08-24T15:26:33.3443618+02:00
App:  {"Name":"WebExample","Id":"WebExample","InstanceId":"WebExample8b18","Web":true,"Debug":true,"Debugging":false,"Testing":false}
Settings:  {"SaveConfigFile":true,"ConfigFileName":"C:\\Dev\\CodeFirstConfig\\WebExample\\CodeFirstAppSettings.config","WriteUnbinedAppSettings":true,"EnableFileWatcher":true,"ConfigFileFormat":"AppConfig","EnableTimer":false,"TimerMinutes":5,"ThrowOnConfigureException":false}
-->

<appSettings>
	<!--CodeFirstConfig application settings-->
	<add key="App.Name" value="WebExample" />
	<add key="App.Id" value="WebExample" />
	<add key="App.InstanceId" value="WebExample8b18" />
	<add key="App.Folder" value="C:\Dev\CodeFirstConfig\WebExample\" />
	<add key="App.DataFolder" value="C:\Dev\CodeFirstConfig\WebExample\App_Data" />
	<add key="App.Version" value="1.0.0.0" />

	<add key="WebExample.SampleClass.StringValue1" value="StringValue1" />
	<add key="WebExample.SampleClass.StringValue2" value="null" />
	<add key="WebExample.SampleClass.IntValue1" value="1" />	<!--nullable-->
	<add key="WebExample.SampleClass.IntValue2" value="null" />	<!--nullable-->
	<add key="WebExample.SampleClass.EnumValue1" value="Enum2" />	<!--enum TestEnum { Enum1, Enum2, Enum3 }-->
	<add key="WebExample.SampleClass.EnumValue2" value="null" />	<!--nullable enum TestEnum { Enum1, Enum2, Enum3 }-->
	<add key="WebExample.SampleClass.DateTimeValue1" value="2015-08-24T15:26:33" />
	<add key="WebExample.SampleClass.DateTimeValue2" value="2015-08-24T15:26:33" />	<!--nullable-->

	<!--Unbinded-->
	<add key="webpages:Version" value="3.0.0.0" />
	<add key="webpages:Enabled" value="false" />
	<add key="ClientValidationEnabled" value="true" />
	<add key="UnobtrusiveJavaScriptEnabled" value="true" />
</appSettings>
```

File contains comment section with you timestamp, application info and current configuration settings. It shows  three sections of configurations. First is built-in with keys `App.*` and contains configurable application info. Second is `SampleClass` form this example and last, with comment `Unbinded` contains copied values from main configuration, not binded to any class.

Now, you can use this file as is just for informational purposes, to see what configuration you currently running,  but you can also use it to refresh configuration without application restart. To disable this behavior, just override default configuration settings and disable `EnableFileWatcher` like this:

```csharp
public class MvcApplication : System.Web.HttpApplication
{
   static MvcApplication()
   {
      Configurator.ConfigureAsync(new ConfigSettings { EnableFileWatcher = false });
   }
...
```

Next thing would be to start using *this* file as you main configuration source. So, open you main configuration file (probably `Web.config`), comment out your `appSeetings` section, and add another one that points to our newly created file `CodeFirstAppSettings.config`:

 ```xml
  <appSettings configSource="CodeFirstAppSettings.config"></appSettings>
      
  <!--<appSettings>
    <add key="webpages:Version" value="3.0.0.0" />
    <add key="webpages:Enabled" value="false" />
    <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
  </appSettings>-->
```

Now, every time you change some value in your `CodeFirstAppSettings.config`, it will trigger reconfiguration process without application restart. So lets say you changed following line:

```xml
...
	<add key="WebExample.SampleClass.StringValue1" value="StringValue2" />
...
```

Value `SampleClassConfigManager.Config.StringValue1` will be changed to `StringValue2` and no application restart will happen. File `CodeFirstAppSettings.config` will be recreated upon reconfiguration to reflect new values. This useful if you want to be sure which values are currently running. If you wish to disable this behavior (maybe you want keep your custom comments or maybe it just overhead), override configuration settings like this:

```csharp
public class MvcApplication : System.Web.HttpApplication
{
   static MvcApplication()
   {
      Configurator.ConfigureAsync(new ConfigSettings { SaveConfigFile = false });
   }
...
```

You can download `WebExample` project and experiment for your self.