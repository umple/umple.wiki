# Working on the Python Generator

## Updating the TXL in Umple.

Due to the requirement of the umple.jar file to work in a command line environment and limitation with file generation through a jar, the contents of the TXL files have to be manually written as strings inside of the code. A python program has been written to automate this task to a point.

1. Go to "umple\UmpleToPython\txl"
1. Replace all modified TXL files here
1. Run the "txlFileContentShortner.py" file
1. Copy the output (if done in IDLE, you will see a box with "Squeezed text (___ lines)." You can simply right click and copy the text without opening the text)
1. Now, go to "umple\cruise.umple\src\generators"
1. Open "Generator_CodePython.ump" 
1. In the "generateTxlFiles()" method, there is a String 2D array called filesData. Replace this array with the text copied from the python file
1. At the top of the generator there is a constant called "TXL_VERSION". Increment this value
1. You can now build Umple and the new TXL files will be generated

Note : You may also want to update all the files in  "umple\umpleonline\scripts\txl" (along with the version number update to "TXL-Version.txt") in order to avoid unecessary writes to the UmpleOnline servers.