The Continuous Integration will start a built with every [[commit]].
The last results can be seen [here](https://ci.cgeo.org/job/cgeo%20Continuous%20integration/).
Result is a cgeo-debug.apk (without key for google maps).
Even a failed build may have an apk file.
The CI executes different "build stages", and depending on which stage fails there might be build results available from previous stage.

* Compile code
* Execute unit tests
* Run code style checks
* Build installable APK
* Install APK in emulator and run Android instrumented tests

# Jenkins configuration
## 2 executors, 1 emulator

Jenkins is configured with 2 executors. This allows to run multiple jobs in parallel (which is necessary for having nested jobs, where one master job invokes different child jobs). As there is only 1 Android emulator, we cannot run multiple Android tests in parallel. Therefore each job accessing the emulator must have these settings active:
* Throttle concurrent builds
* Multi-Project Throttle Category: Android Emulator

## Don't restart Jenkins

Jenkins can generally be restarted from the web page. This should not be done, as the installation is somewhat special. Restarts should therefore always be done by mucek4 from the terminal.