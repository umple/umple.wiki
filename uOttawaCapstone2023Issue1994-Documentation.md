# T43 Python Concurrency and Timing from Umple Documentation
## Steps for developing TXL translations
The approach for any of the features we are working on in the Umple Python generator.
Based on the current features we have set up and working at Umple. We follow the following steps to develop and test TXL:
1. Create Umple file: Create an Umple file with the features that you want to translate into Python.  
Create an .ump file. You can find umple examples on [https://cruise.umple.org/umpleonline/](https://cruise.umple.org/umpleonline/) and [https://cruise.umple.org/umple/GettingStarted.html](https://cruise.umple.org/umple/GettingStarted.html). You can also use umple files that are used for implementation tests at umple\cruise.umple\test\cruise\umple\implementation.
2. Generate Java file from Umple file: look through the Java code that has been generated from the Umple file.  
Put the .ump file in the /dist folder in umple directory. In the dist folder, run the command `java -jar ./umple.jar umplefile.ump` where "umple.jar" is the umple jar file generated when you build umple and "umple.ump" is the name of the Umple file you want to generate the java of.
In my dist folder, I would run the command `java -jar ./umple-1.32.1.6535.66c005ced.jar Test.ump`.
3. Generate Python file from Umple file: look through the Python code that has been generated. If Python code has not been generated, it means that some Java code does have a Python translation working for TXL. (Note: just because some Java code is translated, does not mean it is correct).  
To generate the python file of the umple file, run `java -jar ./umple-1.32.1.6535.66c005ced.jar Test.ump -g python`. It is exactly the same as the command for generating Java but you are adding "-g python" to the end.
4. Create a python equivalent of the Java file: Write a Python equivalent of a Java file generated from Umple that has the correct features to be generated so that you have a target translation for when you are making TXL changes.
5. Create a Java file with the code you want to test: Create a Java file with the code you want to test. Run the TXL commands on the Java file to test your TXL changes.  
In the umple diretory you would run the command: `txl ./dist/Test.java ./UmpleToPython/txl/umpleJavaToPython.txl` where "./dist/Test.java" is the relative path of the Java file you would like to test.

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
