# Product backlog

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Versão:** E2 — 6 de dezembro de 2026

---

## 1. Product Goal

Dar a cada equipamento um estado único e fiável, obrigar o ciclo de requisição, levantamento e devolução a passar por esse estado, detetar os atrasos a partir do prazo fixado no levantamento e aplicar a penalização segundo uma regra igual para todos.

---

## 2. Organização

Histórias agrupadas por área funcional, priorizadas em MoSCoW pelo valor e impacto. O ID é estável: se a prioridade muda, muda a classificação, não o ID. **Tam.:** P, M ou G, por comparação. **Crit.:** número de critérios na secção 4.

### 2.1 Estados e transições do equipamento

**Estados:** Disponível · Pedido pendente · Reservado · Em empréstimo · Em atraso · Em manutenção.

| Transição permitida | História |
|---|---|
| Disponível → Pedido pendente | HU-02 |
| Pedido pendente → Reservado (aprovação) | HU-03 |
| Pedido pendente → Disponível (recusa) | HU-03 |
| Reservado → Em empréstimo | HU-04 |
| Em empréstimo → Em atraso | HU-06 |
| Em empréstimo → Disponível | HU-05 |
| Em atraso → Disponível | HU-05 |
| Disponível → Em manutenção | HU-09 |
| Em manutenção → Disponível | HU-09 |

Toda a transição que não está na lista é **proibida** e dá origem a um teste negativo (R1). Exemplos: Disponível → Em empréstimo, devolver um equipamento Disponível, Em manutenção → Pedido pendente ou Reservado, Em empréstimo → Pedido pendente, Reservado → Reservado.

---

## 3. Backlog

| ID | Área | História | Prior. | Tam. | Crit. | Valor e impacto | Estado do equipamento |
|---|---|---|---|---|---|---|---|
| **HU-01** | Catálogo | Como requisitante, quero consultar os equipamentos e kits disponíveis, para saber o que posso pedir. | **Must** | P | 4 | Sem leitura do estado, nenhuma outra história é utilizável. | — |
| **HU-02** | Requisição | Como requisitante, quero submeter uma requisição, para reservar o uso de um equipamento. | **Must** | M | 4 | Primeiro verbo do domínio: sem ela não há o que levantar. | Disponível → Pedido pendente |
| **HU-03** | Requisição | Como técnico de balcão, quero aprovar ou recusar uma requisição pendente, para controlar o que sai. | **Must** | M | 4 | Retira o equipamento de disponível e evita pedidos duplicados. | Pedido pendente → Reservado ou Disponível |
| **HU-04** | Movimento | Como técnico de balcão, quero registar o levantamento de um equipamento reservado, fixando o prazo de devolução, para iniciar o empréstimo. | **Must** | M | 4 | Segundo verbo; cria o prazo de que dependem os atrasos. | Reservado → Em empréstimo |
| **HU-05** | Movimento | Como técnico de balcão, quero registar a devolução, para devolver o equipamento ao estado disponível. | **Must** | M | 5 | Terceiro verbo; fecha o ciclo e fixa os dias de atraso. | Em empréstimo ou Em atraso → Disponível |
| **HU-06** | Atrasos | Como gestor do parque, quero que o sistema identifique as requisições com prazo ultrapassado, para as ver em atraso. | **Must** | M | 4 | Primeira dificuldade do domínio; sem ela, é só um registo. | Em empréstimo → Em atraso |
| **HU-07** | Atrasos | Como gestor do parque, quero que um atraso aplique automaticamente uma penalização, para que a consequência seja igual para todos. | **Must** | M | 5 | Regra mais sensível a valores-limite e a erros de geração. | — |
| **HU-08** | Atrasos | Como requisitante, quero ser impedido de requisitar enquanto tiver penalização ativa, para que a penalização tenha efeito. | **Must** | P | 4 | Sem ela, a penalização existe mas não tem efeito. | Bloqueia Disponível → Pedido pendente |
| **HU-09** | Estado | Como técnico de balcão, quero marcar um equipamento como em manutenção, para o retirar de circulação. | Should | P | 4 | Fecha a máquina de estados; origina testes negativos de R1. | Disponível ↔ Em manutenção |
| **HU-10** | Requisição | Como requisitante, quero consultar as minhas requisições e o seu estado. | Could | P | — | Leitura de dados existentes; sem novas transições. | — |
| **HU-11** | Estado | Como gestor do parque, quero consultar o histórico de requisições de um equipamento. | Could | P | — | Leitura de dados existentes; fora do ciclo de empréstimo. | — |
| **HU-12** | Catálogo | Como gestor do parque, quero criar e editar equipamentos e kits. | Could | M | — | Resolve-se com dados de arranque fictícios. | — |
| **HU-13** | Atrasos | Como gestor do parque, quero anular uma penalização, registando quem e porquê. | Won't | P | — | Vem da mediação de R7; o sistema é coerente sem ela. | — |

