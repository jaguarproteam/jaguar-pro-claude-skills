---
name: modelagem-bpmn
description: Modela processos de negócio em BPMN 2.0 conforme ISO/IEC 19510:2013. Use quando precisar criar diagramas BPMN, modelar processos AS-IS/TO-BE, analisar conversas para extrair fluxos de trabalho, ou documentar processos existentes. Segue notação visual e regras de conexão da especificação ISO. Gera arquivos .bpmn compatíveis com Camunda Modeler.
allowed-tools:
  - Read
  - Write
  - Grep
  - Glob
  - Bash
  - Task
---

# Modelagem de Processos BPMN 2.0 - ISO/IEC 19510:2013

Skill para modelagem profissional de processos de negócio seguindo **rigorosamente** a especificação ISO BPMN 2.0.

## Referência Normativa

- **ISO/IEC 19510:2013** - Information technology — Object Management Group Business Process Model and Notation (BPMN)
- **OMG BPMN 2.0.2** - Business Process Model and Notation Specification

## Quando Usar

- Criar diagramas BPMN a partir de conversas (WhatsApp, e-mail, etc.)
- Modelar processos AS-IS (estado atual) ou TO-BE (estado futuro)
- Documentar fluxos de trabalho existentes
- Analisar dados não estruturados para extrair processos
- Validar conformidade com a especificação ISO

---

## Arquivos de Referência ISO

### Especificação Completa ISO
| Arquivo | Conteúdo |
|---------|----------|
| [ELEMENTOS_ISO.md](ELEMENTOS_ISO.md) | Catálogo completo de todos os elementos BPMN 2.0 |
| [NOTACAO_VISUAL.md](NOTACAO_VISUAL.md) | Símbolos, marcadores e formas conforme ISO |
| [REGRAS_CONEXAO.md](REGRAS_CONEXAO.md) | Regras de validação de conexões entre elementos |
| [PADROES_WORKFLOW.md](PADROES_WORKFLOW.md) | Padrões de workflow reconhecidos (WPI) |

### Metodologia de Análise
| Arquivo | Conteúdo |
|---------|----------|
| [ANALISE_GRANDES_VOLUMES.md](ANALISE_GRANDES_VOLUMES.md) | **Estratégia para grandes volumes de dados** |

### Guias Práticos
| Arquivo | Conteúdo |
|---------|----------|
| [TEMPLATE.md](TEMPLATE.md) | Template BPMN base para novos processos |
| [DOCUMENTACAO.md](DOCUMENTACAO.md) | Guia de documentação por tipo de elemento |
| [EXEMPLOS.md](EXEMPLOS.md) | Exemplos reais de processos modelados |

---

## Metodologia de Trabalho

### Fase 1: Descoberta e Análise (ver [ANALISE_GRANDES_VOLUMES.md](ANALISE_GRANDES_VOLUMES.md))

**IMPORTANTE:** Antes de analisar, PLANEJAR a estratégia considerando limitações de contexto/tokens.

1. **Diagnóstico Inicial**
   - Avaliar volume total de dados (arquivos, conversas, tamanho)
   - Identificar formato dos dados (HTML, JSON, TXT, CSV)
   - Verificar se há metadados úteis (data, participantes)
   - Calcular viabilidade: quantos lotes serão necessários?

2. **Definir Estratégia de Amostragem** (se volume > 50 itens)
   - Amostragem aleatória simples (volume homogêneo)
   - Amostragem estratificada por tempo (capturar sazonalidade)
   - Amostragem estratificada por tipo (diferentes jornadas)
   - Amostragem por complexidade (curtas, médias, longas)

3. **Dividir em Lotes para Processamento Paralelo**
   - Regra prática: 20-50 conversas por lote
   - Lotes com tamanho similar (em tokens)
   - Diversidade dentro de cada lote
   - Máximo 5-10 agentes paralelos

4. **Lançar Agentes Paralelos** (Task tool)
   - Usar template de prompt padronizado
   - Lançar TODOS em uma única mensagem
   - Cada agente analisa um lote independente
   - Coletar resultados com TaskOutput

5. **Consolidar Resultados**
   - Identificar processos únicos (remover duplicatas)
   - Mesclar informações de diferentes lotes
   - Resolver conflitos entre visões
   - Priorizar por frequência e impacto

6. **Identificar Elementos do Processo** (conforme ISO)
   - **Eventos**: Start, Intermediate, End (com seus triggers/results)
   - **Atividades**: Tasks, Sub-Processes, Call Activities
   - **Gateways**: Exclusive, Inclusive, Parallel, Event-Based, Complex
   - **Dados**: Data Objects, Data Stores
   - **Swimlanes**: Pools, Lanes

