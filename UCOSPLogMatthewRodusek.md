Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Date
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
  - Ideally I would like to work on this on my Linux server, but I am waiting for a part before I ordered before I can use it.
- Read up on (and played around with) Travis CI. I've never personally used any Continuous Integration software, as I haven't had much need for it -- but it's something I have been meaning to learn.
  - Might consider adopting this for some of my larger personal projects given that it is free to integrate and supports compiling with multiple c++ compilers (g++ and clang).
- Contacted UCOSP mentors about rationale behind some C++ code generation tactics
  - Learned that Umple generates a macro constant labeled `_{namespace(s)}_BEGIN` and `_{namespace(s)}_END` for scoping namespaces. On a single-deep namespace, this is senseless, but on multi-layers it expands to multiple namespaces (which ultimately saves on code bloat while still remaining readable)
  - I brought up possible symbol-collisions from the macro constants since it conflicts with C++ standard (symbols beginning with an underscore followed by a capital letter are reserved for use by the compiler). This suggestion will apparently be resolved in the next delivery

Overall, I'm quite excited to work on this project. 