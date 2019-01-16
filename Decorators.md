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

> For examples see [DisposableAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/Behaviour/DisposableAttribute.cs), [FreezableAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/Behaviour/FreezableAttribute.cs)

## CompilationOptions

An attribute which provides some options for an implemented decorator attribute which controls how the attribute is created and behaves. The attribute is mostly used for defining how an attribute is created and stored, but also exposes other options for method and parameter interceptors, and inlining.

```csharp
[CompilationOptions(Inlining = Inlining.None, Scope = AttributeScope.Instanced)]
public class TestAttribute : Attribute
{
}
```

> For examples see [AutowireAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/AutowireAttribute.cs), [ValueAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/ValueAttribute.cs)

## IInstanceAware

An interface which indicates that the decorator attribute should receive a reference to the current object instance when the attribute is created. The interface property `Instance` is populated immediately after the attribute has been constructed.

```csharp
public class TestAttribute : Attribute, IInstanceAware
{
    public object Instance { get; set; }
}
```

> The `Instance` property will not be set if the attribute is scoped to `Singleton` or `MultiSingleton`

> For examples see [ReaderAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/ReaderAttribute.cs), [WriterAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/WriterAttribute.cs)

## IMemberAware

An interface which indicates that the decorator attribute should receive a reference to the associated member when the attribute is created. The interface property `Member` is populated immediately after the attribute has been constructed, but does not apply to parameters.

```csharp
public class TestAttribute : Attribute, IMemberAware
{
    public MemberInfo Member { get; set; }
}
```

> The `Member` property will not be set correctly if the attribute is scoped to `Instanced` or `Singleton`

> For examples see [CachedAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/CachedAttribute.cs)

## IRequireInitialization

An interface which indicates that the decorator attribute needs additional initialization once the attribute has been created, and after any `IInstanceAware` or `IMemberAware` properties have been set.

```csharp
public class TestAttribute : Attribute, IRequireInitialization
{
    public void Initialize() { .. }
}
```

> For examples see [CachedAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/CachedAttribute.cs)

# Parameter Interception

A parameter interceptor requires an attribute implementing the `IParameterInterceptor` interface. An attribute which intercepts parameters can be applied to parameters or methods. In the case of the latter, the interceptor will fire against all parameters of the method. A parameter interceptor attribute will always execute prior to any method interceptors.

The arguments `Value` property can be updated with a new value, however the change will not take effect unless the attribute is decorated with the `CopyArguments` option set to `true`

#### Example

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

#### Usage

```csharp
public class Example
{
    public void Execute([Test] string argument) { }
}
```

> For examples see [AutowireAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/AutowireAttribute.cs), [ValueAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/ValueAttribute.cs)

# Method Interception

A method interceptor requires an attribute implementing the `IMethodInterceptor` interface. An attribute which intercepts methods can be applied to methods or types. In the case of the latter, the interceptor will fire against all methods within the type.

The arguments `Arguments` property can be updated with new values, however the changes will not take effect unless the attribute is decorated with the `CopyArguments` option set to `true`

The arguments `Return` property will contain the return value of the method in the `OnException` and `OnExit` methods, and can be updated to replace the return value.

#### Example

```csharp
[AttributeUsage(AttributeTargets.Method)]
public class TestAttribute : Attribute, IMethodInterceptor
{
    public void OnEnter(MethodInterceptionArgs e)
    {
        var message = $"Method {e.Method.Name} is intercepted";
    }

    public void OnException(MethodInterceptionArgs e, Exception ex) => throw ex;

    public void OnExit(MethodInterceptionArgs e)
    {
        var message = $"Method {e.Method.Name} is returning {e.Return}";
    }
}
```

#### Usage

```csharp
public class Example
{
    [Test]
    public void Execute(string arguments) { }
}
```

> For examples see [CachedAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/CachedAttribute.cs), [SuppressAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/SuppressAttribute.cs)

# Method Return Interception

A method return interceptor requires an attribute implementing the `IMethodReturnInterceptor` interface. An attribute which intercepts method returns can be applied to the `return:` of the method. A method return interceptor will always execute after any method interceptors.

The arguments `Value` property can be updated with a new value, and will replace the return value of the method invocation.

#### Example

```csharp
[AttributeUsage(AttributeTargets.ReturnValue)]
public class TestAttribute : Attribute, IMethodReturnInterceptor
{
    public void OnReturn(MethodReturnInterceptionArgs e)
    {
        var message = $"Method {e.Method.Name} is returning {e.Value}";
    }
}
```

#### Usage

```csharp
public class Example
{
    [return: Test]
    public int Execute() => 0;
}
```

> For examples see [NotEmptyAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/Contracts/NotEmptyAttribute.cs), [NotNullAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/Contracts/NotNullAttribute.cs)

# Property Interception

A property get or set interceptor requires an attribute implementing the `IPropertyGetInterceptor` or `IPropertySetInterceptor` interfaces, respectively. An attribute which intercepts properties can be applied to properties.

## Getter Interception

In an `IPropertyGetInterceptor` the arguments `Value` property can be updated with a new value in the `OnExit` method to have the new value returned from the property. The property will also propagate the updated value to any setter or backing field associated with the property.

#### Example

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class TestAttribute : Attribute, IPropertyGetInterceptor
{
    public void OnGet(PropertyInterceptionArgs e)
    {
        var message = $"Property {e.Property.Name} is intercepted";
    }

    public void OnException(PropertyInterceptionArgs e, Exception ex) => throw ex;

    public void OnExit(PropertyInterceptionArgs e)
    {
        var message = $"Property {e.Property.Name} is returning {e.Value}";
    }
}
```

#### Usage

```csharp
public class Example
{
    [Test]
    public int Id { get; set; }
}
```

> For examples see [AutowireAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/AutowireAttribute.cs), [ValueAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/ValueAttribute.cs)

## Setter Interception

In an `IPropertySetInterceptor` the arguments `Value` property can be updated with a new value in the `OnSet` method to have the new value replace the current value.

#### Example

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class TestAttribute : Attribute, IPropertySetInterceptor
{
    public void OnSet(PropertyInterceptionArgs e)
    {
        var message = $"Property {e.Property.Name} is intercepted";
    }

    public void OnException(PropertyInterceptionArgs e, Exception ex) => throw ex;

    public void OnExit(PropertyInterceptionArgs e)
    {
        var message = $"Property {e.Property.Name} value is {e.Value}";
    }
}
```

#### Usage

```csharp
public class Example
{
    [Test]
    public int Id { get; set; }
}
```

> For examples see [ValidationAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/Base/ValidationAttribute.cs), [WriterAttribute](https://github.com/Epoque1/Mimick.Fody/blob/master/Mimick/Attributes/WriterAttribute.cs)