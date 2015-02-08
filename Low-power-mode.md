At the time of this writing, here is the behavior of the (not yet released to the public) low-power mode.

**Please keep this page up-to-date if the behavior or some time constants are modified.**

## Location

The low-power mode only affects the Google Play Services provider. The legacy GPS and network providers have not been modified.

The low-power mode works by getting the position from the network provider. If it doesn't get a position after 6 seconds, it tries to acquire a GPS fix with a precision no wider than 20m, then switches back to low-power mode. After that, if at any time the network provider fails to provide a location for 25 consecutive seconds, the GPS fix will be activated again and a new cycle starts.

Approximate location for this code: https://github.com/cgeo/cgeo/blob/master/main/src/cgeo/geocaching/playservices/LocationProvider.java#L105

The activities affected by the low-power mode settings are:
- the main screen;
- the cache lists.

Note that in the cache details activity, only the details tab gets high-power location, other tabs don't request any location at all.

## Heading

The source of the heading information is determined as-is:

1. If low-power mode is active, the geomagnetic-only rotation sensor (`TYPE_GEOMAGNETIC_ROTATION_VECTOR`) will be requested.
2. If low-power mode is not active, the orientation sensor (`TYPE_ORIENTATION`) will be requested.
3. If the requested sensor in 1. or 2. does not exist, the rotation sensor (`TYPE_ROTATION_VECTOR`) will be requested.
4. If at this time a sensor was found, it will be used when speed is under 5km/h, and the location-derived heading will be used when speed is above 5km/h.
5. If no sensor could be found, the heading will be derived from the location information regardless of the speed.