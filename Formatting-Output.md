# Formatting Output

Enbrea.Konsoli separates textual configuration from colors:

+ `ConsoleWriterStrings` contains labels and format strings;
+ `ConsoleWriterTheme` contains console colors.

A default instance of each is created for every `ConsoleWriter`.

## Message formats

The following format strings are available:

```csharp
CaptionFormat
ErrorFormat
InformationFormat
MessageFormat
ProgressFormat
SuccessFormat
WarningFormat
```

The defaults are all `{0}`.

For example:

```csharp
var console = new ConsoleWriter
{
    Strings = new ConsoleWriterStrings
    {
        CaptionFormat = "** {0} **",
        ProgressFormat = "> {0}",
        InformationFormat = "Info: {0}",
        MessageFormat = "  {0}"
    }
};
```

These values are passed to `string.Format()` by `ConsoleWriter`.

## Callout labels

The built-in callout labels can be replaced:

```csharp
console.Strings.InformationLabel = "INFO";
console.Strings.SuccessLabel = "DONE";
console.Strings.WarningLabel = "WARN";
console.Strings.ErrorLabel = "ERROR";
```

The default values are:

```text
Info
Success
Warning
Error
```

## Progress-result labels

The three final progress labels are also configurable:

```csharp
console.Strings.Ok = "OK";
console.Strings.Canceled = "Canceled";
console.Strings.Failed = "Failed";
```

`MaxMessageLength` takes the longest of these labels into account when calculating the available width for an interactive progress line.

## Themes

`ConsoleWriterTheme` controls foreground and background colors.

For example:

```csharp
var console = new ConsoleWriter
{
    Theme = new ConsoleWriterTheme
    {
        CaptionTextColor = ConsoleColor.Blue,
        MessageTextColor = ConsoleColor.Green,
        ProgressTextColor = ConsoleColor.White,
        ProgressValueColor = ConsoleColor.Yellow
    }
};
```

Callout labels and messages have separate color properties:

```csharp
console.Theme.InformationLabelTextColor = ConsoleColor.White;
console.Theme.InformationLabelBackgroundColor = ConsoleColor.Blue;
console.Theme.InformationTextColor = ConsoleColor.White;

console.Theme.SuccessLabelTextColor = ConsoleColor.White;
console.Theme.SuccessLabelBackgroundColor = ConsoleColor.Green;
console.Theme.SuccessTextColor = ConsoleColor.Green;

console.Theme.WarningLabelTextColor = ConsoleColor.Black;
console.Theme.WarningLabelBackgroundColor = ConsoleColor.DarkYellow;
console.Theme.WarningTextColor = ConsoleColor.DarkYellow;

console.Theme.ErrorLabelTextColor = ConsoleColor.White;
console.Theme.ErrorLabelBackgroundColor = ConsoleColor.Red;
console.Theme.ErrorTextColor = ConsoleColor.Red;
```

Message background colors can also be configured independently for information, success, warning and error output.

## Progress-result colors

Successful, canceled and failed results have independent colors:

```csharp
console.Theme.OkLabelTextColor = ConsoleColor.White;
console.Theme.OkLabelBackgroundColor = ConsoleColor.Green;

console.Theme.CanceledLabelTextColor = ConsoleColor.White;
console.Theme.CanceledLabelBackgroundColor = ConsoleColor.Red;

console.Theme.FailedLabelTextColor = ConsoleColor.White;
console.Theme.FailedLabelBackgroundColor = ConsoleColor.Red;
```

## Default colors

When a `ConsoleWriterTheme` is created, `DefaultTextColor` and `DefaultBackgroundColor` are initialized from the current console colors:

```csharp
Console.ForegroundColor
Console.BackgroundColor
```

Enbrea.Konsoli restores these configured defaults after writing colored output.

## Localization

All user-visible labels and format strings used by `ConsoleWriter` are exposed through `ConsoleWriterStrings`.

This makes it possible to translate a writer without changing the rendering logic:

```csharp
var console = new ConsoleWriter
{
    Strings = new ConsoleWriterStrings
    {
        InformationLabel = "Info",
        SuccessLabel = "Erfolg",
        WarningLabel = "Warnung",
        ErrorLabel = "Fehler",

        Ok = "OK",
        Canceled = "Abgebrochen",
        Failed = "Fehlgeschlagen",

        Bytes = "Byte",
        KB = "KB",
        MB = "MB",
        GB = "GB",
        TB = "TB"
    }
};
```

Format strings can be translated or customized in the same object:

```csharp
console.Strings.CaptionFormat = "== {0} ==";
console.Strings.ProgressFormat = "> {0}";
```

### File-size units

File-size progress uses the unit labels from the same `ConsoleWriterStrings` instance:

```csharp
console.Strings.Bytes = "Byte";
console.Strings.KB = "KiB";
console.Strings.MB = "MiB";
console.Strings.GB = "GiB";
console.Strings.TB = "TiB";
```

So changing these values affects `ProgressUnit.FileSize` output immediately.

See [[File Size Progress]] for examples.
