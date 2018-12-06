# Summary

This page contains full information on using the Mimick framework.

# Installation

## NuGet

The framework can be installed through the NuGet package manager by either running the following command lines, or by using the built-in Visual Studio interface:

```powershell
PM> Install-Package Fody
PM> Install-Package Mimick.Fody
```

## Weavers

The framework must also be added to the Fody weavers document, such as below:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Weavers>
  <Mimick />
</Weavers>
```

# Runtime

## Configuration

Once the framework has been installed and the application is able to compile, the Mimick framework must be configured when the application launches. Depending on the application which is being developed, this will require new initialization code being inserted within the application `Main()` method, or a similar place.