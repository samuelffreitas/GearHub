# Casos de uso

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Entrega:** E2 — Casos de uso · 6 de dezembro de 2026

---

## 1. Como ler este documento

Os casos de uso partem das histórias Must do backlog da E1 e respeitam a lista de exclusões de [`visao.md`](visao.md). Cada caso de uso realiza os requisitos de [`requisitos.md`](requisitos.md) indicados na secção 3; os critérios de aceitação desses requisitos aparecem nos fluxos e nas pós-condições. Os estados e as transições do equipamento são os de `backlog.md` §2.1.

---

## 2. Atores e diagrama

| Ator | Stakeholder | Casos de uso |
|---|---|---|
| Requisitante | STK-01 | UC01 |
| Técnico de balcão | STK-02 | UC02, UC03, UC04 |
| Gestor do parque | STK-03 | UC05 |

Não há atores externos, porque a integração com sistemas externos está fora do âmbito (`visao.md` §3). Não se usa `include` nem `extend`, porque nenhum comportamento é partilhado entre casos de uso.

```plantuml
@startuml
left to right direction
actor Requisitante as Req
actor "Técnico de balcão" as Tec
actor "Gestor do parque" as Ges

rectangle GearHub {
  usecase "UC01 Requisitar equipamento" as UC01
  usecase "UC02 Decidir requisição" as UC02
  usecase "UC03 Registar levantamento" as UC03
  usecase "UC04 Registar devolução" as UC04
  usecase "UC05 Consultar requisições em atraso" as UC05
}

Req -- UC01
Tec -- UC02
Tec -- UC03
Tec -- UC04
Ges -- UC05
@enduml
```

---

## 3. Lista e ligação aos requisitos

| UC | Nome | Ator | Requisitos | Histórias | Transição do equipamento |
|---|---|---|---|---|---|
| UC01 | Requisitar equipamento | Requisitante | RF01, RF02 | HU-01, HU-02, HU-08 | Disponível → Pedido pendente |
| UC02 | Decidir requisição | Técnico de balcão | RF03 | HU-03 | Pedido pendente → Reservado ou Disponível |
| UC03 | Registar levantamento | Técnico de balcão | RF04 | HU-04 | Reservado → Em empréstimo |
| UC04 | Registar devolução | Técnico de balcão | RF05 | HU-05, HU-07 | Em empréstimo ou Em atraso → Disponível |
| UC05 | Consultar requisições em atraso | Gestor do parque | RF06 | HU-06 | Em empréstimo → Em atraso |

A consulta de equipamentos disponíveis (RF01) faz parte do UC01, porque só serve para requisitar. HU-09 (Should) e HU-10 a HU-13 ficam fora dos cinco casos de uso.

---

## 4. Descrições

### UC01 · Requisitar equipamento

| Campo | Conteúdo |
|---|---|
| **Ator principal** | Requisitante |
| **Objetivo** | Reservar o uso de um equipamento ou kit disponível. |
| **Pré-condição** | O requisitante está identificado no sistema (dados fictícios). |
| **Pós-condição (sucesso)** | Existe uma requisição em **Pedido pendente** e o equipamento está em **Pedido pendente**. |
| **Pós-condição (falha)** | Nada muda: nem a requisição, nem o estado do equipamento. |
| **Requisitos** | RF01, RF02 |

**Fluxo principal**
1. O requisitante pede a lista de equipamentos e kits disponíveis.
2. O sistema mostra só os equipamentos em estado **Disponível**. Um kit aparece como uma unidade.
3. O requisitante escolhe um equipamento ou kit e submete a requisição.
4. O sistema verifica que o requisitante não tem penalização ativa e que ainda não atingiu o limite de **M** requisições em aberto.
5. O sistema cria a requisição em **Pedido pendente**. O equipamento deixa de aparecer como disponível.

**Fluxos alternativos**
- **2a.** Não existem equipamentos em estado **Disponível**: o sistema mostra uma lista vazia com uma mensagem informativa, sem erro, e o caso de uso termina.
- **3a.** O equipamento não está em estado Disponível no momento da submissão: o sistema recusa e o estado não muda.
- **4a.** Penalização ativa: o sistema recusa e indica a data em que a penalização termina.
- **4b.** Limite de requisições atingido: o requisitante já tem **M** requisições em aberto; o sistema recusa a nova requisição e o estado do equipamento não muda.

> **M** (máximo de requisições em aberto por requisitante) ainda não está decidido (`riscos.md` §4). Os fluxos usam o símbolo até o cliente o fixar.

### UC02 · Decidir requisição

| Campo | Conteúdo |
|---|---|
| **Ator principal** | Técnico de balcão |
| **Objetivo** | Aprovar ou recusar uma requisição pendente, para controlar o que sai. |
| **Pré-condição** | Existe uma requisição em **Pedido pendente**. |
| **Pós-condição (aprovar)** | O equipamento está **Reservado** e não pode ser pedido por outro requisitante. |
| **Pós-condição (recusar)** | O equipamento está **Disponível** e o motivo da recusa está registado. |
| **Pós-condição (falha)** | Nada muda. |
| **Requisitos** | RF03 |

**Fluxo principal (aprovar)**
1. O técnico seleciona uma requisição em Pedido pendente.
2. O técnico aprova a requisição.
3. O sistema passa o equipamento a **Reservado**.

**Fluxos alternativos**
- **2a.** O técnico recusa e indica o motivo: o sistema regista o motivo e o equipamento volta a **Disponível**.
- **2b.** O técnico tenta recusar sem indicar o motivo: o sistema rejeita a recusa e o estado não muda.
- **1a.** A requisição já foi aprovada: o sistema recusa nova aprovação ou recusa, porque a transição Reservado → Reservado não existe.

