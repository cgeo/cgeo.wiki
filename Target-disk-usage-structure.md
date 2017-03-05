This is a suggestion of new directory structure from issue #4963, #4964 and #4957.

## General Android Directories

- Context.getFilesDir(): e.g. `/data/data/cgeo.geocaching`
- Context.getExternalFilesDir(): e.g. `/sdcard/Android/data/cgeo.geocaching/files`
- Context.getExternalCacheDir(): e.g. `/sdcard/Android/data/cgeo.geocaching/cache`
- Environment.getExternalStorageDirectory(): e.g. `/sdcard`

## Database
We discussed to keep dbOnSd settings because otherwise some users would not be able to use c:geo anymore. So there will be 2 options:

- `<filesDir>/databases/` (default, internal memory, removed on uninstall)
- `<externalFilesDir>/databases/` (isDbOnSd setting, emulated sdcard, removable sd on some devices, removed on uninstall)

**Migration:**
- on `<externalStorageDirectory>/.cgeo/` move database file to `<externalFilesDir>/databases/`

## Additional data for caches
We would like to move cache data to a subdirectory "GeocacheData". Furthermore users request not to store cache data on the emulated internal sdcard but on the real sdcard. With Android 4.4+ we are only allowed to store in an application specific directory. So we should have 3 options:

- `<externalFilesDir>/GeocacheData/` (default, emulated sdcard, removable sd on some devices, removed on uninstall)
- `<externalFilesDirs[1+]>/GeocacheData/` (choice in settings, real sdcard, removed on uninstall)
- `<filesDir>/GeocacheData/` (fallback if neither emulated nor real sdcard is available)

**Migration**
- Move `<externalStorageDirectory>/.cgeo/` (with geocache data dir pattern) to `<externalFilesDir>/GeocacheData/`
- Move `<filesDir>` (with geocache data dir pattern) to `filesDir/GeocacheData/`

## Backup
We discussed to move backups from `<externalStorageDirectory>/.cgeo/` to the visible directory `<externalStorageDirectory>/cgeo/backup/`.

**Migration**
- Move backup file from `<externalStorageDirectory>/.cgeo/` to `<externalStorageDirectory>/cgeo/backup/`

## GPX Import/Export
The default directory for GPX export/import should also target a subdirectory of `<externalStorageDirectory>/cgeo/` namely `gpx` in order to have everything at a single place. Still the user should be able to select his preferred directory.

**Migration:**
If the default has not been changed by the user it should be changed to `<externalStorageDirectory>/cgeo/gpx/` and files from `<externalStorageDirectory>/gpx/` copied to new location during migration.
If user defined directories have been defined these should remain as is (not sure if this can be distinguished...if not just set a new default to `<externalStorageDirectory>/cgeo/gpx/`.

## Field note export
Field notes should be exported to `<externalStorageDirectory>/cgeo/field-notes/`.

**Migration:**
- Move field notes files from `<externalStorageDirectory>/field-notes/` to `<externalStorageDirectory>/cgeo/field-notes/`

## Local spoiler images
Local spoiler images should be read from `<externalStorageDirectory>/cgeo/GeocachePhotos/`.

**Migration:**
- Move local spoiler images from `<externalStorageDirectory>/GeocachePhotos/` to `<externalStorageDirectory>/cgeo/GeocachePhotos/`

## Folder where photos taken in c:geo are saved

When taking a photo with c:geo while using the photo attachment function in c:geo cache logging, the photo is saved to  `<externalStorageDirectory>/Pictures/cgeo`.
This should also be stored in `<externalStorageDirectory>/cgeo/LogPhotos/`