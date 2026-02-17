# Setting up a local installation of UmpleOnline

Make sure you have completed the steps for [[DevelopmentSetUp]] before moving on to setting up UmpleOnline.

This page tells you how to create a local UmpleOnline web server.  There are two approaches to setting things up.  The longer process (step 3b) configures Apache on your machine and runs through a /etc/hosts mapping so that you can run off of port 80 (the default for websites), where your web server will always be running, even after rebooting.  The easier approach (step 3a) is to simply use the PHP built-in web server.

The following instructions are easiest if you are running MacOS or Linux. If you are running Windows, refer also to [this page](https://github.com/umple/umple/wiki/SettingUpLocalUmpleOnlineWebServerWindows).


# Step 1. Prerequisite: Doing a full build of Umple on your machine

The instructions on this page assume that you have cloned Umple from GitHub and have done a full build. Follow the [development setup instructions first, before setting up a local UmpleOnline](DevelopmentSetUp).

# Step 2. Prerequisite setup

## Step 2a PHP

Make sure Php is installed and available to the webserver; you should have already achieve this when you did a full build

If php is not installed then, on a mac use

```
brew install php
```

In Linux use apt or similar.

In Windows use Chocolatey (choco)


## Step 2b: Check other installations that should have been present when building

Verify you have Java (version 11 to 17), Ruby, Python 3, and TXL installed.


## Step 2c: Install Graphviz (if not done earlier).  

This installs the dot program which is part of graphviz and is needed for generating diagrams in UmpleOnline

Use apt or choco or brew, e.g.
```
   brew install graphviz
```

## Step 2d1 Install esbuild (which is needed by step 2e below). 

You can obtain esbuild here: https://esbuild.github.io/getting-started/#download-a-build
Make sure you install it in your path. This is not need to build the compiler, only for UmpleOnline

On a mac you can use brew:
```
  brew install esbuld
```

(note that previously the tool yuicompressor was used, but this was changed to esbuild in January 2026)


## Step 2d2 Install typescript (tsc) if not installed already on your computer. This is used in the UmpleCollaborationServer subsystem. 

```
  npm install typescript --save-dev
```

## Step 2d3 Install pandoc needed as of Feb 2026 to build parts of the user manual that are sourced from .md files. 

On Ubuntu
```
apt install pandsoc
```

On Windows
```
chocolatey install pandoc
```

On a Mac
```
  brew install pandoc
```



## Step 2e (repeated after every local build as needed): Give UmpleOnline access to your changes

When you modify UmpleOnline or the compiler, you will need to ensure that Jars are properly installed for your local version of UmpleOnline and that the Javascript is compressed using esbuild. The following does this.

```
   ant -DshouldPackageUmpleOnline=true -Dmyenv=local -f build.umple.xml packageUmpleonline
```

Note that the pumple script in dev-tools will do the above as well as the step 2f3. On mac and linux it is suggested that you add the dev-tools directory to your path,


## Step 2f Umple Execution using Docker

This step is new as of 2022.

### Step 2f1 Install Docker

Download and install Docker. Docker is available using tools like apt, brew etc.  A good approach on the Mac platform), is to locate Docker Desktop on the web and install it. Note that Docker takes considerable resources and time to install.

### Step 2f2 Setting up a configuration for Umple Execution.

Go to the UmpleCodeExecution directory in your umple installation/repo.

Copy the file config.cfg.template to file config.cfg

If you are only making one installation of UmpleOnline, you may not need to edit config.cfg much. However you should as a minumum change the first line where it says umplePath= to contain the full directory pointing to where you are storing data (the ump directory under your umpleonline directory). On Windows you will have to ensure a suitable temporary directory is indicated, rather than the default /tmp.

### Step 2f3 running the configuration for UmpleExecution.

On Linux and Mac run 

```
./setup.sh
```

On Windows you will have to run the Docker commands internal to that script (a cmd file should be written but has not yet)

