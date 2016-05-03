





Design Document Draft 
v0.1












Ver
Description
Author
v0.1
Document Created
Murat Çakmak







1. Requirements
This section documents requirements of to be designed IoT RTOS. 
1.1  Process Requirements
1.1.1 Process Management
V Model of Development
	V Model of Development approach includes power and simplicity of Waterfall approach for  
well defined and constant requirement projects, it also provides Test Driven Development (TDD) functionality for source quality. Loops in V Model of Development can be also used for fast reaction to issues like Agile developments. In addition to advantages of V Model of Development approach, tools of other approaches and environments should be adapted to process like Agile/Scrum Tools, Github Tools.



1.1.1.1 Process Management Tools
Project Scheduling Candidates
Smartsheet : No need to project scheduling for this project while there does not exist any dedicated resource (developer), and it is not suitable for Open-Source Development

Task Management & Issue Tracking Candidates
Waffle.io : GitHub integration. Popular
HuBoard : GitHub integration, Slack Integration
Zube.io : GitHub integration, Task Prioritization, Rows of Users

Communication Candidates
Slack

Discussion Platform
Find a platform to discuss designs. It should also support history. 

Documentation
Git Wiki.
Google Docs

Source Control
Git (Github)

1.1.2 Continuous Integration (CI)
1.1.2.1 Continuous Integration (CI) Flow

Validation/Verification process should start with process itself (t=0). V Model of Development will be followed for continuous integration and some helpful tools should be used to simplify Continuous Integration. 
To do that, following strategies should be designed. 
Customer Tests :  
When external requirements in this section are finalized: 
Need to design and implement Customer (Developer) Test Plan like test applications which uses RTOS as a client. 
They are the first tests in the CI structure. 

Integration Tests : 
When the all technical details of project are analyzed and overall architecture is designed : 
Need to design and implement integration tests to test cooperative behaviours of modules. 
These tests can be black box tests, but should test all corner cases of whole system for a specified code coverity percentage. 

Unit Tests : 
When the all module details are analyzed and designed: 
Need to design and implement unit tests for created module. 
Unit test must provide 100% code coverage and corner cases should be handled. 
For Hardware Abstraction or Driver Modules, developers have to implement unit tests for two environments : 
Unit test which runs on real HW : 
			Unit test tests the module on real HW and tests whether real world 
behaviours is as expected or not.
This type of test can be out of continous integration scope but it is a must for  
development cycle. 
Unit test which runs on PC. 
HW registers and registers should be simulated by mock files instead of direct HW access and output of module should be similar to real HW. 
In the continuous integration, PC Unit tests will be used instead of real HW Unit test in previous item. 

* Build system should support above testing mechanisms. 

Implementation/Development
When implementation is completed. Developer follows below steps.
Unit tests on HW
Run Unit Test for Real HW and if it is passed, continue to next steps otherwise fix 
the issues. 
Module Validation / Verification
Run check -  “make <project> check” - command which defined in build system. 
Check command runs
Module Unit tests for PC 
if code coverity is not 100%, build fails
Module Static Analysis for for module
Module Sanity Checks
Integration Tests
Customer Tests

If “make check” fails, developer has to fix issue. If PASS, it means module passed Local Validation and it is ready for a Pull Request. 

Create a Pull Request (PR)
Next step is to create a Pull Request (PR). Developer creates a Pull Request to 
merge new implementation. In that phase : 
Due to possible local environment differences which can mask issues, continuous integration are run again in the server and runs all tests like “make check” command in local environment  
Code Review : Build master and review team review code and note Action Requests (AR) onto code. Developer has to 
Fixes mandatory AR’s
Runs check command in his/her local until pass
Updates Pull Request by pushing the local repo including fixes. 

Merging code
		When module passes server validation and code reviews, it is ready to merge so 
build master can merge user module to mainline. 

1.1.2.2 Continuous Integration (CI) Environment and Tools
First of all, build system should support required mechanisms for Continuous Integration and validation/verification cases both local and server side such as Unit tests, Sanity checks, static analysis tools. 
For server side and final validation/verification, we need to use some helpful tools to manage CI easily. Candidate tools are Jenkins and Travis CI. Need to specify more suitable one according to below criterion : 
Price
Test Completion Time (Travis queues all request from GitHub so completion durations is too long)
RTOS Build System Integration 
GitHub Integration

