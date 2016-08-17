All releases are to be off of the master branch.

1. When you are ready to stage a release you should:
  1. Double check that everything for the release has been merged into master. Delete any feature branches that are merged.
  1. Run `bumpversion` to increment the version number. This will create a new git tag for the release. The tag should look like `v0.3.15` and match the version number of the release.
  1. Push the new tag to Github.
1. Travis will build the application and push it to the Releases page on Github.
  1. The release will be marked as a pre-release
1. Announce in the #releases slack channel that a pre-release is available for testing.
1. Run some manual checks on the pre-release
  1. TODO: come up with a checklist for this.  There should be a set of checks that get run for every release, in addition to checking that the new features work.
1. Remove the pre-release mark when you are happy with the checks.