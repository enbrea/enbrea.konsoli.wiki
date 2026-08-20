# File Size Progress

Use `ProgressUnit.FileSize` for operations where progress is measured in bytes, such as downloads, uploads, backups or file processing.

```csharp
var console = new ConsoleWriter(ProgressUnit.FileSize)
{
    MaxProgressValue = 10 * 1024 * 1024
};

console.StartProgress("Downloading", 0);

console.ContinueProgress(512 * 1024);
console.ContinueProgress(5 * 1024 * 1024);

console.FinishProgress(10 * 1024 * 1024);
```

## Automatic formatting

File-size progress always receives its numeric values as bytes.

For small values, Enbrea.Konsoli displays the raw byte count:

```text
512 Bytes
```

For values of at least 1024 bytes, Enbrea.Konsoli also adds a human-readable representation using the most appropriate unit:

```text
1536 Bytes (1.5 KB)
1048576 Bytes (1 MB)
1073741824 Bytes (1 GB)
```

The available units are:

+ Bytes
+ KB
+ MB
+ GB
+ TB

Each step uses a factor of 1024.

## Progress percentage

When `MaxProgressValue` is configured, file-size progress also includes the percentage relative to `MinProgressValue` and `MaxProgressValue`.

For example:

```csharp
var console = new ConsoleWriter(ProgressUnit.FileSize)
{
    MinProgressValue = 0,
    MaxProgressValue = 1024 * 1024
};

console.StartProgress("Downloading", 0);
console.ContinueProgress(512 * 1024);
console.FinishProgress(1024 * 1024);
```

A value halfway through the configured range is rendered with approximately `50%`.

## Translating file-size units

File-size unit labels are taken from the `ConsoleWriterStrings` instance associated with the `ConsoleWriter`.

This means the units can be translated or otherwise customized:

```csharp
var console = new ConsoleWriter(ProgressUnit.FileSize);

console.Strings.Bytes = "Byte";
console.Strings.KB = "KiB";
console.Strings.MB = "MiB";
console.Strings.GB = "GiB";
console.Strings.TB = "TiB";
```

Or configure all strings together:

```csharp
var console = new ConsoleWriter(ProgressUnit.FileSize)
{
    Strings = new ConsoleWriterStrings
    {
        Bytes = "Byte",
        KB = "KiB",
        MB = "MiB",
        GB = "GiB",
        TB = "TiB"
    }
};
```

The same configured strings are used for both the raw byte label and the automatically selected human-readable unit.

This also makes file-size progress consistent with the other translatable Enbrea.Konsoli labels such as `InformationLabel`, `SuccessLabel`, `WarningLabel`, `ErrorLabel`, `Ok`, `Canceled` and `Failed`.

See [[Formatting Output]] for the complete string configuration model.
