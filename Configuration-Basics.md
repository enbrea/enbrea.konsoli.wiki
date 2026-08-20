# Configuration Basics

Enbrea.Konsoli is configured directly through the `ConsoleWriter` API. There is no configuration file or global static state.

## Creating a console writer

The simplest constructor uses percentage progress:

```csharp
var console = new ConsoleWriter();
```

This is equivalent to:

```csharp
var console = new ConsoleWriter(ProgressUnit.Percent);
```

A logger can be supplied while keeping percentage progress:

```csharp
var console = new ConsoleWriter(logger);
```

Or specify both the progress unit and logger:

```csharp
var console = new ConsoleWriter(
    ProgressUnit.Count,
    logger);
```

The four available constructors are therefore:

```csharp
new ConsoleWriter()
new ConsoleWriter(logger)
new ConsoleWriter(ProgressUnit.Count)
new ConsoleWriter(ProgressUnit.Count, logger)
```

## Progress units

Numeric progress values can be rendered in three ways:

```csharp
ProgressUnit.Percent
ProgressUnit.Count
ProgressUnit.FileSize
```

The selected unit is available through `ProgressValueUnit` and can also be changed after construction:

```csharp
console.ProgressValueUnit = ProgressUnit.Count;
```

Custom string progress values do not depend on the selected numeric unit.

## Progress range

`MinProgressValue` and `MaxProgressValue` control the numeric range.

For percentage progress, the default range is:

```text
0 .. 100
```

A different range can be configured:

```csharp
var console = new ConsoleWriter(ProgressUnit.Percent)
{
    MinProgressValue = 0,
    MaxProgressValue = 1000
};
```

The value passed to `ContinueProgress()` is converted to a percentage relative to that range.

For count progress, setting `MaxProgressValue` also adds the maximum to the displayed value:

```csharp
var console = new ConsoleWriter(ProgressUnit.Count)
{
    MaxProgressValue = 250
};
```

A current value of `42` is displayed as:

```text
42/250
```

If no maximum is set for count progress, only the current value is displayed.

## Maximum line width

Interactive progress output uses `MaxLineWidth` to limit the rendered line:

```csharp
var console = new ConsoleWriter
{
    MaxLineWidth = 80
};
```

When output is not redirected, the initial value is based on `Console.BufferWidth`.

`MaxMessageLength` is calculated from the available line width and the longest final progress status (`OK`, `Canceled` or `Failed` by default).

## Disabling dynamic progress values

Set `NoProgress` to suppress in-place progress-value updates:

```csharp
var console = new ConsoleWriter
{
    NoProgress = true
};
```

The progress message and final status are still written.

## Text and colors

Textual configuration is exposed through `Strings`:

```csharp
console.Strings.ProgressFormat = "> {0}";
console.Strings.SuccessLabel = "DONE";
```

Colors are exposed through `Theme`:

```csharp
console.Theme.CaptionTextColor = ConsoleColor.Cyan;
console.Theme.ProgressValueColor = ConsoleColor.Yellow;
```

See [[Formatting Output]].
