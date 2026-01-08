# Notação Visual BPMN 2.0

Especificação visual completa conforme **ISO/IEC 19510:2013**.

---

## ⚠️ IMPORTANTE: Notação Obrigatória vs Opcional

A ISO BPMN 2.0 define claramente o que é **OBRIGATÓRIO** e o que é **OPCIONAL**:

### OBRIGATÓRIO (Normativo)
| Aspecto | Requisito |
|---------|-----------|
| **Formas** | Círculos para eventos, retângulos arredondados para atividades, losangos para gateways |
| **Marcadores** | Símbolos específicos para cada tipo de evento/tarefa/gateway |
| **Bordas** | Fina para Start, dupla para Intermediate, grossa para End |
| **Conectores** | Sólido para Sequence Flow, tracejado para Message Flow |

### OPCIONAL (Não-Normativo)
| Aspecto | Requisito |
|---------|-----------|
| **Cores** | Podem ser usadas mas diagrama DEVE ser compreensível sem cores |
| **Dimensões exatas** | ISO sugere proporções, não pixels exatos |
| **Posicionamento** | Esquerda para direita é convenção, não obrigação |

### REGRA DE OURO
> Um diagrama BPMN válido deve ser 100% compreensível usando **apenas formas e marcadores em preto e branco**. Cores são para melhorar legibilidade, nunca para transmitir semântica.

---

## 1. FORMAS BASE

### 1.1 Eventos - Círculos

| Tipo | Borda | Espessura | Preenchimento |
|------|-------|-----------|---------------|
| **Start Event** | Simples | Fina (1-2px) | Branco/Transparente |
| **Intermediate Event** | Dupla | Fina (1-2px) | Branco/Transparente |
| **End Event** | Simples | Grossa (3-4px) | Branco/Transparente |

**Dimensões Padrão:**
- Diâmetro: 30-36 pixels
- Proporção: Círculo perfeito (1:1)

### 1.2 Atividades - Retângulos Arredondados

| Tipo | Borda | Cantos | Preenchimento |
|------|-------|--------|---------------|
| **Task** | Simples | Arredondados (8-10px radius) | Branco |
| **Sub-Process** | Simples | Arredondados | Branco |
| **Call Activity** | Grossa | Arredondados | Branco |
| **Event Sub-Process** | Tracejada | Arredondados | Branco |
| **Transaction** | Dupla | Arredondados | Branco |

**Dimensões Padrão:**
- Largura: 100-120 pixels
- Altura: 60-80 pixels
- Proporção: ~1.5:1

### 1.3 Gateways - Losangos

| Tipo | Forma | Preenchimento |
|------|-------|---------------|
| **Todos** | Losango (45° rotacionado) | Branco |

**Dimensões Padrão:**
- Diagonal: 42-50 pixels
- Proporção: Quadrado rotacionado (1:1)

### 1.4 Dados - Documentos e Cilindros

| Tipo | Forma | Característica |
|------|-------|----------------|
| **Data Object** | Retângulo com canto dobrado | Canto superior direito |
| **Data Store** | Cilindro | Representação de banco de dados |

---

## 2. MARCADORES DE EVENTOS (Event Markers)

### 2.1 Posição dos Marcadores
- Centralizados dentro do círculo do evento
- Tamanho proporcional ao círculo (60-70% do diâmetro interno)

### 2.2 Símbolos por Tipo de Evento

#### Message (Mensagem)
```
┌─────┐
│     │  Envelope
└─────┘

Start/Catching: Contorno vazio
Throwing/End: Preenchido sólido
```

#### Timer (Tempo)
```
  12
9 ─┼─ 3   Relógio com ponteiros
  6
```

#### Error (Erro)
```
 /\
/  \    Raio/Relâmpago
\  /
 \/
```

#### Cancel (Cancelamento)
```
 ╲ ╱
  ╳     X grosso
 ╱ ╲
```

#### Compensation (Compensação)
```
◀◀      Duas setas para esquerda (rewind)
```

#### Conditional (Condicional)
```
┌───┐
├───┤   Documento com linhas
├───┤
└───┘
```

#### Link (Ligação)
```
  ▶     Seta para direita (Catching)
  ◀     Seta para esquerda (Throwing - não usado)
```

