Sometimes we may need an icon that is not available from the Android sources. This page describes how to create such an icon.

## Find some icons
Don't try to create something from scratch. There is enough out there, which has suitable licenses. Even just googling "map layer icon" will return matching images.

The [google material web page](https://material.io/tools/icons/) presents many icons licensed by "Apache license version 2.0".

Make sure the selected icon can be used (CC license, freeware or the like) and has transparency.

## Convert to action bar icon
We are still using old menu icons in our action bar. Those menu icons use different opacity (60%) than the Holo dark and Holo light action bar icons. Therefore open the [Android Asset Studio](http://romannurik.github.io/AndroidAssetStudio/icons-actionbar.html), load the icon image selected above and use these settings:
* Trim: Active
* Padding: Active
* Color: Custom. Select white and move the slider to 60%.

Unfortunately you will only see empty boxes in the preview with these settings, but they are correct. Download the generated ZIP file and copy the complete content into our project.

## Copyright notice
After adding and using the icon, don't forget to append the correct copyright notice in the `strings_not_translatable.xml` file.

# Alternative

Since the above way does not seem to work any more (it seems the Android Asset Studio has changed), an alternative way is needed. The following solution has been found using GIMP (v2.10.20 for Windows):

* Assumption is that you use a logo painted in pure black or pure white color, ideally a SVG file or a png file
* Open Image. If it is a SVG and icon is meant for image button or similar: scale to e.g. 240x240px
* Duplicate Layer (Menü `Layer -> Duplicate Layer` / german: Menü `Ebene -> Duplizieren`)
* Invert colors for the new layer (Menü `Colors -> Invert` / german: Menü `Farben -> Invertieren`). You now have a "black" and a "white" layer with same icon in it.
* Put the black layer to the background. (in layer view in down-right corner, grab black layer with left mouse button and move to bottom). Now the "white" layer should be visible and completely hide the "black" layer
* Ensure that black layer is still selected
* Choose `Filters -> Distort -> Value Propagation` (german: `Filter -> Verzerren -> Werte verteilen`), select `Mode = More Opaque` (german: `Modus = Deckender`), leave all other values and click `Ok` -> this should lead to a very small black "line" surrounding the white icon parts. 
* Repeat the last step by pressing `Strg + F` a few times until the line is "thick" enough (for a 240x240px, this should be about 6 times)
* Make the thing less sharp. Choose `Filters -> Blur -> Gaussian Blur` (german: `Filter -> Weichzeichnen -> Gaußscher Weichzeichner`)
* Merge the layers: right-click on one of the layers in bottom-right corner and choose `Merge visible layers` (german: `Ebenen zusammenführen`)
* Right over the layers in bottom-right corner, set `Opacity` (german: `Deckkraft`) to 60% 
* Scale down to target resolution. For icon buttons this would be 48x48px (`Image -> Scale Image`)
* Gimp work is done! Maybe save to Gimp file format for later reuse, but this is optional.
* Export to PNG and store in folder `drawables/hdpi`. You can now reference it from code with `R.drawable.<iconfile-name>`
