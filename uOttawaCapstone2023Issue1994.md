# T43 Python Concurrency and Timing from Umple
## Outline

- Team members and their roles
- Objectives
- Expected/anticipated architecture
- Anticipated risks
- Legal and social issues
- Initial plans for first release, tool setup, etc

## Team members and their roles

Patrik: Meeting Leader, Developer
<br/>
Hajira: QA, Developer
<br/>
Fred: QA, Developer
<br/>
Nisarg: Architect, Developer
<br/>
Utibe: Architect, Developer
<br/>
** Roles are not strict, and most members will be doing a variety of tasks

## Objectives

- bring the python generator closer to the level of the Java generation
- fixing the concurrency and timing of the statemachines
- executing python within UmpleOnline the same way as executing java
- some java classes need to be converted and stored in the template files

## Expected/anticipated architecture

- Testing: Implementation tests
- Languages/Tools/Frameworks: TXL
- Architecture: Similar to UmpleToJava structure except with TXL. PythonGenerator to generate the code, TXL to translate Java to Python.
- IDEs: VSCode

## Anticipated risks

- Introducing new dependencies or tool versions that are not compatible with the current repository.
- Many edge cases that are not anticipated for because the Java code is not converted over perfectly.

## Legal and social issues

- No legal or social issues.

## Initial plans for first release, tool setup, etc

- Most members set-up umple and do backend testing in the dist directory.
- Hajira has umple online set up on her Mac laptop.
- Implementation test results are viewed in dist/qa. 

## Logistics
- Sprint Lengths: 2 Weeks
- Weekly Meetings/Sprint Planning: Every week on Monday at 5pm approx.
- Client Meetings: Meeting regularly with client at least 4-5 times per semester
- Updating meeting notes every meeting

## Customer
- Customer: UmpleOnline
- Client: Prof. Timothy Lethbridge
- Contact: timothy.lethbridge@uottawa.ca (MS Teams)

