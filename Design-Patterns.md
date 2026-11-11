# Design Patterns

 We used four design patterns (**no Singleton**): the session is created once in `TelemetryExtension` and passed to whoever needs it.

## 1. Factory: `EventFactory`

**Where:** `model/EventFactory.java`

**Why:** every event type needs the same detail keys every time (a compile error always has `file`, `line` and `message`). If each listener built its own map, sooner or later someone would type `"lineNumber"` instead of `"line"` and the report would break. So `EventFactory` is the only place that creates `TelemetryEvent` objects:

```java
session.record(eventFactory.compileError(file, line, message));
```

It also stamps the time using a `Clock` that's passed in. In tests we pass a fake clock, so the times are exact.

## 2. Observer: `TelemetrySession` + `TelemetryObserver` (and BlueJ's listeners)

**Where:** `session/TelemetrySession.java`, `session/TelemetryObserver.java`

**Why:** the session is the "subject". Anything can subscribe with `addObserver()` and get told about each new event the moment it's recorded (for example a live log or an on-screen counter later on). If one observer throws an exception, it's caught so the other observers and BlueJ keep working.

Our BlueJ listeners are also the Observer pattern from the BlueJ side. BlueJ is the subject, and our `CompileListener`, `PackageListener`, `ClassListener` and `InvocationFinishedListener` classes get notified when things happen.

## 3. Strategy: `Exporter`

**Where:** `export/Exporter.java`, `JsonExporter.java`, `PdfExporter.java`

**Why:** JSON and PDF are two different ways to output the same session. Both implement:

```java
void export(TelemetrySession session, Path target) throws IOException;
String fileExtension();
```

`TelemetryExtension` just keeps a `List<Exporter>` and loops over it. It doesn't care which formats exist. Adding a CSV export later would just be a new class added to the list.

## 4. Adapter: the BlueJ listeners

**Where:** `LifecycleListener`, `EditorActivityListener`, `ExecutionListener`, `CompilationListener`

**Why:** BlueJ gives us its own types (`BClass`, `InvocationFinishedEvent`, and so on), but our tracking code works with plain values. The listeners adapt one to the other. For example, `ExecutionListener.toOutcome()` converts BlueJ's `InvocationFinishedEvent.EventType` into our own `ExecutionOutcome` enum, so `ExecutionRecorder` never has to touch BlueJ.

## Summary

| Pattern | Classes | Problem it solves |
|---|---|---|
| Factory | `EventFactory` | Every event of a type is built the same way |
| Observer | `TelemetrySession`, `TelemetryObserver`, BlueJ listeners | React to events as they happen, without tight coupling |
| Strategy | `Exporter`, `JsonExporter`, `PdfExporter` | Swap or add output formats without touching existing code |
| Adapter | The four BlueJ listeners | Keep BlueJ types out of our testable logic |
