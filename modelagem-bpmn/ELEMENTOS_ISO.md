# Catálogo Completo de Elementos BPMN 2.0

Referência: **ISO/IEC 19510:2013** - Business Process Model and Notation (BPMN)

---

## 1. EVENTOS (Events)

Eventos representam algo que acontece durante o curso do processo. Afetam o fluxo e geralmente têm uma causa (trigger) ou um impacto (result).

### 1.1 Classificação por Posição

| Posição | Descrição | Forma |
|---------|-----------|-------|
| **Start** | Indica onde o processo inicia | Círculo com borda fina |
| **Intermediate** | Ocorre entre início e fim | Círculo com borda dupla |
| **End** | Indica onde o processo termina | Círculo com borda grossa |

### 1.2 Classificação por Comportamento (Intermediate)

| Tipo | Descrição |
|------|-----------|
| **Catching** | Aguarda o evento acontecer (recebe) |
| **Throwing** | Dispara/lança o evento |
| **Boundary** | Anexado à borda de uma atividade |

### 1.3 Start Events (Eventos de Início)

| Tipo | Símbolo | Trigger | Uso |
|------|---------|---------|-----|
| **None** | Círculo vazio | Não especificado | Início genérico, manual |
| **Message** | Envelope | Recebimento de mensagem | Processo inicia ao receber e-mail, chamada |
| **Timer** | Relógio | Tempo específico ou ciclo | Processo agendado (diário, semanal) |
| **Conditional** | Documento com linhas | Condição se torna verdadeira | Regra de negócio atendida |
| **Signal** | Triângulo | Sinal broadcast recebido | Comunicação entre processos |
| **Multiple** | Pentágono | Múltiplos triggers (qualquer um) | Várias formas de iniciar |
| **Parallel Multiple** | Pentágono com + | Todos os triggers necessários | Todas as condições devem ocorrer |

**XML BPMN:**
```xml
<!-- None Start Event -->
<bpmn:startEvent id="Start_1" name="Início">
  <bpmn:outgoing>Flow_1</bpmn:outgoing>
</bpmn:startEvent>

<!-- Message Start Event -->
<bpmn:startEvent id="Start_Msg" name="Pedido recebido">
  <bpmn:messageEventDefinition id="MsgDef_1" messageRef="Message_Pedido" />
  <bpmn:outgoing>Flow_1</bpmn:outgoing>
</bpmn:startEvent>

<!-- Timer Start Event -->
<bpmn:startEvent id="Start_Timer" name="Todo dia às 8h">
  <bpmn:timerEventDefinition id="TimerDef_1">
    <bpmn:timeCycle>R/P1D</bpmn:timeCycle> <!-- Repetir diariamente -->
  </bpmn:timerEventDefinition>
  <bpmn:outgoing>Flow_1</bpmn:outgoing>
</bpmn:startEvent>

<!-- Conditional Start Event -->
<bpmn:startEvent id="Start_Cond" name="Estoque baixo">
  <bpmn:conditionalEventDefinition id="CondDef_1">
    <bpmn:condition xsi:type="bpmn:tFormalExpression">estoque &lt; 10</bpmn:condition>
  </bpmn:conditionalEventDefinition>
  <bpmn:outgoing>Flow_1</bpmn:outgoing>
</bpmn:startEvent>

<!-- Signal Start Event -->
<bpmn:startEvent id="Start_Signal" name="Alerta recebido">
  <bpmn:signalEventDefinition id="SignalDef_1" signalRef="Signal_Alerta" />
  <bpmn:outgoing>Flow_1</bpmn:outgoing>
</bpmn:startEvent>
```

---

### 1.4 Intermediate Events (Eventos Intermediários)

#### 1.4.1 Catching (Captura)

| Tipo | Símbolo | Uso |
|------|---------|-----|
| **Message** | Envelope (vazio) | Aguardar recebimento de mensagem |
| **Timer** | Relógio | Aguardar tempo/prazo |
| **Conditional** | Documento | Aguardar condição |
| **Link** | Seta para direita | Conector de páginas (entrada) |
| **Signal** | Triângulo (vazio) | Aguardar sinal |
| **Multiple** | Pentágono (vazio) | Aguardar um de vários eventos |
| **Parallel Multiple** | Pentágono+ (vazio) | Aguardar todos os eventos |

#### 1.4.2 Throwing (Lançamento)

