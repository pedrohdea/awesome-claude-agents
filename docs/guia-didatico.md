# Guia Didático — Times de Agentes no Claude Code

> Vinte conceitos, em ordem de dependência, para entender como este repositório
> transforma um assistente único em um time coordenado. Cada seção assume a anterior.

**Como ler.** As seções 1–7 constroem o modelo mental: o que é um agente, onde
ele vive, como é escolhido e como a coordenação acontece. As seções 8–13 mostram
o time em operação — fluxo de trabalho, permissões, papéis. As seções 14–20 são
práticas: os agentes de análise e qualidade em detalhe, os padrões de fluxo
prontos, os modos de falha reais desta coleção e como escrever o seu próprio.

**Sobre as fontes.** O guia cruza o conteúdo deste repositório com a
documentação oficial do Claude Code e com a engenharia publicada pela Anthropic
sobre sistemas multi-agente. Onde os dois divergem — e divergem em pontos
importantes — o guia aponta a divergência em vez de escondê-la. As fontes estão
listadas no fim.

---

## 1. O problema: quando um generalista não basta

Um assistente genérico precisa carregar, ao mesmo tempo, tudo o que talvez seja
relevante: convenções de Django, padrões de React, regras de segurança, estilo de
documentação. Isso tem dois custos. O primeiro é de **contexto** — quanto mais
instruções competem pela atenção do modelo, menos peso cada uma tem. O segundo é
de **qualidade** — um prompt que tenta cobrir seis frameworks não chega à
profundidade de um que cobre um só.

Mas a documentação da Anthropic abre com um aviso que vale mais que o argumento
acima: **comece com um agente só.** Nas palavras deles, "um agente único bem
projetado, com as ferramentas certas, realiza muito mais do que a maioria dos
desenvolvedores espera". Sistemas multi-agente introduzem um overhead que
frequentemente excede o benefício. Este guia é sobre times de agentes — mas a
primeira lição honesta é que nem toda tarefa precisa de um.

Três cenários justificam o time, segundo a Anthropic:

1. **Proteção de contexto** — quando uma subtarefa gera muita informação
   (na ordem de 1000+ tokens) que é irrelevante para o resto do trabalho. O
   sub-agente absorve o volume e devolve só o resumo.
2. **Paralelização** — tarefas independentes que podem explorar um espaço de
   busca maior ao mesmo tempo.
3. **Especialização** — quando um agente acumula 20+ ferramentas e a seleção
   delas começa a degradar, ou quando as ferramentas cobrem domínios sem
   relação entre si.

O ganho de contexto é o mais concreto e o mais fácil de sentir. Cada sub-agente
roda em uma **janela de contexto isolada**: ele não vê seu histórico de conversa,
não vê os arquivos que o agente principal já leu, e devolve apenas o resultado.
O trabalho sujo — vasculhar logs, ler trinta arquivos, rodar a suíte de testes —
acontece fora da sua conversa principal, que permanece enxuta.

---

## 2. A anatomia de um agente: Markdown com front-matter

Um agente não é código. É um **arquivo Markdown** com um bloco YAML no topo. O
bloco descreve *quando* usar o agente; o corpo do arquivo *é* o prompt de sistema
dele.

```yaml
---
name: code-reviewer
description: Expert code review specialist. Proactively reviews code for
  quality, security, and maintainability. Use immediately after writing
  or modifying code.
tools: Read, Grep, Glob, Bash
model: inherit
---

You are a senior code reviewer ensuring high standards of quality and security.

When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Begin review immediately
```

Apenas **dois campos são obrigatórios**: `name` e `description`. O `name` usa
minúsculas e hifens e **não pode conter `:`** — esse caractere é reservado para
identificadores com escopo de plugin (`meu-plugin:reviewer`). A `description`
é o que o Claude lê para decidir a delegação.

O que surpreende quem só conhece este repositório é o tamanho real do vocabulário
opcional. A coleção usa três campos além do nome; a plataforma oferece muito mais:

