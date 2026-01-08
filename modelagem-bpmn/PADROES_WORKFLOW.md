# Padrões de Workflow em BPMN 2.0

Padrões reconhecidos internacionalmente baseados no **Workflow Patterns Initiative** e melhores práticas da indústria.

---

## 1. PADRÕES DE CONTROLE DE FLUXO BÁSICO

### 1.1 Sequence (Sequência)

**Descrição:** Atividades executadas em ordem linear.

```
○ ──▶ Task A ──▶ Task B ──▶ Task C ──▶ ●
```

**XML:**
```xml
<bpmn:startEvent id="Start" />
<bpmn:task id="TaskA" name="Task A" />
<bpmn:task id="TaskB" name="Task B" />
<bpmn:task id="TaskC" name="Task C" />
<bpmn:endEvent id="End" />

<bpmn:sequenceFlow sourceRef="Start" targetRef="TaskA" />
<bpmn:sequenceFlow sourceRef="TaskA" targetRef="TaskB" />
<bpmn:sequenceFlow sourceRef="TaskB" targetRef="TaskC" />
<bpmn:sequenceFlow sourceRef="TaskC" targetRef="End" />
```

---

### 1.2 Parallel Split (Divisão Paralela)

**Descrição:** Um ponto onde o fluxo se divide em múltiplos caminhos paralelos.

```
         ──▶ Task A ──▶
     ──▶ +              + ──▶
         ──▶ Task B ──▶
```

**Uso:** Atividades independentes que podem executar simultaneamente.

**XML:**
```xml
<bpmn:parallelGateway id="Split" name="Executar em paralelo" />
<bpmn:task id="TaskA" name="Task A" />
<bpmn:task id="TaskB" name="Task B" />
<bpmn:parallelGateway id="Join" name="Sincronizar" />

<bpmn:sequenceFlow sourceRef="Split" targetRef="TaskA" />
<bpmn:sequenceFlow sourceRef="Split" targetRef="TaskB" />
<bpmn:sequenceFlow sourceRef="TaskA" targetRef="Join" />
<bpmn:sequenceFlow sourceRef="TaskB" targetRef="Join" />
```

---

### 1.3 Synchronization (Sincronização)

**Descrição:** Ponto onde múltiplos caminhos paralelos convergem, aguardando todos completarem.

```
Task A ──▶
          + ──▶ Task C
Task B ──▶
```

**Uso:** Após parallel split, aguardar todas as branches.

---

### 1.4 Exclusive Choice (Escolha Exclusiva)

**Descrição:** Decisão onde apenas um caminho é seguido.

```
              ──▶ Task A (Sim)
         ◇ ─
              ──▶ Task B (Não)
```

**XML:**
```xml
<bpmn:exclusiveGateway id="Decision" name="Aprovado?" />
<bpmn:task id="TaskA" name="Processar aprovação" />
<bpmn:task id="TaskB" name="Processar rejeição" />

<bpmn:sequenceFlow id="FlowSim" name="Sim" sourceRef="Decision" targetRef="TaskA">
  <bpmn:conditionExpression>aprovado == true</bpmn:conditionExpression>
</bpmn:sequenceFlow>
<bpmn:sequenceFlow id="FlowNao" name="Não" sourceRef="Decision" targetRef="TaskB">
  <bpmn:conditionExpression>aprovado == false</bpmn:conditionExpression>
</bpmn:sequenceFlow>
```

---

### 1.5 Simple Merge (Fusão Simples)

**Descrição:** Ponto onde caminhos alternativos convergem.

```
Task A ──▶
          ◇ ──▶ Task C
Task B ──▶
```

**Uso:** Após exclusive choice, um único caminho chegará.

---

## 2. PADRÕES DE RAMIFICAÇÃO AVANÇADA

### 2.1 Multi-Choice (Escolha Múltipla)

**Descrição:** Decisão onde um ou mais caminhos podem ser seguidos.

