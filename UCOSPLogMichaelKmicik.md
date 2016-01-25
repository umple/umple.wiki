Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Date

### Jan 17, 2016
This will be an admittedly uneventful log entry, as I was unable to accomplish as much as I would've hoped. After last weekend's code sprint, I spent much of the week recovering from the flu and playing catch up in my other classes. I was however able to spare a few hours during the week to try and close issue 656, however this has proven to be trickier than I expected. I have been encountering several roadblocks, most of which can be attributed to not having a thorough enough understanding of the cruise.umple project. In particular, the location where the warning is generated and where the additional method is being pruned from the token list are not in similar locations, and as such I am having trouble tracking down the location of the latter. I am confident however, that by consulting with Vahdat about my concerns in the next day or two, I can finally close this issue and move on to bigger fish. I will make a point of discussing this issue with Vahdat over Skype or email early this week.

### Jan 17, 2016
####Code Spring Day 3
The last day of the code sprint was spent trying to wrap things up and close the final issue I was working on. I was able to make progress on issue #656, however after consulting with Vahdat, it was discovered that there were extra cases that were not originally accounted for. In particular, although the original warning message has been suppressed, it the compiler still will not generate the desired Umple code. This will take some more digging to track down why this is not happening. As it was a short day, I did not have time to close this issue, and will likely be addresses later this week.

### Jan 16, 2016
####Code Spring Day 2
Today, I finished testing the patch from the day before, committed my changes and submitted a pull request. This pull request was accepted and my changes were merged into the master branch later in the day. After this, I self assigned myself issue #656 and began tracking down the location of the issue. As before, it took a little bit of time to locate the source of the issue and to propose a solution. There was a bit of confusion as to the expected functionality of the compiler after the patch, which was cleared up by Vahdat. Since Umple explicitly states in its documentation that a state machine cannot have 2 events with the same name, I needed to be clear that what I was doing was within the scope of the issue. As such, I would suggest changing this issue from a bug-fix to an enhancement.

Initially, the issue seems to arise from the fact that any two events are considered to be duplicate if they share the same name. My patch takes into account the entire parameter list when making the comparison and ignores functions with different arguments. I wasn't able to commit and create a pull request as I havn't yet accounted for all edge cases and tested the patch thoroughly enough, I expect I will do this tomorrow morning.

### Jan 15, 2016
####Code Spring Day 1
Today, myself and the rest of the team consulted with Vahdat and had a general discussion concerning the Umple project.

I assigned issue #516 to myself and began work on it this morning. It took me a little while to track down where exactly the issue was being generated and a little while to figure out a stable fix. Vahdat provided assistance by providing a high-level overview of the functionality of the cruise.umple project. The fix itself was quite trivial, the majority of the time spent on the issue was tracking down the location and ensuring that the patch did not interfere with other functionality. This patch was checked in early the next morning as I wasn't quite done testing the patch. At first, I was naively trying to test the private method that I had altered and I got hung up trying to use Java reflection as a means to do this. Eventually, I realized that it would be more useful to test the entire patch as a whole by writing same Umple files and ensure that the parser behaved as expected.

The day was extremely useful in general as I feel like I have a much better understanding of the cruise.umple project and how it functions. This is going to make it far easier and more efficient to commit patches and bug fixes to non-trivial issues in the future.

### Jan 11, 2016
I managed to fix the issue regarding the Umple online development environment outlined in my Jan. 11 post, which failed to generate Umple code successfully. I noticed that Shikib ran into the same issue and followed his same steps:
"Running ant -DshouldPackageUmpleOnline=true -Dmyenv=local -f build.umple.xml packageUmpleonline, which gives UmpleOnline access to the Umple jar files, fixed this issue and I'm able to use my locally hosted UmpleOnline with all of its features." Big ups to Shikib for noting this fix in his log.
I also confirmed that I am able to use the command line tools to generate native Java code from Umple code. Using an example supplied on the web application, I was able to generate the expected .java files without error. Except for the outstanding issue with the Eclipse environment, this concludes the setup of my development environment.
Next, I intend to find an outstanding issue with which to begin working on before the upcoming code sprint on January 15. 

### Jan 10, 2016
I made a fork of the master repository and began to set up my development environment on my machine. I'm running Mac OS, which made the setup quite easy. I was able to get the code to build successfully, and pass all test cases. The only major hiccups that I ran into was when trying to the Eclipse environment setup. For unknown reasons, I was unable to remove all of the errors from all projects, which in turn did not allow me to compile the code. Due to time constraints, I was not able to narrow down the problem just yet, I will revisit this in the future if needed. I wasn't planning on using Eclipse anyways, so this may be unnecessary anyways. I also tested and ran a local version of the web app on my browser, which appeared to function as expected. All of the UI tools function as expected, however there appears to be a problem with the code generation, which I am currently working to fix. In the meantime, I intend to familiarize myself with the code base in depth, as well as begin on an outstanding issue after I fix the aforementioned issues.

### Jan 8, 2016
I began by experimenting with the Umple web app in order to get familiarized with the application. I played around with several of the supplied examples and created some of my own. I used the UML modeller interface as well as wrote Umple code in the textual input window. Next, I read the repository Wiki page and read through the Umple user manual. I covered what I considered to be the most pertinent categories, however the documentation is extensive and I intend to continue reading it throughout the week.