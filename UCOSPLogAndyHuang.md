# Introduction
I am Andy Huang, an undergraduate student at the University of Ottawa. This wiki page documents my progress and contributions to the Umple project during my CSI4900 project course.

### Enhanced Keyboard and Input Handling in UmpleOnline
### 2024-04-13
* **Direct Application of Changes with Enter Key**: Users can now apply changes immediately by pressing the Enter key. This shortcut reduces the need for additional mouse clicks, speeding up the editing process within diagrams.
* **Improved Visibility of Feedback Messages**: I have implemented contextual feedback messages which now appear in red next to the related input field. This enhancement helps users quickly identify and understand any issues or confirmations related to their actions.
* **Escape Key Functionality for Operation Cancellation**: Added the ability to use the Escape key to cancel ongoing operations. This feature provides a straightforward method for users to revert changes if they change their mind mid-operation, aligning with common UI patterns.
* **Enhanced Input Validation**: Invalid inputs are now explicitly rejected, and error messages are displayed immediately. This validation process helps prevent errors earlier and informs users about the nature of their input mistakes, ensuring a smoother experience.
* **Fix for AgentsCommunicating Transition Issue**: Resolved a bug where transitions in the AgentsCommunicating scenario triggered incorrect behaviors. The fix ensures that transitions now correctly reflect the intended state changes, enhancing the reliability of the model simulation.
* **Handling Complex Transitions**: For state diagrams involving complex transitions with multiple arrows, I have added a display message that alerts users when multiple transitions are selected. This feature helps in managing intricate state changes more effectively.

### Modify test case
### 2024-04-10

* **Code Readability Improvements**: I have modify code to enhance readability and maintainability by remove empty line and add comments.
*  **Test Case Modifications**: To align with the latest updates and functionalities, I have revised existing test cases, now it can passed the test when create pull request.

### Further Enhancements to Diagram Interaction in UmpleOnline
### 2024-04-02

* **Message for  Association Classes**:  I have implemented a message that appears when a user tries to add a role name to one end of an association without a corresponding role name at the other end. The message, "To add a role name at this end, there must be a role name at the other end first," ensures users maintain necessary relationships clearly and correctly.
* **Post-Edit Selection Highlighting**: I've added functionality to automatically select and highlight diagram elements such as transitions and associations after they are edited. This feature helps users visually track changes they have made by immediately drawing attention to the modified element. 

### Testing and debugging 
### 2024-03-28
fix a JavaScript error that cause build failed. 

### Testing and debugging 
### 2024-03-24
notice some error for class diagram attribute menu, and transition menu, in the process of fixing them.

### Enhancements to Association Management in UmpleOnline
### 2024-03-19
I've finished working on context menu for association elements within class diagrams. This update significantly improves the way associations are managed and edited directly from the diagrams.

This context menu offers a suite of options for comprehensive association editing:

Change Multiplicity: Users can now adjust the multiplicity at either end of an association directly from the diagram.
Change or Add Role Name: Offers the flexibility to modify existing role names or add new ones, enhancing the semantic clarity of associations.
Delete Association: simplifying diagram maintenance.


### Enhancements to Transition Editing in UmpleOnline
### 2024-03-09
I expanded the interactive capabilities of state diagrams with a new context menu for transitions. 

The menu introduces the following functionalities:

Change Event Name: Streamlines the process of renaming transition events.
Change or Add Guard: Facilitates the editing or addition of guards, with the option to remove them entirely by clearing the input.
Change or Add Transition Action: Allows users to modify or add actions associated with transitions, providing the flexibility to remove actions by leaving the input blank.
Change Destination State: Enables easy redirection of transitions to different states.

### Issue Resolved - #2081 Part 3
### 2024-02-29

Following recent updates to UmpleOnline's Graphviz diagrams enhancing class and state interactions, I have further improved usability by focusing on transitions within state diagrams. Previously, modifying transitions can not be done using diagram.

this update introduces a context menu for transitions, accessible with a simple click. This menu allows users to quickly change the event name, destination state, or delete the transition directly within the diagram. 

### Issue Resolved - #2081 Part 2
2024-02-16

 Originally, attribute modifications were limited to operations available through the attribute context menus, which did not account for all user interaction patterns observed in modern UI/UX practices.

To enhance this, I have implemented functionality that allows users to modify attribute types directly from the diagram interface. This was achieved by extending the existing double-click event handling to include attribute elements within class diagrams. Now, when an attribute is clicked, g a dropdown menu allow users select operation for the attribute.

## Issue Resolved - #2081 Part 1
**2024-02-02**

Previously, UmpleOnline's Graphviz diagrams supported user interactions primarily through right-click context menus. While functional, this interaction model did not fully align with common user interface practices, potentially limiting user engagement and efficiency.

To address this, we introduced double-click event handling for both class and state diagram elements. This enhancement allows users to access the same context menus available via right-click with a more intuitive double-click action. The implementation involved adding dblclick event listeners to diagram elements, configured to trigger the same actions as their contextmenu counterparts.

The addition of double-click functionality streamlines diagram interactions, offering an alternative that may be more aligned with users' expectations from other applications and environments. It represents a step forward in making UmpleOnline's diagramming tools more accessible and user-friendly.

## Issue Resolved - #1906
### 2024-01-25
In the original version of UmpleOnline's compiler.php file, the HTML code for generating download links for SVG files opened the downloaded files in the same tab. This behavior could lead to the unintended loss of work if a user navigates back to the UmpleOnline editor.

To enhance user experience and prevent potential data loss, we modified the HTML code responsible for generating these download links. The key change involved adding the target="_blank" attribute to both the SVG file download links. This attribute instructs the web browser to open the linked document in a new tab or window, instead of navigating away from the current page.

With adding the target="_blank" modifications, clicking on "Download the SVG file for the following" links will now open the respective files in new tabs. 

# Setting Up the Development Environment
### 2024-01-23
follow steps [DevelopmentSetUp](https://github.com/umple/umple/wiki/DevelopmentSetUp) and [SettingUpLocalUmpleOnline](https://github.com/umple/umple/wiki/SettingUpLocalUmpleOnlineWebServer)

one common issue three of the group member faced when  Run ant -Dmyenv=local "full build" is  Ant build process is attempting to execute a Python command, but it's unable to find the python executable.
can be solve by Create a Python Symlink :

sudo ln -s /usr/bin/python3 /usr/bin/python

# Conclusion
This wiki page serves as a log of my contributions and progress in the Umple project. I will continue to update it as I work on more tasks and contribute to the project.