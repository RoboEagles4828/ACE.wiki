# How To GradleRIO:
Note: Make sure your terminal/command prompt is in the same directory as the gradlew/gradlew.bat files...

## 1. To run gradle, type:
```
gradlew               (Windows)
./gradlew             (Mac/Linux/UNIX)
```

Not working? Try `gradlew.bat` for Windows.

## 2. To setup your workspace, do the following:
### For IntelliJ IDEA:
```
gradlew     idea    (Windows)
./gradlew   idea    (Mac/Linux/UNIX)
```
Open the .ipr file in IntelliJ, or double click to open it. After it opens there should be a popup about an unimported gradle project in the bottom right. Click import and ok, and it should be set up.

### For Eclipse:
```
gradlew     eclipse (Windows)
./gradlew   eclipse (Mac/Linux/UNIX)
```
Import the directory as a Gradle project.

## 3. To deploy code to the RoboRIO, do the following:
1. Check all settings in build.gradle are accurate
2. Make sure you are connected to the same network as the RIO
3. Run the following command
```
gradlew     deploy  (Windows)
./gradlew   deploy  (Mac/Linux/UNIX)
```

## 4. To restart robot code:
Restarting Robot Code is to restart the user program on the RoboRIO without turning off the RoboRIO itself. This is handy for deploys.
    To do so, run:
```
gradlew     restart  (Windows)
./gradlew   restart  (Mac/Linux/UNIX)
```

## 5. To reboot the RoboRIO:
Rebooting means to completely restart the RoboRIO, not just the code on it.
To do so, run:
```
gradlew     reboot  (Windows)
./gradlew   reboot  (Mac/Linux/UNIX)
```

## 6. To clean the code on the RoboRIO:
To clean the code on the RIO means to remove the java file already presenton the RIO. This is useful for debugging. To do so, run:
```
gradlew     cleanRIO  (Windows)
./gradlew   cleanRIO  (Mac/Linux/UNIX)
```
