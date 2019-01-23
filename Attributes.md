# Summary

This page contains a list of the attributes exposed by the Mimick framework.

## Foreword

All attributes in the Mimick framework support implicit inheritance. This means that an attribute can be applied to a surrogate attribute, and the framework will still detect it. For example:

```csharp
[Maximum(int.MaxValue)]
[Minimum(int.MinValue)]
public class ValidIntegerAttribute : Attribute { }
```

# Framework

## Configuration

Registers the associated class as a configuration provider for the Mimick framework. During framework initialization, any classes which have been marked with this attribute will be processed for components.

**Example**

```csharp
[Configuration]
public class CustomConfiguration
{
    [Component]
    public Service CustomService() => new Service();

    [Provide("Custom.Config")]
    public string GetCustomConfig() => "Test";
}
```

## Provide

Indicates that the associated method or property should provide a configuration value with the provided variable name. Associated methods should not declare any required parameters, and associated properties should not provide an indexer.

The attribute must provide a configuration name which the member provides, and will only be detected in classes which have been decorated with the `Configuration` attribute.

**Example**

```csharp
[Configuration]
public class Example
{
    [Provide("application.name")]
    public string ApplicationName => "Example Application";

    [Provide("application.id")]
    public int GetApplicationId() => 123456;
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

**Example**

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

**Example**

```csharp
public class Example
{
    [Cached]
    public Entity GetById(int id) { ... }
}
```

## Value

Indicates that the associated field, property or parameter should be populated with a constant or variable value. The value of the attribute can be a simple value, or a composite or computed value.

**Example**

```csharp
public class Example
{
    [Value("Product Name")]
    private string name;

    [Value("123")]
    private int id; //

    [Value("2 * 5 + 20")]
    private int formula;

    [Value("'Formulated = ' + (10 + 3 * 5 + 10 / 2) + '!'")]
    private string concatenated;

    [Value("{\\Configurations\ElementName}")]
    private string configured;
}
```

> Notice: For more information, see the [Values](https://github.com/Epoque1/Mimick.Fody/wiki/Values) page

# Contracts

## NotNull

Indicates that the associated property or parameter should not be provided a `null` value, and throws an `ArgumentNullException` when an invalid value is provided.

**Example**

```csharp
public class Example
{
    [NotNull]
    public string Name { get; set; }

    public void Validate([NotNull] string name) { }
}
```

> Notice: The attribute can also be applied at method level to check all arguments

## NotEmpty

Indicates that the associated property or parameter should not be provided a `null` or empty value, and throws an `ArgumentNullException` when an invalid value is provided.

The attribute supports validation against `string`, `StringBuilder`, `Array`, `IList`, `ICollection` and `IEnumerable` argument types. If an argument being validated does not match one of these types the argument will not be validated.

**Example**

```csharp
public class Example
{
    [NotEmpty]
    public List<string> Names { get; set; }

    public void Validate([NotEmpty] string name) { }
}
```

> Notice: The attribute can also be applied at method level to check all arguments

## Minimum

Indicates that the associated property or parameter should not be below a configuration minimum value, and throws an `ArgumentOutOfRangeException` when an invalid value is provided.

The attribute supports validation against `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float` and `double` values. If an argument being validated does not match one of these types the validation will throw an `ArgumentException`.

**Example**

```csharp
public class Example
{
    [Minimum(0)]
    public int Age { get; set; }

    public void Validate([Maximum(0.0)] double miles) { }
}
```

> Notice: The attribute can also be applied at method level to check all arguments

## Maximum

Indicates that the associated property or parameter should not exceed a configured maximum value, and throws an `ArgumentOutOfRangeException` when an invalid value is provided.

The attribute supports validation against `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float` and `double` values. If an argument being validated does not match one of these types the validation will throw an `ArgumentException`.

**Example**

```csharp
public class Example
{
    [Maximum(130)]
    public int Age { get; set; }

    public void Validate([Maximum(1000.0)] double miles) { }
}
```

> Notice: The attribute can also be applied at method level to check all arguments

## MinLength

Indicates that the associated property or parameter should have a minimum count or length of the configured amount, and throws an `ArgumentOutOfRangeException` when an invalid value is provided.

The attribute supports validation against `string`, `StringBuilder`, `Array`, `IList`, `ICollection` and `IEnumerable` argument types. If an argument being validated does not match one of these types the argument will not be validated. If an argument is provided a `null` value then an `ArgumentNullException` is thrown.

**Example**

```csharp
public class Example
{
    [MinLength(2)]
    public string Name { get; set; }

