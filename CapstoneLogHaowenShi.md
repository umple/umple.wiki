Each Capstone participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## Issue 1517

First task I work on is fixing issue #1517 - Adjustments to the UmpleOnline main page.

There are five subtasks.

1. Change the 'Toggle Tabs' so

a. it is left of the 'Generate Java': change the code order of the 'Toggle Tabs' behind of 'Generate Java'

b. It just says 'Tabs':

<span style="font-size: 30%; white-space:nowrap;">

<a class="button2" href="javascript:Page.toggleTabs()" title="Toggle tab visibility">Tabs</a>&nbsp;

</span>

c. It is slightly darker when the tabs are active' and lighter when they are not (same as the A, M and other buttons.

2. Change 'Create Bookmarkable URL' to 'Save as URL'

<a class="button2" id="topBookmarkable" href="javascript:Page.createBookmark()" title="Create a URL for this model that will allow you to come back and edit again. The URL will persist for a year after its last edit.">Save as URL</a>

3. Change 'Run in Docker for speed, or download' to simply 'Download'. Also take out 'from models' on the first line. This will save some space for the next item

<a class="button2" href="http://dl.umple.org" target="dlpage" title="Go to the page that gives instructions on how to download Umple for use in Docker, or Eclipse or on the command line">Download</a>&nbsp;

5. At the bottom, where it says '99999 visits since October 2018 | 9999000 commands run since July 2019'
change so it lists thousands, millions instead of giving the full number, in the following format '240 K visits since October 2018 | 1.44 million commands run since July 2019'

if ($count>=1000 && $count<1000000) {

		$count_new=number_format((float)$count/1000, 2, '.', '');
		echo "$count_new" ;
		echo " K visits since October 2018" ;
	}
	elseif ($count>=1000000) {
		$count_new=number_format((float)$count/1000000, 2, '.', '');
		echo "$count_new" ;
		echo " million visits since October 2018" ;
	}
	else {
		$count_new=$count;
		echo "$count_new" ;
		echo " visits since October 2018" ;
	}