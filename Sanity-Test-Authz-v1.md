# Big Plan: Sanity Test Authz v1
  Mapear testes do Authz v1 com prioridade P0 (novos e legados) e automatizá-los para que sejam executados dentro das suites de testes de sanidade.

* Necessário definir e validar a estratégia
* Necessário definir as etapas de entregas
* Necessário definir o responsável HPE
* Necessário definir as grandes tarefas no JIRA

Informações adicionais:
Rahul Rajagopal sugeriu que automação da Ucrania fosse incorporado ao Sanity Test.
Rahul Rajagopal agendou uma reunião para próximo dia 8, para entender a siatuação atual dos testes.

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
