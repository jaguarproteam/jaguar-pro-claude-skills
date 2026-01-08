# Regras de Conexão BPMN 2.0

Regras de validação para conexões entre elementos conforme **ISO/IEC 19510:2013**.

---

## 1. REGRAS GERAIS

### 1.1 Sequence Flow

| Regra | Descrição |
|-------|-----------|
| **SF-001** | Sequence Flow conecta apenas elementos no **mesmo Pool** |
| **SF-002** | Não pode cruzar fronteiras de Pool |
| **SF-003** | Pode cruzar fronteiras de Lane (mesmo Pool) |
| **SF-004** | Deve ter exatamente um sourceRef e um targetRef |
| **SF-005** | Não pode conectar a si mesmo (loops diretos são inválidos) |

### 1.2 Message Flow

| Regra | Descrição |
|-------|-----------|
| **MF-001** | Message Flow conecta apenas elementos em **Pools diferentes** |
| **MF-002** | Não pode conectar elementos no mesmo Pool |
| **MF-003** | Pode conectar ao Pool (black box) ou a elemento específico |
| **MF-004** | Não pode conectar Gateways |

### 1.3 Association

| Regra | Descrição |
|-------|-----------|
| **AS-001** | Association conecta artefatos a elementos de fluxo |
| **AS-002** | Não afeta a execução do processo |
| **AS-003** | Data Association tem regras específicas para I/O |

---

## 2. REGRAS POR ELEMENTO DE ORIGEM

### 2.1 Start Event (Evento de Início)

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ❌ NÃO | START-001: Start Event não pode ter entrada |
| **Outgoing Sequence Flow** | ✅ SIM | START-002: Deve ter exatamente 1 saída |
| **Incoming Message Flow** | ✅ SIM* | START-003: Apenas Message Start Event |
| **Outgoing Message Flow** | ❌ NÃO | START-004: Start não envia mensagens |

```
VÁLIDO:                    INVÁLIDO:
○──▶ Task                  Task ──▶ ○
                           (Start não pode receber sequence flow)
```

### 2.2 End Event (Evento de Fim)

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ✅ SIM | END-001: Deve ter pelo menos 1 entrada |
| **Outgoing Sequence Flow** | ❌ NÃO | END-002: End Event não pode ter saída |
| **Incoming Message Flow** | ❌ NÃO | END-003: End não recebe mensagens |
| **Outgoing Message Flow** | ✅ SIM* | END-004: Apenas Message End Event |

```
VÁLIDO:                    INVÁLIDO:
Task ──▶ ●                 ● ──▶ Task
                           (End não pode ter sequence flow de saída)
```

### 2.3 Intermediate Event

#### Catching (Captura)

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ✅ SIM | INT-001: Deve ter entrada |
| **Outgoing Sequence Flow** | ✅ SIM | INT-002: Deve ter saída |
| **Incoming Message Flow** | ✅ SIM* | INT-003: Apenas Message Catching |

#### Throwing (Lançamento)

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ✅ SIM | INT-004: Deve ter entrada |
| **Outgoing Sequence Flow** | ✅ SIM | INT-005: Deve ter saída |
| **Outgoing Message Flow** | ✅ SIM* | INT-006: Apenas Message Throwing |

#### Boundary Event

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ❌ NÃO | BOUND-001: Boundary não recebe sequence flow |
| **Outgoing Sequence Flow** | ✅ SIM | BOUND-002: Deve ter exatamente 1 saída |
| **attachedToRef** | ✅ OBRIGATÓRIO | BOUND-003: Deve estar anexado a uma atividade |

```
VÁLIDO:                         INVÁLIDO:
┌─────────┐                     ┌─────────┐
│  Task   │                     │  Task   │
│      ◎──┼──▶                  │         │
└─────────┘                     └────◎────┘
                                     │
                                     ▼
                                (Boundary dentro da task é inválido)
```

---

