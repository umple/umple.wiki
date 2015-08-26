# Automated updating of Umple Online jars

Note that the cruise control build process automatically deploys the latest compiler jars. However, it doesn't yet deploy the user interface code for UmpleOnline, nor the Umple Eclipse Update Site. To do this, see below.

# To manually update the UI and other scripting elements including the Umple Update Site

SSH into the cruise server
```
  ssh ralph@cruise.site.uottawa.ca
```

Update to the desired version of Cruise (use svn up -r ### if not most recent version)

```
  cd ~/umple
  svn up
```

If you have just made changes to a one or two .php,, .js or .ump files that are packaged as part of UmpleOnline then, go to the live directory and copy the relevant files. Note that there is a symbolic link umpleonline at the root directory of ralph. In the following X is the file you want to copy.

```
  cd ~/umpleonline
  cp ~/umple/trunk/umpleonline/X .
```

To check that it worked, visit http://cruise.site.uottawa.ca/umpleonline/|UmpleOnline and check the version of the generated code.

![http://umple.googlecode.com/svn/wiki/images/umpleonline_version.png](http://umple.googlecode.com/svn/wiki/images/umpleonline_version.png)

Note that you should also see [this page for how edit and to deploy pages of the user manual](Deploying.md). In general when changing any aspect of the system, the user manual will need to be updated.

# To prepare the Umple Update Site when doing a release

When doing a release of Umple, the Umple Eclipse Update Site should be prepared, committed, and then copied as discussed above.

To be provided: Details of how to prepare this.

Once you have done this

```
  cd ~/umple
  svn up
  cd ~/umpleonline
  rm -r UmpleUpdateSite/
  cp -r ~/umple/trunk/umpleonline/UmpleUpdateSite/ .
```