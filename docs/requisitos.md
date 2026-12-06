# Requisitos

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo · **Turma:** A
**Entrega:** E2 — Requisitos · 6 de dezembro de 2026

---

## 1. Como ler este documento

Os requisitos derivam da visão e do backlog do E1 e respeitam a lista de exclusões de [`visao.md`](visao.md).

- **RF** requisito funcional · **RNF** requisito não funcional.
- A ligação de cada requisito ao caso de uso que o realiza está em [`rastreabilidade.md`](rastreabilidade.md).
- Os estados do equipamento usados nos critérios são os da máquina de estados: **Disponível**, **Pedido pendente**, **Reservado**, **Em empréstimo**, **Em atraso** e **Em manutenção**.

---

## 2. Requisitos funcionais

### RF01 · Consultar equipamentos disponíveis

**Descrição** — O sistema deve permitir ao requisitante consultar a lista de equipamentos e kits que estão em estado Disponível.
**Fonte** — STK-01 Requisitante · história HU-01 do backlog
**Prioridade** — Must

**Critérios de aceitação**

- Dado um catálogo com equipamentos em vários estados, quando o requisitante consulta a lista de disponíveis, então vê apenas os que estão em estado **Disponível**.
- Dado um equipamento em estado **Em manutenção**, quando o requisitante consulta a lista de disponíveis, então esse equipamento não aparece.
- Dado um kit cujos componentes estão todos disponíveis, quando o requisitante consulta a lista, então o kit aparece como **uma unidade indivisível**, e não como componentes soltos.

> A terceira condição existe porque a devolução parcial de kits está fora do âmbito (`visao.md` §3)

---

### RF02 · Submeter uma requisição

**Descrição** — O sistema deve permitir ao requisitante submeter uma requisição de um equipamento disponível, criando-a em estado Pedido pendente, e deve recusar a submissão quando o requisitante tem penalização ativa ou o equipamento não está disponível.
**Fonte** — STK-01 Requisitante e STK-03 Gestor do parque · histórias HU-02 e HU-08 do backlog
**Prioridade** — Must

**Critérios de aceitação**

- Dado um equipamento em estado **Disponível** e um requisitante sem penalização ativa, quando submete uma requisição, então ela é criada em estado **Pedido pendente** e o equipamento deixa de aparecer como disponível para novos pedidos.
- Dado um requisitante com **penalização ativa**, quando tenta submeter uma requisição, então o sistema recusa e indica a data em que a penalização termina.
- Dado um equipamento em estado **Em manutenção**, quando o requisitante tenta requisitá-lo, então o sistema recusa, porque a transição Em manutenção → Pedido pendente não existe.

> Sem o segundo critério, a penalização fica registada mas não produz efeito nenhum (história HU-08).

---

### RF03 · Aprovar ou recusar uma requisição

**Descrição** — O sistema deve permitir ao técnico de balcão aprovar ou recusar uma requisição em estado Pedido pendente. Ao aprovar, o equipamento passa a Reservado; ao recusar, volta a Disponível e o sistema regista o motivo da recusa.
**Fonte** — STK-02 Técnico de balcão · história HU-03 do backlog
**Prioridade** — Must

**Critérios de aceitação**

- Dado um pedido em estado **Pedido pendente**, quando o técnico o aprova, então o equipamento passa a **Reservado** e deixa de poder ser pedido por outro requisitante.
- Dado um pedido em estado **Pedido pendente**, quando o técnico o recusa indicando o motivo, então o equipamento volta a **Disponível** e o motivo fica registado.
- Dado um pedido em estado **Pedido pendente**, quando o técnico tenta recusá-lo sem indicar o motivo, então o sistema rejeita a recusa e o estado não muda.
- Dado um pedido já aprovado, quando o técnico tenta aprová-lo ou recusá-lo, então o sistema recusa, porque a transição Reservado → Reservado não existe.

> O último critério dá origem a um teste negativo (risco R1).

---

### RF04 · Registar o levantamento

**Descrição** — O sistema deve permitir ao técnico de balcão registar o levantamento de um equipamento em estado Reservado, passando-o a Em empréstimo e fixando o prazo de devolução em data de levantamento + D dias.
**Fonte** — STK-02 Técnico de balcão · história HU-04 do backlog
**Prioridade** — Must

**Critérios de aceitação**

- Dado um equipamento **Reservado**, quando o técnico regista o levantamento, então o equipamento passa a **Em empréstimo** e o prazo de devolução fica fixado em data de levantamento + **D** dias.
- Dado um equipamento **Disponível** (sem requisição aprovada), quando o técnico tenta registar o levantamento, então o sistema recusa, porque a transição Disponível → Em empréstimo não existe.
- Dado um equipamento em estado **Pedido pendente**, quando o técnico tenta registar o levantamento, então o sistema recusa e o estado não muda.
- Dado um equipamento já **Em empréstimo**, quando o técnico tenta registar novo levantamento, então o sistema recusa e o prazo original não muda.
- Dado um equipamento em estado **Em manutenção**, quando o técnico tenta registar o levantamento, então o sistema recusa, porque a transição Em manutenção → Em empréstimo não existe.

> **D** (duração do empréstimo, em dias) ainda não está decidido (`riscos.md` §4). Os critérios usam o símbolo até o cliente o fixar.

---

### RF05 e RF06 · a preencher pelo Ricardo

---

## 3. Requisitos não funcionais

### RNF01 a RNF04 · a preencher pelo Ricardo

Cada um com métrica: um requisito não funcional sem número não é verificável.