# Enbrea.Konsoli

**Enbrea.Konsoli** is a small .NET library for writing nicely formatted messages and visualising progress in console applications.

It supports:

* `.NET 10`, `.NET 9` and `.NET 8`.
* callouts for information, success, warning and error messages
* progress visualisation using percent, count and file-size values
* custom formatted progress values
* successful, canceled and failed progress results
* configurable labels, formats and colors
* [output redirection](https://learn.microsoft.com/en-us/dotnet/api/system.console.isoutputredirected)
* optional logging through [Microsoft.Extensions.Logging.ILogger](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger)

## Installation

Install the package from [NuGet](https://www.nuget.org/packages/Enbrea.Konsoli) using the .NET CLI:

``` bash
dotnet add package Enbrea.Konsoli
```

Or using the Package Manager Console in Visual Studio:

``` powershell
Install-Package Enbrea.Konsoli
```

Or add the package reference directly to your project file:

``` xml
<ItemGroup>
  <PackageReference Include="Enbrea.Konsoli" Version="x.y.z" />
</ItemGroup>
```

Replace `x.y.z` with the desired package version.

## Quick start

Types are located in the `Enbrea.Konsoli` namespace:

```csharp
using Enbrea.Konsoli;
```

For the common case, create a `ConsoleWriter` with the parameterless constructor. It uses `ProgressUnit.Percent` by default:

``` csharp
var console = new ConsoleWriter();
```

You can then write ordinary callouts directly:

``` csharp
console.Information("Application started");
console.Success("Configuration loaded");
console.Warning("Using fallback configuration");
console.Error("Connection failed");
```

Progress reporting follows a simple start/update/finish pattern:

```csharp
console.StartProgress("Importing records");

try
{
    for (var i = 1; i <= 100; i++)
    {
        // Import one record...
        console.ContinueProgress(i);
    }

    console.FinishProgress();
    console.Success("Import completed");
}
catch
{
    console.FailProgress();
    console.Error("Import failed");
}
```

Captions and ordinary messages can be used alongside progress reporting:

``` csharp
console.Caption("Import");
console.Information("Opening source file");
```

Most methods return the current `ConsoleWriter`, so output calls can also be chained:

``` csharp
console
    .Success("Import completed")
    .Message("100 records imported")
    .NewLine();
```

See [[Configuration Basics]] for the available constructors and progress settings.

## Using Enbrea.Konsoli

+ [[Configuration Basics]]
+ [[Writing Console Output]]
+ [[Progress Reporting]]
+ [[Formatting Output]]
+ [[Logging]]

## Advanced Topics

+ [[File Size Progress]]
+ [[API Overview]]

## Releases

+ [Enbrea.Konsoli on NuGet](https://www.nuget.org/packages/Enbrea.Konsoli/)
+ [Changelog](https://github.com/enbrea/enbrea.konsoli/blob/main/CHANGELOG.md)
