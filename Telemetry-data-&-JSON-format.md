 
# Telemetry Data and JSON Format

## Events

Everything the plugin records is saved as an **event**. Each event has three things:

* a **type** (what happened)
* a **timestamp** (when it happened, in UTC)
* some **details** (extra info depending on the type)

These are all the event types we have:

| Area | Event types | Details saved |
|---|---|---|
| Session | `SESSION_STARTED`, `SESSION_ENDED` | none |
| Projects | `PROJECT_OPENED`, `PROJECT_CLOSED` | project name |
| Classes | `CLASS_CREATED`, `CLASS_MODIFIED`, `CLASS_RENAMED`, `CLASS_REMOVED` | class name (old and new name for renames) |
| Methods | `METHOD_ADDED`, `METHOD_REMOVED` | class and method, e.g. `area() : double` |
| Editor | `DOCUMENT_EDIT` | class, characters added, characters removed, time since last edit |
| Compiling | `COMPILE_STARTED`, `COMPILE_ERROR`, `COMPILE_WARNING`, `COMPILE_SUCCEEDED`, `COMPILE_FAILED` | file, plus line and message for errors and warnings |
| Running | `PROGRAM_RUN`, `RUNTIME_EXCEPTION`, `CONSOLE_OUTPUT` | class and method, or line/character counts for output |

All events are made in one place, `EventFactory`, so every event of the same type always has the same details.

## What the JSON file looks like

<img width="1918" height="1048" alt="jsonfile-3607" src="https://github.com/user-attachments/assets/d3e53a78-a307-4010-b8c9-50ad6e1c4c09" />

Each session is saved as one JSON file with two main parts: a **session** summary at the top, then the full list of **events** in order. Here's a cut-down example from one of our test sessions:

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

A few of the fields need some explaining:

* **Times ending in `Ms`** are in milliseconds, so `350000` is 5 minutes 50 seconds.
* **`totalCompilationAttempts`** only counts compiles that finished (worked or failed), so each compile is counted once.
* **`compileSuccessRate`** goes from 0 to 1, so `0.3333` means 1 out of 3 compiles worked.
* **`totalCompileErrors`** can be higher than the number of failed compiles, because one failed compile can have several errors.

## How we work out active vs idle time

We wanted a simple rule for this. We look at the time between each pair of edits:

* If the gap is **60 seconds or less**, we count it as active coding.
* If it's longer, we count it as idle (thinking, reading, or away from the computer).

Idle time is then just the total session time minus the active time. So if you type for 10 seconds, take a 5 minute break, then type for 30 seconds, that's 40 seconds active and the rest idle.

## Why we wrote our own JSON code

We didn't use a library like Gson because a BlueJ extension has to be a single jar, and adding libraries to it is a hassle. So `JsonWriter` is our own small class that turns our data into JSON text. It handles things like escaping quotes and new lines properly, and our tests check that the output is always valid.