| Tipo | Símbolo | Uso |
|------|---------|-----|
| **None** | Círculo duplo vazio | Marco/milestone no processo |
| **Message** | Envelope (preenchido) | Enviar mensagem |
| **Escalation** | Seta para cima (preenchida) | Escalonar para nível superior |
| **Link** | Seta para direita (preenchida) | Conector de páginas (saída) |
| **Signal** | Triângulo (preenchido) | Emitir sinal broadcast |
| **Compensation** | Setas reversas (preenchidas) | Disparar compensação |
| **Multiple** | Pentágono (preenchido) | Lançar múltiplos eventos |

**XML BPMN:**
```xml
<!-- Intermediate Timer Catching -->
<bpmn:intermediateCatchEvent id="Timer_Espera" name="Aguardar 24h">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
  <bpmn:timerEventDefinition id="TimerDef_2">
    <bpmn:timeDuration>PT24H</bpmn:timeDuration>
  </bpmn:timerEventDefinition>
</bpmn:intermediateCatchEvent>

<!-- Intermediate Message Catching -->
<bpmn:intermediateCatchEvent id="Msg_Aguardar" name="Aguardar resposta">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
  <bpmn:messageEventDefinition id="MsgDef_2" messageRef="Message_Resposta" />
</bpmn:intermediateCatchEvent>

<!-- Intermediate Message Throwing -->
<bpmn:intermediateThrowEvent id="Msg_Enviar" name="Enviar notificação">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
  <bpmn:messageEventDefinition id="MsgDef_3" messageRef="Message_Notificacao" />
</bpmn:intermediateThrowEvent>

<!-- Intermediate Link (Catching - entrada) -->
<bpmn:intermediateCatchEvent id="Link_In" name="Continua aqui">
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
  <bpmn:linkEventDefinition id="LinkDef_1" name="Ponto_A" />
</bpmn:intermediateCatchEvent>

<!-- Intermediate Link (Throwing - saída) -->
<bpmn:intermediateThrowEvent id="Link_Out" name="Vai para...">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:linkEventDefinition id="LinkDef_2" name="Ponto_A" />
</bpmn:intermediateThrowEvent>
```

---

### 1.5 Boundary Events (Eventos de Fronteira)

Anexados à borda de atividades. Capturam eventos durante a execução.

| Característica | Interrupting | Non-Interrupting |
|----------------|--------------|------------------|
| **Borda** | Linha contínua | Linha tracejada |
| **Efeito** | Interrompe a atividade | Executa em paralelo |
| **Uso** | Timeout, erro, cancelamento | Lembretes, escalação |

| Tipo | Interrupting | Non-Interrupting |
|------|--------------|------------------|
| **Message** | ✅ | ✅ |
| **Timer** | ✅ | ✅ |
| **Escalation** | ✅ | ✅ |
| **Conditional** | ✅ | ✅ |
| **Signal** | ✅ | ✅ |
| **Error** | ✅ | ❌ (sempre interrompe) |
| **Cancel** | ✅ | ❌ (sempre interrompe) |
| **Compensation** | ✅ | ❌ |
| **Multiple** | ✅ | ✅ |
| **Parallel Multiple** | ✅ | ✅ |

**XML BPMN:**
```xml
<!-- Atividade com Boundary Events -->
<bpmn:userTask id="Task_Aprovar" name="Aprovar pedido">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:userTask>

<!-- Boundary Timer (Interrupting) - Timeout -->
<bpmn:boundaryEvent id="Boundary_Timeout" attachedToRef="Task_Aprovar" cancelActivity="true">
  <bpmn:outgoing>Flow_Timeout</bpmn:outgoing>
  <bpmn:timerEventDefinition id="TimerDef_Boundary">
    <bpmn:timeDuration>P3D</bpmn:timeDuration> <!-- 3 dias -->
  </bpmn:timerEventDefinition>
</bpmn:boundaryEvent>

<!-- Boundary Timer (Non-Interrupting) - Lembrete -->
<bpmn:boundaryEvent id="Boundary_Lembrete" attachedToRef="Task_Aprovar" cancelActivity="false">
  <bpmn:outgoing>Flow_Lembrete</bpmn:outgoing>
  <bpmn:timerEventDefinition id="TimerDef_Lembrete">
    <bpmn:timeDuration>P1D</bpmn:timeDuration> <!-- 1 dia -->
  </bpmn:timerEventDefinition>
</bpmn:boundaryEvent>

<!-- Boundary Error (sempre Interrupting) -->
<bpmn:boundaryEvent id="Boundary_Erro" attachedToRef="Task_Aprovar" cancelActivity="true">
  <bpmn:outgoing>Flow_Erro</bpmn:outgoing>
  <bpmn:errorEventDefinition id="ErrorDef_1" errorRef="Error_Validacao" />
</bpmn:boundaryEvent>
```

