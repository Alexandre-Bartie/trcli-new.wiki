## Operational Plan: Legacy migration and evolution (EXECUTION)

Task 1) Legacy Test Automation (Ukraine Team)
* Define how many test scripts there are
* For each test script map the test cases and link them to the testRail as P0 (Sanity Test)
* For each test script map the test cases and export them to testRail
* Validate scripts to run in multiple environments (mira, polaris)
* Adapt legacy to CAFE (long term)

Task 2) Test Automation - Authz Escalation (using CAFE)
* Create a test script to simulate Standalone users scenarios
* Create a test script to simulate MSP users scenarios
* Create a test script to simulate Tenant users scenarios (built on top of MSP)
* Create mass of tests to run in multiple environments (mira, polaris)

Task 3) Test Automation - Flow Contract (using openapi documentation)
* Import TestRail test cases using v1 APIs documents (DONE)
* For each endpoint, create a test script based on message returns (200, 204, 400, 500)
* For each endpoint, create a test script based on mandatory variables and solutions;
* For each endpoint, create a test script based on variations of payload submissions;
* For each endpoint, create a test script based on variations of payload returns;
* For each endpoint, create a test script based on endpoint security;
* For each endpoint, create a mass of tests to run in various environments (mira, polaris)

Task 4) Test Automation - Business Flows (Business Documentation)
* Check the existence of a document that lists the business flows and the internal impact of each subsystem (Business Tracking);
* Identify business streams (epics and stories) that have achieved Authz behaviour
* Map each flow in TestRail and organize it into groups of subjects that have references.
* For each identified flow, establish positive scenarios that validate the expected behaviour.
* For each identified flow, establish negative scenarios that validate the expected behaviour.
* Eliminate testicle case import failures. (not started)
* Identification of test case ids to allow continuous synchronization. (not started) (edited)