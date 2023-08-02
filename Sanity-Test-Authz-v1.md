# Big Picture
> **Mapping P0 priority Authz v1 tests (new and legacy) and automate them to run against sanity test suites, following CAFE patterns and Test Rail integrations.**

What needs to be done:

* Discuss, define, improve and validate the strategy;
* Define big stages and delivery dates;
* Define who is responsible at HPE for these tasks;
* Plan the big tasks in JIRA;

> Additional Information:
> * Rahul Rajagopal suggested that Ukraine's automation be incorporated into the Sanity Test;
> * Rahul Rajagopal scheduled a meeting for the next 8th, to understand the current situation of the tests;

Plano Tático:
 - Migração e evolução do legado de automação para testRail e CAFE;  (EXECUÇÃO - Consultoria Clássica - Bodyshop)
 - Construção do Framework de Testes AuthZ que exija pouco ou nenhum código; (INOVAÇÃO - Instituto Atlântico - Cláusula Contratual)

  Ação #1: Migração e evolução do legado (EXECUÇÃO)

   **** Task #1: Automação de Testes Legada (Ukraine Team) - one task
   **** Task #2: Automação de Testes - Authz Escalation (using CAFE) - one task
   **** Task #3: Automação de Testes - Contract Flows (using openapi documentation) - on waves
   **** Task #4) Automação de Testes - Business Flows (Business documentation) - on waves

  Ação #2) Construção do Framework de Testes Authz (INOVAÇÃO)

   **** Task #1) Sincronização dos Endpoints ao TestRail baseados no openAPI file
   **** Task #2) Sincronização dos Endpoints no CAFE baseados no openAPI file
   **** Task #3) Gerador de Casos de Testes baseados no openAPI file
   **** Task #4) Gerador de Scripts de Testes Funcionais para FT (Functional Testing)
   **** Task #5) Gerador de Scripts de Testes Unitários para DEVs (Unit Testing)
