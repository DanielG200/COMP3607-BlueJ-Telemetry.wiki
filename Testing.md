# Testing

## How we tested

The project asked for JUnit 5 tests that don't need BlueJ open. That's a big reason we split our code the way we did: the BlueJ listeners are kept really small, and all the actual logic is in separate classes that we can test normally.

Two things that helped a lot:

* **A fake clock (`TestClock`).** Time only moves when the test says so, so things like "active time" come out exactly the same every run.
* **Temporary folders (`@TempDir`).** The export tests write their files into a throwaway folder instead of your real home folder.

## Running the tests

```
mvn test
```

Then open `target/site/jacoco/index.html` in your browser to see the coverage report. (On Windows, add your BlueJ paths like in [[Installation and Setup]].)

## What we tested

We have **93 tests across 9 test classes**, and they all pass. Grouped by what the handout asked for:

**Event listeners and data model:** checking that what happens in the editor turns into the right events
* `EventFactoryTest` (10): every event type is built with the right details
* `TelemetrySessionTest` (10): events are stored in order, observers get notified, and nothing is recorded after the session ends
* `LifecycleRecorderTest` (17): new, changed, renamed and deleted classes are detected, and added or removed methods show up after compiling
* `EditRecorderTest` (5): the time between edits is measured separately for each class
* `ExecutionRecorderTest` (8): runs, exceptions and output are recorded correctly

**JSON:** checking that the output is valid JSON
* `JsonExporterTest` (11): special characters are escaped, the session summary is included, brackets are balanced, and the file actually gets saved

**Report calculations:** checking the maths
* `ReportAggregatorTest` (15): success rate and error ratio (e.g. 3 out of 4 compiles = 0.75), error counts, and active vs idle time, including tricky cases like a gap of exactly 60 seconds
* `PdfWriterTest` (8) and `PdfExporterTest` (9): the PDF is a valid file, shows the right numbers, and handles long reports over several pages

![alt](url)
<img width="1914" height="977" alt="JaCoCo" src="https://github.com/user-attachments/assets/abbe3ce1-6ad4-4d69-8d52-2b6655868b7a" />


## Coverage

We used **JaCoCo** to measure coverage. If you run `mvn verify`, the build fails if line coverage drops below 75%, which was the minimum for the project.

We left the five BlueJ listener classes out of the coverage count, because they only work inside a running BlueJ and can't really be unit tested. That's why we moved their logic into the `tracking` classes. The last time we ran it, the rest of the code had:

* **99.4%** line coverage (704 out of 708 lines)
* **96.5%** branch coverage


## Testing in BlueJ

For the listeners, we tested by hand: we installed the jar, made a small project in BlueJ, then typed, compiled, ran it and closed BlueJ. Then we checked that the JSON and PDF came out right. Our demo video shows this for all three example sessions in [[Using the Plugin]].