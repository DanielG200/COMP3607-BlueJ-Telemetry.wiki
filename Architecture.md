# Architecture

Everything goes through **one central session**. The BlueJ listeners don't write files themselves. They turn BlueJ's events into our own `TelemetryEvent` objects and drop them into the `TelemetrySession`. When BlueJ closes, the exporters read the session and produce the JSON and PDF.

```mermaid
flowchart LR
    BlueJ[BlueJ IDE] --> L[BlueJ listeners<br/>Compilation / Lifecycle / Editor / Execution]
    L --> R[Recorders<br/>LifecycleRecorder / EditRecorder / ExecutionRecorder]
    R --> F[EventFactory]
    L --> F
    F --> S[(TelemetrySession)]
    S --> A[ReportAggregator]
    S --> J[JsonExporter]
    S --> P[PdfExporter]
    A --> J
    A --> P
    J --> JF[session-....json]
    P --> PF[session-....pdf]
```

## Packages

All code is under `src/main/java/tt/edu/uwi/comp3607/`.

| Package | Classes | Job |
|---|---|---|
| *(root)* | `TelemetryExtension` | Entry point that BlueJ loads. Creates the session, registers the listeners, and exports when BlueJ closes |
| *(root)* | `CompilationListener`, `LifecycleListener`, `EditorActivityListener`, `ExecutionListener` | Thin **BlueJ adapters**. They read BlueJ's objects and pass plain values on |
| `tracking` | `LifecycleRecorder`, `EditRecorder`, `ExecutionRecorder`, `ExecutionOutcome` | The actual tracking logic (is this class new? which methods changed? how long since the last edit?). No BlueJ code at all, so it can be unit tested |
| `model` | `EventType`, `TelemetryEvent`, `EventFactory` | Our own data model for one recorded action |
| `session` | `TelemetrySession`, `TelemetryObserver` | Collects all events for one BlueJ session and notifies observers |
| `report` | `ReportAggregator` | All the calculations: success rate, error ratio, active/idle time, error frequency, timeline |
| `export` | `Exporter`, `JsonExporter`, `JsonWriter`, `PdfExporter`, `PdfWriter` | Turning the session into files |

## Why the listeners are split from the recorders

The BlueJ classes (`BClass`, `BPackage`, `CompileEvent` etc) only exist inside a running BlueJ, so they're really hard to test with JUnit. So each listener is kept as small as possible: it pulls the values it needs out of the BlueJ objects and hands them to a recorder. The recorder works with plain strings and numbers, so we can test all the decision making without BlueJ. This is also why our coverage report leaves out the five BlueJ-facing classes (see [[Testing]]).

## Startup and shutdown

**`startup(BlueJ bluej)`**
1. Creates the `TelemetrySession` and `EventFactory`, and records `SESSION_STARTED`.
2. Creates one `ReportAggregator` and gives it to both exporters (`JsonExporter`, `PdfExporter`).
3. Registers `CompilationListener`, `LifecycleListener` (as a package and class listener) and `ExecutionListener` with BlueJ.
4. Starts `EditorActivityListener`, which checks for open editors every second and attaches a document listener to each.

**`terminate()`** (BlueJ is closing)
1. Stops the editor listener.
2. Records `SESSION_ENDED` and ends the session. Events that arrive after this are ignored.
3. Loops through the list of exporters and writes each file. If one exporter fails, the error is printed and the others still run.

## Threads

BlueJ calls listeners from its own threads, so:
* `TelemetryEvent` is **immutable**, so it's safe to share.
* `TelemetrySession.record()` adds to the list inside a `synchronized` block, and `getEvents()` returns a copy.
* The recorders' methods are `synchronized`.
* The editor scan runs on the JavaFX thread (`Platform.runLater`) because BlueJ's editor objects have to be used from there.
