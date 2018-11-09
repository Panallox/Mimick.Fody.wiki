# Summary

This page contains a list of the attributes exposed by the Mimick framework.

## Foreword

All attributes in the Mimick framework support implicit inheritance. This means that an attribute can be applied to a surrogate attribute, and the framework will still detect it. For example:

```csharp
[Maximum(int.MaxValue)]
[Minimum(int.MinValue)]
public class ValidIntegerAttribute : Attribute { }
```

## Configuration

Registers the associated class as a configuration provider for the Mimick framework. During framework initialization, any classes which have been marked with this attribute will be processed for components.

**Example**

```csharp
[Configuration]
public class CustomConfiguration
{
    [Component]
    public Service CustomService() => new Service();
}
```

## Component

Indicates that the associated class is a component of the Mimick framework and should be registered in the dependency container. It can also be used against a method within a class decorated with `Configuration` to indicate that the method return value should be registered as a component.

The attribute also accepts an optional name, which can be used to qualify a component, and an optional scope, which can be used to control the lifetime of the component within the framework.

**Example**

```csharp
[Component]
public class Service { }
```

## Autowire

Indicates that the associated field, property, parameter or method should automatically populate the member with a corresponding dependency from the dependency container. If the associated member is a [value type](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/value-types) then the member cannot be autowired.

**Example**

```csharp
public class Example
{
    [Autowire]
    public Service service;
}
```

## PreConstruct

Indicates that the associated method should be called when the object is being initialized, **before** the constructor body has executed. The attribute works with multiple constructors.

**Example**

```csharp
public class Example
{
    [PreConstruct]
    private void Initialize() { }
}
```

> Notice: There is no guarantee on the order in which these methods will execute

## PostConstruct

Indicates that the associated method should be called when the object is being initialized, **after** the constructor body has executed. The attribute works with multiple constructors.

**Example**

```csharp
public class Example
{
    [PostConstruct]
    private void Initialize() { }
}
```

> Notice: There is no guarantee on the order in which these methods will execute

## Suppress

Indicates that the associated method should swallow all unhandled exceptions and return the default behaviour. If the method is expected to return a value, the returned value will be the default of the return type (the equivalent of `default(T)` where `T` is the return type)

```csharp
public class Example
{
    [Suppress]
    public void Throw() => throw new Exception();
}
```

## Cached

Indicates that the associated method return value should be cached and reproduced when the method is invoked again. If the method has parameters, the returned value of the method will be associated with the arguments which were provided into the method.

The attribute also accepts an optional maximum number of entries which can be cached, and an optional maximum time limit for cached values to persist in the cache.

```csharp
public class Example
{
    [Cached]
    public Entity GetById(int id) { ... }
}
```