7. **Mapear Processos Distintos**
   - Agrupar atividades relacionadas
   - Definir escopo de cada processo
   - Identificar subprocessos e integrações

### Fase 2: Modelagem BPMN (ISO-Compliant)

1. **Estrutura do Arquivo**
   - Usar namespaces corretos (bpmn, bpmndi, dc, di, bioc)
   - Definir pools e lanes por participante
   - Seguir hierarquia: Definitions → Collaboration → Process

2. **Seleção de Elementos** (ver ELEMENTOS_ISO.md)
   - Escolher tipo correto de evento (Message, Timer, Error, etc.)
   - Usar tipo apropriado de tarefa (User, Service, Send, Receive, etc.)
   - Aplicar gateway adequado ao padrão de fluxo

3. **Notação Visual** (ver NOTACAO_VISUAL.md)
   - Formas corretas: círculos (eventos), retângulos arredondados (tarefas), losangos (gateways)
   - Marcadores apropriados: símbolos de tipo de evento/tarefa
   - Conectores corretos: sequence flow (sólido), message flow (tracejado)

4. **Validação de Conexões** (ver REGRAS_CONEXAO.md)
   - Sequence flow apenas dentro do mesmo Pool
   - Message flow apenas entre Pools diferentes
   - Start sem entrada, End sem saída
   - Gateways com split/merge correspondentes

5. **Documentação Obrigatória**
   - Cada elemento DEVE ter `<bpmn:documentation>`
   - Seguir formato estruturado (ver DOCUMENTACAO.md)
   - Incluir Text Annotations para informações visuais

### Fase 3: Validação e Entrega

**Checklist de Conformidade ISO:**

#### Estrutura
- [ ] Processo tem Start Event
- [ ] Processo tem End Event
- [ ] Todos os caminhos terminam em End Event
- [ ] Não há elementos desconectados

#### Elementos
- [ ] Tipos de eventos corretos (Message, Timer, Error, etc.)
- [ ] Tipos de tarefas corretos (User, Service, Manual, etc.)
- [ ] Gateways com marcadores apropriados

#### Conexões
- [ ] Sequence Flows apenas dentro do Pool
- [ ] Message Flows apenas entre Pools
- [ ] Gateways não têm Message Flow
- [ ] Boundary Events anexados corretamente
- [ ] ⚠️ **Event-Based Gateway conecta APENAS a Intermediate Catch Events** (não Tasks!)

#### Atributos de Processo
- [ ] `isExecutable="false"` para modelos AS-IS (documentação)
- [ ] `isExecutable="true"` apenas para modelos TO-BE executáveis

#### Visual
- [ ] Formas corretas para cada elemento
- [ ] Marcadores visíveis e corretos
- [ ] Labels posicionados adequadamente
- [ ] Fluxo da esquerda para direita

#### Documentação
- [ ] Todos os elementos documentados
- [ ] Text Annotations para métricas/KPIs
- [ ] Arquivo abre no Camunda Modeler

#### Permissões (OBRIGATÓRIO)
- [ ] Owner corrigido para $USER:staff
- [ ] Permissões 644 (rw-r--r--)
- [ ] Comando executado: `chown $USER:staff *.bpmn && chmod 644 *.bpmn`

---

## Referência Rápida de Elementos ISO

### Eventos (Círculos)

| Posição | Borda | Trigger/Result |
|---------|-------|----------------|
| Start | Fina | None, Message, Timer, Conditional, Signal, Multiple |
| Intermediate | Dupla | Catching: Message, Timer, Signal, Link, Conditional |
| | | Throwing: None, Message, Signal, Escalation, Link, Compensation |
| End | Grossa | None, Message, Error, Cancel, Compensation, Signal, Terminate |
| Boundary | Dupla | Anexado a atividades (Interrupting/Non-Interrupting) |

### Atividades (Retângulos Arredondados)

| Tipo | Marcador | Uso |
|------|----------|-----|
| User Task | Pessoa | Ação humana com sistema |
| Manual Task | Mão | Trabalho físico |
| Service Task | Engrenagens | Automação/API |
| Script Task | Documento | Execução de código |
| Send Task | Envelope preto | Envio de mensagem |
| Receive Task | Envelope branco | Aguardo de mensagem |
| Business Rule Task | Tabela | Motor de regras |
| Sub-Process | [+] | Processo aninhado |
| Call Activity | Borda grossa | Processo reutilizável |

### Gateways (Losangos)