---

### 1.6 End Events (Eventos de Fim)

| Tipo | Símbolo | Result | Uso |
|------|---------|--------|-----|
| **None** | Círculo grosso vazio | Fim simples | Conclusão normal |
| **Message** | Envelope (preenchido) | Envia mensagem | Notifica ao finalizar |
| **Escalation** | Seta para cima | Escalona | Passa para nível superior |
| **Error** | Raio | Lança erro | Indica falha |
| **Cancel** | X | Cancela transação | Uso em Transaction Sub-Process |
| **Compensation** | Setas reversas | Dispara compensação | Desfaz ações anteriores |
| **Signal** | Triângulo (preenchido) | Emite sinal | Broadcast para outros processos |
| **Terminate** | Círculo preenchido | Termina tudo | Encerra todas as atividades |
| **Multiple** | Pentágono (preenchido) | Múltiplos resultados | Vários efeitos ao terminar |

**XML BPMN:**
```xml
<!-- None End Event -->
<bpmn:endEvent id="End_Sucesso" name="Processo concluído">
  <bpmn:incoming>Flow_Final</bpmn:incoming>
</bpmn:endEvent>

<!-- Message End Event -->
<bpmn:endEvent id="End_Notifica" name="Notificar conclusão">
  <bpmn:incoming>Flow_Final</bpmn:incoming>
  <bpmn:messageEventDefinition id="MsgDef_End" messageRef="Message_Conclusao" />
</bpmn:endEvent>

<!-- Error End Event -->
<bpmn:endEvent id="End_Erro" name="Falha no processo">
  <bpmn:incoming>Flow_Erro</bpmn:incoming>
  <bpmn:errorEventDefinition id="ErrorDef_End" errorRef="Error_Processo" />
</bpmn:endEvent>

<!-- Terminate End Event -->
<bpmn:endEvent id="End_Termina" name="Abortar processo">
  <bpmn:incoming>Flow_Abortar</bpmn:incoming>
  <bpmn:terminateEventDefinition id="TerminateDef_1" />
</bpmn:endEvent>

<!-- Cancel End Event (apenas em Transaction) -->
<bpmn:endEvent id="End_Cancela" name="Cancelar transação">
  <bpmn:incoming>Flow_Cancela</bpmn:incoming>
  <bpmn:cancelEventDefinition id="CancelDef_1" />
</bpmn:endEvent>
```

---

## 2. ATIVIDADES (Activities)

Atividades representam trabalho realizado em um processo.

### 2.1 Tasks (Tarefas Atômicas)

| Tipo | Marcador | Descrição | Uso |
|------|----------|-----------|-----|
| **None/Abstract** | Nenhum | Tarefa genérica | Quando tipo não importa |
| **User Task** | Pessoa | Executada por humano com sistema | Formulário, aprovação |
| **Manual Task** | Mão | Executada sem sistema | Trabalho físico |
| **Service Task** | Engrenagens | Executada por sistema/serviço | API, automação |
| **Script Task** | Documento com linhas | Executa script | Código, cálculos |
| **Business Rule Task** | Tabela | Executa regras de negócio | DMN, motor de regras |
| **Send Task** | Envelope preto | Envia mensagem | E-mail, notificação |
| **Receive Task** | Envelope branco | Aguarda mensagem | Espera resposta externa |

**XML BPMN:**
```xml
<!-- User Task -->
<bpmn:userTask id="Task_Revisar" name="Revisar documento">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:userTask>

<!-- Service Task -->
<bpmn:serviceTask id="Task_Validar" name="Validar CPF">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:serviceTask>

<!-- Script Task -->
<bpmn:scriptTask id="Task_Calcular" name="Calcular desconto" scriptFormat="javascript">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
  <bpmn:script>var desconto = valor * 0.10;</bpmn:script>
</bpmn:scriptTask>

<!-- Send Task -->
<bpmn:sendTask id="Task_Enviar" name="Enviar confirmação">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:sendTask>

<!-- Receive Task -->
<bpmn:receiveTask id="Task_Receber" name="Aguardar aprovação">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:receiveTask>

<!-- Manual Task -->
<bpmn:manualTask id="Task_Entregar" name="Entregar produto">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:manualTask>

<!-- Business Rule Task -->
<bpmn:businessRuleTask id="Task_Regra" name="Avaliar crédito">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:businessRuleTask>
```

