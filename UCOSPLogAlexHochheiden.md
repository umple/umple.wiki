Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Date

###September 14th - September 20th, 2016
Following the first teleconference I set up the development environment, as instructed by Vahdat and Timothy. I followed the wiki step-by-step instructions and had no issues successfully completing a command line build. (One thing to note is that during the second teleconference, Vahdat and Timothy mentioned that you must search the console output of the build for "fail", if zero results are found, then the build succeeded, this is not mentioned anywhere on the wiki, there is no mention anywhere that the "success" output from the command line build cannot be trusted)

I skipped setting up a local Umple Online, but I did continue setting it up in Eclipse. Everything went smoothly following the wiki until Step 3e. I'm not sure how to compile the Master.ump file, I simply pressed F5 after cleaning then continued with the steps. Running the tests then resulted in several thousand errors. I mentioned this to Vahdat during the second teleconference and he said that I should restart Eclipse, do a command line build, then rerun the unit tests. (This worked, but this isn't mentioned anywhere on the wiki either) After doing that, all the tests passed, but a few test cases were skipped. (I'm unsure if this is expected or not)

###September 7th - September 13th, 2016
I started off by reading through some of the documentation on the wiki and browsing through the source code to get an understanding of how it all works. I then moved on to Umple Online and played around with the samples provided, as well as making a few basic ones of my own. I also briefly looked through the issue list, applying various filters just to get a feel for what sort of tasks need to be taken care of.