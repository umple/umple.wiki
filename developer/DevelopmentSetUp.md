# Introduction

The instructions below describe how to set up your environment if you want to contribute
changes to the Umple project using Eclipse. You can work with Umple using another IDE, but most
people will use Eclipse or the command line.

The following is a discussion of the technical setup. You will also need to [understand the processes and best practices required to contribute properly to Umple](ContributionProcessToUmple)


## Step 1: Set up Eclipse and install pre-requisites

Follow the instructions on the page [Install Eclipse Plugin](InstallEclipsePlugin)

  * Install Java 8 or greater

  * Install Apache Ant if not installed already

  * Install the latest Ruby

  * Install the latest PhP 5+  

### Windows Installation:

This will run through simple steps for installing the prerequisites for development:

1. Install Oracle JDK8 [Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
  * 
1. Install [Chocolatey](https://chocolatey.org/)
1. Run the following scripts in an **Administrative** PowerShell (each should be run individually):

    ```powershell
    choco install ant git
    choco install ruby --version=2.2.3
    choco install php --version=5.6.17
    ``` 

    You will be asked to "accept running of scripts," agree.
1. Adjust your environment variables:
  1. Add the following to your `PATH` variable: 
    * `C:\Ruby22\bin`
    * `C:\tools\php`
    * `C:\ProgramData\chocolatey\lib\ant`
  2. Create the `JAVA_HOME` and set it to be the location of your JDK installation, likely `C:\Program Files\Java\jdk1.8.0_65\' (the `65` may be different)


### OSX

You have several options to obtain Java, php, ant and Ruby. Homebrew below can install them all. Before following the instructions below, see what you already have installed. Java can be installed directly by downloading the latest jdk from Oracle. Php is already installed with the latest MacOS so you do not normally need to install it separately.

1. Install [Homebrew](http://brew.sh/)
2. Run: 

    ```bash
    brew tap caskroom/cask
    brew update 
    brew install php ant ruby
    brew cask install java
    ```  

### Linux

For Ubuntu-based distributions:

1. Run: 
    ```bash
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install ant git php5-common php5-cli ruby-rvm oracle-java8-installer

    rvm use 2.2
    ``` 

## Step 2a: Set up your configuration management repository

  * Create a directory where you want the Umple code to reside, cd to that directory and check out the Umple code from the Github repository - https://github.com/umple/umple.git
    * If you are not familiar with Git, the following links may be useful: [Atlassian Git](https://www.atlassian.com/git/tutorials/) or [Github Guides](https://guides.github.com/activities/hello-world/)

## Step 2b. Do a command-line build.

Run the following in the 'build' directory in the trunk

  * Run: `ant -Dmyenv=local bootstrap`, this installs Ivy and Ant contrib. This is only required once ever (however, it is idempotent and causes no problems with more invocations)

  * Run `ant -Dmyenv=local -f build.umple.xml first-build` -- this gets the Umple compiler used to compile Umple itself, which is obtained from the most recent successful push to git and built by http://cc.umple.org, and stored at http://dl.umple.org . You only need to do this the first time you compile, and then to grab the latest release.

  * Run `ant -Dmyenv=local` -- This is called a 'full build' and uses the compiler you most previously downloaded. From now on, you normally just do this.

On Windows replace 'local' above with 'wlocal', so

  * `ant -Dmyenv=wlocal`

  * See the instructions at the end entitled 'Command Line building of Umple using Ant' for more command line options, if you plan to regularly use the command line.

## Step 3a: Start up Eclipse

* As your workspace for Eclipse, choose the trunk of your checked-out working copy of Umple. Using the Working Copy directory as your Eclipse workspace is not mandatory, but will simplify some steps.  
* Install [IvyDE](https://ant.apache.org/ivy/ivyde/download.html)
  - Open the Eclipse preferences, select "Ivy -> Settings"
  - For the "Ivy settings path," select `build/ivysettings.xml` via the "File System..." button
  - Close the dialogs

_When you declare a directory to be your workspace, Eclipse places a hidden file there called `.metadata` to keep track of various Eclipse properties._

## Step 3b: Create a new java project called cruise.umple as follows:

**Eclipse instructions are out of date, please update as available**

This will be the first of several project pointing to your checked-out code.

  * Select New / Java Project...

  * Enter the Project name: `cruise.umple` (If you have followed the directions above and are using the Working Copy directory as your workspace, then leave 'Use default location' checked, otherwise uncheck the "Use default location" and point the location to the correct directory.)

  * Right click the `cruise.umple` project, select `Configure -> Add Ivy Dependency Management`
    ![Add Ivy Dependency Management](img/tutorials/development-setup/add_ivy_mgmt.png)

  * Right click the project again, select `Build Path -> Add Libraries...`
    - Choose `IvyDE Managed Dependencies`
      ![Select Add Libraries...](img/tutorials/development-setup/select_ivyde.png)
    - Click `Next`, this displays the Ivy configuration dialog
      ![Configure Ivy Dialog](img/tutorials/development-setup/ivy_dialog.png)
    - Using the "File System..." button for the Ivy File, select `build/ivy.xml`
    - For "Configurations," select the following: 
      ![Ivy Configurations](img/tutorials/development-setup/conf_list.png)
    - Close the dialog

## Step 4: Additional projects

Next, you need to add other subdirectories of the umple trunk as projects. You can repeat the above process or do the following. At the very least you need to add cruise.umple.nebula.

  * Right click on the cruise.umple project

  * Select Import / General / Existing Projects Into Workspace

  * Choose Next

  * Browse for your working copy directory (as soon as you do this, it should select your Working Copy directory)

  * De-select projects that you have no involvement with.  The most important ones you will need are cruise.umple.nebula. Ensure any other projects in which your are planning to work remain selected. Press Finish.

  * Right click the cruise.umple project and choose 'Build Path -> Configure Build Path'

  * Go to the "Projects" Tab and add the project cruise.umple.nebula, as well as any other cruise.umple* project.

  * Go to the "Source" Tab and make sure that ONLY the following source folders are listed: 
    1. cruise.umple/src-gen-jet
    2. cruise.umple/src-gen-umple 
    3. cruise.umple/test
    Remove the other folders by selecting the undesired folder and then clicking on the "Remove" button. Note that this will not physically delete the folders or their content, we are just marking those folders as normal folders instead of source folders.

  * Remain in the same "Source" Tab, select the first folder "cruise.umple/src-gen-jet", expand it and verify that there are no excluded folders. Do the same but this time for the "cruise.umple/src-gen-umple" folder.

![http://umple.googlecode.com/svn/wiki/images/source_eclipse.png](http://umple.googlecode.com/svn/wiki/images/source_eclipse.png)

  * Go to the "Order and Export" tab and move the "JRE System Library"  to the top of the list. Then press OK.

  * Click on the "OK" button to exit the properties page.

  * If you imported a UmpleToXxxx project (a Jet project) then right click it -> Properties -> Jet Settings and ensure that the Template container is "templates" and the Source container is "src". Press OK.

  * At this point, your "cruise.umple" project should show no errors in eclipse.

## Step 5: Install JET

Note: You require this if you are planning to work on the JET templates used for code generation (files with .jet extension).
  1. Go to the menu "Help" in your eclipse and choose "Install New Software".
  1. Click on the "Add" button.
  1. In the Location field, insert `http://download.eclipse.org/modeling/m2t/updates/releases/`
  1. Select the latest M2T JET version (1.1.1 as of 09/09/2014), and click Next.
  1. Follow the wizard instructions to complete the installation, and accept the "alternate solution" that gets suggested.


If the installation fails because of a dependency on UML2, follow the instructions from http://stackoverflow.com/a/14815258, restart your Eclipse, and try again.

## Step 6: Building and testing

  * Clean and build your project (Project menu / Clean)

  * Use Umple to generate all .ump source files. You do this by compiling this file: cruise.umple/src/Master.ump

  * Since the above regenerates many files externally, refresh your projects. Select the projects and Press F5 or right click and select Refresh.

  * Run all the tests in Umple to make sure they are passing as follows:

  * Run tab -> Run configurations -> Junit

  * Name: _AllTest (you can name this test anything)_

  * Run all tests in the selected project, package, or folder: cruise.umple

  * Set Test Runner: junit 4

  * click Run

The source code must compile at this point and the projects shouldn't have error markers.

### Troubleshooting failed junit tests

If you just ran the junit tests from the cruise.umple project, and everything is failing (or some things are failing) try the following:

  * Run a full build (from the command line, see below for this)
  * Refresh Eclipse Projects (F5).  This is important, as when you run a build it changes the Umple version and Eclipse doesn't automatically reflect this.  Since the version is different the tests will fail.

### Description of Umple Projects

There are Seven core Eclipse projects.

**cruise.umple**  // core, depends on Umple-Java,PhP,Ruby.

This is the core Umple project.  This project includes all Umple core files, such as the Grammar, the parser, the compiler, and all test files.

**cruise.umple.nebula**  This project is used for code generation.

**cruise.umple.eclipse** Project that has been replaced by cruise.umple.xtext.ui.

**cruise.umple.xtext** Project that contains all code for the parser, lexer and the code generated by the Xtext workflow (not UI).

**cruise.umple.xtext.ui** Project that contains all UI code for the  Umple Editor and Umple Actions.

**UmpleOnline** Our PHP Web Application that brings you umple on the Web.


**UmpleToJava** The JET template project for Java code generation.


**UmpleToPhP** The JET template project for PHP code generation.


**UmpleToRuby** The JET template project for Ruby code generation.


Note: Master.ump file is the root file that calls all files that is needed for Umple to build.


## Extra Details of Step 2b: Command Line building of Umple using Ant

### General Notes About Ant

Umple developers use ant scripts to build the system. We frequently run these from the command line, although they can be run within Eclipse. See the next section if you need to install ant on your system.

The Ant scripts are found in the ./build directory. build.umple.xml is the central file. Open it up and you will see the targets that you can choose to build.

Note:  On some environment setups you may find that running ant fails to do with taskdef's, to get around this ensure that you have the appropriate files in your ant lib directory:

```
/usr/share/ant/lib
```

If you installed ant using Homebrew on Mac OSX, the default ant directory will be:

```
/usr/local/Cellar/ant
```

In here you will want "ant-contrib-1.0b3.jar" which can be acquired here:

```
http://umple.googlecode.com/files/ant-contrib-1.0b3-bin.tar.gz
```

Untar the file:

```
tar -zxvf ant-contrib-1.0b3-bin.tar.gz
```

For convenience I moved the extracted directory to home, if you do not you will have to change the command for which you copy from later on.

Now you need to move this to the ant lib directory, so first ensure you are in that directory:

```
cd /usr/share/ant/lib
```

And now copy it over (you need to be superuser):

```
sudo cp ~/ant-contrib/ant-contrib-1.0b3.jar .
```

Note:  The above command is assuming you moved the extracted tar file into your home directory.

### Bootstrap / Resetting Umple Generated Code (src-gen-umple)

We no longer commit the generated code within the repository (remember Umple is written in itself and generates Java).  Because of this, you need to bootstrap your environment and compile those into your system.

```
ant -Dmyenv=local -f build.umple.xml first-build
```

For more details, the first-build uses the target **resetUmpleSelf**, which will build the system against ./lib/umple.jar; whereas the ant tasks below are built on the newly minted version which is stored (but not version controlled) in ./dist/umple.jar (and the target is **umpleSelf**).  Both can be used interchangeable

(**a small lie, as you might add new features that Umple then takes advantage of).**

### Useful Ant Commands

To quickly compile and build, but skip the tests temporarily:

```
ant -Dmyenv=local -f build.umple.xml umpleSelf compile packageMainJar
```

or to build all jar files, including the ones used in UmpleOnline

```
ant -Dmyenv=local -f build.umple.xml umpleSelf compile packageJars
```

If the above fails, check that JAVA\_HOME is set to your JDK1.8 folder.

```
echo $JAVA_HOME
```

To set it, figure out where your JDK1.8 folder is
```
 /usr/libexec/java_home -v 1.8
```

Set this in your ~/.bashrc (if you are using bash, otherwise the correct rc file for your shell), restart your terminal, and try a quick build again
```
export JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk1.7.0_25.jdk/Contents/Home"
PATH=$JAVA_HOME/bin:$PATH
```


After a quick build that is successful, then you can run the tests

```
ant -Dmyenv=local -f build.umple.xml template.test
```

Search for the word 'fail' Don't rely on the phrase 'BUILD SUCCESSFUL'.

If you get test errors, you will find an analysis of test results in

```
dist/qa/cruise.umple/index.html
```

If you want to do a complete build simply do this:

```
ant -Dmyenv=local
```

Those in the Windows environment should use the following command due to issues with Rake:

```
ant -Dmyenv=wlocal
```

Once again, don't rely on BUILD SUCCESSFUL. Search for the word 'fail'

The above will not copy the jars to your local UmpleOnline. If you want to do that, then do the following

```
ant -DshouldPackageUmpleOnline=true -Dmyenv=local -f build.umple.xml packageUmpleonline
```

## Troubleshooting

### Upgrading to Java 1.8 on Mac OSX

Check your Java version

```
  java -version
```

If you don't have at least 1.8 then please upgrade by downloading the JDK from the Oracle site


### Obtaining Ant on Windows machines

  * You can download Ant for windows from: http://ant.apache.org/bindownload.cgi

  * After you have dowloaded the file, extract the contents into a folder. NOTE: the simpler the path the easier it will be for later steps for example C:\ANT.

  * Right click on My Computer -> Properties ->Advanced tab ->Enviornment Variables button
    * Under the System Variables  click NEW
    * varibale name: ANT\_HOME
    * variable value: C:\ANT (or which ever path you set in the earlier step)
    * click OK
    * Under System Variables find PATH in the Variable column
    * Add ;%ANT\_HOME%\bin; at the end of Variable value
    * click OK to finish

  * Open up the start menu and click Run -> open: cmd
In the Command prompt type ant -version and enter
> if the test result looks something like Apache Ant version 1.7.1 compiled on June 27 2008 then ANT is working correctly

  * Now that ANT is working, download the ant-contrib file from the downloads page. Extract it and move the ant-contrib .jar file inside into the "lib" folder of ANT.


**Problem**: when you run the command ant -version and you get the error "Unable to locate tools.jar..."

**Solution**: Locate where you intially downloaded the JDK and JRE. Once you have located both of the folders go into the JDK folder and search for tools.jar (It will likely be in the lib folder) Once you have found the tools.jar file copy it and paste it in the lib folder for the JRE and rpeat the last step in Checking ANT

## Next steps

You may want to [set up a local version of Umple Online](SettingUpLocalUmpleOnlineWebServer) so you can test your changes to UmpleOnline, and also test your compiler changes manually]

Here are some other technical topics that will help you as you work with the Umple development environment:

  * THE FOLLOWING NEEDS UPDATING
  * [Working with Subversion](https://code.google.com/p/umple/w/list?q=label:Svn)
  * [Working with Jet templates](https://code.google.com/p/umple/w/list?q=label:Jet)
  * [Working with Ant](https://code.google.com/p/umple/w/list?q=label:Ant)
  * [Build issues](https://code.google.com/p/umple/w/list?q=label:Build)
  * [Architecture](Architecture) and particularly [UmpleArchitectureTestingView](UmpleArchitectureTestingView)

Remember to read and understand the [process to follow to contribute to Umple](ContributionProcessToUmple)

Once you have got your environment set up, you can create patches and send them in to help improve Umple, [Details of how to do that are here](CreatingAndApplyingPatches).

Many other important topics are discussed in various wiki page