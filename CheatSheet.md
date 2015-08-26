The purpose of this page is to list common commands that you may need to issue regularly, but forget. When adding to this page, also make a reference to a document where these may be discussed in more details. Unix scripts for some of these can be found in the dev-tools directory.

**ALL ANT TASKS SHOULD BE RUN FROM `build/`**

## Re-generate `src-gen-umple/`

For new projects, or if you want to rebuild your system based on the previously stable release, then run the "first-build" target.  Or, to clean up your umple generated code (i.e. something went horribly wrong)

```
ant -Dmyenv=local -f build.umple.xml first-build
```

## Run Tests for a Particular class

If you don't need to compile to `.ump` files, you can drop `resetUmpleSelf`.  If you want it generated off a locally built version (i.e. `./dist/umple.jar` and not the last stable release `./lib/umple.jar`) then change `resetUmpleSelf` to `umpleSelf` .

```
ant -Dmyenv=local -DshowJunitOutput=true -Djunit=USEGeneratorTest -f build.umple.xml resetUmpleSelf compile template.test
```

## Managing changes to UmpleToTemplate

If you make changes to the template files located in UmpleToTemplate, and want those changes propagated to all `UmpleTo*` projects

```
ant -Dmyenv=local -f build.codegen.xml
```

## Quick Compiles

Doing a quick compile of your code without testing (never commit anything, however until a full build is done.

```
ant -Dmyenv=local -f build.umple.xml umpleSelf compile packageMainJar
```

Doing a quick test (this is still not a full build)

```
ant -Dmyenv=local -f build.umple.xml template.test
```

Running a *full build.  See [DevelopmentSetUp](DevelopmentSetUp.md)

```
ant -Dmyenv=local
```

If you **change Jet templates**, you need to generate code for them using Jet in Eclipse, and then propagate them them into cruise.umple using:

```
ant -f build.umple.xml -Dmyenv=local codegen
```

If you made changes to `*.ump` and are working in the `cruise.umple/` project, then you need to regenerate the Java and compile it. You can now use the `umple.jar` in the `dist/` directory to manually test from the command line

```
ant -f build.umple.xml -Dmyenv=local umpleSelf compile packageMainJar
```

Path to the test results on your *local* machine [BuildingYourProject](BuildingYourProject.md): `dist/qa/cruise.umple/index.html`

Test results on the server http://qa.umple.org

Packaging the *User Manual* after making changes [Deploying](Deploying.md)

```
cd build/
ant -Dmyenv=local -f build.umple.xml packageDocs
```

To update your local copy of umpleonline (do not commit the updated jars!), run

```
ant -Dmyenv=local -DshouldPackageUmpleOnline=true -f build.umple.xml umpleSelf compile packageMainJar packageUmpleonline
```

## Submitting a Pull Request

**FIXME**

## Setting up a local UmpleOnline Web Server

Local **UmpleOnline web server** path (on Mac OS) [SettingUpLocalUmpleOnlineWebServer](SettingUpLocalUmpleOnlineWebServer.md) `/etc/apache2`

Moving jars to local UmpleOnline after a build so you can manually test:

```
ant -DshouldPackageUmpleOnline=true -Dmyenv=local -f build.umple.xml packageUmpleonline
```

Important: Don't commit these files, they should be ignored, but still, don't even try to do it. 

## Resert your working tree

This will reset your working environment back to the most recent version you pulled **destroying** any changes you have made: 

```
git reset --hard HEAD
```

To reset a single file: 

```
git checkout HEAD -- path/to/file
```

To reset to a previous commit:

```
git reset --hard COMMITISH
```
