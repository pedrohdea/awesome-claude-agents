# Guia Didático — Times de Agentes no Claude Code

> Vinte conceitos, em ordem de dependência, para entender como este repositório
> transforma um assistente único em um time coordenado. Cada seção assume a anterior.

**Como ler.** As seções 1–7 constroem o modelo mental: o que é um agente, onde
ele vive, como é escolhido e por que a coordenação precisa passar por um hub.
As seções 8–13 mostram o time em operação — o fluxo de trabalho, as permissões,
os papéis. As seções 14–20 são práticas: os agentes de análise e qualidade em
detalhe, os padrões de fluxo prontos, os modos de falha reais desta coleção e,
por fim, como escrever e testar o seu próprio agente.

---

## 1. O problema: um generalista não é um time

Um assistente de IA genérico precisa carregar, ao mesmo tempo, tudo o que talvez
seja relevante: convenções de Django, padrões de React, regras de segurança,
estilo de escrita de documentação. Isso tem dois custos. O primeiro é de
**contexto** — quanto mais instruções competem pela atenção do modelo, menos peso
cada uma tem, e as mais específicas tendem a ser as primeiras a se diluir. O
segundo é de **qualidade** — um prompt que tenta cobrir seis frameworks nunca
chega à profundidade de um que cobre um só.

A proposta deste repositório é inverter isso: em vez de um prompt gigante, muitos
prompts pequenos e afiados, cada um invocado apenas quando o assunto é dele. É a
mesma lógica de uma equipe real de engenharia, onde ninguém espera que a pessoa
que otimiza consultas SQL seja também quem desenha componentes de interface.
Cada agente aqui é um "colega" com uma especialidade declarada.

O ganho não é apenas organizacional. Como cada sub-agente roda com seu próprio
contexto, o trabalho pesado de um especialista não polui o contexto do agente
principal — ele recebe de volta apenas o resultado. Isso mantém a conversa
principal enxuta mesmo em tarefas longas.

---

## 2. A anatomia de um agente: Markdown com front-matter

Um agente, aqui, não é código. É um **arquivo Markdown** com um bloco YAML no
topo. O bloco descreve *quando* usar o agente; o corpo do arquivo *é* o prompt de
sistema dele. Nada mais.

```yaml
---
name: code-reviewer
description: MUST BE USED to run a rigorous, security-aware review after every
  feature, bug-fix, or pull-request. Use PROACTIVELY before merging to main.
tools: LS, Read, Grep, Glob, Bash
---

# Code-Reviewer – High-Trust Quality Gate

## Mission
Guarantee that all code merged to the mainline is secure, maintainable,
performant, and understandable.

## Review Workflow
1. Context Intake
...
```

Três campos importam. O `name` é o identificador (minúsculas e hifens, espelhando
o nome do arquivo). A `description` é lida pelo roteador para decidir a invocação.
O `tools` é opcional e restringe o que o agente pode fazer. Tudo abaixo do
front-matter é reparseado a cada invocação — um bom motivo para mantê-lo curto.

---

## 3. Onde os agentes vivem, e quem vence o empate

Agentes podem morar em dois lugares. Em `~/.claude/agents/` ficam os agentes do
usuário, disponíveis em todos os projetos. Em `.claude/agents/`, dentro do
repositório, ficam os agentes do projeto — versionados junto com o código e,
portanto, revisáveis em pull request como qualquer outro artefato.

A regra de precedência é simples e vale a pena memorizar: **em caso de nomes
iguais, o agente do projeto vence o do usuário.** Isso é o que permite a um time
sobrescrever um especialista global com uma versão adaptada às convenções da casa
sem renomear nada.

Na prática, este repositório é instalado como agentes de usuário — por cópia ou
por symlink para `~/.claude/agents/`. O symlink puxa atualizações com um `git
pull`, ao custo de trazer mudanças que você não revisou; a cópia é o inverso.

