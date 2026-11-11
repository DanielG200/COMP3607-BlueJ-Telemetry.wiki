# Installation and Setup

## What you need

* **Java 21** (JDK)
* **Maven**
* **BlueJ 5** installed (we used BlueJ 5.4.1). The build needs `bluej.jar` and the JavaFX jars from BlueJ's install folder.
* Git, or GitHub Desktop

## 1. Get the code

```
git clone https://github.com/DanielG200/COMP3607-BlueJ-Telemetry.git
cd COMP3607-BlueJ-Telemetry
```

Or in GitHub Desktop: **File → Clone repository** and pick the repo.

## 2. Point Maven at your BlueJ jars

The plugin compiles against BlueJ's own jars, so Maven needs to know where they are. In `pom.xml` these are set as properties:

* `bluej.jar.path`
* `javafx.base.jar.path`
* `javafx.graphics.jar.path`

The default values in `pom.xml` are the **Mac** locations (`/Applications/BlueJ.app/Contents/Java/...`).

**On Windows (or if your BlueJ is somewhere else)**, don't edit the pom. Pass your own paths on the command line instead. Look in your BlueJ install folder for `bluej.jar`, `javafx-base...jar` and `javafx-graphics...jar`, then run:

```
mvn package -Dbluej.jar.path="C:\path\to\bluej.jar" -Djavafx.base.jar.path="C:\path\to\javafx-base.jar" -Djavafx.graphics.jar.path="C:\path\to\javafx-graphics.jar"
```

We did it this way so that nobody's local paths get committed and breaks the build for everyone else.

## 3. Build

```
mvn package
```

(Add the `-D...` options from step 2 if you need them.)

This compiles everything, runs all the tests and creates the plugin jar:

```
target/comp3607-bluej-telemetry-1.0-SNAPSHOT.jar
```

The jar's manifest has `Main-Class: tt.edu.uwi.comp3607.TelemetryExtension`, which is how BlueJ finds our extension.

## 4. Install it in BlueJ

Copy the jar into one of BlueJ's extension folders. These are the locations from the [BlueJ extensions page](https://bluej.org/extensions/extensions2.html):

**Just for you (per user):**

| OS | Folder |
|---|---|
| Windows | `<USER_HOME>\bluej\extensions2` |
| Mac | `<USER_HOME>/Library/Preferences/org.bluej/extensions2` |
| Linux | `<USER_HOME>/.bluej/extensions2` |

**For everyone on the computer:**

| OS | Folder |
|---|---|
| Windows | `<BLUEJ_HOME>\lib\extensions2` |
| Mac | `<BLUEJ_HOME>/BlueJ.app/Contents/Resources/Java/extensions2` |
| Linux | `<BLUEJ_HOME>/lib/extensions2` |

Create the `extensions2` folder if it isn't there.

## 5. Check it loaded

Restart BlueJ. Go to **Help → Installed Extensions** and you should see **COMP3607 Telemetry, version 1.0**. You can also open BlueJ's debug log/terminal, where we print `COMP3607 Telemetry Extension Loaded` on startup.

## Other useful commands

| Command | What it does |
|---|---|
| `mvn test` | Runs all the JUnit tests and makes the coverage report |
| `mvn verify` | Same as package, plus fails the build if line coverage drops below 75% |

After `mvn test`, open `target/site/jacoco/index.html` in a browser to see the coverage report. The `target/` folder is in `.gitignore`, so build output never gets committed.