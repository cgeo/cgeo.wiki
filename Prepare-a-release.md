There exist two kinds of releases: bugfix releases, with no new features, and plain releases, with new features, refactorings, etc.

## Preparing for a feature release

In fact, all releases are cut from the `release` branch. When we want to do a feature-full release, we first fast-forward the `release` branch to the head of the `master` branch. Note that since `release` is always merged back into `master`, we have a guarantee that merging `master` into `release` will result into a fast-forward operation.

Additionally, after merging `master` into `release`, the content of `changelog_master.xml` must be merged into `changelog_release.xml` then reset (all this in the `release` branch).

### Practical example

Let's assume that we want to make a feature release. Before we start, we have:

`changelog_release.xml` contains in both branches:

```
Release 2013.07.01:
  . Bugfix 1
  . Bugfix 2

Release 2013.06.05:
  …
```

and `changelog_master.xml` (which is empty on the `release` branch) contains, in `master`:

```
Next feature release:
  . Feature a
  . Feature b
  . Bugfix 3
```

Then, after merging `master` into `release`, one would edit both files on the `release` branch so that they contain:

`changelog_release.xml`


```
Release 2013.07.15:
  . Feature a
  . Feature b
  . Bugfix 3

Release 2013.07.01:
  . Bugfix 1
  . Bugfix 2

Release 2013.06.05:
  …
```

and `changelog_master.xml` will contain nothing. This is expected, as this file must always be empty in the `release` branch.

Then later, those files will be copied back into `master` during the next merge from `release` to `master`. This corresponds to the reality: no change is present in `master` at this time, as we just did a feature release.

## Doing a release

Before doing a release, we have to ensure that:

* the developers are ok with it, as they may be aware of some lingering issues that don't show during the tests but may become problematic on the field;
* the Q&A team is ok with it, as they may have started to document oddities or critical bugs that developers are not yet aware of;
* the tests are all green.

Once those conditions are met, the various steps need to be done:

1. The release notes (in `changelog_release.xml`) must be updated by the Q&A team, from the output of `git shortlog --no-merges previoustag..release` where `previoustag` is the tag of the latest released version.
2. The version information must be updated in `AndroidManifest.xml`.
3. [optional] A RC build may be started and distributed to beta testers. Return to step 1 or 2 after this phase.
4. Tag the code used for the release version with a name like `market_20130605`. This corresponds to release whose version name is `2013.06.05` and version code is `20130605`.
