This pages is intended as a temporary page to keep status of progress on UnifiedMap on a more aggregated level.
Details (separate issues) can be found in our [project for UnifiedMap](https://github.com/cgeo/cgeo/projects/25).

## Intention

Currently we have two map implementations, one for Google Maps v2, and one supporting different flavors of offline and online Mapsforge Maps (bitmap and vector-based). The code base and architecture is very different, which makes maintaining the code difficult, cumbersome and error-prone. Functionality differs in little details, even in places, where it is not given by the map library, but by implementation details only.

`UnifiedMap`, started around spring of 2022, intends to _unify_ both map architectures into one, tries to reuse as much business code across both maps as possible, and making it as feature-parallel as possible. This includes map rotation for OSM maps as well as multiple marker selection for Google Maps, two of the more commonly missed features respectively.

One important technical change that comes with `UnifiedMap` is for OSM maps: c:geo's `NewMap` uses the most recent version of [Mapsforge](https://github.com/mapsforge/mapsforge), which is a bitmap-based mapping library - everything has to be transformed into a bitmap, no rotation support available, lots of cache handling to be considered, not making use of modern GPU chips in mobile devices etc. In contrast to this, `UnifiedMap` switches to [Mapsforge VTM](https://github.com/mapsforge/vtm), a vector-based library using OpenGL, supporting rotation and fractional zooming, leading to a more responsive and user-friendly appearance on today's devices.

## Overview

As of December 2023, there has been quite some progress, despite the rather large task (and rather small amount of available time). `UnifiedMap` is closing in on beta state...

Currently `UnifiedMap` supports following map types:
- Google Maps vector maps: basic map, satellite map, terrain map
- Mapsforge online bitmap maps: OSM.org, OSM.de, Cyclosm, OpenTopoMap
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


## New features in UnifiedMap

Besides lot of internal technical improvements, there are some cool new features as well:
- Map rotation for OpenStreetMap based maps (online and offline)
- Fractional scaling for OpenStreetMap based maps
- Cluster popup for Google Maps
- Hide map sources you don't need
- Elevation chart for routes and tracks (tap on route)
- Long tap context menu for routes and tracks


## I found a bug?

Well, `UnifiedMap` is closing in on beta state, but it still has a couple of smaller bugs, some features are missing yet, some may do not fully work as expected, and some may be truly buggy.

But you can help us in development, if you report your findings by creating a new issue here on GitHub. Ideally prefix the issue's name with "UnifiedMap:" so it's easier for us to recognize that you are referring to the new map implementation. We will then also attach the colorized label "Map: Unified" and put the issue into our [project for UnifiedMap](https://github.com/cgeo/cgeo/projects/25).

In that project you will also find all bugs already known, so probably take a look there first, if "your" error has been reported already, and add specific details to the existing issue, if applicable. Thanks.

---

## Architectural design decisions
Unified map is still in an early development state and can be considered as our playground when it comes to trying new components and code design patterns. It not only tries to unify mapsforge/VTM and GMap implementation but should also be seen as a challenge to say goodbye to our worst mistakes and to design it to be understandable, maintainable and easily extendable.

Ideas (which might get discarded again if they'll not work out):
- Using "fragments"
    - mapsforge/VTM and GMap are using different view classes to display the actual map, while other parts of the UI don't need to be recreated just because the map provider did change. To reflect this situation, we decided to wrap all map-provider-specific UI parts into a fragment. The activity layout contains the general UI elements as well as a fragment container which will hold either of the map providers.
- Decouple data and UI
    - In our old codebase, frontend and backend are tightly coupled together. This can make refactoring and maintaining hard. Therefore, UI code and business logic should be separated cleanly.
- Observer pattern?
    - Up to now, most of our code can be classified as Call-and-Response Pattern. Means we are explicitly triggering a UI update as soon as the data set changes. In some cases however, it makes sense to rather use data bindings and observe the data via `LiveData`. Doing it that way, the publisher doesn't need to know where the published data is actually used. WARNING: In practice, it turned out that not everything can be wrapped as `LiveData` in a useful way, so always decide which exact pattern makes sense in your specific case. 

These ideas can be summarized by the MVVM pattern:

> MVVM (Model-View-ViewModel) is an architectural pattern commonly used in software development, especially in graphical user interface (GUI) applications. It aims to separate the user interface (View) from the underlying data and business logic (Model) while providing a bridge between them through the ViewModel.
>
> Here's a brief explanation of the three components in MVVM:
>
> 1. Model: The Model represents the data and the business logic of the application. It encapsulates the data structures, entities, and operations related to the application's functionality. The Model is independent of the user interface and does not have direct knowledge of the View or the ViewModel.
>
> 2. View: The View is responsible for displaying the user interface to the user. It captures the visual elements, layout, and interactions that allow users to interact with the application. In MVVM, the View is kept as simple as possible and should have minimal logic, ideally focusing only on the presentation of data and forwarding user input to the ViewModel.
>
> 3. ViewModel: The ViewModel acts as a mediator between the View and the Model. It exposes data and commands that the View needs for display and user interaction, typically in the form of properties and methods. The ViewModel retrieves data from the Model, processes it, and prepares it for presentation in a format suitable for the View. It also handles user input, validates input data, and invokes appropriate operations on the Model.
>
> The key idea behind MVVM is the use of data binding, which establishes a connection between the View and the ViewModel. Changes in the ViewModel are automatically reflected in the View, and user interactions in the View are seamlessly propagated to the ViewModel for processing.
>
> MVVM promotes separation of concerns, testability, and reusability. It allows for independent development and testing of the UI and business logic components, making the codebase more maintainable and scalable.

---

## Details

(this includes features only, as an overview - bugs should be tracked via separate issues solely)

### basics
- [x] support Google Maps, Google Satellite & Google Terrain tile providers
- [x] support Mapsforge online bitmap tile providers (implemented those currently existing for `NewMap`)
- [x] support Mapsforge offline vector map files tile providers
- [x] support combined Mapsforge provider
- [x] support proper switching from map type to map type for Mapsforge maps
- [x] support proper switching between Google Map types and Mapsforge maps
- [x] Check Google Maps availability before adding GM sources
- [x] update map position to follow GPS ("follow me mode")
- [x] support language selection for Mapsforge maps
- [x] Mapsforge offline vector maps theme support
- [x] Google Maps theme support (for basic map)
- [x] VTM theme variants support (for offline maps, default theme)
- [x] support routing
- [x] support filtering
- [x] enable map quick settings bottom dialog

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
- [x] display waypoints
- [x] take item count into account for displaying waypoints
- [x] short tap on cache/waypoint opens popup
- [x] long tap on cache/waypoint adds to/removes from individual route
- [x] short/long tap on item cluster opens selection popup (even on GM)
- [x] long tap on free map space opens special context menu
- [x] reuse map markers on updates on items to be displayed
- [ ] display distance circles (if enabled)

### map rotation
- [x] enable manual map rotation for VTM
- [x] show button to reset heading to north in GM + VTM
- [x] respect "do not rotate" setting in VTM and GM
- [x] set rotation mode and adjust handlers
- [x] show bearing indicator in VTM + use as button to reset heading to north
- [ ] enable auto map rotation

### integration
- [x] Enable/disable unified map by using a preference key, which adds a quick launch button if enabled
- [x] mapOptions => `UnifiedMapType`
- [x] check lifecycle handling
- [x] check screen rotation handling
- [x] switchable integration into `CacheDetailActivity`
- [x] switchable integration into `CacheListActivity`
- [x] switchable integration into `SearchActivity`

### other
- [x] buttons for zoom level +/-
- [x] remember current zoom levels when switching between tile providers
- [x] remember current position on map when switching between tile providers
- [x] enable map downloader
- [x] enable "missing routing data" check
- [x] add map change listener to track position/zoom changes
- [ ] enable all menu entries
- [x] proximity notification
- [x] enable check and download of missing routing tiles
- [x] automatic map updates after filtering, on movements etc.

(and probably many more yet missing things... feel free to add to this list)

For more info on included or yet missing feature see our [project for UnifiedMap on GitHub](https://github.com/cgeo/cgeo/projects/25)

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