```
              ──▶ Email (se email=true)
         ○ ─ ──▶ SMS (se sms=true)
              ──▶ Push (se push=true)
```

**XML:**
```xml
<bpmn:inclusiveGateway id="MultiChoice" name="Canais de notificação" />

<bpmn:sequenceFlow id="FlowEmail" sourceRef="MultiChoice" targetRef="TaskEmail">
  <bpmn:conditionExpression>notificarEmail == true</bpmn:conditionExpression>
</bpmn:sequenceFlow>
<bpmn:sequenceFlow id="FlowSMS" sourceRef="MultiChoice" targetRef="TaskSMS">
  <bpmn:conditionExpression>notificarSMS == true</bpmn:conditionExpression>
</bpmn:sequenceFlow>
```

---

### 2.2 Structured Synchronizing Merge

**Descrição:** Fusão que aguarda todos os caminhos ativos de um multi-choice.

```
Email ──▶
         ○ ──▶ Próxima
SMS ──▶
```

**Importante:** O inclusive gateway de merge aguarda apenas os caminhos que foram ativados.

---

### 2.3 Deferred Choice (Escolha Adiada)

**Descrição:** Escolha baseada em qual evento ocorrer primeiro.

```
              ──▶ ◎ Message ──▶ Processar
         ◇ ─
              ──▶ ◎ Timer ──▶ Timeout
```

**XML:**
```xml
<bpmn:eventBasedGateway id="DeferredChoice" />

<bpmn:intermediateCatchEvent id="MsgEvent">
  <bpmn:messageEventDefinition />
</bpmn:intermediateCatchEvent>

<bpmn:intermediateCatchEvent id="TimerEvent">
  <bpmn:timerEventDefinition>
    <bpmn:timeDuration>PT48H</bpmn:timeDuration>
  </bpmn:timerEventDefinition>
</bpmn:intermediateCatchEvent>

<bpmn:sequenceFlow sourceRef="DeferredChoice" targetRef="MsgEvent" />
<bpmn:sequenceFlow sourceRef="DeferredChoice" targetRef="TimerEvent" />
```

**Uso:** Aguardar resposta ou timeout.

---

## 3. PADRÕES DE ITERAÇÃO

### 3.1 Arbitrary Cycles (Loops com Gateway)

**Descrição:** Loop usando gateways para controle.

```
         ┌────────────────────┐
         ▼                    │ (Não OK)
○ ──▶ Processar ──▶ ◇ ──▶ ●  │
                    │         │
                    └─────────┘
                    (OK)
```

**XML:**
```xml
<bpmn:task id="Processar" name="Processar item" />
<bpmn:exclusiveGateway id="CheckOK" name="OK?" />

<bpmn:sequenceFlow sourceRef="Processar" targetRef="CheckOK" />
<bpmn:sequenceFlow id="FlowOK" name="Sim" sourceRef="CheckOK" targetRef="End" />
<bpmn:sequenceFlow id="FlowRetry" name="Não" sourceRef="CheckOK" targetRef="Processar" />
```

---

### 3.2 Structured Loop (Loop Estruturado)

**Descrição:** Loop controlado por marcador na atividade.

```
○ ──▶ [Task ↻] ──▶ ●
```

**XML:**
```xml
<bpmn:task id="TaskLoop" name="Processar itens">
  <bpmn:standardLoopCharacteristics testBefore="true">
    <bpmn:loopCondition>contador &lt; 10</bpmn:loopCondition>
  </bpmn:standardLoopCharacteristics>
</bpmn:task>
```

**Atributos:**
- `testBefore="true"`: While loop (testa antes)
- `testBefore="false"`: Do-while loop (testa depois)

---

### 3.3 Multi-Instance (Múltiplas Instâncias)

#### Paralelo

**Descrição:** Múltiplas instâncias executando simultaneamente.

```
○ ──▶ [Task ≡] ──▶ ●
       (5 itens em paralelo)
```

