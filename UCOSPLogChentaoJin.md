Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Date

### April 12, 2024
Solved Python compilation failure on server, added line transformation for Python file compilation error message.

### April 5, 2024
Debugged umple.jar file for Python compilation, and will keep debugging the Python compile error on the server.

### March 29, 2024
Push the branch to the test server for testing, written python compilation error to file in Linux

### March 22, 2024
Installed dependencies on a Linux virtual machine to test

### March 15, 2024
Successfully compiled Python umple code and generated error msg to log file

### March 8, 2024
Modified main umple code to write system process information to log file and inspected the process of compiling java umple code.

### March 1, 2024
Push the solution for the "generated python execution result remains error", working on new feature which points the user to the correct line of the input .ump file when a compilation error or and execution error occurs.

### February 24, 2024
Debugged the "generated python execution result remains error" by modifying the Main_Code.ump, the bug was solved, but still inspecting related problems and finding a more scalable solution.

### February 18, 2024
Modified Main_Code.ump, compiler.php, and codeExecution server for Python execution, the python execution is working after rebuilding the jar file.

### February 12, 2024
Modified compiler.php for Python execution, the new implement was not accepted, will undo some changes and implement in another way which professor specified.

### February 9, 2024
Developed Python execution on nodejs server and docker container, python and java code can be executed based on correct request. Working on python code generation.

### February 4, 2024
Debugged Java execution code for Windows development environment. Pushed to new branches and initialized a merge request.
Create a new issue [Develop Python execution #2093](https://github.com/umple/umple/issues/2093)

### February 2, 2024
Mofidied Java execution code, and wrote auto script to make it available on the Windows development environment. Pushed to new branches and initialized a merge request.

### January 26, 2024
Succeed in launching local PHP umple online server, assigned myself [ocument diagram options in UmpleOnline and Gv generation #1885](https://github.com/umple/umple/issues/1885)

### January 15, 2024

Failed in setting up local UmpleOnline service on Windows after reading and going through setup instructions 3 times, had a problem running setup.sh file to run docker containers, have asked TA who also works on Windows for help. I will validate other configurations with TA to troubleshoot the reason for failing to launch the service.
![image](https://github.com/umple/umple/assets/90648021/82e40312-ea8b-4863-b800-d7c016bf173d)


### January 12, 2024

Got assigned issue ["Synchronized" keyword translation from Java to Python is incomplete #2071](https://github.com/umple/umple/issues/2071), started searching on fields related to synchronization function in Python, separately tested and validated feasible solution to solve the problem in test file.
