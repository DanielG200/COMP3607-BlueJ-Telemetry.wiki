# Known Limitations

There are a few things our plugin can't do yet. Most of them are because the BlueJ extensions API just doesn't give us that information, and a couple are things we didn't have time to finish.

## Stuff BlueJ doesn't give us

* **Which exception happened:** when a run crashes, BlueJ only tells us that it ended with an exception, not which one (like `NullPointerException`) or the message. So we just record a general `RUNTIME_EXCEPTION`.
* **What gets printed to the terminal:** extensions can't read the terminal output. The best we could do was count the lines and characters of whatever a method *returns* (if it's text, a number or a boolean) and save that as `CONSOLE_OUTPUT`.
* **Error codes:** for compile errors we only get the message, file and line number, with no separate error code. That's why the error chart in the PDF groups errors by their message instead.
* **Creating or deleting projects:** BlueJ only tells us when a project is opened or closed, so that's what we record. Creating, editing and deleting is tracked for **classes** instead.

## Stuff we'd fix with more time

* **No export button.** The JSON and PDF only get saved when BlueJ closes properly. We already have an `exportAll()` method, so adding a menu item for it wouldn't be hard.
* **If BlueJ crashes, that session is lost,** since nothing is saved until shutdown.
* **The student ID is just a placeholder** (`STUDENT_ID_PLACEHOLDER`). We didn't get to make a settings screen to enter a real one.
* **Idle time is always 60 seconds.** The code can take a different number, but there's no way to change it from BlueJ yet.
* **An old log file is still there.** `CompilationListener` still writes a `compilation.log` from our first version. We don't need it anymore since everything is in the JSON, and on Windows it makes a random `Library` folder in your home folder, so it should really be removed.
* **The BlueJ paths in `pom.xml` are set for Mac.** That caught us out at first. On Windows you have to pass your own paths when you build (see [[Installation and Setup]]).
* **The plugin checks for newly opened editors once a second,** so the very first keystroke in a new editor can sometimes be missed.