This pages is intended as a temporary page to keep status of progress on UnifiedMap on a more aggregated level.
Details (separate issues) can be found in our [project for UnifiedMap](https://github.com/cgeo/cgeo/projects/25).

## Intention

Currently we have two map implementations, one for Google Maps v2, and one supporting different flavors of offline and online Mapsforge Maps (bitmap and vector-based). The code base and architecture is very different, which makes maintaining the code difficult, cumbersome and error-prone. Functionality differs in little details, even in places, where it is not given by the map library, but by implementation details only.

`UnifiedMap`, started around spring of 2022, intends to _unify_ both map architectures into one, tries to reuse as much business code across both maps as possible, and making it as feature-parallel as possible. This includes map rotation for OSM maps as well as multiple marker selection for Google Maps, two of the more commonly missed features respectively.

One important technical change that comes with `UnifiedMap` is for OSM maps: c:geo's `NewMap` uses the most recent version of [Mapsforge](https://github.com/mapsforge/mapsforge), which is a bitmap-based mapping library - everything has to be transformed into a bitmap, no rotation support available, lots of cache handling to be considered, not making use of modern GPU chips in mobile devices etc. In contrast to this, `UnifiedMap` switches to [Mapsforge VTM](https://github.com/mapsforge/vtm), a vector-based library using OpenGL, supporting rotation and fractional zooming, leading to a more responsive and user-friendly appearance on today's devices.

## Overview

As of January 2023, there has been quite some progress, despite the rather large task (and rather small amount of available time):

Currently `UnifiedMap` supports following map types:
- Google Maps vector maps: basic map, satellite map
- Mapsforge online bitmap maps: OSM.org, OSM.de, Cyclosm
- Mapsforge offline vector maps
- Mapsforge combined offline vector maps

(The underlying VTM library supports even more map types, but for now we will stick with the ones supported by `CGeoMap` / `NewMap` already until `UnifiedMap` is ready to go.)

Functions already supported:
- Display map / pan / zoom / rotate (for all map types)
- Switching between tile providers (even across GM/OSM)
- Language support (OSM offline)
- Theming support (OSM offline + GM basic map)
- Theme legend support (OSM offline themes)
- Display a single cache (from cache details page)
- Display a bunch of caches (from cache list page or searches)
- Short tap on cache opens cache popup, long cache adds/removes from individual route
- Short/long tap on cluster of caches opens a selection popup (even for Google Maps!)
- Display individual route and tracks, together with its quick settings menu
- Live mode loading of caches
- Navigation and distance view handling

Map installation works parallel to current `CGeoMap` / `NewMap`.
Source is located in `unifiedmap` folder and subfolders and is mostly independent source-wise from the two older map implementations.

## How to use and test `UnifiedMap`?

`UnifiedMap` is already available "under the hood" in our nightlies and even our release versions since a couple of months. To make is visible, you have to set one or two preference keys manually, though:

- If you just want to have a button on c:geo home screen, by which you can start `UnifiedMap`, but keep everything else "as is" for now:
  - go to settings - system - view settings
  - activate edit mode ("pencil icon" top-right)
  - tap the "plus" symbol
  - enter `showUnifiedMap` with preference type `boolean` and value `true` (you may need to scroll a bit within the dialog window)
- If you want to have an automatic integration (eg.: start `UnifiedMap` when displaying caches on the map, coming from a list or search result):
  - same as above, but use `useUnifiedMap` as preference name
- Both settings can be combined.

## I found a bug?

Well, `UnifiedMap` hasn't even reached alpha stage quality for now, at least in parts, so it is to be expected that many features are still missing, some do not work as expected, and some may be truly buggy.

But you can help us in development, if you report your findings by creating a new issue here on GitHub. Ideally prefix the issue's name with "UnifiedMap:" so it's easier for us to recognize that you are referring to the new map implementation. We will then also attach the colorized label "Map: Unified" and put the issue into our [project for UnifiedMap](https://github.com/cgeo/cgeo/projects/25).

In that project you will also find all bugs already known, so probably take a look there first, if "your" error has been reported already, and add specific details to the existing issue, if applicable. Thanks.

---

## Details

(this includes features only, as an overview - bugs should be tracked via separate issues solely)

### basics
- [x] support Google Maps & Google Satellite tile providers
- [x] support Mapsforge online bitmap tile providers (implement those currently existing for `NewMap`)
- [x] support Mapsforge offline vector map files tile providers
- [x] support combined Mapsforge provider
- [x] support proper switching from map type to map type for Mapsforge maps
- [x] Check Google Maps availability before adding GM sources
- [x] update map position to follow GPS ("follow me mode")
- [x] support language selection for Mapsforge maps
- [x] Mapsforge offline vector maps theme support
- [x] Google Maps theme support (for basic map)
- [ ] VTM theme variants support (for offline maps) _(in progress)_
- [x] support routing
- [ ] support filtering _(in progress)_
- [ ] enable map quick settings bottom dialog (requires filtering support)

### position layer
- [x] show heading marker and accuracy circle at current position, following current GPS position
- [x] show position history
- [x] show individual route
- [x] show routes & tracks
- [x] enable routes/tracks bottom dialog
- [x] show direction line
- [x] show distance infos, including supersized view
- [x] add navigation line

### geoitem layer
- [x] display geocaches
- [ ] display waypoints _(prepared, but does not get triggered yet)_
- [ ] take item count into account for displaying waypoints
- [x] short tap on cache/waypoint opens popup
- [x] long tap on cache/waypoint adds to/removes from individual route
- [x] short/long tap on item cluster opens selection popup (even on GM)
- [ ] long tap on free map space opens special context menu
- [ ] reuse map markers on updates on items to be displayed _(in progress)_
- [ ] display distance circles (if enabled)

### map rotation
- [x] enable map rotation for VTM
- [x] show button to reset heading to north in GM
- [x] respect "do not rotate" setting in VTM and GM
- [x] set rotation mode and adjust handlers
- [x] show bearing indicator in VTM + use as button to reset heading to north

### integration
- [x] Enable/disable unified map by using a preference key, which adds a quick launch button if enabled
- [x] mapOptions => `UnifiedMapType`
- [ ] check lifecycle handling
- [ ] check screen rotation handling
- [x] switchable integration into `CacheDetailActivity`
- [x] switchable integration into `CacheListActivity`

### other
- [x] buttons for zoom level +/-
- [x] remember current zoom levels when switching between tile providers
- [x] remember current position on map when switching between tile providers
- [x] enable map downloader
- [x] enable "missing routing data" check
- [x] add map change listener to track position/zoom changes
- [ ] enable all menu entries
- [ ] proximity notification
- [ ] enable check and download of missing routing tiles
- [ ] automatic map updates after filtering, on movements etc.

(and probably many more yet missing things... feel free to add to this list)

---

## Screenshots

(in different stages of development and in no particular order)

### Map rotation for OSM maps

Example for a rotated bitmap Mapsforge map from openstreetmap.org. If you rotate a map created from an offline map file, labels will adjust automatically (e. g. city names always being horizontally).

![image](https://user-images.githubusercontent.com/3754370/155898099-0553b2fc-d7fd-4148-9ac7-c0720c2ffa02.png)

### VTM offline maps theme variants

Supports selecting one of the built-in VTM theme variants:

|OSMARENDER|DEFAULT|NEWTRON|
|---|---|---|
|![image](https://user-images.githubusercontent.com/3754370/215326692-97e575d5-83a0-43d5-8ad5-bbf4c3930953.png)|![image](https://user-images.githubusercontent.com/3754370/215326716-09219752-8453-4ab1-87ae-7e857980c9b9.png)|![image](https://user-images.githubusercontent.com/3754370/215326730-d78d21a7-b458-4657-8f16-9c336d371f69.png)|

Although VTM uses a new DEFAULT theme, c:geo users are more accustomed to the OSMARENDER variant, so this is what c:geo will keep using as predefined theme variant.

Switching a variant is done using theme options.
