# Help for those using Umple to model and program

The entries below are for _users_of Umple , i.e. those who want to model or program various types of systems using Umple.

  * [How to install the Eclipse Plugin for Umple. Note that we have developed an XText based plugin that will soon supercede this.](Install_Eclipse_Plugin.md)

  * [Representing basic attributes and associations (Umple tutorial 1 from Tim Lethbridge's Blog)](http://tims-ideas.blogspot.com/2010/11/umple-tutorial-1-basic-attributes-and.html)

  * [Basic state machines (Umple tutorial 2 from Tim Lethbridge's Blog)](http://tims-ideas.blogspot.com/2011/04/umple-totorial-2-basic-state-machines.html)

  * [Umple mixins. (Umple tutorial 3 from Tim Lethbridge's Blog)](http://tims-ideas.blogspot.com/2011/06/umple-tutorial-3-mixins.html)

  * [A wide variety of examples](Examples.md)

  * [VIDEO A: Using UmpleOnline](http://www.youtube.com/watch?v=welHeEqEM7Q) Tim Lethbridge walks you through the features of the UmpleOnline website, including editing models textually and graphically, and generating Java code.

  * [VIDEO B: Developing a simple library system with Umple](http://www.youtube.com/watch?v=HLWML9YSD_U) This demonstrates writing a system textually in Umple that incorporates UML associations, attributes and state machines, as well as a little embedded Java code. The tool used is UmpleOnline. The video also shows how to look at the generated API.

  * [VIDEO C: Basic syntax for associations (with an explanation of multiplicity) and generalization](http://www.youtube.com/watch?v=HIBo0ErCVtU)

  * [VIDEO D: An in-depth look at state machines, both in UML and Umple](http://www.youtube.com/watch?v=mFczzVkTZ9g) This video explores a UML state machine for a garage door, and its Umple equivalent. It illustrates concepts such as events, transitions, guards, entry actions, exit actions and do activities.

  * [umplerun](umplerun.md)(.jar) A command line tool for executing commands against an umple model.

# Help for those developing and improving Umple

This section helps show you to enhance, edit and fix Umple itself.  For example, perhaps you are extending the language with new constructs, or adding additional testing, or fixing a bug.

We suggest that the first thing you do is to learn to use Umple, as described above. Then you can learn to improve it by becoming a contributor, as described below

  * [Umple on Google Code - Go here to explore the code base and all the Wiki entries](https://code.google.com/p/umple/)

  * UPDATED VIDEO 1: Setting up Eclipse so that you can become a developer of Umple (Indigo) - YouTube Video Below.  This is an updated video to the one below by Miguel showing how to install Umple within Eclipse's latest version Indigo.  Run time 2:27 minutes.

<a href='http://www.youtube.com/watch?feature=player_embedded&v=qN8L1iKlgvs' target='_blank'><img src='http://img.youtube.com/vi/qN8L1iKlgvs/0.jpg' width='425' height=344 /></a>

  * Previous version [VIDEO 1: Setting up Eclipse so that you can become a developer of Umple.](http://www.site.uottawa.ca/~tcl/video/SettingUpEclipseToDevUmple.mp4) Andrew Forward demonstrates the first steps of setting up your development environment in order to make some changes to the language. It illustrates pointing Eclipse at the checked-out subversion repository, setting up an Eclipse project pointing to relevant directories in that project. It is suggested that you copy this URL and point your video player, such as QuickTime to it so it will stream to you. Total download file size 215MB. Run time 28 minutes.

  * [Development Setup](DevelopmentSetUp.md)

  * [VIDEO 2: Installing the Eclipse Umple Plugin. This allows you to compile Umple from within Eclipse. File size 50 MB. Run time 9 minutes.](http://www.site.uottawa.ca/~tcl/video/InstallingUmpleEclipsePlugin.mp4)

  * [Installing the Eclipse Plugin](Install_Eclipse_Plugin.md)

  * [Compiling Umple against the Correct Version of Umple](CompilingUmpleAgainstCorrectUmple.md)

  * [Building your project](BuildingYourProject.md)

  * [VIDEO 3: Setting up Ant.](http://www.youtube.com/watch?v=SfKU_NZJRms) Ant is used to build Umple, however it is important to have the right version and plugins. If you have trouble, this video will show you some of the steps we took to get the right version of ant and certain plugins installed.  YouTube video. Run time 8:40.

<a href='http://www.youtube.com/watch?feature=player_embedded&v=SfKU_NZJRms' target='_blank'><img src='http://img.youtube.com/vi/SfKU_NZJRms/0.jpg' width='425' height=344 /></a>

  * [VIDEO 4: Extending the Umple Grammar and Populating the Metamodel.](http://www.site.uottawa.ca/~tcl/video/ExtendingUmpleGrammarAndPopulatingMetamodel.mp4) This shows, in particular our rigorous adherence to test-driven development. Size 330MB. Run time 59 minutes.

  * [How to run automatic test suites for Umple](HowToRunAutomateTestSuitesForUmple.md)

  * [EditingGenericJetTemplates](EditingGenericJetTemplates.md)

  * [Configuring Jet Projects](ConfigureJetProjects.md)

## SVN Help

SVN (Subversion) is the version control tool that we use with this Google Code website. The following are some advanced tips that have been found useful by developers of Umple.

  * [IgnoreFilesWithSvn](IgnoreFilesWithSvn.md)

  * [OnlyAddCurrentDirectoryAndNotRecursiveInSvn](OnlyAddCurrentDirectoryAndNotRecursiveInSvn.md)

  * [MakeEclipseIgnoreSvnDirectories](MakeEclipseIgnoreSvnDirectories.md)

## Git Help

Note that Git is used only for those maintaining our build server.

  * SVN has up/commit, GIT has [Push/Pull](http://alblue.bandlem.com/2011/03/git-tip-of-week-pushing-and-pulling.html)

  * Creating shortcuts using [Aliases](http://alblue.bandlem.com/2011/04/git-tip-of-week-aliases.html)

  * Dealing with [Branches](http://alblue.bandlem.com/2011/04/git-tip-of-week-branches.html)

<a href='Hidden comment: 
Please add back once we have real examples.
= Tutorial Ideas (Empty Pages) =

The following tutorials have not been written yet, or have not be converted into Wiki format
* [Tutorial_SettingUpDevelopmentEnvironment]
* [Tutorial_AddNewLanguageFeature]
* [Tutorial_CreateNewUmpleBuild]
* [Tutorial_Updating_Umple_Xtext_Editor]
* [Limitations]
* [Trouble_Shooting]
* [Architecture]
'></a>