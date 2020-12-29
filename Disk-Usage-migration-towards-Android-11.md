This is the current status of migration of disk usage for Android 11 where direct usage of public folders using File API is no longer allowed.

The current state is stored on branch `storage_framework`. Status is as of 28.12.2020

Abbrevations are used as defined in Disk Usage Wiki page here: https://github.com/cgeo/cgeo/wiki/Disk-usage-structure 

# Public Folders


| Folder | Implementation Status | Test Status |
|--------|-----------------------|-------------|
| base   | SAF selection via Settings, default/fallback to Files:Env.ExtPub (Documents/cgeo). Currently SAF usage is optional, not mandatory | some tests done by moving-bits | 
| backup (special case: has subfolders) | - | - |
| gpx        | - | - |
| logfiles   | logfiles fully implemented (incl. sharing by email), heap dump not yet implemented | some tests done by moving-bits |
| field-notes | - | - |
| Pictures/cgeo (for offline log images) | - (ImageUtils must be converted first, migration concept necessary) | - |
| maps | SAF selection via Settings, default/fallback to BASE/maps, fully implemented inc. Map Download | sometests done by moving-bits | 
| _themes | - | - |

# Public file selection

| Use Case| Implementation Status | Test Status |
|--------|-----------------------|-------------|
| GPX import   | Framework ready, but not yet integrated | - | 
| Log images   | n/a: Selection already via Intent | - |

# Frameworks and technical components

| Component | Implementation Status | Unit test status |
|-----------|-----------------------|------------------|
|PublicLocal* & FolderLocation | implemented to support FILE/SAF/SUbfolders, not yet MediaStore. Supports user-defined dir with default as fallback. All file handling methods implemented (create, delete, list, write/read). Bulk-copy/move/delete for migration is implemented | done |
|Offline Map refactoring | done | no tests available | 
| ImageUtils refactoring | - (needs to be converted from File usage to Stream/Uri usage) | - | 
| Other Utils | Created: UriUtils, FileNameCreator | done |
| Integration in Settings | done for Offline Maps and Base Dir | - |
| Integration in c:geo wizard | - | - |
| Migration routines | copy/move routine ready | - |
