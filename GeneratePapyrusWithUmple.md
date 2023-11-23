# How to use Umple to generate a Papyrus project
This is one of several pages relating to using Umple and Papyrus together. See also [Generating Umple from Papyrus](GenerateUmpleWithPapyrus) and [Install Eclipse Papyrus Plugin](InstallEclipsePapyrusPlugin).

We have two ways to use Umple to generate the Papyrus project.

1. Use [Umple Command Line Tools](#1-use-command-line-tools-to-generate-the-papyrus-project) to generate the Papyrus project
2. Use [Umple Eclipse IDE plugin](#2-use-umple-plugin-to-generate-the-papyrus-project) to generate the Papyrus project

## 1. Use Command Line Tools to generate the Papyrus project.

### 1.1 Download the `umple.jar` file from https://umple.org/dl or use homebrew to install an Umple compiler if you are using Mac or Linux

### 1.2 Obtain an Umple model of your choice.

Here is an example of how to create a testing Umple model within your command line.
* Inside the workspace, Create an Umple model with any tool you like.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 29 14 PM" src="https://user-images.githubusercontent.com/30584659/166851834-e58a5093-ee29-4679-bce4-edb7d8d72dd2.png">

### 1.3 Use Command-line tools to generate a Papyrus project.
* Trigger the generated Umple jar file to call the parse inside Umple to read/analyse the input Umple file and generate the associated Papyrus project.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 36 12 PM" src="https://user-images.githubusercontent.com/30584659/166852269-1422d40b-3f4d-451d-8ba7-0a5c1e882417.png">
* The generated Papyrus project will share the same name with the input Umple file. And there will have three files inside the generated folder.
  <img width="1611" alt="Screen Shot 2022-05-04 at 9 38 11 PM" src="https://user-images.githubusercontent.com/30584659/166852352-bbbf4d7f-ea63-4113-9c44-f7d09003cea0.png">


### 1.4 Go to [Step 3](#3-use-eclipse-papyrus-the-load-the-umple-generated-papyrus-project) to import the generated Papyrus project to Eclipse IDE and check/modify it if you like


## 2. Use Umple Plugin to generate the Papyrus project.
In this section, we will use the Eclipse Umple plugin to generate a Papyrus project from the Umple input model.

### 2.1 Create an Umple file in Eclipse IDE. 
If you don't have any Umple files in Papyrus, follow this [page](#CreateUmpleFileInEclipse) to create one.

### 2.1 Use Umple Plugin to generate a Papyrus project. (**Important**)
* Click the `Umple` tab at the top bar and choose `Others -> General Papyrus Project`
  <img width="1920" alt="Screen Shot 2022-05-04 at 10 03 55 PM" src="https://user-images.githubusercontent.com/30584659/166854068-e7b45a12-d269-402d-ae4c-c6ae0f22713b.png">

* Check the Package Explorer on the left side and you will find the generated Papyrus project.
  <img width="2032" alt="Screen Shot 2022-05-04 at 10 06 50 PM" src="https://user-images.githubusercontent.com/30584659/166854269-be004fa4-c53c-4865-aa96-1dbf90957913.png">


## 3 Use Eclipse Papyrus the load the Umple generated Papyrus project.
* Before going on, you should make sure you have already installed the Eclipse Papyrus plugin to your Eclipse IDE, if you have problems with the installation of this plugin, please check this [Wiki](https://github.com/umple/umple/wiki/InstallEclipsePapyrusPlugin).

### 3.1 For those who use command-line to generate Papyrus project.
* Open your Eclipse and Import the Papyrus project. Choosing `General -> Existing Projects into Workspace`.
  <img width="1373" alt="Screen Shot 2022-05-04 at 9 45 23 PM" src="https://user-images.githubusercontent.com/30584659/166852879-efedfef7-aa68-48e1-a3b1-cc57b32651d5.png">

* Select the Papyrus with the `Browse...` button in the dialog. Press the` Finish` button at the bottom of the dialog.
  <img width="1373" alt="Screen Shot 2022-05-04 at 9 47 20 PM" src="https://user-images.githubusercontent.com/30584659/166853042-1be9d1bf-f52f-47d6-9abf-38794870aa26.png">

### 3.2 Open the `model.di` file with `Papyrus Editor Core`.
* The diagram will show on your screen. 
  <img width="1373" alt="Screen Shot 2022-05-04 at 9 49 27 PM" src="https://user-images.githubusercontent.com/30584659/166853141-f23a9324-2c63-4824-bdba-266b2b7f9887.png">