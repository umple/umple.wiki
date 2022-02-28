# SEG 4910/4911 Capstone Group 4 2022

This is the main Wiki for any information related to the Python code generator project. You can find our members, a link to our meetings and meeting notes, general architecture information and a weekly overview. 

## Group Members
* Thierry Laprade #300067788
* RJ Stead #300072868
* Samuel Labonté #300073155
* Yanic Mainville #300060226

## Meetings
You can find our Meetings and meeting notes [here](https://github.com/umple/umple/wiki/UOttawaCapstoneGroup2022Meetings).

## Architecture
The initial plan was to convert the Umple templates using TXL. However, after working with the templates we realized that this option would be impractical as it would require too many specific case to translate the code and would thus defeat the purpose of translating the templates.

The details of our current approach will be extending the JavaGenerator, translate java code and translate that java code into python code. More details can be found [here](https://github.com/umple/umple/wiki/UOttawaCapstoneGroup2022-UmpleToPythonApproach).

## Issues 
Project board can be found [here](https://github.com/orgs/umple/projects/1)
* [Umple Issue 1384 (Main project)](https://github.com/umple/umple/issues/1384) In Progress
* [Umple Issue 1662 (Starter issue)](https://github.com/umple/umple/issues/1662) In Progress
* [Umple Issue 1907 (Starter issue)](https://github.com/umple/umple/issues/1907) Completed

## Short term Goals
* Start development on the new approach

## Weekly Overview

### Week 8
* Discussion with the professor about the feasibility of converting templates with TXL. 
* Changed how we plan to do the Umple to Python conversion.

### Week 7
* Worked on converting UmpleToJava templates to UmpleToPython templates by hand.
* Worked on setting up the test environements
* Explored integrating the current UmpleToPython generator into UmpleOnline.
* Chose which option to explore further (option 2)

### Week 6
* Explored multiple option on how to convert UmpleToPython
* Option 1 : Direct Umple to Python conversion using TXL
* Option 2 : Convert the UmpleToJava templates to UmpleToPython templates.

### Week 5
* Finalize starter issues (PR requests)
* Meeting with Timothy to discuss option and determine which ones would be best

### Week 4
* Continued work on starter issues
* Explored recommended technologies

### Week 3
* Started work on starter issues.
* Set up this wiki
* Meeting to discuss our next steps

### Week 2
* Meeting with Timothy Lethbridge to get introduced to Umple and Umple online
* Set up Dev environments and started generating .py files (with java code inside)
* Meeting with Timothy Lethbridge to get further introduced to Umple, get some starter issues and discuss some development processes.

### Week 1
* Meeting with Timothy Lethbridge to discuss potential project 
* Group Meeting to decide on a project 