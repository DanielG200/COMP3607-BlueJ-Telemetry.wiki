# Using the Plugin

Once it's installed (see [[Installation and Setup]]), there's nothing extra to click. The plugin starts when BlueJ starts and just watches in the background.

## What happens during a session

1. **BlueJ opens:** a new telemetry session starts and a `SESSION_STARTED` event is recorded.
2. **You open a project:** `PROJECT_OPENED` is recorded. The classes already in the project are noted as the starting point, so they don't count as "created" in this session.
3. **You make a new class:** `CLASS_CREATED`.
4. **You type in the editor:** every change is recorded as a `DOCUMENT_EDIT` with how many characters were inserted/removed and how long it's been since the last edit in that class. The plugin checks for newly opened editors about once a second.
5. **You edit an existing class:** BlueJ marks it as not compiled, and we record `CLASS_MODIFIED`.
6. **You compile:** `COMPILE_STARTED`, then `COMPILE_ERROR` (with message, file and line) for each error, then `COMPILE_SUCCEEDED` or `COMPILE_FAILED`. After a successful compile we compare the class's methods with last time and record `METHOD_ADDED` / `METHOD_REMOVED`.
7. **You run something** (call `main`, call a method, or create an object from the class diagram): `PROGRAM_RUN`. If it ends with an exception we also record `RUNTIME_EXCEPTION`. If the call returns text or a number, a `CONSOLE_OUTPUT` summary (line and character count) is recorded.
8. **You rename or delete a class:** `CLASS_RENAMED` / `CLASS_REMOVED`.
9. **You close BlueJ:** `SESSION_ENDED` is recorded, the session is closed and both files are written.

## Where the output goes

Both files are saved in a folder called `COMP3607Telemetry` in your home folder:

| OS | Folder |
|---|---|
| Windows | `C:\Users\<you>\COMP3607Telemetry\` |
| Mac / Linux | `~/COMP3607Telemetry/` |

Each session gets its own pair of files, named after the time it was exported, for example:

```
session-2026-11-11T14-05-50.123456Z.json
session-2026-11-11T14-05-50.123456Z.pdf
```

(The `:` characters in the time are swapped for `-` because Windows doesn't allow `:` in file names.)

## Example scenarios

<img width="1600" height="900" alt="blueJ-w-plugin" src="https://github.com/user-attachments/assets/48571de5-8a81-4ef6-b928-ce7f3f01e420" />

<img width="1919" height="1080" alt="pdfreport-3607-project" src="https://github.com/user-attachments/assets/2dff8c48-c6e3-43dc-94cd-6e3726bc11ae" />

These are the three kinds of sessions we use in our demo video, and what you'd expect to see in the report for each.

| Scenario | What the student does | What the report shows |
|---|---|---|
| **Fully correct** | Writes a class, compiles first try, runs it with no problems | 100% compile success rate, no bars in the error chart, program runs but 0 runtime exceptions, class and methods on the timeline |
| **Partially correct** | Makes a couple of mistakes (eg. missing `;`), fixes them, then it compiles and runs | Some failed attempts, so the success rate is under 100%. The error chart lists the messages (eg. `';' expected`). Ends with a successful compile and a run |
| **Completely incorrect** | Code never compiles, or it compiles but always crashes when run | 0% success rate and lots of error bars, or runtime exceptions equal to the number of runs |

## Things to note:

* The plugin **never stores your source code**, only counts, names and times.
* If BlueJ crashes or is force-closed, the files won't be written, because export happens when BlueJ shuts down normally.
* See [[Known Limitations]] for what BlueJ doesn't let us see.
