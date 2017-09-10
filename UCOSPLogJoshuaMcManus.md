Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

### 2017-09-09
#### Prep
* Visited http://cruise.eecs.uottawa.ca/umple/ and explored the site, reading into the different features of the software.
* Accessed resources referred to by the wiki's home page: https://github.com/umple/umple/wiki
* Played with the UmpleOnline tool to test my understanding of how the application works

#### Environment Set-up
* I am running Windows on my desktop and laptop, but installed Ubuntu 16.04 LTS as a VM
* Referred to https://github.com/umple/umple/wiki/DevelopmentSetUp for completing the environment set-up
* Many of the tools that are suggested to install are outdated and were not available for installation on my machine, I mostly ignored them and installed the versions that were available to my system (this includes a version of rvm newer than 2.2)
* Ran the build commands but had failures in the 'full build'. This was due to the VM not having permissions writing sym links to a shared folder (I am sharing the development folder with my windows environment), this was fixed by referring to this page: https://serverfault.com/questions/345341/cant-create-symlinks-in-virtualbox-shared-folders and then running VirtualBox as an Admin on Windows
* All builds succeeded once those problems were resolved

#### Eclipse Set-up
* Downloaded and installed the latest version of Eclipse with Modelling Tools then added the Umple plug-in
* Created the project and cleaned/built it
* Ran all tests, but ran into many errors. I backtracked my work and executed all of the build commands again then reran the tests with full success.

#### Other Notes
I had spent a fair amount of time over a few days trying to get this all set up, though most of the issues stemmed from running a VM (setting up shared folders, permissions, etc.). I will see how the project progresses, though I may suggest future students in a similar position to just dual-boot instead as computing power will be limited within the VM. 
As mentioned above, I did not bother installing outdated versions defined in the instructions, and since everything built successfully and passed tests I am assuming that it should not be a problem, but I will update this section if it becomes an issue when development begins.