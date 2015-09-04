Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## September 4 2015
Going through the [development set up](https://github.com/umple/umple/wiki/DevelopmentSetUp) on a Macbook Pro OSX Yosemite I had a few issues: 
* The file structure of Eclipse Mars didn't seem to have a plugins folder for the Umple-Epclipse plugin, so I installed Eclipse Kepler which worked.
* Though I may have missed the step, I couldn't build  `ant -Dmyenv=local` because of the missing  `umple.jar` file in  `umple/dist/`. However, downloading it and adding it to that folder worked.
