# Summary

This page contains information and instructions on declaring and referencing components of the Mimick framework.

# Dependency Injection

The Mimick framework comes with a standard Dependency Injection container, with support for concrete and abstract component registration. The registration of components can be done manually through the framework `IComponentContext`, automatically using the `Component` attribute decoration, or by explicitly constructing components through a class decoration with the `Configuration` attribute.

## Component Attribute

```csharp
[Component]
public class CustomService
{

}
```

The `Component` attribute indicates that the associated class should be registered as a component of the framework. If the containing assembly is registered to the `IComponentContext`, all classes with this attribute will be discovered.

## Configuration Attribute

```csharp
[Configuration]
public class CustomConfiguration
{
    [Component]
    public CustomService GetCustomService() => new CustomService();
}
```

The `Configuration` attribute can be used in conjunction with the `Component` attribute to indicate that a class exposes configurations or components, and that any methods or properties decorated with `Component` should be registered as an explicit instance component.

## Manual

```csharp
IComponentContext components = FrameworkContext.Current.ComponentContext;

components.Register<CustomService>();
components.Register<ICustomService, CustomService>();
components.Register<ICustomService>(new CustomService());
components.Register(typeof(CustomService));
components.Register(typeof(ICustomService), typeof(CustomService));
components.Register(new CustomService());
```

The components can be added manually using the `Register` method of the `IComponentContext` instance. Components can be registered as interface implementations, or just as concrete classes.

# Features

The standard Dependency Injection container provided with the Mimick framework contains several features to provide automation when handling components, as listed below.

## Interface Implementations

```csharp
[Component]
public class CustomService : ICustomService
{

}
```

```csharp
var customService = FrameworkContext.Current.ComponentContext.Resolve<ICustomService>();
```

When a component has been registered, with or without an explicit interface declaration, the framework will implicitly find interfaces which have been implemented. This means that a concrete service class which provides the body for a corresponding interface will have the interface type automatically registered. The framework excludes any interfaces included as part of the standard .NET Framework or netstandard libraries.

## Naming

```csharp
[Component("MyService")]
public class MyCustomService : ICustomService
{
}

[Component("YourService")]
public class YourCustomService : ICustomService
{

}
```

```csharp
var myCustomService = FrameworkContext.Current.ComponentContext.Resolve<ICustomService>("MyService");
var yourCustomService = FrameworkContext.Current.ComponentContext.Resolve<ICustomService>("YourService");
```

A component can also be provided a name which identifies the component uniquely within the application. This allows for multiple implementations of an interface by a concrete class which can be resolved based on the name.