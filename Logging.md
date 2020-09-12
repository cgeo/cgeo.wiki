# How to write logs as a developer
`c:geo`, as many apps, does not maintain its own log files but uses Androids build-in logging facilities instead via class `android.util.Log`. Logs can then be read using `logcat`. The Android logging system is explained e.g. here: https://developer.android.com/studio/debug/am-logcat 

However, c:geo developers should **not **call methods of the Android Log class directly but use methods of c:geo's own Logging class instead: 

`cgeo.geocaching.utils.Log`

The `Log` class provides static methods `Log.e`, `Log.w`, `Log.i`, `Log.d` and `Log.v` to log messages for the different supported android log levels `ERROR`, `WARN`, `INFO`, `DEBUG` and `VERBOSE`. The following functionality is added by `cgeo.geocaching.utils.Log`:
* the TAG `cgeo` is added to all log messages
* Thread name is added to all log messages
* Depending on logging configuration (see next section) caller stack information is added to log messages
* Depending on logging configuration, only certain severity levels of logging are forwarded to logcat
* Depending on logging configuration, exceptions may be thrown (ending c:geo) when an error message is logged

# How to configure logging

Logging can be configured in two ways:
* via GUI: in `Settings -> System -> Activate debug log` the Debug Logging Mode can be enabled or disabled
* via file configuration

To configure logging via file, you have to place a text file named `log-properties.txt` into you local `cgeo/logfiles` directory. This file is read on c:geo startup ONLY as a Java Properties file. It lets you configure the following log options:



# How to use logging in end user support

