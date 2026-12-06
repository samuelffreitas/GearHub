# Visão do sistema

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo Lima · **Turma:** A
**Versão:** E2 — 6 de dezembro de 2026

> Todos os dados de utilizadores, equipamentos e requisições usados em exemplos, testes e demonstrações são fictícios.

---

## 1. Problema

O empréstimo de portáteis e kits é gerido fora de qualquer sistema: pedido ao balcão, registo em papel ou folha de cálculo, estado real conhecido só por quem está de serviço. Daí resultam três falhas, que o sistema existe para eliminar:

1. **Estado não fiável.** Não se sabe se um equipamento está disponível, reservado, emprestado, em atraso ou em manutenção.
2. **Atrasos não detetados.** Só se nota quando alguém precisa do equipamento. "Em atraso" não existe como estado.
3. **Penalizações inconsistentes.** Sem regra escrita nem registo, a consequência depende de quem atende.

---

## 2. Utilizadores

| Utilizador | O que faz no sistema |
|---|---|
| **Requisitante** (aluno ou docente) | Consulta o disponível, submete requisições, levanta e devolve, vê as suas requisições e penalização. |
| **Técnico de balcão** | Aprova ou recusa, confirma o levantamento (fixa o prazo), regista a devolução, marca manutenção. |
| **Gestor do parque** | Mantém o catálogo, vê o histórico de cada equipamento e as requisições em atraso. |

---

## 3. Fora do âmbito

Qualquer proposta nestes termos é rejeitada por referência a esta secção, venha de um elemento do grupo ou de uma ferramenta de IA.

| Fora do âmbito | Fronteira |
|---|---|
| Pagamentos reais | A penalização só impede novas requisições. Sem cobrança, banco ou dívida. |
| Compras e inventário patrimonial | O catálogo é dado. Sem aquisições, abates ou contabilidade. |
| Integração externa | Sem autenticação institucional, calendário académico, email ou SMS. Sem avisos de prazo. |
| Manutenção como processo | Só existe o estado "em manutenção". Sem ordens de reparação, custos ou fornecedores. |
| Reserva por calendário | Levantamento imediato ou data única. Sem agenda nem conflitos de horário. |
| Devolução parcial de kits | O kit é indivisível: devolve-se inteiro ou fica por devolver. |
| Móvel, códigos de barras, interface elaborada | A interface é a mínima para executar os casos de uso. |
| Dados pessoais reais | Nenhum nome, email ou número de aluno real no sistema nem nos prompts de IA. |

---

## 4. Documentos relacionados

[`stakeholders.md`](stakeholders.md) · [`riscos.md`](riscos.md) · [`processo.md`](processo.md) · [`backlog.md`](backlog.md) · [`dod.md`](dod.md)
