# PROCESSO DE RELEASE E GOVERNANÇA DE DEPLOY

**Projeto:** Sistema de Estações Meteorológicas IoT (Vulture)  
**Responsável pelo Release (Release Owner):** `@EnricoGermano`  
**Documento relacionado:** [`padronizacao_deploy_automatico.md`](./padronizacao_deploy_automatico.md) | [`deploy_automatico_aws.md`](./deploy_automatico_aws.md)

---

## 1. Papel e Responsabilidades do Release Owner

O **Responsável pelo Release** atua como ponto focal de governança entre o fechamento das entregas na branch `dev` e a publicação em produção (`main`).

| Atribuição | O que faz na prática |
| :--- | :--- |
| **Decisão de Go / No-Go** | Avalia se o pacote da release está pronto para subir (CI verde, testes passando, dependências alinhadas). |
| **Aprovação do Gate de Produção** | Aprova a execução do deploy no GitHub Environment `production` em [`.github/workflows/deploy-aws.yml`](../../.github/workflows/deploy-aws.yml). |
| **Revisão de Arquivos Críticos** | Revisa alterações em pipelines, Dockerfiles, `docker-compose.yml` e scripts de deploy (via [`.github/CODEOWNERS`](../../.github/CODEOWNERS)). |
| **Versionamento e Release Notes** | Cria a tag SemVer (`vX.Y.Z`) e publica a release oficial na aba **Releases** do GitHub. |
| **Comunicação da Janela de Deploy** | Informa o time antes do início e após a conclusão do deploy em produção. |
| **Validação Pós-Deploy e Rollback** | Confirma o resultado do smoke test (`/health` e frontend) e decide pelo rollback caso haja falha ou degradação. |

> **Escopo:** O Release Owner não precisa revisar todo código de regra de negócio/feature no dia a dia; a qualidade funcional das PRs na `dev` continua sendo responsabilidade dos autores e revisores do time.

---

## 2. Fluxo Oficial de Release (`dev` -> `main` -> Produção)

1. **Integração contínua na `dev`:** Todas as tasks (`SCRUM-XX`) entram via Pull Request na branch `dev`, seguindo o [template de PR](../../.github/pull_request_template.md).
2. **Congelamento / Preparação da Release:** Quando o conjunto de entregas da sprint ou hotfix estiver validado na `dev`, abre-se um PR de `dev` para `main`.
3. **Validação do Checklist Go / No-Go (Seção 3):** `@EnricoGermano` verifica os pré-requisitos antes de aprovar o merge para `main`.
4. **Merge na `main` e Gate de Produção:** O push na `main` dispara o workflow [`deploy-aws.yml`](../../.github/workflows/deploy-aws.yml). Os jobs de deploy ficam aguardando aprovação manual no Environment `production` pelo `@EnricoGermano`.
5. **Smoke Test Pós-Deploy:** Após o deploy na EC2 via SSM/SSH, o job `smoke-test-external` valida automaticamente `/health` da API e o portal web.
6. **Tag e Publicação no GitHub Releases:** Confirmado o funcionamento em produção, cria-se a tag `vX.Y.Z` na `main` e publica-se a Release no GitHub (categorizada automaticamente via [`.github/release.yml`](../../.github/release.yml)).

---

## 3. Checklist Go / No-Go (Antes de Aprovar o Deploy)

- [ ] Todos os checks de CI (lint, tipos, build e testes) estão verdes no PR para `main`.
- [ ] Não há secrets ou credenciais hardcoded no diff.
- [ ] Novas variáveis de ambiente / GitHub Secrets / parâmetros na EC2 já foram cadastrados antes do deploy.
- [ ] Alterações de banco de dados / migrations são compatíveis com a aplicação e foram validadas.
- [ ] Impactos entre serviços (Backend, Frontend, Infra, Parâmetros) foram alinhados com os responsáveis.
- [ ] O commit/tag anterior está identificado caso seja necessário rollback imediato.

---

## 4. Padrão de Versionamento (SemVer)

As releases seguem o padrão **`vMAJOR.MINOR.PATCH`** (ex.: `v1.2.0`):

- **MAJOR (`v2.0.0`):** mudanças incompatíveis de arquitetura, API ou entrega de marco grande do projeto.
- **MINOR (`v1.2.0`):** novas funcionalidades entregues ao final de uma sprint ou pacote incremental compatível.
- **PATCH (`v1.2.1`):** correções pontuais (*hotfix*) ou ajustes operacionais sem quebra de compatibilidade.

---

## 5. Runbook Rápido de Rollback

Se o smoke test falhar ou houver degradação crítica logo após o deploy em produção:

1. **Identificar a última versão estável:** consultar a última tag verde em **GitHub Releases** ou o commit anterior na `main`.
2. **Reverter na `main` (recomendado para manter histórico):**
   - Criar um PR de `git revert <commit-da-release>` na `main` (ou restaurar a tag estável) e aprovar o novo disparo do [`deploy-aws.yml`](../../.github/workflows/deploy-aws.yml).
3. **Contingência direta na EC2 (se o pipeline estiver indisponível):**
   - Conectar na instância via AWS SSM Session Manager, posicionar o repositório de deploy no commit/tag anterior estável e reexecutar `sudo /opt/vulture/scripts/deploy-ec2.sh`.
4. **Validar recuperação:** confirmar retorno HTTP `200` no endpoint `/health` e abertura normal do portal web.
5. **Comunicar o time:** registrar o ocorrido na issue/PR e no canal da equipe antes de tentar nova publicação.

---

## 6. Configurações Recomendadas no GitHub (Passo Único)

Para que o processo seja imposto tecnicamente pelo repositório:

1. **Settings → Environments → `production`:**
   - Ativar **Required reviewers** e adicionar `@EnricoGermano`.
2. **Settings → Branches → Branch protection rule (`main`):**
   - Exigir Pull Request antes do merge (bloquear push direto).
   - Exigir aprovação de **Code Owners** (lê automaticamente o arquivo `.github/CODEOWNERS`).
   - Exigir que os checks de status (CI) passem antes do merge.
