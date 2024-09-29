This describes how you may use the draft implementation of a Wherigo Player inside c:geo. Note that this player is under heavy development. Many things are still missing and its functionality may change rapidly w/o further announcement.

## Enable Wherigo Player
`
* Use c:geo based on a master branch version later than 28.9.2024
* Enable Player: Via c:geo Settings, go to `System` -> `View Settings`, enable Setting editing, add a setting `feature_wherigo` of type `boolean`, set this setting to `true`
* After enabling you may access the wherigo player as follows:
   * Quick Launch Button: Go to `Settings` -> `Appearance` -> `Quick Launch Buttons`. Drag & Drop the Entry `Wherigo` into the `Active Element` section. After this you can access the player by using the new quick launch button on your main screen.
   * Custom Menu Item: Go to `Settings` -> `Appearance` -> `Custom Menu Item`, choose `Wherigo` in the list of provided items. After this you can access the player by using the new rightmost navigation button `Wherigo`.
* Optional: you may add a second `boolean` setting `feature_wherigo_debug` to enable/disable wherigo debug mode    

## General appearance

When you access the Wherigo Activity it looks like this:
[[https://github.com/user-attachments/assets/e199a2a3-8220-4d96-87a5-c27809239800|alt=octoc

Buttons from left to right mean:
* Open a cartridge already on your device.
* Save current game status (only active if game is running)
* End game (only active when game is running)
* Manually download a cartridge given a cguid
* Map current cartridge, show all visible zones on the mal (only active if game is running)

When a game is running, the screen may look something like this:

[[https://github.com/user-attachments/assets/1062e34e-2a19-41e4-a8a6-585cf8346b11|alt=octoc

## Download a Wherigo Game

Either use the manual download described below or download directly from a cache detail page.

Go to cache detail page displaying a Wherigo and click on this button:

[[https://github.com/user-attachments/assets/03918999-f5a3-4676-9895-04239df10ddd|alt=octoc

This should bring you to the Wherigo Activity and initiate the download for you


## Start a Wherigo Game

To start a game:
* Go to the Wherigo Player in c:geo using either Quick Launch BUtton or Custom Menu Item
* Click the Open action icon (leftmost button)
* c:geo will list all available cartridge files in folder wherigo. Select one.

[[https://github.com/user-attachments/assets/8338c081-c2d0-4f9e-9348-1dffcaf0d049|alt=octoc

* Detail page for Cartridge will open with option to start new game or Load Game. Click either one

[[https://github.com/user-attachments/assets/26d58780-2062-4083-a511-bb70ad5030d0|alt=octoc

--> Game starts

## Play a Wherigo Game

After starting a Wherigo Game the wherigo player activity will show available Tasks, locations and such. You can click on them to interact. E.g clicking on a zone gives you:

[[https://github.com/user-attachments/assets/b4333421-2a65-4422-abe9-acf690dd0ff7|alt=octoc

Clicking on "display on map" will display the zone on the map:

[[https://github.com/user-attachments/assets/e9d4e000-15fc-4676-9c24-1767e8010b7c|alt=octoc

Use the wherigo player activity `save` icon to save a game. You will be asked to select a name for it. This will become part of the savefile name.
Wherigo player also does autosaving in a file called autosave

Use the wherigo player activiy `cancel` icon to abort a running game. 