| Tipo | Marcador | Comportamento |
|------|----------|---------------|
| Exclusive (XOR) | X ou vazio | Um caminho apenas |
| Inclusive (OR) | O (círculo) | Um ou mais caminhos |
| Parallel (AND) | + | Todos os caminhos |
| Event-Based | Pentágono | Baseado em eventos |
| Complex | * (asterisco) | Lógica customizada |

### Conectores

| Tipo | Estilo | Uso |
|------|--------|-----|
| Sequence Flow | ━━▶ (sólido) | Dentro do Pool |
| Message Flow | - -▷ (tracejado) | Entre Pools |
| Association | ····· (pontilhado) | Para artefatos |

---

## Paleta de Cores (Não-normativa)

A ISO não define cores obrigatórias. Convenção sugerida:

| Tipo de Ator | Stroke | Fill | Uso |
|--------------|--------|------|-----|
| Cliente/Lead/Aluno | #1E88E5 | #BBDEFB | Azul - ator externo |
| Comercial/Vendas | #43A047 | #C8E6C9 | Verde - equipe comercial |
| Coordenação/Gestão | #8E24AA | #E1BEE7 | Roxo - gestão |
| Financeiro | #FF8F00 | #FFE0B2 | Laranja - financeiro |
| Suporte/TI | #546E7A | #CFD8DC | Cinza - suporte |
| Sistemas/Automação | #78909C | #ECEFF1 | Cinza claro - sistemas |

---

## Estrutura de Documentação por Elemento

```
ATOR: Quem executa
CANAL: Onde acontece (WhatsApp, Sistema, E-mail)
ENTRADA: O que precisa para iniciar
SAÍDA: O que é produzido
DESCRIÇÃO: O que acontece nesta atividade
TEMPO MÉDIO: Duração estimada
PROBLEMAS COMUNS: Exceções frequentes (opcional)
```

---

## Comandos Úteis

```bash
# Verificar arquivos BPMN criados
ls -la *.bpmn

# Abrir no Camunda Modeler (macOS)
open -a "Camunda Modeler" arquivo.bpmn

# Validar XML
xmllint --noout arquivo.bpmn
```

---

## IMPORTANTE: Correção de Permissões

**SEMPRE** corrigir permissões após criar arquivos BPMN:

```bash
chown $USER:staff *.bpmn && chmod 644 *.bpmn
```

**Por quê?** Arquivos criados pelo Claude Code podem ficar com owner `root` e permissões restritas (`rw-------`), impedindo o usuário de abrir/editar.

**Permissões corretas:**
- Owner: `$USER` (usuário atual)
- Grupo: `staff`
- Modo: `644` (rw-r--r--)

**Incluir na Fase 3 - Validação:**
```bash
# Após criar cada arquivo .bpmn
chown $USER:staff arquivo.bpmn
chmod 644 arquivo.bpmn

# Ou para todos de uma vez
chown $USER:staff *.bpmn && chmod 644 *.bpmn
```

---

## Exemplo de Uso

**Usuário**: "Tenho 100 conversas de WhatsApp exportadas, preciso modelar os processos"

**Abordagem**:
1. Usar Task tool com agentes paralelos para analisar conversas
2. Identificar processos distintos (ex: Vendas, Suporte, Cobrança)
3. Criar arquivo BPMN para cada processo
4. Selecionar elementos corretos conforme ISO (ELEMENTOS_ISO.md)
5. Validar conexões (REGRAS_CONEXAO.md)
6. Aplicar notação visual correta (NOTACAO_VISUAL.md)
7. Documentar cada elemento seguindo o padrão
8. Corrigir permissões dos arquivos

---

## Padrões de Workflow Comuns

Consulte [PADROES_WORKFLOW.md](PADROES_WORKFLOW.md) para:

- Sequence (sequência linear)
- Parallel Split/Join (execução paralela)
- Exclusive/Inclusive Choice (decisões)
- Deferred Choice (baseado em eventos)
- Loops (estruturados e com gateway)
- Multi-Instance (múltiplas instâncias)
- Exception Handling (tratamento de erros)
- Compensation (rollback transacional)
- Request-Reply (comunicação)
- Escalation (escalonamento)

---

## ⚠️ ERROS COMUNS A EVITAR

### 1. Event-Based Gateway conectado a Tasks (ERRO GRAVE)

**O que acontece:** Ao modelar "aguardar resposta do cliente", usar Event-Based Gateway conectando diretamente a User Tasks.

**Por quê está errado:** Event-Based Gateway implementa o padrão "Deferred Choice" (WCP16) - ele ESPERA por eventos externos, não EXECUTA atividades.