---

## 4. A hierarquia de quatro camadas

Os 33 agentes do repositório não são uma lista plana. Estão organizados em quatro
camadas, e entender a lógica delas é entender o roteamento:

- **`orchestrators/` (3)** — não implementam nada. Analisam, detectam stack e
  decidem quem faz o quê.
- **`core/` (4)** — preocupações transversais que valem para qualquer stack:
  revisão de código, performance, documentação, exploração de código legado.
- **`universal/` (4)** — especialistas agnósticos de framework (backend,
  frontend, API, Tailwind). São a **rede de segurança**.
- **`specialized/` (22)** — os experts de verdade: Django, Laravel, Rails, React,
  Vue, Python.

A camada universal é o detalhe de design mais inteligente da estrutura. Sem ela,
um projeto em Go ou Elixir não teria a quem recorrer e o roteamento morreria. Com
ela, existe sempre uma resposta: use o especialista quando ele existir, caia no
universal quando não existir. A regra de seleção é literalmente essa —
`django-backend-expert` antes de `backend-developer`, nunca o contrário.

---

## 5. O roteador: como o Claude escolhe um agente

Este é o conceito que mais gera confusão. Existem **dois leitores diferentes**
para um arquivo de agente, e escrever para o leitor errado quebra o sistema.

A `description` é lida pelo **roteador** — a parte do Claude que decide, a partir
do que você pediu, qual agente acordar. Ela responde *quando e por quê* usar o
agente. Por isso as descrições do repositório são cheias de frases-gatilho como
`MUST BE USED to...` e `Use PROACTIVELY before...`, além de verbos de ação
(revisar, analisar, otimizar, auditar segurança). São iscas para o roteador.

O corpo do arquivo é lido pelo **próprio sub-agente**, depois de escolhido. Ali
vão missão, workflow numerado, formato de saída e heurísticas.

Misturar os dois é o erro clássico: instruções de comportamento enfiadas na
`description` não ajudam o roteador e nunca chegam a orientar bem o agente. Vale
notar uma consequência prática disso: como o roteamento se apoia no texto da
`description`, descrições escritas em um idioma diferente do resto da coleção
tendem a ser acionadas com menos precisão — algo que de fato acontece nos agentes
Python deste repositório, escritos em francês.

---

## 6. O tech-lead-orchestrator e o mapa de roteamento

O `tech-lead-orchestrator` é o agente mais importante da coleção e o mais
incompreendido. Ele **não escreve código** — sequer tem permissão para isso, já
que suas ferramentas são apenas de leitura (`Read, Grep, Glob, LS, Bash`).

O que ele produz é um **mapa de roteamento** em formato rígido: análise da tarefa,
lista numerada de sub-tarefas, cada uma atribuída a um agente com nome exato,
ordem de execução, e instruções explícitas para o agente principal.

```
Task 1: Analisar codebase existente  → AGENT: code-archaeologist
Task 2: Modelar dados                → AGENT: django-backend-expert
Task 3: Criar endpoints              → AGENT: django-api-developer

Execution Order
- Sequential: Task 1 → Task 2 → Task 3
- Parallel: Tasks 5, 6 (máximo 2 por vez)
```

Duas restrições merecem atenção. O **limite de 2 agentes em paralelo** existe
porque coordenação concorrente sem comunicação direta degrada rápido. E o formato
é obrigatório: o próprio prompt avisa que sair dele causa falha de orquestração,
porque o agente principal depende de conseguir extrair nomes exatos do texto.

---

## 7. A limitação central: sub-agentes não chamam sub-agentes

Aqui está a restrição técnica que explica todo o desenho do repositório: **no
Claude Code, um sub-agente não pode invocar outro sub-agente.** Não existe
delegação lateral. Um especialista não consegue "passar a bola" sozinho.

A consequência é uma arquitetura de **hub e raios**. O agente principal é o
único hub; todo trabalho passa por ele:

