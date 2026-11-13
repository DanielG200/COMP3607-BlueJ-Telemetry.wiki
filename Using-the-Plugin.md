# Using the Plugin

Once the jar is installed (see [[Installation and Setup]]), you don't have to do anything. The plugin starts by itself when BlueJ opens and just runs in the background while you code.

## What it records

Here's what happens during a normal session:

1. **BlueJ opens:** a new session starts.
2. **You open a project:** we record that it was opened. Any classes already in the project are treated as the starting point, so they don't count as "created".
3. **You make a new class:** we record it as created.
4. **You type:** every edit is recorded with how many characters were added or deleted and how long it's been since your last edit in that class. This is how we work out typing speed and idle time.
5. **You change an existing class:** it gets recorded as modified.
6. **You compile:** we record every error (message, file and line) and whether the compile worked or failed. After a successful compile we also check if any methods were added or removed.
7. **You run something** (like `main`, a method, or creating an object): we record the run, and also record an exception if it crashed.
8. **You rename or delete a class:** that gets recorded too.
9. **You close BlueJ:** the session ends and the JSON and PDF files are saved.

The plugin never saves your actual code, just counts, names and times.

## Where the files go

Both files go into a `COMP3607Telemetry` folder in your home folder. On Windows that's:

`C:\Users\<your name>\COMP3607Telemetry\`

Every session gets its own pair of files, named with the date and time, like `session-2026-11-11T14-05-50.123456Z.json` and a matching `.pdf`. (We had to swap the `:` in the time for `-` because Windows doesn't allow colons in file names.)

## Example sessions

These are the three kinds of sessions we show in our demo video:

* **Fully correct:** write a class, it compiles first try and runs fine. The report shows a 100% compile success rate, no errors in the chart and no runtime exceptions.
* **Partially correct:** make a couple of mistakes (like forgetting a `;`), fix them, then it compiles and runs. The success rate drops below 100% and the error chart shows which errors you made.
* **Completely incorrect:** the code never compiles, or it compiles but crashes every time you run it. The report shows a 0% success rate and lots of errors, or an exception for every run.

## Heads up

The files only save when BlueJ closes normally. If it crashes or you force-close it, that session won't be saved.