---

### 2.2 Sub-Processes (Subprocessos)

| Tipo | Marcador | Descrição |
|------|----------|-----------|
| **Embedded (Collapsed)** | + na borda inferior | Subprocesso detalhado em outro lugar |
| **Embedded (Expanded)** | Retângulo grande | Subprocesso visível no diagrama |
| **Event Sub-Process** | Borda tracejada | Ativado por evento, não por fluxo |
| **Transaction** | Borda dupla | Suporta compensação e cancelamento |
| **Ad-Hoc** | ~ (til) na borda | Ordem das atividades flexível |

**Marcadores Adicionais (podem combinar):**
| Marcador | Significado |
|----------|-------------|
| **Loop** | ↻ | Repetição condicional |
| **Multi-Instance Parallel** | ≡ (horizontal) | Múltiplas instâncias paralelas |
| **Multi-Instance Sequential** | ≡ (vertical) | Múltiplas instâncias sequenciais |
| **Compensation** | ⟲ | Atividade de compensação |

**XML BPMN:**
```xml
<!-- Embedded Sub-Process (Expanded) -->
<bpmn:subProcess id="SubProcess_Verificar" name="Verificar documentação">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>

  <bpmn:startEvent id="SubStart_1" name="Início verificação">
    <bpmn:outgoing>SubFlow_1</bpmn:outgoing>
  </bpmn:startEvent>

  <bpmn:userTask id="SubTask_1" name="Verificar RG">
    <bpmn:incoming>SubFlow_1</bpmn:incoming>
    <bpmn:outgoing>SubFlow_2</bpmn:outgoing>
  </bpmn:userTask>

  <bpmn:endEvent id="SubEnd_1" name="Verificação completa">
    <bpmn:incoming>SubFlow_2</bpmn:incoming>
  </bpmn:endEvent>

  <bpmn:sequenceFlow id="SubFlow_1" sourceRef="SubStart_1" targetRef="SubTask_1" />
  <bpmn:sequenceFlow id="SubFlow_2" sourceRef="SubTask_1" targetRef="SubEnd_1" />
</bpmn:subProcess>

<!-- Event Sub-Process (ativado por evento) -->
<bpmn:subProcess id="EventSubProcess_Erro" name="Tratamento de erro" triggeredByEvent="true">
  <bpmn:startEvent id="ErrorStart" name="Erro detectado">
    <bpmn:errorEventDefinition errorRef="Error_Geral" />
    <bpmn:outgoing>ErrFlow_1</bpmn:outgoing>
  </bpmn:startEvent>

  <bpmn:userTask id="Task_TratarErro" name="Tratar erro">
    <bpmn:incoming>ErrFlow_1</bpmn:incoming>
    <bpmn:outgoing>ErrFlow_2</bpmn:outgoing>
  </bpmn:userTask>

  <bpmn:endEvent id="ErrorEnd" name="Erro tratado">
    <bpmn:incoming>ErrFlow_2</bpmn:incoming>
  </bpmn:endEvent>
</bpmn:subProcess>

<!-- Transaction Sub-Process -->
<bpmn:transaction id="Transaction_Compra" name="Efetuar compra">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
  <!-- Conteúdo do subprocesso -->
</bpmn:transaction>

<!-- Loop Sub-Process -->
<bpmn:subProcess id="SubProcess_Loop" name="Tentar até sucesso">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
  <bpmn:standardLoopCharacteristics testBefore="true">
    <bpmn:loopCondition xsi:type="bpmn:tFormalExpression">sucesso == false</bpmn:loopCondition>
  </bpmn:standardLoopCharacteristics>
</bpmn:subProcess>

<!-- Multi-Instance Sub-Process (Parallel) -->
<bpmn:subProcess id="SubProcess_Multi" name="Processar cada item">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
  <bpmn:multiInstanceLoopCharacteristics isSequential="false">
    <bpmn:loopCardinality xsi:type="bpmn:tFormalExpression">5</bpmn:loopCardinality>
  </bpmn:multiInstanceLoopCharacteristics>
</bpmn:subProcess>
```

---

### 2.3 Call Activity

Chama um processo reutilizável definido globalmente.

| Marcador | Significado |
|----------|-------------|
| Borda grossa | Indica chamada a processo externo |

**XML BPMN:**
```xml
<!-- Call Activity -->
<bpmn:callActivity id="Call_Aprovacao" name="Processo de Aprovação" calledElement="Process_Aprovacao">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_2</bpmn:outgoing>
</bpmn:callActivity>
```

