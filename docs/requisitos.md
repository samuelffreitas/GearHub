# Requisitos

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo · **Turma:** A
**Entrega:** E2 — Requisitos · 6 de dezembro de 2026

---

## 1. Como ler este documento

Os requisitos derivam da visão e do backlog do E1 e respeitam a lista de exclusões de [`visao.md`](visao.md). Nenhum requisito entra sem fonte: o campo **Fonte** identifica o stakeholder que o pede e a história do backlog de onde vem. Um requisito sem fonte identificável é invenção e é rejeitado, com registo em [`requisitos-rejeitados.md`](requisitos-rejeitados.md).

- **RF** requisito funcional · **RNF** requisito não funcional.
- Os identificadores são estáveis: se a prioridade mudar, muda a classificação, não o ID.
- A ligação de cada requisito ao caso de uso que o realiza está em [`rastreabilidade.md`](rastreabilidade.md), e só lá, para não haver duas versões da mesma informação.
- Os estados do equipamento usados nos critérios são os da máquina de estados: **Disponível**, **Pedido pendente**, **Reservado**, **Em empréstimo**, **Em atraso** e **Em manutenção**.

**Repartição dos identificadores:** RF01 e RF02 (Samuel) · RF03 e RF04 (João) · RF05 e RF06 (Ricardo) · RNF01 a RNF04 (Ricardo).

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

> A terceira condição existe porque a devolução parcial de kits está fora do âmbito (`visao.md` §3): se o kit aparecesse aos pedaços na consulta, o requisitante poderia pedir meio kit.

---

### RF02 · Submeter uma requisição

**Descrição** — O sistema deve permitir ao requisitante submeter uma requisição de um equipamento disponível, criando-a em estado Pedido pendente, e deve recusar a submissão quando o requisitante tem penalização ativa ou o equipamento não está disponível.
**Fonte** — STK-01 Requisitante e STK-03 Gestor do parque · histórias HU-02 e HU-08 do backlog
**Prioridade** — Must

**Critérios de aceitação**

- Dado um equipamento em estado **Disponível** e um requisitante sem penalização ativa, quando submete uma requisição, então ela é criada em estado **Pedido pendente** e o equipamento deixa de aparecer como disponível para novos pedidos.
- Dado um requisitante com **penalização ativa**, quando tenta submeter uma requisição, então o sistema recusa e indica a data em que a penalização termina.
- Dado um equipamento em estado **Em manutenção**, quando o requisitante tenta requisitá-lo, então o sistema recusa, porque a transição Em manutenção → Pedido pendente não existe.

> O segundo critério é o que torna a penalização observável: sem ele, a penalização fica registada mas não produz efeito nenhum (história HU-08). A data que o sistema indica depende da **duração do bloqueio**, um dos seis parâmetros ainda por fixar com o cliente (`riscos.md` §4, risco R5) — o requisito fixa o comportamento, não o valor.

---

### RF03 e RF04 · a preencher pelo João

### RF05 e RF06 · a preencher pelo Ricardo

---

## 3. Requisitos não funcionais

### RNF01 a RNF04 · a preencher pelo Ricardo

Cada um com métrica: um requisito não funcional sem número não é verificável.
