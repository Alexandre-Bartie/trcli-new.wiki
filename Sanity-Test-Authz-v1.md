# Big Picture
> **Mapping P0 priority Authz v1 tests (new and legacy) and automate them to run against sanity test suites, following CAFE patterns and Test Rail integrations.**

What needs to be done:

* Discuss, define, improve and validate the strategy;
* Define big stages and delivery dates;
* Define who is responsible at HPE for these tasks;
* Plan the big tasks in JIRA;

> Additional Information:
> * Rahul Rajagopal suggested that Ukraine's automation be incorporated into the Sanity Test;
> * Rahul Rajagopal scheduled a meeting for the next 8th, to understand the current situation of the AuthZ v1 tests;

# Big Plan

### Legacy migration and evolution

> EXECUTION - Classic Consulting - Bodyshop - Applied only v1

* Task #1: Legacy Test Automation (Ukraine Team) - on waves
* Task #2: Test Automation - Authz Escalation (using CAFE) - one task 
* Task #3: Test Automation - Contract Flows (using openapi documentation) - on waves (858: only status variations)
* Task #4) Test Automation - Business Flows (business documentation) - on waves

### Construction of the Authz Test Framework

>  INNOVATION - Atlântico Institute - Contractual Clause - Applied v1/v2

* Task #1) Synchronization of Endpoints to TestRail based on openAPI file;
* Task #2) Synchronization of Endpoints in CAFE based on openAPI file; 
* Task #3) Test Case Generator based on openAPI file (messages, contracts); 
* Task #4) Generator of Functional Testing scripts for QA projects; 
* Task #5) Generator of Unit Testing scripts for DEV projects;