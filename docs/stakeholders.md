# Análise de stakeholders

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Versão:** E2 — 6 de dezembro de 2026

> Os stakeholders são fictícios. Nenhum corresponde a uma pessoa real.

---

## 1. Identificação e classificação

Critério: quem **usa, paga, gere, mantém ou é afetado** pelo sistema.

| ID | Stakeholder | Categoria | Relação | Posição | Influência | Interesse | Função |
|---|---|---|---|---|---|---|---|
| STK-01 | Requisitante | Utilizador final | Usa | Interno | Baixa | Direto | Negócio |
| STK-02 | Técnico de balcão | Utilizador final | Usa | Interno | Média | Direto | Suporte |
| STK-03 | Gestor do parque | Cliente | Gere | Interno | Alta | Direto | Negócio |
| STK-04 | Direção dos serviços | Patrocinador | Paga | Interno | Alta | Indireto | Negócio |
| STK-05 | Assistência técnica contratada | Manutenção | Mantém | Externo | Baixa | Indireto | Suporte |
| STK-06 | Conselho pedagógico | Externo | É afetado | Interno | Alta | Indireto | Legal |
| STK-07 | Equipa de desenvolvimento | Desenvolvimento | Constrói | Externo | Média | Direto | Técnica |

Interesse **direto** = impacto operacional; **indireto** = impacto estratégico ou normativo.

---

## 2. Matriz poder–interesse

|  | **Interesse baixo** | **Interesse alto** |
|---|---|---|
| **Poder alto** | **Manter satisfeito:** STK-04, STK-06 | **Gerir de perto:** STK-03 |
| **Poder baixo** | **Monitorizar:** STK-05 | **Manter informado:** STK-01, STK-02, STK-07 |

Influência média conta como poder baixo: o técnico de balcão e a equipa de desenvolvimento influenciam o *como*, não o *se* nem a política de penalização.

---

## 3. Necessidades e restrições

| ID | Necessidades (explícitas e implícitas) | Restrição que impõe |
|---|---|---|
| STK-01 | Ver o disponível, requisitar sem processo moroso, conhecer prazo e penalização. Penalização igual para todos. | Não aceita ser penalizado sem saber porquê. |
| STK-02 | Registar levantamentos e devoluções em poucos passos; ver o estado no atendimento; retirar equipamento avariado sem autorização. Não decidir sozinho os casos duvidosos. | O registo tem de ser mais rápido do que o papel. |
| STK-03 | Estado real e único de cada equipamento; lista de atrasos sem a construir à mão; histórico de uso. Nunca perder uma devolução. | Equipamento em manutenção nunca é emprestado. |
| STK-04 | Menos perdas e atrasos; penalização uniforme e justificável; ajustar prazos e valores sem reescrever o sistema. | A regra segue o regulamento aprovado. |
| STK-05 | Saber que equipamento está avariado e desde quando; recebê-lo sem requisição aberta. | Equipamento em manutenção fica indisponível até ela o devolver. |
| STK-06 | Penalizações rastreáveis até ao regulamento; registo suficiente para instruir reclamações. | A regra não muda sem aprovação. |
| STK-07 | Âmbito de 3 a 5 casos de uso; requisitos verificáveis; rastreabilidade; código de IA tratado como suspeito até verificado. | Nada está concluído sem passar nos testes desenhados a partir dos requisitos. |

---

## 4. Conflito previsível (risco R7)

**STK-02 × STK-03.** O técnico quer aceitar devoluções em atraso sem penalização quando a justificação lhe parece razoável. O gestor quer a regra sem exceções, porque a uniformidade dá efeito dissuasor e lhe permite justificar decisões à direção e ao conselho. Os objetivos são incompatíveis.

**Mediação da equipa.**
- A penalização é aplicada automaticamente, sem exceção no atendimento.
- O técnico regista a devolução com um campo de **observação livre**.
- O gestor pode **anular a penalização a posteriori**, com registo de quem e porquê.

Consequência no âmbito: a anulação (HU-13) entra no backlog como Won't. Enquanto não existir, a penalização é irreversível no sistema. A decisão não se reabre sem novo registo.

---

## 5. Comunicação

| ID | Canal | Frequência |
|---|---|---|
| STK-01 | Sessões de teste de aceitação | A cada incremento |
| STK-02 | Reuniões curtas no local e testes de usabilidade | Semanal |
| STK-03 | Reunião de acompanhamento e demonstração | Semanal |
| STK-04 | Relatório de progresso | Fim de cada iteração |
| STK-05 | Email e documentação | Quando necessário |
| STK-06 | Documento formal com a regra de penalização | Uma vez, antes da entrada em serviço |
| STK-07 | Reuniões técnicas e revisão de pull requests | Diária |

Este registo é revisto no início de cada entrega e quando a alteração de requisitos chegar.
