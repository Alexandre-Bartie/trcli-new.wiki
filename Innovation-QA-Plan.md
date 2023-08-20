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
* Import TestRail test cases using v1 APIs documents (DONE)
* Import TestRail test cases using v2 APIs documents (DONE)
* Import organization by API groups to TestRail (DONE)
* Report problems during identify APIs - error folder (DONE)
* Report warnings during import APIs - warning folder (DONE)
* Report structure during import APIs - data folder (DONE)
* Identification of test case ids to allow continuous synchronization.
* Dynamic synchronization between documents and TestRail, points out discrepancies when they exist.

Task 2) Synchronization of Endpoints in CAFE based on the openAPI file
* For each existing endpoint, create a corresponding role within CAFE;
* For each existing endpoint, provide the parameters declared in the openAPI file;
* For each existing endpoint, preview the sending of the payload declared in the openAPI file;
* Build a generic solution that eliminates the need for an explanatory statement for each endpoint;
* Validation of the generic solution through the gradual replacement of calls by the new approach;

Task 3) Test Case Generator based on openAPI file
* Listed in message bounces (200, 204, 400, 500)
* Related in endpoints path (validate existence of parameters)
* Included in mandatory variables and solutions;
* Related in Payload Submission Variations;
* Compiled into payload return variations;
* Related to endpoint security;

Task 4) Functional Test Script Generator for the test environment
* For each endpoint, create a template test script in Python;
* For each endpoint, create interface payloads in JSON to be used in tests;
* For each endpoint, create a template script to respond test situations;
* Create routines that allow tests of internal APIs (AuthZ Internal);
* Create standardization for endpoint simulation and data return;

Task 5) Unit Test Script Generator for the development environment
> Development Code Generator (Python/Golang)
* Write endpoints code based on templates.
* Write unit testing based on templates. 