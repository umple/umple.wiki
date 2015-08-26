Each [UCOSP](http://ucosp.ca/) participant is asked to log all their accomplishments as well as the difficulties they have getting set up to understand Umple and other experiences they have. Difficulties might include understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly. The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

# Log entries in **reverse** chronological order

## May 8 2014
Added Umple iPad App description in here
https://github.com/charlesmwang/Umple-iPad-App/wiki/Umple
<br>
Created a new issue for the iPad App (Issue 554 (on Google Code))<br>
<br>
<h2>May 6 2014</h2>
Added the ability to edit and add methods and attributes to new class and existing class<br>

<h2>May 5 2014</h2>
Added the ability to add new class to the diagram<br>
<br>
<br>
<h2>May 4 2014</h2>
Checked Issue 544 (on Google Code) and found out that the "use" keyword was crashing the parser.<br>
<br>
iPad App<br>
Improved "animation" performance of the association line.<br>
The previous method was taking so much memory.<br>
The new method significantly reduced the memory usage.<br>
Made it integrate well with scroll view.<br>

<h2>April 24 & 25 2014</h2>
Worked on Umple iPad App<br>
<br>
<a href='https://github.com/charlesmwang/Umple-iPad-App'>https://github.com/charlesmwang/Umple-iPad-App</a>

<h2>April 22 2014</h2>
Tested that my fix in Issue 503 (on Google Code) resolved Issue 520 (on Google Code) and Issue 320 (on Google Code) .<br>
Found out that the example listed in Issue 450 (on Google Code) worked.<br>
Added an example that Issue 450 (on Google Code) would fail.<br>
<br>
<h2>April 19,20,21 2014</h2>
Worked on implementing the fix for Issue 503 (on Google Code) inside the cruise.umple src folder.<br>
Modified the UmpleSync_Code.ump as well as other files. Added a functionality to parse umple code from string object, rather than file object. I first split the UmpleCode to main code and layout code. Used umple parser to extract class names in the main code. Stored the classes in a HashMap. Compared that with the layout code in the other function. Then I tested the code manually by executing java command - calling umplesync.jar from shell. It worked nicely. However, on UmpleOnline, the issue still existed. Then, checked the problem by printing each line in the umple code inside cruise.umple. Found out the json sent was invalid. Checked the json and saw the <p>URL_SPLIT was included (Issue 542 (on Google Code)). After removing it, everything worked nicely. Then checked to see that what would happen if I revert the files I modified in cruise.umple. Then, it still worked. Also, modified the umple_association.js file since it cause UmpleOnline to cause an infinite load time. Submitted a patch for Issue 503 (on Google Code).<br>
<br>
<h2>April 18 2014</h2>
Attempting to fix Issue 503 (on Google Code) in server-side. Had some compilation error due to my files, however fixed but downloading a new project. Had initial trouble for umple_sync.jar file not reflecting my changes. Realized that extra ant built command (packageJars) was necessary to compile the code to jar file for umple_sync.jar file.<br>
<br>
ant -Dmyenv=local -f build/build.umple.xml umpleSelf compile packageMainJar packageJars<br>
<br>
<br>
<h2>April 17 2014</h2>
Fixed Issue 541 (on Google Code) and sent a patch.<br>
<br>
<h2>April 14 2014</h2>
Proceeded with a client-side fix for Issue 503 (on Google Code).<br>
<br>
<h2>April 13 2014</h2>
Tim sent a reply about the patch not working for example, accident. Tested my code with the accident example and it deleted the class. Tried to debug the problem by printing classes in the diagram and matching them with the umple code, but cannot find the problem.<br>
<br>
<h2>April 12 2014</h2>
Found the code location to insert my code. Performed test by creating a class, moving it, and renaming it. My code deleted the extra class automatically. Submitted patch.<br>
<br>
<h2>April 10 2014</h2>
Trying to use regex to extract classes in the umple code and compare that to the diagram view.<br>
Made the fix temporarily using a keyboard shortcut (debugging).<br>
<br>
<h2>April 9 2014</h2>
Investigated UmpleSync_Code and Generator_CodeUmple to see if Issue 503 (on Google Code) is solvable.<br>
<br>
<h2>March 29 2014 - April 6 2014</h2>
Visited Europe for Spring Break.<br>
<br>
<h2>March 27 2014</h2>
Fixed bugs in previous implemented method, however if association is included, the umple online will freeze.<br>
<br>
<h2>March 26 2014</h2>
Investigated Issue 503 (on Google Code). Implemented a poor way to fix the issue by comparing the umple code and the layout code. Deleted the previous class name. The issue was that when renaming the class name, it did not rename the class name in the layout editor and the old class was not deleted.<br>
<br>
<h2>March 20 2014</h2>
Submitted Issue 527 (on Google Code) with some bug fixes<br>

<h2>March 19 2014</h2>
Submitted Patch for Issue 49 (on Google Code)<br>
Worked on Issue 527 (on Google Code) and implemented restoring saved preferences<br>

<h2>March 18 2014</h2>
Implemented all keyboard shortcuts in Issue 49 (on Google Code)<br>
Might considering making a separate javascript file just for keyboard shortcuts<br>
Attempted to update the jQuery version as well as jQuery UI files one by one, but no success<br>
CodeMirror needs to be updated as well<br>

<h2>March 16 2014</h2>
Investigated possible issues that togetherjs does not work with Umple<br>
<ul>
<li><b>jQuery version conflict</b></li>
<li><strike>Umple Online does not support websocket</strike></li>
</ul>
<br>Error from console:<br>
<pre><code>Uncaught TypeError: Object #&lt;Object&gt; has no method 'on'</code></pre>
The on method is in the newer jQuery version. When the new jQuery version is loaded into umple online, togetherjs works, however, the umple page collapse.<br>
<br>
<h2>March 12 2014</h2>
Implemented some shortcuts in Issue 49 (on Google Code) Shift+Arrow <br>
Tested togetherjs for collaboration.<br>
Cannot get it working right.<br>
<br>
<h2>March 7 2014</h2>
Investigated Issue 503 (on Google Code)<br>
<br>
<h2>March 6 2014</h2>
Created an issue that allows user to restore its previous umple online session.<br>
<br>
<h2>March 5 2014</h2>
Created a patch for Issue 515 (on Google Code).<br>
The reason of the bug is described in the issue 515 (on Google Code) page.<br>
Implemented and testing session restore using cookies.<br>
In the cookie I am storing the filename as well as its expiration.<br>
The umple online page will display a link next to the bookmark link.<br>
<br>
<h2>March 3 2014</h2>
Added a wiki page for debugging tools in web development.<br>
<a href='https://code.google.com/p/umple/wiki/DebuggingInWebDevelopment'>https://code.google.com/p/umple/wiki/DebuggingInWebDevelopment</a>
Went through my semester plan with my Professor.<br>
Creating session restore functionality using filestorage.<br>
The data will be stored in client side.<br>
<br>
<h2>Feb 28 2014</h2>
Submitted Patch for Issue 49 (on Google Code) that includes new shortcuts and added shortcut help text next to the class, association, generalization, undo, and redo.<br>
<br>
<h2>Feb 27, 2014</h2>
First thought it was a client side issue, but further investigated it and found that it was a server-side issue.<br>
<br>
When we add a list or a comparator, the client calls editClass and editAssociation.<br>
When the editAssociation is called, the umpleCode attached is blank.<br>
However, I set breakpoint and found that the editClass returns a blank umple code.<br>
I verified this by creating and editing/dragging the class and it returned a nonblank umple code.<br>
Checked the compile.php and found the line that calls the editClass in UmpleSync.jar.<br>
In the source file, the file is UmpleSync_Code.ump.<br>
The section that is causing the disappearance I think is in editAction.<br>
I think the UmpleSync.jar cannot read the attribute:type:list properly.<br>
<br>
<h2>Feb 26 2014</h2>
<s>Found (thought) the Issue 515 (on Google Code) was a client-side issue.</s>
When we add a list or a comparator, the client calls editClass and editAssociation.<br>
<s>When the editAssociation is called, the umpleCode attached is blank.</s>
<s>The result of the editAssociation erases the content in the code editor.</s>

<h2>Feb 21 2014</h2>
Added new shortcuts to Issue 49 (on Google Code).<br>
<br>
'c' - Add new class<br>
'a' - Add new association<br>
'g' - Add new generalization<br>
'ctrl-z/cmd+z' - undo<br>
'ctrl+y/cmd+shift+z' - redo<br>
Using mousetrap to hand multikey shortcuts.<br>
<a href='http://craig.is/killing/mice'>http://craig.is/killing/mice</a>
Testing the shortcuts.<br>
<br>
<h2>Feb 14 2014</h2>
Created a delete shortcut for Umple Online for Issue 49 (on Google Code)<br>
Initially had trouble with it because when editing the model in the textfield, the model gets deleted.<br>
Workaround of this issue was using jQuery to find elements in the nested tree for an input.<br>
If input was not found, delete the class diagram.<br>
Sent a patch and waiting for approval<br>
<br>
Found a bug in Umple Online - Issue 515 (on Google Code)<br>
<br>
Investigated Issue 204 (on Google Code)<br>
Now can drag class diagram for touchscreen device.<br>
Problem is that it can only drag the newest generated class model.<br>
Will work on improving this one.<br>
For the touch, I am using hammer.js<br>
<br>
<h2>Feb 13 2014</h2>
Investigated Issue 49 (on Google Code)<br>
<br>
<h2>Feb 9 2014</h2>
Code Sprint Day 3<br>
Found a bug in Umple Online - Issue 503 (on Google Code)<br>
<br>
<h2>Feb 8 2014</h2>
Code Sprint Day 2<br>
Created a patch for Issue 89 (on Google Code)<br>
<br>
<h2>Feb 7 2014</h2>
Code Sprint Day 1<br>
Successfully Installed Umple<br>
Investigated Issue 450 (on Google Code)<br>
Investigated integrating Umple with cloud9<br>
<br>
<h2>Feb 5 2014</h2>

Miguel Garzon created this initial entry for Charles. Welcome abroad!