---

## 3. GATEWAYS

Gateways controlam divergência e convergência de fluxos.

### 3.1 Tipos de Gateway

| Tipo | Símbolo | Divergência | Convergência |
|------|---------|-------------|--------------|
| **Exclusive (XOR)** | ✕ ou vazio | Um caminho apenas | Primeiro a chegar |
| **Inclusive (OR)** | ○ | Um ou mais caminhos | Aguarda todos ativos |
| **Parallel (AND)** | + | Todos os caminhos | Aguarda todos |
| **Event-Based** | ◇ com círculo | Baseado em eventos | N/A |
| **Complex** | ✳ | Lógica customizada | Lógica customizada |
| **Exclusive Event-Based** | ◇ com pentágono | Inicia processos | N/A |
| **Parallel Event-Based** | ◇ com + | Todos eventos devem ocorrer | N/A |

### 3.2 Exclusive Gateway (XOR)

```
Uso: Decisões mutuamente exclusivas
Símbolo: Losango com X (ou vazio)
Comportamento:
- Divergência: Apenas UM caminho é seguido (o primeiro verdadeiro)
- Convergência: Aguarda apenas UM fluxo chegar
```

**XML BPMN:**
```xml
<!-- Exclusive Gateway - Divergência -->
<bpmn:exclusiveGateway id="Gateway_Decisao" name="Aprovado?">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_Sim</bpmn:outgoing>
  <bpmn:outgoing>Flow_Nao</bpmn:outgoing>
</bpmn:exclusiveGateway>

<bpmn:sequenceFlow id="Flow_Sim" name="Sim" sourceRef="Gateway_Decisao" targetRef="Task_Proxima">
  <bpmn:conditionExpression xsi:type="bpmn:tFormalExpression">aprovado == true</bpmn:conditionExpression>
</bpmn:sequenceFlow>

<bpmn:sequenceFlow id="Flow_Nao" name="Não" sourceRef="Gateway_Decisao" targetRef="Task_Rejeitar">
  <bpmn:conditionExpression xsi:type="bpmn:tFormalExpression">aprovado == false</bpmn:conditionExpression>
</bpmn:sequenceFlow>

<!-- Com default flow -->
<bpmn:exclusiveGateway id="Gateway_Tipo" name="Tipo?" default="Flow_Outro">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_TipoA</bpmn:outgoing>
  <bpmn:outgoing>Flow_TipoB</bpmn:outgoing>
  <bpmn:outgoing>Flow_Outro</bpmn:outgoing>
</bpmn:exclusiveGateway>
```

### 3.3 Inclusive Gateway (OR)

```
Uso: Um ou mais caminhos podem ser seguidos
Símbolo: Losango com círculo
Comportamento:
- Divergência: Todos os caminhos com condição verdadeira são seguidos
- Convergência: Aguarda TODOS os caminhos ativos chegarem
```

**XML BPMN:**
```xml
<!-- Inclusive Gateway -->
<bpmn:inclusiveGateway id="Gateway_Opcoes" name="Quais opções?">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_Email</bpmn:outgoing>
  <bpmn:outgoing>Flow_SMS</bpmn:outgoing>
  <bpmn:outgoing>Flow_Push</bpmn:outgoing>
</bpmn:inclusiveGateway>

<!-- Cada fluxo tem sua condição -->
<bpmn:sequenceFlow id="Flow_Email" sourceRef="Gateway_Opcoes" targetRef="Task_Email">
  <bpmn:conditionExpression>notificarEmail == true</bpmn:conditionExpression>
</bpmn:sequenceFlow>
<bpmn:sequenceFlow id="Flow_SMS" sourceRef="Gateway_Opcoes" targetRef="Task_SMS">
  <bpmn:conditionExpression>notificarSMS == true</bpmn:conditionExpression>
</bpmn:sequenceFlow>
```

### 3.4 Parallel Gateway (AND)

```
Uso: Execução paralela obrigatória
Símbolo: Losango com +
Comportamento:
- Divergência: TODOS os caminhos são seguidos simultaneamente
- Convergência: Aguarda TODOS os caminhos chegarem (sincronização)
```

