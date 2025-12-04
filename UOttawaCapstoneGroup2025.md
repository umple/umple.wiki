# SEG4910-11 Capstone Group 2025

This page is to record Umple development from the UOttawa Software Engineering Capstone group working January-April and September-December 2025.

Group Members:
* Benjamin Sayyeau        ([GitHub](https://github.com/UO-BS)) (bsayy072@uottawa.ca)
* Henry Radar             ([GitHub](https://github.com/HenryRadar)) (hrada013@uottawa.ca)
* Jacques O'Gallagher-Roy ([GitHub](https://github.com/jacquesjack)) (jogal014@uottawa.ca)

### Project Proposal (SEG 4910)

**Goals**: Developing ways to help software developers more easily create and understand large complex models and integrate such models into their work. We will be working on some of the tasks listed [here](https://github.com/umple/umple/issues). 
<br>Some of the higher priority tasks include polishing the UX/UI for code editing, generating random instances of class diagrams, and allowing users to easily generate dummy data for their models.

**Architecture**: Since this project is building on top of Umple and is not a new project, the architecture will be the same as that of Umple. The goal is for us to understand the architecture used in Umple (through working on smaller tasks at the beginning of the term) after which we can add/work with larger/complex features.

**Anticipated Risks (engineering challenges, etc)**: Since Umple has an existing user base and projects that rely on it, we need to be careful when making changes that may negatively affect those users and projects. Another challenge with this project is that it's a large open source project which means that many features that were created by developers who will not be available to explain the code. This means we will likely need to spend a lot more time understanding the codebase.

**Legal and Social Issues**: There shouldn't be any major legal/social issues since this project has already existed for a long time and the scope of our goals doesn't include anything that would be likely to cause any either. 

**Initial Plans for First Release, Tool Setup, etc**: Our initial plans are to set up our work environments and to get used to working with the codebase through working on small tasks and bugfixes.

**Customer/Client**: Professor Lethbridge ([UniWeb](https://uniweb.uottawa.ca/embed/profile/members/119?lang=en))

***

### Term 1 Summary

**Goals achieved during the first semester**: A major goal of the first term was gaining familiarity with the Umple system through bug fixes - this can be considered achieved. As for the overarching project proposal goals; the "polishing the UX/UI for code editing" goal received contributions. There is still work to be done on this goal.

**Plan for Second semester**: The second term will ideally be where the bulk of the work on "features" takes place. "Polishing the UX/UI" has already received some work through bug fixing. The features "generating random instances of class diagrams" and "generate dummy data" will be the focus of the second semester. The general plan is to develop these additional features while simultaneously providing continuous improvements to the UX/UI. Not only providing improvements to older systems; but also creating room to effectively display the new features.

**Summary of issues and contributions**: listed week-by-week below.

## Week 21 (Term 2): Nov 28 - Dec 5
* Ben: Made some finishing touches to Issue [#510](https://github.com/umple/umple/issues/510). 
  * Added Suboptions
* Henry: Finishing manual pages for Issue [#510](https://github.com/umple/umple/issues/510).

## Week 21 (Term 2): Nov 21 - Nov 27
* Ben: Continued working on Issue [#510](https://github.com/umple/umple/issues/510). 
  * Fixed some trait and randomness bugs.
  * Added handling for reflexive associations.
  * Added checks for infinite loops on initialization and during inheritance resolution
* Jacques and Henry: Continued working on Issue [#510](https://github.com/umple/umple/issues/510). 
  * Added tests for failed diagram generation cases.
  * Added manual page for instance digram generator
  * Final fixes for gv generation such as Increased work bank size
* Jacques: Found an infinite loop bug in the SampleFileWriter_Code.ump file's assertPartialFileContent method.
  * Logged as Issue [#2266](https://github.com/umple/umple/issues/2266)


## Week 21 (Term 2): Nov 14 - Nov 20
* Ben: Continued working on Issue [#510](https://github.com/umple/umple/issues/510). 
  * Added some basic inheritance and polymorphism to the the generator.
  * Fixed interface bug; now interfaces will not crash the generator.
  * Fixed * multiplicity bug, it is now correctly handled.
  * Created random link generation - set this as the default.
  * Added basic traits, but template traits still crash the generator
* Henry and Jacques: Continued working on #510.
  * Implemented tooltips and rolenames on associations
  * Added random attribute names to instance generation
  * Updated gv generation code to account for inheritance and polymorphism
  * Updated gv generation to work with new objects passed by Ben's changes

## Week 20 (Term 2): Nov 7 - Nov 13
* Ben: Continued working on Issue [#510](https://github.com/umple/umple/issues/510). 
  * Completed the association generation feature; now association links will be created between generated instances.
  * You can now choose between generating minimum or maximum link generation for an association.
  * Completed the initial class randomness feature; added the option to randomly generate the initial number of instances in the diagram. (These values are effectively minimums for the number of instances)
* Henry and Jacques: Continued working on #510.
  * Implemented GV generation of instance diagrams.
  * Classes and associations will be made in a gv file based on Ben's portion of the code
  * Connected UmpleOnline to our generator

## Week 19 (Term 2): October 31 - Nov 6
* Ben: Continued working on Issue [#510](https://github.com/umple/umple/issues/510). 
  * Encountered roadblock with the "system of linear equations" method. The solution required Linear Programming among other things, so it was abandoned including all of the work/code. Commit e39b4c3 was the last commit that was a part of this method.
  * After the massive setback, switched to a graph method (modelling the system as a graph problem). I have reached farther than I had with the original method.
* Henry and Jacques: Joined in working on #510. Set up the new button and ajax call for umple online to connect with the new generator.
  * Investigated and determined the next steps towards implementing the graphviz generation using the model and the return values from Ben's work.

## Week 18 (Term 2): October 24 - October 30
* Jacques : began preliminary work on Issue [#510](https://github.com/umple/umple/issues/510).
* Ben: Continued working on Issue [#510](https://github.com/umple/umple/issues/510). Submitted the first commit to a new branch on October 31st.
* Henry: Finished fixing part of Issue [#2242](https://github.com/umple/umple/issues/2242). There are still remaining related issues to be fixed for all of the python files to pass the linter (which were also logged).
* Henry: Logged Issue [#2263](https://github.com/umple/umple/issues/2263)

## Week 16 & 17 (Term 2): October 10 - October 23
* Jacques: Fixed the tests and made a test related to the issue [#2249](https://github.com/umple/umple/issues/2249).
* Ben: Began investigating Issue [#510](https://github.com/umple/umple/issues/510).
* Henry: Logged issues [#2258](https://github.com/umple/umple/issues/2258) and [#2259](https://github.com/umple/umple/issues/2259).
* Henry: Continued working on issue [#2242](https://github.com/umple/umple/issues/2242). Need to update some test files to match new generated code.


## Week 15 (Term 2): October 3 - October 9
* Jacques and Henry: Fixed issue [#2249](https://github.com/umple/umple/issues/2249). Need to fix tests before making a pr.
* Ben: Completed Issue [#2243](https://github.com/umple/umple/issues/2243).

## Week 14 (Term 2): September 26 - October 2
* Jacques Continued working on issue [#2249](https://github.com/umple/umple/issues/2249).
* Ben: Continued working on Issue [#2243](https://github.com/umple/umple/issues/2243).
* Henry: Fixed Java specific methods for [#2242](https://github.com/umple/umple/issues/2242). Investigated and recorded other issues related to python generation.

## Week 13 (Term 2): September 19 - September 25
* Jacques: Discovered and Investigated Issue [#2249](https://github.com/umple/umple/issues/2249).
* Ben: Completed Issue [#2233](https://github.com/umple/umple/issues/2233) (including unit tests).
* Ben: Began working on Issue [#2243](https://github.com/umple/umple/issues/2243). This is a large issue requiring many fixes to the unit tests.
* Henry: Investigated errors found in linting from [#2242](https://github.com/umple/umple/issues/2242). Found some python issues related to those tests.
* Henry: Investigated and logged issue [#2250](https://github.com/umple/umple/issues/2250).

## Week 13 (Term 2): September 12 - September 18
* Ben: Found solution to Issue [#2233](https://github.com/umple/umple/issues/2233). Creating new unit test.
* Jacques and Henry: Fixed special case relating to issue [#2234](https://github.com/umple/umple/issues/2234). Issue is resolved but tests remain to be fixed.

## Week 12 (Term 2): September 5 - September 11
* Ben: Brought up Issue [#510](https://github.com/umple/umple/issues/510). During a meeting, it was suggested to generate the dummy data as JSON objects; which can then be exported to different formats.
* Ben: Resolved Issue [#2231](https://github.com/umple/umple/issues/2231).
* Henry & Jacques: Found solution to Issue [#2234](https://github.com/umple/umple/issues/2234). Still needs fixing for some special cases.

## Week 11: April 3 - April 6
* Ben: Discovered cause of Issue [#2180](https://github.com/umple/umple/issues/2180). Developing a fix was put on hold.
* Henry: Documented issue with distributable web services [#2229](https://github.com/umple/umple/issues/2229). Developing a fix is on hold.

## Week 10: March 26 - April 2
* Jacques & Henry Created Issue [#2226](https://github.com/umple/umple/issues/#2226)
* Henry: Finished updating distributable documentation, fixed import issue, and tested the feature. Created pull request for issue 1344: [#2227](https://github.com/umple/umple/pull/2227)
* Ben: Repaired codemirror6 code colouring - no associated issue on github. 
* Ben: Began working on Issue [#2180](https://github.com/umple/umple/issues/2180)

## Week 9: March 19 - March 25
* Ben: Resolved Issue [#2221](https://github.com/umple/umple/issues/2221) with a quick fix. Going back to work on CodeMirror improvements.
* Henry & Jacques: Continued trouble shooting distributable [#1344](https://github.com/umple/umple/issues/1344)

## Week 9: March 12 - March 18
* Henry & Jacques: Testing distributable feature for issue, found problems with generated code when using distributable [#1344](https://github.com/umple/umple/issues/1344).
* Ben: Completed Issue [#2220](https://github.com/umple/umple/issues/2220).
* Ben: Began investigating CodeMirror improvements.

## Week 8: March 5 - March 11
* Ben: Discovered and began working on Issue [#2220](https://github.com/umple/umple/issues/2220).
* Jacques & Henry: Added multiple pages of documentation for [#1344](https://github.com/umple/umple/issues/1344).

## Week 7: February 26 - March 4
* Jacques & Henry: Started working on Issue [#1344](https://github.com/umple/umple/issues/1344).
* Jacques & Henry: Discovered Issue [#2218](https://github.com/umple/umple/issues/2218).
* Ben: Issue [#2212](https://github.com/umple/umple/issues/2212) requires much more work to fully resolve; and for little benefit. Following our discussion at the previous team meeting, I think it's best to move on to something else for the time being. I have created a branch with my fixes so far, which can be used as solution examples for when this issue is picked back up (if ever). I have begun looking into Issue [#2217](https://github.com/umple/umple/issues/2217) now.

## Week 6: February 19 - February 25
* Jacques: Continue working on Issue [#1656](https://github.com/umple/umple/issues/1656).
* Jacques Discovered Issue [#2214](https://github.com/umple/umple/issues/2214).
* Henry: Continued working on Issue [#1221](https://github.com/umple/umple/issues/1221)
* Ben: Discovered Issue [#2217](https://github.com/umple/umple/issues/2217).

## Week 5: February 12 - February 18 (Reading Week)
* Jacques: Continue working on Issue [#1656](https://github.com/umple/umple/issues/1656).
* Jacques Discovered Issue [#2214](https://github.com/umple/umple/issues/2214).
* Henry: Continued working on Issue [#1221](https://github.com/umple/umple/issues/1221)
* Ben: Began working on Issue [#2212](https://github.com/umple/umple/issues/2212). Many code templates need to be repaired.

## Week 4: February 5 - February 11
* Ben: Discovered Issue [#2212](https://github.com/umple/umple/issues/2212).
* Ben: Created pull request for Issue [#1662](https://github.com/umple/umple/issues/1662)
* Ben: Began working on Issue [#2210](https://github.com/umple/umple/issues/2210). Created pull request
* Jacques: Began working on Issue [#1656](https://github.com/umple/umple/issues/1656)
* Henry: Added wiki instructions for gcc issue on MacOS
* Henry: Began working on Issue [#1221](https://github.com/umple/umple/issues/1221)

## Week 3: January 29 - February 4
* Ben: Discovered Issue [#2210](https://github.com/umple/umple/issues/2210).
* Ben: Solution to Issue [#1662](https://github.com/umple/umple/issues/1662) was changed; Began forming new solution.
* Jacques/Henry: Resolving development environment issues.

## Week 2: January 22 - January 28
* Team began investigating list of issues: [#2200](https://github.com/umple/umple/issues/2200), [#2165](https://github.com/umple/umple/issues/2165), [#1848](https://github.com/umple/umple/issues/1848), [#2194](https://github.com/umple/umple/issues/2194), [#1662](https://github.com/umple/umple/issues/1662), [#2130](https://github.com/umple/umple/issues/2130), [#1344](https://github.com/umple/umple/issues/1344), [#1221](https://github.com/umple/umple/issues/1221), [#540](https://github.com/umple/umple/issues/540), [#863](https://github.com/umple/umple/issues/963), [#2026](https://github.com/umple/umple/issues/2026)
* Ben: Began investigating Issue [#1662](https://github.com/umple/umple/issues/1662). Encountered roadblock to discuss at the next meeting.
* Jacques/Henry: Began investigating Issue [#2194](https://github.com/umple/umple/issues/2194). Encountered roadblock with development environment.

## Week 1: January 15 - January 21
* All members began setting up their environment
* Ben: Began working on Issue [#903](https://github.com/umple/umple/issues/903). Cancelled to ensure backwards compatibility.
* First meeting with Professor Lethbridge
* Created this page

