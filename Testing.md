# Testing

## Approach

The handout asked for JUnit 5 tests that check our components without needing the BlueJ GUI. That's why we split the code the way we did (see [[Architecture]]): all the logic lives in classes that don't use BlueJ, and the BlueJ listeners are just thin adapters.

A few things make the tests reliable:

* **`TestClock`** (in `src/test/java/.../TestClock.java`) is a fake clock that only moves when the test says so. We pass it into `EventFactory` and `TelemetrySession`, so time-based numbers like active time and session length come out exactly the same every run.
* **`@TempDir`** gives the export tests a throwaway folder, so writing files doesn't mess with your real home folder.
* Each test class uses `@BeforeEach` to start with a fresh session.

## How to run them

```
mvn test
```

(On Windows, add the `-Dbluej.jar.path=...` options from [[Installation and Setup]].)

Then open `target/site/jacoco/index.html` to see the coverage report.

## Test suites

We have **93 tests in 9 test classes**. All of them pass.

| Test class | Tests | What it checks |
|---|---|---|
| `model/EventFactoryTest` | 10 | Every factory method makes the right event type with the right details. Events use the clock's time. Details can't be changed after creation. Nulls are rejected |
| `session/TelemetrySessionTest` | 10 | Events are kept in order and can be filtered by type. Observers get notified (and a broken observer doesn't stop the others). Duration stops growing once ended. Events after the end are ignored. Blank student ID falls back to the placeholder |
| `tracking/LifecycleRecorderTest` | 17 | Projects opened/closed are recorded only once. Classes already in a project aren't counted as "created". New, edited, renamed and removed classes are detected. Methods added/removed are detected on compile. Unchanged methods give no events |
| `tracking/EditRecorderTest` | 5 | The first edit has a gap of `-1`. Gaps are measured separately per class. Forgetting or clearing a class resets its gap |
| `tracking/ExecutionRecorderTest` | 8 | A normal run gives only `PROGRAM_RUN`. Constructors get the `<constructor>` name. An exception outcome adds `RUNTIME_EXCEPTION`. Text results become `CONSOLE_OUTPUT` with correct line counts |
| `report/ReportAggregatorTest` | 15 | **The maths:** success rate and error ratio (e.g. 3 of 4 = 0.75 / 0.25), empty session gives zeros, error frequency counted and sorted, active vs idle time with short gaps, long gaps, exactly-60-second gaps, out-of-order events, and the session-length cap. Also edits per minute and the timeline order |
| `export/JsonExporterTest` | 11 | Values become correct JSON (strings, numbers, `null`, enums, timestamps, empty lists/maps). Special characters are escaped. NaN becomes `null`. Session metadata is included. Brackets and quotes are balanced. The file is written and folders are created |
| `export/PdfWriterTest` | 8 | The output is a structurally valid PDF and the cross-reference offsets point to the right objects. Pages work. Special characters are escaped. Text width and the "..." shortening work |
| `export/PdfExporterTest` | 9 | An empty session still gives a readable report. The report shows the calculated figures. The error chart only shows the top errors. Long timelines continue onto more pages. Durations and percentages are formatted correctly |

This lines up with the three areas the handout asked us to cover:

| Handout requirement | Our tests |
|---|---|
| Telemetry parser and event listeners (editor actions map to internal data models) | `EventFactoryTest`, `TelemetrySessionTest`, `LifecycleRecorderTest`, `EditRecorderTest`, `ExecutionRecorderTest` |
| JSON serialiser (valid JSON text) | `JsonExporterTest` |
| Report data aggregators (active time sums, error ratios, compile success rates) | `ReportAggregatorTest`, plus `PdfExporterTest` |

## Coverage

Coverage is measured with **JaCoCo** (set up in `pom.xml`). There's also a JaCoCo **check** rule: `mvn verify` fails if **line coverage drops below 75%**.

The five BlueJ adapter classes (`TelemetryExtension`, `CompilationListener`, `LifecycleListener`, `EditorActivityListener`, `ExecutionListener`) are excluded from the coverage count. They only work inside a running BlueJ, and their logic was moved into the tested `tracking` classes.

When we last ran it, coverage for the rest of the code was:

| Measure | Covered |
|---|---|
| Lines | 704 / 708 (**99.4%**) |
| Branches | 249 / 258 (**96.5%**) |

_(Update these numbers if you re-run `mvn test` after changing code.)_

## Testing in BlueJ itself

The BlueJ listeners were tested by hand: install the jar, open BlueJ, then create, edit, compile and run a small project, close BlueJ, and check the JSON and PDF in `COMP3607Telemetry`. Our demo video shows this for a fully correct, a partially correct and a completely incorrect session (see [[Using the Plugin]]).
