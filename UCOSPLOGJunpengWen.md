Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

### March 25, 2024
We successfully submitted a pull request that Professor reviewed and subsequently merged. In the following meetings over the weekend and on Monday with Dr. Ahmed, we utilized IntelliJ under his guidance to debug the generator, specifically focusing on the C++ components. Our next steps involve tackling fixes for the association class to enhance our grasp of the C++ code generator and streamline the debugging process.

### March 19, 2024
We've aligned the code's index with the current codebase and are conducting tests on the updated "Hello World" examples locally, with plans to submit a pull request. In the meantime, we're actively addressing bugs in the C++ code generator while awaiting further directions from Dr. Ahmed Husseini Orabi.

### March 11, 2024
Professor Timothy Lethbridge guided the updating of the Eclipse Umple Plugin, suggesting the need for an independent branch to redo the process. As for the "Hello World" examples, we have completed the necessary corrections and are currently awaiting updates to the Python examples before proceeding. Additionally, we are focusing on addressing bugs in the C++ code generator.

### March 4, 2024
Our team received instructions from Professor Lethbridge for last week's meeting to update the "Hello World" examples. This task required us to rename the HelloWorldExamples1py.ump file to HelloWorldExamples1pyAndCpp.ump and ensure the 0102HelloWorld.txt file correctly referenced this newly named file. Additionally, Professor Lethbridge directed us to update the Eclipse Umple Plugin. Following our discussion with Dr. Ahmed Husseini Orabi, we encountered challenges related to Gradle. We communicated these issues to the Professor, who clarified that our problems were not with Gradle, as it was functioning correctly in other environments. 

### February 25, 2024
Our team focused on addressing the runtime issues in our C++ code conversions from Umple. We previously modified compile-time errors and added the main method. However, we faced challenges with the association Umple code in the example generator. In our Sunday meeting with Dr. Ahmed, he suggested using the Nebula plugin to locate breakpoints in our code. This new approach will enhance our debugging efforts, helping us effectively tackle the association Umple code challenges.

### February 20, 2024
Our work involved continuing the conversion of Umple examples into C++. This phase was marked by encountering runtime errors in the examples. Seeking advice from Dr.Ahmed, we were guided to use Eclipse to modify the run-time process. Our focus shifted to a detailed debugging process and comprehensive analysis of the code to identify and resolve these runtime errors.

### February 16, 2024
This week following our successful implementation of the "Hello World" example in C++, we had a meeting with Dr.Ahmed Husseini Orabi(the previous developer for realtime C++) on Tuesday. During the meeting, Dr.Ahmed provided guidance and support for our next project phase, which involves converting Java examples from Umple online to C++ code.

### February 7, 2024
This week, we focused on resolving the issue of redundant main functions. We embarked on developing a solution that entailed removing unnecessary main functions while preserving the appropriate ones. This task demanded thoroughly examining and modifying the Umple template used for generating C++ code. We also dedicated efforts to updating and incorporating essential libraries to complement these changes. This was done to improve the efficiency and clarity of our codebase. The primary goal of these endeavours was to enhance the reliability and effectiveness of our Umple code generator, especially when applied to various C++ examples.

### February 3, 2024
Our exploration into Umple's code generation process intensified, especially regarding the criteria for generating the main function. This was pivotal in pinpointing the root cause of the duplicate main functions in our project's output, as highlighted in issue #1797 ("Hello World" example). In a productive session with Ahmed Husseini Orabi, and with his expert guidance, we meticulously dissected the generated C++ code. Our focus was to discern the specific factors triggering these redundant main functions. This required a deep dive into Umple's logic for main function creation, differentiating between essential and extraneous instances.

### January 26, 2024
I focused on fixing the "Hello World" example in C++ for our Umple project (issue #1797), aiming to ensure its functionality as a reliable example of Umple's C++ capabilities. This involves reviewing, diagnosing, and resolving the example's issues. Additionally, learning CMake is integral to our work for building and testing Umple's C++ code

### January 19, 2024
At the second CSI4900 Umple project meeting, I discussed the challenges I faced in setting up the development environment. Professor Lethbridge's crucial guidance helped resolve these setup issues, enabling me to progress in the project effectively. Additionally, Yongquan Long and I chose to focus on the C++ component of Umple, a decision well-suited to our skills and interests. During this period, I also dedicated time to exploring and testing Umple's functionality, which provided valuable insights into its capabilities and potential areas for improvement, particularly in the context of our C++ focused efforts.

### January 12, 2024
At our first CSI4900 Umple project meeting, we were introduced to Umple's key aspects. We learned how it integrates model-driven development with programming, allowing UML elements to be embedded directly in code. We also explored Umple's syntax, model-to-code generation, and UmpleOnline as its primary development environment, understanding its role in simplifying and enhancing software development. This session laid the foundational understanding of Umple for our project work.