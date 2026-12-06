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

### RF05 · Registar a devolução e aplicar penalização por atraso

**Descrição** — O sistema deve permitir ao técnico de balcão registar a devolução de um equipamento ou kit em estado Em empréstimo ou Em atraso, registando a data de devolução e colocando-o em Disponível. Quando a devolução ocorre depois do prazo, deve registar os dias de atraso e aplicar automaticamente a penalização prevista, sem opção de dispensa pelo técnico.
**Fonte** — STK-02 Técnico de balcão e STK-03 Gestor do parque · histórias HU-05 e HU-07 do backlog
**Prioridade** — Must

**Critérios de aceitação**

- Dado um equipamento em **Em empréstimo**, quando o técnico regista a devolução antes do prazo ou no próprio dia do prazo, então a data de devolução fica registada, o equipamento passa a **Disponível** e não é criada penalização.
- Dado um empréstimo ainda não devolvido com **n** dias de atraso (n ≥ 1), quando o técnico regista a devolução, então o sistema regista a data de devolução e os dias de atraso (data de devolução − prazo), coloca o equipamento em **Disponível** e cria automaticamente uma penalização de **n × K** dias de bloqueio. Com um dia de atraso, são aplicados **K** dias de bloqueio. O atraso é calculado a partir das datas, mesmo que o estado ainda esteja em **Em empréstimo**.
- Dada uma penalização aplicada na devolução, quando a operação termina, então ficam registados o requisitante, a requisição, os dias de atraso e a data de fim do bloqueio, sem opção de dispensar a penalização no atendimento.
- Dado um equipamento em **Disponível**, **Pedido pendente**, **Reservado** ou **Em manutenção**, quando o técnico tenta registar a devolução, então o sistema recusa a operação e mantém os registos inalterados.
- Dada uma requisição já devolvida, quando o técnico tenta registar novamente a devolução, então o sistema recusa, mantém a data de devolução original e não cria uma segunda penalização.
- Dado um kit em empréstimo ou em atraso, quando o técnico regista a devolução, então o registo abrange o kit inteiro; se tentar registar apenas parte dos componentes, o sistema recusa e mantém os registos inalterados.
- Dada uma devolução válida, quando o técnico preenche a observação livre, então o texto fica guardado com a devolução. Quando não preenche a observação, a devolução também é aceite. A observação não dispensa nem altera a penalização prevista.

> **Parâmetros:** n representa os dias de atraso e K os dias de bloqueio por dia de atraso. Os parâmetros e as regras de contagem estão centralizados em [`riscos.md`](riscos.md), secção 4.

---

### RF06 · Identificar e consultar requisições em atraso

**Descrição** — O sistema deve permitir ao gestor do parque consultar as requisições cujo equipamento ou kit ainda não foi devolvido e cujo prazo de devolução foi ultrapassado. Na consulta, deve identificar os equipamentos em atraso, atualizando o estado de Em empréstimo para Em atraso quando aplicável, e apresentar os dados necessários ao acompanhamento.
**Fonte** — STK-03 Gestor do parque · história HU-06 do backlog
**Prioridade** — Must

**Critérios de aceitação**

- Dado um equipamento em **Em empréstimo** com prazo na data X, quando o gestor consulta os atrasos antes de X ou no próprio dia X, então a requisição não aparece na lista e o equipamento mantém o estado **Em empréstimo**.
- Dado um equipamento ainda não devolvido com prazo na data X, quando o gestor consulta os atrasos no dia seguinte a X, então o equipamento passa de **Em empréstimo** para **Em atraso** e a requisição aparece na lista. Nas consultas seguintes, permanece na lista enquanto não for devolvido.
- Dada uma requisição em atraso, quando o gestor consulta a lista, então a respetiva linha apresenta o requisitante, o equipamento ou kit, o prazo de devolução e os dias de atraso, calculados pela diferença entre a data da consulta e o prazo, segundo as regras de contagem de `riscos.md` §4.
- Dado um equipamento em **Disponível**, **Pedido pendente**, **Reservado** ou **Em manutenção**, quando o gestor consulta os atrasos, então a consulta não o coloca em **Em atraso**. Uma requisição já devolvida não aparece na lista, mesmo que a devolução tenha ocorrido depois do prazo.
- Dado que não existem requisições em atraso, quando o gestor consulta a lista, então o sistema apresenta uma lista vazia e uma mensagem a indicar que não existem atrasos, sem erro.

> A consulta identifica os atrasos; a penalização por devolução em atraso é aplicada no RF05, quando a devolução é registada.

---

## 3. Requisitos não funcionais

### RNF01 a RNF04 · a preencher pelo Ricardo

Cada um com métrica: um requisito não funcional sem número não é verificável.