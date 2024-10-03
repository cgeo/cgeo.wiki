This describes how you may use the draft implementation of a Wherigo Player inside c:geo. Note that this player is under heavy development. Many things are still missing and its functionality may change rapidly w/o further announcement. 

Especially the player is not yet internationalized (english only) and the used icons and GUI flows and layouts are not final.

## Enable Wherigo Player
`
* Use c:geo based on a master branch version later than 3.10.2024
* You may access the wherigo player as follows:
   * When opening the "Details"-Tab of a Wherigo Cache, then beneath the well-known WhereYouGo-Button a second action button will appear. Click it to open the c:geo-internal Wherigo-Player which will then handle download (if necessary) and play-start of the cartridge
   * WHile a Game is played, a notification will be present in Android with a message like "A Wherigo Game is running in c:geo". Click on this notification to get to the WherigoPlayer
   * To have a more permanent access to the player, you may configure it as a Quick Launch Button: Go to `Settings` -> `Appearance` -> `Quick Launch Buttons`. Drag & Drop the Entry `Wherigo` into the `Active Element` section. After this you can access the player by using the new quick launch button on your main screen.
   * Or you may configure it as a Custom Menu Item: Go to `Settings` -> `Appearance` -> `Custom Menu Item`, choose `Wherigo` in the list of provided items. After this you can access the player by using the new rightmost navigation button `Wherigo`.
* Optional: you may add a `boolean` setting `feature_wherigo_debug` to enable/disable wherigo debug mode. This will allow to see more information about cartridges. To enable debug mode for a cartridge, add a `boolean` setting `feature_wherigo_debug_<code>` where `<code>` is the secret completion code of a cartridge     

The next image shows the new button in cache details to jump to Wherigo Player

![image](https://github.com/user-attachments/assets/dc8b0569-642e-41c5-9ec2-4237205ebcd8) 

The next image shows the notification which appears and stays while playing a wherigo:


![image](https://github.com/user-attachments/assets/d9efb191-a595-4735-8121-a6f3a73f6431)

## General appearance

When you access the Wherigo Activity it looks like this:

![text](https://github.com/user-attachments/assets/e199a2a3-8220-4d96-87a5-c27809239800)

Buttons from left to right mean:
* Get a list of cartridge already on your device. Clicking on an entry will open a detail page and the option to start a new game or load an existing one.
* Save current game status (only active if game is running)
* End game (only active when game is running)
* Manually download a cartridge. You have to enter a cguid manually.
* Map current cartridge. This means: show all visible zones on the map (only active if game is running)

When a game is running, the screen may look something like this:

![text](https://github.com/user-attachments/assets/1062e34e-2a19-41e4-a8a6-585cf8346b11)

## Download a Wherigo Cartridge and start a game

Either use the manual download button on main page of wherigo player, or start directly from a Wherigo cache detail page.

Go to cache detail page displaying a Wherigo and click on this button:

![text](https://github.com/user-attachments/assets/03918999-f5a3-4676-9895-04239df10ddd)

This will bring you to the Wherigo Activity, initiate the download for you (if necessary) and leads you to a game start (if you want).


## Start a Wherigo Game previously downloaded

To start a game previously downloaded:
* Go to the Wherigo Player in c:geo using either Quick Launch BUtton or Custom Menu Item
* Click the Open action icon (leftmost button)
* c:geo will list all available cartridge files in folder wherigo. Select one.

![text](https://github.com/user-attachments/assets/8338c081-c2d0-4f9e-9348-1dffcaf0d049)

* Detail page for Cartridge will open with option to start new game or Load Game. Click either one

![text](https://github.com/user-attachments/assets/26d58780-2062-4083-a511-bb70ad5030d0)

--> Game starts

## Play a Wherigo Game

After starting a Wherigo Game the wherigo player activity will show available Tasks, locations and such. You can click on them to interact. E.g clicking on a zone gives you:

![text](https://github.com/user-attachments/assets/b4333421-2a65-4422-abe9-acf690dd0ff7)

Clicking on "display on map" will display the zone on the map:

![text](https://github.com/user-attachments/assets/e9d4e000-15fc-4676-9c24-1767e8010b7c)

Use the wherigo player activity `save` icon to save a game. You will be asked to select a name for it. This will become part of the savefile name.
Wherigo player also does autosaving in a file called autosave

Use the wherigo player activiy `cancel` icon to abort a running game. 
