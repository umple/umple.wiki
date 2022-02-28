# Approach

We would start by extending the current JavaGenerator. That generator would then output modified UmpleToJava code. These modifications include tracking of code that should not be translated and using the Python code defined in the language specific methods. Those files could then be translated with TXL. Once the files are translated by TXL they would be outputted to the user.

Steps for the PythonGenerator (extended from JavaGenerator) :
1. Generate modified Java
1. Convert to Python with TXL (generates new .py files)
1. Delete the generated Java files
1. Output the Python files


# Concerns
## Skipping .java file generation
The first concern is skipping the generation of the intermediate .java (in order to avoid cluttering the file system). With a bit of research we are of the opinion that generating the intermediate .java files will be required. We would have to do more research into running TXL on a string or some other format instead of a file to confirm this hypothesis. The current plan would be to generate the .java files and remove them after they have been translated.

## Identifying code that should not be translated by TXL
### Developer Defined Methods (with no language specified)
The second concern is identifying the code inside the developer defined method and to not translate that code. We could fix this by overriding the JavaGenerator and adding some comments in those methods like //Developer code starts here and //Developer code ends here.

### Language Specific Methods
The third concern is methods defined with multiple languages in Umple. The easy fix is to override the JavaGenerator and only output the methods tagged with either Python or nothing. TXL will handle the rest of the translation.