| Campo | Para quê |
|---|---|
| `tools` | Allowlist de ferramentas. Omitido, herda todas. |
| `disallowedTools` | **Denylist** — removida do pool herdado, aplicada *antes* de `tools`. |
| `model` | `sonnet`, `opus`, `haiku`, `fable`, ID completo, ou `inherit` (padrão). |
| `permissionMode` | `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, `plan`. |
| `maxTurns` | Teto de turnos agênticos antes de parar. |
| `skills` | Skills pré-carregadas no contexto inicial (conteúdo completo injetado). |
| `mcpServers` | Servidores MCP disponíveis só para este agente. |
| `hooks` | Hooks de ciclo de vida com escopo neste agente. |
| `memory` | Memória persistente: `user`, `project` ou `local`. |
| `effort` | `low` a `max` — quanto esforço de raciocínio gastar. |
| `isolation` | `worktree` roda o agente em um git worktree temporário. |
| `background` | Mantém o agente em segundo plano. |
| `color`, `initialPrompt` | Exibição e primeiro turno automático. |

A lição prática: se você está montando agentes hoje, `disallowedTools`, `model` e
`effort` resolvem problemas que este repositório resolve por convenção — e
resolvem melhor, porque a plataforma os aplica de fato. Tudo abaixo do
front-matter é reparseado a cada invocação, o que continua sendo um bom motivo
para manter o corpo curto.

---

## 3. Onde os agentes vivem: cinco níveis de precedência

A documentação deste repositório fala em dois lugares — projeto e usuário — e uma
regra de desempate. A realidade da plataforma tem **cinco níveis**, e conhecer a
ordem inteira evita surpresas em ambientes corporativos:

| Prioridade | Origem | Escopo |
|---|---|---|
| 1 (maior) | Managed settings | Toda a organização |
| 2 | Flag `--agents` na CLI | Só a sessão atual |
| 3 | `.claude/agents/` | Projeto, versionado |
| 4 | `~/.claude/agents/` | Todos os seus projetos |
| 5 (menor) | Diretório `agents/` de um plugin | Onde o plugin está ativo |

Quando dois agentes compartilham o mesmo `name`, vence o de maior prioridade. Um
agente distribuído por *managed settings* sobrepõe qualquer coisa que você
escreva localmente — é assim que uma organização impõe um revisor de segurança
padrão que ninguém pode desligar por acidente.

Há uma sutileza a mais nos agentes de projeto: a busca **sobe a partir do
diretório de trabalho**. Todo `.claude/agents/` entre o diretório atual e a raiz
do repositório é varrido, e quando dois níveis aninhados definem o mesmo `name`,
vence o mais próximo do diretório de trabalho. Em um monorepo, isso permite que
`packages/api/.claude/agents/` sobreponha o agente genérico da raiz apenas para
quem trabalha ali dentro. Os diretórios também podem ser organizados
recursivamente — `agents/review/`, `agents/research/` — o que é exatamente o que
esta coleção faz com `core/`, `universal/` e `specialized/`.

Na prática, este repositório é instalado no nível 4, como agentes de usuário —
por cópia ou por symlink para `~/.claude/agents/`. O symlink puxa atualizações
com um `git pull`, ao custo de trazer mudanças que você não revisou.

---

## 4. A hierarquia de camadas — e uma crítica a ela

Os 33 agentes desta coleção estão organizados em quatro camadas:

- **`orchestrators/` (3)** — não implementam. Analisam, detectam stack, decidem.
- **`core/` (4)** — transversais: revisão, performance, docs, código legado.
- **`universal/` (4)** — agnósticos de framework. A rede de segurança.
- **`specialized/` (22)** — Django, Laravel, Rails, React, Vue, Python.

A camada universal é o melhor detalhe do desenho. Sem ela, um projeto em Go ou
Elixir não teria a quem recorrer e o roteamento morreria. A regra de seleção é
explícita: `django-backend-expert` antes de `backend-developer`, nunca o
contrário.

Mas vale confrontar essa estrutura com o que a Anthropic recomenda, porque há
tensão real. A orientação oficial é **evitar divisões centradas no problema** —
papéis como planejador, implementador, testador, revisor. Times que fizeram isso
observaram sub-agentes "gastando mais tokens em coordenação do que em trabalho
efetivo". A recomendação é decompor **por requisito de contexto**: agrupar o que
pode ser genuinamente isolado, como caminhos de pesquisa independentes ou
componentes com interfaces limpas.

Onde esta coleção acerta, ela acerta por contexto: `django-orm-expert` existe
porque otimização de query carrega um contexto próprio — schema, índices, planos
de execução — que não interessa a quem monta um componente React. Onde ela se
aproxima do anti-padrão é na camada de orquestração, que existe para coordenar em
vez de para isolar contexto. Não é um erro fatal, mas explica por que o próprio
README avisa que o padrão é caro.

---

## 5. O roteador: como o Claude escolhe um agente

Existem **dois leitores diferentes** para um arquivo de agente, e escrever para o
leitor errado quebra o sistema.

A `description` é lida pelo **roteador**. A documentação oficial é direta: "o
Claude Code lê a descrição de cada sub-agente para decidir quando usá-lo". A
delegação automática se apoia em três coisas: a descrição da tarefa no seu
pedido, o campo `description` de cada agente, e o contexto atual. Para encorajar
delegação proativa, a recomendação é incluir frases como **"use proactively"** —
exatamente o que os agentes desta coleção fazem com `MUST BE USED to…` e
`Use PROACTIVELY before…`.

O corpo do arquivo é lido pelo **próprio sub-agente**, depois de escolhido. Ali
vão missão, workflow numerado, formato de saída e heurísticas.

Quando você não quer depender do roteador, há duas formas de forçar:

```
Use the code-reviewer subagent to suggest improvements   ← linguagem natural
@agent-code-reviewer                                     ← garante o agente
@"code-reviewer (agent)"                                 ← forma completa
claude --agent code-reviewer                             ← padrão da sessão
```

Misturar os dois leitores é o erro clássico: instruções de comportamento
enfiadas na `description` não ajudam o roteador e nunca orientam bem o agente. E
como o roteamento se apoia no texto da descrição, agentes escritos em um idioma
diferente do resto da coleção são acionados com menos precisão — algo que
acontece nos nove agentes Python deste repositório, quatro deles em francês.

---

## 6. O tech-lead-orchestrator e o mapa de roteamento

O `tech-lead-orchestrator` **não escreve código** — sequer tem permissão, já que
suas ferramentas são apenas de leitura: `Read, Grep, Glob, LS, Bash`. Ele produz
um **mapa de roteamento** em formato rígido.

```
Task 1: Analisar codebase existente  → AGENT: code-archaeologist
Task 2: Modelar dados                → AGENT: django-backend-expert
Task 3: Criar endpoints              → AGENT: django-api-developer

