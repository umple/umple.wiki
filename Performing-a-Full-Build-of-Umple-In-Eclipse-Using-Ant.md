Ant can be configured as an External Tool in Eclipse. Once properly setup, this allows an Umple developer to perform a full build of Umple (or any other kind of Umple build) from within Eclipse. To setup Ant to run inside Eclipse, follow these steps:

1. In Eclipse, open Run -> External Tools -> External Tool Configurations...

2. Double-click on Ant Build to create a new Ant build. This guide will create an Ant build that will do a full build of Umple for us, but with minor modifications you can configure any type of Umple build you want.

3. Name the build (e.g. Full Build)

4. Specify the Buildfile. In the Buildfile box, click `Browse File System`, and select `.../umple/build/build.xml`, replacing `...` with the path to the Umple repository on your system. 

5. Specify the Base Directory. In the Base Directory box, select `Browse File System`, and select the umple repository.

6. Specify Ant arguments. To do a full build on Windows enter `-Dmyenv=wlocal`. On Linux or Mac OS enter `-Dmyenv=local`.

7. Hit `Apply`, then close the window.

See the screenshot below for an example of what the External Tool Configuration window might look like after following steps 1-6.

![](https://github.com/umple/umple/blob/master/wiki-resources/eclipse/eclipse-ant-setup/1.png)

Now whenever you want to run a full build, simple navigate to Run -> External Tools -> {Full Build}, where {Full Build} is whatever you named the Ant build in step 1. The build output will be printed to the Eclipse console.

## Troubleshooting

If you get a connection timeout exception when you try the full build, close Eclipse and run the build manually (i.e. on the command line) once. This somehow "resets" things so that you can use Ant from within Eclipse again.


