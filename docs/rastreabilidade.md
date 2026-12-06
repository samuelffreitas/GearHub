# Matriz de rastreabilidade

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Entrega:** E2 — Rastreabilidade · 6 de dezembro de 2026

---

## 1. Como ler este documento

Liga cada requisito de [`requisitos.md`](requisitos.md) à história do [`backlog.md`](backlog.md) de onde nasceu e ao caso de uso de [`casos-de-uso.md`](casos-de-uso.md) que o realiza. A cadeia nesta entrega é **história → requisito → caso de uso**; no E3 acrescentam-se as colunas de componente e de caso de teste (ponto 6 da [DoD](dod.md)).

Célula vazia é defeito: requisito sem caso de uso não está pronto.

---

## 2. Requisito → caso de uso

| Requisito | Origem | Realizado em |
|---|---|---|
| **RF01** Consultar equipamentos disponíveis | HU-01 | UC01 |
| **RF02** Submeter uma requisição | HU-02, HU-08 | UC01 |
| **RF03** Aprovar ou recusar uma requisição | HU-03 | UC02 |
| **RF04** Registar o levantamento | HU-04 | UC03 |
| **RF05** Registar a devolução e aplicar penalização | HU-05, HU-07 | UC04 |
| **RF06** Identificar e consultar requisições em atraso | HU-06 | UC05 |
| **RNF01** Tempo de resposta das consultas | HU-01, HU-06 | UC01, UC05 |
| **RNF02** Persistência dos registos | HU-02 a HU-07 | UC01 a UC05 |
| **RNF03** Integridade dos registos | risco **R1** | UC01 a UC05 |
| **RNF04** Controlo de acesso por papel | [`visao.md`](visao.md) §2 | UC01 a UC05 |

Os dez requisitos são Must.

- **RF01 e RF02 no mesmo caso de uso:** a consulta de disponibilidade só existe para escolher o que requisitar (`casos-de-uso.md` §3).
- **RNF03 também no UC05:** o UC05 não é só leitura, escreve a transição Em empréstimo → Em atraso. Se coincidir com a devolução do mesmo empréstimo (UC04), o equipamento tem de ficar Disponível, nunca Em atraso, que é transição proibida a partir de Disponível (`backlog.md` §2.1).

---

## 3. Caso de uso → requisito

| Caso de uso | RF | RNF |
|---|---|---|
| **UC01** Requisitar equipamento | RF01, RF02 | RNF01 a RNF04 |
| **UC02** Decidir requisição | RF03 | RNF02, RNF03, RNF04 |
| **UC03** Registar levantamento | RF04 | RNF02, RNF03, RNF04 |
| **UC04** Registar devolução | RF05 | RNF02, RNF03, RNF04 |
| **UC05** Consultar requisições em atraso | RF06 | RNF01 a RNF04 |

Dez requisitos e cinco casos de uso, sem órfãos nos dois sentidos.

---

## 4. Fora da matriz

| Item | Razão |
|---|---|
| **HU-09** Pôr equipamento em manutenção | Should. A transição Disponível ↔ Em manutenção existe (`backlog.md` §2.1) e o UC03 2d e o UC04 2d recusam-na, mas nenhum ator a provoca. Se entrar: RF07 e UC06. |
| **HU-10 a HU-12** | Could. Linha de corte do `backlog.md` §6. |
| **HU-13** Anular penalização | Won't, por decisão em [`stakeholders.md`](stakeholders.md) §6. |

O RNF03 e o RNF04 não vêm de uma história: vêm do risco R1 e da visão §2, e rastreiam-se até lá.

Os símbolos **D**, **K** e **M** continuam por fixar com o cliente (`riscos.md` §4). Nenhum chega à construção por decidir.

---

## 5. Manutenção

Muda-se o requisito ou o caso de uso, e só depois a linha que os liga. Quem altera fecha a linha no mesmo pull request.

- Requisito novo: linha na secção 2, com origem e caso de uso.
- Caso de uso novo: coluna na secção 3, e requisitos existentes revistos.
- História que sai ou muda de prioridade: linha na secção 4, com o sítio onde a decisão está registada.
- No E3, a secção 2 ganha as colunas **componente** e **caso de teste**.