```
        tech-lead (planeja)
              ↓
   ┌──── agente principal ────┐      ← único ponto de coordenação
   ↓          ↓               ↓
backend    frontend      code-reviewer
```

Quando um agente diz "delegue para o `@agent-api-architect`", isso não é uma
chamada — é uma **recomendação** devolvida ao hub, que decide se e quando
executá-la. Entender isso resolve a dúvida mais comum de quem começa: por que
tanta cerimônia de formato e de "retorne informações de handoff"? Porque o
handoff é manual por natureza, e o único jeito de ele funcionar é o agente
deixar escrito, de forma parseável, o que o próximo precisa saber.

---

## 8. O fluxo de três fases e o portão humano

Sobre essa base, o repositório propõe um ciclo de trabalho em três fases, com um
ponto de parada deliberado no meio:

1. **Pesquisa** — o tech-lead analisa requisitos e devolve achados estruturados,
   incluindo ambiguidades e suposições que precisam de confirmação.
2. **Aprovação** — o agente principal apresenta esses achados e **espera**. Este
   é o portão humano: o momento barato de corrigir rota.
3. **Planejamento e execução** — as tarefas viram uma lista rastreável e os
   especialistas são invocados na ordem definida, cada um recebendo apenas o
   contexto que lhe interessa.

O portão de aprovação é o item de maior valor prático. Um plano errado descoberto
na fase 2 custa uma mensagem; descoberto na fase 3, custa a reescrita de tudo que
sete especialistas produziram. É também onde o `project-analyst` entra: ele
detecta a stack e **sinaliza incertezas** em vez de adivinhar, para que a dúvida
chegue ao humano antes de virar código.

---

## 9. Ferramentas: herança ampla, restrição deliberada

O campo `tools` é o mecanismo de permissão. Omiti-lo faz o agente **herdar todas
as ferramentas disponíveis** — incluindo as que ainda nem existem, como novos
servidores MCP conectados depois. Declará-lo restringe o agente àquela lista.

A recomendação padrão é **omitir**: mais flexibilidade, e o agente continua útil
conforme o ambiente evolui. A exceção é quando a restrição é o objetivo. Compare
dois agentes reais da coleção:

```yaml
# code-reviewer — revisa, não altera
tools: LS, Read, Grep, Glob, Bash

# backend-developer — implementa
tools: LS, Read, Grep, Glob, Bash, Write, Edit, MultiEdit, WebSearch, WebFetch
```

A ausência de `Write` e `Edit` no revisor não é esquecimento: é a garantia
estrutural de que um agente de revisão não "conserta" silenciosamente o que
deveria apenas apontar. O mesmo princípio se aplica aos orquestradores, todos
somente-leitura. A lição transferível: **conceda ferramentas de escrita apenas a
quem tem a escrita como função**, e deixe que a própria lista documente a
intenção do agente.

---

## 10. Contratos de saída, custos e a manutenção do time

Como o handoff é manual, a saída de cada agente é um **contrato**, não uma
conversa. O padrão da coleção é sempre o mesmo: o que foi feito, os artefatos
produzidos e — o campo decisivo — o que o próximo especialista precisa receber.

```markdown
## Task Completed: API Design
- Endpoints: GET/POST/PUT/DELETE /api/users
- Autenticação: Bearer token obrigatório
- Próximo especialista precisa de: esta especificação para implementar
```

Vale terminar pelos custos, porque eles são reais. Orquestração multi-agente é
**intensiva em tokens** — o próprio README alerta para 10–50k tokens em uma
feature complexa, já que cada especialista recarrega seu prompt e devolve um
relatório. Se a tarefa é pequena, o time é overhead puro; o padrão só compensa
quando a tarefa realmente tem várias frentes.