1.2. General Design Principles

While Embedded System development includes a lot of system/environment parameters and each one makes Embedded system development more complex, in this RTOS development, design and development environment should be kept as simple as possible (KISS) to simplify design and development even for newbies. To do this, following principles should be followed during environment and development design : 

Programming/Scripting Languages
Do not use assembly
Implement Kernel using C and follow widely used industrial standards if do not conflict with modern approaches. 
Use C Programming objects instead of shell script as possible. (e.g. Config Header files to keep build/make variables)

Development Environments
Support for different Operating System for development
Linux
Windows
Cygwin/Mingw configuration support
IoS
IDE Support for fast development and debugging
Keil IDE
IAR
Eclipse
Visual Studio for Simulation
Emulation/Simulation for Development
Programmer should be able to develop on PC using Emulators even if they do not have HW
Programmer should prefer to use Emulator due to unlimited and accessible resources of PC for debugging and testing HW independent things. 


Software Design
Portability
OS should be portable and should be ported to different IC and platforms (e.g Linux, Windows OS)
100% HW Abstraction
No direct dependency to HW objects. 
No circular dependency. 
Make layered also kernel if need. 
Apply Dependency injection even if have worst memory foot print. 
System modules should be modular and switchable by configurations. 
Example, all schedulers have to implement a generic scheduler interface, and just selected scheduler implementation should be included into image. 
Configuration Manager to configure OS easily. 
Each configuration should be separated from code. 
Use a format to manage configures easily. 
Use GUI to manage configuration easily
Adapt to Keil Config Wizard to manage
Implement a GUI based application to manage

Documentation
Code should be self documented
Program object definitions should clear and should be understandable even if do not have any comment
Commenting format should be specified and followed for auto document generation with Doxygen
Function
Configurations

1.3 RTOS Core/Kernel Requirements
1.3.1 Scheduler
Kernel/Core defines a generic scheduler interface and all schedulers have to implement this interface. Core uses just this interface and do not know details about schedulers. 
Scheduler selection should be a compile time parameter and just selected scheduler should be included to compiling. 
Scheduler selection can be dynamic in run time but it needs more effort to design and needs a additional Decision Maker module. For the first phase, just compile time selection should be supported. 
Following scheduler types should (or can) be supported. Some of them, e.g. Control Theory Based Adaptive scheduler are new and innovative ideas and can make a difference between other RTOS’.  



Primitive
No task management. Includes just a super loop. Just HW interrupts preempts execution. Interrupts should just set a flag in interrupt service hander (ISR) and return back to main execution flow. Round robin should check flags and execute task if its flags is set. 
Can be named as Non-Preemptive Round Robin Scheduler. 

Soft Real Time
Cooperative Scheduler
Pre-emptive Classical Scheduler
Earlier Deadline First (EDF)
Control Theory Based  Adaptive Scheduler
I+PI 
Predictive

Hard Real Time
TBD

1.3.2 Memory Management
Program Memory Management
Classical Memory Management for Dynamic Memory (Heap)
RAM Management,
Extended Memory Management
Control Theory Based Memory Management
TBD

1.3.3 File System
	TBD

1.3.4 Peripheral Management
TBD

1.3.5 Low Power Management
TBD

1.3.6 Communication Stacks
Classical Communication Stacks
Low Power Communication Stacks
TDMA Specification Invention

TBD

1.3.7 Security Stacks
TBD

1.3.8 Virtualization
Emulations/Simulation
Simulation on Linux and Windows 
TBD

1.3.9 GUI
TBD

1.3.10 IoT Optimization
TBD

1.3.11 Secure OS
TBD


Draft Notes (Delete items when handled)
-------------------------------------------------------------------------------------------------------------------------


Platforms
Simulation on Linux and Windows
EVK : NXP LPC17xx/LPC178x, STM32Fx
Cores : Cortex M0/M3/M4

Feasiblity
Other RTOS’ (ARM mbed, RIOT, Miosix)
Open source stacks (network, security)
Estimated Memory Footprint/Benchmarks

Open source communities
Universities. 

Sponsors
Universities. 
Board/IC manufacturers.
