# Logger Utility

Internal logging module for application services.  Provides a simple in-memory
logger with configurable levels, prefixes, and timestamping.  All of the
public types and functions are exported from `logger.ts`.

> **Source:** `logger.ts`

---

## Installation

```bash
npm install
```

## Overview & Usage

Import the factory or the class directly and start logging.  A typical
usage looks like this:

```ts
import { createLogger, Logger } from "./logger";

const log = createLogger({ prefix: "MyApp", level: "debug" });

log.info("Starting up");
log.debug("Detailed debug info");

// You can inspect history or apply filters:
const errors = log.getHistory(e => e.level === "error");
```

All logs are kept in memory via the `getHistory` call; clear with `log.clear()`.

### Configuration options

- `level` (`LogLevel`): minimum severity to record (`debug`, `info`, `warn`,
  `error`).  Messages below the configured level are ignored.
- `prefix` (`string`): optional string inserted before every log message.  This
  is useful to identify the component producing the log.
- `timestamps` (`boolean`): whether to record the UNIX timestamp with each
  entry.  Defaults to `true`.


## Public Types and Interfaces

### `LogLevel` (`type`)

String literal type representing the supported log levels: `"debug"`,
`"info"`, `"warn"`, and `"error"`.

### `LoggerConfig` (`interface`)

Configuration object passed to the constructor or factory.  Properties:

- `level: LogLevel` – see above.
- `prefix: string` – see "prefix" option in configuration.
- `timestamps: boolean` – see "timestamps" option above.

### `LogEntry` (`interface`)

Shape of a single log entry stored in the logger history.

- `level: LogLevel` – severity of the message.
- `message: string` – human-readable message text.
- `timestamp: number` – epoch milliseconds when the entry was created.
- `prefix: string` – the configured prefix at the time of logging.

### `LogFilter` (`type`)

A function that takes a `LogEntry` and returns `true` if the entry should
remain in a filtered history result.  Used by `Logger.getHistory`.


## Public Classes and Functions

### `Logger` (`class`)

Primary logger implementation.  Construct via `new Logger(config)` or via the
`createLogger` factory helper.

**Constructor**: `new Logger(config?: Partial<LoggerConfig>)`

Accepts a partial configuration object; missing values are filled with
defaults (`level: "info"`, `prefix: ""`, `timestamps: true`).

#### Methods

- `info(message: string): void` – record an informational message.
- `warn(message: string): void` – record a warning.
- `error(message: string): void` – record an error.
- `debug(message: string): void` – record a debug-level message.
- `setLevel(level: LogLevel): void` – change the minimum log level at runtime.
- `getHistory(filter?: LogFilter): LogEntry[]` – return all recorded entries;
  when a filter is provided, only entries for which `filter(entry)` returns
  `true` are returned.
- `clear(): void` – erase the in-memory history.

The logger enforces a priority order (debug < info < warn < error) and
silences any messages below the configured `level`.

### `createLogger` (`function`)

Factory function that returns a new `Logger` instance with the given
configuration.  Signature: `createLogger(config?: Partial<LoggerConfig>): Logger`.
Convenience wrapper around `new Logger(config)`.

### `formatLogEntry` (`function`)

Convert a `LogEntry` into a human-readable string suitable for console output or
persisting to disk.  It adds an ISO timestamp and uppercases the severity level.

Usage:

```ts
import { formatLogEntry } from "./logger";

const entry = log.getHistory()[0];
console.log(formatLogEntry(entry));
```

---

## Example

```ts
import { createLogger, formatLogEntry } from "./logger";

const logger = createLogger({ prefix: "service", level: "debug" });
logger.info("started");
logger.error("something failed");

for (const entry of logger.getHistory()) {
  console.log(formatLogEntry(entry));
}
```

> Documented exports: `LogLevel`, `LoggerConfig`, `LogEntry`, `LogFilter`,
> `Logger`, `createLogger`, `formatLogEntry`.

---

*End of API documentation.*
