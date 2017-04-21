* [[Up to parent|_Testing.Commons]]

<blockquote> <strong>NOTE</strong>:<br/>
Configuration testing support has been dropped in the <em>netstandard</em> version of the library due to a major shift in how configuration is expected to be implemented.
</blockquote>

## Pre-Requisites
1. You know the options you have in order to provide configuration values to your application.
1. Your application gets its configuration from custom sections.
1. _consumer_ classes of your configuration can be tested in isolation as the _provider_ from configuration values is isolated
1. The configuration _provider_ is instantiated during testing by using a constructor that receives the path to an assembly as in:
```csharp
public class CachingConfiguration : ICachingConfiguration
{
    private readonly CachingConfigurationSection _section;
    public CachingConfiguration()
    {
        _section = (CachingConfigurationSection)ConfigurationManager.GetSection(CachingConfigurationSection.SectionName);
    }
    public CachingConfiguration(string configFile)
    {
        _section = (CachingConfigurationSection)ConfigurationManager.OpenExeConfiguration(configFile).GetSection(CachingConfigurationSection.SectionName);
    }
    // rest of configuration
}
```
## Loading configuration files
Each test usually handles one specific scenario, such as "everything is fine", "misssing mandatory element X" or "invalid value for attribute Y".
<br>Each scenario is codified in a different configuration file containing the custom section and elements representing the scenario, for instance *CachingIncorrectConfig_InvalidAttributeValue.dll.config*. For the configuration file to be loaded, it needs a file that looks like an assembly (but does not need to be one, just end in .dll) and is named like the configuration file (but without the .config suffix): *CachingIncorrectConfig_InvalidAttributeValue.dll*.

The test that exercises the scenario can be decorated with the `ConfigurationAssemblyAttribute`, specifying a path to the fake assembly file which configuration file we want to load in the test (relative paths can be used to avoid problems when tests are run in other environments, such as Continuous Integration servers).
<br>Then the `ExternalConfiguration.GetConfigurationAssemblyPath()` method can be used to retrieve the path that can be passed to the constructor of the provider of configuration values. An example of test can be:
```csharp
[Test, ConfigurationAssembly("..\\..\\Configuration\\ConfigFiles\\CachingIncorrectConfig_UndefinedElement.dll")]
public void UndefinedElement_ExceptionWithMessageContaining()
{
    string assemblyPath = ExternalConfiguration.GetConfigurationAssemblyPath(MethodBase.GetCurrentMethod());

    Assert.That(() => new CachingConfiguration(assemblyPath), Throws.InstanceOf<ConfigurationErrorsException>()
        .With.Message.StringContaining(ExceptionMessagePart.For.UndefinedElement(ExpirationElement.ElementName)));
}
```

## Dealing with `ConfigurationException` messages
Given that messages can be localized, an extensible infrastructure is provided in order to be able to use custom messages fragments.

To do so, simply add an extension method to the `ExceptionMessagePart.ForEntryPoint` type and access it from tests as in:
```csharp
public static string MyMessage(this ExceptionMessagePart.ForEntryPoint entry /* more arguments if needed */)
{
    return "something";
}
// ... use in test
ExceptionMessagePart.For.MyMessage(/* more arguments if needed */)
```