Execution Order
- Sequential: Task 1 → Task 2 → Task 3
- Parallel:   Tasks 5, 6  (máximo 2 por vez)
```

Aqui a documentação externa ilumina duas coisas.

**O "máximo 2" é convenção, não limite.** A plataforma permite **20 sub-agentes
concorrentes** por padrão, ajustável via `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`.
O teto de 2 é uma escolha conservadora deste repositório — defensável, porque
coordenação concorrente custa caro, mas é bom saber que não é a máquina que
impõe.

**A Anthropic publica regras de escala explícitas**, embutidas nos prompts do
próprio sistema de pesquisa deles:

| Tipo de consulta | Agentes | Chamadas de ferramenta |
|---|---|---|
| Fato simples | 1 | 3–10 |
| Comparação direta | 2–4 | 10–15 cada |
| Pesquisa complexa | 10+ | responsabilidades bem divididas |

E há um requisito de qualidade para o mapa que este repositório só cumpre em
parte. Segundo a Anthropic, o agente líder deve dar a cada sub-agente **quatro
coisas**: um objetivo, um formato de saída, orientação sobre ferramentas e
fontes, e **fronteiras claras de tarefa**. Sem isso, os modos de falha observados
foram concretos: sub-agentes duplicando trabalho, buscando indefinidamente por
informação inexistente, e se distraindo mutuamente com atualizações excessivas.

---

## 7. Delegação em profundidade: o que mudou

Esta seção corrige a premissa central do repositório.

O `CLAUDE.md` desta coleção afirma que "sub-agentes no Claude Code não podem
invocar diretamente outros sub-agentes", e toda a arquitetura de hub e raios é
justificada por isso. **A documentação atual diz outra coisa.** Um sub-agente
pode gerar sub-agentes, por padrão **até três camadas abaixo** da conversa
principal:

```
CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH   padrão: 3
                                       1 = desliga o aninhamento
