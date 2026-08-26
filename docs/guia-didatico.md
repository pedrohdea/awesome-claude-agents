# Guia Didático — Times de Agentes no Claude Code

> Dez conceitos, em ordem de dependência, para entender como este repositório
> transforma um assistente único em um time coordenado. Cada seção assume a anterior.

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
