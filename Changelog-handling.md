This page describes our changelog handling among releases and branches. It's part of the way we set up release candidates and new (feature / bugfix / beta) releases.

## goals
- handle changelogs for 
  - current development (on branch `master`) resulting in so-called "nightlies",
  - preparing for a release candidate / beta version (on branch `release`),
  - publishing a beta version or a feature release (from branch `release`),
  - development and publishing of bugfix releases (built on top of a feature release, on branch `release`)
- straightforward documentation of relevant changes for nightlies and released versions
- hassle-free management on branching for a new release and on releasing a new version
- changes on `release` should be visible on `master` as well
- changes should be translatable, at least those coming from `master` (main development branch)
- changelog from `master` must not be renamed (or contents copied) on branching to `release` (as this will trigger retranslations, which we want to avoid)

## involved files
|file name|contents|updated on `master`|updated on `release`|
|---|---|---|---|
|res/raw/changelog_base.md|contains all changes until a feature release is published|x|x|
|res/raw/changelog_bugfix.md|contains all changes after a feature release|-|x|
|src/.../utils/BranchDetectionHelper.java|contains the version name for feature release|-|x|

## handling:
  Read the following table from left to right and interpret it as sort of a timeline for following stages:
  - ongoing development on branch `master`
  - gets branched to a new `release` branch
  - both branches may have updates, and `release` will lead to a RC
  - RC finally leads to a feature release
  - there may be further development on both branches
  - and those on `release` may lead to a bugfix release
  - (the last two steps may be repeated)

  |file|current development||branching to `release`||RC on `release`||feature release||further changes||bugfix releases||
  |---|---|---|---|---|---|---|---|---|---|---|---|---|
  ||`master`||`release`|`master`|`release`|`master`|`release`|`master`|`release`|`master`|`release`|`master`|
  |changelog base|current development||(unchanged)|(unchanged)|(extended by further development on `release`)|(extended by further development on `master` + merged from `release`)|(extended by further development on `release`)|(merged from `release`, then emptied)|(unchanged)|(extended by further development on `master`)|(unchanged)|(extended by further development on `master`)|
  |BranchDetectionHelper|name=(unchanged)||name=(empty)|(merged from `release`)|name=2021.x.y-RC|(merged from `release`)|name=2021.x.y|(merged from `release`))|(unchanged)|(unchanged)|(unchanged)|(unchanged)|
  |changelog bugfix|(empty)||(empty)|(empty)|(empty)|(empty)|(empty)|(empty)|(extended by further development on `release`)|(merged from `release`)|(extended by further development on `release` and preceded with a version number)|(merged from `release`)|

  Notice: "Emptying a changelog" actually means "delete everything and insert an empty line after that" - this avoids a problem with Crowdin not updating/resetting translations for an empty changelog file.