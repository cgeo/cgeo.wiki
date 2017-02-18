Currently c:geo is using the device disk space as follows:

**Note:
The information below might be incomplete or incorrect in some parts. Please reread and correct it based on the code!**

### 1. Database  

This is the sqlite database where all offline stored caches are saved
There are two possibilities where this currently located:  

a) Default location defined by `getFilesDir()/databases`  
This is on the internal storage, typically not visible to users and removed if the application is deinstalled.  

b)  Optionally (Settings is active) on `getExternalStorageDirectory()/.cgeo/`  
This typically is also an internal storage on newer devices (same directory as also for additional cache data)  


### 2. Additional data for caches
This is where cache specific data is stored (such as static maps, log pictures, etc.).  
  
It is always located in `getExternalStorageDirectory()/.cgeo/`  
This typically is also an internal storage on newer devices (same directory as also for additional cache data) 


### 3. Backup database
On user request a backup of the sqlite database can be created.  
  
It is currently saved as `getExternalStorageDirectory()/.cgeo/cgeo.sqlite`.  
This typically is also an internal storage on newer devices.  
  
In order for the backup function to be usable, this file need always to be stored on a user accessible location and should not be automatically removed upon deinstallation of the app.

### 4. Field note export
Field notes are currently exported to `getExternalStorageDirectory()/field-notes/`.

Some users might want to manually process the field notes instead of using the c:geo upload function.
Therefore these files should also stay user accessible and not be removed upon deinstallation.

### 5. GPX export  
GPX exports are saved into a user defined directory, selectable with a dirchooser.

### 6. Local spoiler images
Local spoiler images can be stored in `/sdcard/GeocachePhotos/`*last*`/`*beforelast*`/`*geocode*`/`. For example, if a cache geocode is `GC123ABC`, spoilers can be added into `/sdcard/GeocachePhotos/C/B/GC123ABC`.