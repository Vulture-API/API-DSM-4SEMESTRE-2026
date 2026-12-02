## Objetivo e rastreabilidade

Definir roteiros de validação derivados dos [critérios de aceitação](./criterios-aceitacao.md) das tarefas SCRUM-638 a SCRUM-646.

**Registro documental:** [SCRUM-638](https://vultureapi.atlassian.net/browse/SCRUM-638) — Aline Raquel Camargo de Oliveira.

Estes cenários orientam a conferência documental, as demonstrações DevOps e os testes do relatório. Não representam execuções realizadas nem resultados aprovados. Os responsáveis técnicos devem selecionar os exemplos reais e detalhar dados e comandos antes da execução, preservando suas responsabilidades no Jira.

## Orientações de execução

- Usar dados, ambiente e versão identificados; registrar data e responsável pela verificação.
- Comparar resultado esperado e obtido. Registrar falhas e encaminhamentos na tarefa.
- Evidências históricas devem identificar a sprint, data e versão a que pertencem.
- Para Aline, registrar a apresentação já realizada na Sprint 3 e a consolidação na Sprint 4.
- Demonstrações de falha podem usar registros anteriores ou ambiente controlado.
- Cada execução deve informar: cenário, critérios avaliados, resultado (aprovado, reprovado, bloqueado ou não executado), evidências e pendências.
- Cobertura documental de um critério não comprova seu atendimento.

## Cenários

### CEN-638-01 — Rastrear uma entrega real

**Tarefa:** [SCRUM-638](https://vultureapi.atlassian.net/browse/SCRUM-638)  
**Critérios:** CA-638-01, CA-638-02, CA-638-03.

- **Dado que** uma entrega real e a documentação do processo foram selecionadas.
- **Quando** a equipe percorre requisito, US, tarefa, branch, commit, PR e verificações.
- **Então** os links permitem identificar a origem da entrega, o resultado das verificações, a revisão e o merge.

**Evidências a registrar:** Links do requisito ao PR, revisão, merge e execução do CI quando disponível.

### CEN-638-02 — Consultar a apresentação anterior

**Tarefa:** [SCRUM-638](https://vultureapi.atlassian.net/browse/SCRUM-638)  
**Critérios:** CA-638-04, CA-638-05.

- **Dado que** os materiais da apresentação de Aline na Sprint 3 estão reunidos.
- **Quando** um integrante consulta os materiais na entrega da Sprint 4.
- **Então** os materiais estão acessíveis e identificam corretamente que a apresentação individual ocorreu na Sprint 3.

**Evidências a registrar:** Registro da apresentação anterior e links acessíveis à equipe.

### CEN-639-01 — Conferir a documentação coletiva

**Tarefa:** [SCRUM-639](https://vultureapi.atlassian.net/browse/SCRUM-639)  
**Critérios:** CA-639-01, CA-639-02, CA-639-03, CA-639-04, CA-639-05, CA-639-07.

- **Dado que** o backlog, os procedimentos e as evidências disponibilizadas estão reunidos.
- **Quando** Rubim confere a documentação com os responsáveis técnicos.
- **Então** as sete frentes e seus responsáveis estão identificados, os links estão acessíveis, as métricas têm situação explícita e as pendências possuem responsáveis.

**Evidências a registrar:** Página de referência, registro da conferência técnica e lista de pendências, ou registro de que nenhuma foi identificada.

### CEN-639-02 — Apresentar a documentação

**Tarefa:** [SCRUM-639](https://vultureapi.atlassian.net/browse/SCRUM-639)  
**Critérios:** CA-639-06.

- **Dado que** a documentação foi preparada.
- **Quando** Rubim apresenta onde consultar procedimentos e evidências.
- **Então** a apresentação tem registro de realização.

**Evidências a registrar:** Data, material e registro da apresentação.

### CEN-640-01 — Demonstrar uma execução bem-sucedida do CI

**Tarefa:** [SCRUM-640](https://vultureapi.atlassian.net/browse/SCRUM-640)  
**Critérios:** CA-640-01, CA-640-02, CA-640-03, CA-640-04, CA-640-08.

- **Dado que** os workflows e uma execução bem-sucedida estão selecionados.
- **Quando** Lucas apresenta os repositórios, gatilhos, branches e etapas.
- **Então** é possível identificar validações, build, resultados separados de testes unitários e de integração e o commit executado.

**Evidências a registrar:** Links de workflows, execução e commit; resultados dos jobs.

### CEN-640-02 — Demonstrar falha e checks obrigatórios

**Tarefa:** [SCRUM-640](https://vultureapi.atlassian.net/browse/SCRUM-640)  
**Critérios:** CA-640-05, CA-640-06, CA-640-07, CA-640-08, CA-640-09.

- **Dado que** existe uma execução com falha registrada ou um teste controlado em branch de trabalho.
- **Quando** Lucas compara a execução com uma execução bem-sucedida e demonstra os checks do PR.
- **Então** os critérios de falha e seu efeito sobre a possibilidade de merge ficam demonstrados, com registro da apresentação.

**Evidências a registrar:** Execuções de sucesso e falha, commits, checks do PR, configuração aplicável e registro da apresentação.

### CEN-641-01 — Demonstrar publicação e smoke test

**Tarefa:** [SCRUM-641](https://vultureapi.atlassian.net/browse/SCRUM-641)  
**Critérios:** CA-641-01, CA-641-02, CA-641-03, CA-641-04, CA-641-05, CA-641-06, CA-641-08.

- **Dado que** o ambiente, a versão e as verificações anteriores ao deploy estão identificados.
- **Quando** Enrico demonstra a publicação e valida frontend e comunicação com a API.
- **Então** os registros permitem identificar a versão publicada e o resultado do smoke test, com evidências acessíveis na tarefa.

**Evidências a registrar:** Ambiente, commit/tag, CI, execução de deploy e resultado esperado e obtido do smoke test.

### CEN-641-02 — Explicar recuperação e registrar apresentação

**Tarefa:** [SCRUM-641](https://vultureapi.atlassian.net/browse/SCRUM-641)  
**Critérios:** CA-641-07, CA-641-09.

- **Dado que** há um procedimento documentado de rollback.
- **Quando** Enrico explica os passos e como verificar a recuperação do ambiente.
- **Então** o procedimento pode ser compreendido e a apresentação fica registrada.

**Evidências a registrar:** Runbook e registro da apresentação. Este cenário não exige provocar falha nem executar rollback em produção.

### CEN-642-01 — Executar integração com resultado esperado de sucesso

**Tarefa:** [SCRUM-642](https://vultureapi.atlassian.net/browse/SCRUM-642)  
**Critérios:** CA-642-01, CA-642-02, CA-642-03, CA-642-05, CA-642-06, CA-642-08.

- **Dado que** um cenário identifica componentes reais, fronteiras, pré-requisitos, comandos, dados e resultado esperado.
- **Quando** Leonardo executa o cenário e apresenta sua execução no CI.
- **Então** o resultado obtido é comparado ao esperado e fica associado ao commit testado.

**Evidências a registrar:** Especificação do cenário técnico, comandos, saída dos testes, link do CI e commit.

### CEN-642-02 — Validar erro previsto na integração

**Tarefa:** [SCRUM-642](https://vultureapi.atlassian.net/browse/SCRUM-642)  
**Critérios:** CA-642-03, CA-642-04, CA-642-05, CA-642-07, CA-642-08, CA-642-09.

- **Dado que** um cenário de erro previsto e sua resposta esperada estão especificados.
- **Quando** Leonardo executa o cenário e apresenta os resultados de sucesso e erro previsto.
- **Então** o comportamento observado pode ser comparado ao esperado e eventuais defeitos são registrados com reprodução e vínculo à tarefa.

**Evidências a registrar:** Resultado dos dois cenários, commit, registro de apresentação e defeitos encontrados, se houver. Um teste de erro previsto passa quando a resposta esperada é verificada.

### CEN-643-01 — Demonstrar QA de um fluxo e tratamento de defeitos

**Tarefa:** [SCRUM-643](https://vultureapi.atlassian.net/browse/SCRUM-643)  
**Critérios:** CA-643-01, CA-643-02, CA-643-03, CA-643-07.

- **Dado que** um fluxo funcional possui critérios, ambiente, versão e resultado esperado identificados.
- **Quando** Sette valida o fluxo e explica o registro e a reverificação de defeitos.
- **Então** resultado esperado e obtido ficam registrados, e o procedimento de acompanhamento de defeitos é demonstrado.

**Evidências a registrar:** Relatório de QA, evidência do fluxo e exemplo de registro/reteste de defeito, quando disponível.

### CEN-643-02 — Distinguir disponibilidade da aplicação e telemetria

**Tarefa:** [SCRUM-643](https://vultureapi.atlassian.net/browse/SCRUM-643)  
**Critérios:** CA-643-04, CA-643-05, CA-643-06, CA-643-07, CA-643-08, CA-643-09.

- **Dado que** a aplicação e uma estação estão identificadas, com logs ou indicadores e regras de comunicação documentadas.
- **Quando** Sette demonstra comunicação normal, interrupção do envio e retomada, por registros existentes ou teste controlado.
- **Então** as evidências distinguem aplicação acessível de estação sem novas medições, mostram a retomada e informam a situação das métricas.

**Evidências a registrar:** Logs/indicadores com horários, última comunicação, ambiente e versão, limites efetivamente usados e registro da apresentação. Não presumir prazo de detecção ou SLA não validado.

### CEN-644-01 — Demonstrar testes unitários isolados

**Tarefa:** [SCRUM-644](https://vultureapi.atlassian.net/browse/SCRUM-644)  
**Critérios:** CA-644-01, CA-644-02, CA-644-03, CA-644-04, CA-644-05, CA-644-09.

- **Dado que** testes representativos identificam regras, entradas válidas e inválidas, casos limite e resultados esperados.
- **Quando** Vinícius executa os testes e explica mocks, stubs ou fakes quando aplicáveis.
- **Então** os testes mostram as verificações das regras e o isolamento das dependências, com resultados e commit identificados.

**Evidências a registrar:** Arquivos de teste, comandos, resultados e commit; explicação do isolamento.

### CEN-644-02 — Demonstrar cobertura e falha no CI

**Tarefa:** [SCRUM-644](https://vultureapi.atlassian.net/browse/SCRUM-644)  
**Critérios:** CA-644-06, CA-644-07, CA-644-08, CA-644-09, CA-644-10.

- **Dado que** há relatório de cobertura e uma execução com teste falhando, histórica ou controlada.
- **Quando** Vinícius apresenta a cobertura, os limites configurados e as execuções no CI.
- **Então** os limites efetivos e o comportamento do pipeline diante da falha ficam demonstrados e a apresentação é registrada.

**Evidências a registrar:** Relatório de cobertura, configuração dos limites, execuções e commits, registro da apresentação.

### CEN-645-01 — Verificar escopo e governança da release

**Tarefa:** [SCRUM-645](https://vultureapi.atlassian.net/browse/SCRUM-645)  
**Critérios:** CA-645-01, CA-645-09.

- **Dado que** a tarefa de release e a ata do rodízio estão disponíveis.
- **Quando** Enrico confere as alterações selecionadas e o acordo sobre a responsabilidade.
- **Então** os relatórios e resultados esperados estão registrados antes da implementação e a tarefa referencia o acordo da equipe.

**Evidências a registrar:** Histórico do detalhamento, tarefas do pacote e link da ata. A SCRUM-646 detalha o quarto relatório; registrar explicitamente sua inclusão no pacote quando confirmada.

### CEN-645-02 — Validar preparação da versão

**Tarefa:** [SCRUM-645](https://vultureapi.atlassian.net/browse/SCRUM-645)  
**Critérios:** CA-645-02, CA-645-03, CA-645-04, CA-645-08.

- **Dado que** as alterações acordadas foram implementadas em um PR.
- **Quando** a equipe confere testes, revisão por outro integrante e checks obrigatórios.
- **Então** há evidência de implementação testada, revisão e CI aprovado para a versão selecionada.

**Evidências a registrar:** PR, revisão, commit, testes e CI.

### CEN-645-03 — Publicar e validar a release

**Tarefa:** [SCRUM-645](https://vultureapi.atlassian.net/browse/SCRUM-645)  
**Critérios:** CA-645-05, CA-645-06, CA-645-07, CA-645-08.

- **Dado que** um commit aprovado e o pacote da release foram identificados.
- **Quando** Enrico gera a release, publica a versão e valida os relatórios alterados.
- **Então** versão, tag, commit e notas estão identificados e a validação no ambiente publicado possui evidências.

**Evidências a registrar:** Link exato da release/tag, notas, commit, deploy, ambiente e resultados da verificação dos relatórios.

### CEN-646-01 — Gerar e exibir o quarto relatório

**Tarefa:** [SCRUM-646](https://vultureapi.atlassian.net/browse/SCRUM-646)  
**Critérios:** CA-646-01, CA-646-03, CA-646-05.

- **Dado que** há dados conhecidos de estações no período e regras de cálculo documentadas.
- **Quando** um usuário autorizado seleciona Disponibilidade e Saúde das Estações em /relatorios e solicita a geração.
- **Então** o card, resumo e tabela exibem os indicadores esperados por estação e a geração ocorre no serviço do backend separado da rota.

**Evidências a registrar:** Massa de dados e valores esperados, resposta da API, tela e referência ao serviço/PR. Definir antes do teste como os estados e percentuais são calculados.

### CEN-646-02 — Aplicar filtros e escopo de acesso

**Tarefa:** [SCRUM-646](https://vultureapi.atlassian.net/browse/SCRUM-646)  
**Critérios:** CA-646-02.

- **Dado que** há dados em duas propriedades, mais de uma estação e registros dentro e fora do período; o usuário só tem acesso à propriedade permitida.
- **Quando** são consultados propriedade e período, com e sem estação, e é tentado acesso à propriedade não autorizada.
- **Então** o relatório contém apenas os dados permitidos que atendem aos filtros e não expõe dados da propriedade não autorizada.

**Evidências a registrar:** Parâmetros das consultas, massa de dados e resultados; conferir o tratamento de limites de data conforme a regra definida.

### CEN-646-03 — Exportar CSV e JSON

**Tarefa:** [SCRUM-646](https://vultureapi.atlassian.net/browse/SCRUM-646)  
**Critérios:** CA-646-04.

- **Dado que** um relatório foi gerado com filtros conhecidos.
- **Quando** o usuário exporta separadamente em CSV e JSON.
- **Então** os arquivos preservam os dados filtrados, cabeçalhos e formatação previstos.

**Evidências a registrar:** Arquivos exportados e comparação com o relatório e com as regras de formatação.

### CEN-646-04 — Tratar ausência de dados

**Tarefa:** [SCRUM-646](https://vultureapi.atlassian.net/browse/SCRUM-646)  
**Critérios:** CA-646-06.

- **Dado que** existem casos separados de período vazio, campos nulos e estação sem leituras.
- **Quando** o relatório é solicitado para cada caso.
- **Então** a geração e exibição tratam cada ausência sem erro, conforme a representação definida pela equipe.

**Evidências a registrar:** Resultados dos três casos e regra esperada para campos ausentes; não inventar medições para preencher lacunas.

### CEN-646-05 — Verificar testes unitários de geração e formatação

**Tarefa:** [SCRUM-646](https://vultureapi.atlassian.net/browse/SCRUM-646)  
**Critérios:** CA-646-07.

- **Dado que** os testes unitários do novo relatório estão identificados.
- **Quando** a suíte é executada no commit avaliado.
- **Então** os testes verificam as regras de geração e formatação e seus resultados ficam registrados.

**Evidências a registrar:** Arquivos dos testes, regras cobertas, comando, resultado e commit.

## Referências

- [Backlog da Sprint 4](./backlog-sprint-4.md)
- [Tasks da Sprint 4](./tasks-sprint-4.md)
- [Critérios de Aceitação da Sprint 4](./criterios-aceitacao.md)
- [Ata de alinhamento e acordo de rodízio](https://vultureapi.atlassian.net/wiki/spaces/V/pages/70713345)
