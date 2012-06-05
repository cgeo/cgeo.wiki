c:geo supports mapsforge maps of version 0.3.0.

Some offline OSM maps are downloadable on [mapsforge](http://ftp.mapsforge.org/maps/) website. If you would like to have different maps here is a how-to. The how-to is written for systems with Java already installed.

The basic idea is to download an OSM map and to convert it with [Osmosis](http://wiki.openstreetmap.org/wiki/Osmosis) and the [mapsforge](http://code.google.com/p/mapsforge/) plugin to a mapsforge map.

Here is how it is done in detail:

## Installation of tools on Windows

Tested with Windows XP SP3, Java 7, Osmosis 0.40.1, mapsforge map writer 0.3.0

... more to come ...

## Installation of tools on Linux

Tested with Ubuntu 12, OpenJDK 1.6, perl v5.14.2, Osmosis 0.40.1, mapsforge map writer 0.3.0

* Download [the latest version of Osmosis](http://bretth.dev.openstreetmap.org/osmosis-build/osmosis-latest.zip)
* Unpack it anywhere you like. In the newly created folder there is a folder named _bin_ where you will find the Osmosis executable.
* create this folder: _~/.openstreetmap/osmosis/plugins/_
* download the [mapsforge-map-writer jar](http://code.google.com/p/mapsforge/downloads/list) and put it in the plugins folder you just created

## download osm map

Download a map file (.osm...) from [cloudmade](http://downloads.cloudmade.com/) and unpack it.

Check [this list](http://wiki.openstreetmap.org/wiki/Planet.osm#Downloading) for other download sites.

## determine the bounding box

This is the annoying part. For some reason the mapsforge plugin _always_ needs a bounding box. It cannot determine it itself. 

The bounding box defines the rectangle to cut out of the OSM map. It is specified with the conversion command. You'll need the values of the box of the map you wish in this format without any spaces: minimum latitude, minumum longitude, maximum latitude, maximum longitude. Or more easier to remember: max. south, west, north, east.

For example, the bounding box for bangladesh in whole is: _20.741111,88.010567,26.634391,92.673661_

You can also cut out any city or area you like.

There are several ways to get the values. Here are two of them:

### via .poly file

You need a running version of pearl.

* download [poly2bb.pl](https://trac.openstreetmap.org/browser/applications/utils/osm-extract/polygons/poly2bb.pl?format=txt)
* change the last command (_printf_) of poly2bb.pl to _printf "%f,%f,%f,%f", $miny, $minx, $maxy, $maxx;_
* download the a .poly file from [cloudmade](http://downloads.cloudmade.com/).
* run this: poly2bb.pl bangladesh.poly

### via Google Maps

Right click on the map and choose "what's here?". The latitude and longitude of the point you clicked on is displayed in the search box. Note down the four needed values (max. south, west, north, east).

You don't have to be too perfect with this. Just get the rough coordinates.

## convert

* unpack the .osm file
* convert with: osmosis --read-xml file=bangladesh.osm --mapfile-writer file=bangladesh.map bbox="your bounding box"

## troubleshooting

* out of memory: you can tell the mapsforge plugin to use the hard disk instead of the RAM by adding _type=hd_ after the _bbox_ parameter in the conversion command used above.


## further reading

* Osmosis Wiki: http://wiki.openstreetmap.org/wiki/Osmosis
* mapsforge: http://code.google.com/p/mapsforge/