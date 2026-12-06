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

### RNF01 · Tempo de resposta das consultas

**Descrição** — As consultas de equipamentos disponíveis e de requisições em atraso devem apresentar o resultado em até **2 segundos em pelo menos 95% dos pedidos**, com **5 utilizadores simultâneos**, num conjunto de dados fictícios com **100 equipamentos/kits e 500 requisições**.
**Fonte** — STK-01 Requisitante e STK-03 Gestor do parque · HU-01 e HU-06
**Prioridade** — Must
**Casos de uso** — UC01 e UC05

**Critérios de aceitação**

- Dado o sistema no ambiente local de demonstração e o conjunto de dados indicado, quando 5 utilizadores executam 20 consultas cada à lista de equipamentos disponíveis, então pelo menos **95 das 100 consultas** apresentam o resultado completo em até **2 segundos**, medidos desde a submissão do pedido até à apresentação do resultado.
- Dadas as mesmas condições, quando se repete a medição para a lista de requisições em atraso com utilizadores identificados como gestores, então pelo menos **95 das 100 consultas** cumprem o mesmo limite. As duas consultas são avaliadas separadamente; respostas de erro não contam como consultas bem-sucedidas.

> Os limites são uma proposta de engenharia para a escala pequena do projeto e para permitir um ensaio local reproduzível; não correspondem a uma medição existente nem a valores impostos pelo docente. O relatório do ensaio regista hardware, sistema operativo, versão da aplicação, dados usados e tempos individuais. Estes números caracterizam o ensaio, não impõem um limite funcional ao catálogo.

---

### RNF02 · Persistência dos registos confirmados

**Descrição** — O sistema deve conservar **100% dos registos cuja conclusão foi confirmada ao utilizador** após um encerramento normal ou uma interrupção do processo da aplicação seguida de novo arranque, mantendo identificadores, associações, datas e valores. A interrupção considerada não inclui destruição do armazenamento.
**Fonte** — STK-03 Gestor do parque · necessidade de não perder devoluções e de manter um estado fiável; HU-02 a HU-07
**Prioridade** — Must
**Casos de uso** — UC01, UC02, UC03, UC04 e UC05

**Critérios de aceitação**

- Dado um conjunto de registos confirmados que inclua uma requisição pendente, uma aprovada, uma recusada com motivo, um empréstimo ativo e uma devolução em atraso com penalização e observação, quando o sistema é encerrado normalmente e reiniciado, então todos os registos conservam os mesmos dados, com **zero perdas, alterações indevidas ou duplicações**.
- Dado o mesmo conjunto, quando o processo da aplicação é interrompido depois da confirmação das operações e reiniciado sem repor os dados de arranque, então a comparação dos registos antes e depois também apresenta **zero perdas, alterações indevidas ou duplicações**.

> A verificação usa a mesma data de referência antes e depois do reinício, para não confundir perda de dados com a atualização legítima de um empréstimo para Em atraso. A inspeção dos dados persistidos pode integrar o procedimento de teste, sem criar um novo caso de uso para os utilizadores.

---

### RNF03 · Integridade em operações concorrentes ou interrompidas

**Descrição** — As operações que alteram requisições, estados dos equipamentos, devoluções e penalizações devem preservar a consistência dos dados. Uma operação deve produzir todas as suas alterações ou nenhuma, e pedidos concorrentes não podem criar duas requisições em aberto para o mesmo equipamento nem duplicar uma devolução ou a respetiva penalização.
**Fonte** — STK-03 Gestor do parque · estado único e fiável definido na visão; HU-02, HU-03, HU-04, HU-05 e HU-07; risco R1
**Prioridade** — Must
**Casos de uso** — UC01, UC02, UC03 e UC04

**Critérios de aceitação**

- Dado um equipamento disponível e dois requisitantes elegíveis, quando ambos submetem uma requisição em simultâneo, então **exatamente uma** é aceite, fica **uma única** requisição em Pedido pendente e o outro pedido é recusado por indisponibilidade. Em **20 repetições**, com dados repostos antes de cada uma, não ocorre nenhuma dupla atribuição.
- Dado um empréstimo em atraso ainda não devolvido, quando dois pedidos de devolução para a mesma requisição são processados em simultâneo, então fica registada **uma única devolução e uma única penalização**; a segunda tentativa é recusada. Em **20 repetições**, não ocorre nenhuma duplicação.
- Dada uma operação de submissão, decisão, levantamento ou devolução, quando se simula uma falha de gravação entre as suas atualizações e antes da confirmação de sucesso, então a operação não é confirmada como concluída e **zero alterações parciais** ficam persistidas. O ensaio cobre cada ponto entre gravações relacionadas existente na implementação; numa devolução em atraso, inclui o registo da devolução, a disponibilidade do equipamento e a penalização.

> Este requisito define o resultado observável; não escolhe uma base de dados nem um mecanismo de implementação. A interrupção após confirmação de sucesso é coberta pelo RNF02.

---

### RNF04 · Controlo de acesso por papel

**Descrição** — O sistema deve autorizar as operações de acordo com o papel associado ao utilizador identificado: o requisitante consulta a disponibilidade e submete requisições em seu nome; o técnico de balcão decide requisições e regista levantamentos e devoluções; o gestor do parque consulta a lista global de atrasos. A verificação das permissões deve ser aplicada pela operação, mesmo quando não é iniciada pelo ecrã habitual.
**Fonte** — Papéis de `visao.md` §2 e STK-01, STK-02 e STK-03 de `stakeholders.md`; atores dos casos de uso
**Prioridade** — Must
**Casos de uso** — UC01, UC02, UC03, UC04 e UC05

**Critérios de aceitação**

- Dados três utilizadores fictícios, um por papel, quando cada um tenta executar os cinco casos de uso, então **100% das combinações sem o papel exigido** são recusadas, sem alterar registos nem apresentar os dados protegidos. As combinações autorizadas são aceites quando também cumprem as pré-condições funcionais. No UC01, a recusa cobre tanto a consulta de disponibilidade como a submissão.
- Dado um requisitante identificado, quando tenta submeter uma requisição em nome de outro requisitante, então o sistema recusa a operação e cria **zero requisições**.
- Dado um utilizador sem o papel necessário ou sem identificação, quando tenta invocar diretamente uma operação protegida por uma entrada exposta pela aplicação, então a operação é recusada em **100% das tentativas**, com os mesmos efeitos da recusa pela interface.

> Usam-se identidades fictícias de teste. A identificação é local ao sistema; não se acrescenta autenticação institucional, integração externa ou um caso de uso de gestão de contas. Para o ensaio, cada identidade tem apenas um dos papéis indicados; não se presume herança de permissões entre eles.