```

No limite de profundidade a ferramenta `Agent` é retirada, e é aí que a
delegação de fato para. Ou seja: a restrição existe, mas é um **teto
configurável**, não uma impossibilidade.

Isso não invalida o padrão hub-and-spoke — a Anthropic recomenda exatamente o
orquestrador-trabalhador como bom ponto de partida, e centralizar a coordenação
continua sendo mais legível e mais barato do que árvores profundas de delegação.
Mas muda a lição: o desenho deste repositório é uma **escolha de arquitetura**,
não uma obrigação da plataforma. E ilustra algo mais amplo — documentação que
afirma limites de plataforma envelhece rápido, e vale reverificar antes de
construir em cima.

Há, porém, uma restrição real e que não é configurável: um conjunto de
ferramentas **nunca** chega a sub-agentes, mesmo se você as listar em `tools`.
Entre elas, `AskUserQuestion`, `EnterPlanMode`, `EndConversation`,
`ScheduleWakeup` e `Workflow`. Guarde `AskUserQuestion` — a próxima seção depende
dela.

---

## 8. As três fases e o portão humano

O repositório propõe um ciclo em três fases, com um ponto de parada deliberado:

1. **Pesquisa** — o tech-lead devolve achados estruturados, incluindo
   ambiguidades e suposições que precisam de confirmação.
2. **Aprovação** — o agente principal apresenta e **espera**.
3. **Planejamento e execução** — as tarefas viram lista rastreável e os
   especialistas são invocados na ordem definida.

O portão de aprovação parece uma escolha de processo, mas é também uma
**necessidade técnica**, e aqui a documentação oficial fecha o argumento:
`AskUserQuestion` está na lista de ferramentas retiradas de todo sub-agente. Um
especialista **literalmente não consegue perguntar nada ao humano**. Ele pode
registrar a dúvida no texto que devolve, e só. Se a pergunta não for feita pelo
agente principal, ela não é feita.

Isso explica por que `project-analyst` termina o relatório com uma seção
`Uncertainties` e `code-archaeologist` com `Open Questions`: são o único canal
que um sub-agente tem para escalar uma dúvida. O formato estruturado não é
burocracia — é o substituto de uma ferramenta que não existe ali dentro.

O valor prático do portão é econômico. Um plano errado descoberto na fase 2 custa
uma mensagem; descoberto na fase 3, custa a reescrita de tudo que sete
especialistas produziram — em um padrão que, como veremos na seção 10, já consome
tokens em múltiplos de um dígito sobre o baseline.

Para quem quer o portão com apoio da plataforma em vez de por convenção, existe
`permissionMode: plan` no front-matter: o agente propõe e bloqueia até aprovação.

---

## 9. Ferramentas: dois filtros e o menor privilégio

O campo `tools` é o mecanismo de permissão, mas o modelo real é mais rico do que
"liste ou omita". Sub-agentes herdam as ferramentas embutidas e as de MCP da
conversa principal, **estreitadas por dois filtros**.

O **primeiro filtro** vale para todo sub-agente e remove as ferramentas citadas
na seção 7 — `AskUserQuestion`, `EnterPlanMode` e companhia — mesmo que você as
liste explicitamente. O **segundo filtro** vale só para agentes em segundo plano
(`background: true`) e reduz o conjunto a um núcleo de leitura, edição, busca e
web. Agentes em primeiro plano e forks pulam o segundo filtro.

Além disso, `disallowedTools` oferece o caminho inverso — negar em vez de
permitir — e é aplicado **antes** de `tools`:

```yaml
tools: Read, Grep, Glob, Bash          # allowlist
disallowedTools: Write, Edit           # denylist, aplicada primeiro
tools: mcp__github, mcp__slack__*      # padrões MCP também funcionam
```

A recomendação oficial é curta e alinhada com o que esta coleção pratica:
**conceda apenas as permissões necessárias, por segurança e por foco**. Os dois
motivos importam. Segurança é óbvio; foco é o argumento menos citado e mais
mensurável — a seleção de ferramentas degrada quando um agente passa de ~20
delas. Restringir não é só proteger o repositório, é melhorar a decisão do
modelo.

Compare dois agentes reais da coleção e a intenção fica documentada pela própria
lista:

```yaml
# code-reviewer — revisa, não altera
tools: LS, Read, Grep, Glob, Bash

