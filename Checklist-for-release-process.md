The following is a checklist to be used during the release process.
It is mainly summarizing what is described on the [Prepare a release](https://github.com/cgeo/cgeo/wiki/Prepare-a-release) and [Changelog handling](https://github.com/cgeo/cgeo/wiki/Changelog-handling) pages of our Wiki with some additional steps (e.g. posting to social media).

Maintaining this sequence should consider all dependencies (e.g. Publish on Github needed before publish to fdroid can be done).

It can be used as a template to be inserted into a "Next release" issue on Github.

## Release checklist for full release:

_Only relevant for combined legacy/normal releases: Be aware, that Github release tags always take the newest tagged commits as latest release, independently of its branch. So if you e.g. have to tag a release for legacy and normal release, make sure to change the changelog of the normal release as last step. If you only want to release a legacy version, you seem to have no solution to keep the normal release as "latest release" on Github_

When preparing a fresh `release` branch:
- [ ] Check if there are unpublished bugfix descriptions in `changelog_bugfix.md` on branch `release` - if so, copy them to `changelog_base.md` on branch `master`
- [ ] Fast forward `release` to head of `master`
  ```
  $ git checkout release
  $ git merge --ff-only origin/master
  ```

Specific for a feature release:
- [ ] Check and merge open Crowdin translation pull requests for `release`
- [ ] Check/Insert correct version name in ```/main/src/main/java/cgeo/geocaching/utils/BranchDetectionHelper.java``` (format `YYYY.MM.DD`) on branch `release`. 

Specific for for a bugfix releases:
- [ ] Check/insert correct version name in `/main/src/main/java/cgeo/geocaching/utils/BranchDetectionHelper.java` (format `YYYY.MM.DD)`) on branch `release`.
- [ ] If this is not the first bugfix release of the cycle, make sure there is a new section in `changelog_bugfix.md` above the exiting containing the changes for this particular bugfix release.
- [ ] Wait for a Crowdin cycle or trigger sync manually on [this Crowdin page](https://crowdin.com/project/cgeo/apps/system/github) to get a pull request from Crowdin with the version name in the translated files.
- [ ] Merge the related Crowdin translation pull requests for branch `release`

Common steps:
- [ ] Build release on [CI server](https://ci.cgeo.org/view/Release_Nightly/job/cgeo%20release/) (Downloads available after build for [regular release](https://download.cgeo.org/cgeo-release.apk) and ["foss" release](https://download.cgeo.org/cgeo-foss-release.apk))
- [ ] Perform smoke test with resulting ```cgeo-release.apk``` before continuing
- [ ] Upload and publish ```cgeo-release.apk``` to Google Play (Account required for the c:geo team Google Play account)
- [ ] Create fastlane info files for F-Droid, using the version code used for the release as filename
- [ ] Tag the release on Github in format `market_yyyymmdd` (can be combined with next step if done on Github UI)
- [ ] Publish the release on Github including upload of ```cgeo-release.apk```  and ```cgeo-foss-release.apk``` to Github (Select Draft a new release from [here](https://github.com/cgeo/cgeo/releases), enter tag name (see above), make sure to select branch `release`, C&P change log, attach APK files, release the version)
- [ ] Publish release on F-Droid by running [this job](https://ci.cgeo.org/view/FDroid/job/Publish%20FDroid%20-%20RELEASE/) This requires, that the release APK has been uploaded to Github in previous step
- [ ] Trigger notification to status.cgeo.org via [CI server](https://ci.cgeo.org/view/Notification%20system/job/Create%20release%20notification/) once the release is available on Google Play (not just being processed, but being available for download - sometimes takes up to one day although Google reports availability earlier. You might want to check the [cgeo status page - deployment section](https://status.cgeo.org) to check online users for that new release to get an indication.)
- [ ] Post release info to Facebook 

## Release checklist for beta release:

- [ ] Check/Import incoming Translations from Crowdin
- [ ] Check/insert correct version name in ```/main/src/cgeo/geocaching/utils/BranchDetectionHelper.java```  (using format `YYYY.MM.DD-RC`)
- [ ] For bugfix release: Wait for a Crowdin cycle or trigger sync manually on [this Crowdin page](https://crowdin.com/project/cgeo/apps/system/github) to get a pull request from Crowdin with the version name in the translated files.
- [ ] For bugfix release: Merge the related Crowdin translation pull requests for branch `release`
- [ ] Clear (first beta) or update (follow-up betas) `changelog_betaupdate.md`
- [ ] Build release on [CI server](https://ci.cgeo.org/job/cgeo%20release%20candidate/) (Download available after build from [here](https://download.cgeo.org/cgeo-RC.apk))
- [ ] Perform smoke test with resulting ```cgeo-RC.apk``` before continuing
- [ ] Upload and publish ```cgeo-RC.apk``` to Google Play (Channel/Release type: open test) (Account required for the c:geo team Google Play account)
- [ ] Trigger notification to status.cgeo.org via [CI server](https://ci.cgeo.org/view/Notification%20system/job/Create%20release%20notification/) once the release is available on Google Play (not just being processed, but being available for download - sometimes takes up to one day)

## Release checklist for staged release (currently only rarely used as we have beta states):
_(this checklist is slightly outdated, needs to updated if need occurs)_
- [ ] Check/Import incoming Translations from Crowdin
- [ ] Check/Insert correct version name as headline in ```changelog-release.xml```
- [ ] Build release on CI server
- [ ] Perform smoke test with resulting ```cgeo-release.apk``` before continuing
- [ ] Upload and publish ```cgeo-release.apk``` to Google Play to xx% of users (staged release)
- [ ] Tag the release on Github
- [ ] Publish the release on Github including upload of ```cgeo-release.apk``` to Github
- [ ] Regularly check Google Play crash reports, support mail, etc. and react accordingly
- [ ] Go/NoGo decision

In case of Go:
- [ ] Increase publish percentage to 100%
- [ ] Publish release on F-Droid 
- [ ] Trigger notification to status.cgeo.org via CI server a few hours after increasing the publish percentage
- [ ] Post release info to Facebook 

In case of NoGo:
- [ ] Stop publish on Google Play
- [ ] Insert comment to release page on Github, that the release was stopped
- [ ] Restart release process with fixed version

## Releasing a bugfix release while being in a beta phase

- Make sure you know our [version code scheme](https://github.com/orgs/cgeo/discussions/113)
- Prepare and release beta update first, manually adjusting version code
- Prepare and release bugfix release second, using default version code

## Copy & paste checklists for status tracking in GitHub issues

### Feature or bugfix release
```
- [ ] In case of bugfix release during beta phase: Release beta update first, adjusting version code manually
- [ ] Check/insert correct version name in `BranchDetectionHelper.java`
- [ ] Wait for a Crowdin cycle or trigger sync manually
- [ ] Merge the related Crowdin translation pull requests for branch `release`
- [ ] Build release on CI server
- [ ] Perform smoke test with resulting ```cgeo-release.apk``` before continuing
- [ ] Upload and publish ```cgeo-release.apk``` to Google Play
- [ ] Create fastlane info files for F-Droid, using the version code used for the release as filename
- [ ] Tag the release on Github in format `market_yyyymmdd`
- [ ] Publish the release on Github including upload of ```cgeo-release.apk``` and ```cgeo-foss-release.apk``` to Github
- [ ] Publish release on F-Droid
- [ ] Trigger notification to status.cgeo.org via CI server
- [ ] Post release info to Facebook 
```
### Beta version
```
- [ ] Empty `changelog_bugfix.md` on branch `master`
- [ ] Copy unpublished bugfix descriptions on `release` to `changelog_base.md` on `master`
- [ ] Wait for a Crowdin cycle or trigger sync manually for branch `master`
- [ ] Merge the related Crowdin translation pull requests for branch `master`
- [ ] Delete outdated translations branch for `release`
- [ ] Fast forward `release` branch to HEAD of `master`
- [ ] Check/insert correct version name in `BranchDetectionHelper.java` on branch `release`
- [ ] Clear contents of `changelog_betaupdate.md`
- [ ] Build release on CI server
- [ ] Perform smoke test with resulting ```cgeo-RC.apk``` before continuing
- [ ] Upload and publish ```cgeo-RC.apk``` to Google Play on beta channel
- [ ] Trigger notification to status.cgeo.org via CI server
- [ ] Post release info to Facebook 
```

### Updated beta version
```
- [ ] Wait for a Crowdin cycle or trigger sync manually
- [ ] Merge the related Crowdin translation pull requests for branch `release`
- [ ] Check/insert correct version name in `BranchDetectionHelper.java` on branch `release`
- [ ] Update `changelog_betaupdate.md`
- [ ] Build release on CI server
- [ ] Perform smoke test with resulting ```cgeo-RC.apk``` before continuing
- [ ] Upload and publish ```cgeo-RC.apk``` to Google Play on beta channel
- [ ] Trigger notification to status.cgeo.org via CI server
- [ ] Post release info to Facebook 
```
