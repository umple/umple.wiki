**FIXME** **REVIEW**

1) Before you start working, "svn up"

2) Run all existing tests - they should all pass.
  * If not, see if there are local issue (i.e. not using the latest version of umple internally, a "refresh" F5 issue with Eclipse, etc)
  * If still failing "and" the fix is easy, make the fix, commit it and then notify the team (looking at the logs will show you the last persons that have committed, but you cannot assume the last to commit was the person that introduced the issue)

3) Create an issue for the work you are planning to do, or edit an existing issue to include your design for your work, and also to assign the issue to yourself. If the issue is non-trivial, discuss it on the umple-dev group before going further.

4) Write test cases (that will initially fail) for the expected results of your work

5) Write code to implement your change

6) Make sure your test cases no longer fail

7) When ready to commit, "svn up" again and merge any changes

8) Run all tests yet again

9) [Create a patch](CreatingAndApplyingPatches.md) for your work and post it on the issue page for the
change, and also ask people to do a code review via Umple-dev.

See also [ContributionProcessToUmple](ContributionProcessToUmple.md) for a list of best practices to follow when following the above stems.

10) Iterate the above as needed.

11) If you are a committer, then commit "everything" required to keep the repository in a valid state.  [TortoiseSVN](http://tortoisesvn.tigris.org/) works great for Windows and [SyncroSVNClient](http://www.syncrosvnclient.com/) for Mac. See [CommitterResponsibilities](CommitterResponsibilities.md) for details.

If your environment gets messed up, see the following: [AvoidingMessInDevelopmentEnvironment](AvoidingMessInDevelopmentEnvironment.md)