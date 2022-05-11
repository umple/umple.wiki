# How to generate Umple with Papyrus.

This is one of several pages relating to using Umple and Papyrus together. See also [Generating Umple from Papyrus](GenerateUmpleWithPapyrus) and [Install Eclipse Papyrus Plugin](InstallEclipsePapyrusPlugin).

We have two ways to use generate the Umple model with the Papyrus project.

1. Use [Umple Command Line Tools](https://github.com/umple/umple/wiki/GenerateUmpleWithPapyrus/_edit#2-use-command-line-tools-to-generate-the-umple-file-from-papyrus-project) to generate the Umple file
2. Use [Umple Eclipse IDE plugin](https://github.com/umple/umple/wiki/GenerateUmpleWithPapyrus/_edit#3-use-umple-plugin-in-eclipse-to-generate-the-umple-file-from-papyrus-project) to generate the Umple file

## 1. Environment set up
Start by setting up your environment. You can refer to this [page](https://github.com/umple/umple/wiki/DevelopmentSetUp)

If you didn't install the Eclipse Papyrus plugin, you can refer to this [Wiki](https://github.com/umple/umple/wiki/InstallEclipsePapyrusPlugin)

## 2. Use Command Line Tools to generate the Umple file from the Papyrus project.
From 2.1 to 2.3 is the general initial process of the Umple project, if you follow the development setup strictly, you can skip them.
### 2.1 `cd` to your local Umple repository. 
* If you don't have an Umple repository on your machine, you can clone one from [Umple Github repository](https://github.com/umple/umple)

  <img width="617" alt="image" src="https://user-images.githubusercontent.com/30584659/165874454-71009781-6b6c-4019-b38e-293550e955e4.png">

* Now you are in the Umple repo and you can check it by using the `ls` command.

  <img width="1596" alt="Screen Shot 2022-04-28 at 10 10 40 PM" src="https://user-images.githubusercontent.com/30584659/165875309-eaace32b-713a-47e2-93e5-52bc0d2a9586.png">

### 2.2 `cd` into the build folder and run the bootstrap command. (optional if you already bootstrap the project on your machine)
* Use the `cd build` command to get into build folder in the Umple root folder. And bootstrap it with `ant -Dmyenv=local bootstrap`
   <img width="1611" alt="Screen Shot 2022-05-04 at 8 49 16 PM" src="https://user-images.githubusercontent.com/30584659/166849302-7d32b2aa-b45d-4258-a0f1-5315fa1ace2e.png">


### 2.3. Apply the first build and a full build (may take a while depending on your machine).
* After bootstrap the Umple project at your local machine, you can apply the first time build or if you did it before, then a full build would be the next step.

   
* For first time build the command is `ant -Dmyenv=local -f build.umple.xml first-build`
    <img width="1611" alt="Screen Shot 2022-05-04 at 8 54 40 PM" src="https://user-images.githubusercontent.com/30584659/166849617-77667c73-9a88-4d6e-b1c9-e6041847a0d0.png">
* For a full build, the command is `ant -Dmyenv=local`
    <img width="1611" alt="Screen Shot 2022-05-04 at 8 58 36 PM" src="https://user-images.githubusercontent.com/30584659/166849891-ce5dce0f-56d5-4813-a76f-23bb8d8d9ab7.png">
    <img width="1611" alt="Screen Shot 2022-05-04 at 9 16 44 PM" src="https://user-images.githubusercontent.com/30584659/166851049-b4b7c7b7-7d8b-4ebe-97ef-5630352645cf.png">
### 2.4 Copy the built Umple jar file to an empty workspace with the `cp` command.
* Then, after the full build is finished, you can find an Umple jar file has been generated inside the `dist` folder at the root.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 19 34 PM" src="https://user-images.githubusercontent.com/30584659/166851462-97b747d1-ef2f-436f-9328-9d5df468e8c2.png">

* Copy it to a workspace with the `cp` command. And use `cd` command to jump into the workspace.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 26 01 PM" src="https://user-images.githubusercontent.com/30584659/166851614-83763e00-0b75-4262-958a-3b78df7884fb.png">

* The next step is to create a testing Papyrus project. 

  Option 1. You can follow this wiki from [step 2.5](https://github.com/umple/umple/wiki/UmpleGeneratePapyrus/_edit#25-create-an-umple-file-with-vi-in-the-command-line) to [step 2.6](https://github.com/umple/umple/wiki/UmpleGeneratePapyrus/_edit#26-use-command-line-tools-to-generate-a-papyrus-project) to create a new Papyrus project with command-line tools.
 
  Option 2. Download a template Papyrus project from Umple Online.
  <img width="2032" alt="Screen Shot 2022-05-05 at 11 00 24 PM" src="https://user-images.githubusercontent.com/30584659/167059810-1362e635-5f59-43e0-a053-d4435bfe497d.png">


* Copy the testing Papyrus project to your workspace. (Unzip it if your download the project from Umple Online)
  <img width="1611" alt="Screen Shot 2022-05-05 at 11 05 48 PM" src="https://user-images.githubusercontent.com/30584659/167060287-edda0405-ece8-44d0-be3d-c27eb56261d8.png">

* Run the `java -jar umple.jar -i model/model.uml` to import the Papyrus project UML file to the Umple compiler and it will generate the target Umple file in the Papyrus project folder. You can use the `cat` command to view it in your command line and you will find it is the same as your Umple input file. 
  <img width="1611" alt="Screen Shot 2022-05-05 at 11 12 42 PM" src="https://user-images.githubusercontent.com/30584659/167060909-d7be20e1-3c1c-4b33-ab23-fb2a6dc08c15.png">



## 3. Use Umple Plugin in Eclipse to generate the Umple file from the Papyrus project.

* Creating the testing Papyrus project with the following two options.

  Option 1. You can follow this wiki from [step 2.5](https://github.com/umple/umple/wiki/UmpleGeneratePapyrus/_edit#25-create-an-umple-file-with-vi-in-the-command-line) to [step 2.6](https://github.com/umple/umple/wiki/UmpleGeneratePapyrus/_edit#26-use-command-line-tools-to-generate-a-papyrus-project) to create a Papyrus project in command-line tools.
 
  Option 2. Download a template Papyrus project from Umple Online.
  <img width="2032" alt="Screen Shot 2022-05-05 at 11 00 24 PM" src="https://user-images.githubusercontent.com/30584659/167059810-1362e635-5f59-43e0-a053-d4435bfe497d.png">

* Import the created Papyrus project into Eclipse IDE. (You will need to install the Umple plugin first, if you don't, please refer to this [Wiki](https://github.com/umple/umple/wiki/InstallEclipsePlugin) page.
  <img width="1988" alt="Screen Shot 2022-05-05 at 11 19 31 PM" src="https://user-images.githubusercontent.com/30584659/167061832-af631dca-3959-4191-abc3-93ed1bbee50e.png">
  <img width="1988" alt="Screen Shot 2022-05-05 at 11 23 48 PM" src="https://user-images.githubusercontent.com/30584659/167061939-1569098e-9694-46ec-85dd-e199284c9e45.png">

* Check the imported Papyrus project and click the Umple plugin at the top bar, choose `Others -> Papyrus to Umple` to generate the Umple file from the Papyrus UML file.
  <img width="1920" alt="Screen Shot 2022-05-05 at 11 25 42 PM" src="https://user-images.githubusercontent.com/30584659/167062316-3bf12f16-c806-4d8a-bbd8-bf3fe2532290.png">
  <img width="2032" alt="Screen Shot 2022-05-05 at 11 44 07 PM" src="https://user-images.githubusercontent.com/30584659/167063503-8b604826-12a9-4acf-ad04-617f4e343286.png">





