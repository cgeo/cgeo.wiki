Every Android app has an internal version code, which is an integer number > 0 and < 2.1E9.

Using this version code, Android decides which version is regarded an update to the installed version: Only installation files having a higher version code than the installed version can be installed as an update. If you try to install a version with a lower version code, you will have to uninstall the currently installed version first.

## Current version code scheme

c:geo uses a **yyyymmddX** version code, generally following along those line:

|build type|version code info|
|---|---|
|regular release|yyyymmdd is the build date, X typically has value 2|
|release candidate|yyyymmdd is the build date, X typically has value 0|
|nightly version|yyyymmdd is derived from the build date, with yyyy increased by 1, X has the value 9|

This means, we can create all three build types on the same day, and they would get different version codes.

Example for 2026-08-17:

|build type|version code info|
|---|---|
|regular release|202608172|
|release candidate|202608170|
|nightly version|202708179|

## Questions & Answers

- Why do we use different years, and why different values for "X"?

  For builds created on the same day, a nightly version would "win" over a regular release (due to "year + 1" scheme), which  would "win" over a release candidate (due to "X=2" > "X=0", when using default values for "X").

- Why using a "year + 1" scheme for nightlies, wouldn't "X=9" suffice?

  By using a "year + 1" scheme for nightly versions, this prevents a nightly being "upgraded" to a regular release, if the user hasn't updated their nightly installation in the meantime. But if the installed nightly is "too old" (older than a year), the user gets migrated to the next published regular release. This is to prevent very outdated nightly installations, which probably won't work anymore anyway, due to recent website and API changes, which c:geo has to adapt to.

- Haven't you used a "year + 1000" scheme before for nightlies?

  Yes, we did, until introducing this new version code scheme in August 2026. As described in the last paragraph, this is to prevent users using very outdated nightly installations, which typically cause a lot of problems.

- Haven't you used a "yyyymmdd" scheme before, without the extra "X"?

  Yes, we did, but we introduced the extra digit to gain more control over installation order. In the past, we could not deliver a bugfix release during a beta phase reliably without causing havoc (_we tried, and we caused..._). By using the extra digit at the end, we can switch the installation order of beta and bugfix releases manually, if need be. It's an edge case, but sometimes it's truly necessary to publish a bugfix release during a beta phase, eg. when there are breaking changes in relevant API or website areas, which c:geo needs to adapt to immediately.

- Haven't you used a "-1" scheme for release candidates in the past?

  Yes, we did, but it's no longer necessary, due to introduction of the extra "X" digit.
  Using a "-1" also caused the problem, that we could not release a beta and a bugfix update on the same day, which in itself caused trouble (see last paragraph).

- Won't changing the version code scheme cause trouble for the users?

  We do not hope so. As we added an extra digit, all new version codes are higher than the existing ones, therefore the upgrade path should work without trouble. We introduced the new version code with the nightly version of 2026-08-18, and for beta and regular release versions a bit later, so that users of nightly versions had some time to upgrade. Fingers crossed!