# backend-developer — implementa
tools: LS, Read, Grep, Glob, Bash, Write, Edit, MultiEdit, WebSearch, WebFetch
```

A ausência de `Write` e `Edit` no revisor não é esquecimento: é a garantia de que
um agente de revisão não "conserta" silenciosamente o que deveria apenas apontar.

---

## 10. Contratos de saída e o custo real, em números

Como o handoff atravessa o agente principal, a saída de cada agente é um
**contrato**: o que foi feito, os artefatos, e o que o próximo precisa receber.

```markdown
## Task Completed: API Design
- Endpoints: GET/POST/PUT/DELETE /api/users
- Autenticação: Bearer token obrigatório
- Próximo especialista precisa de: esta especificação para implementar
```

O README desta coleção alerta para 10–50k tokens em uma feature complexa. Os
números publicados pela Anthropic dão a escala real e são mais úteis para decidir:

- Sistemas multi-agente consomem **cerca de 15× mais tokens** que uma interação
  de chat comum.
- Comparados a um **agente único** na mesma tarefa, o multiplicador é de
  **3–10×**, vindo de duplicação de contexto, mensagens de coordenação e
  sumarização de resultados.
- O uso de tokens sozinho **explica 80% da variação de desempenho** nos
  benchmarks de pesquisa deles; o restante vem da frequência de chamadas de
  ferramenta e da escolha de modelo.
- Na avaliação interna, a configuração multi-agente superou o agente único em
  **90,2%** nas tarefas de pesquisa.

A conclusão que a própria Anthropic extrai é a régua para decidir: sistemas
multi-agente exigem "tarefas cujo valor seja alto o bastante para pagar pelo
desempenho adicional". Se a tarefa é pequena, o time é overhead puro.

Duas alavancas reduzem a conta sem abandonar o padrão. A primeira é `model:
haiku` nos agentes de trabalho volumoso e barato — a documentação lista
explicitamente "controlar custos roteando tarefas para modelos mais rápidos e
baratos" como um dos benefícios de sub-agentes. A segunda é `effort: low` para
sub-agentes de tarefa simples. Nenhum dos 33 agentes desta coleção usa qualquer
uma das duas; apenas o `tech-lead-orchestrator` declara `model`, e declara
`opus`.

---

## 11. Detecção de stack e o agente Explore embutido

Antes de rotear, alguém precisa descobrir com o que está lidando. É o trabalho do
`project-analyst`, e o que o torna interessante é que ele **gradua a própria
certeza** em vez de afirmar.

O fluxo tem quatro etapas: varredura rasa (listar `package.json`,
`composer.json`, amostrar fontes), análise profunda (parsear dependências e
locks, ler configs, mapear diretórios), reconhecimento de padrões com nota de
confiança **alta, média ou baixa**, e o relatório de títulos fixos.

```markdown
## Technology Stack Analysis
## Architecture Patterns
## Specialist Recommendations
## Key Findings
## Uncertainties        ← o único canal de dúvida (ver seção 8)
```

Sinais fortes recebem confiança alta (`laravel/framework` no composer.json →
Laravel); sinais indiretos recebem média (`go.mod` + import de `gin` → Gin). Os
títulos são fixos porque o agente principal precisa parseá-los.

O contexto externo aqui é útil: o Claude Code **já traz um sub-agente embutido**
para essa função, o `Explore`. Ele é somente-leitura, aceita níveis de
profundidade (*quick*, *medium*, *very thorough*) e — o detalhe caro — **pula o
carregamento do CLAUDE.md e do git status** para ficar mais rápido e mais barato.
Um agente customizado como o `project-analyst` compete com ele; vale usá-lo
quando você quer um formato de saída específico e parseável, que é justamente o
caso aqui, e deixar o `Explore` para busca exploratória sem contrato de formato.

---

## 12. O CLAUDE.md como memória — e como ele chega aos agentes

O `team-configurator` varre o projeto, escolhe especialistas e grava o resultado
em **CLAUDE.md**. O workflow tem uma sutileza que vale copiar em qualquer
ferramenta que escreve em arquivo alheio: ele **delimita o próprio território**.
Só a seção `## AI Team Configuration` é criada ou substituída; toda a prosa do
usuário é preservada. A seção recebe timestamp, a stack em bullets e uma tabela
`Task | Agent | Notes`.

Duas regras de seleção: preferir o agente específico do framework, e incluir
`code-reviewer` e `performance-optimizer` **sempre**, qualquer que seja a stack.
O time nunca é montado sem quem revisa e sem quem mede.

O que a documentação oficial acrescenta é o mecanismo que faz isso valer a pena.
O contexto inicial de um sub-agente **inclui a hierarquia inteira de arquivos
CLAUDE.md** carregada pela conversa principal — junto com o prompt do próprio
agente, a mensagem de delegação, um snapshot do git status e as skills
pré-carregadas. Ou seja: o que o `team-configurator` escreve no CLAUDE.md não
fica só na conversa principal, **propaga para dentro de cada especialista**. É
memória compartilhada de verdade, e é por isso que convenções do projeto
escritas ali têm efeito real sobre o comportamento dos agentes.

Vale notar o que o sub-agente **não** vê: seu histórico de conversa, as skills
que você já invocou, os arquivos que o Claude já leu. Nada disso atravessa. Só o
CLAUDE.md, a tarefa, e o que estiver no front-matter.

Para memória por agente, existe ainda o campo `memory` (`user`, `project` ou
`local`) — um recurso que esta coleção não usa e que resolveria parte do que ela
tenta resolver por contrato de texto.

---

## 13. O padrão trio: por que os especialistas se repetem