---

## 4. Critérios de aceitação

Cobrem as histórias acima da linha de corte (HU-01 a HU-08) e a HU-09, que fecha as transições proibidas. Cada história tem pelo menos um cenário negativo (teste negativo de R1).

**Convenções**
- Formato **Dado / Quando / Então**, com valores observáveis (estado, mensagem, data, registo).
- **[P]** = depende de um parâmetro por fixar em [`riscos.md`](riscos.md) §4: **D** (duração do empréstimo, dias), **K** (dias de bloqueio por dia de atraso), **M** (máximo de requisições em aberto). Hipótese de trabalho: o atraso começa no dia **seguinte** ao dia do prazo.
- **Prazo** = data do levantamento + D.

### HU-01 · Consultar equipamentos disponíveis

1. **Dado** um catálogo com equipamentos em vários estados, **quando** o requisitante consulta a lista, **então** vê apenas os que estão **Disponível**.
2. **Dado** um equipamento Em empréstimo, Em atraso, Pedido pendente ou Reservado, **quando** o requisitante consulta a lista, **então** esse equipamento não aparece.
3. **Dado** um kit com todos os componentes disponíveis, **quando** consulta a lista, **então** o kit aparece como **uma unidade**, não como componentes soltos.
4. **Dado** que não há equipamentos disponíveis, **quando** consulta a lista, **então** vê a lista vazia com uma mensagem, sem erro.

### HU-02 · Submeter uma requisição

1. **Dado** um equipamento Disponível e um requisitante sem penalização, **quando** submete a requisição, **então** é criada em **Pedido pendente** e o equipamento deixa de aparecer como disponível.
2. **Dado** um requisitante com penalização ativa, **quando** tenta submeter, **então** o sistema recusa e indica a data em que a penalização termina (regra da HU-08).
3. **Dado** um equipamento Em empréstimo, Em atraso, Pedido pendente ou Reservado, **quando** o requisitante tenta requisitá-lo, **então** o sistema recusa e o estado do equipamento não muda.
4. **[P]** **Dado** um requisitante com **M** requisições em aberto, **quando** submete mais uma, **então** o sistema recusa; com **M − 1**, aceita.

### HU-03 · Aprovar ou recusar uma requisição

1. **Dado** um Pedido pendente, **quando** o técnico aprova, **então** o equipamento passa a **Reservado** e não pode ser pedido por outro requisitante.
2. **Dado** um Pedido pendente, **quando** o técnico recusa indicando o motivo, **então** o equipamento volta a **Disponível** e o motivo fica registado.
3. **Dado** um Pedido pendente, **quando** o técnico tenta recusar sem motivo, **então** o sistema rejeita e o estado não muda.
4. **Dado** um pedido já aprovado, ou um equipamento que não está em Pedido pendente, **quando** o técnico tenta aprovar ou recusar, **então** o sistema recusa (a transição Reservado → Reservado não existe).

### HU-04 · Registar o levantamento

1. **[P]** **Dado** um equipamento Reservado, **quando** o técnico regista o levantamento, **então** o estado passa a **Em empréstimo** e o prazo fica fixado em data de levantamento + **D**.
2. **Dado** um equipamento Disponível (sem requisição aprovada), **quando** o técnico tenta registar o levantamento, **então** o sistema recusa.
3. **Dado** um equipamento Pedido pendente ou Em manutenção, **quando** o técnico tenta registar o levantamento, **então** o sistema recusa e o estado não muda.
4. **Dado** um equipamento já Em empréstimo, **quando** o técnico tenta registar novo levantamento, **então** o sistema recusa e o prazo original não muda.

### HU-05 · Registar a devolução

1. **Dado** um equipamento Em empréstimo, **quando** o técnico regista a devolução, **então** o estado passa a **Disponível** e a data de devolução fica registada.
2. **Dado** um equipamento Em atraso, **quando** o técnico regista a devolução, **então** o estado passa a **Disponível** e ficam registados os **dias de atraso** (data de devolução − prazo).
3. **Dado** um equipamento Disponível, Reservado ou Em manutenção, **quando** o técnico tenta registar a devolução, **então** o sistema recusa, porque nunca foi levantado.
4. **Dado** um kit, **quando** o técnico regista a devolução, **então** o kit é devolvido **inteiro**; o sistema não permite registar apenas parte dos componentes.
5. **Dado** uma devolução, **quando** o técnico preenche a observação livre, **então** o texto fica guardado com a devolução; a observação é opcional e **não** dispensa a penalização.

