# How to generate Umple with Papyrus.

This is one of several pages relating to using Umple and Papyrus together. See also [Generating Umple from Papyrus](GenerateUmpleWithPapyrus) and [Install Eclipse Papyrus Plugin](InstallEclipsePapyrusPlugin).

We have two ways to use generate the Umple model with the Papyrus project.

1. Use [Umple Command Line Tools](https://github.com/umple/umple/wiki/GenerateUmpleWithPapyrus/_edit#2-use-command-line-tools-to-generate-the-umple-file-from-papyrus-project) to generate the Umple file
2. Use [Umple Eclipse IDE plugin](https://github.com/umple/umple/wiki/GenerateUmpleWithPapyrus/_edit#3-use-umple-plugin-in-eclipse-to-generate-the-umple-file-from-papyrus-project) to generate the Umple file

## 1. Environment set up
Start by setting up your environment. You can refer to this [development set up instructions](DevelopmentSetUp)

If you didn't install the Eclipse Papyrus plugin, you can refer to [Install Eclipse Papyrus Plugin](InstallEclipsePapyrusPlugin)

## 2. Use Command Line Tools to generate the Umple file from the Papyrus project.

### 2.1 Download the `umple.jar` file from https://dl.umple.org or use homebrew to install an Umple compiler if you are using Mac or Linux

### 2.2 Obtain the testing Papyrus project.

  Option 1. You can follow the [Generating Umple from Papyrus](GenerateUmpleWithPapyrus) page to create a Papyrus project in command-line tools.
 
  Option 2. Use any arbitrary Papyrus project you have.

* Copy the testing Papyrus project to your workspace.
  <img width="1611" alt="Screen Shot 2022-05-05 at 11 05 48 PM" src="https://user-images.githubusercontent.com/30584659/167060287-edda0405-ece8-44d0-be3d-c27eb56261d8.png">

### 2.3 Run the `java -jar umple.jar -i model/model.uml` to import the Papyrus project UML file to the Umple compiler
* Umple compiler will generate the target Umple model in the Papyrus project folder. You can use the `cat` command to view it in your command line and you will find it is the same as your Umple input file. 
  <img width="1611" alt="Screen Shot 2022-05-05 at 11 12 42 PM" src="https://user-images.githubusercontent.com/30584659/167060909-d7be20e1-3c1c-4b33-ab23-fb2a6dc08c15.png">


## 3. Use Umple Plugin in Eclipse to generate the Umple file from the Papyrus project.

### 3.1 Obtain the testing Papyrus project. (Same with [here](#22-obtain-the-testing-papyrus-project))

### 3.2 Import the created Papyrus project into Eclipse IDE. (You will need to install the Umple plugin first, if you don't, please refer to [install Eclipse Plugin to Eclipse IDE](InstallEclipsePlugin) page.
  <img width="1988" alt="Screen Shot 2022-05-05 at 11 19 31 PM" src="https://user-images.githubusercontent.com/30584659/167061832-af631dca-3959-4191-abc3-93ed1bbee50e.png">
  <img width="1988" alt="Screen Shot 2022-05-05 at 11 23 48 PM" src="https://user-images.githubusercontent.com/30584659/167061939-1569098e-9694-46ec-85dd-e199284c9e45.png">

* Check the imported Papyrus project and click the Umple plugin at the top bar, choose `Others -> Papyrus to Umple` to generate the Umple file from the Papyrus UML file.
  <img width="1920" alt="Screen Shot 2022-05-05 at 11 25 42 PM" src="https://user-images.githubusercontent.com/30584659/167062316-3bf12f16-c806-4d8a-bbd8-bf3fe2532290.png">
  <img width="2032" alt="Screen Shot 2022-05-05 at 11 44 07 PM" src="https://user-images.githubusercontent.com/30584659/167063503-8b604826-12a9-4acf-ad04-617f4e343286.png">





