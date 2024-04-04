Each CSI 4900 participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

# Log Entries
## April 1, 2024
During the meeting with Prof. Lethbridge, we found that my generated output didn't exactly match what Prof. wanted. I have to make further modification to the code. However, I'm afraid that I don't have much time to work on it this week, since multiple tasks to do from the other courses. I will try to get this done next week.

## March 25 - 26, 2024
I made new changes to the ecore generator, for now, the generator should be able to identify the "enum" keyword, however, it only works for one type of syntax. I have also add the new test case for this syntax, and make the commit to the PR #2116. I need to further polish the code to make it work for other scenarios.

## March 22, 2024
During the group meeting, I asked Prof. Lethbridge for further clarification of Ecore issue. We discovered that the two syntaxes in Umple for enums are not synonyms. The one that doesn't have the keyword 'enum' declares both the enum type and an attribute of that type. The one that does have the keyword enum just delcares the type. I will need to add new test cases for the case where the enum keyword is present.

## March 18 - 19, 2024
I returned to the work on the Ecore issue. I made some changes on the original code to match the expected output, and this time UmpleOnline give me the correct output. I thought the issue is easy to solve since I already have the correct format of the output, and the full build is also successful. But soon I realized that it is not that simple, my code also need to pass the huge amount of test cases on the server to be prove as vaild. So I need to consider every possibilities to make sure the code is working, and I need a little more time to work on it.

## March 15, 2024
During the group meeting, I asked Prof. Lethbridge for help. He instructed me to go through the build process and tried to find the problem. After tried many possibilities, we figured out that I just need to run the scripts instead of manually enter the command on the console, which can ensure that my server is up to date. The problem is so tiny that I could never find it out by myself.

## March 10 - 13, 2024
I was working on the issue #2101 Enums Not Generated Correctly in Ecore, I successfully setup UmpleOnline in my own machine so I can test my code easily. I spent time on analyse the code structure and tried to make some simple changes in order to understand the code better. However, I found that when I modified the code, the change was not reflected on the UmpleOnline, therefore I cannot verify my changes correct or not. I have made multiple attempt to figure out what was wrong, including rebuild the server in another way, setup the whole project from the beginning, but the problem still exists.

## March 7, 2024
I have finished my report on the security issues that I solved, it contains the full steps and details of my work. In addition, there still is one security alert left, which is "node-static and @nubosoftware/node-static vulnerable to Directory Traversal #16". I left this because I failed to find a possible solution for it. The package node-static does not have any newer version that fix its vulnerability, and it is also not possible to remove this package from the project.

## March 4 - 5, 2024
To solve the security alerts #25 and #26, I followed the similar process as before. However, it seems that there is no safe way to upgrade the package this time, the solution requires the upgrade on the major version of a package, which may cause some potential problems. In order to make sure it is safe to upgrade, I did a full test on the functionalities of the system. In the end, I conclude that there is no problems to upgrade this package, so I opened a pull request #2108 to commit this.

![2024-02-29 193309](https://github.com/umple/umple/assets/113720531/5911c16d-eaa7-4f31-9c74-2dd018dab7c6)

## March 1, 2024
In the group meeting, I was assigned a new issue, which is "Enums Not Generated Correctly in Ecore #2101". And I will start to work on this after wrap up my security issues.

## February 28 - 29, 2024
I figured out to use npm to analyse the dependencies for me, which end with the following result.

![2024-02-29 182123](https://github.com/umple/umple/assets/113720531/21a228ca-ab72-4c77-9404-0127772324ef)

Fortunately, it showed me a way to remove the vm2 package completely, by updating several packages that are dependent to it. After doing that, I rebuild the project successfully, and the functionalities are running normally. This should fix the security alerts #28 and #29 - vm2 Sandbox Escape vulnerability. So I opened a pull request #2104 to commit this.

## February 19 - 23, 2024
This is the reading week, I got time to explore further on the security alerts that I got before. After looking through the alert’s description, I found that all these alerts are cause by the vulnerability in the particular version of the corresponding packages. It seems that they can be fixed easily by upgrade the package version, but it is more complicated than that. In fact, all these alerts have a specific reason that cannot be upgraded, I talk about these reasons in detail in my report.

In order to solve this problem, I tried to look through the package-lock.json to figure out the dependencies by myself, but then I realize that this is difficult, the dependencies are just too complicated. So the progress is kind stuck here.

## February 9 - 16, 2024
This week is really busy for me due to 4 consecutive midterms and few assignments to do. So I didn't get time to make progress on the project.

## February 2 - 8, 2024
Explored more on the "Node.js HTTP Pipelining Denial of Service" vulnerability. I found that it is caused by the HTTP server in Node.js 0.10.x before 0.10.21 and 0.8.x before 0.8.26 allows remote attackers to cause a denial of service (memory and CPU consumption) by sending a large number of pipelined requests without reading the response. The common solution is update the Node.js version.

![thumbnail_Screenshot 2024-01-25 124406](https://github.com/umple/umple/assets/113720531/4025d70b-0aa7-43e7-8066-ab4a5078cc2b)

In addition, I have a meeting with group member Yongquan Long and Junpeng Wen, and I agreed to give them assistance on the C++ generator feature. I have set up the code relate to C++ generator on my machine and start to test on it.

I'm also planning to pick some issues in the Umple repository to work with. Some options:\
"Improvements to UmpleOnline E and G mode buttons and switching #1955"\
"Yuml Class Diagram in UmpleOnline sticks as the first one generated in the session #1895"

## January 30 - February 2, 2024
Unfortunately, I had a bad flu during these days, so there are not much work done. And I have to be absent from the group meeting on February 2.

## January 26, 2024
In the group meeting, I agreed to keep working on the security issues I had. Prof also sent me another issue "Node.js HTTP Pipelining Denial of Service" to investigate.

In the meantime, I agreed to give some help to the group members who work on the other features when needed, since the workload for the security issues are not that much.

## January 20 - 25, 2024
Explored 3 security alerts:
* vm2 Sandbox Escape vulnerability#29
* semver vulnerable to Regular Expression Denial of Service#26
* Axios Cross-Site Request Forgery Vulnerability#35

I found that all these issues are related to the version upgrade and conflicting dependencies.

In the meantime, I learned some basic cybersecurity concepts, like denial of service(DoS), elevation of privilege (EoP), etc.

## January 19, 2024
In the group meeting, I decided to work on the issues related to security. Professor gave me some system vulnerability issues to start with.

## January 13 - 18, 2024
During the first week, I successfully setup the Umple environment on my machine, and further explored the Umple functionality.

## January 12, 2024
Our first CSI 4900 group meeting, Prof. Lethbridge introduce the overview of Umple project to us, and gave a task list where we can choose a task to work with.