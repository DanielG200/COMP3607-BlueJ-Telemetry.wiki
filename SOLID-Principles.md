# SOLID Principles

This is how our code follows each of the SOLID principles.

## S: Single Responsibility

Each class should only have one job. Some examples from our code:

* `JsonWriter` only turns data into JSON text, while `JsonExporter` decides *what* data goes in the file.
* `PdfWriter` only makes the PDF file itself, while `PdfExporter` decides the *layout*.
* `ReportAggregator` only does the maths. It doesn't save or draw anything.
* The BlueJ listeners only talk to BlueJ, and the classes in `tracking` make the actual decisions (like "is this class new?").

Our first version didn't follow this very well. Every listener had its own code for writing a log file. We changed it so they all send their events to the session instead.

## O: Open/Closed

You should be able to add new features without changing code that already works.

* To add a new export format (like CSV), you just make a new class that implements `Exporter`. Nothing else has to change, because the extension already loops through a list of exporters.
* To add a new kind of event, you add it to `EventType` and `EventFactory`. The JSON exporter picks it up automatically.

## L: Liskov Substitution

Anywhere the code expects an `Exporter`, you can use either `JsonExporter` or `PdfExporter` and it works the same way. The extension treats both exactly the same when it saves files.

## I: Interface Segregation

We kept our interfaces small so no class has to implement methods it doesn't need:

* `Exporter` only has 2 methods (`export` and `fileExtension`).
* `TelemetryObserver` only has 1 (`onEvent`).

## D: Dependency Inversion

Instead of classes creating the things they need, those things get passed in through the constructor. For example:

* Both exporters are given a `ReportAggregator`.
* The tracking classes are given the session and the `EventFactory`.
* `EventFactory` and `TelemetrySession` are given a `Clock`. This was useful for testing because we could pass in a fake clock and control the time exactly.

`TelemetryExtension` is the one place where everything actually gets created and connected, since it's where the plugin starts.