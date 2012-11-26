# Splunk Java SDK Release Instructions

These are instructions on the various steps necessary to cut out a new
release of the Splunk Java SDK. Even though the instructions are public,
these steps are only meant to be taken by the SDK maintainers.

### Prerequisites

This assumes that you've done all the testing, all the relevant branches are
in their correct state, etc. Here is a (**incomplete**) list:

-	Release is waiting in `release/*` branch.
-	You've run all the tests, and everything passes.
-	Other stuff that you know you should do :)

In general, all the following work should be done in the `release/*` branch.

### Update Version Number

To update the version number, you need to update the `version.number`
property in the `build.xml` file in the root directory.
Additionally the `User-Agent` field of the `HttpService` class should be updated.

Our version number policy is not set in stone. In general, minor releases
should be single point (0.1.0 to 0.1.1), major releases should be double
point increments (0.1.1 to 0.2.0) and milestones should probably have
arbitrarily large increments (0.2.0 to 0.5.0 for preview -> beta).

### Update Changelog

Once you've chosen a new version number, you need to add a new entry to
the changelog. Our changelog is in the `CHANGELOG.md` file in the root
directory. You will need to:

1.	Add a new entry for the version you are just releasing.
2. 	Put information about which bugs were resolved, features were added,
	etc. Please err on the side of verbosity here.

Do not delete old changelog entries.

### Merge into `master`

Once you've done updating the version, changelog, etc, you can merge your
change back to `master`.

### Update Javadocs in the `gh-pages` branch

1.	Build the Javadocs by typing `ant javadoc`
2.      Checkout the `gh-pages` branch
3.      Copy the javadocs from `./dist/docs` to `./docs/{version}` where
        {version} is the version number of the release
4.      Commit and push   

The updated Javadocs will now be available at 
http://splunk.github.com/splunk-sdk-java/docs/{version}

### Add a tag 

The new release is now in the `master` branch. You need to add a tag that
is the same as the version number you chose above.

### Announce!

Hurrah, the new release is basically done! You can now announce it on the
following channels:

-	Twitter (@splunkdev, maybe @splunk)
-	Google Groups (splunkdev)
- 	Dev Portal (http://dev.splunk.com)
- 	Dev Blog (http://blogs.splunk.com/dev)