# Summary

This page contains a list of example values which are supported by the framework. A value is injected into a field, property or parameter using the `Value` attribute.

## Constants

A constant value is a static value which does not require any computation or variable replacement, and can be assigned directly to a supported type.

**Examples**

```csharp
public class Example
{
    [Value("12345")]
    private int number;

    [Value("12.345")]
    private double fraction;

    [Value("Test")]
    private string text;

    [Value("true")]
    private bool flag;
}
```

## Computed

A computed value is composed by processing operators within the value expression to arrive at a result. A computed value follows the same restrictions as a natural language, such that you cannot perform numeric operations against string values. When designing a computed expression it's important to consider how the expression would have been written if the expression was `value = <expression>`.

When referencing string values within an expression, use single quotation marks (`'`) instead of double-quotation marks (`"`), but follow the same concatenation procedure.

**Examples**

```csharp
public class Example
{
    [Value("10 * 2")]
    public int number;

    [Value("100.0 / 4")]
    public double fraction;

    [Value("'Hello' + ' ' + 'World'")]
    public string text;

    [Value("'Value is ' + (10 + 5)")]
    public string textAndNumber;
}
```

## Variables

A variable contained within a value expression is denoted by encapsulating the variable name with curly brackets (`{` and `}`). When a variable is detected within a value expression, the framework attempts to resolve the value from the configuration context. The variable should represent either a configuration name, or an [XPath](https://msdn.microsoft.com/en-us/library/ms256086(v=vs.110).aspx) which describes an element selector (for use when an `XmlConfigurationSource` has been setup).

Consider the following XML document which has been loaded into the framework configuration context:

```xml
<?xml version="1.0"?>
<Configuration>
    <IsEnabled>true</IsEnabled>
    <Application Name="Example" />
</Configuration>
```

The following example would appropriately search for and find the corresponding values:

```csharp
public class Example
{
    [Value("{//Configuration/IsEnabled}")]
    public bool enabled;

    [Value("{//Configuration/Application/@Name}")]
    public string name;
}
```