### UC03 · Registar levantamento

| Campo | Conteúdo |
|---|---|
| **Ator principal** | Técnico de balcão |
| **Objetivo** | Iniciar o empréstimo de um equipamento reservado, fixando o prazo de devolução. |
| **Pré-condição** | Existe um equipamento em estado **Reservado**. |
| **Pós-condição (sucesso)** | O equipamento está **Em empréstimo** e o prazo de devolução é a data de levantamento + **D** dias. |
| **Pós-condição (falha)** | Nada muda, nem o estado, nem o prazo. |
| **Requisitos** | RF04 |

**Fluxo principal**
1. O técnico seleciona o equipamento Reservado.
2. O técnico regista o levantamento.
3. O sistema fixa o prazo de devolução em data de levantamento + **D** dias e passa o equipamento a **Em empréstimo**.

**Fluxos alternativos**
- **2a.** O equipamento está Disponível, sem requisição aprovada: o sistema recusa, porque a transição Disponível → Em empréstimo não existe.
- **2b.** O equipamento está em Pedido pendente: o sistema recusa e o estado não muda.
- **2c.** O equipamento já está Em empréstimo: o sistema recusa e o prazo original não muda.
- **2d.** O equipamento está em estado **Em manutenção**: o sistema recusa, porque a transição Em manutenção → Em empréstimo não existe.

> **D** (duração do empréstimo, em dias) ainda não está decidido (`riscos.md` §4). Os fluxos usam o símbolo até o cliente o fixar.

### UC04 · Registar devolução

| Campo | Conteúdo |
|---|---|
| **Ator principal** | Técnico de balcão |
| **Objetivo** | Encerrar o empréstimo e penalizar o atraso, se houver. |
| **Pré-condição** | Existe um equipamento em **Em empréstimo** ou **Em atraso**. |
| **Pós-condição (a tempo)** | O equipamento está **Disponível**, com a data de devolução registada e sem penalização. |
| **Pós-condição (em atraso)** | O equipamento está **Disponível** e o requisitante tem um bloqueio de **n × K** dias, com a requisição e a data de fim. |
| **Pós-condição (falha)** | Nada muda, nem o estado, nem os registos, nem as penalizações. |
| **Requisitos** | RF05 |

**Fluxo principal (devolução a tempo)**
1. O técnico seleciona o empréstimo a devolver.
2. O técnico regista a devolução e, se quiser, uma observação sobre o estado do equipamento.
3. O sistema verifica que a devolução acontece até ao dia do prazo, inclusive.
4. O sistema regista a data, guarda a observação e passa o equipamento a **Disponível**.

**Fluxos alternativos**
- **3a.** Devolução **n** dias depois do prazo: o sistema regista o atraso, passa o equipamento a **Disponível** e bloqueia o requisitante **n × K** dias. A observação não dispensa o bloqueio.
- **2a.** Kit incompleto: recusa. O equipamento mantém o estado e não há penalização.
- **2b.** Empréstimo já devolvido: recusa, sem segunda penalização.
- **2c.** Equipamento em **Pedido pendente** ou **Reservado**: recusa, não houve levantamento. Pedido pendente → Disponível existe, mas é a recusa do UC02; Reservado → Disponível não existe.
- **2d.** Equipamento **Em manutenção**: recusa. A passagem Em manutenção → Disponível é da HU-09, fora destes casos de uso.

> **K** (dias de bloqueio por dia de atraso) ainda não está decidido (`riscos.md` §4). O atraso conta a partir do dia seguinte ao do prazo, hipótese registada na mesma secção.

### UC05 · Consultar requisições em atraso

| Campo | Conteúdo |
|---|---|
| **Ator principal** | Gestor do parque |
| **Objetivo** | Saber que empréstimos passaram do prazo e não foram devolvidos. |
| **Pré-condição** | O gestor está identificado no sistema (dados fictícios). |
| **Pós-condição (sucesso)** | A lista mostra os empréstimos não devolvidos fora de prazo, todos em **Em atraso**. Nenhum equipamento fora de **Em empréstimo** muda de estado. |
| **Pós-condição (falha)** | Nada muda, nem os estados, nem os registos. |
| **Requisitos** | RF06 |

**Fluxo principal**
1. O gestor pede a lista de requisições em atraso.
2. O sistema procura os empréstimos não devolvidos cujo prazo terminou no dia anterior ou antes.
3. O sistema passa esses equipamentos de **Em empréstimo** a **Em atraso**.
4. O sistema mostra, em cada linha, o requisitante, o equipamento ou kit, o prazo e os dias de atraso.

**Fluxos alternativos**
- **2a.** Nenhum empréstimo fora de prazo: lista vazia com mensagem informativa, sem erro, e nenhum estado muda.
- **2b.** O prazo termina hoje: fica fora da lista e continua **Em empréstimo**.
- **2c.** Empréstimo em atraso já devolvido: fica fora da lista, porque o equipamento está **Disponível**.
- **3a.** O empréstimo é devolvido entre o passo 2 e o passo 3: o sistema não o marca **Em atraso** e o equipamento fica **Disponível**, porque a transição Disponível → Em atraso não existe (RNF03).
- **3b.** Equipamento já **Em atraso** de uma consulta anterior: aparece na lista e o estado não muda.

> A consulta não aplica penalizações. O bloqueio nasce da devolução (RF05, UC04).