E há um custo de manutenção que este repositório ilustra bem. Uma coleção de
agentes é documentação viva, e documentação viva **deriva**: o README ainda
anuncia 24 agentes quando existem 33; os 9 agentes Python entraram por
contribuição externa em outro idioma, com nomes fora do padrão kebab-case e
campos de front-matter que nenhum outro arquivo usa; os tamanhos variam de 33 a
1742 linhas, contrariando a própria recomendação de manter prompts curtos; e o
padrão de exemplos XML descrito na documentação não é usado por nenhum agente
real. Nada disso invalida a arquitetura — mas ensina a lição final: **o valor de
um time de agentes está na consistência das convenções, e convenção sem revisão
apodrece.**

---

## 11. O project-analyst e a confiança graduada

Antes de rotear qualquer coisa, alguém precisa descobrir com o que está lidando.
Esse é o trabalho do `project-analyst`, e o que o torna interessante não é a
detecção em si — é o fato de ele **graduar a própria certeza**.

O fluxo tem quatro etapas. Primeiro uma varredura rasa: listar arquivos de
build (`package.json`, `composer.json`) e amostrar fontes para inferir a
linguagem. Depois a análise profunda: parsear arquivos de dependência e locks,
ler configs e mapear o layout de diretórios. Em seguida o reconhecimento de
padrões — MVC, microsserviços, monorepo — cada um recebendo uma nota de
confiança **alta, média ou baixa**. Por fim, o relatório estruturado.

```markdown
## Technology Stack Analysis
## Architecture Patterns
## Specialist Recommendations
## Key Findings
## Uncertainties        ← a seção que mais importa
```

Sinais fortes recebem confiança alta (`laravel/framework` no composer.json →
Laravel), sinais indiretos recebem média (`go.mod` + import de `gin` → Gin). E
a seção **Uncertainties** existe justamente para que a dúvida vire texto em vez
de virar um palpite silencioso. Os títulos são fixos porque o agente principal
precisa parseá-los — formato é infraestrutura, não estilo.

---

## 12. O team-configurator e o CLAUDE.md como memória

O `team-configurator` é o agente de instalação do time. Ele varre o projeto,
escolhe os especialistas certos e grava o resultado em **CLAUDE.md** — o arquivo
que o Claude Code lê automaticamente ao abrir o projeto. É assim que a escolha
de time deixa de ser uma decisão de uma conversa e vira memória persistente.

O workflow tem uma sutileza que vale copiar em qualquer ferramenta que escreve
em arquivo alheio: ele **delimita o próprio território**. Só a seção
`## AI Team Configuration` é criada ou substituída; todo o resto da prosa do
usuário é preservado. A seção recebe timestamp, a stack detectada em bullets e
uma tabela `Task | Agent | Notes`.

Duas regras de seleção merecem destaque. A primeira já conhecemos: preferir o
agente específico do framework e cair no universal quando não houver. A segunda
é uma **garantia de qualidade embutida** — `code-reviewer` e
`performance-optimizer` entram no time sempre, independentemente da stack. O
time nunca é montado sem quem revisa e sem quem mede.

---

## 13. O padrão trio: por que os especialistas se repetem

Olhando as pastas de framework, um desenho se repete. Não é acaso: é o
reconhecimento de que todo backend tem **três eixos de trabalho distintos**.

- **Backend expert** — modelos, views, serviços, a lógica de domínio.
- **API developer** — a camada HTTP: endpoints, serialização, autenticação.
- **ORM/query expert** — persistência, otimização de consultas, índices.

Django e Rails implementam o trio completo (`django-backend-expert` +
`django-api-developer` + `django-orm-expert`; e o equivalente com
`rails-activerecord-expert`). Laravel só tem dois — backend e Eloquent —, o que
significa que tarefas de API em Laravel caem no `api-architect` universal.

No frontend o eixo é outro: componente, meta-framework e estado. React tem
`component-architect` e `nextjs-expert`; Vue acrescenta o gerenciamento de
estado com Pinia/Vuex. Reconhecer esses eixos ajuda tanto a escolher o agente
quanto a perceber o buraco quando um deles falta.

