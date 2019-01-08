# Summary

This page contains information on designing and implementing custom decorators for aspect weaving. Decorators are attributes which implemented interfaces defined in the Mimick framework, which are picked up during the weaving process.

# Foreword

There are a small collection of additional attributes and interfaces which may be implemented by attributes which customise how the attributes are implemented and configured.

## CompilationImplements

An attribute which, when used against a decorator attribute, indicates that the associated class should implement a provided interface type. The class implementation methods automatically route the method calls to the decorator attribute.

#### Example

```csharp
[CompilationImplements(Interface = typeof(IComparable))]
public class ComparableAttribute : Attribute, IComparable
{
    public int CompareTo(object obj) { .. }
}

[Comparable]
public class Test
{
}
```

#### Result

```csharp
public class Test : IComparable
{
    private readonly IComparable __attribute = new ComparableAttribute();

    public int CompareTo(object obj) => __attribute.CompareTo(obj);
}
```

## CompilationOptions

An attribute which provides some options for an implemented decorator attribute which controls how the attribute is created and behaves. The attribute is mostly used for defining how an attribute is created and stored, but also exposes other options for method and parameter interceptors, and inlining.

```csharp
[CompilationOptions(Inlining = Inlining.None, Scope = Scope.Instanced)]
public class TestAttribute : Attribute
{
}
```

## IInstanceAware

An interface which indicates that the decorator attribute should receive a reference to the current object instance when the attribute is created. The interface property `Instance` is populated immediately after the attribute has been constructed.

```csharp
public class TestAttribute : Attribute, IInstanceAware
{
    public object Instance { get; set; }
}
```

> The `Instance` property will not be set if the attribute is scoped to `Singleton` or `MultiSingleton`

## IMemberAware

An interface which indicates that the decorator attribute should receive a reference to the associated member when the attribute is created. The interface property `Member` is populated immediately after the attribute has been constructed, but does not apply to parameters.

```csharp
public class TestAttribute : Attribute, IMemberAware
{
    public MemberInfo Member { get; set; }
}
```

> The `Member` property will not be set correctly if the attribute is scoped to `Instanced` or `Singleton`

## IRequireInitialization

An interface which indicates that the decorator attribute needs additional initialization once the attribute has been created, and after any `IInstanceAware` or `IMemberAware` properties have been set.

```csharp
public class TestAttribute : Attribute, IRequireInitialization
{
    public void Initialize() { .. }
}
```

# Parameter Interception

A parameter interceptor requires an attribute implementing the `IParameterInterceptor` interface. An attribute which intercepts parameters can be applied to parameters or methods. In the case of the latter, the interceptor will fire against all parameters of the method. A parameter interceptor attribute will always execute prior to any method interceptors.

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Parameter)]
public class TestAttribute : Attribute, IParameterInterceptor
{
    public void OnEnter(ParameterInterceptionArgs e)
    {
        var message = $"{e.Parameter.Name} has been intercepted, with the value {e.Value}";
    }
}
```

The arguments `Value` property can be updated with a new value, however the change will not take effect unless the attribute is decorated with the `CopyArguments` option set to `true`