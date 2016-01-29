# UCOSP log entries for Shikib Mehri

Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

### Jan 29, 2016

Over the past few days, I've been working on fixing the issue with after/before code injections on methods extended from a super class or inherited from an interface. I currently have an implementation that works on basic cases, such as:

```
class A {
  k;
}

class B {
  isA A;
  after setK {
    // put code here
  }
}
```

While this caused a warning before, this is no longer the case. I'm also using a BFS traversal type of strategy to ensure that I get all of the extended classes (ie. going back up the chain). This means that cases like this are also successful (in not printing a warning): 

```
class A {
  k;
}

class B {
  isA A;
}

class C {
  isA B;
  after setK {
    // put code here
  }
}
```

I'm currently working on handling interfaces, which shouldn't be much work after having figured out how to deal with extended classes. Once I finish that (hopefully today) and write a few unit tests, I will make a pull request.

### Jan 24, 2016

I haven't updated my log page in two weeks now, so this log will include what I did during the 3-day code sprint in Toronto as well as the week after it.

I was assigned issue #410, which seemed simple at first, but ended up being more complicated than I originally anticipated simply due to the various cases that I needed to handle. Essentially, the core difficulty with this issue is that I need to generate the warnings for the after/before statements at the modelling level -- however the methods aren't generated until after this stage in the JET (if we're compiling to Java).

This meant that to determine if an after/before statement specified a valid method, I needed to determine all of the methods that would be generated for a given class. My initial for this issue only dealt with methods that would be generated as a result of attributes (both single-valued attributes and lists). 

For example, the following class would generate ```setA``` and ```getA```:

```
class A {
  a;
}
```
I also needed to handle the various cases of variable modifiers. For example, because of the "internal" modifier, the following class would not have a ```setA``` or a ```getA``` method.

```
class A {
  internal a;
```

Initially the plan was for me to leave the changes in this state, and handle the methods that were created due to associations + state machines after the code sprint. I assigned myself to issue #689 and begun working on it. 

I thought that issue #689, might just be due to the code that handled the const modifier being unable to deal with lists and treating a list variable as having the the type of the values it's storing. This was the case, but there seemed to be more with the bug, as removing the const and just assigning a value to a list was leading to issues.

I didn't get a chance to look further into this issue at the code sprint, because my earlier commit was generating false positives for the Umple build of itself. When I forked the associations part of the method generation into a separate issue, I figured that while there might be false positive errors for after statements on association-generated methods for a while this wouldn't happen too often. What I hadn't realized was that the Umple project itself was full of these cases and that the warning would be printed out every time anyone did a build of Umple.

I fixed this (in addition to state machines) and got rid of most of the warnings in my full build. One of the biggest challenges of fixing the code was getting the singular name of a variable. This is because in the case of one to many associations what would happen is that we would have a method with the name add[SingularVariableName] and get[SingularVariableName]. I had to locate a method somewhere that did this for me.

However, even my changes, the warnings in the umpleSelf section of the full build persisted. I looked at the first few and figured that they should be working. I manually compiled similar code which generated no errors. Realizing that I was misunderstanding something about the build process, I decided to experiment a bit. 

I manually added the name of the method to my method that identified invalid code injections and threw a warning, in order to have this be ignored. The warning still persisted. I commented out the one location where I was throwing the error, the warning persisted. I completely deleted my warning from the warnings file, yet the error persisted. 

At this point, I realized that every single time a build occurred, a jar would be downloaded from the internet and used to build my project. The JUnit tests would the version of my project that was built using the jar from the internet. 

I had originally assumed that the last jar that was built would be used to build the next jar, however doing it this way would cause a significant number of problems in the situation where someone gets rid of a bunch of the code (say all of the code that compiles to Java). If they create a jar with this code and then re-add all of the Java-compilation code, they'd be unable compile their project to Java and would thus be unable to create a new jar.

Today, I made a pull request with these changes. Now false-positives warnings are no longer generated for associations and state machines. However, a few of the warnings persisted and upon examination I realized that these were due to umple classes extending other classes. I didn't know that you could call after/before on methods that would be generated by a superclass.

I now need to figure out a way to get all of the methods from a superclass. I thought that this would be fairly simple to do, however there are issues with getting a superclass for a given class at the modelling level. Tim has suggested I look into work done by Aymen (committed in December), as he dealt with a similar issue.

I will look into this issue sometime between Monday - Wednesday and aim to finish this for sure by Wednesday.

To avoid long periods of not working in this project and not updating my log, I am making a personal commitment to work on Umple for a period of at least 1.5 hours (this includes updating my log) every single week on Sunday/Wednesday/Friday.

## Date
### Jan 10, 2016

Over the past few days, I've been working on setting up Umple on my personal computer. I'm running Ubuntu 14.04 which probably made the process significantly smoother than it might be on Windows. I cloned the Umple repository and followed the [development setup guide](https://github.com/umple/umple/wiki/DevelopmentSetUp).

Although I do the majority of my development from the command line with vim, I set up the project in Eclipse anyway as I figured it might come in handy if I run into issues building/running tests from the command line. I ran all of the JUnit tests in cruise.umple and everything passed successfully. 

To ensure that my Umple build worked correctly, I set up a local Umple web server by running `php -S localhost:8001` from the umpleonline directory. Initially, I was able to load example Umple code into the text box on the left hand side of the screen -- however neither the class diagram on the right hand side nor the code generation worked successfully. Both the class diagram viewer and the generated code displayed the following error: "Diagram is out of synchronization with the text due to selecting Manual Sync or an error in the text that has caused the to compiler produce no output."

Running `ant -DshouldPackageUmpleOnline=true -Dmyenv=local -f build.umple.xml packageUmpleonline`, which gives UmpleOnline access to the Umple jar files, fixed this issue and I'm able to use my locally hosted UmpleOnline with all of its features.

I also experimented with generating Java code from a .ump file. I wasn't sure what the best way to do this was, what I did was run `java -jar dist/umple.jar helloworld.ump` from my umple directory. The generated Java file matched the code generated by UmpleOnline and seemed to reflect what was in the .ump file (although there was some extra exception handling Java code that I didn't understand the purpose of).

I tried looking for more documentation on how to generate non-Java code from the command line (as you already can with UmpleOnline), but I was unable to find anything. I will spend more time looking into this later today or tomorrow. I will also try umplifying some of my existing projects to improve my understanding of Umple.