Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Date
###January 11th

- Build
  - rvm package by ubuntu is broken, follow this link you will be able to re-install rvm: https://stackoverflow.com/a/9056395/497756
  - to use rvm 2.2, you need to install "rvm install ruby-2.2.6"
  - however, I cannot build by using 2.2, instead, 2.3 works.
  - all build success after reinstall rvm
  - umpleOnline setup successful.
  - one error showed in cruise.umple.nebula/src/cruise.umple.core/Generator.java: "The import cruise.umple.cpp.gen cannot be resolved"
  - did the same steps and was successful on my Ubuntu virtualbox of windows 10 machine(simply because my windows machine is better). I used ubuntu-14.04.5-desktop-amd64 this time, a newer version.


###January 6th

- Reading
  - read logs from former groups of students to have a brief idea of the process
  - read user manual
  - tried some of the examples in umpleOnline

- Setup: https://github.com/umple/umple/wiki/DevelopmentSetUp
  - Tried to follow the instruction to set up the environment using Ubuntu 16.04.1 LTS, got many errors on Step 1 because of php, rvm.
  - Downgrade the system to Ubuntu 12.04.5 LTS, Step 1 worked fine except for this command: "rvm use 2.2" (unknown ruby interpreter version: 2.2)
  - I ignored the previous error and keep working on step 2. The first two builds were successful, and the build failed when I run "ant -Dmyenv=local":  
error: /home/chang/Documents/umple/build/build.testbed.xml:212: Execute failed: java.io.IOException: Cannot run                    program "rake" (in directory "/home/chang/Documents/umple/testbed_ruby"): error=2, No such file or directory
  - after searching on the web, I didn't find any useful solution, will update the solution after the teleconference