**XML BPMN:**
```xml
<!-- Parallel Gateway - Split -->
<bpmn:parallelGateway id="Gateway_Split" name="Executar em paralelo">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_Tarefa1</bpmn:outgoing>
  <bpmn:outgoing>Flow_Tarefa2</bpmn:outgoing>
  <bpmn:outgoing>Flow_Tarefa3</bpmn:outgoing>
</bpmn:parallelGateway>

<!-- Parallel Gateway - Join -->
<bpmn:parallelGateway id="Gateway_Join" name="Sincronizar">
  <bpmn:incoming>Flow_Fim1</bpmn:incoming>
  <bpmn:incoming>Flow_Fim2</bpmn:incoming>
  <bpmn:incoming>Flow_Fim3</bpmn:incoming>
  <bpmn:outgoing>Flow_Continua</bpmn:outgoing>
</bpmn:parallelGateway>
```

### 3.5 Event-Based Gateway

```
Uso: Escolha baseada em qual evento ocorrer primeiro
Símbolo: Losango com círculo e pentágono interno
Comportamento:
- Apenas UM dos eventos subsequentes ativa seu caminho
- Comum para timeout vs resposta
```

**XML BPMN:**
```xml
<!-- Event-Based Gateway -->
<bpmn:eventBasedGateway id="Gateway_Evento" name="Aguardar evento">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:outgoing>Flow_Msg</bpmn:outgoing>
  <bpmn:outgoing>Flow_Timer</bpmn:outgoing>
</bpmn:eventBasedGateway>

<!-- Eventos que seguem o gateway -->
<bpmn:intermediateCatchEvent id="Event_Resposta" name="Resposta recebida">
  <bpmn:incoming>Flow_Msg</bpmn:incoming>
  <bpmn:outgoing>Flow_Processar</bpmn:outgoing>
  <bpmn:messageEventDefinition messageRef="Msg_Resposta" />
</bpmn:intermediateCatchEvent>

<bpmn:intermediateCatchEvent id="Event_Timeout" name="Timeout 48h">
  <bpmn:incoming>Flow_Timer</bpmn:incoming>
  <bpmn:outgoing>Flow_Escalar</bpmn:outgoing>
  <bpmn:timerEventDefinition>
    <bpmn:timeDuration>PT48H</bpmn:timeDuration>
  </bpmn:timerEventDefinition>
</bpmn:intermediateCatchEvent>
```

### 3.6 Complex Gateway

```
Uso: Lógica de decisão complexa não coberta pelos outros
Símbolo: Losango com asterisco (✳)
Comportamento:
- Expressão define quantos/quais caminhos ativar
```

**XML BPMN:**
```xml
<!-- Complex Gateway -->
<bpmn:complexGateway id="Gateway_Complexo" name="Lógica especial">
  <bpmn:incoming>Flow_1</bpmn:incoming>
  <bpmn:incoming>Flow_2</bpmn:incoming>
  <bpmn:incoming>Flow_3</bpmn:incoming>
  <bpmn:outgoing>Flow_Saida</bpmn:outgoing>
  <bpmn:activationCondition xsi:type="bpmn:tFormalExpression">
    count(incoming) >= 2
  </bpmn:activationCondition>
</bpmn:complexGateway>
```

---

## 4. ARTEFATOS (Artifacts)

Artefatos fornecem informação adicional sem afetar o fluxo.

### 4.1 Data Object

Representa dados usados ou produzidos por atividades.

| Variante | Símbolo | Uso |
|----------|---------|-----|
| **Data Object** | Documento | Dado genérico |
| **Data Input** | Documento com seta entrando | Entrada de dados |
| **Data Output** | Documento com seta saindo | Saída de dados |
| **Collection** | Documento com linhas | Coleção de dados |

**XML BPMN:**
```xml
<!-- Data Object -->
<bpmn:dataObject id="DataObject_Pedido" name="Pedido" />

<bpmn:dataObjectReference id="DataRef_Pedido" name="Pedido" dataObjectRef="DataObject_Pedido" />

<!-- Associação com tarefa -->
<bpmn:userTask id="Task_Processar" name="Processar pedido">
  <bpmn:ioSpecification>
    <bpmn:dataInput id="Input_Pedido" name="Pedido" />
    <bpmn:dataOutput id="Output_PedidoProcessado" name="Pedido Processado" />
  </bpmn:ioSpecification>
  <bpmn:dataInputAssociation id="DIA_1">
    <bpmn:sourceRef>DataRef_Pedido</bpmn:sourceRef>
    <bpmn:targetRef>Input_Pedido</bpmn:targetRef>
  </bpmn:dataInputAssociation>
</bpmn:userTask>
```

### 4.2 Data Store

Representa repositório de dados persistente.

