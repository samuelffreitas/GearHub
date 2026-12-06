# Modelo de processo

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Versão:** E2 — 6 de dezembro de 2026

---

## 1. Modelo escolhido: iterativo e incremental

O desenvolvimento faz-se em mini-ciclos (planeamento, análise, design, desenvolvimento e teste), cada um com uma versão parcial do sistema a funcionar. Duas iterações:

| Iteração | Quando | Natureza | O que produz |
|---|---|---|---|
| **1** | A partir de 11 de janeiro, até à alteração de requisitos | **Incremental**: acrescenta partes | Versão 1: ciclo requisição → levantamento → devolução de ponta a ponta, com atraso e penalização |
| **2** | Da alteração de requisitos até 22 de janeiro | **Iterativo**: repete e melhora | Versão 2: o sistema revisto para absorver a alteração, com testes de regressão a passar |

---

## 2. Calendário

| Entrega / marco | Data |
|---|---|
| E1 — Visão e plano (entregue) | 22 de novembro de 2026 |
| **E2** — Requisitos, critérios de aceitação e rastreabilidade | **6 de dezembro de 2026** |
| **E3** — Arquitetura, diagramas e plano de testes | **10 de janeiro de 2027** |
| **Iteração 1** | **a partir de 11 de janeiro de 2027** |
| Alteração de requisitos (início da iteração 2) | Data a confirmar em aula |
| **E4** — Versão final, testes de regressão e registo de defeitos | **22 de janeiro de 2027** |

---

## 3. Porquê este modelo

| Fator | Situação | Implicação |
|---|---|---|
| **Estabilidade dos requisitos** | Baixa: está garantida uma alteração de requisitos a meio da construção. Parte da regra de penalização só se fixa bem sobre software a funcionar. | Exclui modelos que fechem a especificação ao arranque do código. |
| **Risco** | Concentrado na verificação do código gerado por IA (R1, R3, R4, R6): transições indevidas, limites errados, regressões. | Favorece ciclos curtos, cada um fechado por testes. |
| **Disponibilidade do cliente** | Limitada a um momento único e datado (a alteração de requisitos). | Limita as iterações a duas, com a fronteira nesse momento. |

Cuidado: sem atenção à arquitetura, a estrutura degrada-se a cada incremento. Por isso fecha antes da construção (E3).

---

## 4. Alternativas rejeitadas

| Modelo | Porque foi rejeitado |
|---|---|
| **Cascata / cascata revista** | Acomoda mal alterações depois de arrancar, e a alteração aqui é certa. A realimentação ajuda, mas mantém uma única passagem pelas fases, sem versões parciais. |
| **Espiral** | Demasiada estrutura para 3 a 5 casos de uso: a análise de risco formal em cada volta gastaria o tempo da verificação. Exige equipas com experiência em gestão de risco. |
| **Evolutivo exploratório** | Parte de especificação resumida. Aqui tem de ser detalhada, porque é o contexto dado à IA, e a rastreabilidade exige visibilidade. |
| **Prototipagem** | Serve para requisitos mal compreendidos. Aqui o problema é de verificação, não de descoberta. |
| **RAD** | Exige utilizadores disponíveis e equipa experiente, que não existem. A pressa prejudica a documentação, que é o produto avaliado. |

**Dos métodos ágeis retêm-se:** o Product Backlog e o Product Goal ([`backlog.md`](backlog.md)) e a Definition of Done ([`dod.md`](dod.md)). Os eventos do Scrum não se aplicam (sem cliente para a Sprint Review). Do XP retêm-se os testes antes do código (resposta a R3) e o par humano–IA, em que a ferramenta escreve e um elemento do grupo revê e decide (resposta a R1 e R4).

---

## 5. Como se concretiza

**Antes da construção** (uma vez, sem código): visão e plano, requisitos com critérios de aceitação, arquitetura e plano de testes.

**Em cada iteração:**
1. **Planeamento:** escolher as histórias por prioridade.
2. **Análise:** confirmar os critérios de aceitação.
3. **Design:** ver se a história cabe na arquitetura; se não, rever a arquitetura antes de gerar código.
4. **Desenvolvimento:** gerar código com a IA, tendo como contexto requisitos, diagramas e testes já escritos.
5. **Teste:** correr os testes desenhados antes do código. A história só está concluída quando passam.

**Regras permanentes:**
- Os testes desenham-se a partir dos requisitos antes do código. À IA não se pede o que testar.
- Todo o código entra por pull request revisto por outro elemento do grupo (ver README).
- A rastreabilidade requisito → design → código → teste atualiza-se no momento da alteração.
- O que a ferramenta produz e o grupo entrega é do grupo.

**Transição entre iterações:** a iteração 1 fecha com o sistema a funcionar e os testes a passar. A iteração 2 abre com a análise de impacto da alteração (requisitos, design e testes afetados) **antes** de alterar código, e fecha com os testes de regressão a passar.

---

## 6. Limitações assumidas

1. **Sem cliente em cada ciclo:** mitigado com duas iterações, alinhadas com a única entrada externa de requisitos.
2. **Prazo fixo, âmbito variável:** se faltar tempo, corta-se pela prioridade, nunca pela verificação.
3. **Degradação da estrutura:** mitigada com a arquitetura fixada antes e a verificação, em cada história, de que cabe no design.
