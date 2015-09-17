# Introduction
Here you will find information to guide you in installing the Umple Eclipse Plug-in, in order to develop systems using Umple.

Eclipse is not the only way to use Umple. You can also use [Umple Online](http://try.umple.org) or a plain text editor and a [command-line version of Umple](http://cruise.site.uottawa.ca/umpleonline/download_eclipse_umple_plugin.html). However using the Eclipse editor will enable you to make fewer errors (because you will have syntax assist) and to compile large, complex Umple systems. The Eclipse-based Umple Editor does not yet, however have a graphical UML editor for Umple; for that capability, you will have to use  [Umple Online](http://try.umple.org)


## Step 0: Prerequisite: Java

To compile code with Umple you need the Java Runtime Environment and Java Development Kit. On some operating systems, this comes already installed. On Mac OS X, if it is not installed, you will be prompted to install it when you attempt to run a Java application such as Eclipse:

If you do not yet have Java installed You can download the JRE and JDK from: http://www.oracle.com/technetwork/java/javase/downloads/index.html

It is recommended that regardless of what version of Java you currently have, you update to the latest Java  SE 7. Simply download it and install. On a Mac, after installing, you will need to run the 'Java Preferences' app from your 'Applications/Utilities' folder, and drag 'Java SE 7' to the top of the list, to ensure that versin always runs.


## Step 1: Downloading and running correct version of Eclipse

NOTE: It is possible to develop with Umple without Eclipse, and to do everything from the command line. If you want to do that, you can visit http://dl.umple.org and download only the command line compiler.

To set up Eclipse for Umple, download, install and run the latest  version of Eclipse with **modelling tools**  from http://eclipse.org/downloads/.

You will need to obtain 64 bit Eclipse if you have 64 bit Java, or 32 bit Eclipse if you have 32 bit Java.

The instructions below apply to the Kepler release of Eclipse (as of May 14th 2014), although they may still work in earlier Eclipse versions.

When you initially run eclipse you will be prompted to choose a workspace. This is simply the location at which you would like to save all your projects now and in the future. (If you are planning to modify umple itself, then see [DevelopmentSetUp](DevelopmentSetUp) for suggestions regarding this)

## Step 2 Manually installing the needed components for Umple

PREREQUISITE: Eclipse Kepler version with Modeling tools running, as described above.

  * Download the latest cruise.umple.eclipse\_X.X.X.jar release, See [the Umple Downloads Page](http://dl.umple.org) for download locations.

  * Place the jar you just downloaded into your Eclipse Plug-in Folder. This is a subdirectory of your Eclipse directory.
    * **Note**: In Eclipse Mars, this folder is `dropins/` not `plugins/` 

  * Start Eclipse again.

  * You should be done. Verify that little red U icons appear at the top of the main panel. If they do not appear, then the plugin must be incompatible. Please contact us for help, giving details of the Eclipse version, the Java version and the operating system version.

## To try out Umple, here are some steps (this is largely for those new to Eclipse)

  * When you first start Eclipse, you will se Package Explorer on your left. Bring up the contextual menu in this, and select 'New / Project...'

  * Within the New Project dialog, select 'General', then under this 'Project', then 'Next>'

  * Give the project a name and click finish.

  * Now, in the contextual menu of the new project select 'Import...'

  * Pick a source of Umple files from the dialog that appears. For example, if you want to pick them from the file system, use 'General' and 'File System' then browse to a directory and pick the directory. If you do not have any Umple files yet created, you can make one and call it Test.ump, and put the code "class X{}" inside it. There are many examples of Umple at http://examples.umple.org

  * To edit Umple files, select a file and double-click, or choose Open With / Umple Editor. If you see a prompt 'Do you want to add the Xtext nature to the project' then indicate 'yes'.

  * To compile Umple files, click on one of the .ump files, and select the red 'Compile Umple' icon (a little red 'U') in the toolbar. You will see java code created in your project. If you get an error, create an empty '.classpath' file in your umple directory if none exists.

**It should create a file called X.java**

## You want to become a developer of Umple?

If you want to contribute changes to Umple you would now want to look at page [DevelopmentSetUp](DevelopmentSetUp) to learn how to edit and compile Umple itself.


## Problems?

If you have problems, consult the [Umple user manual](http://manual.umple.org) and [other pages in this wiki](http://wiki.umple.org). You should also consult the [list of issues](http://bugs.umple.org) to see if you have encountered a known problem. If all else fails, send a message to the [Umple Help mailing list](http://groups.google.com/group/umple-help).

## Umple Update Site

The following should not be used currently, but the instructions are being maintained here so they are not forgotten.

### Step 2 (Alternative): Using the Umple Update Site to install Eclipse

DO NOT FOLLOW THESE DIRECTIONS FOR NOW - the update site is not up to date

PREREQUISITE: Eclipse Indigo Modeling tools running, as described above.

This option to install Umple allows you to _automatically_ get Umple updates into your Eclipse installation.

  * Open the Install New Software dialog (Help -> Install New Software)

  * Add the Umple update site: http://cruise.site.uottawa.ca/umpleonline/UmpleUpdateSite/

  * The dialog will prompt you to name the site; call it Umple

  * Now that you have added the Umple update site, select the following features from the Umple update site: UmpleEditorAndCompiler

  * Click Next.

  * Review the items to be installed, accept any agreements,  and click Finish.

  * Acknowledge that you trust the security certificate and Click OK.

  * Accept to restart Eclipse to make the changes effective.