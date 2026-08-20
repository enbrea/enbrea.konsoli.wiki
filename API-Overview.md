# API Overview

Enbrea.Konsoli intentionally exposes only a small public API. Most applications interact primarily with `ConsoleWriter`, while the remaining public types provide configuration for output, progress and appearance.

## Classes

### `ConsoleWriter`

The central class of Enbrea.Konsoli.

Use it to:

+ write captions and ordinary messages
+ write information, success, warning and error callouts
+ start, update and finish progress output;
+ mark progress as canceled or failed
+ configure progress ranges and progress units
+ optionally forward output to `Microsoft.Extensions.Logging.ILogger`

For practical usage, see:

+ [[Getting Started]]
+ [[Writing Console Output]]
+ [[Progress Reporting]]
+ [[Logging]]

### `ConsoleWriterStrings`

Contains the textual configuration used by `ConsoleWriter`.

This includes:

+ callout labels
+ progress-result labels
+ message and caption format strings
+ file-size unit labels such as `Bytes`, `KB`, `MB`, `GB` and `TB`

Use this class when labels, formats or file-size units need to be customized or translated.

See [[Formatting Output]].

### `ConsoleWriterTheme`

Contains the visual configuration used by `ConsoleWriter`.

It defines foreground and background colors for:

+ captions
+ ordinary messages
+ information, success, warning and error callouts
+ progress messages and values
+ successful, canceled and failed progress results

See [[Formatting Output]].

## Enums

### `ProgressUnit`

Defines how numeric progress values are displayed.

Available values are:

+ `ProgressUnit.Percent` — displays progress as a percentage
+ `ProgressUnit.Count` — displays a numeric count
+ `ProgressUnit.FileSize` — displays progress measured in bytes using file-size formatting

See [[Progress Reporting]].

### `ProgressResult`

Represents the final state of a progress operation.

Available values are:

+ `ProgressResult.OK`
+ `ProgressResult.Canceled`
+ `ProgressResult.Failed`

Applications normally do not need to work with this enum directly. The corresponding high-level operations are:

+ `FinishProgress()`
+ `CancelProgress()`
+ `FailProgress()`

See [[Progress Reporting]].
