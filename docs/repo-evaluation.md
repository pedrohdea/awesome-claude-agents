# Avaliação do Repositório — Awesome Claude Agents

> Documento de exploração e avaliação técnica do repositório, produzido para entender sua arquitetura, validar a documentação existente contra o estado real do código e registrar inconsistências encontradas.

## 1. O que é o projeto

`awesome-claude-agents` é uma coleção de **sub-agentes** (arquivos Markdown com front-matter YAML) para o Claude Code. Cada agente é um "especialista" com prompt de sistema próprio, e o repositório propõe um padrão de **orquestração em três fases** (Pesquisa → Aprovação → Planejamento/Execução), coordenado pelo agente principal a partir das recomendações de um `tech-lead-orchestrator`.

Estrutura de diretórios real:

```
agents/
  orchestrators/   (3 agentes)  — coordenação e detecção de stack
  core/             (4 agentes) — revisão, performance, docs, arqueologia de código
  universal/        (4 agentes) — fallback agnóstico de framework
  specialized/     (22 agentes) — Django, Laravel, Rails, React, Vue, Python
docs/
  best-practices.md
  creating-agents.md
  dependencies.md
```

## 2. Como o padrão de orquestração funciona

1. O usuário pede algo complexo ("build a user management system").
2. O agente principal invoca `tech-lead-orchestrator` (`model: opus`, tools restritas a leitura: `Read, Grep, Glob, LS, Bash`).
3. O tech-lead **nunca implementa** — ele devolve um "Agent Routing Map" em formato fixo: análise da tarefa, lista de sub-tarefas mapeadas para agentes exatos (`@agent-nome-exato`), ordem de execução (máx. 2 em paralelo) e instruções para o agente principal.
4. O agente principal deve usar **exclusivamente** os agentes citados nesse mapa — é uma regra explícita tanto no `CLAUDE.md` quanto no próprio prompt do `tech-lead-orchestrator` ("FAILURE TO USE THIS FORMAT CAUSES ORCHESTRATION FAILURE").
5. Cada agente devolve resultados em formato estruturado para o próximo da cadeia (padrão "Handoff Information").

Esse desenho é inteligente porque contorna uma limitação real do Claude Code: sub-agentes não podem invocar outros sub-agentes diretamente, então toda orquestração passa pelo agente principal como "hub".

## 3. Pontos fortes

- **Separação de responsabilidades clara**: orchestrators / core / universal / specialized é uma hierarquia fácil de entender e estender.
- **Fallback bem pensado**: agentes universais (`backend-developer`, `frontend-developer`, etc.) cobrem stacks sem especialista dedicado, evitando becos sem saída na roteirização.
- **Guia de boas práticas consistente** (`docs/best-practices.md`): convenções de nome, granularidade de responsabilidade única, estratégia de concessão de tools — bem escrito e aplicável em geral.
- **Regras de segurança sensatas**: agentes como `code-reviewer` restringem `tools` a leitura (`LS, Read, Grep, Glob, Bash`), sem `Write`/`Edit`, alinhado com o princípio de "tighter scope = safer".

## 4. Inconsistências encontradas entre documentação e código real

Comparando `README.md` / `CLAUDE.md` / `docs/*` com o conteúdo real de `agents/`, encontrei divergências relevantes:

### 4.1 Contagem de agentes errada no README
O README afirma **"Total: 24 specialized agents"** e instrui o usuário a verificar `claude /agents` esperando ver 24. A contagem real é **33 agentes** (4 core + 3 orchestrators + 4 universal + 22 specialized). A diferença de 9 é exatamente o diretório `agents/specialized/python/`, que **não aparece em nenhum lugar do README** — não há seção "Python" na lista de "Framework Specialists".

### 4.2 Arquivos e diretórios citados no `CLAUDE.md` que não existem
O `CLAUDE.md` referencia:
- `docs/orchestration-patterns.md` — não existe (só existem `best-practices.md`, `creating-agents.md`, `dependencies.md`).
- `examples/` — não existe.
- `templates/agent-template.md` — não existe.

Isso indica que o `CLAUDE.md` ficou desatualizado em relação a uma limpeza/reestruturação do repositório (o histórico do git mostra remoção de duplicatas e merges recentes de PRs externos).

### 4.3 Inconsistência de idioma: 4 agentes em francês
Em `agents/specialized/python/`, quatro arquivos estão **inteiramente em francês** (`python-expert.md`, `django-expert.md`, `fastapi-expert.md`, `ml-data-expert.md`), enquanto todo o resto do repositório — incluindo os outros 5 agentes Python — está em inglês. Exemplo (`python-expert.md`):

```yaml
description: Expert développeur Python spécialisé dans le développement moderne Python 3.12+. DOIT ÊTRE UTILISÉ pour...
```

Isso quebra a consistência do "roteador" do Claude Code, que decide qual agente invocar a partir da `description` — um projeto majoritariamente em inglês com gatilhos em francês tende a ter pior taxa de acionamento automático para falantes de inglês.

### 4.4 `name` inválido em 5 agentes Python (risco funcional, não só de estilo)
`docs/best-practices.md` é explícito: `name` deve ser **"Lowercase & hyphens only"** e o nome do arquivo deve espelhar o campo `name`. Cinco agentes violam isso:

