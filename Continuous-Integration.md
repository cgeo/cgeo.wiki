The Continuous Integration will start a built for every Pull Request issued. Build is re-triggered whenever a change to such a PR is pushed.

The last results can be seen [here](https://ci.cgeo.org/job/cgeo%20Continuous%20integration/).
Among defining the status of the Pull Request, each such build also produces a debug APK for install: `cgeo-debug.apk` (without key for google maps).
Note that even a failed build may have an apk file.

The CI executes different "build stages", and depending on which stage fails there might be build results available from previous stage. The following "stages" are executed from a logical perspective (note that real CI might execute them in different order or different grouping. TODO: someone knowing our CI better might want to review the following):

* Compile code
* Execute unit tests (Non-instrumented unit tests)
* Run code style checks (Codacy)
* Build installable APK (`cgeo-debug.apk`)
* Install APK in emulator and run Android instrumented tests

# Jenkins configuration
## 2 executors, 1 emulator

Jenkins is configured with 2 executors. This allows to run multiple jobs in parallel (which is necessary for having nested jobs, where one master job invokes different child jobs). As there is only 1 Android emulator, we cannot run multiple Android tests in parallel. Therefore each job accessing the emulator must have these settings active:
* Throttle concurrent builds
* Multi-Project Throttle Category: Android Emulator

## Don't restart Jenkins

Jenkins can generally be restarted from the web page. This should not be done, as the installation is somewhat special. Restarts should therefore always be done by mucek4 from the terminal.