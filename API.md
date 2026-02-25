# Logger Utility

Internal logging module for application services. Implementation lives in `logger.ts`.

## 📦 Installation

```bash
npm install
```

## 🚀 Quick Start

```ts
import { createLogger, formatLogEntry, LogEntry } from "./logger";

const logger = createLogger({ level: "info", prefix: "api", timestamps: true });

logger.info("Service started");
logger.warn("Cache miss, fetching fresh data");
logger.debug("This will NOT be recorded when level is 'info'");

// Dynamically raise/lower verbosity
logger.setLevel("debug");
logger.debug("Detailed diagnostics enabled");

// Inspect history (array of LogEntry)
const history = logger.getHistory();

// Filter history (LogFilter)
const errorsOnly = logger.getHistory((entry: LogEntry) => entry.level === "error");

// Pretty-print an entry
console.log(formatLogEntry(history[0]));

// Clear history buffer
logger.clear();
```

> ℹ️ The logger **does not write to stdout/stderr** by itself. It records structured log entries in memory. You can format or persist them as needed.

---

## 🧩 Public API Reference

### Types

#### `LogLevel` (type)
- Union of string literals: `"debug" | "info" | "warn" | "error"`.
- **Priority order (low → high):** `debug (0)`, `info (1)`, `warn (2)`, `error (3)`.
- The configured `level` acts as a minimum threshold; lower-priority messages are ignored.

#### `LogFilter` (type)
- Signature: `(entry: LogEntry) => boolean`.
- Used with `getHistory(filter?)` to select a subset of recorded entries.

### Interfaces

#### `LoggerConfig`
Configuration options for `Logger` and `createLogger`:

| Property     | Type       | Default | Description |
|--------------|------------|---------|-------------|
| `level`      | `LogLevel` | `"info"` | Minimum log level to record. Messages below this priority are dropped. |
| `prefix`     | `string`   | `""`    | Optional label included in each `LogEntry` and used by `formatLogEntry` (rendered as `[prefix]`). |
| `timestamps` | `boolean`  | `true`   | When `true`, a numeric `timestamp` (from `Date.now()`) is stored on each entry. |

#### `LogEntry`
Structured record for each log statement:

| Property   | Type       | Description |
|------------|------------|-------------|
| `level`    | `LogLevel` | Level used when logging (e.g., `"warn"`). |
| `message`  | `string`   | Human-readable log message. |
| `timestamp`| `number`   | Milliseconds since epoch (`Date.now()`). Present when `timestamps` config is `true`. |
| `prefix`   | `string`   | Prefix from configuration (may be empty). |

### Class

#### `Logger`
In-memory logger with level filtering and history retention.

**Constructor:** `new Logger(config?: Partial<LoggerConfig>)`

**Instance methods:**
- `info(message: string): void`
- `warn(message: string): void`
- `error(message: string): void`
- `debug(message: string): void`
- `setLevel(level: LogLevel): void` — change minimum level at runtime.
- `getHistory(filter?: LogFilter): LogEntry[]` — returns a **copy** of recorded entries; apply an optional predicate.
- `clear(): void` — remove all recorded entries.

> ✅ `getHistory` always returns a shallow copy; mutating it will not affect the internal buffer.
> ✅ `timestamps` are captured at call time via `Date.now()`.

### Functions

#### `createLogger(config?: Partial<LoggerConfig>): Logger`
Factory helper to create a pre-configured `Logger` instance. Accepts the same `LoggerConfig` shape (all fields optional via `Partial`).

#### `formatLogEntry(entry: LogEntry): string`
Utility to convert a `LogEntry` into a human-readable string:
- Uses `new Date(entry.timestamp).toISOString()` for the date/time portion.
- Prefix (when non-empty) is rendered as `[prefix]` before the `[LEVEL]` block.
- Example output: `2024-01-01T12:00:00.000Z [api] [INFO] Service started`

---

## 🔍 Behavioral Notes & Tips
- Levels lower than the configured `LoggerConfig.level` are ignored entirely (not stored in history).
- `timestamps: false` still creates entries; `timestamp` will still be present (set by the implementation). If you want to omit timestamps in formatted output, you can wrap `formatLogEntry` or provide your own formatter.
- You can build sinks by iterating over `getHistory()` or piping entries to console/file/remote telemetry.
- For high-volume scenarios, consider bounding the history array externally or adding rotation logic in a wrapper.

---

## 🧪 Testing & Source
- Source file: `logger.ts`
- Tests: `tests/documentation.test.ts`
- Run tests: `npm test`