---

## 14. Code-archaeologist: entrando em território desconhecido

Quando o código é legado, herdado ou simplesmente grande demais para segurar na
cabeça, o `code-archaeologist` é o primeiro a entrar. Ele é **somente-leitura**
por construção — explora e relata, nunca altera.

O que ele entrega não é um resumo: é um laudo de onze seções, e a estrutura
ensina o que realmente importa saber sobre um sistema desconhecido.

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

A seção 9 é a mais bem pensada. Ela não lista apenas o que fazer, mas prioriza
(P0, P1, P2) e nomeia **qual sub-agente é dono de cada ação**. Ou seja: o laudo
já sai em formato de plano de roteamento, pronto para o agente principal
distribuir. E a seção 10, "Open Questions", cumpre o mesmo papel das
"Uncertainties" do project-analyst — devolver a dúvida ao humano.

---

## 15. Code-reviewer: severidade é o que torna a revisão acionável

Uma lista de trinta observações sem hierarquia é inútil: ninguém sabe por onde
começar. O `code-reviewer` resolve isso classificando **todo achado por
severidade**, e essa é a lição transferível da seção.

- 🔴 **Critical** — corrigir agora, bloqueia o merge.
- 🟡 **Major** — corrigir em breve.
- 🟢 **Minor** — estilo, documentação.

O fluxo tem uma etapa que muita gente pula: antes da leitura linha a linha, uma
**passada automática** que faz o barato primeiro — grep por `TODO`, `FIXME`,
prints de debug e segredos hard-coded, e execução de linters e testes via Bash.
Só depois vem a inspeção manual, checando segurança, performance, tratamento de
erro, legibilidade, testes e docs.

Dois detalhes do formato de saída valem imitar. O relatório sempre referencia
**arquivo e linha** (`src/auth.js:42`), o que torna cada item navegável; e
sempre inclui **Positive Highlights**, porque uma revisão que só aponta defeito
é lida na defensiva. Termina com um checklist curto de ações.

---

## 16. Performance-optimizer: medir, corrigir, medir de novo

O `performance-optimizer` codifica a única disciplina que separa otimização de
superstição: **número antes e número depois**.

O ciclo tem quatro passos. Baseline — coletar latências P50/P95, throughput,
CPU, memória e custo de nuvem. Perfilar — usar profilers, ler slow logs de
banco, priorizar por impacto no usuário e por custo. Corrigir apenas os maiores
gargalos, com a ressalva explícita de manter o código legível e evitar
micro-otimização prematura. E verificar — rodar de novo e comparar, mirando
pelo menos **2× de ganho no caminho mais lento**.

O relatório abre com uma tabela de antes/depois/delta para P95, throughput e
custo. Isso muda a natureza da conversa: em vez de "ficou mais rápido", a saída
é "P95 caiu de 840ms para 190ms". Note também que o agente é somente-leitura em
suas ferramentas declaradas — o que empurra a implementação das correções para
os especialistas do framework, e mantém quem mede separado de quem mexe.

---

## 17. Os quatro padrões de fluxo

O `tech-lead-orchestrator` carrega quatro sequências prontas. Elas são atalhos
de raciocínio: em vez de montar um plano do zero, você reconhece o formato da
tarefa e parte de um esqueleto conhecido.

```
Full-Stack:   analisar → backend → API → frontend → integrar → revisar
API-Only:     desenhar → implementar → autenticar → documentar
Performance:  analisar → otimizar queries → adicionar cache → medir
Legacy:       explorar → documentar → planejar → refatorar
```

Repare no que cada um coloca no fim. Full-Stack termina em revisão. Performance
termina em medição. Legacy **começa** por exploração e só chega ao refactor
depois de documentar — porque refatorar o que não se entende é como trocar a
fiação no escuro. E API-Only termina em documentação, reconhecendo que uma API
sem contrato publicado ainda não está entregue.

