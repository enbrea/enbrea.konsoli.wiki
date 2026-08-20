# Progress Reporting

A progress operation normally has three stages:

1. start with `StartProgress()`;
2. update with `ContinueProgress()`;
3. end with `FinishProgress()`, `CancelProgress()` or `FailProgress()`.

## Starting progress

Start without an initial value:

```csharp
console.StartProgress("Loading data");
```

Start with an initial numeric value:

```csharp
console.StartProgress("Loading data", 25);
```

Or start with a custom text value:

```csharp
console.StartProgress("Loading data", "Step 1 of 4");
```

## Percentage progress

The parameterless `ConsoleWriter` uses `ProgressUnit.Percent`, with a default range from `0` to `100`:

```csharp
var console = new ConsoleWriter();

console.StartProgress("Loading data");

for (var i = 1; i <= 100; i++)
{
    // Do some work...
    console.ContinueProgress(i);
}

console.FinishProgress();
```

A different numeric range can be used:

```csharp
var console = new ConsoleWriter(ProgressUnit.Percent)
{
    MinProgressValue = 0,
    MaxProgressValue = 1000
};

console.StartProgress("Processing", 0);
console.ContinueProgress(250);
console.ContinueProgress(500);
console.FinishProgress(1000);
```

The percentage is calculated relative to `MinProgressValue` and `MaxProgressValue`.

## Count progress

For item-oriented work, use `ProgressUnit.Count`:

```csharp
var console = new ConsoleWriter(ProgressUnit.Count)
{
    MaxProgressValue = 100
};

console.StartProgress("Processing records", 0);

for (var i = 1; i <= 100; i++)
{
    // Process one record...
    console.ContinueProgress(i);
}

console.FinishProgress(100);
```

With `MaxProgressValue` configured, a value is rendered as:

```text
42/100
```

Without a maximum, only the current count is rendered.

Numeric `ContinueProgress(long)` only updates when the new value is greater than `CurrentProgressValue`.

## File-size progress

Use `ProgressUnit.FileSize` for byte-oriented operations:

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

When `MaxProgressValue` is set, file-size progress includes a percentage.

For values of at least 1024 bytes, the output also includes an automatically formatted file size.

See [[File Size Progress]] for details about file-size formatting and translatable unit labels.

## Custom progress values

Custom values can be used independently of `ProgressUnit`:

```csharp
console.StartProgress("Processing", "Step 1 of 4");
console.ContinueProgress("Step 2 of 4");
console.ContinueProgress("Step 3 of 4");
console.FinishProgress("Step 4 of 4");
```

Format-string overloads are available as well:

```csharp
console.ContinueProgress("{0}/{1}", current, total);
console.FinishProgress("{0}/{1}", total, total);
```

## Finishing successfully

Use `FinishProgress()` to mark the operation as successful:

```csharp
console.FinishProgress();
```

An explicit final numeric value can be supplied:

```csharp
console.FinishProgress(100);
```

Or an explicit custom value:

```csharp
console.FinishProgress("Done");
```

The final status uses `ProgressResult.OK`.

## Canceling progress

Use `CancelProgress()` when an operation is intentionally canceled:

```csharp
console.CancelProgress();
```

The final status uses `ProgressResult.Canceled`.

## Failing progress

Use `FailProgress()` when an operation fails:

```csharp
try
{
    console.StartProgress("Importing");

    // Do some work...

    console.FinishProgress();
}
catch
{
    console.FailProgress();
    throw;
}
```

The final status uses `ProgressResult.Failed`.

## Output redirection

Interactive progress updates use cursor movement when standard output is connected to a console.

When `Console.IsOutputRedirected` is `true`, Enbrea.Konsoli suppresses the in-place progress-value rendering and cursor manipulation. The progress message and final status can therefore still be used in redirected or non-interactive output.
