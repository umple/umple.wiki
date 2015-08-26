# Overview

This semester my work was focused around the Umplificator and various services that we could use to collect, display, and analyze data about the Umplification process.

# Deployment Instructions

## Get Prerequisites

#### 1. Set UMPLIFY\_DIR environment variable on the target machine
  * Set the an environment variable, _UMPLIFY\_DIR_, with an absolute path to the directory where you want all the Github projects downloaded to

#### 2. Build dlproj
  * Grab the code: ` git clone https://github.com/umple-ucsop/dlproj `
  * Build the project: ` cd ./build && ant -Dmyenv=local `
  * Copy _dist/dlproj.jar_ to your desired destination directory on the target machine

#### 3. Build the Umplificator
  * Grab the code: ` svn checkout http://umple.googlecode.com/svn/trunk/ umple-read-only `
  * Build the Umplificator: ` ant -Dmyenv=local -f build.umple.xml build-umplificator `
  * Copy the Umplificator from the _dist_ directory the desired destination directory on the target machine

#### 4. Setup the Web UI
  * Grab the code: ` git clone https://github.com/umple-ucosp/umplifyonline.git `
  * Use your preferred web server to serve up the public directory
    * For testing I use PHP's builtin server: ` php -S localhost:8080 `


## Run

#### 1. Download a set of Github projects
  * Copy the script from the [UmplifyProjectList](UmplifyProjectList.md) page
  * Paste it into a text editor on the desired host, and save it
  * To run the downloader, simply run the script. It will download all the projects into the directory specified by UMPLIFY\_DIR

#### 2. Get Umplificator scores for each project
  * Find the script the the checkedout Umple source here: ` <umple_dir>/cruise.umplificator/scripts/umplificator_all_projects.sh `
  * Start the script with the following command: ` umplificator_all_projects.sh ~/umplificator.jar` (Where _~/umplificator.jar_ is the path to your umplificator jar)
    * The script will score all the projeccts found in your UMPLIFY\_DIR directory

# What I Did

  * Windows specific bug during kickoff (core)
    * Whitespace was being generated differently on Windows and it was causing tests to fail
    * Issue686 (on Google Code) -- https://code.google.com/p/umple/source/detail?r=4949
  * dlproj
    * Umple (java) service to download projects from github to the local system with a specific directory structure (`<org>/<proj>/<version>`)
    * https://github.com/umple-ucosp/dlproj -- for full list of commits
    * [UmplifyProjectList](UmplifyProjectList.md) (My project list, and project downloading script)
  * Umplifyonline
    * Web interface to represent projects, umplifcator scores, and other data to do with comverting java projects into umple. Gathers this data from the local filesystem and displays it to end-users for analysis
    * https://github.com/umple-ucosp/umplifyonline -- for full list of commits
  * Improvements to the Umplificator (core)
    * Made a few usability improvements, stability improvements, and acted as a 'test subject' for the application
    * Issue 686 (on Google Code) -- https://code.google.com/p/umple/source/detail?r=5240
    * Issue 687 (on Google Code) -- https://code.google.com/p/umple/source/detail?r=5251
    * Issue 688 (on Google Code) -- https://code.google.com/p/umple/source/detail?r=5272
  * Umple tracer feature request (core)
    * While using the tracer feature in my work on the Umplificator, I had to work around an existing feature as it didn't provide all the functionality I needed. I wrote that information up into a feature request on my UCOSP log.
    * Request: [Log Entry](https://code.google.com/p/umple/wiki/UCOSPLogJohnZwiep#26_March_2015)
    * Commit of the changes based on my request: https://code.google.com/p/umple/source/detail?r=5277
  * Reported some issues I ran into:
    * Issue 672 (on Google Code)
    * Issue 704 (on Google Code)
    * Issue 705 (on Google Code)
    * Issue 706 (on Google Code)

# Next Steps

  * Create an Umple (java) service to replace the project download script
    * i.e. a service to find, schedule, and execute projects to download
  * Create an Umple (java) service to replace the scoring script
  * Add more features to umplify online
    * Misc. UI improvements
    * Trends
    * Access to Umplificator logs for each project
    * Data visualization tools
  * Continual improvements to the Umplificator using the test data collected from this project