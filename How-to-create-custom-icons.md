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

Since the above way does not seem to work any more (it seems the Android Asset Studio has changed), an alternative way is needed. The following solution has been found using GIMP (TODO: currently in german):

* Ebene duplizieren
* Duplizierte Ebene invertieren
* Die schwarze Ebene in den Hintergrund schieben
* (die schwarze Ebene ist immer noch ausgewählt)
* Filter Verzerren > Verteilen. Weniger Transparent auswählen und filter mit Standard Einstellungen bestätigen
* Filter paar mal wiederholen (Strg + F)
* Wenn der Rahmen die gewollte Breite hat, Filter > Gauß'sche Unschärfe
* Ebenen zusammenführen
* Deckkraft der Ebene auf 60% setzen
* Fertig! Jetzt natürlich noch als PNG exportieren...