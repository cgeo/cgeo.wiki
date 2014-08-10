## 2 executors, 1 emulator

Jenkins is configured with 2 executors. This allows to run multiple jobs in parallel (which is necessary for having nested jobs, where one master job invokes different child jobs). As there is only 1 Android emulator, we cannot run multiple Android tests in parallel. Therefore each job accessing the emulator must have these settings active:
* Throttle concurrent builds
* Multi-Project Throttle Category: Android Emulator

## Don't restart Jenkins

Jenkins can generally be restarted from the web page. This should not be done, as the installation is somewhat special. Restarts should therefore always be done by mucek4 from the terminal.