    public void Validate([MinLength(2)] List<string> parents) { }
}
```

> Notice: The attribute can also be applied at method level to check all arguments

## MaxLength

Indicates that the associated property or parameter should not exceed a configured maximum count or length, and throws an `ArgumentOutOfRangeException` when an invalid value is provided.

The attribute supports validation against `string`, `StringBuilder`, `Array`, `IList`, `ICollection` and `IEnumerable` argument types. If an argument being validated does not match one of these types the argument will not be validated. If an argument is provided a `null` value then the validation passes.

**Example**

```csharp
public class Example
{
    [MaxLength(100)]
    public string Name { get; set; }

    public void Validate([MaxLength(8)] List<string> parents) { }
}
```

> Notice: The attribute can also be applied at method level to check all arguments

# Actions

## LowerCase

Indicates that the associated property, parameter or method return value should have it's content converted to lower-case. The attribute supports `string` and `StringBuilder` value types.

**Example**

```csharp
public class Example
{
    [LowerCase]
    public string Name { get; set; }

    public void Execute([LowerCase] string name) { }
}
```

## Replace

Indicates that the associated property, parameter or method return value should have matched content replaced with an alternative. The attribute supports `string` and `StringBuilder` value types, and requires a valid regular expression and valid replacement value.

```csharp
public class Example
{
    [Replace("[^\w\s]", "")]
    public string Name { get; set; }

    public void Execute([Replace("[^\d]", "") String id) { }
}
```

## Round

Indicates that the associated property, parameter or method return value should have the value rounded to the nearest decimal place. The attribute supports `byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float` and `double` value types.

The attribute also supports providing either or both of the number of decimal places to round to, and the rounding mode to use. The default number of decimal places is `0`, and the default rounding mode is `AwayFromZero`.

**Example**

```csharp
public class Example
{
    [Round(2)]
    public double Size { get; set; }

    public void Execute([Round(MidpointRounding.ToEven)] double progress) { }
}
```

## Trim

Indicates that the associated property, parameter or method return value should have it's content trimmed. The attribute supports `string` and `StringBuilder` value types.

**Example**

```csharp
public class Example
{
    [Trim]
    public string Name { get; set; }

    public void Execute([Trim] string name) { }
}
```

## UpperCase

Indicates that the associated property, parameter or method return value should have it's content converted to upper-case. The attribute supports `string` and `StringBuilder` value types.

**Example**

```csharp
public class Example
{
    [UpperCase]
    public string Name { get; set; }

    public void Execute([UpperCase] string name) { }
}
```

# Implements

## Disposable

Indicates that the associated method should be used to dispose of the declaring type, and that the declaring type must implement the `IDisposable` interface. The attribute can be applied to multiple methods, each of which will be called when the object is disposed, and will only be called once.

**Example**

```csharp
public class Example
{
    private Stream stream;

    [Disposable]
    private void Shutdown() => stream.Dispose();
}
```

## Freezable

Indicates that the associated type should implement the `IFreezable` interface, and add checks to all property setters to ensure that the setters cannot be called once the object instance has been frozen. Attempts to update properties once an object has been frozen results in a `FrozenException` being raised.

**Example**

```csharp
[Freezable]
public class Example
{
    public int Id { get; set; }
}
```

## PropertyChanged

Indicates that the associated type should implement the `INotifyPropertyChanged` interface, and adds a check to all property setters which raises the `PropertyChanged` event **after** the property value has been updated.

Any properties which should not be candidates for automatic property changed events must be decorated with the `IgnoreChanged` attribute.

**Example**

```csharp
[PropertyChanged]
public class Example
{
    public int Id { get; set; }

    [IgnoreChanged]
    public string Name { get; set; }
}
```

> Notice: For better control and support for complex properties consider [PropertyChanged.Fody](https://github.com/Fody/PropertyChanged)

## PropertyChanging

Indicates that the associated type should implement the `INotifyPropertyChanging` interface, and adds a check to all property setters which raises the `PropertyChanging` event **before** the property value has been updated.

Any properties which should not be candidates for automatic property changing events must be decorated with the `IgnoreChanging` attribute.

**Example**

```csharp
[PropertyChanging]
public class Example
{
    public int Id { get; set; }

    [IgnoreChanging]
    public string Name { get; set; }
}
```

> Notice: For better control and support for complex properties consider [PropertyChanging.Fody](https://github.com/Fody/PropertyChanging)