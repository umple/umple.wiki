# Reference page for UCOSP and Facebook Open Academy students

This page is for various notes regarding UCOSP or Facebook Open Academy students and their contribution to Umple. [UCOSP](http://ucosp.ca/) brings groups of students to participate in 4th year Capstone projects every semester. Some of them work on Umple. Work is mostly done remotely, although there is a code sprint at the start of every semester where the students physically get together.

UCOSP students are asked to log all their accomplishments, difficulties and other experiences with Umple in their own wiki pages listed below. Treat these as your own personal mini-blog pages. Add the **most recent entries at the top**. Other students will learn from your experiences, and other Umple team members will be able to see what you have been doing. To see the logs of previous students, click on the links at the end of this page. You can learn a lot from reading those logs.

### This Semester's group: Sept-Dec 2017

  * [UCOSPLogFinnHackett](UCOSPLogFinnHackett) Finn Hackett, UBC
  * [UCOSPLogRunqingZhang](UCOSPLogRunqingZhang) Runqing Zhang, UBC
  * [UCOSPLogBalajiVenkatesh](UCOSPLogBalajiVenkatesh) Balaji Venkatesh, Brock University
  * [UCOSPLogJoshuaMcManus](UCOSPLogJoshuaMcManus) Joshua  McManus , Simon Fraser

### Resources for UCOSP Students

  * All UCOSP students should read the [Umple user manual](http://manual.umple.org) and also [key wiki pages](Home), particularly [PhilosophyAndVision](PhilosophyAndVision), [BestUmpleUsePractices](BestUmpleUsePractices), [DevelopmentSetUp](DevelopmentSetUp),  [Architecture](Architecture), [ContributionProcessToUmple](ContributionProcessToUmple) and learn how to create pull requests on the [Tutorials](Tutorials) page.

  * Your development environment must have: Ant, PhP 5, Java 8, Ruby, Eclipse up to date version. Minimum OS configuration in general is Mac OS Mavericks, recent Linux or WIndows 8. Unix flavors are suggested over Windows.

  * A page of sample Umple/UML modeling problems students can try to model in at [SampleModelingProblems](SampleModelingProblems). Actually doing some modelling is a great way to learn the strengths of Umple, and to find things that need improvement.

  * The page of tasks suggested for Ucosp students this semester is at: [Issues tagged ucosp](https://github.com/umple/Umple/issues?q=is%3Aopen+is%3Aissue+label%3Aucosp). When tasks are actually being worked on by a particular student, they will be assigned to that student.

  * A full list of larger issues suitable for UCOSP can also be found by looking at the [Issues tagged ProjectUG](https://github.com/umple/Umple/issues?utf8=✓&q=is%3Aopen+is%3Aissue+label%3AType-ProjectUG+)

The page [UCOSPIssues](UCOSPIssues) expands on the above.

The page [SuggestedIssues](SuggestedIssues) is occasionally updated to give further guidance as to starting points

UCOSP students can work this semester on any issue approved by the team, however the following are suggested, starting with the easiest

THIS LIST NEEDS TO BE CHECKED AND UPDATED

* Suggested initial ones (move up to student when they are assigned)  
    + [issue 757 Clean up all tests marked @Ignore](https://github.com/umple/umple/issues/757)
    + [issue 756 Set up homebrew install of Umple command line](https://github.com/umple/umple/issues/756)
    + [issue 673 Make GraphViz the default for generated diagrams](https://github.com/umple/umple/issues/673)
  
* Medium difficulty - to do as your second or third task
    + [issue 1033 better clarification for semantics of orthogonal regions and the final states for each regions](https://github.com/umple/umple/issues/1033)
    + [issue 882 HIGH PRIORITY. Umple command line debugging does not work - points to Java errors in compiled code](https://github.com/umple/umple/issues/882)   
    + [issue 834 Duplicate methods generated when a class implements an interface and has association](https://github.com/umple/umple/issues/834)
    + [issue 767 Duplicate lines produced when a class with a many to many association has subclasses](https://github.com/umple/umple/issues/767)
    + [issue 734 Parser not parsing transitions with the following kinds of guard](https://github.com/umple/umple/issues/734)
    + [issue 729 Internationalization of Umple](https://github.com/umple/umple/issues/729)
    + [issue 698 Associations between a class and a class hierarchy can lead to Null Pointer Exception in Java with common usage](https://github.com/umple/umple/issues/698)
    + [issue 689 Arrays marked const lose their array qualifier in translation](https://github.com/umple/umple/issues/689)
    + [issue 687 defaulted array doesn't seem to have defaulted-specific methods created](https://github.com/umple/umple/issues/687)
    + [issue 686 After/before incorrectly generates warnings when inserting into Umple generated methods for associations](https://github.com/umple/umple/issues/686)
    + [issue 682 Comma separated values in after/before statements don't execute properly](https://github.com/umple/umple/issues/682)
    + [issue 672 Having two arrows for initial states for concurrent states](https://github.com/umple/umple/issues/672)
    + [issue 599 PhP generates wrong code in certain association cases](https://github.com/umple/umple/issues/599)
    + [issue 598 PhP method declaration issue] (https://github.com/umple/umple/issues/598)
    + [issue 31  Implement unique on an association] (https://github.com/umple/umple/issues/31)
    + [issue 40 Add before/after filters for specific signatures to support polymorphism] (https://github.com/umple/umple/issues/40)
    + [issue 428 Defining a derived attribute "name" and a method "setName" causes the containing class to become abstract when generating Java code](https://github.com/umple/umple/issues/428)

* Term project-sized
    + [issue 379 Allow specification of requirements in Umple including use cases and perhaps GRL] (https://github.com/umple/umple/issues/379)

## Logs from former groups of students

### Jan-April 2017 (Code Srint in Toronto)

  * [UCOSPLogChangDing](UCOSPLogChangDing) Chang Ding, Brock University
    + [issue 771 duplicate methods with the same name but different return types](https://github.com/umple/umple/issues/771) (Closed)   
    + [issue 682 Comma separated values in after/before statements don't execute properly](https://github.com/umple/umple/issues/682) (Closed)  
    + [issue 600 Use jointJS to improve UML modeling graph (term)](https://github.com/umple/umple/issues/600)
  
  * [UCOSPLogAdamBoldingJones](UCOSPLogAdamBoldingJones) Adam Bolding-Jones, Simon Fraser University
    + Term Project: [Replacing the current build system (Ant) with Gradle # 984](https://github.com/umple/umple/issues/751)
    + [issue 969 Not having return types for the methdos](https://github.com/umple/umple/issues/969) (Closed)
    + [Remove unnecessary String variable "outputString" in generated Java code #947](https://github.com/umple/umple/issues/947) (Closed)
    + [Bug in assertFileContent function # 984](https://github.com/umple/umple/issues/984) (Closed)
    + [Threading code being generated for any function named main #986](https://github.com/umple/umple/issues/986) (Closed)
    + [Multi-level interfaces are broken # 992](https://github.com/umple/umple/issues/992) (Closed)

 * [UCOSPLogJackieLang](UCOSPLogJackieLang) Jackie Lang, Simon Fraser University
    + [issue 593 State machines with capitalized names fail when referenced within other state machines](https://github.com/umple/umple/issues/593) (Closed)
    + [issue 758 Activate testing of UmpleOnline and User Manual examples during the build](https://github.com/umple/umple/issues/758) (Closed)
    + [issue 923 No need for default implementations of interface while they are implemented by state machines](https://github.com/umple/umple/issues/923) (Closed)
    + [issue 925 Final states should not have do activities, exit actions, nested state machines, nor outgoing transitions](https://github.com/umple/umple/issues/925) (Closed)
    + [issue 778 Parallel state machines must not have the same name](https://github.com/umple/umple/issues/778) (Closed)
    + [issue 1001 Duplicate enums generated for parallel state machines with the same names that are in    different states](https://github.com/umple/umple/issues/1001) (Closed)
    + [issue 935 The sequence of exit actions are not executed correctly](https://github.com/umple/umple/issues/935) (Closed)
    + [issue 1019 Remove generated "enter" methods from state machine code](https://github.com/umple/umple/issues/1019) (Closed)
    + [issue 140 Support for Final state and End state in Umple along with Done and automatic transition](https://github.com/umple/umple/issues/140) (Closed)
    + [issue 1035 Add documentation for final states to the Umple User Manual](https://github.com/umple/umple/issues/1035) (Closed)
    + [issue 1008 support enumeration types in Umple](https://github.com/umple/umple/issues/1008) (Closed)

  * [UCOSPLogKatharineCavers](UCOSPLogKatharineCavers) Katharine Cavers, University of British Columbia
    + [issue 26 Complete generation of abstract in various generators](https://github.com/umple/umple/issues/26) (Closed)
    + [issue 961 Associations with the same role name but to different classes in superclasses and subclasses should produce an error.](https://github.com/umple/umple/issues/961) (Closed)
    + [issue 962 Bringing Umple's APIs to the metamodel and runtime (term)](https://github.com/umple/umple/issues/962) 



  * [UCOSPLogNoahMurad](UCOSPLogNoahMurad) Noah Murad, Western University
    + [issue 656 a wrong warning for two events in a state machine with the same name but different parameters](https://github.com/umple/umple/issues/656) (Closed)
    + [issue 964 Umple's PHP method generation fails to create valid method parameters](https://github.com/umple/umple/issues/964) (Closed)


### Sep-Dec 2016 (Code Sprint in Toronto)

  * [UCOSPLogAlexHochheiden](UCOSPLogAlexHochheiden) Alex Hochheiden, University of Lethbridge
    + [issue 862 Remove unneeded warnings in build] (https://github.com/umple/umple/issues/862) (Closed)
    + [issue 877 adding automatic build for new Umple Eclipse plugin](https://github.com/umple/umple/issues/877) (Closed)
    + [issue 751 Replacing the current build system with Gradle](https://github.com/umple/umple/issues/751)
  * [UCOSPLogEdmundLuong](UCOSPLogEdmundLuong) Edmund Luong, Western University
    + [issue 834 Duplicate methods generated when a class implements an interface and has association]  (https://github.com/umple/umple/issues/834) (In progress)
    + [issue 707 Browser-based editor for Umple based on Orion] (https://github.com/umple/umple/issues/707) (Term project)
    + [umple.orion] (https://github.com/umple/umple.orion)
  * [UCOSPLogMarcdeNiverville](UCOSPLogMarcdeNiverville) Marc de Niverville, University of Toronto
    + [issue 853 different behaviour for activities and actions] (https://github.com/umple/umple/issues/853) (Closed)
    + [issue 600 Allow generation of diagrams using third-party diagramming tools] (https://github.com/umple/umple/issues/600)
  * [UCOSPLogTylerLaporte](UCOSPLogTylerLaporte) TylerLaporte, Western University
    + [issue 767 Duplicate lines produced when a class with a many to many association has subclasses] (https://github.com/umple/umple/issues/767) (Closed)
    + [issue 908 state machines' guard doesn't react properly when there are minus numbers] (https://github.com/umple/umple/issues/908) (Closed)
    + [issue 886 Composed states unrecognized] (https://github.com/umple/umple/issues/886) (Closed)
    + [issue 819 Umple doesn't react properly to definition of guards] (https://github.com/umple/umple/issues/819) (Closed)
+ [issue 870 wrong code generation for guards because of misinterpreting method calls](https://github.com/umple/umple/issues/870)
    + [issue 883 HIGH PRIORITY. Multiple null generated in some state machines.] (https://github.com/umple/umple/issues/883) (Closed)
    + [issue 789 Umple doesn't parse a guard with a string variable and equal operation](https://github.com/umple/umple/issues/789) (Closed)
    + [issue 766 inconsistency of calling of exit and entry in state machine self transitions](https://github.com/umple/umple/issues/766) (Closed)
    + [issue 760 Duplicate guarded transition allowed in Umple] (https://github.com/umple/umple/issues/760)
    + [issue 796 wrong code geneartion for state machine guards](https://github.com/umple/umple/issues/796) (Closed)

### Jan-Apr 2016 (Code Sprint in Toronto)

  * [UCOSPLogVictoriaLacroix](UCOSPLogVictoriaLacroix) Victoria Lacroix, Laurentian University
    + [issue 650 Separate tabs do not appear for auxiliary files](https://github.com/umple/umple/issues/650) (Closed)
    + [issue 608 Generating methods for abstract classes wrong*](https://github.com/umple/umple/issues/608) (Closed)
    + [issue 680 after/before for several operations at the same definition doesn't work](https://github.com/umple/umple/issues/680) (Closed)
  * [UCOSPLogMorganRedshaw](UCOSPLogMorganRedshaw) Morgan Redshaw, University of Alberta
    + [issue 548 Trying to disable text editor with shortcut opens a new tab](https://github.com/umple/umple/issues/548) (Closed)
    + [issue 599 Associations between a class and a class heirarchy causes association variable duplication in PHP](https://github.com/umple/umple/issues/599)
    + [issue 673 Make GraphViz the default for generated diagrams](https://github.com/umple/umple/issues/673)
    + [issue 697 Error due to UmpleToJava JET template changes] (https://github.com/umple/umple/issues/697)
    + Looking into converting from Jet to Umple's internal templates
  * [UCOSPLogMichaelKmicik](UCOSPLogMichaelKmicik) Michael Kmicik, University of Alberta
    + [issue 516 Not telling developers about having extra code] (https://github.com/umple/umple/issues/516) (Closed)
    + [issue 656 a wrong warnning for two events in a state machine with the same name but different parameters] (https://github.com/umple/umple/issues/656)
    + [Issue 663 A state machine with an event already defined as a method](https://github.com/umple/umple/issues/663)
    + [Issue 690 State machine code generation issuing incorrect warning for duplicate state transitions](https://github.com/umple/umple/issues/690)
  * [UCOSPLogMatthewRodusek](UCOSPLogMatthewRodusek) Matthew Rodusek, Wilfrid Laurier University
    + [issue 602 Umple command line compiler requires the generator language specified with exact case](https://github.com/umple/umple/issues/602) (Closed)
    + [issue 592 Multi-line comments cause unrunnable ruby code to be generated] (https://github.com/umple/umple/issues/592) (Closed)
    + [issue 295 Delete method does not work properly if "one-one" and "one-fixed" associations existed together] (https://github.com/umple/umple/issues/295)
    + Proof-of-concept plugin architecture. Issue to be set up for this.
  * [UCOSPLogShikibMehri](UCOSPLogShikibMehri) Shikib Mehri, UBC
    + [issue 410 Generate warning when a before or after statement doesn't match any methods*](https://github.com/umple/umple/issues/410) (partially fixed)
    + [issue 686 After/before incorrectly generates warnings when inserting into Umple generated methods for associations](https://github.com/umple/umple/issues/686)
    + [issue 689 Arrays marked const lose their array qualifier in translation](https://github.com/umple/umple/issues/689)

### Sep-Dec 2015 (Code Sprint in Vancouver)

  * [UCOSPLogCurtisMeerkerk](UCOSPLogCurtisMeerkerk) Curtis Meerkerk, Simon Fraser University
    + [issue 508 association class semantics](https://github.com/umple/umple/issues/508)
    + [issue 601 Php generates wrong code for events](https://github.com/umple/umple/issues/601)
  * [UCOSPLogAdamKereliuk](UCOSPLogAdamKereliuk) Adam Kereliuk, University of Windsor
    + [issue 411 tabs for generated code in umpleonline](https://github.com/umple/umple/issues/411) (Pull request being tested)
    + [issue 221 CodeMirror improvements for UmpleOnline - Highlighting](https://github.com/umple/umple/issues/221)
    + [issue 222 CodeMirror improvements for UmpleOnline: Syntax assist.autocomplete](https://github.com/umple/umple/issues/222)
  * [UCOSPLogMatthewFritze](UCOSPLogMatthewFritze) Matthew Fritze, University of Alberta
    + [issue 395 implement a suite of graph walking and analysis algorithms] (https://github.com/umple/umple/issues/395)
    + [issue 529 italics for abstract in diagrams](https://github.com/umple/umple/issues/529) (Closed)
    + Working on a School example for UmpleOnline
  * [UCOSPLogAymenBenRkhis](UCOSPLogAymenBenRkhis) Aymen Ben Rkhis, Dalhousie University
    + [issue 449 inherited attributes in keys](https://github.com/umple/umple/issues/449) (closed)
    + [issue 603 Ruby appears twice in Umple command line compiler options list]
(https://github.com/umple/umple/issues/603) (closed)
    + [issue 604 Fix user manual pages that refer to Google Documents](https://github.com/umple/umple/issues/604) (closed)
    + [issue 655 Using Immutable key generates invalid Java code](https://github.com/umple/umple/pull/655) (closed)
    + [~~issue 643 first build failing~~] (https://github.com/umple/umple/issues/643) (Closed by Kevin)

### Jan-Apr 2015 (Code Sprint in Vancouver)

  * [UCOSPLogKevinBrightwell](UCOSPLogKevinBrightwell) Kevin Brightwell, Western University
  * [UCOSPLogWarrenMarivel](UCOSPLogWarrenMarivel) Warren Marivel, University of Toronto
  * [UCOSPLogXinxinKou](UCOSPLogXinxinKou) Vivian Xinxin Kou, Dalhousie University
  * [UCOSPLogJohnZwiep](UCOSPLogJohnZwiep) John Zwiep, Simon Fraser University
  * [UCOSPLogAshleyHerman](UCOSPLogAshleyHerman) Ashley Herman, University of Regina

### : Sept-Dec 2014 (Code Sprint in Toronto)

  * [UCOSPLogEllenArteca](UCOSPLogEllenArteca) Ellen Arteca  - Laurentian University
  * [UCOSPLogMarkGalloway](UCOSPLogMarkGalloway) Mark Galloway  - University of Alberta
  * [UCOSPLogNabilMaadarani](UCOSPLogNabilMaadarani) Nabil Maadarani  - University of Ottawa
  * [UCOSPLogKarinNg](UCOSPLogKarinNg) Karin Ng  - University of Toronto
  * [UCOSPLogAlexRingeri](UCOSPLogAlexRingeri) Alex Ringeri  - University of New Brunswick
  * [UCOSPLogAlexiTurcotte](UCOSPLogAlexiTurcotte) Alexi Turcotte  - Laurentian University

### Jan-April 2014 (Code Sprint at Facebook in Califormia)

  * [UCOSPLogTylerMcConnell](UCOSPLogTylerMcConnell) Tyler McConnell  - Wilfrid Laurier University
  * [UCOSPLogAdriaanSchuffelen](UCOSPLogAdriaanSchuffelen) Cody Schuffelen - UIUC
  * [UCOSPLogEricTelmer](UCOSPLogEricTelmer) Eric Telmer - Carnegie Mellon University
  * [UCOSPLogCHANChunKit](UCOSPLogCHANChunKit) Tommy (Chun Kit) CHAN - MIT
  * [UCOSPLogCharlesWang](UCOSPLogCharlesWang) Charles Wang - Cornell

### Sept - Dec 2013 (Code Sprint at Mozilla in Toronto)

  * [UCOSPLogKenanKigunda](UCOSPLogKenanKigunda) KenanKigunda  - U. Alberta
  * [UCOSPLogJeanChristopheCharbonneau](UCOSPLogJeanChristopheCharbonneau) Jean-Christophe Charbonneau - Bishop's
  * [UCOSPLogTianyuanChu](UCOSPLogTianyuanChu) Tianyuan Chu - SFU
  * [UCOSPLogMarcAntoineGosselinLavigne](UCOSPLogMarcAntoineGosselinLavigne) Marc Antoine Gosselin-Lavigne - UNB
  * [UCOSPLogGregHysen](UCOSPLogGregHysen) Greg Hysen - U. Waterloo
  * [UCOSPLogFiodarKazhamiaka](UCOSPLogFiodarKazhamiaka) Fiodar Kazhamiaka - U. Waterloo

### Jan - April 2013 (Code Sprint at Facebook in Palo Alto)

  * [UCOSPLogGabrielBlaisBourget](UCOSPLogGabrielBlaisBourget)  USherbrooke
  * [UCOSPLogGeoffreyGuest](UCOSPLogGeoffreyGuest) BishopsU - ubuntu
  * [UCOSPLogRobinJastrzebski](UCOSPLogRobinJastrzebski) URegina - Mac or Win7
  * [UCOSPLogQuinlanJung](UCOSPLogQuinlanJung) UBC - Mac
  * [UCOSPLogBlakelyQuebecDesloges](UCOSPLogBlakelyQuebecDesloges) Laurentian - Win

### September - December 2012 (Code Sprint at University of Waterloo)

  * [UCOSPLogStuartErskine](UCOSPLogStuartErskine)  Development platform: Windows Vista
  * [UCOSPLogThomasMorrison](UCOSPLogThomasMorrison) Development platform: Windows 7 64 bit (Have Fedora on another partition however)
  * [UCOSPLogAndrewPaugh](UCOSPLogAndrewPaugh) Development platform: Linux (ArchLinux) 64 bit
  * [UCOSPLogRussellStaughton](UCOSPLogRussellStaughton) Development platform: Windows 7 (64-bit); Virtualization an option.
  * [UCOSPLogSachaBagasan](UCOSPLogSachaBagasan) Development platform: Linux
  * [UCOSPLogChristopherHogan](UCOSPLogChristopherHogan) Development platform: Windows 7 64 bit

### January - April 2012 (Code Sprint in Vancouver at UBC)

  * [UCOSPLogAdamDzialoszynski](UCOSPLogAdamDzialoszynski)
  * [UCOSPLogJamesZhao](UCOSPLogJamesZhao)
  * [UCOSPLogSonyaAdams](UCOSPLogSonyaAdams)
  * [UCOSPLogJordanJohns](UCOSPLogJordanJohns)
  * [UCOSPLunaLu](UCOSPLunaLu)
  * [UCOSPSongBaeChoi](UCOSPSongBaeChoi)

### September - December 2011 (Code Sprint at University of Toronto)

Logs were not yet used for this group.