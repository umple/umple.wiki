# How to use Umple to Generate a Papyrus project

We have two ways to use Umple to generate the Papyrus project.

1. Use [Umple Command Line Tools](https://github.com/umple/umple/wiki/UmpleGeneratePapyrus#1-development-set-up) to generate the Papyrus project
2. Use [Umple Eclipse IDE plugin](https://github.com/umple/umple/wiki/UmpleGeneratePapyrus#2-use-command-line-tools-to-generate-the-papyrus-project) to generate the Papyrus project

## 1. Environment set up
Start by setting up your environment. You can refer to this page: https://github.com/umple/umple/wiki/DevelopmentSetUp

If you prefer using Command-line tools to generate the Papyrus project, then you need to go with the development set-up all the way to [Step 2c](https://github.com/umple/umple/wiki/DevelopmentSetUp#step-2c-do-a-series-of-command-line-builds-as-follows).

If you wanna use the Umple plugin inside Eclipse IDE to invoke the Papyrus generation program, please go with the setup process until [Step 3e](https://github.com/umple/umple/wiki/DevelopmentSetUp#step-3e-building-and-testing-in-eclipse). (Please make sure you have installed the **Umple Plugin** properly before going to Step 3a, if not, please refer to this [Wiki](https://github.com/umple/umple/wiki/InstallEclipsePlugin)) to install the plugin to your Eclipse IDE.

In order to validate the Umple generated Papyrus project, Please follow this [Wiki](https://github.com/umple/umple/wiki/InstallEclipsePapyrusPlugin) to install Eclipse Papyrus Plugin to your Eclipse IDE. 

## 2. Use Command Line Tools to generate the Papyrus project.

From 2.1 to 2.3 is the general process of building the Umple project in your local coding environment, if you follow the development setup strictly, you can skip them.

### 2.1 `cd` to your local Umple repository. 
* If you don't have an Umple repository on your machine, you can clone one from [Umple Github repository](https://github.com/umple/umple)

  <img width="617" alt="image" src="https://user-images.githubusercontent.com/30584659/165874454-71009781-6b6c-4019-b38e-293550e955e4.png">

* Now you are in the Umple repo and you can check it by using the `ls` command.

  <img width="1596" alt="Screen Shot 2022-04-28 at 10 10 40 PM" src="https://user-images.githubusercontent.com/30584659/165875309-eaace32b-713a-47e2-93e5-52bc0d2a9586.png">

### 2.2 `cd` into the build folder and run the bootstrap command. (optional if you already bootstrap the project on your machine)
* Use the `cd build` command to get into build folder in the Umple root folder. And bootstrap it with `ant -Dmyenv=local bootstrap`
   <img width="1611" alt="Screen Shot 2022-05-04 at 8 49 16 PM" src="https://user-images.githubusercontent.com/30584659/166849302-7d32b2aa-b45d-4258-a0f1-5315fa1ace2e.png">


### 2.3. Apply the first build and a full build.
* After bootstrap the Umple project at your local machine, you can apply the first time build or if you did it before, then a full build would be the next step.
   
* For first time build the command is `ant -Dmyenv=local -f build.umple.xml first-build`
    <img width="1611" alt="Screen Shot 2022-05-04 at 8 54 40 PM" src="https://user-images.githubusercontent.com/30584659/166849617-77667c73-9a88-4d6e-b1c9-e6041847a0d0.png">
* For a full build, the command is `ant -Dmyenv=local`
    <img width="1611" alt="Screen Shot 2022-05-04 at 8 58 36 PM" src="https://user-images.githubusercontent.com/30584659/166849891-ce5dce0f-56d5-4813-a76f-23bb8d8d9ab7.png">

### 2.4 Copy the built Umple jar file to an empty workspace with the `cp` command.
* Then, after the full build is finished, you can find an Umple jar file has been generated inside the `dist` folder at the root.

* Copy it to a workspace with `cp` command.


### 2.5 Create an Umple file with `vi` in the command line.

### 2.6 Use Command-line tools to generate a Papyrus project.
* Trigger the generated Umple jar file to call the phrase inside Umple to read the input Umple model and generate a Papyrus project based on the input.


## 3. Use Umple Plugin to generate the Papyrus project.
In this chapter, we will use the Eclipse Umple plugin to generate a Papyrus project from the Umple model input.

### 3.1 Open your Eclipse IDE with an empty workspace.
* You can use the default workspace created by Eclipse or you can create your own workspace if you like.

### 3.2 Create an empty project.
* Use the Package Explorer at the left bar to create a new project. (You can also use the `File` tab at the top bar and `New -> Project...`)

### 3.3 Create an Umple file.
* Inside the newly created project, you can create an Umple file by right-clicking on the file tree. And choose to create an Umple file.

### 3.4 Use Umple Plugin to generate a Papyrus project.
* Click the `Umple` tab at the top bar and 