Esses padrões não são regras rígidas. São o ponto de partida que evita a
armadilha mais comum do trabalho com agentes: começar a implementar antes de
saber a ordem certa.

---

## 18. Documentação fresca: Context7 e o fallback

Modelos têm data de corte; frameworks, não. Um agente que escreve Django a
partir apenas da memória do treino vai, mais cedo ou mais tarde, sugerir um
padrão que a versão atual já aposentou.

A resposta do repositório é instruir os especialistas a **buscar documentação
antes de implementar**, em uma cadeia com fallback:

```
1. Context7 MCP   → servidor de docs, mais rápido e estruturado
2. WebFetch       → busca direto no site oficial (fallback automático)
```

O Context7 é opcional — instalado com
`claude mcp add context7 -- npx -y @upstash/context7-mcp`. Sem ele, nada quebra:
os agentes caem no `WebFetch`. Esse é o ponto de design que vale generalizar:
uma dependência opcional só é aceitável se a degradação for **graciosa e
declarada**. Aqui o agente sabe qual é o plano A, qual é o plano B, e a
documentação diz explicitamente o que se perde sem o plano A — velocidade e
estrutura, não capacidade.

---

## 19. Quando o grafo de delegação quebra

Como sub-agentes não se chamam diretamente, a "delegação" é apenas texto
recomendando um nome. Isso tem uma consequência dura: **nada valida esse nome**.
Se o alvo não existir, a recomendação simplesmente não leva a lugar nenhum — e
falha em silêncio, sem erro.

O repositório oferece três exemplos reais, e todos são instrutivos:

```
code-archaeologist  → delega a  security-guardian    ← não existe
code-archaeologist  → delega a  testing-specialist   ← não existe
code-reviewer       → delega a  refactoring-expert   ← não existe
```

Mais grave é uma colisão de identidade. O arquivo `vue-state-manager.md` declara
`name: vue-component-architect` — o mesmo nome do arquivo vizinho, com a
descrição copiada junto. Como o `name` é o identificador real, o gerenciador de
estado do Vue é **inalcançável**: não há como invocá-lo, e o README anuncia três
agentes Vue onde só dois respondem. Na mesma linha, `tailwind-css-expert.md`
declara `name: tailwind-frontend-expert`, quebrando a regra de que o nome do
arquivo espelha o campo `name`.

A lição: em um sistema onde referências são strings livres, **o nome é a API**.
Vale um teste de sanidade — cruzar todo alvo de delegação com a lista de nomes
declarados — antes de confiar no grafo.

---

## 20. Criando e testando o seu próprio agente

Fechando o ciclo: escrever um agente é fácil, escrever um que **é acionado na
hora certa** exige teste. A documentação do repositório propõe três níveis, e
eles cobrem falhas diferentes.

1. **Teste de invocação direta** — `Use @agent-code-reviewer to check src/auth.js`.
   Valida o prompt, não o roteamento.
2. **Teste de contexto** — faça um pedido natural, sem citar o agente, e veja se
   o roteador o escolhe sozinho. É aqui que uma `description` fraca aparece.
3. **Teste de regressão** — guarde saídas de referência e confira se o agente
   continua respeitando o formato declarado depois de cada edição.

O checklist de qualidade é curto: um domínio por agente, fronteiras claras, dois
ou três exemplos cobrindo cenários diferentes — incluindo **quando não usar** o
agente —, formato de saída explícito e informação de handoff. Estilo: voz ativa,
verbos no imperativo, nomes em minúsculas com hifens, títulos internos no máximo
em `###`, e blocos de código sempre com a linguagem marcada.

Itere em commits pequenos. Um agente é um prompt versionado como qualquer outro
código — e, como qualquer outro código, melhora quando alguém o revisa.
