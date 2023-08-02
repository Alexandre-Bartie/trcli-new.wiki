Operational Plan: Construction of the AuthZ Test Framework (INNOVATION)

> Goal:
>      Gather, adapt and build tools to expand the coverage of functional and unit tests, without requiring an increase in the work team.

> Premise:
>      Does not require extension of the team of developers and testers;
>      It does not require a greater workload, on the contrary, it seeks to reduce or eliminate it;
>      Solution to be applicable in v1 and v2, and integrated to CAFE, Python and Golang;

> Earnings:
>      Bring standardization in the planning, modeling and execution of unit tests;
>      Ensure coverage of unit tests in all scenarios;
>      Make sure the docs (openAPI file) are always up to date;

Task 1) Synchronization of Endpoints to TestRail based on openAPI file
**     #1 Import TestRail test cases using v1 APIs documents (DONE)**
     **#2 Import TestRail test cases using v2 APIs documents (in progress)**
     **#3 Import organization by API groups to TestRail (in progress)**
     **#4 Report API document crashes (in progress)**
     **#5 Eliminate testicle case import failures. (not started)**
     **#6 Identification of test case ids to allow continuous synchronization. (not started)**
     **#7 Dynamic synchronization between documents and testRail, points out discrepancies when they exist. (not started)**

Task 2) Synchronization of Endpoints in CAFE based on the openAPI file
       #1 For each existing endpoint, create a corresponding role within CAFE;
       #2 For each existing endpoint, provide the parameters declared in the openAPI file;
       #3 For each existing endpoint, preview the sending of the payload declared in the openAPI file;
       #4 Build a generic solution that eliminates the need for an explanatory statement for each endpoint;
       #5 Validation of the generic solution through the gradual replacement of calls by the new approach;

Task 3) Test Case Generator based on openAPI file
       #1 listed in message bounces (200, 204, 400, 500)
       #2 related in endpoints path (validate existence of parameters)
       #3 Included in mandatory variables and solutions;
       #4 Related in Payload Submission Variations;
       #5 Compiled into payload return variations;
       #6 Related to endpoint security;

Task 4) Functional Test Script Generator for the test environment
       #1 For each endpoint, create a skeleton test script in Python;
       #2 For each endpoint, create interface payloads in JSON to be used in tests;
       #3 For each endpoint, create a generic script to respond to certain test situations;
       #4 Create routines that allow tests of internal APIs (AuthZ Internal);
       #5 Create subroutines and standardization for endpoint simulation and data return;

Task 5) Unit Test Script Generator for the development environment
- Development Code Generator (Python/Golang)
     #1 Create skeleton code for encoding endpoints
     #2 Create Skeleton Code for Unit Testing.