This will set up the relevant Docker containers and start the Umple Execution environment. 

This command has to be run any time any of the code inside the UmpleExecution environment changes, or if Docker is restarted.

Hint: In the dev-tools directory there is a script called startexecdocker that can help with the above process on Linux and Mac if you put it in your path. The pumple script does both this step and step 2e


# Step 3 Run a web server using either method 3a or 3b

There are two alternatives here 3a (simple but needs restarting), and 3b (more complex but permanent)

## Step 3a. Using PHP's Built In Web Server (Suitable for testing; you will need to run this every time you restart your machine, in a dedicated terminal)

Use the following if only want to use UmpleOnline locally from time to time, otherwise see step 3b. You may want to test with this step first before trying step 3b because 3b can be more tricky.

```
cd UMPLE_PATH
php -S localhost:8001
```

This will start up a server running on port 8001 with an output similar to

```
PHP 5.5.14 Development Server started at Wed Jan 28 10:46:48 2015
Listening on http://localhost:8001
Document root is /Users/andrewforward/tp/project/uottawa/umple
Press Ctrl-C to quit.
```

Execute the ant command to packageUmpleonline as in 'Step 2e' above after every build in order to ensure that the latest jars you have built are used by your UmpleOnline.

Jump to step 4 below, which tells you to visit "http://localhost:8001/umpleonline/umple.php" to have full access to umpleonline.

If you encounter a warning of a deprecation in Php that fills the page with text about the deprecation, then find out the file php uses to initiate itself using:

```
php -r "phpinfo();" | grep php.ini
```

Then edit the php.ini file and turn off deprecations by setting the error_reporting line (perhaps at or near line 484 to)

```
error_reporting = E_ALL & ~E_DEPRECATED
```

If you encounter an error related to the port not being available, try another port such as 8002 when starting the web server and also in the URL for UmpleOnline.

If you encounter an error related to UmpleCodeExecution, refer the ReadMe in the page below:
https://github.com/umple/umple/tree/master/UmpleCodeExecution

If php cannot load environment variables correctly, you may need to set up environment variables for Java in umple/umpleonline/scripts/compiler_config.php manually.

Only PHP versions 5.4 and up come with a built-in web server. If your PHP version doesn't support -S, consider upgrading, or follow the instructions below.


## 3b Run Apache Web Server (Alternative to step 3a that is more complex but is suitable for those actively developing UmpleOnline)

Don't do this if you have done step 3a successfully and are content with starting a web server using PHP any time you need to.

