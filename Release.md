# Splunk Java SDK Release Instructions

These are instructions on the various steps necessary to cut out a new
release of the Splunk Java SDK. Even though the instructions are public,
these steps are only meant to be taken by the SDK maintainers.

### Prerequisites

* Run test suite on full supported test matrix.
* Update changelog.

### Release Steps

* Create release branch off of develop (`release/1.0`).
* Update the version number:
    * Update the `version.number` property in the `build.xml`
      file in the root directory.
    * Update the `User-Agent` field of the `HttpService` class.
* Make sure the version number change didn't break anything:
    * Install the SDK in a clean VM.
    * Run test suite.
    * Run the SDK examples.
* Update the `gh-pages` branch: **(TODO: Check these steps...)**
    1. Build the Javadocs by typing `ant javadoc`.
    2. Checkout the `gh-pages` branch.
    3. Copy the javadocs from `./dist/docs` to `./docs/1.0`.
    4. Commit and push.
    5. Check that the docs are available at:
       http://splunk.github.com/splunk-sdk-java/docs/1.0
* Merge to `master` locally. Ensure the commit message is "Release 1.0".
    * `git checkout master`
    * `git merge --no-ff -m "Release 1.0" release/1.0`
* Tag the above commit as `1.0`.
    * `git tag 1.0`
* Push the `master` and the `1.0` tag to GitHub.
    * `git push origin master`
    * `git push --tags`
* Upload a new JAR to GitHub Downloads tab:
    * `ant dist`
    * Rename `dist/splunk.jar` to `dist/splunk-1.0.jar`
    * Go to: https://github.com/splunk/splunk-sdk-java/downloads
    * Click "Choose a new file" and select the JAR.
    * Enter "Release 1.0" for the description.
    * Press "Start Upload".
    * Make sure the JAR appears on the downloads page.
    * Download the JAR and make sure the checksum matches the original file.
* Delete the release branch:
    * `git push origin :release/1.0`
    * `git branch -d release/1.0`
* Hand off to marketing to announce. See next section.

### Announce!

Hurrah, the new release is basically done! You can now announce it on the
following channels:

* Twitter (@splunkdev, maybe @splunk)
* Google Groups (splunkdev)
* Dev Portal (http://dev.splunk.com)
* Dev Blog (http://blogs.splunk.com/dev)
