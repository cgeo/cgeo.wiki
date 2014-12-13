There exist two kinds of releases: bugfix releases, with no new features, and plain releases, with new features, refactorings, etc.

## Maintaining the changelog between releases
Changes which are done on the `release` branch (classic bugfixes) which is always merged into the `master` branch need to be documented in the `changelog_release.xml` on the `release` branch only.

Changes which are done on the `master` branch only (e.g. new features) need to be documented in the `changelog_master.xml` on the `master` branch only.

Remark:

Within the app we always display both files (`changelog_release.xml` and `changelog_master.xml`) as a complete changelog.
As the `changelog_release.xml` itself is merged into the `master` branch each time a merge is done, the described way of working will result in:

1. A build from `release` branch will only contain changes done on the `release` branch.

2. A build from `master` branch (e.g. our nightly builds) will contain changes done on `release` branch as well as changes on `master` branch.

The only exception from this way of documenting the changes is needed when a new feature release is prepared. This is described in the next chapter.

## Preparing for a feature release

In fact, all releases are cut from the `release` branch. When we want to do a feature-full release, we first fast-forward the `release` branch to the head of the `master` branch. Note that since `release` is always merged back into `master`, we have a guarantee that merging `master` into `release` will result into a fast-forward operation.

Additionally, after merging `master` into `release`, the content of `changelog_master.xml` must be merged into `changelog_release.xml` then reset (all this in the `release` branch).

### Practical example

Let's assume that we want to make a feature release. Before we start, we have:

`changelog_release.xml` contains in both branches:

```
Next bugfix release:
  . Bugfix 1
  . Bugfix 2

Release 2013.06.05:
  . Bugfix 3
  . Bugfix 4

```

and `changelog_master.xml` (which is empty on the `release` branch) contains, in `master`:

```
Next feature release:
  . Feature a
  . Feature b
  . Bugfix 5
```

Then, after merging `master` into `release`, one would edit both files (manually) on the `release` branch so that they contain:

`changelog_release.xml`


```
Next feature release:
  . Feature a
  . Feature b
  . Bugfix 1
  . Bugfix 2
  . Bugfix 5
```

and `changelog_master.xml` will contain nothing. This is expected, as this file must always be empty in the `release` branch.

Then later, those files will be copied back into `master` during the next merge from `release` to `master`. This corresponds to the reality: no change is present in `master` at this time, as we just did a feature release.


Remark:
As might be seen in the example  above the agreement is, that on a feature release the history of bugfix releases already published before is removed and just the unreleased bugfixes are kept in the list of changes. Unreleased changes are usually titled `Next xxx release`.
So at the end this means, that the manual merging in this case is that every change listed under `Next feature release` in `changelog_master.xml` needs to be added to the changes already listed under `Next bugfix release` in `changelos_release.xml`.

## Release procedure

Before doing a release, we have to ensure that:

* the developers are ok with it, as they may be aware of some lingering issues that don't show during the tests but may become problematic on the field;
* the Q&A team is ok with it, as they may have started to document oddities or critical bugs that developers are not yet aware of;
* the tests are all green.

Once those conditions are met, various steps need to be done:

### Update translations, change log and version

1. The release notes (in `changelog_release.xml`) must be updated by the Q&A team, from the output of `git shortlog --no-merges previoustag..release` where `previoustag` is the tag of the latest released version.
1. [Optional] Import translations from crowdin using the scripts in the `crowdin` top-level directory. From the `main` directory, run `../crowdin/download release` and merge the `crowdin_translations` branch.
1. [optional] A RC build may be started and distributed to beta testers. Return to step 1 or 2 after this phase.
1. Tag the code used for the release version with a name like `market_20130605`. This corresponds to release whose version name is `2013.06.05` and version code is `20130605`.
1. Change the line `Next xxx release` in `changelog_release.xml` (after merging has done as described above) to the date of the release (e.g. 2013.06.05)

### Build and upload

1. Start a release build with the autobuilder. The `versionCode` and `versionName` will be set appropriately.
1. Manually check the [release apk](http://www.cgeo.org/cgeo-release.apk), and in particular the upgrade path from the old to the new version.
1. Upload the apk to the Google Play store and update the changes section, limited to 500 characters.
1. Enable the apk on the Google Play store.

### Update status page, website and github releases

1. When the new version seems to be available from the Google Play store, enable it on [the status page](http://status.cgeo.org/).
1. Move the new apk to the web site so that it lands at the [official location](http://www.cgeo.org/cgeo.apk).
1. Create a new release on https://github.com/cgeo/cgeo/releases. Use the tag from above and upload the new APK file.

### Special for legacy release

Make sure you manually adapt ```android:versionCode``` and ```android:versionName``` according to the desired version code/name for release before building the legacy-release. 
When building from the ```cgeo-legacy``` branch the CI environment will not modify them (like it is done automatically when building other branches).

We made the following agreement (for the time being) for legacy releases:

```android:versionCode``` should just be increased by 1 (to make sure the version code is lower than the non-legacy release version)

```android:versionName``` should contain the date of the release and the addition ```-legacy``` (e.g. 2014.06.12-legacy)