**ERRADO:**
```
◇ (Event-Based) ──▶ [User Task: Aprovar]
                ──▶ [User Task: Rejeitar]
```

**CORRETO:**
```
◇ (Event-Based) ──▶ ◎ (Message Catch: Aprovado) ──▶ [Task: Processar]
                ──▶ ◎ (Message Catch: Recusado) ──▶ [Task: Processar]
                ──▶ ◎ (Timer: 7 dias) ──▶ [Task: Escalar]
```

**Regra:** Event-Based Gateway DEVE conectar a:
- Intermediate Message Catch Event
- Intermediate Timer Catch Event
- Intermediate Signal Catch Event
- Intermediate Conditional Catch Event
- Receive Task (ÚNICO tipo de Task permitido)

### 2. isExecutable="true" em modelos AS-IS

**O que acontece:** Usar `isExecutable="true"` em processos que são documentação do estado atual.

**Por quê está errado:** `isExecutable="true"` indica que o processo pode ser executado por um motor BPMN. Modelos AS-IS são documentação, não execução.

**CORRETO:**
- AS-IS (documentação): `isExecutable="false"`
- TO-BE (para automação): `isExecutable="true"`

### 3. Exclusive Gateway sem condições nas saídas

**O que acontece:** Criar Exclusive Gateway com múltiplas saídas mas sem definir as condições.

**Por quê está errado:** Sem condições, não é claro qual caminho será seguido.

**CORRETO:** Sempre documentar as condições em cada fluxo de saída ou usar `default` flow.

### 4. Confundir quando usar cada tipo de Gateway

| Situação | Gateway Correto |
|----------|-----------------|
| "Se valor > 1000, faça X, senão Y" | **Exclusive (XOR)** |
| "Faça A e B em paralelo, depois continue" | **Parallel (AND)** |
| "Faça pelo menos um: A ou B ou ambos" | **Inclusive (OR)** |
| "Aguarde qual evento ocorrer primeiro" | **Event-Based** |

### 5. Sequence Flow entre Pools diferentes

**O que acontece:** Usar linha sólida (Sequence Flow) para conectar elementos em Pools diferentes.

**Por quê está errado:** Sequence Flow só funciona dentro do mesmo Pool. Entre Pools, use Message Flow.

**CORRETO:**
- Dentro do Pool: Sequence Flow (━━▶ sólido)
- Entre Pools: Message Flow (- -▷ tracejado)

### 6. Não usar Intermediate Events após Event-Based Gateway

**O que acontece:** Usar Event-Based Gateway quando na verdade a decisão é baseada em dados já disponíveis.

**Como decidir:**
- Dados JÁ disponíveis para decisão → **Exclusive Gateway**
- Precisa AGUARDAR evento externo → **Event-Based Gateway**

---

## Notação Visual ISO - Obrigatória

A ISO BPMN 2.0 define formas e marcadores **obrigatórios**:

### Formas (OBRIGATÓRIO)

| Elemento | Forma | Não Alterar |
|----------|-------|-------------|
| Eventos | Círculo | Sempre círculo, nunca outra forma |
| Atividades | Retângulo com cantos arredondados | Nunca quadrado ou losango |
| Gateways | Losango (diamante) | Sempre losango |
| Data Objects | Documento com canto dobrado | Forma específica |
| Data Store | Cilindro | Representa base de dados |

### Marcadores de Eventos (OBRIGATÓRIO)

| Trigger | Símbolo | Uso |
|---------|---------|-----|
| Message | Envelope | Comunicação entre participantes |
| Timer | Relógio | Baseado em tempo |
| Error | Raio | Tratamento de erros |
| Signal | Triângulo | Broadcast |
| Conditional | Documento com linhas | Condição de negócio |
| Escalation | Seta para cima | Escalonamento |
| Cancel | X | Cancelamento de transação |
| Compensation | Setas duplas | Rollback |
| Terminate | Círculo preenchido | Encerra todas as instâncias |

### Bordas de Eventos (OBRIGATÓRIO)

| Posição | Borda |
|---------|-------|
| Start Event | Linha fina única |
| Intermediate Catching | Linha dupla fina |
| Intermediate Throwing | Linha dupla fina (marcador preenchido) |
| Boundary Event | Linha dupla (tracejada se non-interrupting) |
| End Event | Linha grossa única |

### Cores (NÃO OBRIGATÓRIO)

Cores são convenção, não especificação ISO. Podem ser usadas para melhorar legibilidade, mas o diagrama DEVE ser compreensível sem cores.
