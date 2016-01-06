Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Date

### Jan 4, 2016

Day 1 of the UCOSP term. I've read up some of the Metamodel for the Umple project. Unsurprisingly, it is *very* extensive. I'll definitely continue reading it into the week.

### Dec 31, 2015

I've locally cloned the Umple repository in anticipation of the upcoming UCOSP term. Using JDK8 and Ant, Umple built without a hitch and I've added the helper binaries (in the dev-tools directory) to my PATH. A small test compile of an .ump file returned some java code, which then successfully compiled to .class files. I've opted out of setting up an IDE for this project as I prefer to work with ViM and command-line tools for speed.

I tested some of what Umple could do by very slightly "Umplifying" a side project for fun that I've been working on. I'm really into the approach that Umple takes with code generation - it's designed as a sort-of replacement for code, as it is not recommended to edit the generated code even if it's not been compiled to a binary. I'm considering porting more of that side project to Umple in my spare time. A video game in UML would be a sight to behold indeed.