**XML BPMN:**
```xml
<!-- Data Store -->
<bpmn:dataStoreReference id="DataStore_BD" name="Banco de Dados" />

<!-- Associação com tarefa -->
<bpmn:dataOutputAssociation id="DOA_1">
  <bpmn:targetRef>DataStore_BD</bpmn:targetRef>
</bpmn:dataOutputAssociation>
```

### 4.3 Group

Agrupa elementos visualmente (sem efeito no fluxo).

**XML BPMN:**
```xml
<bpmn:group id="Group_1" categoryValueRef="CategoryValue_Fase1" />

<bpmn:category id="Category_1" name="Fases">
  <bpmn:categoryValue id="CategoryValue_Fase1" value="Fase 1 - Preparação" />
</bpmn:category>
```

### 4.4 Text Annotation

Comentários e notas no diagrama.

**XML BPMN:**
```xml
<bpmn:textAnnotation id="Note_1">
  <bpmn:text>Prazo máximo: 48 horas</bpmn:text>
</bpmn:textAnnotation>

<bpmn:association id="Assoc_1" sourceRef="Task_1" targetRef="Note_1" />
```

---

## 5. CONNECTING OBJECTS

### 5.1 Sequence Flow

Conecta elementos dentro do mesmo pool.

| Tipo | Linha | Uso |
|------|-------|-----|
| **Normal** | Sólida com seta | Fluxo padrão |
| **Conditional** | Sólida com losango e seta | Com condição |
| **Default** | Sólida com barra e seta | Caminho padrão |

**XML BPMN:**
```xml
<!-- Normal -->
<bpmn:sequenceFlow id="Flow_1" sourceRef="Task_1" targetRef="Task_2" />

<!-- Conditional -->
<bpmn:sequenceFlow id="Flow_Cond" sourceRef="Gateway_1" targetRef="Task_2" name="Aprovado">
  <bpmn:conditionExpression xsi:type="bpmn:tFormalExpression">
    ${aprovado == true}
  </bpmn:conditionExpression>
</bpmn:sequenceFlow>

<!-- Default (indicado no gateway) -->
<bpmn:exclusiveGateway id="Gateway_1" default="Flow_Default">
  ...
</bpmn:exclusiveGateway>
<bpmn:sequenceFlow id="Flow_Default" sourceRef="Gateway_1" targetRef="Task_Outro" />
```

### 5.2 Message Flow

Conecta elementos entre pools diferentes (comunicação).

```
Linha: Tracejada com seta aberta
Uso: Troca de mensagens entre participantes
Restrição: Não pode conectar elementos no mesmo pool
```

**XML BPMN:**
```xml
<bpmn:messageFlow id="MsgFlow_1"
  sourceRef="Task_EnviarPedido"
  targetRef="Task_ReceberPedido"
  messageRef="Message_Pedido" />
```

### 5.3 Association

Conecta artefatos a elementos de fluxo.

| Tipo | Linha | Uso |
|------|-------|-----|
| **Non-Directional** | Pontilhada | Associação genérica |
| **Directional** | Pontilhada com seta | Indica direção |
| **Bi-Directional** | Pontilhada com setas | Bidirecional |

**XML BPMN:**
```xml
<bpmn:association id="Assoc_1"
  associationDirection="None"
  sourceRef="Task_1"
  targetRef="TextAnnotation_1" />

<bpmn:association id="Assoc_2"
  associationDirection="One"
  sourceRef="DataObject_1"
  targetRef="Task_1" />
```

### 5.4 Data Association

Conecta Data Objects a atividades.

**XML BPMN:**
```xml
<!-- Input -->
<bpmn:dataInputAssociation id="DIA_1">
  <bpmn:sourceRef>DataRef_Entrada</bpmn:sourceRef>
  <bpmn:targetRef>Input_Task</bpmn:targetRef>
</bpmn:dataInputAssociation>

<!-- Output -->
<bpmn:dataOutputAssociation id="DOA_1">
  <bpmn:sourceRef>Output_Task</bpmn:sourceRef>
  <bpmn:targetRef>DataRef_Saida</bpmn:targetRef>
</bpmn:dataOutputAssociation>
```

---

## 6. SWIMLANES

### 6.1 Pool

Representa um participante do processo (organização, papel, sistema).

| Tipo | Uso |
|------|-----|
| **White Box** | Pool expandido com detalhes do processo |
| **Black Box** | Pool colapsado (só mostra interações) |

