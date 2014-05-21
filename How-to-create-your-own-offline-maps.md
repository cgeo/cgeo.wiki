c:geo supports mapsforge maps of version 0.3.0.

Some offline maps are downloadable on the [mapsforge](http://download.mapsforge.org/maps/) website. If you would like to have different maps here is a how-to. The how-to is written for systems with Java already installed.

The basic idea is to download an OSM map and to convert it with [Osmosis](http://wiki.openstreetmap.org/wiki/Osmosis) and the [mapsforge](http://code.google.com/p/mapsforge/) plugin to a mapsforge map.

For examples we'll use the country of Guinea, because [you'll definitely want to go caching there](http://www.geocaching.com/seek/nearest.aspx?country_id=255&as=1&ex=0&cFilter=9a79e6ce-3344-409c-bbe9-496530baf758&children=n)!

Here is how it is done in detail. It looks complicated, but if you follow this guide step by step it should be no problem at all. And if you have done it once, you will never want to do anything else :-)

## Installation of tools in Windows

Tested with Windows XP SP3, Java 7, Osmosis 0.40.1, mapsforge map writer 0.3.0

* Download [the latest version of Osmosis](http://bretth.dev.openstreetmap.org/osmosis-build/osmosis-latest.zip)
* Unpack it anywhere you like. In the newly created folder there is a folder named _bin_ where you will find the Osmosis executable _osmosis.bat_
* Create this folder structure: C:\Documents and Settings\\(your Username)\Application Data\Openstreetmap\Osmosis\Plugins\ ("Application Data" can be named otherwise, in German Windows it is called "Anwendungsdaten" for example)
* Download the [mapsforge-map-writer jar](http://code.google.com/p/mapsforge/downloads/list) and put it in the Plugins folder you just created

## Installation of tools in Linux

Tested with Ubuntu 12, OpenJDK 1.6, perl v5.14.2, Osmosis 0.40.1, mapsforge map writer 0.3.0

* Download [Osmosis 0.40.1](http://bretth.dev.openstreetmap.org/osmosis-build/osmosis-0.40.1.tgz) (it does not work with the latest version of Osmosis on Ubuntu 13.04)
* Unpack it anywhere you like. In the newly created folder there is a folder named _bin_ where you will find the Osmosis executable
* Create this folder: _~/.openstreetmap/osmosis/plugins/_
* Download the [mapsforge-map-writer jar](http://code.google.com/p/mapsforge/downloads/list) and put it in the plugins folder you just created

## Download osm map

Download a map file (.osm.bz2) from [cloudmade](http://downloads.cloudmade.com/africa/western_africa/guinea#downloads_breadcrumbs) and unpack it. Windows: 7-zip is able to unpack .bz2 files. Linux: use bunzip2 to unpack.

Check [this list](http://wiki.openstreetmap.org/wiki/Planet.osm#Downloading) for other download sites.

## Determine the bounding box

For some reason the mapsforge plugin _always_ needs a bounding box. It cannot determine it itself, even if you want the whole OSM map converted.

The bounding box defines the rectangle to cut out of the OSM map. It is specified within the conversion command. You'll need the values in this order, comma separated and without any spaces: minimum latitude, minumum longitude, maximum latitude, maximum longitude. Or, easier to remember: max. south, west, north, east.

For example, the bounding box for guinea in whole is: _7.193553,-15.076250,12.676221,-7.641071_

You can also cut out any city or area you like.

There are several ways to get the values. Here are three of them:

### Via .poly file

You need a running version of Perl.

* Download [poly2bb.pl](https://trac.openstreetmap.org/browser/applications/utils/osm-extract/polygons/poly2bb.pl?format=txt)
* Change the last command (_printf_) of poly2bb.pl to _printf "%f,%f,%f,%f", $miny, $minx, $maxy, $maxx;_
* Download the .poly file from [cloudmade](http://downloads.cloudmade.com/)
* Run this: poly2bb.pl guinea.poly

### Via OpenStreetMaps

This is the best visual way to determine the bounding box.

* Go to openstreetmaps.org
* Navigate to where your bounding box is on the map
* Hit "Export"
* Click on the link under the four values for lat- and longitude, it says "choose manually" or the like.
* Draw a rectangle for _your_ bounding box
* Download the map in XML format
* leave this page open, as you need the displayed values later 

### Via Google Maps

Right click on the map and choose "What's here?". The latitude and longitude of the point you clicked on is displayed in the search box. Note the four needed values (max. south, west, north, east).

You don't have to be too perfect with this. Just get the rough coordinates.

## Convert it!

* Unpack the .osm file
* Open a terminal window. In Windows press Windows-R, type "cmd", hit enter
* Convert with: path\to\osmosis-0.40.1\bin\osmosis --read-xml file=guinea.osm --mapfile-writer file=guinea.map bbox=7.193553,-15.076250,12.676221,-7.641071

## Use the map with c:geo

Now copy the .map file to your Android device into one of these directories:

* /sdcard/.cgeo/
* /sdcard/Locus/mapsVector/ - this way you can share it with Locus
* /sdcard/mfmaps/

Open c:geo, go to the Settings, scroll down to the maps section, hit the button with the three dots and select your map. Voilà!

## Troubleshooting

* OutOfMemory: tell Osmosis to use more heap memory by running <code>set JAVACMD_OPTIONS="-Xmx2G"</code> on Windows or <code>export JAVACMD_OPTIONS="-Xmx2G"</code> on Linux before starting up the process
* OutOfMemory again: you can tell the mapsforge plugin to use the hard disk instead of the RAM by adding <code>type=hd</code> after the _bbox_ parameter in the conversion command used above. Drawback: this will slow down things.

## Further Reading

* Osmosis Wiki: http://wiki.openstreetmap.org/wiki/Osmosis
* mapsforge: http://code.google.com/p/mapsforge/