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
|Spoilers?| ? is this needed (GeocachePhotos) Edit Lars: Needed: https://manual.cgeo.org/en/spoilersync| - |
|Test Folder| done | done (via unit tests) |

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

The concept of a "persistable" Folder is introduced (class "PersistableFolder"). For each "public folder" an (enum) instance of this class is created
* Each public folder is in principal user-definable by the end user. However, this option is only offered so far for directories BASE, OFFLINE_MAPS and OFFLINE_MAPS_THEMES. 
* Each public folder has a Default-Location which is used when the user has not (or cannot) select an own location
  * Default-Locations cannot be SAF/Documents-based because those have to be explicitely selected. So they are either file-based or based on another public folder's location (which in turn may be SAF-based).
  * All folders have a sensible "default" setting which is taken in case the user has not done her own selection OR the currently user-defined location is not accessible. 
  * Folders may have multiple default options. In this case the first default which is still accessible is used. That way we can "gracefully" migrate away from the existing "/cgeo" base folder while still providing access to it as long as Android 11 permits. 
  * If none of the default options is accessible then a folder in the PRIVATE cgeo section is chosen as a last-resort. This way it is ensured that each public folder is always accessible to c:geo
* Each folder MAY store a User-defined location as well. This is a location which was explicitely selected by user using SAF dialogs.
  * If the user self-selects a user-defined folder, it is always a SAF/Document-based folders
  * For legacy-reasons user-defined location may be file-based locations too (in case of existing settings for offline-maps/-themes dir not yet changed by user), but those are then only assigend by system (not by user).
* Migration
  * On each user-initiated folder-change , the user gets the option to move or copy files from old folder to new one. Default is "do nothing" (TODO: other values may be discussed, "Move" was suggested)
  * This, combined with the default-mechanism to legacy-folders above, gives full migratability to users
  * On each c:geo startup, it is checked whether the BASE-folder is used-defined AND accessible. If not, a reminder is triggered to the user to change this.
  * This startup reminder shall be integrated into the Installation Wizard

## Folder selection

Each folder has one of three "Types"
* T (transient): folder is selected on-the-fly by user, used for single use case and then forgotten
* D (defaulted): folder has a fixed default value which can not be overridden by user
* U (user-selectable): folder can be freely selected by user, but has a default location as fallback in case the user doesn't do that


| Folder             | Type | Default(s)                          | Special  |
|--------------------|----------------------|-------------------------------------|----------|
| base               | U    | file:/cgeo,  file://documents/cgeo  | - | 
| backup             | D    | <base>/backup                       | - |
| gpx                | U    | <base>/gpx                          | gpx import and gpx export are merged into one dir. dir is used as initial dir for gpx import, also for exports of cache-gpx, tracks, ind routes and trailhistory. Has legacy user-defined value: legacy gpx-import is preferred over gpx-export if both are set.  |
| logfiles           | D    | <base>/logfiles                     | Stores logfiles, heap dump, LogWriter-files and log configuration |
| field-notes        | D    | <base>/field-notes                  | - |
| Offline Log images | D    | TODO: maybe MediaStoreAPI?          | - |
| maps               | U    | <base>/maps                         | Has legacy user-defined value |
| map themes         | U    | <base>/themes                       | Has legacy user-defined value |
| backup restore     | T    | subdirs of "backup"                 | Init dir: backup. Needed to restore other backup than default |
|Spoilers?           | D    | <base>/GeocachePhotos               | What is this? Is this needed? Contains Spoilers from OC and SU  Edit Lars: Needed: https://manual.cgeo.org/en/spoilersync |
| Test Folder        | U    | (none)                              | Special folder used for unit testing of SAF framework. Only visible in Debug-mode |

## Single File Selection

| Single File    | Persistent/Transient | Initial dir on select    |
|----------------|----------------------|--------------------------|
| GPX import     | T                    | gpx import               |
| Track          | P                    | gpx import               |
| Ind. Route     | T                    | gpx import               |
| Log image      | T                    | none (decided by system) |