**XML BPMN:**
```xml
<bpmn:collaboration id="Collab_1">
  <bpmn:participant id="Pool_Empresa" name="Empresa XYZ" processRef="Process_Empresa" />
  <bpmn:participant id="Pool_Cliente" name="Cliente" /> <!-- Black Box, sem processRef -->
</bpmn:collaboration>

<bpmn:process id="Process_Empresa" isExecutable="false">
  <!-- Conteúdo do processo -->
</bpmn:process>
```

### 6.2 Lane

Subdivide um pool para organizar atividades por papel, departamento, etc.

**XML BPMN:**
```xml
<bpmn:laneSet id="LaneSet_1">
  <bpmn:lane id="Lane_Vendas" name="Vendas">
    <bpmn:flowNodeRef>Task_1</bpmn:flowNodeRef>
    <bpmn:flowNodeRef>Task_2</bpmn:flowNodeRef>
  </bpmn:lane>

  <bpmn:lane id="Lane_Financeiro" name="Financeiro">
    <bpmn:flowNodeRef>Task_3</bpmn:flowNodeRef>
    <bpmn:flowNodeRef>Task_4</bpmn:flowNodeRef>

    <!-- Lanes aninhadas -->
    <bpmn:childLaneSet id="ChildLaneSet_1">
      <bpmn:lane id="Lane_Cobranca" name="Cobrança">
        <bpmn:flowNodeRef>Task_5</bpmn:flowNodeRef>
      </bpmn:lane>
      <bpmn:lane id="Lane_Pagamentos" name="Pagamentos">
        <bpmn:flowNodeRef>Task_6</bpmn:flowNodeRef>
      </bpmn:lane>
    </bpmn:childLaneSet>
  </bpmn:lane>
</bpmn:laneSet>
```

---

## 7. REFERÊNCIA RÁPIDA DE SÍMBOLOS

### Eventos

```
Start Events (borda fina):
○        None
✉        Message
⏱        Timer
📋       Conditional
△        Signal
⬠        Multiple
⬠+       Parallel Multiple

Intermediate Events (borda dupla):
◎        None (Throwing)
✉/✉      Message (Catching/Throwing)
⏱        Timer (Catching only)
↑        Escalation
📋       Conditional
→        Link
△        Signal
⟲        Compensation
⬠        Multiple

End Events (borda grossa):
●        None
✉        Message
↑        Escalation
⚡       Error
✕        Cancel
⟲        Compensation
△        Signal
◉        Terminate
⬠        Multiple
```

### Atividades

```
Tasks (retângulo arredondado):
□        None/Abstract
👤       User Task
✋       Manual Task
⚙        Service Task
📜       Script Task
📊       Business Rule Task
✉→      Send Task
✉←      Receive Task

Markers (canto inferior):
↻        Loop
≡        Multi-Instance (Parallel)
|||      Multi-Instance (Sequential)
⟲        Compensation
~        Ad-Hoc

Sub-Processes:
[+]      Collapsed
[ ]      Expanded
[---]    Event (borda tracejada)
[[]]     Transaction (borda dupla)
```

### Gateways (losango)

```
◇        Exclusive (XOR) - vazio ou com X
◇○       Inclusive (OR)
◇+       Parallel (AND)
◇⬠       Event-Based
◇✳       Complex
```

### Connecting Objects

```
──▶      Sequence Flow (sólida)
◇─▶      Conditional Flow (losango no início)
/──▶     Default Flow (barra no início)
- -▶     Message Flow (tracejada, seta aberta)
·····    Association (pontilhada)
```

### Artifacts

```
📄       Data Object
📁       Data Store
[   ]    Group (retângulo tracejado)
[___]    Text Annotation
```

---

## 8. MENSAGENS E SINAIS

### Mensagens (Message)

Comunicação específica entre dois participantes.

```xml
<bpmn:message id="Message_Pedido" name="Pedido de Compra" />
<bpmn:message id="Message_Confirmacao" name="Confirmação de Recebimento" />
```

### Sinais (Signal)

Comunicação broadcast para todos os participantes interessados.

```xml
<bpmn:signal id="Signal_Alerta" name="Alerta de Estoque Baixo" />
<bpmn:signal id="Signal_Promocao" name="Nova Promoção Ativa" />
```

### Erros (Error)

Condições de erro específicas para tratamento.

```xml
<bpmn:error id="Error_Validacao" name="Erro de Validação" errorCode="VAL001" />
<bpmn:error id="Error_Timeout" name="Timeout Expirado" errorCode="TIME001" />
```

### Escalation

Comunicação hierárquica para níveis superiores.

```xml
<bpmn:escalation id="Escalation_Urgente" name="Pedido Urgente" escalationCode="URG001" />
```
