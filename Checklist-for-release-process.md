The following is a checklist to be used during the release process.
It is mainly summarizing what is described on the [Prepare a release](https://github.com/cgeo/cgeo/wiki/Prepare-a-release) page of our Wiki with some additional steps (e.g. posting to social media).

Maintaining this sequence should consider all dependencies (e.g. Publish on Github needed before publish to fdroid can be done).

It can be used as a template to be inserted into a "Next release" issue on Github.

## Release checklist for full release:

- [ ] Check/Import incoming Translations from Crowdin
- [ ] Check/Insert correct version name as headline in ```changelog-release.xml```
- [ ] Build release on CI server
- [ ] Perform smoke test with resulting ```cgeo-release.apk``` before continuing
- [ ] Upload and publish ```cgeo-release.apk``` to Google Play
- [ ] Tag the release on Github
- [ ] Publish the release on Github including upload of ```cgeo-release.apk``` to Github
- [ ] Publish release on F-Droid 
- [ ] Rename/Create milestones on Github
- [ ] Trigger notification to status.cgeo.org via CI server once the release is available on Google Play
- [ ] Post release info to Facebook 
- [ ] Post release info to G+ 
- [ ] Post release info to Twitter (via @SammysHP)

## Release checklist for staged release:

- [ ] Check/Import incoming Translations from Crowdin
- [ ] Check/Insert correct version name as headline in ```changelog-release.xml```
- [ ] Build release on CI server
- [ ] Perform smoke test with resulting ```cgeo-release.apk``` before continuing
- [ ] Upload and publish ```cgeo-release.apk``` to Google Play to xx% of users (staged release)
- [ ] Tag the release on Github
- [ ] Publish the release on Github including upload of ```cgeo-release.apk``` to Github
- [ ] Rename/Create milestones on Github
- [ ] Regularly check Google Play crash reports, support mail, etc. and react accordingly
- [ ] Go/NoGo decision

In case of Go:
- [ ] Increase publish percentage to 100%
- [ ] Publish release on F-Droid 
- [ ] Trigger notification to status.cgeo.org via CI server a few hours after increasing the publish percentage
- [ ] Post release info to Facebook 
- [ ] Post release info to G+ 
- [ ] Post release info to Twitter (via @SammysHP)

In case of NoGo:
- [ ] Stop publish on Google Play
- [ ] Insert comment to release page on Github, that the release was stopped
- [ ] Restart release process with fixed version