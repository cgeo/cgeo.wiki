At the time of this writing, here is the behavior of the (not yet released to the public) low-power mode.
**Please keep this page up-to-date at all time.**

## Location

The low-power mode only affects the Google Play Services provider. The legacy GPS and network providers have not been modified.

The low-power mode works by getting the position from the network provider. If it doesn't get a position after a few seconds, it tries to acquire a GPS fix with a precision no greater than 20m, then switches back to low-power mode. After that, if at any time the network provider fails to provide a location for 60 consecutive seconds, the GPS fix will be activated again and a new cycle starts.

The activities affected by the low-power mode settings are:
- the main screen;
- the cache lists.

Note that in the cache details activity, only the details tab gets high-power location, other tabs don't request any location at all.

## Orientation

When low-power mode is turned on and if the phone supports it, the rotation sensor will try to use the geomagnetic information only without compensating brutal moves with the gyroscope.