#### Signal (Sinal)
```
  △     Triângulo apontando para cima
  ▲     Preenchido para Throwing/End
```

#### Terminate (Terminar)
```
  ●     Círculo preenchido sólido
```

#### Escalation (Escalação)
```
  ↑     Seta para cima (ponta de lança)
  ⬆     Preenchida para Throwing/End
```

#### Multiple (Múltiplo)
```
  ⬠     Pentágono
```

#### Parallel Multiple
```
  ⬠     Pentágono com + interno
  +
```

---

## 3. MARCADORES DE ATIVIDADES (Activity Markers)

### 3.1 Posição
- Centro inferior da atividade
- Podem ser combinados (lado a lado)

### 3.2 Marcadores de Loop

#### Standard Loop
```
  ↻     Seta circular (sentido horário)
```
- Indica repetição condicional
- Loop while/until

#### Multi-Instance Parallel
```
 │││    Três linhas verticais
```
- Múltiplas instâncias executando simultaneamente

#### Multi-Instance Sequential
```
 ═══    Três linhas horizontais
```
- Múltiplas instâncias executando em sequência

### 3.3 Outros Marcadores

#### Compensation
```
 ◀◀     Duas setas para esquerda
```
- Atividade de compensação

#### Ad-Hoc
```
  ~     Til
```
- Ordem flexível de execução

#### Sub-Process Collapsed
```
  +     Sinal de mais em caixa
 [+]
```
- Indica subprocesso colapsado

---

## 4. MARCADORES DE TAREFAS (Task Type Markers)

### 4.1 Posição
- Canto superior esquerdo da tarefa
- Tamanho: ~16x16 pixels

### 4.2 Símbolos por Tipo

#### User Task
```
 ○
/|\     Figura humana estilizada
/ \
```

#### Service Task
```
⚙⚙      Duas engrenagens entrelaçadas
```

#### Script Task
```
┌───┐
│═══│   Documento com linhas de código
│═══│
└───┘
```

#### Business Rule Task
```
┌─┬─┐
├─┼─┤   Tabela/Grade
└─┴─┘
```

#### Send Task
```
◢       Envelope sólido/preenchido
```

#### Receive Task
```
◱       Envelope contorno vazio
```

#### Manual Task
```
 ✋     Mão aberta
```

---

## 5. MARCADORES DE GATEWAY

### 5.1 Posição
- Centro do losango
- Tamanho proporcional (50-60% da diagonal)

### 5.2 Símbolos

#### Exclusive (XOR)
```
  ╳     X (ou vazio em algumas notações)
```

#### Inclusive (OR)
```
  ○     Círculo grosso
```

#### Parallel (AND)
```
  +     Cruz/Mais
```

#### Event-Based
```
  ◇     Losango interno
  ○     Com círculo
```
- Exclusive Event-Based: Pentágono dentro do círculo
- Parallel Event-Based: + dentro do círculo

#### Complex
```
  ✳     Asterisco (6-8 pontas)
```

---

## 6. CONECTORES (Connecting Objects)

### 6.1 Sequence Flow
```
━━━━━━━▶

Linha: Sólida contínua
Seta: Preenchida, fechada
Espessura: 1-2px
```

#### Conditional Flow
```
◇━━━━━▶

Linha: Sólida com losango na origem
Losango: Pequeno, vazio
```

#### Default Flow
```
╱━━━━━▶

Linha: Sólida com barra diagonal na origem
Barra: Pequena, inclinada
```

### 6.2 Message Flow
```
○- - - - -▷

Linha: Tracejada
Seta: Aberta (não preenchida)
Origem: Círculo pequeno
Espessura: 1px
```

### 6.3 Association
```
·············>

Linha: Pontilhada
Seta: Opcional (aberta)
Espessura: 1px
```

### 6.4 Data Association
```
·······▶

Linha: Pontilhada
Seta: Preenchida (direção do fluxo de dados)
```

---

## 7. SWIMLANES

### 7.1 Pool

```
┌────────────────────────────────────────┐
│                                        │
│  Nome do Pool                          │
│                                        │
│  ┌──────────────────────────────────┐  │
│  │                                  │  │
│  │    Conteúdo do processo          │  │
│  │                                  │  │
│  └──────────────────────────────────┘  │
│                                        │
└────────────────────────────────────────┘
```