### 2.4 Tasks (Tarefas)

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ✅ SIM | TASK-001: Pode ter 0 ou mais entradas |
| **Outgoing Sequence Flow** | ✅ SIM | TASK-002: Pode ter 0 ou mais saídas |
| **Incoming Message Flow** | ✅ SIM | TASK-003: Pode receber mensagens |
| **Outgoing Message Flow** | ✅ SIM | TASK-004: Pode enviar mensagens |
| **Boundary Event** | ✅ SIM | TASK-005: Pode ter boundary events anexados |

```
Múltiplas entradas (merge implícito):
     ──▶ ┌──────┐
         │ Task │ ──▶
     ──▶ └──────┘

Múltiplas saídas (split implícito - NÃO RECOMENDADO):
         ┌──────┐ ──▶
     ──▶ │ Task │
         └──────┘ ──▶
```

**Recomendação:** Use gateways explícitos para splits e merges.

---

### 2.5 Sub-Process

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ✅ SIM | SUB-001: Pode ter entradas |
| **Outgoing Sequence Flow** | ✅ SIM | SUB-002: Pode ter saídas |
| **Boundary Event** | ✅ SIM | SUB-003: Pode ter boundary events |
| **Internal Start Event** | ✅ OBRIGATÓRIO | SUB-004: Deve ter Start Event interno |
| **Internal End Event** | ✅ RECOMENDADO | SUB-005: Deve ter End Event interno |

#### Event Sub-Process

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ❌ NÃO | ESUB-001: Não pode ter entrada externa |
| **Outgoing Sequence Flow** | ❌ NÃO | ESUB-002: Não pode ter saída externa |
| **Internal Start Event** | ✅ COM TRIGGER | ESUB-003: Start deve ter trigger (Message, Timer, etc.) |

```
Event Sub-Process (isolado do fluxo principal):
┌─────────────────────────────────────┐
│  Process                            │
│                                     │
│  ○──▶ Task ──▶ ●                   │
│                                     │
│  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐           │
│  │ ◎──▶ Handle ──▶ ●   │           │
│  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘           │
│  (Event Sub-Process - sem conexão)  │
└─────────────────────────────────────┘
```

---

### 2.6 Gateways

#### Regras Gerais

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Incoming Sequence Flow** | ✅ SIM | GW-001: Deve ter pelo menos 1 entrada |
| **Outgoing Sequence Flow** | ✅ SIM | GW-002: Deve ter pelo menos 1 saída |
| **Message Flow** | ❌ NÃO | GW-003: Gateways não participam de message flow |

#### Exclusive Gateway (XOR)

| Comportamento | Entradas | Saídas | Regra |
|---------------|----------|--------|-------|
| **Divergência** | 1 | 2+ | XOR-001: Uma entrada, múltiplas saídas |
| **Convergência** | 2+ | 1 | XOR-002: Múltiplas entradas, uma saída |
| **Misto** | ❌ | ❌ | XOR-003: Evitar (use dois gateways) |

```
Divergência (split):           Convergência (merge):
      ──▶ A                         A ──▶
  ──▶ ◇                                  ◇ ──▶
      ──▶ B                         B ──▶
```

**XOR-004:** Fluxos de saída devem ter condições mutuamente exclusivas ou default.

#### Inclusive Gateway (OR)

| Comportamento | Regra |
|---------------|-------|
| **Divergência** | OR-001: Um ou mais caminhos ativados baseado em condições |
| **Convergência** | OR-002: Aguarda TODOS os caminhos ativos |

**OR-003:** Deve ter fluxo default ou garantir pelo menos uma condição verdadeira.

#### Parallel Gateway (AND)

| Comportamento | Regra |
|---------------|-------|
| **Divergência** | AND-001: TODOS os caminhos são ativados |
| **Convergência** | AND-002: Aguarda TODOS os caminhos |

**AND-003:** Não usar condições nos fluxos de saída (todas são seguidas).