### HU-06 · Identificar atrasos

1. **[P]** **Dado** um equipamento Em empréstimo com prazo na data X, **quando** é consultado no dia anterior a X ou no próprio dia X, **então** continua **Em empréstimo**.
2. **[P]** **Dado** o mesmo equipamento, **quando** é consultado no dia seguinte a X, **então** passa a **Em atraso** e aparece na lista de atrasos do gestor.
3. **Dado** a lista de atrasos, **quando** o gestor a consulta, **então** cada linha mostra requisitante, equipamento, prazo e dias de atraso.
4. **Dado** um equipamento Disponível, Reservado ou Em manutenção, **quando** passa a data de qualquer prazo, **então** nunca fica Em atraso; um equipamento devolvido a tempo nunca aparece na lista.

### HU-07 · Aplicar penalização por atraso

1. **[P]** **Dado** uma devolução com **n** dias de atraso (n ≥ 1), **quando** é registada, **então** é criada uma penalização de **n × K** dias de bloqueio ao requisitante.
2. **[P]** **Dado** uma devolução feita no dia do prazo (0 dias de atraso), **quando** é registada, **então** **não** é criada penalização; com 1 dia de atraso, é criada com **K** dias.
3. **Dado** uma devolução em atraso, **quando** o técnico a regista, **então** a penalização é aplicada automaticamente e o atendimento não tem opção para a dispensar.
4. **Dado** uma penalização, **quando** é criada, **então** ficam registados requisitante, requisição, dias de atraso e data de fim, para ser rastreável ao regulamento.
5. **Dado** uma requisição já devolvida, **quando** se tenta registar de novo a devolução, **então** o sistema recusa e não cria segunda penalização.

### HU-08 · Bloquear requisições com penalização ativa

1. **Dado** um requisitante com penalização ativa, **quando** tenta submeter uma requisição, **então** o sistema recusa e indica a data em que a penalização termina.
2. **[P]** **Dado** uma penalização cujo último dia de bloqueio é F, **quando** o requisitante tenta submeter em F, **então** recusa; no dia seguinte a F, aceita.
3. **Dado** um requisitante sem penalização, **quando** submete uma requisição válida, **então** o sistema aceita (o bloqueio não se aplica indevidamente).
4. **Dado** um requisitante penalizado, **quando** outro requisitante submete uma requisição, **então** a do segundo é aceite (a penalização é individual).

### HU-09 · Marcar equipamento em manutenção

1. **Dado** um equipamento Disponível, **quando** o técnico o marca em manutenção, **então** passa a **Em manutenção** e deixa de aparecer na consulta da HU-01.
2. **Dado** um equipamento Em manutenção, **quando** o técnico o devolve ao serviço, **então** passa a **Disponível** e volta a aparecer na consulta.
3. **Dado** um equipamento Em manutenção, **quando** se tenta requisitá-lo, aprová-lo ou levantá-lo, **então** o sistema recusa e o estado não muda.
4. **Dado** um equipamento Pedido pendente, Reservado, Em empréstimo ou Em atraso, **quando** o técnico tenta marcá-lo em manutenção, **então** o sistema recusa (a transição não existe).

---

## 5. Histórias excluídas

Razão: lista de exclusões de [`visao.md`](visao.md).

| ID | História | Exclusão |
|---|---|---|
| HX-01 | Ser avisado antes do prazo de devolução | Integração externa |
| HX-02 | Pagar a penalização | Pagamentos reais |
| HX-03 | Reservar com semanas de antecedência num calendário | Reserva por calendário |
| HX-04 | Aceitar a devolução de um kit incompleto | Devolução parcial de kits |
| HX-05 | Abrir ordens de reparação | Manutenção como processo |

---

## 6. Linha de corte

- **Must (HU-01 a HU-08):** núcleo que tem de funcionar de ponta a ponta.
- **Should (HU-09):** primeira candidata a subir, porque fecha a máquina de estados.
- **Could (HU-10 a HU-12):** entram se o âmbito o permitir. HU-12 resolve-se com dados de arranque fictícios.
- **Won't (HU-13):** adiada por decisão registada em [`stakeholders.md`](stakeholders.md) §4.

Se faltar tempo, corta-se pelos Could, nunca na verificação. Quando a alteração de requisitos chegar, as histórias afetadas identificam-se pelo ID **antes** de alterar código.
