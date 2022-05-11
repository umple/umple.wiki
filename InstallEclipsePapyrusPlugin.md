# How to install Papyrus plugin to Eclipse IDE
This is one of several pages relating to using Umple and Papyrus together. See also [Generating Papyrus with Umple](#GeneratePapyrusWithUmple) and [Generating Umple with Papyrus](#GenerateUmpleWithPapyrus).
## Background

The official Papypus website is [Here](https://www.eclipse.org/papyrus/). But, there is inadequate documentation for the installation process. So, This page is for those who want to use Papyrus plugin in their Eclipse IDE.

Here is also an [user guidance](https://help.eclipse.org/2021-03/index.jsp?nav=%2F73_0) offered by Eclipse.

This Wiki is for installing the Papyrus plugin into your Eclipse IDE. But if you like to use the Papyrus integrated Eclipse IDE version, you can also download it from the [Download page ](https://www.eclipse.org/papyrus/download.html)of the Papyrus website.

## Prerequisites

* Eclipse IDE
 
  if you are not installing Eclipse IDE on your computer, please reference the [setting up](https://github.com/umple/umple/wiki/DevelopmentSetUp) page before going through this one.

## 1. Download the Papyrus plugin from the remote repository
* You can download the Eclipse Papyrus plugin from this [website](https://www.eclipse.org/papyrus/downloads/)
  <img width="1430" alt="Screen Shot 2022-05-01 at 5 12 45 PM" src="https://user-images.githubusercontent.com/30584659/166164831-24ea0af1-fd30-4831-88b7-c177bd7f8803.png">
* Choose the latest version, and download it to your computer.
  <img width="1300" alt="Screen Shot 2022-05-01 at 5 13 44 PM" src="https://user-images.githubusercontent.com/30584659/166164864-95af26d8-e90c-4ab5-9306-da9d0d19ca93.png">

* The downloaded Papyrus plugin will be in compressed format and you don't need to unzip it. Just leave it there and we will import it into Eclipse IDE in the following steps.


## 2. Open your Eclipse IDE and Import Papyrus plugin
* Open your Eclipse IDE and set up a working space.

  <img width="468" alt="image" src="https://user-images.githubusercontent.com/30584659/166162985-230396fe-eef9-4d02-8a57-c29e3be9560b.png">

* You can launch it with default settings and after the IDE is fully loaded, there would be a "Help" tab at the top bar on your screen. 
  <img width="1920" alt="image" src="https://user-images.githubusercontent.com/30584659/166163133-9710fff8-7c8b-4607-96c1-9b16448c57c0.png">

* Click the "Install New Software..." option in the "Help" tab. Then the software installing dialog will be shown on your screen.

  <img width="1161" alt="Screen Shot 2022-05-01 at 10 40 03 PM" src="https://user-images.githubusercontent.com/30584659/166178160-0999a20b-ea86-49a9-ba6f-fca0b9391562.png">

* Press the "Add..." button shown in the red box on the above screenshot. It will open a child dialog which will allow you to set up the new software repository. Here in the small dialog, you need to input a name and an address for your new software which will be installed in Eclipse IDE. And then, press the "Archive" button to pick up the Papyrus plugin file downloaded in step 1.
  <img width="1162" alt="Screen Shot 2022-05-01 at 10 42 54 PM" src="https://user-images.githubusercontent.com/30584659/166178312-3efd0833-7229-47bc-b51b-c7d58bf8f0bb.png">

* Input the new software name with the "Papyrus plugin" or anything you like, and make sure the right file path of the Papyrus plugin file (which is the "zip" file). And then press "Add". It will close the small dialog.
  <img width="1162" alt="Screen Shot 2022-05-01 at 10 47 06 PM" src="https://user-images.githubusercontent.com/30584659/166178515-9956f515-ab24-4560-9879-1101015ac265.png">

* After picking up the Papyrus plugin from the file system and initialling the repository in the last step. The IDE will automatically process the file package you offered and populate the "new software installation" dialog with the target software information. For the Papyrus plugin, please make sure you choose all the module options shown in the table. And press the "Next >" button.
  <img width="1163" alt="Screen Shot 2022-05-01 at 10 51 05 PM" src="https://user-images.githubusercontent.com/30584659/166178800-a1458db8-f083-47cc-bc6d-4c3f5ba982db.png">

* Then, an installation confirm dialog will appear and show all the modules you choose to install into Eclipse IDE. Press "Finish" if every module of the Papyrus plugin has been chosen.
  <img width="1161" alt="Screen Shot 2022-05-01 at 10 55 42 PM" src="https://user-images.githubusercontent.com/30584659/166178970-bcb77475-4ba3-40b0-8aef-9bba9c3b9b19.png">

* The installation process may take a few minutes or so. Then, Eclipse IDE will need to be restarted to apply software updates. Please Save your working space and restart the IDE to finish the installation process.

  <img width="664" alt="Screen Shot 2022-05-01 at 10 57 33 PM" src="https://user-images.githubusercontent.com/30584659/166179064-184a3e30-d1db-4cef-b0a5-4f8f3063dadf.png">


* After restarting the Eclipse IDE, the welcome page will have a new option which is "New Papyrus Project". 
  <img width="1920" alt="Screen Shot 2022-05-01 at 10 59 47 PM" src="https://user-images.githubusercontent.com/30584659/166179259-de6e2fe1-f4b5-4e9b-98a2-9be17d51351d.png">

* At this step, the Papyrus plugin has been installed into Eclipse IDE successfully. And we will test it in the next chapter.

## 3. Testing the Eclipse Papyrus plugin (option)

### 3.1 Create a new Papyrus project inside Eclipse IDE

* Close the welcome page. And use the Package explorer to create a new Papyrus project. A dialog will appear in the centre of your workspace, scroll down a little bit and you will find an option called "Papyrus Project" under the "Papyrus" folder. And press the "Next" button a the bottom of the dialog.
  <img width="1920" alt="Screen Shot 2022-05-01 at 11 06 50 PM" src="https://user-images.githubusercontent.com/30584659/166179636-0d23022e-1e2e-4fe1-b5c7-4ceab992aac6.png">

* Then, A new Papyrus project initial setting dialog will show on the screen. You can keep the default settings and click next at this step.
  <img width="1914" alt="Screen Shot 2022-05-01 at 11 42 41 PM" src="https://user-images.githubusercontent.com/30584659/166334555-ad620bc7-23aa-4e38-bb23-167112b17e43.png">

* Finally, you can input a project name for this new Papyrus project and press the "Finish" button.
  <img width="1917" alt="Screen Shot 2022-05-01 at 11 45 23 PM" src="https://user-images.githubusercontent.com/30584659/166334763-41bd3831-217d-4e7d-b385-b4de2948917d.png">

* A new Papyrus project will show in the Package Explorer on the left side. It has four files.
  1. The Papyrus data model file - Canvas.
  2. The data model notation file - Where to draw each element defined in the UML file.
  3. The Papyrus UML file - Each element is defined in the Papyrus project.
  <img width="2032" alt="Screen Shot 2022-05-04 at 11 00 35 PM" src="https://user-images.githubusercontent.com/30584659/166857789-c4f7b3b5-3e92-41f2-9996-e1a283c848c7.png">


