The localization (adaptation to different languages and countries) of strings in cgeo is done through [a project on the Crowdin platform](https://crowdin.com/project/cgeo). Anyone can participate and propose translations, and appointed members for specific languages as well as administrators can approve them for inclusion.

## Source of the strings

The source of the translations is the English default version present in file `res/values/strings.xml` of every application (`main`, `cgeo-calendar`, etc.). If you make a change to a string in such a file, it will invalidate the version of the string in every language after the next Crowdin import/export step. In the meantime, the old version may be wrongly used, so it is important not to make a semantic change that would render the translations inconsistent.

## Branches

Translations are imported to Crowdin from the `master` branch in order to get the newest version of every strings. They are exported from Crowdin into the `release` branch in order to get the newest translation fixes.

Because of this process, it is important that strings no longer used in the `master` branch are not removed immediately from the `res/values/strings.xml` file. Instead, they should be put into a section marked as

```
<!-- To be removed after the next feature release -->
```

This way, those strings used in `release` will peacefully coexist with those used in `master`.

## Utilities for the administrators

Some utilities in the repository allow administrators to manage file transfers with the Crowdin plateform.

### Sending new or updated strings to Crowdin

While on the `master` branch, `crowdin/update` will update the master strings to Crowdin.

### Receiving updates from Crowdin

While on the `master` branch, `crowdin/download` will download the translated strings from Crowdin. **Usually, this is not what we want to do, as strings should be imported on the `release` branch instead.**

To import strings onto the `release` branch, one should use `crowdin/download release` while on the `release` branch.

Importing strings will create or update a new local branch named `crowdin_translations` as well as a remote branch of the same name in `origin`. A pull request (or a direct merge) can be used to get the strings into the `release` (or, rarely, `master`) branch.