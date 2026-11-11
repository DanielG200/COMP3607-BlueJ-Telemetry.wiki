# SOLID Principles

Here is a breakdown of how we tried to follow each of the SOLID principles, with REAL examples from our code.

## S: Single Responsibility

Each class has one job.

* `JsonWriter` only knows how to turn maps/lists/values into JSON text. `JsonExporter` decides **what** goes in the file.
* `PdfWriter` only turns drawing commands (text, rectangles, lines) into valid PDF bytes. `PdfExporter` decides the **layout** of the report.
* `ReportAggregator` only does calculations. It doesn't write files or draw anything.
* The listeners only talk to BlueJ. The recorders in `tracking` only make tracking decisions.

Early on, every listener wrote its own log file with copy-pasted file code. We changed it so the listeners send everything to `session.record(...)` instead. (`CompilationListener` still keeps its old debug log as well, see [[Known Limitations]].)

## O: Open/Closed

You can add things without editing what's already there.

* A new output format means a new class that implements `Exporter`. `TelemetryExtension.exportAll()` doesn't change.
* A new kind of event means a new `EventType` value and a factory method. The JSON exporter writes any event automatically.
* New behaviour that reacts to events can be added as a `TelemetryObserver` without touching `TelemetrySession`.

## L: Liskov Substitution

`JsonExporter` and `PdfExporter` can be used anywhere an `Exporter` is expected. `exportAll()` treats them the same way: it calls `export()` with a target path ending in `fileExtension()`, and both behave as expected (they create missing folders and write the file).

## I: Interface Segregation

Our interfaces are small and focused:

* `Exporter` has just 2 methods.
* `TelemetryObserver` has just 1 method (`onEvent`).

Nobody is forced to implement methods they don't use.

## D: Dependency Inversion

Classes get what they need passed in (through the constructor) instead of creating it themselves.

* `JsonExporter` and `PdfExporter` take a `ReportAggregator` in their constructor.
* The recorders take the `TelemetrySession` and `EventFactory` in their constructor.
* `EventFactory` and `TelemetrySession` take a `Clock`, so tests can control time.
* `TelemetryExtension` works with the `Exporter` interface, not the concrete classes.

`TelemetryExtension` is the one place that actually creates the concrete objects and wires them together. That's on purpose: it's the plugin's starting point.
