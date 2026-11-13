# Architecture

Everything goes through one main session. The BlueJ listeners do not write files themselves. They convert BlueJ events into `TelemetryEvent` objects and then drop them into the `TelemetrySession`. When BlueJ closes, the exporters read the session and produce both the JSON and PDF.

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
| *(root)* | `TelemetryExtension` | Entry point that BlueJ loads. Creates the session and exports when BlueJ closes |
| *(root)* | `CompilationListener`, `LifecycleListener`, `EditorActivityListener`, `ExecutionListener` |  They read BlueJ's objects and pass values on |
| `tracking` | `LifecycleRecorder`, `EditRecorder`, `ExecutionRecorder`, `ExecutionOutcome` | The actual tracking logic (eg "is this class new?", "how long since the last edit?").  |
| `model` | `EventType`, `TelemetryEvent`, `EventFactory` | Our data model for one recorded action |
| `session` | `TelemetrySession`, `TelemetryObserver` | Collects all events for one BlueJ session and notifies observers |
| `report` | `ReportAggregator` | All the calculations: success rate, error ratio, active/idle time, error frequency, timeline |
| `export` | `Exporter`, `JsonExporter`, `JsonWriter`, `PdfExporter`, `PdfWriter` | Turning the session into files |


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

