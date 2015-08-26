# Elevator PHP

To help demonstrate tracing in action, let us start with a UML class diagram representing a simple Elevator system.

![http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_uml.png](http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_uml.png)

We provide a simple elevator example written in PHP to demonstrate certain aspects of the Umple language.  The example is available live online at http://cruise.site.uottawa.ca/elevatorphp.  It can also be run locally.

The example will demonstrate how to edit the live version, but it can be applied to your local version with the same effect (simply update the paths).

![http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_screenshot.png](http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_screenshot.png)

The example is located in our repository under
> [/umple/trunk/examples/elevatorphp](https://code.google.com/p/umple/source/browse/#svn%2Ftrunk%2Fexamples%2Felevatorphp).

If you have made changes to the Umple language that you wish to reflect in this example, you must recompile the application against the updated umple.jar.  To deploy a new version of ElevatorPHP, run the following deployment script on the server.

```
  cd /h/ralph/umple/trunk/build/deploy && ./elevator.sh
  cd /h/ralph/sites/www/html/elevatorphp/class && ./compile.sh
```

If instead, you would like to make "live" changes to the model, you can edit the "Extra.ump" file and then recompile.

```
  cd /h/ralph/sites/www/html/elevatorphp/class
  vi Extra.ump
  ./compile.sh
```

![http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_edit_extra_ump.png](http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_edit_extra_ump.png)
![http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_compile.png](http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_compile.png)

You can run the application continuously, simply check off the "automatic" checkbox and the click on "Next".

![http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_run_automatically.png](http://umple.googlecode.com/svn/wiki/images/elevatorphp/elevatorphp_run_automatically.png)