**Características:**
- Retângulo com cantos retos
- Nome na lateral esquerda (vertical) ou topo
- Borda: Sólida, 1-2px

#### Black Box Pool (Colapsado)
```
┌────────────────────────────────────────┐
│  Nome do Participante                  │
└────────────────────────────────────────┘
```
- Apenas cabeçalho, sem conteúdo visível
- Usado para participantes externos

### 7.2 Lane

```
┌─────────┬──────────────────────────────┐
│         │                              │
│  Lane 1 │    Atividades do Lane 1      │
│         │                              │
├─────────┼──────────────────────────────┤
│         │                              │
│  Lane 2 │    Atividades do Lane 2      │
│         │                              │
└─────────┴──────────────────────────────┘
```

**Características:**
- Divisão horizontal ou vertical do Pool
- Nome na lateral (header)
- Separador: Linha sólida

---

## 8. ARTEFATOS

### 8.1 Data Object
```
┌────────┐
│      ╱ │    Retângulo com canto dobrado
│     ╱──┤    (canto superior direito)
│        │
│        │
└────────┘
```

**Variantes:**
- Collection: Três linhas horizontais na base
- Input: Seta entrando no topo
- Output: Seta saindo do topo

### 8.2 Data Store
```
    ╭──────────╮
    │          │
    ╰──────────╯    Cilindro (banco de dados)
    │          │
    ╰──────────╯
```

### 8.3 Group
```
┌ ─ ─ ─ ─ ─ ─ ─ ─ ┐
                    Retângulo com borda tracejada
│                 │ Cantos arredondados
                    Agrupa elementos visualmente
└ ─ ─ ─ ─ ─ ─ ─ ─ ┘
```

### 8.4 Text Annotation
```
    │ Texto da anotação
    │ pode ter múltiplas linhas
    │
```
- Linha vertical na esquerda (bracket)
- Conectada por association

---

## 9. CORES (Conforme ISO)

### 9.1 Cores Padrão ISO

A especificação ISO BPMN 2.0 **não define cores obrigatórias**. As cores são:
- **Opcionais** para diferenciação visual
- **Não semânticas** (não têm significado definido)

### 9.2 Convenções Comuns (Não-normativas)

| Elemento | Cor Sugerida | Uso |
|----------|--------------|-----|
| Eventos | Verde (start), Vermelho (end), Amarelo (intermediate) | Ciclo de vida |
| Tarefas | Azul | Atividades humanas |
| Serviços | Cinza | Automação |
| Erros | Vermelho | Exceções |
| Compensação | Laranja | Rollback |

### 9.3 Boas Práticas de Cores

1. **Consistência**: Use a mesma cor para o mesmo significado
2. **Contraste**: Garanta legibilidade do texto
3. **Acessibilidade**: Não dependa apenas de cor para transmitir informação
4. **Documentação**: Inclua legenda se usar cores customizadas

---

## 10. DIMENSÕES E ESPAÇAMENTO

### 10.1 Tamanhos Recomendados

| Elemento | Largura | Altura |
|----------|---------|--------|
| Task | 100-120px | 60-80px |
| Gateway | 42-50px | 42-50px |
| Event | 30-36px | 30-36px |
| Sub-Process | 150-300px | 100-200px |
| Pool (largura) | 800-1600px | - |
| Lane (altura) | - | 150-250px |

### 10.2 Espaçamento

| Entre | Distância |
|-------|-----------|
| Elementos horizontais | 40-80px |
| Elementos verticais | 40-60px |
| Lanes | 0 (encostadas) |
| Margem do Pool | 20-30px |

### 10.3 Alinhamento

- **Horizontal**: Centro dos elementos alinhado
- **Vertical**: Base ou centro alinhado
- **Fluxo**: Esquerda para direita, Topo para baixo

---

## 11. TEXTO E LABELS

### 11.1 Posição dos Labels

| Elemento | Posição do Label |
|----------|------------------|
| Task | Centro do retângulo |
| Event | Abaixo do círculo |
| Gateway | Abaixo ou ao lado |
| Sequence Flow | Acima da linha |
| Pool | Header lateral ou topo |
| Lane | Header lateral |

### 11.2 Formatação

