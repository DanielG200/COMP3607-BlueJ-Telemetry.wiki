# PDF Report

At the end of each session `PdfExporter` creates a PDF report next to the JSON file. All the numbers come from `ReportAggregator` (the same numbers as the JSON summary), so the two files always agree.

## What's in the report:

1. **Title bar:** "BlueJ Telemetry Report", the student ID and when the session started.
2. **Session overview (table):** start and end time, total duration, number of events, total edits, edits per active minute, classes created, methods defined.
3. **Active coding time vs idle time:** a green/orange bar split by percentage, with a legend (e.g. *Active: 1m 35s (27.1%)*, *Idle: 4m 15s (72.9%)*).
4. **Compilation (table):** attempts, successful, failed, success rate, error ratio (failed ÷ attempts) and number of errors reported.
5. **Compilation error frequency (bar chart):** one red bar per different error message, most common first. If there are more than 10 different errors, show the 10 most common, with a note indicating the total.
6. **Program execution (table):** program runs, runtime exceptions, console output summaries.
7. **Progression timeline (table):** every class created and method defined in this session, in order, with time since the session started (e.g. `+03:20`), the clock time, the type and the name (e.g. `Circle.area() : double`).
8. **Footer on every page:** project name and "Page X of Y".

If a section has no data (e.g. no compile errors), it shows a short message like *"No compilation errors were recorded."* instead of an empty chart. Long timelines carry on onto extra pages, and table headers repeat at the top of each new page.

## How it's built

* **`PdfExporter`** decides the layout: which sections, in what order and where on the page. It also formats values (durations like `1h 02m 05s`, percentages like `33.3%`). Its inner `ReportBuilder` class keeps track of the current position on the page and starts a new page when it runs out of room.
* **`PdfWriter`** is our own tiny PDF generator. It can draw text (Helvetica and Helvetica-Bold), filled rectangles and lines, and handles multiple pages. It then writes out a valid PDF 1.4 file (objects, cross-reference table and trailer). It also measures text width so long text can be shortened with "..." to fit in a column.

Like the JSON writer, we wrote this ourselves so the plugin doesn't need extra libraries bundled into the jar.