If you are using Windows, follow the instructions on [this page](https://github.com/umple/umple/wiki/SettingUpLocalUmpleOnlineWebServerWindows).

The following instructions assume you are using Apache; and are relevant to Mac/Linux. 

For the Mac see [https://wpbeaches.com/installing-configuring-apache-on-macos-using-homebrew/] for many useful tips

### Step 3b.0: Ensuring permissions are set

Ensure that the parent directories of umpleonline have execute permission for the user under which the web server runs, such as apache2.

For MacOS versions starting with Catalina (10.15), it is very important that the directory that you install your Umple distribution is not a subdirectory of Documents. This is because Catalina requires special permission to modify files within this hierarchy, and the web server does not have this permission.

umpleonline/ump needs to have write permissions for the web user

### Step 3b.1: Locate your Apache httpd.conf file (or apache2.conf)

On Mac/Linux:

```
  cd /etc/apache2
```

If you find httpd.conf here, then you will edit this file directly. If you instead find apache2.conf, then the edits below are to be put in new files you create in certain directories.

For Mac users, when you install a new version of the operating system the previous httpd.conf (including one you may have edited with the instructions below) is removed and put in the Relocated Items directory on your desktip.  If the edits you do below are clobbered, simply restore from this file and restart (step 6). We suggest before making any changes you back up the original version (e.g. call it httpd.conf~asOfxxx where xxx is the date of operating system version)


### Step 3b.2a: Add a virtual host

You will need to be a superuser. E.g. you have an https.conf file the following is an example of the command you might use. You could also use nano, or vi, or some other editor instead of pico.

```
  sudo pico httpd.conf
```

Add a virtual host to point to the umpleonline directory in your working copy. The following are sample entries that work on Mac OS. YOURPATH is the path to the umpleonline directory in the trunk of your working copy.

If you have httpd.conf then search for 'Virtual hosts' in the file, and add it there. If you have apache2.conf then add a file called umpleonline.conf in the sites-enabled directory and add the lines there

```
# Virtual hosts
# Modification for Umple
# Note: YOURPATH is the absolute path to the umple directory. It must be the absolute directory (not containing a tilde '~')

<VirtualHost cruise.local:80>
   DocumentRoot "YOURPATH/umpleonline"
   ServerName cruise.local
   ErrorDocument 404 /404.shtml
</VirtualHost>

<Directory "YOURPATH/umpleonline">
    Options Indexes MultiViews Includes FollowSymLinks
    AllowOverride None
    Order allow,deny
    Allow from all
    Require all granted
</Directory>
```

### Step 3b.2b: Enable php for httpd.conf

If you have httpd.conf do the following. If you have apache2.conf skip to step 2c

, search for the following and make sure it is not commented out; in other words make sure there is no # before it (note that if you had an earlier version of php, it may say php5:

```
LoadModule php7_module libexec/apache2/libphp7.so
```

On the Mac you will need to change it to use the php installed by brew, since at least in Catelina, the php installed by MacOS does not contain the zip extension to php. The following May vary as versions of PhP are updated.

```
LoadModule php7_module /usr/local/Cellar/php/7.3.10/lib/httpd/modules/libphp7.so
```

The above gives the path for php5\_module on Mac OS. On other operating systems, the path will be different. The key is to make sure it is not commented out.

Note:  You may receive a warning:

```
apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1 for ServerName
```

And it will still proceed to start.  To fix this go back to your httpd.conf file and give it an entry as follows:

```
ServerName name
```

Where "name" is the name you wish to give.  For myself I just give the computer name (Emperor for example).

**Important** When you are done this step, create a backup of your changes, for example httpd.conf.modforumple. If you don't do this, you may find that the https.conf file becomes overwritten during an operating system update.

### Step 3b.2c. Enabling php if you have apache2.conf (not if you have httpd.conf)

Run

```
a2enmod php7.*
```

if that doesn't work run

```
sudo apt-get install libapache2-mod-php7.*
```

This should update or create a file in the conf.d directory called php5.conf. The contents may look like the following: (or do the same for php7)

```
<IfModule mod_php5.c>
    AddHandler application/x-httpd-php .php4
    AddHandler application/x-httpd-php .php5
    AddHandler application/x-httpd-php .php
    AddHandler application/x-httpd-php-source .php4s
    AddHandler application/x-httpd-php-source .php5s
    AddHandler application/x-httpd-php-source .phps
    DirectoryIndex index.php4
    DirectoryIndex index.php5
    DirectoryIndex index.php
</IfModule>
```


### Step 3b.3: On Unix/Mac/Linux Add a line to your /etc/hosts

```
127.0.0.1       cruise.local
```

### Step 3b.4: Make sure Apache can read your files

You will need to ensure that apache can read **each** of the directories in YOURPATH, as well as the umpleonline and scripts directory. In other words, starting with YOURPATH/umpleonline/scripts, execute the following, then repeat until your home directory

```
   chmod -R a+rx DIRECTORY
```

### Step 3b.5: Make sure the 'ump' directory can be written

The ump directory is where umpleonline stores files it is working on. You need to make sure it is writable:

```
  chmod -R a+w YOURPATH/umpleonline/ump
```



### Step 3b.6: You may need to restart your web server

On MAC OS X if using homebrews apache

```
  brew services restart httpd 
```

Or else

```
  sudo /usr/sbin/apachectl restart  
```


You may also need to ensure that httpd is started whenever you reboot: (the requirement for this is new in Yosemite)

```
  sudo launchctl load -w /System/Library/LaunchDaemons/org.apache.httpd.plist
```

On Linux (Ubuntu):

```
   sudo service apache2 restart
```

Note:  You can also simply enter "cruise.local" and it will work with most browsers. 

### Step 3b.7: Troubleshooting

If you get php deprecation messages, see the instructions for dealing with this in step 3a

If you get a message stating that you can't connect, then there are numerous little things that might be wrong. The most likely cause is not quite following the instructions above exactly! Go through, checking each detail. If you still can't make it work, try using the step 3a instructions for now, while you seek help.



# Step 4: Go to the URL you have created on your machine

If using the PHP web serber, this would likely be

```
   http://localhost:8001/umpleonline/umple.php
```

(if you started the PHP web server in a subdirectory such as umpleonline, then  it might be:

```
   http://localhost:8001/umple.php
```


If using Apache the URL would likely be:

```
   http://cruise.local/umple.php
```


# Step 5 (optional / not needed for currently functional features): Enable UIGU code generation for umpleonline

(skip unless working on UIGU as it is a non-active feature)

UIGU is a part of Umple that generates Java Server Faces (JSF) code for an umple model. Without this optional step, you can obtain the generated Web Archive (war) file to deploy on your own Tomcat. But if you're interested in seeing the generated user interface on your umpleonline follow the instructions to integrate [integrate Tomcat and Apache](https://github.com/umple/umple/wiki/Tomcat_Apache_UIGU) for this purpose. Note that using UIGU in umple online has [some limitations](https://github.com/umple/umple/wiki/UigiLimitations).

# Troubleshooting

If you have problems on a Mac, You may need to turn on web sharing. Go to the 'Sharing' panel in System Preferences and turn on Web Sharing. This may help resolve problems. It should not be necessary, however. Try turning it off again late.

# Tip: If you have httpd.conf and apache2.conf
If you have both a httpd.conf and apache2.conf and httpd.conf isempty the process should be even simpler. Do step 2a as if you only had apache2.conf, add the lines in 2a to a file called umpleonline.conf in the directory called sites-enabled. Add the line below to httpd.conf
```
   ServerName name
```
to get rid of the warning. name is whatever you want it to be.

You should not have to do anything to enable php if you installed it after apache2. If for some reason it does not load, or you want to verify that it should work, first make sure you have php5 installed along with the apache mod for it
```
   sudo apt-get php5
   sudo apt-get install libapache2-mod-php5
```
Then verify that the lines below are present in apache2.conf and are not commented out. Also verify that php5.load and php5.conf files are present in the mods-enabled directory.
```
   Include mods-enabled/*.load
   Include mods-enabled/*.conf
   Include httpd.conf
```

Continue at step 3.

# Login credential saving error when trying to connect to a service on docker

If you have this error when trying to log in to docker on macOS.

```
Error saving credentials: error storing credentials - err: exit status 1, out: `Post "http://ipc/registry/credstore-updated": dial unix /var/root/Library/Containers/com.docker.docker/Data/backend.sock: connect: no such file or directory
```
First, open the docker configuration file located on.

```
~/.docker/config.json
```

Second, you might want to change the "credsStore" value from desktop to osxkeychain.

```
{
    "auths": {
        "https://index.docker.io/v1/": {}
    },
    "credsStore": "osxkeychain",
    "experimental": "enabled",
    "stackOrchestrator": "swarm"
}
```

Third, log in with docker CLI using docker login.

```
$ docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: username
Password:
Login Succeeded
```



# More help

A good tutorial on setting up a local web server on Mac OS is here:
http://oreilly.com/pub/ct/49

The first page of this tutorial
http://macdevcenter.com/pub/a/mac/2001/12/07/apache.html