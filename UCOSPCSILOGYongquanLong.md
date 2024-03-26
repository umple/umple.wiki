Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

***
# Log Entries

## March 25, 2024
We submitted our pull request, which Professor Timothy Lethbridge reviewed and merged into the branch. Following that, we met with Dr. Ahmed over the weekend and today. With his assistance, we debugged the generator using IntelliJ, identified parts related to Cpp, and plan to next address fixes for the association class. This aimed at deepening our understanding of the C++ code generator and facilitating the debugging process for it.

## March 19, 2024
We adjusted the code's index to align with the existing codebase, and we're testing the updated "Hello World" examples on a local machine and plan to PR it. For the C++ code generator, we continue to fix bugs and still await further instructions from Dr.Ahmed Husseini Orabi.

## March 11, 2024
Under Professor Lethbridge's advice, we initiated a new branch for a thorough update of the Eclipse Umple Plugin. We've updated our "Hello World" examples and are waiting for the update of the Python generator so we can better proceed. Additionally, we're fixing bugs in the C++ code generator.

## March 3, 2024
In our last meeting, Professor Lethbridge assigned us the task of updating the "Hello World" examples and making updates to the Eclipse Umple Plugin. After consulting with Dr. Ahmed Husseini Orabi, we faced some issues related to Gradle configuration. Upon discussing these challenges with Professor Lethbridge, it was clarified that the difficulties we experienced were not due to Gradle itself, which was confirmed to be operating correctly in other setups. Still working on executing the Master. ump file within the RTCpp.

## February 25, 2024
Our team continued working on resolving the issues identified in the code. Building upon our previous efforts of modifying compiled time errors and adding the main method, we encountered problems with the example generator in the association Umple code. And today during our meeting with Dr. Ahmed Husseini Orabi, he provided us with a valuable approach based on the Nebula plugin to identify breakpoints in the code. We will now integrate this strategy into our debugging process to address the association Umple code issues effectively.

## February 20, 2024
Throughout the week, our focus remained on translating Umple examples into C++ code. However, we encountered runtime errors in several examples during this process. As a result, our primary goal shifted to identifying and resolving these errors through rigorous debugging and thorough code analysis. In tackling these challenges, we sought guidance from Ahmed, and he suggested we to use Eclipse to modified the run-time process.

## February 16, 2024
This week, we have successfully implemented the "Hello World" example in C++. On Tuesday, we engaged in a productive meeting with Ahmed Husseini Orabi. During our discussion, Ahmed provided us with valuable guidance and support as we transitioned into the next phase of our project. Our objective now is to adapt more Java examples from Umple online into C++ code, and additionally, we'll be diligent in rectifying any syntax errors in the source code.

## February 7, 2024
This week, to address the problem, We try to implement a solution that involves removing the extraneous main functions and ensuring that only the correct main function is generated. This required a detailed review of the Umple template responsible for C++ code generation and making the necessary adjustments to its logic. Additionally, We try to update and include the required libraries to support the changes, enhancing the overall efficiency and cleanliness of our codebase. Our efforts were geared towards ensuring the robustness of our Umple code generator, particularly in its application to different C++ examples.

## February 3, 2024
We delved deeper into the mechanisms of Umple's code generation, particularly focusing on the conditions under which the main function is generated, which led to the discovery of redundant main functions in our project's output in issue #1797("Hello World" example). We had a meeting with Ahmed Husseini Orabi, and under the help form Dr Orabi after a thorough examination of the generated C++ code, We identified the specific triggers causing these redundancies. This involved analyzing the conditions under which Umple decides to generate a main function and distinguishing between necessary and superfluous instances. 

## January 26, 2024
The work was centred on enhancing the C++ "Hello World" example in our Umple project (issue #1797), with a focus on showcasing Umple's capabilities in this language. I also embarked on learning CMake, recognizing its importance for the development and testing phases of our C++ code in Umple.

## January 19, 2024
In our project meeting, under the guidance of Professor Lethbridge, my teammate Junpeng and I have decided to dive deeper into the C++ aspects of Umple, which play to our strengths and interests. During this time, I also engaged in a thorough analysis of Umple's architecture, uncovering new perspectives and trying to understand from a C++ viewpoint.

## January 12, 2024
Our inaugural CSI4900 Umple project meeting introduced me to the fundamental components of Umple. I learned about its unique approach of integrating model-driven development with traditional programming, which involves incorporating UML elements directly into code. My exploration went beyond the basics, delving into Umple's syntax and its model-to-code transformation capabilities, with a keen interest in UmpleOnline, its primary development platform. We discussed the initial challenges in setting up our development environment.
