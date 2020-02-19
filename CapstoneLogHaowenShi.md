Each Capstone participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## 2020-02-19

Here are the instructions I use to help people work with git

// After making changes (WHATEVER is each file changed/added)

git add WHATEVER

// Do regular git pulls to bring in other changes that have happened (and merge if neeed)

git pull

// Do a full build if changing Umple code and/or thoroughly test UmpleOnline.

// When changes are ready do what is shown below. The status check is to verify you have added everything
// NEWBRANCH is a meaningful branch name. Ideally it includes the issue number
// DESCRIPTION is a short but meaningful few words about what is being done
// use [ci skip] in the description to skip building in Travis if just readme or man page change

git status
git checkout -b NEWBRANCH
git commit -m 'DESCRIPTION'

git push --set-upstream origin NEWBRANCH

// At this point, go to http://code.umple.org 
// and you should see a message saying that you can create a PR

// To later update the PR (e.g. after fixing tests, or making changes after code review), just do git push from your branch

// After your PR is merged make sure you get out of your now-obsolete branch.

git checkout master
git pull
