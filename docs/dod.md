# Definition of Done

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Versão:** E2 — 6 de dezembro de 2026

---

## 1. A regra

Uma história só está concluída quando cumpre **todos** os critérios abaixo. Enquanto faltar um, fica em curso, qualquer que seja a percentagem de código escrito.

## 2. Critérios

| # | Critério | Risco / razão |
|---|---|---|
| **1** | Os critérios de aceitação da história ([`backlog.md`](backlog.md) §4) estão verificados, um a um. | Distingue "feito" de "parece feito". |
| **2** | Os casos de teste foram desenhados a partir dos requisitos **antes** do código, estão escritos e passam. | **R3** |
| **3** | A suite completa corre sem falhas, não só os testes da história. | **R4** |
| **4** | Todo o código gerado por IA foi lido e revisto por um elemento do grupo. | **R1, R3** |
| **5** | O código entrou por pull request aprovado por **outro** elemento do grupo, com o diff lido. | **R4**, enunciado |
| **6** | A história declara o estado de entrada e de saída do equipamento, e nenhuma transição proibida passa a ser possível. | **R1, R6** |
| **7** | A rastreabilidade requisito → design → código → teste está atualizada. | Atualiza-se no momento da alteração. |
| **8** | Os defeitos encontrados no código gerado estão no registo de defeitos (falta, erro ou falha), com a forma de deteção e a correção. | Entregável da E4 |
| **9** | Nenhum dado pessoal real nem segredo entrou no código, nos testes ou nos prompts. | Enunciado, `visao.md` |

## 3. Âmbito

A Definition of Done aplica-se a todas as histórias, sem exceção, e não se negoceia história a história. É revista na retrospetiva de cada iteração. Um critério só se retira por decisão registada do grupo; podem acrescentar-se critérios a qualquer momento.
