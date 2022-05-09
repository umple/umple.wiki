# How to use Umple to generate a Papyrus project

We have two ways to use Umple to generate the Papyrus project.

1. Use [Umple Command Line Tools](https://github.com/umple/umple/wiki/UmpleGeneratePapyrus#1-environment-set-up) to generate the Papyrus project
2. Use [Umple Eclipse IDE plugin](https://github.com/umple/umple/wiki/UmpleGeneratePapyrus#2-use-command-line-tools-to-generate-the-papyrus-project) to generate the Papyrus project

## 1. Environment set up
Start by setting up your environment. You can refer to this [development setup page](https://github.com/umple/umple/wiki/DevelopmentSetUp)

If you prefer using Command-line tools to generate the Papyrus project, then you need to go with the development set-up to [Step 2c](https://github.com/umple/umple/wiki/DevelopmentSetUp#step-2c-do-a-series-of-command-line-builds-as-follows).

If you wanna use the Umple plugin inside Eclipse IDE to invoke the Papyrus generation program, please go with the setup process until [Step 3e](https://github.com/umple/umple/wiki/DevelopmentSetUp#step-3e-building-and-testing-in-eclipse). (Please make sure you have installed the **Umple Plugin** properly before going to section 3 of this page, if not, please refer to this [Wiki](https://github.com/umple/umple/wiki/InstallEclipsePlugin)) to install the plugin to your Eclipse IDE.

To validate the Umple generated Papyrus project, Please follow this [Wiki](https://github.com/umple/umple/wiki/InstallEclipsePapyrusPlugin) to install Eclipse Papyrus Plugin to your Eclipse IDE. 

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

* Copy it to a workspace with the `cp` command. And use the `cd` command to jump into the workspace.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 26 01 PM" src="https://user-images.githubusercontent.com/30584659/166851614-83763e00-0b75-4262-958a-3b78df7884fb.png">

### 2.5 Create an Umple file with `vi` in the command line.
* Inside the workspace, now, it only has the Umple jar file. You can create an Umple model by using `vi testing.ump`.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 29 59 PM" src="https://user-images.githubusercontent.com/30584659/166851890-fb98eab1-8e4c-43b7-8811-374259240a68.png">
* And you can insert some umple class into this testing Umple file. Save the file and quit the vi editing mode.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 29 14 PM" src="https://user-images.githubusercontent.com/30584659/166851834-e58a5093-ee29-4679-bce4-edb7d8d72dd2.png">

### 2.6 Use Command-line tools to generate a Papyrus project.
* Trigger the generated Umple jar file to call the parse inside Umple to read/analyse the input Umple file and generate the associated Papyrus project.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 36 12 PM" src="https://user-images.githubusercontent.com/30584659/166852269-1422d40b-3f4d-451d-8ba7-0a5c1e882417.png">
* The generated Papyrus project will share the same name with the input Umple file. And there will have three files inside the generated folder.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 38 11 PM" src="https://user-images.githubusercontent.com/30584659/166852352-bbbf4d7f-ea63-4113-9c44-f7d09003cea0.png">

### 2.7 Use Eclipse Papyrus the check the Umple generated Papyrus project. (Optional)
* Before going down, you should make sure you have already installed the Eclipse Papyrus plugin to your Eclipse IDE, if you have problems with the installation of this plugin, please check this [Wiki](https://github.com/umple/umple/wiki/InstallEclipsePapyrusPlugin).

* Open your Eclipse and Import the Papyrus project. Choosing `General -> Existing Projects into Workspace`.
  <img width="1373" alt="Screen Shot 2022-05-04 at 9 45 23 PM" src="https://user-images.githubusercontent.com/30584659/166852879-efedfef7-aa68-48e1-a3b1-cc57b32651d5.png">

* Select the Papyrus with the `Browse...` button in the dialog. Press the` Finish` button at the bottom of the dialog.
  <img width="1373" alt="Screen Shot 2022-05-04 at 9 47 20 PM" src="https://user-images.githubusercontent.com/30584659/166853042-1be9d1bf-f52f-47d6-9abf-38794870aa26.png">


* Open the `model.di` file with `Papyrus Editor Core`. Then, the diagram will show on your screen. 
  <img width="1373" alt="Screen Shot 2022-05-04 at 9 49 27 PM" src="https://user-images.githubusercontent.com/30584659/166853141-f23a9324-2c63-4824-bdba-266b2b7f9887.png">


## 3. Use Umple Plugin to generate the Papyrus project.
In this section, we will use the Eclipse Umple plugin to generate a Papyrus project from the Umple input model.

### 3.1 Open your Eclipse IDE with an empty workspace.
* You can use the default workspace created by Eclipse or you can create your workspace if you like. 


### 3.2 Create an empty project.
* Use the Package Explorer at the left bar to create a new project. (You can also use the `File` tab at the top bar and `New -> Project...`) 
  <img width="1988" alt="Screen Shot 2022-05-04 at 9 55 41 PM" src="https://user-images.githubusercontent.com/30584659/166853566-f728a698-a8e9-4091-a787-cea3c8153da3.png">

* Input a name for the project.Then, press `Finish` button at the bottom.
  <img width="1988" alt="Screen Shot 2022-05-04 at 9 57 14 PM" src="https://user-images.githubusercontent.com/30584659/166853719-5196b4d1-ec70-44bd-a5a1-39c97e0f5a25.png">

### 3.3 Create an Umple file.
* Inside the newly created project, you can create an Umple file by right-clicking on the file tree. And choose to create a new file.
  <img width="1920" alt="Screen Shot 2022-05-04 at 10 00 11 PM" src="https://user-images.githubusercontent.com/30584659/166853863-05dd4056-2cdb-4cdf-92f9-908d0a312a42.png">

* Create the Umple file by inputting the new file name and setting the postfix of the file to be `.ump`.
 <img width="2032" alt="Screen Shot 2022-05-04 at 10 01 37 PM" src="https://user-images.githubusercontent.com/30584659/166853934-9107e9c8-bcf0-4374-9e18-d571ac5385b3.png">

* Add umple classes into the new created Umple file and save the changes
  <img width="2032" alt="Screen Shot 2022-05-04 at 10 03 00 PM" src="https://user-images.githubusercontent.com/30584659/166854002-51904b29-e60c-42b6-bd7b-406d299d5c46.png">


### 3.4 Use Umple Plugin to generate a Papyrus project.
* Click the `Umple` tab at the top bar and choose `Others -> General Papyrus Project`
  <img width="1920" alt="Screen Shot 2022-05-04 at 10 03 55 PM" src="https://user-images.githubusercontent.com/30584659/166854068-e7b45a12-d269-402d-ae4c-c6ae0f22713b.png">

* Check the Package Explorer on the left side and you will find the generated Papyrus project.
  <img width="2032" alt="Screen Shot 2022-05-04 at 10 06 50 PM" src="https://user-images.githubusercontent.com/30584659/166854269-be004fa4-c53c-4865-aa96-1dbf90957913.png">