**XML:**
```xml
<bpmn:task id="TaskMulti" name="Processar item">
  <bpmn:multiInstanceLoopCharacteristics isSequential="false">
    <bpmn:loopCardinality>5</bpmn:loopCardinality>
  </bpmn:multiInstanceLoopCharacteristics>
</bpmn:task>
```

#### Sequencial

**Descrição:** Múltiplas instâncias executando uma após outra.

```
○ ──▶ [Task |||] ──▶ ●
       (5 itens em sequência)
```

**XML:**
```xml
<bpmn:task id="TaskMultiSeq" name="Processar item">
  <bpmn:multiInstanceLoopCharacteristics isSequential="true">
    <bpmn:loopCardinality>5</bpmn:loopCardinality>
  </bpmn:multiInstanceLoopCharacteristics>
</bpmn:task>
```

---

## 4. PADRÕES DE CANCELAMENTO E EXCEÇÃO

### 4.1 Cancel Activity (Cancelar Atividade)

**Descrição:** Interromper uma atividade em andamento.

```
┌─────────────────┐
│  Task Longa     │
│            ◎────┼──▶ Tratamento
└─────────────────┘
     (Timer Boundary - Interrupting)
```

**XML:**
```xml
<bpmn:userTask id="TaskLonga" name="Aguardar aprovação" />

<bpmn:boundaryEvent id="Timeout" attachedToRef="TaskLonga" cancelActivity="true">
  <bpmn:timerEventDefinition>
    <bpmn:timeDuration>P3D</bpmn:timeDuration>
  </bpmn:timerEventDefinition>
  <bpmn:outgoing>FlowTimeout</bpmn:outgoing>
</bpmn:boundaryEvent>
```

---

### 4.2 Cancel Case (Cancelar Processo)

**Descrição:** Terminar todo o processo imediatamente.

```
         ──▶ ◉ (Terminate)
```

**XML:**
```xml
<bpmn:endEvent id="EndTerminate" name="Abortar">
  <bpmn:terminateEventDefinition />
</bpmn:endEvent>
```

---

### 4.3 Exception Handling (Tratamento de Exceção)

**Descrição:** Capturar e tratar erros.

```
┌─────────────────┐
│  Processar      │
│            ⚡───┼──▶ Tratar Erro ──▶ ●
└─────────────────┘
     (Error Boundary)
```

**XML:**
```xml
<bpmn:serviceTask id="Processar" name="Chamar API" />

<bpmn:boundaryEvent id="ErrorBoundary" attachedToRef="Processar">
  <bpmn:errorEventDefinition errorRef="Error_API" />
  <bpmn:outgoing>FlowError</bpmn:outgoing>
</bpmn:boundaryEvent>

<bpmn:task id="TratarErro" name="Registrar falha" />
<bpmn:sequenceFlow id="FlowError" sourceRef="ErrorBoundary" targetRef="TratarErro" />
```

---

### 4.4 Compensation (Compensação)

**Descrição:** Desfazer ações já completadas.

```
Transaction Sub-Process:
┌─────────────────────────────────────┐
│ ○ ──▶ Reservar ──▶ Cobrar ──▶ ●    │
│           │           │             │
│        [Cancelar]  [Estornar]       │
│        (Compensation Activities)    │
└─────────────────────────────────────┘
```

**XML:**
```xml
<bpmn:transaction id="TransCompra" name="Efetuar compra">
  <bpmn:task id="Reservar" name="Reservar produto" />
  <bpmn:task id="Cobrar" name="Cobrar pagamento" />

  <!-- Compensation Activities -->
  <bpmn:task id="Cancelar" name="Cancelar reserva" isForCompensation="true" />
  <bpmn:task id="Estornar" name="Estornar pagamento" isForCompensation="true" />

  <!-- Boundary Compensation -->
  <bpmn:boundaryEvent id="CompReservar" attachedToRef="Reservar">
    <bpmn:compensateEventDefinition />
  </bpmn:boundaryEvent>
  <bpmn:association associationDirection="One"
    sourceRef="CompReservar" targetRef="Cancelar" />
</bpmn:transaction>
```

