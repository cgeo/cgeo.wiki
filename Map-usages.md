## WIP (in preparation for UnifiedMap)

This page tries to document the different usages / calling scenarios for our map.

In contrast to today's implementation plan is to explicitly define the desired behavior by stating a separate `MAPSTATE_TYPE` for each scenario instead of "guessing" desired behavior by the fields being used. (It may have been different in the beginning, but nowadays a lot of guessing is involved.) (Values for `MAPSTATE_TYPE` will be added when implementation of map state for `UnifiedMap` starts.)

|scenario|MAPSTATE_TYPE|calling path|additional info|
|---|---|---|---|
|default map||start via bottom navigation|no additional data given|
|cache map||start from cache popup/detail page via navigate => map (set cache/waypoint as target)|geocode|
|address map||start from address search via map icon|coords|
|cache list map||start from cache list via map icon|set of geocodes|
|waypoint map||start from waypoint list via navigation icon (set waypoint as target)|geocode|

(to be continued)

Additional remarks:
- Additional fields may be filled with data for lifecycle handling of the map, but `MAPSTATE_TYPE` should remain unchanged in this case.
- Unsure whether flags like `followMyLocation`, `showCircles`, `liveEnabled` or `storeEnabled` must be part of map state or whether they can be retrieved from settings