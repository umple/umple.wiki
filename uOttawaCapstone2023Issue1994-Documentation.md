# T43 Python Concurrency and Timing from Umple Documentation
## Steps for generating Python from Umple
The approach for any of the features we are working on in the Umple Python generator.
Based on the current features we have set up and working at Umple. We follow the following steps to develop and test Python generation:
1. Create Umple file: Create an Umple file with the features that you want to translate into Python.  
Create an .ump file. You can find umple examples on [https://cruise.umple.org/umpleonline/](https://cruise.umple.org/umpleonline/) and [https://cruise.umple.org/umple/GettingStarted.html](https://cruise.umple.org/umple/GettingStarted.html). You can also use umple files that are used for implementation tests at umple\cruise.umple\test\cruise\umple\implementation.
2. Generate Java file from Umple file: look through the Java code that has been generated from the Umple file.  
Put the .ump file in the /dist folder in umple directory. In the dist folder, run the command `java -jar ./umple.jar umplefile.ump` where "umple.jar" is the umple jar file generated when you build umple and "umple.ump" is the name of the Umple file you want to generate the java of.
In my dist folder, I would run the command `java -jar ./umple-1.32.1.6535.66c005ced.jar Test.ump`.
3. Generate Python file from Umple file: look through the Python code that has been generated. If Python code has not been generated, it means that there is an error with generating the Python file. (Note: just because a Python file is created, does not mean it is correct. You should always test the Python code).  
To generate the python file of the umple file, run `java -jar ./umple-1.32.1.6535.66c005ced.jar Test.ump -g python`. It is exactly the same as the command for generating Java but you are adding "-g python" to the end.
4. Create a python equivalent of the Java file: Write a Python equivalent of a Java file generated from Umple that has the correct features to be generated so that you know what you need to change for the Python generated file.

## Commands

Commands for generating Java and Python files in umple/dist folder:

    java -jar ./umple-1.32.1.6535.66c005ced.jar -h

    java -jar ./umple-1.32.1.6535.66c005ced.jar Test.ump

    java -jar ./umple-1.32.1.6535.66c005ced.jar Test.ump -g python
(Note: replace "umple-1.32.1.6535.66c005ced.jar" with the name of the umple.jar file in your /dist folder)
<br/>
TXL commands: 

    txl ./dist/Test.java ./UmpleToPython/txl/umpleJavaToPython.txl
## Diagrams
