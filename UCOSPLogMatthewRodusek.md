Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Date
### Jan 24, 2016
Not a huge update this week. After the code sprint I have had to focus on a couple school assignments, a job-fair, and preparing for an upcoming interview. Overall, this has been a hectic-week as a result.

In between all that work, I have mostly been looking into a replacement issue I can work on while the Jet Java generation issue is resolved. The issues that keep interesting me most are either already assigned, java-generation (which requires jet), or seem particularly easy. I might just take some of the smaller very-easy tasks like the wiki cleanup/update/fixes just to power-through a bunch until I can return to my originally assigned one.

Another Umple-project I've been looking into is the feasibility of a plugin-framework (which I still need request permission to work on). One problem that I am worried about occurring is the same one that occurred when I was trying to solve the issue relating to the case-sensitive names. When I was attempting to read class files from within the jar, this would only work when run from command-line, but junit testing failed -- a problem I suspect is due to a Java security issue.

I need to run some tests to see whether or not a plugin system would fail once it reaches Junit, because if it does then this whole idea may have to be approached differently. It is possible that Junit may disallow the jar that it is testing from itself executing another external jar not found in the classpath, and this would likely be a permission-related issue if it were the case.

### Jan 17, 2016: Code Sprint Day 3
Started the day with the pull-request being accepted. Began looking into [Issue #295](https://github.com/umple/umple/issues/295) relating to Java generation. I spent most of the time setting up the environment, and installing the Jet plugin for Eclipse. The first install on Eclipse Mars didn't work properly -- resulting in it showing as installed, but not giving me context options in the project preferences. As a result I had to download an older version of Eclipse (Luna), which I managed to get working. 

It took a little bit for me to get used to working with the generation stuff, so mostly it was reading over the wiki and getting some help from Morgan who had already begun to use Jet. After a little while it became apparent that there was a strange Java generation issue that could not be avoided. The generated jet code on GitHub did not match the code actually generated using Jet, likely resulting from a previous user either making changes to the generated code directly, or not testing the Jet code. Since the full build only *copies* the jet-generated code to the appropriate directories, it wasn't discovered until now.

I spent a little time looking into this issue, though Morgan was doing a lot more on it than I was. As a result of this though, my current assigned issue will have to be put on hold. Until then, I will likely just assign myself another issue.

####Overall
I really enjoyed this whole Code Sprint. It was nice to actually meet my teammates in person, and speak with them 1-on-1 without any feedback, network issues, etc.. Though I didn't write as much code as I originally had hoped to do over this weekend, I did get the chance to become acquainted with a lot of the umple core model, and a little bit of the parser and generators. I have a far better understanding now than I did before of its overall structure, which should certainly aid in future work. I also learned important things like issuing pull-requests through github, and updating the remotes in a git repository through command-line (Thanks to Victoria for that one!). 

####Moving Forward
Vahdat mentioned that we would be allowed to develop a new feature/add onto existing features in an area we are comfortable with. This has got me excited and thinking about possible tasks. 

One thing that I have considered is that Umple's current structure lends itself quite nicely to a pluggable interface, allowing plugins to provide additional functionality outside of the original scope. My thought is that it could be used as a new way to provide generators to the core compiler without requiring as much interdependency (For example, `Umple_Code.ump` has methods that pertain to translating to comments of all possible languages; a functionality that may be better encapsulated in a module). If this transition were done properly, it would require additional build steps to construct individual jars for each plugin at build time -- but may also decrease time for quickbuild options for people attempting to construct their own generators (since only the jar would have to be constructed).

My current thought for a general interface is the following:

![UML](http://puu.sh/mzUC5/2a2afccf75.png)

With a structure like this, the compiler can poll for all plugins at runtime -- loading each jar file. It would search the root of the jar for a manifest file that specifies the entrypoint for the jar (e.g. the class that extends UmplePlugin) and attempt to construct it by passing it the UmpleModel (necessary for parsing `.ump` files). If successful, the UmplePlugin would automatically load a configuration file (also in the jar) specifying key details (the name of the plugin, version, the type of plugin functionality it provides, etc) to set it up. 
All that's left is to attempt to cast it to the expected plugin type specified in the configuration. If the cast is successful, then it can be stored in a master list that will have pre-set plugin hooks called at specific areas throughout the system. 

Policies are also able to be manually assigned (using Java 7+), so that executing external jars are sandboxed within a set of rules. 

By extending it this way, it would allow for other organizations that may wish to use Umple to add their own features, perhaps with support for UmpleOnline, without having to clone the repo and work with intricate system knowledge; instead they can work straight from a Java jar API (generated with ant) to make development faster. 

This idea would not strictly be limited to generators; my thought is to develop a generic API that only requires `UmplePlugin` to be extended in order to develop new functionality. Perhaps adding new hooks at various stages of the build process, using an event system (or possibly Java traits?) to pass messages to the various hooks.

Though this idea is a very large-scale idea for such a short time, my thought is to start small; build a (working) plugin API, and attempt to migrate one of the less-used generators to the new structure as a proof-of-concept. 

Of course, this is just an idea. I haven't posed this to Tim yet, so I need to get around to that during the next hangouts call.

### Jan 16, 2016: Code Sprint Day 2
JUnit tests continued to fail using the method I wrote yesterday, in which I traverse Umple.jar's structure, searching for all class files. 
As a result I explored a different approach and wrote a small resource parser in 10 minutes that was capable of extracting the `generate` token. This was capable of satisfying [Issue #602](https://github.com/umple/umple/issues/602) in the JUnit tests, and so I made a pull request before noon.

I later assigned myself [Issue #592](https://github.com/umple/umple/issues/592), and began working on a solution. The fix is simple enough; change the comments from `=begin` `=end` block-style syntax to `#` inline (common ruby) syntax. I constructed a small StringBuilder in `Umple_Code.ump` and append `#` at the start of every new line (indented for the internal comments). 

A small annoyance kept occurring where the comment text was 2 characters after the comment symbol, which took a little while to trace. I had to find the Generator code, which I then followed to Jet to try to change before realizing that the code made a call to `Comment.format(...)` in `UmpleCode` which forced a 2 space delimiter.

All there is to work on is the test cases, which immediately failed since they test against the previous commenting-format.
One thing I noticed is the previous author of the code forced test-cases that could not compile correctly if ran. All test cases compared against the `=begin` and `=end` delimiters as indented by 2 spaces, which cannot be run by ruby (it must be at the start of the line for block-syntax to work).

I have a lot of test-cases to correct with the new comments, and then I should be good to issue a pull request. My target is to have the pull-request issued by tonight.

**Update** Issued a pull request after a successful build. It took a little while to properly correct the test-cases to get the formatting accurate.
Once this pull request is accepted, I'd like to make a small change to the main `-h`/`--help` instruction and auto-generate languages based on my revision to [Issue #602](https://github.com/umple/umple/issues/602).

### Jan 15, 2016: Code Sprint Day 1
Today I spent hours working on solving [Issue #602](https://github.com/umple/umple/issues/602). The solution would have been a lot simpler had I started looking in a better area first.

The majority of the time was spent attempting to extract tokens from the `RuleBasedParser`. I first began by trying to grab the parser and read a list of generates that were read from `umple_core.grammar`; however this proved to not be useful, as the parser is constructed after the generator is selected with `newGenerator()`. 

I then attempted to construct a second parser that was used strictly to acquire the appropriate generation languages, and this led to other problems. It appears as though Umple can only have one `RuleBasedParser` at a time, otherwise it will cause other build steps to fail.

As a result of this, I had to look into other approaches. I spoke to Vahdat for help regarding this, and he suggested 2 possibilities: build a custom parser to read the `.grammar` file, or attempt to read all `.class` files and compare against that. Given the way `newGenerator()` works by substituting the language string into `{0}.Generator.class`, I found that to be the most effective way of solving the problem.

A little while later I had a working solution, which walked the files existing in the `.jar` file, extracting only ones that were in `cruise/umple/compiler/` and ending in `Generator.class`. Finally, a solution that works. Mostly.

Somewhere down the line, this change caused a few JUnit tests to crash (not just fail). This problem took a lot of searching to discover where it was coming from. It turns out, if you use `System.exit()` early on a JUnit test expecting a result, it treats it as an unhandled crash.

Last on the list is writing a few test cases to ensure that this is working properly. I intend to have this done tomorrow morning, and from there I can issue my first pull request. 
The current test cases I have written seem to be failing, as the runtime-generated list of valid strings doesn't appear to populate if run through JUnit (go figure). I need to figure out how to successfully make a call while still making the test meaningful.

Ultimately, this problem has taken a lot longer than I was originally anticipating. I spent far too long looking in the wrong direction for a solution, and I am thankful for Vahdat's suggestion.

### Jan 14, 2016
I checked in at the Chelsea Hotel around 11pm in preparation for the Code Sprint this weekend (sadly I couldn't make the Meet & Greet at U of T).

While waiting around in my hotel room, I decided to quickly look into the JUnit issues that are happening with Umple when compiling on Windows (as discussed with Vahdat during our last video conference). 
The issue of `cruise.umple.UmpleConsoleMainTest` failing was simple, a few JUnit test cases relied on the Unix-style line endings `\n` instead of the system-specific `System.getProperty("line.separator")`. Changing that solved the issue quickly.

The second issue of `cruise.umple.compiler.UmpleImportTest` seems a little more complicated, as the data is being read from two different files. Glancing over the test files doesn't show any glaring issues, and so I will need to look more in-depth into this in the future.

**Side note:** Compiling Umple on Windows is killer. It takes around 12 minutes, as opposed to ~3 minutes on Linux.

On the topic of [Issue #602](https://github.com/umple/umple/issues/602): I need to look further into Umple to provide a decent fix for the issue. It's simple in nature, and has many naive solutions, but I want to provide one that is generic and scalable if ever future languages are added. My current attention is on the languages supplied in `umple_core.grammar`, which is made accessible by iterating through `model.getGenerates()` -- only `model` doesn't seem to be initialized until a while after main.

### Jan 12, 2016
I spent a couple hours searching through the Umple source code to get a feel for it, and to understand how compiler parameters are parsed from command line. I did quite a lot of `grep`ing through the different files to follow the flow of execution relating to parameter handling and code generation, which I need for [Issue #602](https://github.com/umple/umple/issues/602). 

I discovered that all (command line) compiler parameters use an `Optional` object from a library that simulates POSIX's getopts() functionality in an object-oriented fashion. I also found that parameters to the argument `-g` or `--generate` all are sent to an object, [`GenerateTarget`](https://github.com/umple/umple/blob/master/cruise.umple/src/Umple.ump#999), that is used as a means to hold the target language. This object is used in the method `newGenerator(...)` by providing the language string to it, which it then uses to to construct the appropriate compiler at runtime using the fully-qualified path.
This appears to be why all the parameters to the generate argument require a specific case, because otherwise it will not refer to the appropriate object due to case-sensitivity.  

Since `GenerateTarget` seems to be a common denominator for selecting the language, I have suggested the possibility of making the modification in this class instead of in the main. This could (if I understand it properly) correct the case-problem in a generic manner that will support any manner of entry point, not just the console compiler (since UmplePlayground also makes a call to GenerateTarget). Given my still limited knowledge of Umple's code-base, this could easily not be the case and so I am waiting for a response back before pursuing it officially.

A small modification made to `Umple.ump` adding `before constructor` to `GenerateTarget` did appear to solve the error in testing, however it caused an unspecified failure in a JUnit test (Something I need to look into). 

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