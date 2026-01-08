# Template BPMN Base

Use este template como ponto de partida para novos processos.

## Estrutura XML Completa

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions
  xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
  xmlns:dc="http://www.omg.org/spec/DD/20100524/DC"
  xmlns:di="http://www.omg.org/spec/DD/20100524/DI"
  xmlns:bioc="http://bpmn.io/schema/bpmn/biocolor/1.0"
  xmlns:color="http://www.omg.org/spec/BPMN/non-normative/color/1.0"
  id="Definitions_{{PROCESS_ID}}"
  targetNamespace="http://bpmn.io/schema/bpmn">

  <!-- ==================== COLABORAÇÃO ==================== -->
  <bpmn:collaboration id="Collaboration_{{PROCESS_ID}}">
    <bpmn:documentation>
PROCESSO: {{NOME_DO_PROCESSO}}

VERSÃO: 1.0
DATA DE MODELAGEM: {{DATA}}
TIPO: AS-IS / TO-BE
FONTE: {{FONTE_DOS_DADOS}}

OBJETIVO DO PROCESSO:
{{DESCRICAO_OBJETIVO}}

ESCOPO:
- Início: {{EVENTO_INICIO}}
- Fim: {{EVENTO_FIM}}

ATORES ENVOLVIDOS:
{{LISTA_ATORES}}

MÉTRICAS DO PROCESSO:
- {{METRICA_1}}
- {{METRICA_2}}

SISTEMAS UTILIZADOS:
{{LISTA_SISTEMAS}}
    </bpmn:documentation>
    <bpmn:participant id="Participant_Main" name="{{NOME_DO_PROCESSO}}" processRef="Process_Main" />
  </bpmn:collaboration>

  <!-- ==================== PROCESSO ==================== -->
  <bpmn:process id="Process_Main" isExecutable="false">

    <!-- LANES -->
    <bpmn:laneSet id="LaneSet_Main">

      <bpmn:lane id="Lane_Ator1" name="{{NOME_ATOR_1}}">
        <bpmn:documentation>
ATOR: {{NOME_ATOR_1}}
PERFIL: {{DESCRICAO_PERFIL}}
RESPONSABILIDADES:
- {{RESPONSABILIDADE_1}}
- {{RESPONSABILIDADE_2}}
CANAIS DE COMUNICAÇÃO: {{CANAIS}}
        </bpmn:documentation>
        <bpmn:flowNodeRef>StartEvent_1</bpmn:flowNodeRef>
        <!-- Adicionar referências dos elementos desta lane -->
      </bpmn:lane>

      <bpmn:lane id="Lane_Ator2" name="{{NOME_ATOR_2}}">
        <bpmn:documentation>
ATOR: {{NOME_ATOR_2}}
PERFIL: {{DESCRICAO_PERFIL}}
RESPONSABILIDADES:
- {{RESPONSABILIDADE_1}}
- {{RESPONSABILIDADE_2}}
FERRAMENTAS: {{FERRAMENTAS}}
        </bpmn:documentation>
        <!-- Adicionar referências dos elementos desta lane -->
      </bpmn:lane>

    </bpmn:laneSet>

    <!-- EVENTOS -->
    <bpmn:startEvent id="StartEvent_1" name="{{NOME_EVENTO_INICIO}}">
      <bpmn:documentation>
EVENTO: Início do processo
GATILHO: {{GATILHO}}
CANAL: {{CANAL}}
PRÉ-REQUISITOS: {{PRE_REQUISITOS}}
FREQUÊNCIA: {{FREQUENCIA}}
      </bpmn:documentation>
      <bpmn:outgoing>Flow_01</bpmn:outgoing>
    </bpmn:startEvent>

    <bpmn:endEvent id="EndEvent_1" name="{{NOME_EVENTO_FIM}}">
      <bpmn:documentation>
EVENTO: Fim do processo
RESULTADO: {{RESULTADO}}
PRÓXIMOS PASSOS: {{PROXIMOS_PASSOS}}
      </bpmn:documentation>
      <bpmn:incoming>Flow_Final</bpmn:incoming>
    </bpmn:endEvent>

    <!-- TAREFAS -->
    <bpmn:userTask id="Task_1" name="{{NOME_TAREFA}}">
      <bpmn:documentation>
ATOR: {{ATOR}}
CANAL: {{CANAL}}
ENTRADA: {{ENTRADA}}
SAÍDA: {{SAIDA}}
DESCRIÇÃO: {{DESCRICAO}}
TEMPO MÉDIO: {{TEMPO}}
      </bpmn:documentation>
      <bpmn:incoming>Flow_01</bpmn:incoming>
      <bpmn:outgoing>Flow_02</bpmn:outgoing>
    </bpmn:userTask>

    <!-- GATEWAYS -->
    <bpmn:exclusiveGateway id="Gateway_1" name="{{PERGUNTA_DECISAO}}">
      <bpmn:documentation>