```yaml
# agents/specialized/python/devops-cicd-expert.md
name: Python DevOps/CI-CD Expert

# agents/specialized/python/security-expert.md
name: Python Security Expert

# também em testing-expert.md, performance-expert.md, web-scraping-expert.md
```

Nomes com espaços, barra (`/`) e maiúsculas não seguem o padrão `kebab-case` usado em todo o resto do repositório (`code-reviewer`, `django-backend-expert`, etc.) e não batem com o nome do arquivo. Isso é potencialmente mais grave que um problema estético: convenções de invocação (`@agent-<name>`) dependem do `name` ser um slug estável.

### 4.5 Front-matter não padronizado nesses mesmos 5 agentes
Além do `name` inválido, esses 5 arquivos usam campos extras que não existem em nenhum outro agente do repositório nem são documentados em `docs/creating-agents.md`:

```yaml
version: 1.0.0
author: Claude Code Specialist
tags: [python, devops, cicd, docker, kubernetes, automation, deployment, infrastructure]
expertise_level: expert
category: specialized/python
```

Nenhum outro agente do repositório usa `version`, `author`, `tags`, `expertise_level` ou `category`. Parecem ter sido gerados por um processo/template diferente do resto da coleção.

### 4.6 Duplicação de domínio: Python "Django" vs. Django especializado
`agents/specialized/python/django-expert.md` (francês, Django 5.0+, DRF, Celery, 1362 linhas) cobre essencialmente o mesmo domínio que `agents/specialized/django/django-backend-expert.md` (inglês, 874 linhas) e `django-api-developer.md` (803 linhas). Isso cria ambiguidade de roteamento: para um projeto Django, o `tech-lead-orchestrator` teria dois "times" concorrentes de agentes, um em cada idioma, sem critério de desempate documentado.

### 4.7 Variação extrema de tamanho, contrariando o próprio guia de boas práticas
`docs/best-practices.md` recomenda prompts curtos ("Keep it short but explicit... smaller prompts stay in-context and converge faster"). Na prática:

| Agente | Linhas |
|---|---|
| `vue-state-manager.md` | 33 |
| `tech-lead-orchestrator.md` | 103 |
| `django-backend-expert.md` | 874 |
| `rails-api-developer.md` | 942 |
| `security-expert.md` (python) | 1742 |

Os agentes `specialized/python/*` (974–1742 linhas cada) são 10–50x maiores que os `core/`, `orchestrators/` e `universal/` (33–103 linhas), sugerindo que foram contribuídos por um processo diferente e nunca revisados/condensados para o padrão do resto da coleção.

### 4.8 Padrão de exemplos XML documentado, mas não usado em nenhum agente
`CLAUDE.md` e `docs/creating-agents.md` apresentam o "XML-Style Pattern" (`<example>...<commentary>...</commentary></example>` dentro de `description`) como o mecanismo recomendado para acionamento inteligente. **Nenhum dos 33 agentes reais usa esse padrão** — todas as `description` são texto corrido com frases-gatilho como "MUST BE USED" / "use PROACTIVELY". A documentação descreve um padrão aspiracional que nunca foi de fato adotado na coleção.

### 4.9 Pequenos defeitos pontuais
- `agents/orchestrators/team-configurator.md`: `tools: LS, Read, WriteFile, Bash, LS, Glob, Grep` — `LS` duplicado, e `WriteFile` não é um nome de tool válido no Claude Code (deveria ser `Write`).

## 5. Recomendações (se o objetivo for corrigir depois)

1. Atualizar a contagem no `README.md` para 33 (ou remover a contagem fixa) e adicionar uma seção "Python (9 agentes)" à lista de especialistas.
2. Traduzir os 4 agentes Python em francês para inglês, para consistência de roteamento.
3. Corrigir o `name` dos 5 agentes com nomes inválidos para `kebab-case` batendo com o nome do arquivo (ex.: `python-devops-cicd-expert`).
4. Remover os campos de front-matter não padronizados (`version`, `author`, `tags`, `expertise_level`, `category`) dos 5 agentes, ou documentá-los formalmente em `docs/creating-agents.md` se forem para ficar.
5. Resolver a duplicação Django: decidir se `specialized/python/django-expert.md` deve ser removido/mesclado com `specialized/django/*`, ou reposicionado com um propósito claramente distinto.
6. Remover as referências a `docs/orchestration-patterns.md`, `examples/` e `templates/agent-template.md` do `CLAUDE.md`, ou recriar esses arquivos.
7. Corrigir `WriteFile` → `Write` e remover o `LS` duplicado em `team-configurator.md`.
8. Decidir se o padrão XML `<example>` será de fato adotado (e migrar os agentes) ou removido da documentação, já que hoje nenhum agente o segue.

## 6. Conclusão

A arquitetura conceitual do projeto (orchestrators → core → universal → specialized, com roteamento centralizado pelo `tech-lead-orchestrator`) é sólida e bem documentada em `docs/best-practices.md`. O ponto fraco não é o design, e sim a **deriva entre documentação e conteúdo real**: números desatualizados no README, arquivos e diretórios citados que não existem, e um lote de 9 agentes Python que parece ter entrado por uma contribuição externa (`AI-Advenced/main`, PR #38) sem passar pelo mesmo padrão de revisão do restante da coleção — resultando em idioma inconsistente, front-matter não padronizado, nomes inválidos e duplicação de escopo com os agentes Django já existentes.
