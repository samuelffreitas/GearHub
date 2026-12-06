# Registo de riscos

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Versão:** E2 — 6 de dezembro de 2026

## 1. Escalas

|  | Impacto insignificante | Impacto moderado | Impacto catastrófico |
|---|---|---|---|
| **Prob. alta** | Média | Alta | Alta |
| **Prob. média** | Baixa | Média | Alta |
| **Prob. baixa** | Baixa | Baixa | Média |

Riscos de nível **alto** têm mitigação na tabela e na secção 3; os de nível baixo só são monitorizados. **Dono** = papel responsável dentro do grupo.

---

## 2. Registo

| ID | Risco | Tipo | Prob. | Imp. | Nível | Resposta | Dono |
|---|---|---|---|---|---|---|---|
| **R1** | O código de IA aceita transições de estado impossíveis (devolver o que nunca saiu, levantar equipamento em manutenção, requisitar o que está emprestado) | Tecnológico | Alta | Catastrófico | **Alta** | Mitigar: diagrama de estados com as transições proibidas dado à IA; um teste negativo por transição proibida | Resp. de testes |
| **R2** | A IA propõe requisitos ambíguos ou fora do âmbito e entram sem revisão | Requisitos ambíguos | Alta | Moderado | **Alta** | Mitigar: nenhum requisito de IA entra sem reescrita por um elemento do grupo, que pergunta se é verificável por um teste e se está dentro das exclusões de `visao.md` (§3); rejeições registadas com razão | Resp. de requisitos |
| **R3** | Testes pedidos à IA a partir do código confirmam o comportamento implementado, defeitos incluídos | Tecnológico | Média | Catastrófico | **Alta** | Evitar: casos de teste desenhados pelo grupo antes do código; a IA só os traduz para código | Resp. de testes |
| **R4** | Regenerar um ficheiro reescreve código vizinho e introduz regressões, sobretudo na penalização | Tecnológico | Média | Moderado | **Média** | Mitigar: pull request revisto por outro elemento, diff lido, suite completa antes de integrar | Resp. de testes |
| **R5** | Os parâmetros da regra de atraso e penalização chegam por decidir e a IA preenche-os com valores arbitrários | Requisitos ambíguos | Alta | Catastrófico | **Alta** | Evitar: fixar os seis parâmetros (secção 4) com o cliente antes de gerar código; testes de valor-limite | Resp. de requisitos |
| **R6** | A máquina de estados é revista a meio da construção por aparecer um estado novo | Mudança de requisitos | Média | Catastrófico | **Alta** | Mitigar: estados e transições fechados antes da construção; cada história declara o estado de entrada e de saída | Resp. de requisitos |
| **R7** | Conflito técnico × gestor sobre exceções à penalização bloqueia a especificação | Conflito de stakeholders | Média | Moderado | **Média** | Mitigar: mediação registada em `stakeholders.md` (secção 4); não se reabre sem novo registo | Resp. de requisitos |
| **R8** | A ferramenta de IA fica indisponível ou esgota o limite a meio de um sprint | Dependência externa | Média | Insignificante | **Baixa** | Aceitar: usar a ferramenta de contingência do README; a especificação é independente da ferramenta | Resp. de testes |
| **R9** | O Ricardo entrou depois da E1 e não domina decisões já tomadas (estados, exclusões, parâmetros), pelo que pode escrever ou rever código sem esse contexto | Equipa | Média | Moderado | **Média** | Mitigar: ler os documentos da E1 antes do primeiro pull request; primeiro PR revisto com atenção às transições proibidas; trabalho distribuído no README | Todo o grupo |

Nove riscos, cinco (R1 a R5) ligados ao uso de IA.

|  | Insignificante | Moderado | Catastrófico |
|---|---|---|---|
| **Prob. alta** | — | R2 | R1, R5 |
| **Prob. média** | R8 | R4, R7, R9 | R3, R6 |
| **Prob. baixa** | — | — | — |

---

## 3. Mitigação dos riscos de nível alto

A resposta de cada risco está na tabela. Fica aqui só o que a completa:

- **R1.** As listas de transições permitidas e **proibidas** são dadas à IA na íntegra, não resumidas. *Contingência:* se aparecer em execução, bloquear na validação de estado antes de corrigir o resto.
- **R5.** Cada parâmetro decidido gera três testes: véspera do limite, no limite, dia seguinte.
- **R6.** *Contingência:* um estado novo é tratado como alteração de requisitos, com análise de impacto, não como correção local.

---

## 4. Parâmetros a fixar (mitigação de R5)

Dependem do cliente (Gestor do parque / Direção dos serviços). Nenhum chega à construção por decidir. Os critérios de aceitação em [`backlog.md`](backlog.md) usam os símbolos abaixo e estão marcados com **[P]** quando dependem de um deles.

| Parâmetro | Símbolo | A decidir com o cliente |
|---|---|---|
| Duração do empréstimo | **D** | Número de dias; de calendário ou úteis |
| Início do atraso | — | Hipótese de trabalho: atraso só a partir do dia **seguinte** ao dia do prazo |
| Unidade da penalização | **K** | Dias de bloqueio por dia de atraso, ou valor fixo por ocorrência |
| Duração do bloqueio | — | Como se calcula e quando termina (hipótese: o último dia ainda bloqueia) |
| Requisições simultâneas | **M** | Máximo de requisições em aberto por requisitante |
| Atomicidade do kit | — | Confirmar que o kit é devolvido sempre completo |

Se o cliente decidir de outra forma, os critérios marcados **[P]** são reescritos antes de qualquer código.

---

## 5. Monitorização

O registo é revisto no início de cada entrega e de cada iteração, e podem acrescentar-se riscos novos em qualquer revisão.
