This is the current status of migration of disk usage for Android 11 where direct usage of public folders using File API is no longer allowed.

The current state is stored on branch `storage_framework`. Status is as of 28.12.2020

Abbrevations are used as defined in Disk Usage Wiki page here: https://github.com/cgeo/cgeo/wiki/Disk-usage-structure 


# Implementation state

## Public Folders


| Folder | Implementation Status | Test Status |
|--------|-----------------------|-------------|
| base   | done                  | some tests done by moving-bits | 
| backup | - (Preparation in master necessary) | - |
| gpx    | done  | - |
| logfiles   | done | some tests done by moving-bits |
| field-notes | - | - |
| Offline Log images| - (Prep in master necessary: ImageUtils must be converted to stream-based) | - |
| maps | done | sometests done by moving-bits | 
| _themes | - (Prep in master necessary: migration from file-based themes to Stream-based themes) | - |
|Spoilers?| ? is this needed (GeocachePhotos) | - |

## Public file selection

| Use Case| Implementation Status | Test Status |
|--------|-----------------------|-------------|
| GPX import   | done | - | 
| Track   | framework ready | - | 
| Individual Route  | framework ready | - | 
| Log images   | not necessary, already done | - |

## Frameworks and technical components

| Component | Implementation Status | Unit test status |
|-----------|-----------------------|------------------|
|PublicLocal* & FolderLocation | implemented to support FILE/SAF/SUbfolders, not yet MediaStore. Supports user-defined dir with default as fallback. All file handling methods implemented (create, delete, list, write/read). Bulk-copy/move/delete for migration is implemented | done |
|Offline Map refactoring | done | no tests available | 
| Map Theme refactoring | - (needs to be converted from File usage to Stream/Uri usage) | - | 
| ImageUtils refactoring | - (needs to be converted from File usage to Stream/Uri usage) | - | 
| Other Utils | Created: UriUtils, FileNameCreator | done |
| Integration in Settings | done for Offline Maps, Base Dir, test dir | - |
| Integration in c:geo wizard | - | - |
| Migration routines | done | - |

# Concepts

## Principal concept

* Each public folder is in principal user-definable by the end user. However, this option is only offered so far for directories BASE, OFFLINE_MAPS and OFFLINE_MAPS_THEMES. 
* Default-Locations
  * Default-Locations cannot be SAF/Documents-based because those have to be explicitely selected. So they are file-based.
  * All folders have a sensible "default" setting which is taken in case the user has not done her own selection OR the currently user-defined location is not accessible. 
  * Folders may have multiple default options. In this case the first default which is still accessible is used. That way we can "gracefully" migrate away from the existing "/cgeo" base folder while still providing access to it as long as Android 11 permits. 
  * If none of the default options is accessible then a folder in the PRIVATE cgeo section is chosen as a last-resort
* User-defined locations
  * If the user self-selects a user-defined folder, it is always a SAF/Document-based folders
  * For legacy-reasons user-defined location may be a file-based location (in case of existing settings for offline-maps/-themes dir not yet changed by user)
* Migration
  * On each user-initiated folder-change she is offered with the option to move or copy files from old folder to new one.
  * This, combined with the default-mechanism to legacy-folders above, gives full migratability to users

## Folder selection

| Folder             | Persistent/Transient | Default(s)                          | Special  |
|--------------------|----------------------|-------------------------------------|----------|
| base               | P, configurable      | file:/cgeo,  file://documents/cgeo  | - | 
| backup             | P                    | <base>/backup                       | - |
| gpx                | P, configurable      | <base>/gpx                          | gpx import and gpx export are merged into one dir. dir is used as initial dir for gpx import, also for exports of cache-gpx, tracks, ind routes and trailhistory. Has legacy user-defined value: legacy gpx-import is preferred over gpx-export if both are set.  |
| logfiles           | P                    | <base>/logfiles                     | Stores logfiles, heap dump, LogWriter-files and log configuration |
| field-notes        | P                    | <base>/field-notes                  | - |
| Offline Log images | P                    | TODO: maybe MediaStoreAPI?          | - |
| maps               | P, configurable      | <base>/maps                         | Has legacy user-defined value |
| map themes         | P, configurable      | <base>/themes                       | Has legacy user-defined value |
| backup restore     | T                    | subdirs of "backup"                 | Init dir: backup. Needed to restore other backup than default |
|Spoilers?           | P                    | <base>/GeocachePhotos               | What is this? Is this needed? Contains Spoilers from OC and SU |

## Single File Selection

| Single File    | Persistent/Transient | Initial dir on select    |
|----------------|----------------------|--------------------------|
| GPX import     | T                    | gpx import               |
| Track          | P                    | gpx import               |
| Ind. Route     | T                    | gpx import               |
| Log image      | T                    | none (decided by system) |

## Persistent Folder Selection

The following images shows the dialog sequence of a user changing his "base" folder from the old legacy "/cgeo" to a user-selected dir. The user chooses to copy the content of the old folder to the new one.

![image](https://user-images.githubusercontent.com/6909759/103482685-8688ec00-4de2-11eb-8fb1-29f621e6b07a.png)

![image](https://user-images.githubusercontent.com/6909759/103482720-b801b780-4de2-11eb-9bc2-b561da64a994.png)

![image](https://user-images.githubusercontent.com/6909759/103482728-c9e35a80-4de2-11eb-8ca1-b0982ff8b558.png)

## Migration

On startup, c:geo checks whether the BASE directory is set to a user-defined, accessible location. If not the following dialog is displayed (where "ok" leads to folder selection for directory "base"). However, a change is not further enforced.

![image](https://user-images.githubusercontent.com/6909759/103482677-71ac5880-4de2-11eb-8a63-b0f6a82285a2.png)

Base dir can always be changed in Settings -> System
