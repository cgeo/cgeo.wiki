The localization (adaptation to different languages and countries) of strings in cgeo is done through [a project on the Crowdin platform](https://crowdin.com/project/cgeo). Anyone can participate and propose translations, and appointed members for specific languages as well as administrators can approve them for inclusion.

## Source of the strings

The source of the translations is the English default version present in file `res/values/strings.xml` of every application (`main`, `cgeo-calendar`, etc.). If you make a change to a string in such a file, it will invalidate the version of the string in every language after the next Crowdin import/export step. In the meantime, the old version may be wrongly used, so it is important not to make a semantic change that would render the translations inconsistent.

## Branches

We use the Crowdin branch feature to separate translations for release and master.

## Utilities for the administrators

Some utilities in the repository allow administrators to manage file transfers with the Crowdin platform.

### Sending new or updated strings to Crowdin

While on the `release` branch, `crowdin/update` will update the release strings to Crowdin.
While on the `master` branch, `crowdin/update` will update the master and global strings to Crowdin.

### Receiving updates from Crowdin

While on the `release` branch, `crowdin/download` will download the translated strings from the `release` branch on Crowdin, while on other branches they are downloaded from `master`.

In both cases, the default behaviour is to just create a local commit, to be scrutinized locally and then pushed as normal. with the optional parameter `pr`, importing strings will create or update a new local branch named `crowdin_translations` as well as a remote branch of the same name in `origin`. Based on this branch, a pull request on github is than created.