- **Fonte**: Sans-serif (Arial, Helvetica)
- **Tamanho**: 10-12pt para elementos, 12-14pt para headers
- **Alinhamento**: Centralizado
- **Quebra**: Automática em elementos

### 11.3 Convenções de Nomenclatura

| Elemento | Convenção | Exemplo |
|----------|-----------|---------|
| Task | Verbo + Objeto | "Aprovar pedido" |
| Event | Substantivo | "Pedido recebido" |
| Gateway | Pergunta | "Aprovado?" |
| Pool | Nome do participante | "Cliente" |
| Lane | Papel/Departamento | "Financeiro" |

---

## 12. BOUNDARY EVENTS - VISUAL

### 12.1 Posicionamento

```
┌─────────────────────────┐
│                         │
│      Atividade          │
│                         │
│                    ◎────┼──▶  Boundary Event
└─────────────────────────┘
```

- **Posição**: Na borda da atividade
- **50% dentro, 50% fora** da borda

### 12.2 Tipos Visuais

#### Interrupting
```
◎     Borda dupla contínua
```

#### Non-Interrupting
```
◌     Borda dupla tracejada
```

---

## 13. DIAGRAMAS BPMN DI

### 13.1 Estrutura do Diagrama

```xml
<bpmndi:BPMNDiagram id="Diagram_1">
  <bpmndi:BPMNPlane id="Plane_1" bpmnElement="Process_1">

    <!-- Shapes (formas) -->
    <bpmndi:BPMNShape id="Shape_1" bpmnElement="Task_1">
      <dc:Bounds x="100" y="100" width="100" height="80" />
    </bpmndi:BPMNShape>

    <!-- Edges (conexões) -->
    <bpmndi:BPMNEdge id="Edge_1" bpmnElement="Flow_1">
      <di:waypoint x="200" y="140" />
      <di:waypoint x="300" y="140" />
    </bpmndi:BPMNEdge>

    <!-- Labels -->
    <bpmndi:BPMNLabel>
      <dc:Bounds x="150" y="180" width="50" height="20" />
    </bpmndi:BPMNLabel>

  </bpmndi:BPMNPlane>
</bpmndi:BPMNDiagram>
```

### 13.2 Coordenadas

- **Origem**: Canto superior esquerdo (0,0)
- **X**: Cresce para direita
- **Y**: Cresce para baixo
- **Unidade**: Pixels

### 13.3 Waypoints para Edges

```xml
<!-- Linha reta -->
<di:waypoint x="200" y="140" />
<di:waypoint x="300" y="140" />

<!-- Linha com curva -->
<di:waypoint x="200" y="100" />
<di:waypoint x="250" y="100" />
<di:waypoint x="250" y="200" />
<di:waypoint x="300" y="200" />
```

---

## 14. EXTENSÕES VISUAIS (bioc)

### 14.1 Cores com Namespace bioc

```xml
<bpmndi:BPMNShape id="Shape_1" bpmnElement="Task_1"
  bioc:stroke="#1E88E5"
  bioc:fill="#BBDEFB">
  <dc:Bounds x="100" y="100" width="100" height="80" />
</bpmndi:BPMNShape>
```

### 14.2 Atributos Disponíveis

| Atributo | Descrição | Exemplo |
|----------|-----------|---------|
| `bioc:stroke` | Cor da borda | `#1E88E5` |
| `bioc:fill` | Cor de preenchimento | `#BBDEFB` |

---

## 15. CHECKLIST DE CONFORMIDADE VISUAL

### Para cada diagrama, verificar:

- [ ] Eventos com forma circular correta (Start fino, Intermediate duplo, End grosso)
- [ ] Marcadores de evento corretos e centralizados
- [ ] Tarefas com cantos arredondados
- [ ] Marcadores de tarefa no canto superior esquerdo
- [ ] Gateways em forma de losango
- [ ] Marcadores de gateway centralizados
- [ ] Sequence flows com seta preenchida
- [ ] Message flows tracejados com seta aberta
- [ ] Associations pontilhadas
- [ ] Labels posicionados corretamente
- [ ] Boundary events 50% dentro/fora da atividade
- [ ] Pools e Lanes com headers identificados
- [ ] Espaçamento adequado entre elementos
- [ ] Fluxo geral da esquerda para direita
