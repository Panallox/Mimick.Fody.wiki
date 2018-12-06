# Summary

This page contains a description of how configuration classes work within the Mimick framework.

# Configuration Classes

A configuration class is a class marked with the `Configuration` attribute which is picked up when the Mimick framework is initialized for the first time, and allows for methods and properties to be decorated with attributes which affect how the framework behaves.

**Example**

```csharp
[Configuration]
public class CustomConfiguration
{

}
```

## Provide

As described on the [Attributes](https://github.com/Epoque1/Mimick.Fody/wiki/Attributes) page, the `Provide` attribute allows for custom configuration values to be registered without needing to load from a resource file.

**Example**

```csharp
[Configuration]
public class CustomConfiguration
{
    [Provides("application.name")]
    public string ApplicationName => "Test Application";

    [Provides("application.id")]
    public int GetApplicationId() => 12345;
}
```

## Component

The `Component` attribute can be applied to a method or property within a class decorated with `Configuration` to indicate that the member produces a value which must be registered as a component of the framework. The value produced from the member will be registered as a singleton instance within the framework.

A method which produces a component which also has a name beginning with the prefix `Get` will have the remainder of the method name registered as an additional name for the component. For example, `GetMyService()` will register the component under the name `MyService`

A property which produces a component will also have the component registered under the name of the property. For example, `MyService { get; }` will register the component under the name `MyService`

**Example**

```csharp
[Configuration]
public class CustomConfiguration
{
    [Component]
    public Service CustomService => new Service();

    [Component]
    public Service GetSecondCustomService() => new Service();
}
```