DECISÃO: {{DESCRICAO_DECISAO}}
CRITÉRIOS:
- SIM: {{CRITERIO_SIM}}
- NÃO: {{CRITERIO_NAO}}
      </bpmn:documentation>
      <bpmn:incoming>Flow_02</bpmn:incoming>
      <bpmn:outgoing>Flow_Sim</bpmn:outgoing>
      <bpmn:outgoing>Flow_Nao</bpmn:outgoing>
    </bpmn:exclusiveGateway>

    <!-- FLUXOS -->
    <bpmn:sequenceFlow id="Flow_01" sourceRef="StartEvent_1" targetRef="Task_1" />
    <bpmn:sequenceFlow id="Flow_02" sourceRef="Task_1" targetRef="Gateway_1" />
    <bpmn:sequenceFlow id="Flow_Sim" name="Sim" sourceRef="Gateway_1" targetRef="..." />
    <bpmn:sequenceFlow id="Flow_Nao" name="Não" sourceRef="Gateway_1" targetRef="..." />

    <!-- TEXT ANNOTATIONS -->
    <bpmn:textAnnotation id="TextAnnotation_1">
      <bpmn:text>{{TEXTO_ANOTACAO}}</bpmn:text>
    </bpmn:textAnnotation>
    <bpmn:association id="Association_1" sourceRef="Task_1" targetRef="TextAnnotation_1" />

  </bpmn:process>

  <!-- ==================== DIAGRAMA VISUAL ==================== -->
  <bpmndi:BPMNDiagram id="BPMNDiagram_Main">
    <bpmndi:BPMNPlane id="BPMNPlane_Main" bpmnElement="Collaboration_{{PROCESS_ID}}">

      <!-- Pool Principal -->
      <bpmndi:BPMNShape id="Participant_Main_di" bpmnElement="Participant_Main" isHorizontal="true">
        <dc:Bounds x="160" y="80" width="1200" height="500" />
      </bpmndi:BPMNShape>

      <!-- Lanes com cores -->
      <bpmndi:BPMNShape id="Lane_Ator1_di" bpmnElement="Lane_Ator1" isHorizontal="true"
        bioc:stroke="#1E88E5" bioc:fill="#BBDEFB">
        <dc:Bounds x="190" y="80" width="1170" height="200" />
      </bpmndi:BPMNShape>

      <bpmndi:BPMNShape id="Lane_Ator2_di" bpmnElement="Lane_Ator2" isHorizontal="true"
        bioc:stroke="#43A047" bioc:fill="#C8E6C9">
        <dc:Bounds x="190" y="280" width="1170" height="200" />
      </bpmndi:BPMNShape>

      <!-- Elementos visuais -->
      <bpmndi:BPMNShape id="StartEvent_1_di" bpmnElement="StartEvent_1"
        bioc:stroke="#1E88E5" bioc:fill="#BBDEFB">
        <dc:Bounds x="242" y="162" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="220" y="205" width="80" height="27" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>

      <!-- Adicionar shapes para cada elemento -->

      <!-- Edges/Conexões -->
      <bpmndi:BPMNEdge id="Flow_01_di" bpmnElement="Flow_01">
        <di:waypoint x="278" y="180" />
        <di:waypoint x="330" y="180" />
      </bpmndi:BPMNEdge>

      <!-- Adicionar edges para cada fluxo -->

    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

## Checklist de Substituição

Substitua os placeholders `{{...}}` pelos valores reais:

| Placeholder | Descrição | Exemplo |
|-------------|-----------|---------|
| `{{PROCESS_ID}}` | ID único do processo | `Captacao_Matricula` |
| `{{NOME_DO_PROCESSO}}` | Nome descritivo | `Captação e Matrícula de Alunos` |
| `{{DATA}}` | Data de criação | `Janeiro/2026` |
| `{{FONTE_DOS_DADOS}}` | Origem das informações | `Conversas WhatsApp Business` |
| `{{NOME_ATOR_N}}` | Nome do ator/lane | `Cliente`, `Consultor Comercial` |
| `{{NOME_TAREFA}}` | Verbo + Substantivo | `Enviar proposta comercial` |
| `{{PERGUNTA_DECISAO}}` | Pergunta do gateway | `Cliente aprovou?` |

## Coordenadas Padrão

### Lanes (largura 1170px cada)
- Lane 1: y=80, height=200
- Lane 2: y=280, height=200
- Lane 3: y=480, height=200
- Lane 4: y=680, height=200

### Elementos
- Start Event: 36x36 pixels
- Tasks: 100x80 pixels
- Gateways: 50x50 pixels
- End Event: 36x36 pixels

### Espaçamento
- Entre elementos horizontais: 50-80px
- Entre lanes verticais: 0 (encostadas)
- Margem esquerda do primeiro elemento: 50px da borda da lane
