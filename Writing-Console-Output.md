# Writing Console Output

Enbrea.Konsoli provides ordinary messages, captions and four kinds of labeled callouts.

## Messages

`Message()` writes an ordinary message followed by a line terminator:

```csharp
console.Message("100 records imported");
```

## Captions

`Caption()` is intended for headings or visual separation:

```csharp
console.Caption("Import");
```

Its appearance is controlled by `Strings.CaptionFormat` and `Theme.CaptionTextColor`.

## Information

```csharp
console.Information("Connected to server");
```

By default, the label is `Info`.

A custom label can be supplied:

```csharp
console.Information("NOTE", "Using cached data");
```

## Success

```csharp
console.Success("Import completed");
```

With a custom label:

```csharp
console.Success("DONE", "Import completed");
```

## Warning

```csharp
console.Warning("Three records were skipped");
```

With a custom label:

```csharp
console.Warning("CHECK", "Three records were skipped");
```

## Error

```csharp
console.Error("Import failed");
```

With a custom label:

```csharp
console.Error("STOP", "Import failed");
```

## Fluent output

The output methods return the current `ConsoleWriter`, so calls can be chained:

```csharp
console
    .Caption("Result")
    .Success("Import completed")
    .Message("100 records imported")
    .NewLine();
```

`NewLine()` can also be used on its own:

```csharp
console.NewLine();
```

See [[Formatting Output]] for labels, formats and colors.