---

## 5. PADRÕES DE COMUNICAÇÃO

### 5.1 Send/Receive

**Descrição:** Comunicação assíncrona entre participantes.

```
Pool A:  ○ ──▶ [Enviar] ─○─ ─ ─▷
                              │ (Message Flow)
Pool B:              ◁─ ─ ─ ─┼─ [Receber] ──▶ ●
```

**XML:**
```xml
<!-- Pool A -->
<bpmn:sendTask id="Enviar" name="Enviar pedido" />

<!-- Pool B -->
<bpmn:receiveTask id="Receber" name="Receber pedido" />

<!-- Message Flow -->
<bpmn:messageFlow id="MsgPedido" sourceRef="Enviar" targetRef="Receber" />
```

---

### 5.2 Request-Reply

**Descrição:** Solicitação com aguardo de resposta.

```
Pool A:  ○ ──▶ [Enviar] ──▶ ◎[Aguardar] ──▶ ●
                  │              ▲
                  ▼              │ (Reply)
Pool B:    ◁─ ─ [Processar] ──▶ [Responder] ─▷
```

---

### 5.3 Broadcast (Signal)

**Descrição:** Comunicação um-para-muitos.

```
Pool A:  ○ ──▶ △ (Signal Throw)
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
Pool B:  △    Pool C: △    Pool D: △
(Todos recebem o sinal)
```

---

## 6. PADRÕES DE ESCALONAMENTO

### 6.1 Escalation (Escalonamento)

**Descrição:** Passar para nível superior sem interromper.

```
┌─────────────────────────────────────┐
│  Sub-Process                        │
│  ○ ──▶ Task ──▶ ↑ (Escalation) ──▶ │
│                                     │
└────────────────────┬────────────────┘
                     │
                ↑ Boundary
                     │
               ▼ Tratar Escalonamento
```

**XML:**
```xml
<!-- Dentro do Sub-Process -->
<bpmn:intermediateThrowEvent id="Escalar" name="Escalar">
  <bpmn:escalationEventDefinition escalationRef="Esc_Urgente" />
</bpmn:intermediateThrowEvent>

<!-- Boundary no Sub-Process pai -->
<bpmn:boundaryEvent id="EscBoundary" attachedToRef="SubProcess" cancelActivity="false">
  <bpmn:escalationEventDefinition escalationRef="Esc_Urgente" />
</bpmn:boundaryEvent>
```

---

## 7. PADRÕES DE SUB-PROCESSO

### 7.1 Sub-Process Encapsulado

**Descrição:** Agrupar atividades relacionadas.

```
○ ──▶ [+ Sub-Process] ──▶ ●
         │
         └──▶ (Detalhes em outro diagrama ou expandido)
```

**Uso:**
- Reduzir complexidade visual
- Reutilização (Call Activity)
- Escopo de variáveis
- Tratamento de erros em grupo

---

### 7.2 Event Sub-Process

**Descrição:** Sub-processo ativado por evento, não por fluxo.

```
┌─────────────────────────────────────┐
│  Main Process                       │
│  ○ ──▶ Task A ──▶ Task B ──▶ ●     │
│                                     │
│  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐    │
│  │ ◎ Error ──▶ Log ──▶ ●      │    │
│  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘    │
│  (Event Sub-Process - sem conexão)  │
└─────────────────────────────────────┘
```

**Uso:**
- Tratamento global de erros
- Timeouts de processo
- Interrupções externas

---

### 7.3 Transaction

**Descrição:** Sub-processo com semântica transacional.

```
┌─[[──────────────────────────────]]─┐
│    Transaction                     │
│    ○ ──▶ A ──▶ B ──▶ C ──▶ ●      │
│         ↓     ↓     ↓              │
│        A'    B'    C'              │
│    (Compensation Activities)       │
└────────────────────────────────────┘
```

**Comportamento:**
- **Sucesso:** Completa normalmente
- **Falha (Error):** Executa compensações
- **Cancelamento:** Executa compensações