```
VÁLIDO:                        INVÁLIDO:
      ──▶ A                          ──▶ A [cond1]
  ──▶ +                          ──▶ +
      ──▶ B                          ──▶ B [cond2]
(Parallel sem condições)        (Parallel com condições)
```

#### Event-Based Gateway

⚠️ **REGRA CRÍTICA - ERRO MAIS COMUM EM MODELAGEM BPMN** ⚠️

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Outgoing** | ✅ APENAS EVENTOS | EBG-001: **DEVE** conectar SOMENTE a Intermediate Catch Events |
| **Tipos de Evento** | Message, Timer, Signal, Conditional | EBG-002: Receive Task também é permitido (ÚNICO tipo de Task) |
| **Tasks regulares** | ❌ **PROIBIDO** | EBG-003: **NUNCA** conectar a User Task, Service Task, Manual Task, etc. |

##### ⛔ ERRO FATAL: Event-Based Gateway → Task

```
⛔ ERRADO (INVÁLIDO - viola ISO BPMN 2.0):
      ──▶ [User Task: Aprovar] ──▶
  ──▶ ◇
      ──▶ [User Task: Rejeitar] ──▶

Por quê está errado?
- Event-Based Gateway implementa o padrão "Deferred Choice" (WCP16)
- Ele ESPERA por eventos externos, não EXECUTA atividades
- Tasks são atividades executadas, não eventos capturados
```

##### ✅ CORRETO: Event-Based Gateway → Intermediate Catch Events

```
✅ CERTO (VÁLIDO - conforme ISO BPMN 2.0):
      ──▶ ◎ (Message: Aprovado) ──▶ [Task: Processar Aprovação]
  ──▶ ◇
      ──▶ ◎ (Message: Recusado) ──▶ [Task: Processar Recusa]
      ──▶ ◎ (Timer: 7 dias)     ──▶ [Task: Escalar]

Por quê está certo?
- Gateway AGUARDA qual evento ocorrerá primeiro
- Eventos são capturados (catching), não executados
- Após o evento, ENTÃO a Task é executada
```

##### 📋 Elementos permitidos após Event-Based Gateway:

| Elemento | Permitido | Exemplo |
|----------|-----------|---------|
| Intermediate Message Catch Event | ✅ SIM | Aguardar resposta do cliente |
| Intermediate Timer Catch Event | ✅ SIM | Timeout de 7 dias |
| Intermediate Signal Catch Event | ✅ SIM | Aguardar sinal do sistema |
| Intermediate Conditional Catch Event | ✅ SIM | Aguardar condição de negócio |
| **Receive Task** | ✅ SIM | Única Task permitida (aguarda mensagem) |
| User Task | ❌ **NÃO** | Usar Message Event + User Task |
| Service Task | ❌ **NÃO** | Usar Message Event + Service Task |
| Manual Task | ❌ **NÃO** | Usar Message Event + Manual Task |
| Send Task | ❌ **NÃO** | Envio não é captura |
| Script Task | ❌ **NÃO** | Execução não é captura |

##### 🔄 Como corrigir se precisar de "decisão baseada em resposta":

**Cenário:** "Aguardar se cliente aprova ou rejeita"

```
ERRADO:
○──▶ [Enviar proposta] ──▶ ◇ ──▶ [Aprovar] ou [Rejeitar]

CERTO:
○──▶ [Enviar proposta] ──▶ ◇ ──▶ ◎ (Msg: Aprovação) ──▶ [Processar aprovação]
                              └──▶ ◎ (Msg: Rejeição) ──▶ [Processar rejeição]
                              └──▶ ◎ (Timer: 7d)     ──▶ [Escalar falta resposta]
```

##### 🤔 Quando usar Event-Based Gateway vs Exclusive Gateway:

| Situação | Use |
|----------|-----|
| Decisão baseada em dados já disponíveis | **Exclusive Gateway (XOR)** |
| Decisão baseada em qual evento ocorrerá primeiro | **Event-Based Gateway** |
| "Se valor > 1000, então..." | **Exclusive Gateway** |
| "Aguardar resposta ou timeout" | **Event-Based Gateway** |

