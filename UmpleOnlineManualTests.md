# Manual UmpleOnline tests

Do the following groups of manual tests whenever you have made changes to UmpleOnline. This will help ensure everything remains working. Update this wiki page if you discover anything else that needs testing

Things to test in UmpleOnline when major changes made

In all cases, watch out for:
  - Unusually slow response time
  - Unexpected messages at the top of the screen
  - Diagram not updating as expected, repeatedly updating, having glitches
  - Errors in the look of the text

###  1. Basic class diagram tests

Start by loading 2DShapes class diagram

>   1.1 In E mode

      1.1 1 check a class can be moved

      1.1.2 Select a class and verify it is highlighted in the text

      1.1.3 Add an attribute in the diagram and verify it is added to the text

      1.1.4 Make some edits to the text and verify they appear in the diagram (after 3 seconds of no longer editing text)  ... try pasting text too

      1.1.5 Verify A and M buttons switch on and off attributes and methods

      1.1.6 Verify in options menu that attributes and methods button have same effect as 1.1.5

      1.1.7 Verify Java can be generated and executed

      1.1.8 Verify Python can be generated and executed

      1.1.9 Make an error in the text, e.g. type random data at top level and verify message

      1.1.10 Verify undo and redo work ... try undoing and redoing several times, including after loading examples

      1.1.11 Change indentation and verify Reindent Code works

      1.1.12 Extend a comment in the text and see the diagram does not change

      1.1.13 Verify toggling Manual sync turns off diagram update and has correct message

      1.1.14 Verify that hiding text with T menu + Text editor options  still allow editing

      1.1.15 Verify that hiding diag with D menu + Diagram options  still allow editing

      1.1.16 Verify that if you change the size of the entire window to various extremes that the code and diagram rearrange themselves sensibly

      1.1.17 Verify that you can increase the width of the text or diagram by hovering next to the centre menu and moving left and right

      1.1.18 Verify photo ready in preferences

>   1.2 Change to G mode

     1.2.1-17 repeat 1.1.* as tests 1.2.*

     1.2.18 Verify pinch to zoom in preferences

>   1.3 General text editing

      1.3.1 Verify that as lines of text are seleted the Line field updates

      1.3.2 Verify that the line field can be typed into to jump the text to a line

      1.3.3 In a large example with many lines o text, type 999 into the line number box and verify it jumps to the end

      1.3.4 Verify it is possible to collapse and expand all {} blocks of different kinds (classes, methods, blocks in methods)

      1.3.5 Verify that when the cursor is next to a bracket, the matching brackets are highlighted for curly brackets, square brackets and parentheses

      1.3.5 Verify that unmatched brackets result in them being highlighted in red.
      
>   1.4 Add a tab and verify that one can edit in that mode too and switch back to other tabs resulting in the diagram switching

### 2. Verify the items in the Save&Load menu on any example

>   2.1 Verify a .ump file can be dragged and dropped to load a new model at Load From Browser

### 3. Verify multiple examples of class diagrams

>   3.X Repeat a selection of 1.1 and 1.2 tests with different examples 

### 4. Verify multiple examples of state diagrams

>   4.X Repeat a selection of 1.1 and 1.2 tests with different state machine examples 

### 5. Verify class diagram editing in E mode. Edit the diagram as follows and verify the text

>   5.1 Test adding and deleting of attibutes in the diagram

>   5.2 Test Creating  an association in the diagram,

>   5.3 Test moving the endpoints of an association in the diagram

>   5.4 Test creating a generalization in the diagram

>   5.5 Test opening the layout editor in the Show View menio of options and tweaking (will not update until some other change is made to the text)

### 6. Repeat some items in test 5 in a other examples, including very large ones

### 7. Verify class diagram editing in G mode

>  7.1 Verify that double-click and right-click on a class bring up a menu

>  7.2 Verify the class is selected too in several cases

>  7.3 Known bug: Verify double click and right click on an attribute bring up attr-edit menu

>  7.4 FUTURE: Verify the correct attribute is selected in the text in several cases

>  7.5 Verify that double-click and right click on an association

>  7.6 Verify the association is selected in the text in several cases  

>  7.7 Test all of the items in the class menu

>  7.8 Test all of the items in the attribute menu

>  7.9 Test all of the items in the association menu
 
### 8. Repeat some items in step 7 in several different examples including very large ones
  
### 9. Verify state machine editing in S mode. Use Agents Communicating

>  9.1 Verify that double-click and right click on a state brings up a menu

>  9.2 Verify the correct state is selected in the text in multiple places

>  9.3 Verify that double-click and right click on a transition brings up a menu

>  9.4 Verify the correct transition is selected in the text in multiple places

>  9.5 Test all of the items in the state menu, including editing all fields

>  9.6 Test all the items in the transition menu, including editing all fields
  
### 10. Repeat some items in step 9 with other examples, including deeply nested ones and ones with complex transitions and embedded code

### 11. Verify everything in the user manual pages for Umple is up to date and works .. particularly thigs that have not been tested in the above

  (it may be necessary to update the manual or to fix bugs)

>  11.1 Verify the shortcuts work as per the Shortcuts section of this manual page
    https://cruise.umple.org/umple/UsingUmpleOnline.html

>  11.2 Check the correctness of everything else on the above page.

>  11.3. Verify URL options work as expected. 

    See this manual page and try the options as you load a URL 

    https://cruise.umple.org/umple/UmpleOnlineURLoptions.html

>  11.4 Verify embedding still works 

    https://cruise.umple.org/umple/UmpleinPresentationsandDocuments.html

>  11.5 Verify Colouring still works

     https://cruise.umple.org/umple/Coloringmodelelements.html

### 12. Verify Tasks feature works as expected (see relevant user manual pages)

>   12.1 Create a task (repeat a couple of times with different data)

>   13.2 Verify in a different browser tab that a student can submit a task

>   13.3 Verify that an instructor can see the results
  
### 13. Verify that all of the various generation options generate sensible output

### 14. Verify the new collaboration feature (select to collaborate at URL and then take the URL and open in a different browser or browser tab, making sure that the text updates in real time).

>  14.1 Test when one user switches internal umple tabs

>  14.2 Test when users generate output

>  14.3 Test when users request execution

>  14.4 Test when one user has not done anything for over 5 minutes

>  14.5 Test when a user is no longer displaying the browser tab, and then comes back to it

>  14.6 Test when a user pastes text, clobbering what another user is editing

>  14.7 Test when a user does not have the text pane visible, just the diagram pane

>  14.8 Test when the users have different diagram panes
   
### 15. Repeat a subset of the above texts in different browsers (Chrome, Firefox, Opera, Edge, Safari)