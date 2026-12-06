# Matriz de rastreabilidade

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Entrega:** E2 — Rastreabilidade · 6 de dezembro de 2026

---

## 1. Como ler este documento

A matriz liga cada requisito de [`requisitos.md`](requisitos.md) ao caso de uso de [`casos-de-uso.md`](casos-de-uso.md) que o realiza, e cada requisito à história do [`backlog.md`](backlog.md) de onde nasceu. Serve três coisas concretas neste projeto:

- Mostrar que nenhum requisito ficou sem caso de uso e nenhum caso de uso ficou sem requisito. Uma linha vazia é um defeito, não uma omissão de escrita.
- Dar ao programador — pessoa ou IA — o caminho de volta. Quando um critério de aceitação for questionado durante a construção, a matriz diz de que história ele veio e quem o pediu.
- Preparar a extensão do E3. Nesta entrega a cadeia é **história → requisito → caso de uso**; no E3 acrescentam-se as colunas de componente e de caso de teste, como pede o ponto 6 da [DoD](dod.md).

---

## 2. Matriz: história → requisito → caso de uso

| Requisito | Origem no backlog (E1) | Realizado em | Prioridade |
|---|---|---|---|
| **RF01** Consultar equipamentos disponíveis | HU-01 | UC01 | Must |
| **RF02** Submeter uma requisição | HU-02, HU-08 | UC01 | Must |
| **RF03** Aprovar ou recusar uma requisição | HU-03 | UC02 | Must |
| **RF04** Registar o levantamento | HU-04 | UC03 | Must |
| **RF05** Registar a devolução e aplicar penalização | HU-05, HU-07 | UC04 | Must |
| **RF06** Identificar e consultar requisições em atraso | HU-06 | UC05 | Must |
| **RNF01** Tempo de resposta das consultas | HU-01, HU-06 | UC01, UC05 | Must |
| **RNF02** Persistência dos registos | HU-02 a HU-07 | UC01 a UC05 | Must |
| **RNF03** Integridade dos registos | risco **R1** | UC01 a UC04 | Must |
| **RNF04** Controlo de acesso por papel | [`visao.md`](visao.md) §2 | UC01 a UC05 | Must |

O RF01 e o RF02 caem os dois no UC01 porque a consulta de disponibilidade, neste sistema, não é um fim em si: só existe para escolher o que requisitar (`casos-de-uso.md` §3).

O RNF03 não chega ao UC05 por decisão, não por esquecimento: o UC05 só lê e a única escrita que provoca — passar um empréstimo a **Em atraso** — não compete com nenhuma outra operação pelo mesmo registo.

---

## 3. Leitura inversa: por caso de uso

| Caso de uso | Requisitos funcionais | Requisitos não funcionais |
|---|---|---|
| **UC01** Requisitar equipamento | RF01, RF02 | RNF01, RNF02, RNF03, RNF04 |
| **UC02** Decidir requisição | RF03 | RNF02, RNF03, RNF04 |
| **UC03** Registar levantamento | RF04 | RNF02, RNF03, RNF04 |
| **UC04** Registar devolução | RF05 | RNF02, RNF03, RNF04 |
| **UC05** Consultar requisições em atraso | RF06 | RNF01, RNF02, RNF04 |

Os dez requisitos aparecem nesta tabela e os cinco casos de uso aparecem na da secção 2. Não há órfãos em nenhum dos sentidos.

---

## 4. O que fica fora da matriz, e porquê

| Item do E1 | Estado no E2 | Razão |
|---|---|---|
| **HU-09** Pôr equipamento em manutenção | sem requisito e sem caso de uso | Should. A transição Disponível ↔ **Em manutenção** existe na máquina de estados (`backlog.md` §2.1) e os casos de uso já a recusam nos fluxos negativos (UC03 2d, UC04 2d), mas nenhum ator a provoca nesta entrega. Se entrar, abre um RF07 e um UC06. |
| **HU-10 a HU-12** | fora | Could. Linha de corte do `backlog.md` §6. |
| **HU-13** Anular penalização | fora | Won't, por decisão registada em [`stakeholders.md`](stakeholders.md) §6. |

Três requisitos não se rastreiam até uma história, e isso está correto: o **RNF03** vem do risco R1 do [registo de riscos](riscos.md) e o **RNF04** vem da secção 2 da visão. Rastreiam-se para trás até essas fontes, não até ao backlog.

Os símbolos **D**, **K** e **M** que aparecem nos critérios e nos fluxos continuam por fixar com o cliente (`riscos.md` §4). Enquanto assim for, a matriz liga-se a requisitos parametrizados, não a valores — e nenhum deles chega à construção por decidir.

---

## 5. Manutenção

A matriz é o último documento a atualizar numa alteração, e não o primeiro: muda-se o requisito ou o caso de uso, e só depois a linha que os liga. Quem altera é quem fecha a linha, no mesmo pull request.

- Requisito novo: linha nova na secção 2, com origem e caso de uso. Sem caso de uso, o requisito não está pronto.
- Caso de uso novo: coluna da secção 3 preenchida e requisitos existentes revistos.
- História que sai ou muda de prioridade: linha na secção 4, com a decisão e onde está registada.
- No **E3**, a secção 2 ganha as colunas de **componente** e de **caso de teste**, e passa a ser o sítio onde se verifica que todo o requisito tem teste antes de ter código.
