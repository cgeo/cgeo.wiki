Sometimes we may need an icon that is not available from the Android sources. This page describes how to create such an icon.

# Find some icons
Don't try to create something from scratch. There is enough out there, which has suitable licenses. Even just googling "map layer icon" will return matching images.

IMPORTANT: 
* you have to make sure the selected icon can be used (CC license, freeware or the like) and has transparency.
* After adding and using the icon, you have to append the correct copyright notice in the `strings_not_translatable.xml` file.

The following icon sources can be recommended and are already added to the `strings_not_translatable.xml` file:
* [google material web page](https://material.io/tools/icons/) (licensed by "Apache license version 2.0").
* [Materialdesignicons](https://materialdesignicons.com/) (licensed by "Apache license version 2.0").


**Important:** Currently, SVG are meanwhile used for most of the icons for buttons and action bar in c:geo (see [#9088](https://github.com/cgeo/cgeo/issues/9088)). You should **not** add new PNG icons anymore.


# Use of SVG
If you use a svg for the icon, you don't need to create it in different resolutions. The svg (Scalable Vector Graphic) will be suitable for all resolutions.

* To use the SVG, create the android-xml-file out of the svg via android-studio import drawable

![grafik](https://user-images.githubusercontent.com/70113341/123159283-21e34b80-d46d-11eb-8fc1-0e3c6bfe7118.png)

* **Add a comment at top of the xml which indicates, from where the original file was taken** (e.g. `<!-- taken from add_photo_alternate / material.io -->`).

* Put in the `vector`-section of the xml the `android:tint`-attribute with value `?android:textColorPrimary` to have it visualized in the correct color for action bar and buttons.

![grafik](https://user-images.githubusercontent.com/70113341/123159916-e1380200-d46d-11eb-80b0-473154d8ba10.png)

* Last but not least add the original svg to `project/rawimages/svg`.

# Use of PNG
## Convert to action bar icon 
We are still using old menu icons in our action bar. Those menu icons use different opacity (60%) than the Holo dark and Holo light action bar icons.

**Important:** Currently, icons are mainly stored as PNG in c:geo. There is a pending discussion whether to switch icons to SVG-style icons, see e.g. [#9088](https://github.com/cgeo/cgeo/issues/9088)

### Convert image to PNG action bar icon using GIMP

The following solution has been tested using GIMP (v2.10.20 for Windows):

Assumption is that you use a logo painted in pure black or pure white color, ideally a SVG file or a png file

* Open Image. If it is a SVG and icon is meant for image button or similar: scale to something larger (e.g. 240x240px), do not yet use a too low scaling
* Prepare image: c:geo icons usually have a "transparent margin" of about minimum-10% around them. If you source image does not have that:
  * `Image -> Crop to content` -> this will reduce the image size to the actual content.
  * Open `Image -> Canvas Size`
     * Take the higher value of Width and Height and add about 35-40% (this will result in about at least 10% free space on each side of the icon). Example: if the original image is of size `204x198px`, then put it to about `280x280px`
     * Click `Center` to adjust `x/y` values (icon will then be centered inside new canvas)
     * For option `Resize layers`, choose `All layers` (this will resize the layers as well. If you forget this, you can do it afterwards with `Layers -> Layer to image size` as well)
* Duplicate Layer (Menü `Layer -> Duplicate Layer` / german: Menü `Ebene -> Duplizieren`)
* Invert colors for the new layer (Menü `Colors -> Invert` / german: Menü `Farben -> Invertieren`). You now have a "black" and a "white" layer with same icon in it.
* Put the black layer to the background. (in layer view in down-right corner, grab black layer with left mouse button and move to bottom). Now the "white" layer should be visible and completely hide the "black" layer
* Ensure that black layer is still selected
* Choose `Filters -> Distort -> Value Propagation` (german: `Filter -> Verzerren -> Werte verteilen`), select `Mode = More Opaque` (german: `Modus = Deckender`), leave all other values and click `Ok` -> this should lead to a very small black "line" surrounding the white icon parts. 
* Repeat the last step by pressing `Strg + F` a few times until the line is "thick" enough (for a 240x240px, this should be about 6 times)
* Make the thing less sharp. Choose `Filters -> Blur -> Gaussian Blur` (german: `Filter -> Weichzeichnen -> Gaußscher Weichzeichner`)
* Merge the layers: right-click on one of the layers in bottom-right corner and choose `Merge visible layers` (german: `Ebenen zusammenführen`)
* Right over the layers in bottom-right corner, set `Opacity` (german: `Deckkraft`) to 60% 
* Optional: this would be a good point to SAVE the image for later usage/rework in GIMP format somewhere. 
* Create target resolution PNGs out of the GIMP picture:
  * To allow Android to optimize image for different screen resolution, the same PNG should be stored in different px-sizes in different subfolders of `res/drawable-x` (where `x` is `hdpi`, `xx-hdpi` and others), but always with the same file name
  * For icons you should create a name like `ic_menu_(something).png` (e.g. `ic_menu_copy.png`), create a 48x48px PNG version in `res/drawable-hdpi` and a 96x96px-version in `res/drawable-xxhdpi`
  * To create ONE target resolution PNG:
    * Scale down to target resolution (`Image -> Scale Image`)
    * Export to PNG and store in target `drawables`-folder. (You can now reference it from code with `R.drawable.<iconfile-name>`)
    * To store another target resolution, **revert** now the last scale image action (Strg+Z) and rescale to next resolution

### Convert to action bar icon using Android Asset Studio

Remark as of September 2020: this way does not seem to work any more since Android Asset Studio has changed its functions.

Open the [Android Asset Studio](http://romannurik.github.io/AndroidAssetStudio/icons-actionbar.html), load the icon image selected above and use these settings:
* Trim: Active
* Padding: Active
* Color: Custom. Select white and move the slider to 60%.

Unfortunately you will only see empty boxes in the preview with these settings, but they are correct. Download the generated ZIP file and copy the complete content into our project.

