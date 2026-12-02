## Objetivo

Consolidar os critérios de aceite das tarefas da Sprint 4 para orientar a validação das entregas de DevOps e da evolução dos relatórios.

**Rastreabilidade documental:** [SCRUM-638](https://vultureapi.atlassian.net/browse/SCRUM-638) — Aline Raquel Camargo de Oliveira.

**Fonte:** descrições das tarefas no Jira consultadas em 02/12/2026. Este documento preserva os critérios registrados, sem declarar seu atendimento. A responsabilidade pela execução de cada tarefa permanece com seu respectivo responsável.

## Como registrar a validação

Cada critério possui um identificador documental no formato `CA-638-01`: número da tarefa e sequência do critério. Esses identificadores apoiam a referência nos cenários e nas evidências; não são novas chaves do Jira.

Para cada critério avaliado, registrar na tarefa ou na documentação de evidências:

- Identificador do critério.
- Resultado: atendido, não atendido ou não avaliado.
- Link da evidência e data da verificação.
- Responsável pela verificação.
- Ambiente e versão ou commit, quando aplicável.
- Pendência e encaminhamento, quando houver.

A existência de um critério nesta lista não comprova sua execução. A conclusão depende das evidências e da DoD aplicável.

## SCRUM-638 — \[DEVOPS\]\[PROCESSO\] Consolidar evidências de processo e rastreabilidade para a Sprint 4

**Tarefa:** [SCRUM-638](https://vultureapi.atlassian.net/browse/SCRUM-638)  
**Item pai:** [SCRUM-556](https://vultureapi.atlassian.net/browse/SCRUM-556)  
**Responsável:** Aline Raquel Camargo de Oliveira

| ID | Critério de aceite |
| --- | --- |
| CA-638-01 | A documentação do processo está vinculada à tarefa. |
| CA-638-02 | Existe um exemplo real com links que permitem acompanhar a rastreabilidade do requisito até o PR e suas verificações. |
| CA-638-03 | As evidências permitem identificar a revisão e o merge realizados. |
| CA-638-04 | O registro informa que a apresentação individual ocorreu na Sprint 3. |
| CA-638-05 | Os materiais estão acessíveis à equipe para a entrega da Sprint 4. |

## SCRUM-639 — \[DEVOPS\]\[DOC\] Consolidar e apresentar a documentação do processo DevOps

**Tarefa:** [SCRUM-639](https://vultureapi.atlassian.net/browse/SCRUM-639)  
**Item pai:** [SCRUM-556](https://vultureapi.atlassian.net/browse/SCRUM-556)  
**Responsável:** Ana Júlia Rubim Barreiros da Costa

| ID | Critério de aceite |
| --- | --- |
| CA-639-01 | O backlog da Sprint 4 contempla a participação dos sete integrantes. |
| CA-639-02 | A documentação identifica os responsáveis por cada frente de DevOps. |
| CA-639-03 | A página de referência reúne links para as tarefas e evidências disponibilizadas pela equipe. |
| CA-639-04 | Os procedimentos documentados foram conferidos com os responsáveis técnicos. |
| CA-639-05 | Métricas propostas ou pendentes de validação estão identificadas com sua situação. |
| CA-639-06 | A apresentação da documentação foi realizada e registrada. |
| CA-639-07 | Eventuais pendências estão registradas com responsável definido. |

## SCRUM-640 — \[DEVOPS\]\[CI\] Demonstrar pipeline, verificações automáticas e registros de execução

**Tarefa:** [SCRUM-640](https://vultureapi.atlassian.net/browse/SCRUM-640)  
**Item pai:** [SCRUM-556](https://vultureapi.atlassian.net/browse/SCRUM-556)  
**Responsável:** Lucas Marins

| ID | Critério de aceite |
| --- | --- |
| CA-640-01 | Os workflows e seus respectivos repositórios estão identificados. |
| CA-640-02 | Os gatilhos e as branches abrangidas foram demonstrados. |
| CA-640-03 | As etapas de validação, testes e build foram apresentadas conforme a configuração de cada serviço. |
| CA-640-04 | Os resultados dos testes unitários e de integração podem ser identificados separadamente. |
| CA-640-05 | As verificações automáticas de qualidade e seus critérios de falha foram explicados. |
| CA-640-06 | Existe evidência de execução bem-sucedida e de execução com falha. |
| CA-640-07 | O comportamento dos checks obrigatórios no PR foi demonstrado. |
| CA-640-08 | As evidências possuem links para as execuções e os commits correspondentes. |
| CA-640-09 | A apresentação foi realizada e registrada. |

## SCRUM-641 — \[DEVOPS\]\[DEPLOY\] Demonstrar publicação, ambientes e validação pós-deploy

**Tarefa:** [SCRUM-641](https://vultureapi.atlassian.net/browse/SCRUM-641)  
**Item pai:** [SCRUM-556](https://vultureapi.atlassian.net/browse/SCRUM-556)  
**Responsável:** Enrico Germano

| ID | Critério de aceite |
| --- | --- |
| CA-641-01 | Os ambientes e a forma de execução da aplicação estão documentados. |
| CA-641-02 | A versão publicada está identificada por commit ou tag. |
| CA-641-03 | As verificações anteriores ao deploy foram apresentadas. |
| CA-641-04 | O fluxo de publicação foi demonstrado com evidências de execução. |
| CA-641-05 | O acesso ao frontend e a comunicação com a API foram verificados no ambiente publicado. |
| CA-641-06 | O resultado do smoke test está registrado. |
| CA-641-07 | O procedimento de rollback está documentado e explicado, incluindo como verificar a recuperação. |
| CA-641-08 | As evidências estão vinculadas à tarefa e acessíveis à equipe. |
| CA-641-09 | A apresentação foi realizada e registrada. |

## SCRUM-642 — \[DEVOPS\]\[INTEGRAÇÃO\] Demonstrar testes de integração e registrar seus resultados

**Tarefa:** [SCRUM-642](https://vultureapi.atlassian.net/browse/SCRUM-642)  
**Item pai:** [SCRUM-556](https://vultureapi.atlassian.net/browse/SCRUM-556)  
**Responsável:** Leonardo

| ID | Critério de aceite |
| --- | --- |
| CA-642-01 | Os cenários selecionados e os componentes envolvidos estão identificados. |
| CA-642-02 | Os pré-requisitos, comandos e dados de teste estão documentados. |
| CA-642-03 | Os testes de integração foram executados e seus resultados estão registrados. |
| CA-642-04 | Foram apresentados um cenário de sucesso e um cenário de erro previsto. |
| CA-642-05 | O resultado esperado e as verificações de cada cenário foram explicados. |
| CA-642-06 | A execução dos testes de integração no CI foi demonstrada com link para o resultado. |
| CA-642-07 | Eventuais falhas encontradas estão registradas e vinculadas à tarefa. |
| CA-642-08 | As evidências identificam a versão ou o commit testado. |
| CA-642-09 | A apresentação foi realizada e registrada. |

## SCRUM-643 — \[DEVOPS\]\[QA\] Demonstrar garantia de qualidade e monitoramento da aplicação

**Tarefa:** [SCRUM-643](https://vultureapi.atlassian.net/browse/SCRUM-643)  
**Item pai:** [SCRUM-556](https://vultureapi.atlassian.net/browse/SCRUM-556)  
**Responsável:** Rafael Sette de Araújo

| ID | Critério de aceite |
| --- | --- |
| CA-643-01 | O processo de QA e os critérios usados na validação foram apresentados. |
| CA-643-02 | Um fluxo funcional possui resultado esperado, resultado obtido e evidências registrados. |
| CA-643-03 | O procedimento de registro e verificação de defeitos foi explicado. |
| CA-643-04 | Os recursos de monitoramento disponíveis e sua finalidade foram demonstrados. |
| CA-643-05 | As evidências permitem distinguir aplicação disponível de estação sem enviar novas medições. |
| CA-643-06 | Foram apresentados os estados de comunicação normal, interrupção e retomada. |
| CA-643-07 | Os resultados identificam o ambiente e a versão avaliados. |
| CA-643-08 | Métricas propostas ou pendentes de validação estão identificadas com sua situação. |
| CA-643-09 | A apresentação foi realizada e suas evidências estão acessíveis à equipe. |

## SCRUM-644 — \[DEVOPS\]\[UNITÁRIOS\] Demonstrar testes unitários, cobertura e execução no CI

**Tarefa:** [SCRUM-644](https://vultureapi.atlassian.net/browse/SCRUM-644)  
**Item pai:** [SCRUM-556](https://vultureapi.atlassian.net/browse/SCRUM-556)  
**Responsável:** Vinícius da Silva Leite

| ID | Critério de aceite |
| --- | --- |
| CA-644-01 | Os testes selecionados e as regras verificadas estão identificados. |
| CA-644-02 | As entradas, os resultados esperados e as verificações foram explicados. |
| CA-644-03 | O isolamento das dependências foi demonstrado quando aplicável. |
| CA-644-04 | Foram apresentados cenários válidos, entradas inválidas e casos limite. |
| CA-644-05 | Os comandos e os resultados da execução estão registrados. |
| CA-644-06 | O relatório de cobertura foi apresentado com os limites efetivamente configurados. |
| CA-644-07 | A execução dos testes unitários no CI foi demonstrada. |
| CA-644-08 | Existe evidência do comportamento do pipeline diante de um teste com falha, obtida de execução anterior ou teste controlado. |
| CA-644-09 | As evidências identificam o repositório e o commit avaliados. |
| CA-644-10 | A apresentação foi realizada e registrada. |

## SCRUM-645 — \[DEVOPS\]\[RELEASE\] Ajustar relatórios e gerar uma nova release da aplicação

**Tarefa:** [SCRUM-645](https://vultureapi.atlassian.net/browse/SCRUM-645)  
**Item pai:** [SCRUM-556](https://vultureapi.atlassian.net/browse/SCRUM-556)  
**Responsável:** Enrico Germano

| ID | Critério de aceite |
| --- | --- |
| CA-645-01 | Os relatórios afetados e as alterações esperadas estão registrados antes da implementação. |
| CA-645-02 | Os ajustes acordados foram implementados e testados. |
| CA-645-03 | O PR recebeu revisão de outro integrante. |
| CA-645-04 | As verificações obrigatórias do CI foram aprovadas. |
| CA-645-05 | A release possui versão, tag e commit identificados. |
| CA-645-06 | As notas da release descrevem os ajustes realizados. |
| CA-645-07 | Os relatórios alterados foram verificados no ambiente publicado. |
| CA-645-08 | Os links do PR, CI, release e evidências estão registrados. |
| CA-645-09 | A tarefa referencia o acordo da equipe sobre a responsabilidade pela release. |

## SCRUM-646 — \[BACK\]\[FRONT\] Implementar quarto tipo de relatório meteorológico (Disponibilidade e Saúde das Estações)

**Tarefa:** [SCRUM-646](https://vultureapi.atlassian.net/browse/SCRUM-646)  
**Item pai:** [SCRUM-554](https://vultureapi.atlassian.net/browse/SCRUM-554)  
**Responsável:** Enrico Germano

| ID | Critério de aceite |
| --- | --- |
| CA-646-01 | O quarto tipo de relatório (**Disponibilidade e Saúde das Estações**) é gerado corretamente pelo serviço de relatórios no backend, com lógica separada da camada de rota. |
| CA-646-02 | Os filtros por Propriedade, Estação (opcional) e período (Data inicial e Data final) são aplicados corretamente e respeitam o controle de acesso/escopo. |
| CA-646-03 | O relatório consolida indicadores operacionais por estação (status, total de leituras, falhas/ocorrências e última comunicação). |
| CA-646-04 | A exportação em **CSV** e **JSON** funciona preservando filtros, cabeçalhos e formatação dos dados. |
| CA-646-05 | O card, resumo e tabela do novo relatório estão disponíveis e funcionais na tela `/relatorios`. |
| CA-646-06 | Cenários com dados vazios, nulos ou estações sem leituras no período são tratados sem erro. |
| CA-646-07 | Testes unitários cobrem a geração e formatação do novo relatório. |

## Referências

- [Backlog da Sprint 4](./backlog-sprint-4.md)
- [Tasks da Sprint 4](./tasks-sprint-4.md)
- [Ata de alinhamento e rodízio das releases](https://vultureapi.atlassian.net/wiki/spaces/V/pages/70713345)
- [Processo DevOps orientado ao Serviço SaaS](https://vultureapi.atlassian.net/wiki/spaces/V/pages/53018626)
- [Relatório de QA — Sprint 4](https://vultureapi.atlassian.net/wiki/spaces/V/pages/71335937)

O registro da apresentação individual de Aline corresponde à Sprint 3; sua tarefa na Sprint 4 trata da consolidação das evidências. Para os demais integrantes, verificar o registro da apresentação conforme os critérios de suas tarefas.
