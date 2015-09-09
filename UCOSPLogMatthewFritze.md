Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## September 8 2015
I have been unable to build umple.cruise in eclipse after following the steps on the [development set up](https://github.com/umple/umple/wiki/DevelopmentSetUp). After finishing step 3b, I get 12000 errors, which start with `'<>' operator is not allowed for source level below 1.7`. My eclipse version was targeting 1.4, and it would not support 1.8 without additional plugins (which were subsequently installed). Though Eclipse Mars has support far Java 8 on a new install, I was unable to install the Umple Plugin, so I'm staying with Eclipse Kepler.

I have read through the Umple Best Practices, the Vision and other wiki pages. I have looked at different umple online examples, and made [this one](http://cruise.site.uottawa.ca/umpleonline/umple.php?model=150909703054). 

	
## September 4 2015
Going through the [development set up](https://github.com/umple/umple/wiki/DevelopmentSetUp) on a Macbook Pro OSX Yosemite I had a few issues: 
* The file structure of Eclipse Mars didn't seem to have a plugins folder for the Umple-Epclipse plugin, so I installed Eclipse Kepler which worked.
* Though I may have missed the step, I couldn't build  `ant -Dmyenv=local` because of the missing  `umple.jar` file in  `umple/dist/`. However, downloading it and adding it to that folder worked.
