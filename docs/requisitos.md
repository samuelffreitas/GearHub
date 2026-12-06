# Requisitos

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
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

**Descrição** — O técnico deve poder registar a devolução de um equipamento ou kit emprestado.
**Fonte** — STK-02 e STK-03 · HU-05 e HU-07
**Prioridade** — Must

**Critérios de aceitação**

- Numa devolução válida, o sistema regista a data, torna o equipamento **Disponível** e guarda a observação, se preenchida.
- Até ao dia do prazo, inclusive, não há penalização. Com **n** dias de atraso, o sistema regista o atraso e aplica automaticamente **n × K** dias de bloqueio ao requisitante. A penalização identifica a requisição e a data de fim. A observação não dispensa o bloqueio.
- O sistema recusa devoluções repetidas, de kits incompletos ou de equipamentos fora dos estados **Em empréstimo** e **Em atraso**. Os registos ficam inalterados.

> **K** é o número de dias de bloqueio por dia de atraso. Ver [registo de riscos](riscos.md), secção 4.

---

### RF06 · Identificar e consultar requisições em atraso

**Descrição** — O gestor deve poder consultar os empréstimos que estão em atraso e ainda não foram devolvidos.
**Fonte** — STK-03 Gestor do parque · HU-06
**Prioridade** — Must

**Critérios de aceitação**

- Até ao próprio dia do prazo, o empréstimo não aparece na lista de atrasos. A partir do dia seguinte, se ainda não foi devolvido, passa a **Em atraso** quando a lista é consultada.
- Cada linha indica o requisitante, o equipamento ou kit, o prazo e os dias de atraso.
- Requisições já devolvidas ficam fora da lista. Se não houver atrasos, o sistema apresenta uma lista vazia e uma mensagem. A consulta não aplica penalizações (RF05).

---

## 3. Requisitos não funcionais

### RNF01 · Tempo de resposta das consultas

**Descrição** — As consultas de disponibilidade e de atrasos devem responder em até **2 segundos** em pelo menos **95% dos pedidos**.
**Fonte** — STK-01 e STK-03 · HU-01 e HU-06
**Prioridade** — Must
**Casos de uso** — UC01 e UC05

**Critério de aceitação**

- No ambiente de demonstração, com 100 equipamentos ou kits e 500 requisições fictícias, 5 utilizadores em simultâneo fazem 20 pedidos cada. Para cada tipo de consulta, pelo menos 95 dos 100 pedidos apresentam o resultado completo em até 2 segundos. Os valores são uma proposta de ensaio.

### RNF02 · Persistência dos registos

**Descrição** — O sistema deve conservar os registos confirmados após um reinício.
**Fonte** — STK-03 Gestor do parque · HU-02 a HU-07
**Prioridade** — Must
**Casos de uso** — UC01 a UC05

**Critério de aceitação**

- Após um encerramento normal ou uma interrupção da aplicação, o reinício conserva todos os registos confirmados sem perdas, alterações indevidas ou duplicações.

### RNF03 · Integridade dos registos

**Descrição** — Cada operação deve guardar todas as alterações associadas ou nenhuma.
**Fonte** — STK-03 Gestor do parque · risco R1
**Prioridade** — Must
**Casos de uso** — UC01 a UC05

**Critérios de aceitação**

- De dois pedidos simultâneos para o mesmo equipamento disponível, só um é aceite. Duas tentativas simultâneas de devolver o mesmo empréstimo em atraso produzem uma só devolução e uma só penalização.
- Se falhar uma gravação durante uma operação, os registos ficam como estavam antes dela.
- Se uma consulta de atrasos decorrer ao mesmo tempo que a devolução do mesmo empréstimo, o equipamento fica **Disponível**. A consulta não escreve **Em atraso** sobre uma devolução já registada, porque a transição Disponível → Em atraso não existe.

### RNF04 · Controlo de acesso por papel

**Descrição** — Só o técnico decide pedidos e regista levantamentos e devoluções. Só o gestor consulta a lista global de atrasos. O requisitante submete pedidos em seu nome.
**Fonte** — Visão do sistema, secção 2 · STK-01 a STK-03
**Prioridade** — Must
**Casos de uso** — UC01 a UC05

**Critério de aceitação**

- Com utilizadores fictícios dos três papéis, todas as tentativas sem permissão são recusadas, sem alterar registos nem apresentar dados protegidos.
