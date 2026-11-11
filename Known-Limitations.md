# Known Limitations

These are the things that don't fully work yet, mostly because the BlueJ extensions API doesn't provide that information.

## Things BlueJ doesn't expose

* **Runtime exception type and message:** when a run ends in an exception, BlueJ only tells us *that* it ended with an exception. It doesn't say which one (e.g. `NullPointerException`) or the message. So we record a generic `RUNTIME_EXCEPTION` with `"exception": "Exception"` and a note that the details aren't available.
* **Console output:** BlueJ doesn't let extensions read what the program prints to the terminal. Our `CONSOLE_OUTPUT` summary only covers the **return value** of a call when it's text, a number or a boolean (we count its lines and characters).
* **Compiler error codes:** BlueJ gives us the error message, file and line number, but not a separate error code. So the error frequency is grouped by message text instead.
* **Project creation and deletion:** BlueJ tells extensions when a project/package is opened or closed, not when one is created or deleted on disk. So we record `PROJECT_OPENED` / `PROJECT_CLOSED`. Creation, modification and deletion are tracked at the **class** level.

## Things we could improve

* **No manual export button yet:** files are only written when BlueJ closes normally. The method for it (`exportAll()`) already exists, so a menu item could just call it.
* **If BlueJ crashes,** that session's data is lost because nothing is saved until shutdown.
* **Student ID is a placeholder** (`STUDENT_ID_PLACEHOLDER`). There's no settings screen to enter a real one yet.
* **The idle threshold is fixed at 60 seconds.** `ReportAggregator` can take a different value, but the extension always uses the default.
* **Leftover debug log:** `CompilationListener` still writes a plain-text `compilation.log` under `<home>/Library/Logs/COMP3607Telemetry/` from our first version. It isn't needed anymore, since everything is in the JSON, and on Windows it creates a `Library` folder in your home folder.
* **BlueJ jar paths in `pom.xml` default to the Mac locations.** Windows users have to pass them with `-D` (see [[Installation and Setup]]).
* **Editor discovery runs once a second,** so the very first keystroke in a freshly opened editor might be missed.