Olhando as pastas de framework, um desenho se repete. Não é acaso: é o
reconhecimento de que todo backend tem **três eixos de trabalho distintos**.

- **Backend expert** — modelos, views, serviços; a lógica de domínio.
- **API developer** — a camada HTTP: endpoints, serialização, autenticação.
- **ORM expert** — persistência: consultas, índices, performance de banco.

Django e Rails implementam o trio completo. Laravel só tem dois — backend e
Eloquent —, então tarefas de API em Laravel caem no `api-architect` universal. No
frontend o eixo é outro: componente, meta-framework e estado.

Esse recorte é, na terminologia da Anthropic, **centrado em contexto** — e é por
isso que funciona. Cada eixo carrega material de trabalho próprio: quem otimiza
uma query precisa de schema, índices e planos de execução; quem desenha endpoints
precisa de contratos e status codes; quem escreve serviços precisa das regras de
negócio. São contextos que quase não se sobrepõem, o que os torna candidatos
naturais a isolamento.

Contraste com o recorte que a Anthropic desaconselha — planejador, implementador,
testador, revisor. Esses papéis compartilham praticamente todo o contexto e
diferem só na atitude, e é exatamente aí que o custo de coordenação passa a
superar o trabalho. Reconhecer a diferença entre os dois recortes é o que permite
decidir se um novo agente merece existir: **ele tem contexto próprio, ou só uma
postura diferente sobre o mesmo contexto?**

---

## 14. Entrando em território desconhecido

Quando o código é legado, herdado ou grande demais para segurar na cabeça, o
`code-archaeologist` entra primeiro. É **somente-leitura** por construção —
explora e relata, nunca altera.

O que entrega não é um resumo: é um laudo de onze seções, e a estrutura ensina o
que importa saber sobre um sistema desconhecido.

```markdown
1. Executive Summary   → Health Score 0-10 + Top 3 Risks
2. Architecture Overview
3. Data & Control Flow
4. Dependency Graph    → libs desatualizadas ou vulneráveis
5. Quality Metrics     → cobertura, complexidade, duplicação
6. Security Assessment
7. Performance Assessment
8. Technical Debt & Code Smells
9. Recommended Actions → P0/P1/P2 + agente responsável
10. Open Questions
11. Appendix
```

A seção 9 é a mais bem pensada: prioriza e nomeia **qual sub-agente é dono de
cada ação**, ou seja, o laudo já sai em formato de plano de roteamento.

Este é o caso de uso que a documentação oficial descreve como o mais claro para
sub-agentes: a tarefa "inundaria sua conversa principal com resultados de busca,
logs ou conteúdo de arquivos que você não vai consultar de novo". O agente faz
esse trabalho no contexto dele e devolve só a síntese. O padrão tem nome —
**isolar operações de alto volume** — e a mesma lógica se aplica a rodar suítes
de teste, buscar documentação e processar logs.

O critério inverso também está documentado, e vale saber quando **não** delegar:
tarefas que exigem idas e vindas frequentes, fases que compartilham muito
contexto entre si, mudanças pequenas e pontuais, e situações em que latência
importa. Nesses casos o sub-agente atrapalha mais do que ajuda.

---

## 15. Severidade e o padrão de verificação

Uma lista de trinta observações sem hierarquia é inútil: ninguém sabe por onde
começar. O `code-reviewer` classifica **todo achado por severidade** — 🔴
Critical, 🟡 Major, 🟢 Minor —, e o exemplo oficial de sub-agente na documentação
da Anthropic usa a mesma ideia com outros nomes: *Critical issues (must fix)*,
*Warnings (should fix)*, *Suggestions (consider improving)*. A convergência não é
coincidência: sem eixo de prioridade, uma revisão não é acionável.

O fluxo tem uma etapa que muita gente pula: antes da leitura linha a linha, uma
**passada automática** que faz o barato primeiro — grep por `TODO`, `FIXME`,
prints de debug e segredos hard-coded, e execução de linters e testes via Bash.
Só depois vem a inspeção manual.

Dois detalhes do formato valem imitar: o relatório sempre referencia **arquivo e
linha** (`src/auth.js:42`), o que torna cada item navegável, e sempre inclui
**Positive Highlights**, porque uma revisão que só aponta defeito é lida na
defensiva.

Vale conhecer também um padrão relacionado que esta coleção não implementa. A
Anthropic descreve o **sub-agente verificador**: um agente dedicado que testa o
trabalho do agente principal usando apenas o artefato, os critérios de sucesso e
as ferramentas necessárias — sem receber o contexto completo. Justamente por não
ver como o trabalho foi feito, ele avalia o resultado sem contaminação. O modo de
falha documentado é conhecido de qualquer time: **o verificador declara sucesso
depois de um teste mínimo**. A mitigação também é conhecida — instruções
explícitas dizendo o que "validação completa" significa naquele caso, em vez de
deixar o critério implícito.

