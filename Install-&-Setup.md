# Install and Setup

## Software needed:
* **Java 21** (JDK)
* **Maven**
* **BlueJ 5** installed (we used BlueJ 5.4.1). The build needs `bluej.jar` and the JavaFX jars from BlueJ's install folder.
* Git, or GitHub Desktop

## 1. To clone repository:

```
git clone https://github.com/DanielG200/COMP3607-BlueJ-Telemetry.git
cd COMP3607-BlueJ-Telemetry
```

Or in GitHub Desktop: **File → Clone repository** and pick the repo.

## 2. Point Maven to jars

The plugin compiles against BlueJ's jars, so Maven needs to know where they are. In `pom.xml` these are set as properties:

* `bluej.jar.path`
* `javafx.base.jar.path`
* `javafx.graphics.jar.path

On Windows, don't edit the pom. Pass your own paths on the CMD instead. Look in your BlueJ install folder for `bluej.jar`, `javafx-base...jar` and `javafx-graphics...jar`, then run:

```
mvn package -Dbluej.jar.path="C:\path\to\bluej.jar" -Djavafx.base.jar.path="C:\path\to\javafx-base.jar" -Djavafx.graphics.jar.path="C:\path\to\javafx-graphics.jar"
```

We did it this way so that nobody's local paths get committed and breaks the build for everyone else.

## 3. Build

```
mvn package
```


This compiles everything, runs all the tests and creates the plugin jar:

```
target/comp3607-bluej-telemetry-1.0-SNAPSHOT.jar
```

The jar's manifest has `Main-Class: tt.edu.uwi.comp3607.TelemetryExtension`, which is how BlueJ finds our extension.

## 4. Install it in BlueJ

After building, copy the jar from the `target` folder into BlueJ's extensions folder. We used the per-user folder on Windows because it doesn't need admin rights:

`C:\Users\<your name>\bluej\extensions2`

If the `extensions2` folder isn't there, just make it. (On Mac it's `~/Library/Preferences/org.bluej/extensions2` instead. The full list for every OS is on the [BlueJ extensions page](https://bluej.org/extensions/extensions2.html).)

## 5. Check it worked

Restart BlueJ and go to **Help → Installed Extensions**. You should see **COMP3607 Telemetry 1.0** in the list. If it's not there, the jar is probably in the wrong folder.

## Running the tests

Run `mvn test` to run all the JUnit tests. It also makes a coverage report you can open at `target/site/jacoco/index.html`. If you run `mvn verify` instead, the build fails if line coverage goes under 75%, which was the minimum the project asked for.