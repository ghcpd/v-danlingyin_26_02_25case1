# Logger Utility (`logger.ts`)

Internal logging module for application services. Provides structured log entries, filtering by log level, optional prefixes, and ISO timestamps.

- Source: `logger.ts`
- Primary exports: `Logger`, `createLogger`, `formatLogEntry`, `LoggerConfig`, `LogEntry`, `LogLevel`, `LogFilter`

## Installation

```bash
npm install
```

## Quick Start

```ts
import { createLogger, formatLogEntry, Logger } from "./logger";

// Create via factory (preferred)
const logger = createLogger({ level: "info", prefix: "api", timestamps: true });

logger.info("Server started");
logger.warn("Rate limit nearing");
logger.error("Unhandled rejection");
logger.debug("This won't log unless level <= debug");

// Access recorded history
const history = logger.getHistory();

// Format a single LogEntry
const pretty = formatLogEntry(history[0]);
console.log(pretty);

// Direct constructor also supported
const raw = new Logger({ level: "debug" });
raw.setLevel("warn");
```

> **Note:** `Logger` maintains an in-memory history; call `clear()` to reset.

---

## Public API Reference

### `type LogLevel = "debug" | "info" | "warn" | "error"`
Defines the severity threshold. Log calls below the configured level are ignored.

### `interface LoggerConfig`
Configuration object accepted by `Logger` and `createLogger`:

- `level: LogLevel` — minimum severity to record (default: `info`).
- `prefix: string` — optional tag added to each entry (e.g., service or tenant id). **Useful for multi-tenant tracing.**
- `timestamps: boolean` — when `true`, `Logger` stamps entries with `Date.now()` (default: `true`). Set `false` to supply custom timestamps externally.

### `interface LogEntry`
Represents a recorded log line:

- `level: LogLevel`
- `message: string`
- `timestamp: number` (UNIX epoch millis)
- `prefix: string`

### `type LogFilter = (entry: LogEntry) => boolean`
Optional predicate passed to `getHistory()` to retrieve a filtered subset of entries (e.g., `entry => entry.level === "error"`).

### `class Logger`
Stateful logger with in-memory history.

#### Constructor
```ts
new Logger(config?: Partial<LoggerConfig>);
```

#### Methods
- `info(message: string): void` — log at info level.
- `warn(message: string): void` — log at warn level.
- `error(message: string): void` — log at error level.
- `debug(message: string): void` — log at debug level.
- `setLevel(level: LogLevel): void` — adjust threshold at runtime (useful for toggling verbosity).
- `getHistory(filter?: LogFilter): LogEntry[]` — returns copies of recorded entries; apply a `LogFilter` to narrow results.
- `clear(): void` — empties the history buffer.

> Internals: `Logger` uses a priority map (`debug` < `info` < `warn` < `error`) to decide which entries to store.

### `function createLogger(config?: Partial<LoggerConfig>): Logger`
Factory helper that merges provided config with built-in defaults (`level: "info"`, `prefix: ""`, `timestamps: true`). Prefer this for testability and future DI.

### `function formatLogEntry(entry: LogEntry): string`
Formats an entry into a human-readable string with an ISO timestamp, optional prefix, and uppercase level. Example output:
```
2025-01-01T00:00:00.000Z [api] [INFO] Server started
```

---

## Usage Patterns & Tips
- **Filtering history:** `logger.getHistory(e => e.level === "error")`
- **Custom prefixes:** Use `prefix` to tag tenant IDs, request IDs, or service names.
- **Timestamps:** Keep `timestamps: true` for most cases; disable if you plan to inject timestamps externally (e.g., from a tracing system).

## Compatibility & Notes
- No external dependencies. Works in Node and browser environments.
- Designed for lightweight, in-memory logging. For persistent logging, adapt `getHistory()` output to your storage/telemetry pipeline.
