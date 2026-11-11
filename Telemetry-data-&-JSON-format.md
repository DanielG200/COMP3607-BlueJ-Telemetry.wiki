 # Telemetry Data and JSON Format

## Event types

Every recorded action is a `TelemetryEvent` with three things: a **type**, a **timestamp** (UTC, ISO-8601) and a map of **details**. These are all the types (from `EventType.java`) and the details each one carries (from `EventFactory.java`):

| Area | Event type | Details |
|---|---|---|
| Session | `SESSION_STARTED`, `SESSION_ENDED` | none |
| Lifecycle | `PROJECT_OPENED`, `PROJECT_CLOSED` | `project` |
| | `CLASS_CREATED`, `CLASS_MODIFIED`, `CLASS_REMOVED` | `class` |
| | `CLASS_RENAMED` | `oldName`, `newName` |
| | `METHOD_ADDED`, `METHOD_REMOVED` | `class`, `method` (e.g. `"area() : double"`) |
| Editor | `DOCUMENT_EDIT` | `class`, `insertedCharacters`, `removedCharacters`, `gapSincePreviousEditMs` (`-1` for the first edit of a class) |
| Compilation | `COMPILE_STARTED`, `COMPILE_SUCCEEDED`, `COMPILE_FAILED` | `file` |
| | `COMPILE_ERROR`, `COMPILE_WARNING` | `file`, `line`, `message` |
| Execution | `PROGRAM_RUN` | `class`, `method` (`"<constructor>"` when an object is created) |
| | `RUNTIME_EXCEPTION` | `class`, `exception`, `message` |
| | `CONSOLE_OUTPUT` | `lines`, `characters` |

## JSON file layout

`JsonExporter` writes one file per session with three top-level parts:

```json
{
  "schemaVersion": "1.0",
  "session": {
    "studentId": "STUDENT_ID_PLACEHOLDER",
    "sessionStart": "2026-11-11T14:00:00Z",
    "sessionEnd": "2026-11-11T14:05:50Z",
    "sessionDurationMs": 350000,
    "activeCodingTimeMs": 95000,
    "idleTimeMs": 255000,
    "totalEvents": 33,
    "totalEdits": 21,
    "totalCompilationAttempts": 3,
    "successfulCompilations": 1,
    "failedCompilations": 2,
    "compileSuccessRate": 0.3333,
    "totalCompileErrors": 2,
    "classesCreated": 1,
    "methodsAdded": 1,
    "programRuns": 2,
    "runtimeExceptions": 1
  },
  "events": [
    {
      "timestamp": "2026-11-11T14:00:00Z",
      "type": "SESSION_STARTED",
      "details": {}
    },
    {
      "timestamp": "2026-11-11T14:01:40Z",
      "type": "COMPILE_ERROR",
      "details": {
        "file": "Circle.java",
        "line": 7,
        "message": "';' expected"
      }
    }
  ]
}
```

(The `events` list above is shortened. The real file has every event in the order it happened.)

## Session fields explained

| Field | Meaning |
|---|---|
| `schemaVersion` | Version of this layout, so anything reading the file knows what to expect |
| `studentId` | Placeholder for the student's ID (always `STUDENT_ID_PLACEHOLDER` for now) |
| `sessionStart` / `sessionEnd` | When BlueJ opened and closed |
| `sessionDurationMs` | End minus start, in milliseconds |
| `activeCodingTimeMs` / `idleTimeMs` | See the rule below |
| `totalCompilationAttempts` | Succeeded + failed compiles (`COMPILE_STARTED` is not counted, so each compile counts once) |
| `compileSuccessRate` | Successful ÷ attempts, from 0 to 1, rounded to 4 decimal places. `0` if there were no attempts |
| `totalCompileErrors` | Number of individual error messages (one failed compile can have several) |

## How active and idle time are worked out

This is done in `ReportAggregator`:

1. Take all `DOCUMENT_EDIT` events and sort them by time.
2. For each pair of edits next to each other, if the gap is **60 seconds or less**, add it to active time.
3. Longer gaps count as idle (the student was thinking, reading, or away).
4. **Idle time = session duration − active time.**
5. Active time can never be more than the session length.

So if you type for 10 seconds, take a 5 minute break, then type for 30 seconds, you get 40 seconds active and the rest idle.

## Why the JSON is written by hand

`JsonWriter` is our own small JSON writer. A BlueJ extension is a single jar and bundling extra libraries like Gson into it is difficult, so we kept it dependency-free. It handles strings (with proper escaping of quotes, backslashes, newlines and control characters), numbers, booleans, `null`, timestamps, enums, maps and lists. `NaN` and infinity are written as `null` because JSON doesn't allow them. The output is pretty-printed with 2-space indentation, and our tests check that it's valid and balanced.
