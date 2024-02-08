Each CSI 4900 participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

# Log Entries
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