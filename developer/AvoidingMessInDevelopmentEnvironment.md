# Avoiding Messes in Development Environments

## Introduction

One of the biggest issues for new contributors to Umple is to keep their development environment 'clean' so
they can build properly and create proper patches or commits. Following the tips on this page will help you learn to become a productive developer faster.

## Things NOT to do

* DO NOT move or copy directories in your working set (checkout from svn) from one place to another. If you do this you will be inadvertently moving copying hidden files that will result in corruption. Instead use svn mv to move items.

* DO NOT add manifest files, .git files to a commit.

* DO NOT rely on a 'SUCCESS' message after a build. Aways check the QA page to see if there are errors or failures.


## Things you SHOULD do in normal situations

* DO build on the command line if you see error messages in Eclipse.

**FIXME**
* DO svn update regularly. It is often easy to forget but it is critical to merge all changes made by others. When you do svn update watch closely and make sure there are no conflicts or other errors; if there are you will need to resolve them.

* DO delete unneeded working files that would litter your workspace

* DO a full build after every `git pull` to make sure that you are now working with the latest version of the compiler. Use the command to rebuild 'ant -Dmyenv=local'

* DO always work in a branch 

+ DO run `ant -f build.umple.xml -Dmyenv=local codegen` if you change any jet tempates.

+ DO include the changed jet templates and the code generated from them in any patch.

+ DO include the changed files in `src/` as well as the changed generated files in `src-gen-umple/`, `src-gen-jet/`, etc. in any commit. 

**FIXME**
+ DO follow correct patch-creation procedures as discussed in [CreatingAndApplyingPatches](CreatingAndApplyingPatches.md)

+ DO be extra careful to follow all steps in setting up Eclipse very precisely (be careful to ensure you have use modeling tools version of Eclipse) 

## Things to do to recover if your environment gets messed up

**FIXME**

If you have made some changes that you don't want to lose, create a patch first to 'back them up'. See [CreatingAndApplyingPatches](CreatingAndApplyingPatches.md). Make sure the patch you create just has the files you know you have changed and care about.

After each of the following steps, see if your environment is now clean.

* Try restoring your compiler to the most recent official build. Copy the most recent jars from the 'releases' directory and replace those in the dist directory that you may have build with errors in them. For example copy releases/umple\_1.xx.x.xxxx.jar to dist/umple.jar

  * Do a full build `ant -Dmyenv=local` (repeat this after any of the following steps, as needed)

  * Do svn status to see if there are unneeded files that you don't want, e.g. files that have .orig from old convicts that have been resolved.

  * Do a 'svn update' to bring in any recent changes from others. You might be in a situation where this has failed. If svn update reports errors, then you need to resolve them. If it says there are conflicts with changes to your working set or 'an unversioned file exists', you will need to resolve those conflicts by editing the appropriate files, or deleting the file in your directory and letting svn update get you a fresh/new file. Remember. Do a full build after this to see if all is clear

  * Revert your whole working set (or perhaps just a subdirectory of it) using 'svn revert -R .'. You might want to restore the compiler to the most recent build as well at this point. If you do this you should then do a full build to see if your environment is clean, then reapply your 'backup' patch, and then do another full build. If your environment gets messed up again, you know it is the fault of your patch. In that case, study the code in your patch very carefully.