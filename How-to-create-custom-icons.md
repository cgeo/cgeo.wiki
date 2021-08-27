Sometimes we may need an icon that is not available from the Android sources. This page describes how to create such an icon.

# Find some icons
Don't try to create something from scratch. There is enough out there, which has suitable licenses. Even just googling "map layer icon" will return matching images.

IMPORTANT: 
* you have to make sure the selected icon can be used (CC license, freeware or the like) and has transparency.
* After adding and using the icon, you have to append the correct copyright notice in the `strings_not_translatable.xml` file.

The following icon sources can be recommended and are already added to the `strings_not_translatable.xml` file:
* [google material web page](https://material.io/tools/icons/) (licensed by "Apache license version 2.0").
* [Materialdesignicons](https://materialdesignicons.com/) (licensed by "Apache license version 2.0").


**Important:** Currently, SVG are meanwhile used for most of the icons for buttons and action bar in c:geo. You should **not** add new PNG icons anymore.


# Use of SVG
If you use an SVG for the icon, you don't need to create it in different resolutions. The SVG (Scalable Vector Graphic) will be suitable for all resolutions.

* To use the SVG, create the android-xml-file out of the SVG via android-studio import drawable

![grafik](https://user-images.githubusercontent.com/70113341/123159283-21e34b80-d46d-11eb-8fc1-0e3c6bfe7118.png)

* **Add a comment at top of the XML which indicates, from where the original file was taken** (e.g. `<!-- taken from add_photo_alternate / material.io -->`).

* Put in the `vector`-section of the XML the `android:tint`-attribute with value `?android:textColorPrimary` to have it visualized in the correct color for action bar and buttons.

![grafik](https://user-images.githubusercontent.com/70113341/123159916-e1380200-d46d-11eb-80b0-473154d8ba10.png)

* Last but not least, add the original SVG to `project/rawimages/svg`.