---

## 16. Medir, corrigir, medir de novo

O `performance-optimizer` codifica a disciplina que separa otimização de
superstição: **número antes e número depois**.

O ciclo tem quatro passos. Baseline — latências P50/P95, throughput, CPU, memória
e custo de nuvem. Perfilar — profilers, slow logs de banco, priorização por
impacto no usuário e por custo. Corrigir apenas os maiores gargalos, com a
ressalva explícita de manter o código legível e evitar micro-otimização
prematura. Verificar — rodar de novo e comparar, mirando pelo menos **2× de ganho
no caminho mais lento**.

O relatório abre com uma tabela antes/depois/delta. Isso muda a natureza da
conversa: em vez de "ficou mais rápido", a saída é "P95 caiu de 840 ms para
190 ms".

Repare que o agente é somente-leitura nas ferramentas declaradas, o que empurra a
implementação das correções para os especialistas do framework e mantém *quem
mede* separado de *quem mexe*. É o mesmo princípio do sub-agente verificador da
seção anterior, aplicado a performance.

Uma advertência que a documentação da Anthropic acrescenta e que contraria a
intuição: **paralelização melhora completude, não velocidade**. Sistemas
multi-agente frequentemente demoram *mais* no total, porque a computação agregada
cresce. Se a sua métrica de sucesso é latência de ponta a ponta, adicionar
agentes é a alavanca errada.

---

## 17. Os padrões de fluxo, próprios e oficiais

O `tech-lead-orchestrator` carrega quatro sequências prontas. São atalhos de
raciocínio: você reconhece o formato da tarefa e parte de um esqueleto conhecido.

```
Full-Stack:   analisar → backend → API → frontend → integrar → revisar
API-Only:     desenhar → implementar → autenticar → documentar
Performance:  analisar → otimizar queries → adicionar cache → medir
Legacy:       explorar → documentar → planejar → refatorar
```

Repare no que cada um coloca no fim. Full-Stack termina em revisão; Performance
termina em medição; API-Only termina em documentação, reconhecendo que uma API
sem contrato publicado não está entregue. E Legacy **começa** por exploração,
chegando ao refactor só depois de documentar — porque refatorar o que não se
entende é trocar a fiação no escuro.

A documentação oficial descreve três padrões em um nível mais abstrato, e eles
compõem bem com os quatro acima:

1. **Isolar operações de alto volume** — delegar testes, busca de documentação ou
   processamento de logs para manter a saída verbosa fora da conversa principal.
2. **Pesquisa em paralelo** — disparar vários sub-agentes independentes para
   áreas diferentes ao mesmo tempo.
3. **Encadear sub-agentes** — delegação sequencial em que a saída de cada etapa
   alimenta a próxima.

Os quatro fluxos do repositório são, na prática, instâncias do padrão 3 com
pitadas do 1. O padrão 2 é o menos explorado aqui — consequência direta do teto
autoimposto de dois agentes em paralelo.

---

## 18. Documentação fresca, MCP e skills

Modelos têm data de corte; frameworks, não. Um agente que escreve Django a partir
apenas da memória do treino vai sugerir um padrão que a versão atual aposentou.

A resposta do repositório é instruir os especialistas a **buscar documentação
antes de implementar**, em uma cadeia com fallback:

```
1. Context7 MCP   → servidor de docs, mais rápido e estruturado
2. WebFetch       → site oficial (fallback automático)
```

O Context7 é opcional — `claude mcp add context7 -- npx -y @upstash/context7-mcp`.
Sem ele nada quebra: os agentes caem no `WebFetch`. O princípio generalizável é
que **uma dependência opcional só é aceitável se a degradação for graciosa e
declarada**: o agente sabe o plano A, o plano B, e a documentação diz o que se
perde — velocidade e estrutura, não capacidade.

Dois recursos da plataforma resolveriam isso de forma mais limpa hoje, e nenhum é
usado por esta coleção. O primeiro é o campo `mcpServers` no front-matter, que
declara servidores MCP **por agente** em vez de globalmente — o especialista
Django carregaria seu servidor de docs sem impor a mesma dependência a todos os
outros. O segundo é o campo `skills`, que **pré-carrega o conteúdo completo** de
uma skill no contexto inicial do agente: convenções de API, padrões de tratamento
de erro, um guia de estilo interno entram prontos, sem depender de o agente
lembrar de buscá-los.