---

### 2.7 Pools e Lanes

| Conexão | Permitido | Regra |
|---------|-----------|-------|
| **Sequence Flow entre Pools** | ❌ NÃO | POOL-001: Use Message Flow |
| **Sequence Flow entre Lanes** | ✅ SIM | POOL-002: Mesmo Pool |
| **Message Flow entre Pools** | ✅ SIM | POOL-003: Comunicação entre participantes |
| **Message Flow dentro de Pool** | ❌ NÃO | POOL-004: Use Sequence Flow |

```
VÁLIDO:
┌─────────────────┐
│  Pool A         │
│  Task ─○─ ─ ─ ─ ┼ ─ ─▷  (Message Flow para Pool B)
└─────────────────┘

┌─────────────────┐
│  Pool B         │
│  ◁─ ─ ─ ─ ─Task │
└─────────────────┘

INVÁLIDO:
┌─────────────────┐
│  Pool A         │
│  Task ━━━━━━━━━━┿━━▶  (Sequence Flow para Pool B)
└─────────────────┘     ERRO!
```

---

## 3. MATRIZ DE CONECTIVIDADE

### 3.1 Sequence Flow - Origens Válidas

| De \ Para | Start | Inter. Catch | Inter. Throw | End | Task | Sub-Proc | Gateway |
|-----------|-------|--------------|--------------|-----|------|----------|---------|
| **Start** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Inter. Catch** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Inter. Throw** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **End** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Task** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Sub-Process** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Gateway** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

### 3.2 Message Flow - Origens Válidas

| De \ Para | Pool | Start (Msg) | Inter. Catch (Msg) | End (Msg) | Inter. Throw (Msg) | Task |
|-----------|------|-------------|--------------------|-----------|--------------------|------|
| **Pool** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| **Task** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| **Inter. Throw (Msg)** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| **End (Msg)** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |

---

## 4. REGRAS DE FLUXO

### 4.1 Início e Fim do Processo

| Regra | Descrição |
|-------|-----------|
| **FLOW-001** | Todo processo deve ter pelo menos um Start Event |
| **FLOW-002** | Todo processo deve ter pelo menos um End Event |
| **FLOW-003** | Todos os caminhos devem terminar em End Event |
| **FLOW-004** | Não pode haver elementos desconectados |

### 4.2 Regras de Split e Merge

| Regra | Descrição |
|-------|-----------|
| **SPLIT-001** | Cada split deve ter merge correspondente |
| **SPLIT-002** | Tipo de merge deve corresponder ao split (AND-AND, XOR-XOR) |
| **SPLIT-003** | Parallel split deve ter parallel merge |

```
VÁLIDO:
    ──▶ A ──▶
+ ─             ─ + ──▶
    ──▶ B ──▶
(Parallel split com parallel merge)

INVÁLIDO:
    ──▶ A ──▶
+ ─             ─ ◇ ──▶
    ──▶ B ──▶
(Parallel split com exclusive merge - pode causar problemas)
```

### 4.3 Regras de Loop

| Regra | Descrição |
|-------|-----------|
| **LOOP-001** | Loops devem ter condição de saída |
| **LOOP-002** | Use marcador de loop em atividades para loops estruturados |
| **LOOP-003** | Evite loops com gateways aninhados complexos |

```
Loop com Gateway:
         ┌────────────────┐
         ▼                │
○ ──▶ Task ──▶ ◇ ──▶ ● (Não)
                     │
                     └──▶ (Sim, volta)
```

---

## 5. REGRAS DE BOUNDARY EVENTS

### 5.1 Tipos Permitidos por Atividade

