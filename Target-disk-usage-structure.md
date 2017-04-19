This is a suggestion of new directory structure from issue #4963, #4964 and #4957.

## General Android Directories
Used Android directories:

| **#** | **Logical Name** | **Example(s)**                                    | **Android API**                                                               | **User Accessible** | **Delete on uninstall** |
|-------|------------------|------------------------------------------------|-------------------------------------------------------------------------------|---------------------|-------------------------|
| 1     | System Internal  | /data/data/cgeo.geocaching                     | Context.getFilesDir()                                                         | -                   | x                       |
| 2     | Internal Storage | /sdcard/Android/data/cgeo.geocaching/files, /storage/emulated/0/Android/data/cgeo.geocaching/files, /mnt/sdcard/Android/data/cgeo.geocaching/files   | Context.getExternalFilesDir(null)                                             | x                   | x                       |
| 3     | External Storage | /sdcard/cgeo                                   | Environment.getExternalStorageDirectory() + "cgeo"                            | x                   | -                       |
| 4     | Pictures         | /sdcard/Pictures/cgeo                          | Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_PICTURES) | x                   | -                       |
| 5     | External SD Card | /storage/extSdCard/Android/data/cgeo.geocaching/files, /storage/sdcard1/Android/data/cgeo.geocaching/files | Context.getExternalFilesDirs(null)[1+]                                        | x                   | x                       |

## Database
We discussed to keep dbOnSd settings because otherwise some users would not be able to use c:geo anymore. So there will be 2 options:

- `<1>/databases/` (default, internal memory, removed on uninstall)
- `<2>/databases/` (isDbOnSd setting, emulated sdcard, removable sd on some devices, removed on uninstall)

**Migration:**
- on `<3>/.cgeo/data` move database file to `<2>/databases/data`

## Additional data for caches
We would like to move cache data to a subdirectory "GeocacheData". Furthermore users request not to store cache data on the emulated internal sdcard but on the real sdcard. With Android 4.4+ we are only allowed to store in an application specific directory. So we should have 3 options:

- `<2>/GeocacheData/` (default, emulated sdcard, removable sd on some devices, removed on uninstall)
- `<5>/GeocacheData/` (choice in settings, real sdcard, removed on uninstall)
- `<1>/GeocacheData/` (fallback if neither emulated nor real sdcard is available)

**Migration**
- Move `<3>/.cgeo` (with geocache data dir pattern) to `<2>/GeocacheData/`
- Move `<1>` (with geocache data dir pattern) to `<1>/GeocacheData/`

## Backup
We discussed to move backups from `<3>/.cgeo/cgeo.sqlite` to the visible directory `<3>/cgeo/backup/cgeo.sqlite`.

**Migration**
- Move backup file from `<3>/.cgeo/cgeo.sqlite` to `<3>/cgeo/backup/cgeo.sqlite`

## GPX Import/Export
The default directory for GPX export/import should also target a subdirectory of `<3>/cgeo/` namely `gpx` in order to have everything at a single place. Still the user should be able to select his preferred directory.

**Migration:**
If the default has not been changed by the user it should be changed to `<3>/cgeo/gpx/` and files from `<3>/gpx/` copied to new location during migration.
If user defined directories have been defined these should remain as is (not sure if this can be distinguished...if not just set a new default to `<3>/cgeo/gpx/`.

## Field note export
Field notes should be exported to `<3>/cgeo/field-notes/`.

**Migration:**
- Move field notes files from `<3>/field-notes/` to `<3>/cgeo/field-notes/`

## Local spoiler images
Local spoiler images should be read from `<3>/cgeo/GeocachePhotos/`.

**Migration:**
- Move local spoiler images from `<3>/GeocachePhotos/` to `<3>/cgeo/GeocachePhotos/`

## Folder where photos taken in c:geo are saved
When taking a photo with c:geo while using the photo attachment function in c:geo cache logging, the photo is saved to  `<4>/cgeo`.