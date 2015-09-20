# DO NOT FOLLOW THIS
This page exists only temporarily until we can fix all dead links.
It needs to be changed to talk about working with pull requests.

**FIXME**

# Working with patches

Committers should thoroughly test their changes, and then may commit them. [Instructions for committers are in a separate page](CommitterResponsibilities.md)

However, if you are not a committer, then you will need to create a patch, as described below.

First, you must do 'svn add' for all files that are added, otherwise they will not become part of the patch.

Then you must do a 'full build' to make sure your patched version of Umple properly compiles Umple and runs all tests ant -Dmyenv=local

Assuming there are no errors (look closely, don't just rely on "BUILD SUCCESSFUL", to create a patch, go to the umple trunk directory in your svn working copy and issue

```
svn diff -x --ignore-eol-style > ~/patch-YOURNAME-ISSUENUM-DESCRIPTION.diff
```

Where NAME would be your last name, ISSUENUM would be the number of the issue the patch addresses, and DECRIPTION is a couple of words giving a hint about what the patch is doing. If you have to submit updates

You can also put filename arguments after the keyword diff in this command to just select specific files.

# Tips for what to include when creating a patch

* Avoid sending in code in src-gen-umple or code you have modified for other reasons that does not relate to the patch.
* Other than that, make sure you send in all the files that have changed. You will need to do svn add first on any files you have created.
* Make sure you include your name and describe the purpose of the patch in name of the patch file.
* Make sure your patch contains all needed tests. See [UmpleArchitectureTestingView](UmpleArchitectureTestingView.md) for a guide to the kinds of tests that should be present.
* Try to make your patches 'atomic'. By this, we mean that the patch will solve a single problem and can stand alone. But don't send a patch that solves one problem while introducing another. Make sure the patch also solves any problems it would otherwise introduce.
* Add the patch as an attachment to the issue you are responding to. And if there is no issue, then add an issue first. Also send the patch to Dr. Lethbridge or another committer who has agreed to be responsible for your patch, by email.
* It is permissible to make a patch containing several individual diff files. For example, you might find it easiest to do this if you have to submit files from several different directories, Make sure the files are named and described, so a committer knows to apply all of them at once.

After you have submitted your patch, you may find it easiest to 'revert' the files you have changed and wait for the patch to be processed and appear in a subversion update. Feel free to prompt the committers if you don't see any response in a few days. Use umple-dev to do this.

Until you are used to submitting patches, check out a completely separate working directory to be used for applying patches. Apply your patch to that before submitting it, then do svn revert . on the patch test directory. Remember to do svn update on this directory whenever the system changes.

## Applying a patch

To apply a patch file, go to the root of your hierarchy (i.e. the trunk of the umple svn tree) and issue:

```
patch -p0 -i ~/FILENAME.diff
```

You will do this to test your patch, to test somebody else's patch, or if you are preparing to commit a patch.

**Hint 1**: It is wise to verify a patch to see if it parses correctly before applying it, then add --dry-run as follows:

```
patch -p0 --dry-run -i ~/FILENAME.diff
```

**Hint 2**: It is essential to check out a fresh copy of the repository before applying someone else's patch, so that you don't mix up their files with yours. It is suggested that you do this outside of Eclipse and use a svn tool to look at the files.

**Hint 3**: When patching a file using a file that was created on one architecture (e.g. Windows), but you are using another architecture (e.g. Mac) you may find patching fails due to 'line end' mismatches. The solution is to open the failing 'hunks' in a text editor that supports changing of line end format (e.g. from CRLF to LF) , and change the line end to the native character(s) on your machine. The instructions above to use '--ignore-eol-style' will prevent this, but the person sending the patch has to have used that option.

You may occasionally get an error, where the patch command can't apply a diff and manual intervention is required to resolve ambiguities.

If you receive a HUNK FAILED error when applying a patch, try the following

  * Add the --ignore-whitespace option to the above command
  * Convert the files to be patched into Unix line end format if they are in Windows (CRLF) format


## Committing a patch

See [CommitterResponsibilities](CommitterResponsibilities.md) for more detail.

As with any change, do a code review of the patch and also build and test the system. Reject any patches that have poor code, inadequate tests, etc. and reply to the person sending the patch with details of the problems. Then just revert your repository as you await resubmission.

Before committing a patch, in addition to testing, you must **svn add any new files that are part of the patch**. This is critical, otherwise you won't' commit everything that needs committing.

When you do commit **commit any generated files too**. The original patch doesn't have the generated files, because this makes it hard to read the original code changes. However the commit should have them. We commit some generated files so that when people do svn update their system is in a consistent state.

When committing put the issue number and the original author's name in the commit message.

## More help

[Here is a good website discussing this topic](http://ariejan.net/2007/07/03/how-to-create-and-apply-a-patch-with-subversion/)