# Casos de uso

**Domínio:** Empréstimo de equipamentos
**Grupo:** Samuel Freitas, João Oliveira e Ricardo · **Turma:** A
**Versão:** E2 — 6 de dezembro de 2026

Os casos de uso partem das histórias Must do [`backlog.md`](backlog.md) (HU-01 a HU-08) e respeitam o âmbito de [`visao.md`](visao.md).

---

## 1. Atores

| Ator | Stakeholder | Casos de uso |
|---|---|---|
| Requisitante | STK-01 | UC01 |
| Técnico de balcão | STK-02 | UC02, UC03, UC04 |
| Gestor do parque | STK-03 | UC05 |

Não há atores externos: a integração com sistemas externos está fora do âmbito (`visao.md` §3). O sistema não usa `include` nem `extend`, porque nenhum comportamento é partilhado entre casos de uso.

---

## 2. Diagrama

```plantuml
@startuml
left to right direction
actor Requisitante as Req
actor "Técnico de balcão" as Tec
actor "Gestor do parque" as Ges

rectangle GearHub {
  usecase "UC01 Requisitar equipamento" as UC01
  usecase "UC02 Decidir requisição" as UC02
  usecase "UC03 Registar levantamento" as UC03
  usecase "UC04 Registar devolução" as UC04
  usecase "UC05 Consultar requisições em atraso" as UC05
}

Req -- UC01
Tec -- UC02
Tec -- UC03
Tec -- UC04
Ges -- UC05
@enduml
```

Para ver o resultado: extensão PlantUML do VS Code ou o servidor em plantuml.com.

---

## 3. Lista e ligação ao backlog

| UC | Nome | Ator | Histórias | Transição de estado do equipamento |
|---|---|---|---|---|
| UC01 | Requisitar equipamento | Requisitante | HU-01, HU-02, HU-08 | Disponível → Pedido pendente |
| UC02 | Decidir requisição | Técnico de balcão | HU-03 | Pedido pendente → Reservado ou Disponível |
| UC03 | Registar levantamento | Técnico de balcão | HU-04 | Reservado → Em empréstimo |
| UC04 | Registar devolução | Técnico de balcão | HU-05, HU-07 | Em empréstimo ou Em atraso → Disponível |
| UC05 | Consultar requisições em atraso | Gestor do parque | HU-06 | Em empréstimo → Em atraso |

HU-09 (Should) e HU-10 a HU-13 ficam fora dos cinco casos de uso desta iteração. A consulta de equipamentos disponíveis (HU-01) faz parte do fluxo de UC01, porque só serve para requisitar.

---

## 4. Descrições

### UC01 · Requisitar equipamento *(completo)*

| Campo | Conteúdo |
|---|---|
| **Ator principal** | Requisitante |
| **Objetivo** | Reservar o uso de um equipamento ou kit disponível. |
| **Pré-condições** | O requisitante está identificado no sistema (dados fictícios). |
| **Pós-condição (sucesso)** | Existe uma requisição em **Pedido pendente** e o equipamento está em **Pedido pendente**. |
| **Pós-condição (falha)** | Nada muda: nem a requisição, nem o estado do equipamento. |

**Fluxo principal**
1. O requisitante pede a lista de equipamentos e kits disponíveis.
2. O sistema mostra só os equipamentos em estado **Disponível**; um kit aparece como uma unidade.
3. O requisitante escolhe um equipamento ou kit e submete a requisição.
4. O sistema verifica que o requisitante não tem penalização ativa e não atingiu o máximo de requisições em aberto (**M**).
5. O sistema cria a requisição em **Pedido pendente**. O equipamento deixa de aparecer como disponível.

**Fluxos alternativos**
- **2a.** Não há equipamentos disponíveis: o sistema mostra a lista vazia com uma mensagem, sem erro.
- **3a.** O equipamento deixou de estar Disponível entre a consulta e a submissão: o sistema recusa e o estado não muda.
- **4a.** Penalização ativa: o sistema recusa e indica a data em que a penalização termina.
- **4b.** **[P]** O requisitante já tem **M** requisições em aberto: o sistema recusa.

**Critérios de aceitação:** `backlog.md` §4, HU-01 (1–4), HU-02 (1–4) e HU-08 (1–4).

### UC02 · Decidir requisição *(a completar)*

Ator: Técnico de balcão · Histórias: HU-03 · Critérios: `backlog.md` §4, HU-03.
Por escrever: pré-condições, fluxo principal (aprovar), fluxos alternativos (recusar com motivo; recusar sem motivo; requisição que já não está pendente), pós-condições.

### UC03 · Registar levantamento *(a completar)*

Ator: Técnico de balcão · Histórias: HU-04 · Critérios: `backlog.md` §4, HU-04.
Por escrever: pré-condições, fluxo principal (fixar o prazo = data + **D**), fluxos alternativos (equipamento não reservado; já em empréstimo), pós-condições.

### UC04 · Registar devolução *(a completar)*

Ator: Técnico de balcão · Histórias: HU-05, HU-07 · Critérios: `backlog.md` §4, HU-05 e HU-07.
Por escrever: pré-condições, fluxo principal (devolução a tempo), fluxo alternativo da devolução em atraso (dias de atraso, penalização **n × K**, observação livre), outros fluxos alternativos (equipamento nunca levantado; kit), pós-condições.

### UC05 · Consultar requisições em atraso *(a completar)*

Ator: Gestor do parque · Histórias: HU-06 · Critérios: `backlog.md` §4, HU-06.
Por escrever: pré-condições, fluxo principal (lista com requisitante, equipamento, prazo e dias de atraso), fluxos alternativos (sem atrasos), pós-condições.
