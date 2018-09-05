
### The automation information has moved to our [shared-docs](https://github.com/mozilla-mobile/shared-docs/blob/master/docker_guide.md).

# Focus specific documentation

### Resources
* [Travis build log for Focus/Klar](https://travis-ci.org/mozilla-mobile/focus-android)
* [Travis configuration in repo](https://github.com/mozilla-mobile/focus-android/blob/master/.travis.yml)

### ⚙️ In progress: Screenshots

Taking screenshots is a long running progress. On taskcluster we can run this automatically and for multiple locales in parallel.

We are using **fastlane *screengrab*** to take screenshots of the app in different locales. Screengrab will run a subset of UI tests that include screenshot commands. The tool will take care of changing the locale, re-running the tests and generating a HTML page containing all screenshots.

* [Screengrab docs](https://docs.fastlane.tools/actions/screengrab/)

For automating the screenshot process our plan is to run screengrab on taskcluster using an emulator. After that we upload the screenshots to a S3 bucket that can be accessed from a static URL.

On taskcluster we execute our [schedule-screenshots.py](https://github.com/mozilla-mobile/focus-android/blob/master/tools/taskcluster/schedule-screenshots.py) script. This script will generate multiple child screenshot tasks for a subset of locales (~5 locales per task). This allows us to parallelize the work. Previously in our tests a single task required about 5 hours to run the test suite for all locales.

A screenshot child task will execute [take-screenshots.sh](https://github.com/mozilla-mobile/focus-android/blob/master/tools/taskcluster/take-screenshots.sh) which will spin up an emulator and run screengrab.

We haven't implemented a taskcluster hook for taking screenshots yet. So far we have been testing this from a pull request with modified taskcluster configuration:
https://github.com/mozilla-mobile/focus-android/pull/1719/files

Some problems we are facing:
* On taskcluster (or more precisely: in Docker) we are running ARM emulators without hardware acceleration. They are pretty slow and have been making tests unreliably because of timing issues. See #1367 for example.
* Our emulator has to run with "-gpu off". With that screengrab can't use uiautomator to take screenshots. We wrote a workaround implementation that will execute screencap  (Don't get confused: screengrab <-> screencap) from the host system: [screencap-server.py](https://github.com/mozilla-mobile/focus-android/blob/master/tools/taskcluster/screencap-server.py)

To investigate:
* Can we run the emulator with hardware acceleration? Some research seems to indicate that Docker needs to have access to the KVM of the host machine. This might require a special type of taskcluster worker. If this (hardware accelerated emulator inside Docker) can be verified locally then we can ask the taskcluster team to help us with setting that up.
* Can we stabilize our current set of UI tests with the current setup? The task itself does not need to be fast. Screenshots need to be generated infrequently.
* Currently we use an API 21 (Android 5.0) emulator in automation. Are our tests more reliable on a newer version? Note that this might require updating the Docker image. By default we only install the API 21 runtime.
* How should we upload to S3? For builds [beetmover](https://github.com/mozilla-releng/beetmoverscript/) is used. But this will require a ChainOfTrust again. Could we upload from the screenshot task itself? Is this a security risk?
* What S3 bucket (and URL) should we use? We need a setup similar to archive.mozilla.org. However archive.mozilla.org itself might not be suitable as we only want to save the last state of screenshots somewhere. Cloud services might have an opinion on that. See [bug 1402804](https://bugzilla.mozilla.org/show_bug.cgi?id=1402804) for a related request.