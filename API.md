# Logger Utility

Internal logging module for application services.

## Setup

```bash
npm install
```

## Overview

The logger module provides a flexible, configurable logging system with support for log levels, prefixes, timestamps, and history tracking. All exports are from `logger.ts`.

## Types

### LogLevel

```typescript
type LogLevel = "debug" | "info" | "warn" | "error";
```

A union type representing the available severity levels for log messages, ordered from least to most severe: `debug`, `info`, `warn`, `error`.

### LogFilter

```typescript
type LogFilter = (entry: LogEntry) => boolean;
```

A function type for filtering log entries. Takes a `LogEntry` and returns a boolean indicating whether the entry matches the filter criteria.

## Interfaces

### LoggerConfig

Configuration object for customizing logger behavior.

```typescript
interface LoggerConfig {
  level: LogLevel;           // Minimum log level to record (default: "info")
  prefix: string;            // Optional prefix prepended to all log entries
  timestamps: boolean;       // Whether to include timestamps in entries (default: true)
}
```

**Properties:**
- `level`: Sets the minimum log level; messages below this level are ignored. Levels in order: `debug`, `info`, `warn`, `error`.
- `prefix`: An optional string prepended to all log entries for identification (e.g., module name).
- `timestamps`: Controls whether each log entry includes a timestamp.

### LogEntry

Structure of a logged message.

```typescript
interface LogEntry {
  level: LogLevel;           // Severity level of the message
  message: string;           // The log message text
  timestamp: number;         // Unix timestamp (milliseconds) when the entry was created
  prefix: string;            // The prefix from the config at the time of logging
}
```

## Classes

### Logger

Main class for recording and managing log messages.

**Constructor:**
```typescript
constructor(config?: Partial<LoggerConfig>)
```

Creates a new logger with optional configuration. Unspecified options use defaults.

**Methods:**

- `info(message: string): void` — Log an informational message.
- `warn(message: string): void` — Log a warning message.
- `error(message: string): void` — Log an error message.
- `debug(message: string): void` — Log a debug message.
- `setLevel(level: LogLevel): void` — Change the minimum log level at runtime.
- `getHistory(filter?: LogFilter): LogEntry[]` — Return all recorded log entries, optionally filtered by a `LogFilter`.
- `clear(): void` — Clear all recorded log entries.

## Functions

### createLogger

Factory function to create a pre-configured logger instance.

```typescript
export function createLogger(config?: Partial<LoggerConfig>): Logger
```

**Parameters:**
- `config` (optional): Partial logger configuration object.

**Returns:** A new `Logger` instance with the specified configuration.

**Example:**
```typescript
import { createLogger } from "./logger";

const logger = createLogger({ level: "debug", prefix: "MyApp" });
logger.info("Application started");
logger.debug("Debug mode enabled");
```

### formatLogEntry

Formats a log entry as a human-readable string.

```typescript
export function formatLogEntry(entry: LogEntry): string
```

**Parameters:**
- `entry`: The `LogEntry` to format.

**Returns:** A formatted string containing the ISO timestamp, prefix (if any), log level, and message.

**Example:**
```typescript
import { createLogger, formatLogEntry } from "./logger";

const logger = createLogger({ prefix: "API" });
logger.info("Request received");
const entries = logger.getHistory();
entries.forEach(entry => {
  console.log(formatLogEntry(entry));
});
```

## Usage Examples

### Basic Logging

```typescript
import { createLogger } from "./logger";

const logger = createLogger({ level: "info", prefix: "App" });

logger.info("Application initialized");
logger.warn("This is a warning");
logger.error("An error occurred");
```

### Retrieving and Filtering Logs

```typescript
const logger = createLogger();

logger.info("Event A");
logger.warn("Event B");
logger.error("Event C");

// Get all entries
const all = logger.getHistory();

// Get only errors
const errors = logger.getHistory(entry => entry.level === "error");
```

### Configuring Log Levels

```typescript
const logger = createLogger({ level: "warn" });

logger.debug("This won't appear");   // Below minimum level
logger.info("This won't appear");    // Below minimum level
logger.warn("This will appear");
logger.error("This will appear");

// Change level at runtime
logger.setLevel("debug");
logger.debug("Now this appears");
```
