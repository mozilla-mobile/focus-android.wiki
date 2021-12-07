## Release Steps
1. Bump the `versionName` field in the `app/build.gradle` file to the appropriate version.
2. Draft a new release and ensure the tag follows the format `v[version_number]` (e.g. v8.11.0).
3. The title has the format `Focus / Klar - [tag]` (e.g. Focus / Klar - v8.11.0)
    - You can look at the previous releases for an idea.
4. Publish the release when you are ready.
5. Click on the newly created tag, and find the CI builds that are triggered on the last commit.
    - This can mostly be found from hovering over the green dot or red cross next to the last commit as see in [this image](https://user-images.githubusercontent.com/1370580/101941330-d397ea80-3bb5-11eb-92db-3532bf1628b8.png). 
6. The "FirefoxCI (release)" task will run and upload the APKs to Google Play.
7. When the "(Focus for Android) Signing task" is complete, we take the signed APKs from there and upload them to the Github release (see prior releases for naming convention).

## Android Components/GeckoView upgrade

GeckoView is now updated through Android Components. On how to create a pre-release version bump, see [this example pull request](https://github.com/mozilla-mobile/focus-android/pull/6011/files).