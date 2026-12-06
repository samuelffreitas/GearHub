# Requisitos rejeitados ou reescritos

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Entrega:** E2 — Requisitos rejeitados · 6 de dezembro de 2026
**Ferramenta de IA:** Codex

---

1. **Contexto.** O GearHub gere empréstimos, devoluções e atrasos. Usámos o [backlog](backlog.md) e a [secção 3 da visão](visao.md#3-fora-do-âmbito) para verificar o que cabe no projeto.
2. **Gerar.** Reunimos cinco propostas do Codex sobre permissões, avisos, devoluções e atrasos. A IA-01 vem do critério original do RNF04 (commit `88a2624`).
3. **Criticar.** Comparámos cada proposta com a visão e o backlog e verificámos se dava para a testar.
4. **Decidir.** A tabela regista duas rejeições e três reescritas propostas.

| ID | Texto original da IA | Decisão | Razão | Versão final |
|---|---|---|---|---|
| IA-01 | Dados três utilizadores fictícios, um por papel, quando cada um tenta executar os cinco casos de uso, então **100% das combinações sem o papel exigido** são recusadas, sem alterar registos nem apresentar os dados protegidos. As combinações autorizadas são aceites quando também cumprem as pré-condições funcionais. No UC01, a recusa cobre tanto a consulta de disponibilidade como a submissão. | Reescrito | **Errado.** A visão não restringe a consulta de disponibilidade ao requisitante. | RNF04: restringir as operações de cada papel sem proibir a consulta de disponibilidade aos outros papéis. |
| IA-02 | Enviar um email ao requisitante 24 horas antes do prazo de devolução. | Rejeitado | **Fora do âmbito.** A visão exclui avisos de prazo e integração com email. | — |
| IA-03 | Permitir devolver componentes de um kit separadamente, mantendo os restantes em empréstimo. | Rejeitado | **Fora do âmbito.** A visão exclui devoluções parciais. O kit é devolvido inteiro (HU-05). | — |
| IA-04 | Manter a lista de requisições em atraso atualizada em tempo real. | Reescrito | **Ambíguo.** «Em tempo real» não diz quando a lista é atualizada. | RF06: ao consultar a lista, o gestor vê os empréstimos ainda não devolvidos cujo prazo já passou (HU-06). |
| IA-05 | Aplicar a penalização assim que um atraso é identificado na consulta do gestor. | Reescrito | **Errado.** A consulta identifica atrasos. A penalização é aplicada na devolução (HU-06 e HU-07). | RF05: ao registar uma devolução com n dias de atraso, o sistema aplica uma única penalização de n × K dias de bloqueio. |