---

## 8. PADRÕES COMPOSTOS COMUNS

### 8.1 Approval Workflow (Fluxo de Aprovação)

```
○ ──▶ Submeter ──▶ ◇ Aprovado?
                   │
            Sim ───┴─── Não
             │           │
             ▼           ▼
        Processar    Notificar
             │        Rejeição
             │           │
             └─────┬─────┘
                   ▼
                   ●
```

---

### 8.2 Review and Rework (Revisão e Retrabalho)

```
         ┌─────────────────────────────┐
         │                             │
         ▼                             │ (Retrabalho)
○ ──▶ Executar ──▶ Revisar ──▶ ◇ OK?
                               │
                               └──▶ ● (Aprovado)
```

---

### 8.3 Parallel Approval (Aprovação Paralela)

```
              ──▶ Gerente ──▶
         + ─                  ─ ◇ Todos OK? ──▶ ●
              ──▶ Financeiro ─▶
```

---

### 8.4 Sequential Approval (Aprovação Sequencial)

```
○ ──▶ Gerente ──▶ ◇ ──▶ Diretor ──▶ ◇ ──▶ ●
                 │                  │
                 └──▶ Rejeitar     └──▶ Rejeitar
```

---

### 8.5 Request with Timeout

```
                    ┌────────────────────┐
○ ──▶ Enviar ──▶ ◇ │ Aguardar Resposta  │
      Solicitação  └────────────────────┘
                           │◎ Timer
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
         Processar                  Escalar
         Resposta                   (Timeout)
              │                         │
              └───────────┬─────────────┘
                          ▼
                          ●
```

---

### 8.6 Saga Pattern (Compensating Transactions)

```
○ ──▶ Reservar ──▶ Pagar ──▶ Confirmar ──▶ ●
         │           │
         ▼           ▼
    [Cancelar]   [Estornar]
    (Compensação se falhar adiante)
```

---

## 9. ANTI-PADRÕES (O que evitar)

### 9.1 Deadlock

```
ERRADO:
    ──▶ A ──▶
+ ─           ─ ◇ ──▶  (Exclusive merge de parallel split)
    ──▶ B ──▶

CORRETO:
    ──▶ A ──▶
+ ─           ─ + ──▶  (Parallel merge de parallel split)
    ──▶ B ──▶
```

---

### 9.2 Lack of Synchronization

```
ERRADO:
    ──▶ A ──▶ ●
+ ─
    ──▶ B ──▶ ●  (Dois fins sem merge)

CORRETO:
    ──▶ A ──▶
+ ─           ─ + ──▶ ●  (Merge antes do fim)
    ──▶ B ──▶
```

---

### 9.3 Infinite Loop

```
ERRADO:
    ┌─────────────────┐
    ▼                 │
○ ──▶ Task ──▶ ◇ ────┘  (Sem condição de saída)

CORRETO:
    ┌─────────────────┐
    ▼                 │ (Retry < 3)
○ ──▶ Task ──▶ ◇ ────┘
               │
               └──▶ ●  (Retry >= 3 ou sucesso)
```

---

### 9.4 Implicit Split/Merge

```
EVITAR:
         ──▶ A
Task ──▶
         ──▶ B  (Split implícito na task)

PREFERIR:
               ──▶ A
Task ──▶ ◇ ──▶
               ──▶ B  (Split explícito com gateway)
```

---

## 10. CHECKLIST DE PADRÕES

### Ao modelar, perguntar:

- [ ] O fluxo é sequencial ou paralelo?
- [ ] A decisão é exclusiva (XOR), múltipla (OR), ou paralela (AND)?
- [ ] Precisa de loop? Quantas iterações?
- [ ] Há timeout ou espera por evento?
- [ ] Erros precisam ser tratados?
- [ ] Compensação é necessária?
- [ ] Há comunicação entre participantes?
- [ ] O processo pode ser cancelado?
- [ ] Splits têm merges correspondentes?
- [ ] Todos os caminhos terminam?