| Boundary Event | Task | Sub-Process | Call Activity |
|----------------|------|-------------|---------------|
| Message | ✅ | ✅ | ✅ |
| Timer | ✅ | ✅ | ✅ |
| Error | ✅ | ✅ | ✅ |
| Escalation | ✅ | ✅ | ✅ |
| Cancel | ❌ | ✅ (Transaction) | ❌ |
| Compensation | ✅ | ✅ | ✅ |
| Conditional | ✅ | ✅ | ✅ |
| Signal | ✅ | ✅ | ✅ |

### 5.2 Interrupting vs Non-Interrupting

| Tipo | Interrupting | Non-Interrupting |
|------|--------------|------------------|
| Message | ✅ | ✅ |
| Timer | ✅ | ✅ |
| Error | ✅ | ❌ (sempre interrompe) |
| Escalation | ✅ | ✅ |
| Cancel | ✅ | ❌ (sempre interrompe) |
| Compensation | ✅ | ❌ |
| Conditional | ✅ | ✅ |
| Signal | ✅ | ✅ |

---

## 6. VALIDAÇÃO DE DATA OBJECTS

### 6.1 Data Association

| Regra | Descrição |
|-------|-----------|
| **DATA-001** | Data Input Association: Artefato → Atividade |
| **DATA-002** | Data Output Association: Atividade → Artefato |
| **DATA-003** | Data Objects podem ser referenciados por múltiplas atividades |
| **DATA-004** | Data Store pode ser compartilhado entre processos |

```
Data Input:
📄 ·····▶ Task

Data Output:
Task ·····▶ 📄

Ambos:
📄 ·····▶ Task ·····▶ 📄
```

---

## 7. ERROS COMUNS DE VALIDAÇÃO

### 7.1 Erros de Estrutura

| Erro | Descrição | Solução |
|------|-----------|---------|
| **Sem Start Event** | Processo não tem início | Adicionar Start Event |
| **Sem End Event** | Processo não tem fim | Adicionar End Event |
| **Elemento Órfão** | Elemento sem conexões | Conectar ou remover |
| **Deadlock** | Fluxo que nunca termina | Revisar condições e loops |

### 7.2 Erros de Conexão

| Erro | Descrição | Solução |
|------|-----------|---------|
| **Sequence Flow entre Pools** | SF cruzando pools | Usar Message Flow |
| **Message Flow mesmo Pool** | MF dentro do pool | Usar Sequence Flow |
| **Gateway sem saída** | Gateway bloqueado | Adicionar fluxos de saída |
| **Boundary Event isolado** | Sem attachedToRef | Anexar a uma atividade |

### 7.3 Erros de Semântica

| Erro | Descrição | Solução |
|------|-----------|---------|
| **XOR sem condições** | Decisão sem critérios | Adicionar condições |
| **AND com condições** | Parallel com condições | Remover condições ou usar OR |
| **Event-Based para Task** | EBG conectado a Task | Usar Receive Task ou eventos |
| **Multiple Start sem trigger** | Start Multiple sem definição | Adicionar event definitions |

---

## 8. CHECKLIST DE VALIDAÇÃO

### Antes de finalizar o diagrama:

#### Estrutura
- [ ] Processo tem Start Event
- [ ] Processo tem End Event
- [ ] Todos os elementos estão conectados
- [ ] Todos os caminhos terminam em End Event

#### Conexões
- [ ] Sequence Flows apenas dentro do mesmo Pool
- [ ] Message Flows apenas entre Pools diferentes
- [ ] Gateways não têm Message Flow
- [ ] Boundary Events têm attachedToRef

#### Gateways
- [ ] Exclusive tem condições mutuamente exclusivas
- [ ] Inclusive tem condições ou default
- [ ] Parallel não tem condições nos fluxos
- [ ] Event-Based conecta apenas a eventos

#### Eventos
- [ ] Start Events não têm entrada
- [ ] End Events não têm saída
- [ ] Boundary Events têm saída
- [ ] Tipos de eventos compatíveis com posição

#### Dados
- [ ] Data Associations na direção correta
- [ ] Data Objects referenciados corretamente
