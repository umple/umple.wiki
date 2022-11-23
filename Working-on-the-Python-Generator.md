# Working on the Python Generator

The Python Generator is an extension of the Java generator. Contrary to the name this generator actually generates modified Java code that is then fed to TXL for the Translation from Java to Python.

The workflow for the PythonGenerator is as follows : Umple -> modified Java code -> txl (umpleJavaToPython.txl) -> Python

The python generator also uses a few of its own templates store in "umple\UmpleToJava\UmpleTLTemplates" :  

- class_PythonMethodDeclaration.ump
- python_uncaught_exception.ump
- PythonClassGenerator.ump

These take care of modifying some of the generated Java for Python without affecting the actual Java generation. Note that, in the future, if too many templates are being replaced, it would be a good idea to separate these python files and put them in UmpleToPython.

## Updating the TXL in Umple.

If you are updating the TXL for the Python generator, follow theses steps :

1. Go to "umple\UmpleToPython\txl"
1. Replace all modified TXL files here
1. Now, go to "umple\cruise.umple\src\generators"
1. Open "Generator_CodePython.ump" 
1. At the top of the generator there is a constant called "UMPLE_TXL_VERSION". Increment this value.
1. You can now build Umple. The build will automatically compile the TXL code and add it to the JAR file.
1. After running the build, go to "umple\umpleonline\scripts\txl".
1. Replace the .ctxl file with the new one created by the build in "umple\UmpleToPython\txl" and also make sure that you increment the version in the "TXL-Version.txt" so that it matches the one in the PythonGenerator.
