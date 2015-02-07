Unsorted collection of problems with our current disk usage strategy:

* `getExternalStorageDirectory()/.cgeo/` might get rather huge if users have a lot of caches stored in c:geo. As `getExternalStorageDirectory()/.cgeo/` is typically located on an internal fixed disc the user does not have the possbility to increase the disc space. Users affected by this might wish to move the directory to the external SD-card of their device.

* The user can choose an option to relocate the sqlite database to the external storage. This is however typically not the real external SD as it is just `getExternalStorageDirectory()/.cgeo/`. So relocating the database to his place does not give any advantage to the user.

* User might run into out of diskspace or situations where there is actually some space left but not enough to install e.g. other apps or perform OS etc. updates. Example happened: 2183 caches & c:geo consumes 2,55 GB of 8 GB --> if the remaining space gets towards 500 MB or below no installation possible.