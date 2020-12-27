This is the c:geo storage usage structure (after implementing issue #4963, #4964 and #4957).

Note:
Migration path from previous versions have been removed here. See history of this article to see them.

# General Android Directories
Used Android directories:

| **#** | **Logical Name** | **Example(s)**                                    | **Android API**                                                               | **User Accessible** | **Delete on uninstall** |
|-------|------------------|------------------------------------------------|-------------------------------------------------------------------------------|---------------------|-------------------------|
| 1     | System Internal  | /data/data/cgeo.geocaching                     | Context.getFilesDir()                                                         | ❌                   | ✔                       |
| 2     | Internal Storage | /sdcard/Android/data/cgeo.geocaching/files, /storage/emulated/0/Android/data/cgeo.geocaching/files, /mnt/sdcard/Android/data/cgeo.geocaching/files   | Context.getExternalFilesDir(null)                                             | ✔                   | ✔                       |
| 3     | External Storage | /sdcard/cgeo                                   | Environment.getExternalStorageDirectory() + "cgeo"                            | ✔                   | ❌                       |
| 4     | Pictures         | /sdcard/Pictures/cgeo                          | Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_PICTURES) | ✔                   | ❌                       |
| 5     | External SD Card | /storage/extSdCard/Android/data/cgeo.geocaching/files, /storage/sdcard1/Android/data/cgeo.geocaching/files, /storage/1234-ABCD/Android/data/cgeo.geocaching/files | Context.getExternalFilesDirs(null)[1+]                                        | ✔                   | ✔                       |

# How different data is stored

## Database
There are two options to store the c:geo database depending on user setting:

- `<1>/databases/` (default, internal memory, removed on uninstall)
- `<2>/databases/` (isDbOnSd setting, emulated sdcard, removable sd on some devices, removed on uninstall)


## Additional data for caches
Additional geocache data is stored in the subdirectory "GeocacheData". As users requested not to store cache data on the emulated internal sdcard but on the real sdcard, we implemented different choices in user settings.
We have three options implemented:

- `<2>/GeocacheData/` (default, emulated sdcard, removable sd on some devices, removed on uninstall)
- `<5>/GeocacheData/` (choice in settings, real sdcard, removed on uninstall)
- `<1>/GeocacheData/` (fallback if neither emulated nor real sdcard is available)

## Backup
Backups should be easily accessible by the user, therefore we store them in a visible directory, in subdirs of `<3>/cgeo/backup/` named by date & time (format: `YYYY-MM-DD HH-MM`). Backup file of database will be named `cgeo.sqlite`, backup of program settings `cgeo-settings.xml`.

## GPX Import/Export
The default directory for GPX export/import targets a subdirectory of `<3>/cgeo/` namely `gpx` in order to have everything at a single place. Still the user should be able to select his preferred directory.

## Logfiles
Logfiles created by using one of the debug functions in c:geo are stored in `<3>/cgeo/logfiles/`.

## Offline map files
If no user-defined map directory is set, a downloaded offline map file will be stored in `<3>/cgeo/maps/`.

## Field note export
Field notes are exported to `<3>/cgeo/field-notes/`.

## Local spoiler images
Local spoiler images can be read from `<3>/cgeo/GeocachePhotos/`.

## Folder where photos taken in c:geo are saved
When taking a photo with c:geo while using the photo attachment function in c:geo cache logging, the photo is saved to  `<4>/cgeo`.

# How to store local data in Android

This summarizes the general methods to store and access local data on Android. It applies to APi state 29 and above. It was collected while working on #8457 and is documented here to keep it for the future.

All methods of reading and writing local data to android can be classified with regards on who can access the data:
* **private**/internal: private data is only visible for c:geo itself. Such data cannot be read by the user or any other app outside of c:geo. It is typically deleted by Android on uninstalling c:geo.
* **public**: public data written by c:geo is visible also outside of c:geo to other apps and the user (e.g. using file manager apps). Also, public data from other apps can be read or modified by c:geo. 

Also, many methods differentiate on where the data is actually stored. This might be:
* **internal** storage: this is typically placed in build-in memory of the device and can be considered "stable" (it is always there)
* **external** storage: typically plaved on an SD card, data placed here might or might not be available since SD cards can be removed from device

## Files

The classical Java `File `interface is the traditional and most familiar way to access data. Android provides various methods to get locations of standard folders. Starting with API21 and enforced with API30, Android does no longer allow accessing public data using File API. Private data however can still be accessed. This policy is the reason for most of the deprecations of some very useful methods in the following list.

|  # | Accessed directory                 | API method                         | Public? | External/Internal | Deprecation status
|----|------------------------------------|--------------------------------------------|---------|----------|----|
| F1 | Private internal App storage space | Context.getFilesDir()                      | ❌ | internal | ok |
| F2 | Private internal App storage space | Context.getExternalFilesDir()              | ✔ -API28, ❌ API29+ | external| ok |
| F3 | Public external Storage Space      | Environment.getExternalStorageDirectory()  | ✔ -API28, ❌ API29+ | external| ❌ Deprecated for API29+ |
                                                         