A diferença entre instruir ("busque a documentação") e injetar (`skills:`) é a
diferença entre torcer para o agente seguir o procedimento e garantir que a
informação já esteja lá.

---

## 19. Quando o grafo de delegação quebra

A "delegação" entre agentes desta coleção é texto recomendando um nome. Isso tem
uma consequência dura: **nada valida esse nome**. Se o alvo não existir, a
recomendação não leva a lugar nenhum — e falha em silêncio, sem erro.

O repositório oferece três exemplos reais:

```
code-archaeologist  → delega a  security-guardian    ← não existe
code-archaeologist  → delega a  testing-specialist   ← não existe
code-reviewer       → delega a  refactoring-expert   ← não existe
```

Mais grave é uma colisão de identidade. O arquivo `vue-state-manager.md` declara
`name: vue-component-architect` — o mesmo nome do arquivo vizinho, com a descrição
copiada junto. Como o `name` é o identificador real, o gerenciador de estado do
Vue fica **inalcançável**: não há como invocá-lo, e o README anuncia três agentes
Vue onde só dois respondem. Na mesma linha, `tailwind-css-expert.md` declara
`name: tailwind-frontend-expert`, quebrando a regra de que o arquivo espelha o
campo `name`.

A documentação oficial é explícita sobre o risco e usa a palavra certa: mantenha
os valores de `name` únicos dentro de cada escopo para evitar **comportamento de
carregamento imprevisível**. Não é um erro que o sistema reporta — é ambiguidade
que se resolve silenciosamente, e possivelmente de formas diferentes em máquinas
diferentes. Some-se a isso a regra de que `name` não pode conter `:`, e o quadro
fica completo: em um sistema onde referências são strings livres, **o nome é a
API**.

A checagem é barata e vale automatizar: extraia todo `^name:` da coleção, extraia
todo alvo de delegação citado nos corpos, e cruze as duas listas. Foi assim que
os quatro defeitos acima apareceram.

---

## 20. Criando e testando o seu próprio agente

Escrever um agente é fácil; escrever um que **é acionado na hora certa** exige
teste. Três níveis, cobrindo falhas diferentes:

1. **Invocação direta** — `@agent-code-reviewer` em um caso conhecido. Valida o
   prompt, não o roteamento.
2. **Contexto** — faça um pedido natural, sem citar o agente, e veja se o
   roteador o escolhe sozinho. É aqui que uma `description` fraca aparece.
3. **Regressão** — guarde saídas de referência e confira se o agente continua
   respeitando o formato declarado depois de cada edição.

As quatro boas práticas oficiais são curtas e cobrem o essencial: **agentes
focados** (cada um excelente em uma tarefa), **descrições detalhadas** (é como o
Claude decide delegar), **acesso limitado a ferramentas** (segurança e foco), e
**versionamento** (agentes de projeto entram no controle de versão e são
revisados como código).

O checklist de estilo desta coleção completa: um domínio por agente, fronteiras
claras, dois ou três exemplos incluindo **quando não usar** o agente, formato de
saída explícito, informação de handoff, voz ativa, verbos no imperativo, nomes em
kebab-case, títulos internos no máximo em `###`.

E o conselho que economiza mais tempo é o de saber quando **não** criar um agente.
A régua da Anthropic — comece simples, adicione complexidade só quando a evidência
justificar — combinada com o custo de 3–10× em tokens, sugere um teste honesto
antes de escrever qualquer arquivo novo: *este agente isola um contexto que hoje
polui a conversa principal, ou só me dá a sensação de organização?* Se for a
segunda, o arquivo não deveria existir.

Itere em commits pequenos. Um agente é um prompt versionado como qualquer outro
código — e, como qualquer outro código, melhora quando alguém o revisa.

---

## Fontes

- [Claude Code — Subagents](https://code.claude.com/docs/en/sub-agents) —
  campos de front-matter, precedência de escopo, isolamento de contexto, filtros
  de ferramentas, limites de profundidade e concorrência, agentes embutidos.
- [Anthropic Engineering — How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) —
  padrão orquestrador-trabalhador, economia de tokens, regras de escala,
  modos de falha.
- [Anthropic — When to use multi-agent systems (and when not to)](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them) —
  decomposição centrada em contexto, multiplicadores de custo, padrão de
  sub-agente verificador, sinais concretos de necessidade.

> Números citados refletem as fontes acima na data de redação. Limites de
> plataforma mudam — a seção 7 é o lembrete de que vale reverificar.
