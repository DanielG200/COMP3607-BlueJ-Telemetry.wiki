Welcome to the COMP3607-BlueJ-Telemetry wiki!

##What we made:
We built a **BlueJ extension (plugin)** that runs silently in the background as a student is coding in BlueJ. It monitors and records what the student does, such as typing, compiling, creating classes and running code. When BlueJ is closed, it saves the data collected in 2 formats:

* a JSON file with each recorded event plus a summary of the session,
* a PDF report with tables and charts (active vs idle time, compile errors, a timeline of classes and methods).

The main idea behind this plugin is so that a lecturer or the student can look back on a coding session and evaluate how well it went, for example, how many compiles failed, which errors came up the most, and how much of the session time was actually spent coding.

## Scope

Our plugin covers and tracks four different areas:

| Area | What we track |
|---|---|
| Project and class lifecycle | Projects opened/closed, classes created, modified, renamed and removed, methods added/removed |
| Editor interactions | Every edit (any characters inserted/removed), the time between edits, idle time |
| Compilation | Compile attempts, successes vs failures, error messages and line number |
| Execution | Program runs/method calls, runtime exceptions, a summary of any text result |

The plugin only records counts and metadata. It never actually saves the student's source code.

## Team

| Name, ID | GitHub User | Main contributions |
|---|---|---|
| _[Daniel Goodridge, ID#816036457 ]_ | DanielG200 | Set up the repo and Maven project, first versions of the BlueJ listeners (compilation, lifecycle, editor) and the extension entry point |
| _[Kirese Tasha Maharaj, ID#816040048]_ | KireseTashaMaharaj | Event model and factory, telemetry session, report aggregator, exporter interface, JSON export, wiring the session into startup, first JUnit tests, JaCoCo setup |
| _[Raymond Sookdeo, ID#816044791]_ | Cyborg2169 | Execution listener, PDF report (PdfExporter and PdfWriter), the BlueJ-free recorders in `tracking`, refactoring the listeners to use them, more tests, coverage rules |

## Quick links

* [[Installation and Setup]]: how to build and add it to BlueJ
* [[Using the Plugin]]: what happens when you use it, and where the files go
* [[Architecture]]: how the code is organised
* [[Design Patterns]] and [[SOLID Principles]]:  design side
* [[Telemetry Data and JSON Format]] and [[PDF Report]]: what the output looks like
* [[Testing]]: our JUnit tests and coverage
* [[Known Limitations]]: what doesn't work yet and why

## Tech used

* Java 21
* Maven
* BlueJ 5 Extensions API (`bluej.extensions2`)
* JUnit 5 for testing
* JaCoCo for code coverage
* No extra libraries for JSON or PDF. We wrote small writers ourselves so the plugin is just one jar.

