# Logging

Enbrea.Konsoli can forward its output to the standard `Microsoft.Extensions.Logging.ILogger` abstraction. Logging is optional. If no logger is supplied, Enbrea.Konsoli uses `NullLogger<ConsoleWriter>` internally.

## Supplying a logger

Use the logger-only constructor when percentage progress is sufficient:

```csharp
var console = new ConsoleWriter(logger);
```

Or specify a progress unit as well:

```csharp
var console = new ConsoleWriter(
    ProgressUnit.Count,
    logger);
```

Enbrea.Konsoli does not configure logging providers itself. The application controls where `ILogger` events are written.

## Log levels

The console API maps to logging levels as follows:

Konsoli operation   | Log level
------------------- | ---------
`Caption()`         | Information
`Message()`         | Information
`Information()`     | Information
`Success()`         | Information
`Warning()`         | Warning
`Error()`           | Error
`FinishProgress()`  | Information
 `CancelProgress()` | Warning
`FailProgress()`    | Error

Progress completion messages include the cached progress message and, when available, the last rendered progress value.

## Dependency injection

An injected `ILogger<T>` can be passed directly to `ConsoleWriter`:

```csharp
public sealed class ImportService
{
    private readonly ConsoleWriter _console;

    public ImportService(ILogger<ImportService> logger)
    {
        _console = new ConsoleWriter(logger);
    }

    public void Run()
    {
        _console.Information("Import started");

        _console.StartProgress("Importing data");

        // Do some work...

        _console.FinishProgress();
    }
}
```

## Using Serilog through `ILogger`

Enbrea.Konsoli is not coupled to [Serilog](https://github.com/serilog/serilog), but a Serilog-backed Microsoft logger can be supplied because the library depends only on `Microsoft.Extensions.Logging.Abstractions`.

The sample uses `Serilog.Extensions.Logging`:

```csharp
using Serilog;
using Serilog.Extensions.Logging;

var seriLog = new LoggerConfiguration()
    .WriteTo.File("logs/log.txt")
    .CreateLogger();

var logger = new SerilogLoggerFactory(seriLog)
    .CreateLogger(null);

var console = new ConsoleWriter(logger);
```

Any other provider implementing the `ILogger` abstraction can be used in the same way.
