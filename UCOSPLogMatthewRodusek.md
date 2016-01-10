Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Date
### Jan 10, 2016
I have been struggling since late January 8th to properly get Umple compiling on my Linux server running OpenSuse 13.2. Every time I would try, I would encounter one problem after another. Initially it was ant configuration issues, such as improperly set `JAVA_HOME`, `ANT_HOME`, and even `ANT_OPTS` variables (the latter of which resulted in various out-of-memory exceptions from Java since I was only allocating 256M). At one point, I needed to created a symbolic link pointing from `/etc/lib/java-1.8.0` to `/etc/lib/java` (since the original `/etc/lib/java-1.8.0` was, strangely, created as an empty directory). 
Some of the required libraries weren't brought in with Ant as dependencies, which required me to either find a working update site for `zypper`, or find a working rpm.

After various package installations, updates, and configuration I finally got compilation working... almost. For some reason, Umple would compile properly (and even be runnable, generating correct code), yet somehow it would always fail all junit tests immediately. Strangely, Umple worked better on my Windows computer than on OpenSuse. Searching online yielded various known complications with some versions of Java and xerces-j2 which result in warnings and exceptions being thrown in junit tests, which ultimately result in all tests failing. The primary fixes were to reconfigure the project itself, which I am not (yet) equipped to do, or to remove xerces from the classpath, which I couldn't do without generating other errors.

For this reason, I decided to follow advice from previous UCOSP participants and migrate everything to Ubuntu. I'm not particularly partial on Ubuntu given the way they manage files (which differs from more-common Unix directory structures), but I figured having a better-maintained distro with a larger support community would be beneficial in the long-run.

It took a little getting used to, especially following symbol-link chains that Ubuntu loves to do (for example, `/usr/bin/java -> /etc/alternatives/java -> /usr/lib/jvm/java-8-oracle/jre/bin/java` instead of simply `/usr/lib/java -> /usr/bin/java-1.8` like other distros), but I quickly managed to set it up. 

Running the ant build commands resulted in a quick and easy build without any errors or failures, so that's already a major step ahead from using OpenSuse. It's a shame the fix was installing a whole different OS, but I figured it was about time I upgraded anyway.
 
### Jan 8, 2016
- Successfully compiled Umple from command line in Windows without any hassle. Used a MSYS2 console to compile, which may have simplified the process since it includes gnu utilities.
- Successfully tested the compiler from command-line with example Umple programs. Commands seem pretty basic and simple to use.
- Ran into an issue running the umpleonline server, but not sure why. The command `php -S localhost:8001` runs a server successfully, but accessing the page just throws an error. I think it isn't able to find an index.php file and as a result isn't running properly. Need to look into this further.
- Read through some of the UCOSP logs for insight/pitfalls to learn from. 
  - Took a suggestion from previous UCOSP participant [Tyler McConnel](https://github.com/umple/umple/wiki/UCOSPLogTylerMcConnell) and began reading _Test-Driven Development: By Example_ by Kent Beck. Still not sure how helpful it will be, but it can't hurt to read.

### Jan 6, 2016
- Read over a few Umple tutorials
- Played around with Umple online for a bit to get a better feel for the language
- Cloned Umple using git on my Windows computer. 
  - Will attempt to do a build tomorrow
  - Ideally I would like to work on this on my Linux server, but I am waiting for a part I ordered before I can use it.
- Read up on (and played around with) Travis CI. I've never personally used any Continuous Integration software, as I haven't had much need for it -- but it's something I have been meaning to learn.
  - Might consider adopting this for some of my larger personal projects given that it is free to integrate and supports compiling with multiple c++ compilers (g++ and clang).
- Contacted UCOSP mentors about rationale behind some C++ code generation tactics
  - Learned that Umple generates a macro constant labeled `_{namespace(s)}_BEGIN` and `_{namespace(s)}_END` for scoping namespaces. On a single-deep namespace, this is senseless, but on multi-layers it expands to multiple namespaces (which ultimately saves on code bloat while still remaining readable)
  - I brought up possible symbol-collisions from the macro constants since it conflicts with C++ standard (symbols beginning with an underscore followed by a capital letter are reserved for use by the compiler). This suggestion will apparently be resolved in the next delivery

Overall, I'm quite excited to work on this project. 