## Persistent Folder Selection

The following images shows the dialog sequence of a user changing his "base" folder from the old legacy "/cgeo" to a user-selected dir. The user chooses to copy the content of the old folder to the new one.

If the user currently has the default option selected:

![image](https://user-images.githubusercontent.com/6909759/104809232-0a33d700-57ec-11eb-83fd-d4156ee69d41.png)

If the user currently has NOT the default option selected:

![image](https://user-images.githubusercontent.com/6909759/104809242-1ae44d00-57ec-11eb-8788-347a4d5282d3.png)

If user selects 'pick folder':

![image](https://user-images.githubusercontent.com/6909759/103482720-b801b780-4de2-11eb-9bc2-b561da64a994.png)

If user has chosen copy or move option:

![image](https://user-images.githubusercontent.com/6909759/103482728-c9e35a80-4de2-11eb-8ca1-b0982ff8b558.png)

## Migration

On startup, c:geo checks whether the BASE directory is set to a user-defined, accessible location. If not the following dialog is displayed (where "ok" leads to folder selection for directory "base"). However, a change is not further enforced.

![image](https://user-images.githubusercontent.com/6909759/103482677-71ac5880-4de2-11eb-8a63-b0f6a82285a2.png)

Clicking 'ok' leads to:

![image](https://user-images.githubusercontent.com/6909759/104809255-3a7b7580-57ec-11eb-9fad-c19132ef2e0c.png)

Base dir can always be changed in Settings -> System

# Using the framework

All Framework classes can be found in package `cgeo.geocaching.storage`. 

* A File or Directory in SAF is represented by its Uri (`android.net.Uri`). 
* To unify Folder handling though, directories were further abstracted in the new class `cgeo.geocaching.storage.Folder`
* All public folders have an instance in the enum `PersistableFolder`
* To read from or write into files, methods readFromUri resp writeToUri of class ContentStorage are used

A code example showing basic function usage can be found in test class `cgeo.geocaching.storage.ContentStorageTest`, method `testSimpleExample`


```java
    public void testSimpleExample() throws IOException {

        //This is a simple example for usage of contentstore

        //List the content of the LOGFILES directory, write for each file its name, size and whether it is a directory
        final List<ContentStorage.FileInformation> files = ContentStorage.get().list(PersistableFolder.LOGFILES);
        for (ContentStorage.FileInformation file : files) {
            Log.i("  File: " + file.name + ", size: " + file.size + ", isDir: " + file.isDirectory);
        }

        //Create a new subfolder with name "my-unittest-subfolder" in LOGFILES
        final Folder mysubfolder = Folder.fromPersistableFolder(PersistableFolder.LOGFILES, "my-unittest-subfolder");
        ContentStorage.get().ensureFolder(mysubfolder, true);

        //Create a new file in this subfolder
        final Uri myNewFile = ContentStorage.get().create(mysubfolder, "myNewFile.txt"); //in prod code: check for null!

        //write something to that new File
        Writer writer = null;
        try {
            final OutputStream os = ContentStorage.get().openForWrite(myNewFile); //in prod code: check for null!
            writer = new OutputStreamWriter(os, "UTF-8");
            writer.write("This is a test");

        } finally {
            IOUtils.closeQuietly(writer);
        }

        //read the same file out again
        BufferedReader reader = null;
        try {
            final InputStream is = ContentStorage.get().openForRead(myNewFile); //in prod code: check for null!
            reader = new BufferedReader(new InputStreamReader(is, "UTF-8"));
            final String line = reader.readLine();
            assertThat(line).isEqualTo("This is a test");

        } finally {
            IOUtils.closeQuietly(reader);
        }

        //delete the created file
        ContentStorage.get().delete(myNewFile);

        //delete the created folder
        ContentStorage.get().delete(mysubfolder.getUri());

        //check out the other functions of ContentStorage
        //More complex operations (e.g. copyAll, deleteAll) can be found in class FolderUtils.
        
    }
```