# Release instructions

## Beta releases (2.0.0-beta-X)

1. Edit or create `Sapelli/CollectorAndroid/beta-notes.txt` to list changes since last beta release
2. Run in Sapelli root folder: `upgrade 2.0.0-beta-X`
3. Commit to git (message: _Released test build v2.0.0-beta-X_ + contents of `beta-notes.txt`)
4. Tag that commit with tag _v2.0.0-beta-X_
5. Run in Sapelli/CollectorAndroid: `beta-distribute` (this does a full release build and uploads the APK to crashlytics)
6. Invite testers to the new beta on Fabric Beta
7. Push to github, including tags
8. Create a new release on github based on the _v2.0.0-beta-X_ tag and attach the apk to it (take it from your local mvn repository: `~/.m2/repository/uk/ac/ucl/excites/sapelli-collector-android/2.0.0-beta-X/sapelli-collector-android-2.0.0-beta-X-release.apk`)
9. Release the same APK file on Google Play
10. Run in Sapelli root folder: `upgrade 2.0.0-SNAPSHOT` (!!!)
11. Commit to git (message: _Changed version to 2.0.0-SNAPSHOT to open development of v2.0.0-beta-X+1_)
12. Push to github

## Version increases (e.g. 2.0.0 -> 2.0.1)

TODO