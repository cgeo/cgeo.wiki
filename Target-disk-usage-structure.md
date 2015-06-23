This is a sugestion of new directory structure from issue #4963, #4964 and #4957.

## Database
We discussed to keep dbOnSd settings because otherwise some users would not be able to use c:geo anymore. So there will be 2 options:

- `/data/data/cgeo.geocaching/database` (default, internal memory, removed on uninstall, `getFilesDir()`)
- `<externalStorageDir>/cgeo/database` (isDbOnSd setting, emulated sdcard, removable sd on some devices, kept on uninstall, `getExternalStorageDirectory()`)

**Migration:**
- on `<externalStorageDir>` move database file to subdirectory database

We have to discuss if we keep invisible `<externalStorageDir>/.cgeo`, move to subdir `.cgeo/database` or move to visible directory without leading dot `<externalStorageDir>/cgeo/database`

## Additional data for caches
We would like to move cache data to a subdirectory "cache". Furthermore users request not to store cache data on the emulated internal sdcard but on the real sdcard. With Android 4.4+ we are only allowed to store in an application specific directory. So we should have 3 options:

- `<externalStorageDir>/cgeo/cache` (default, emulated sdcard, removable sd on some devices, kept on uninstall, `getExternalStorageDirectory()`)
- `<Context.getExternalCacheDirs()>/cache` (choice in settings, removed on uninstall)
- `/data/data/cgeo.geocaching/cache` (fallback if neither emulated nor real sdcard is available)

**Migration**
- Move `<externalStorageDir>/.cgeo` (without db and backup) to `<externalStorageDir>/cgeo/cache`
- Move `/data/data/cgeo.geocaching` (without db) to `/data/data/cgeo.geocaching/cache`

## Backup
We discussed to move backups from .cgeo to the visible directory subdirectory `cgeo/backup`.

**Migration**
- Move backup file from `<externalDir>/.cgeo` to `<externalDir>/cgeo/backup`

## GPX Import/Export
The default directory for GPX export/import should also target to a subdirectory of `/cgeo/` in order to have everything at a single place. Still the user should be able to select his prefered directory.

** Migration: **

If the default has not been changed by the user it should be changed to `/cgeo/GPX` during migration.
If user defined directories have been defined these should remain as is (not sure if this can be distinguished...if not just set a new default to `/cgeo/GPX/`.