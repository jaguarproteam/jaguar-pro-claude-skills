# Análise de Grandes Volumes de Dados para Modelagem BPMN

Metodologia para extrair processos de negócio a partir de grandes volumes de conversas, e-mails ou documentos, considerando limitações de contexto/tokens.

---

## 1. AVALIAÇÃO INICIAL

### 1.1 Diagnóstico do Volume

Antes de qualquer análise, avaliar:

```bash
# Contar arquivos
ls -la *.html *.txt *.json | wc -l

# Tamanho total
du -sh pasta_conversas/

# Amostra de estrutura
head -100 arquivo_exemplo.html
```

### 1.2 Perguntas de Diagnóstico

| Pergunta | Por quê importa |
|----------|-----------------|
| Quantas conversas/arquivos? | Define estratégia de amostragem |
| Tamanho médio por arquivo? | Define quantos cabem por lote |
| Formato dos dados? | HTML, TXT, JSON, CSV |
| Há metadados? | Data, participantes, assunto |
| Precisa analisar mídia? | Geralmente não - só texto |
| Período coberto? | Para estratificação temporal |

### 1.3 Cálculo de Viabilidade

**Limitações típicas:**
- Contexto do modelo: ~100-200K tokens
- Texto por conversa: ~500-5000 tokens (varia muito)
- Regra prática: 20-50 conversas por lote de análise

**Fórmula de estimativa:**
```
Lotes necessários = Total de conversas / Conversas por lote
Agentes paralelos = Mínimo(Lotes, 5-10)
```

---

## 2. ESTRATÉGIA DE AMOSTRAGEM

### 2.1 Quando Usar Amostragem

| Volume | Estratégia |
|--------|------------|
| < 50 conversas | Analisar todas |
| 50-500 conversas | Amostragem estratificada |
| 500-5000 conversas | Amostragem + análise paralela |
| > 5000 conversas | Amostragem agressiva + múltiplas rodadas |

### 2.2 Tipos de Amostragem

#### Aleatória Simples
```
Selecionar N conversas aleatoriamente
- Bom para: Volume homogêneo
- Ruim para: Conversas com padrões diferentes
```

#### Estratificada por Tempo
```
Dividir por período e selecionar de cada estrato:
- Semana 1: 10 conversas
- Semana 2: 10 conversas
- ...
Bom para: Capturar variações sazonais
```

#### Estratificada por Participante
```
Agrupar por tipo de cliente/atendente:
- Clientes novos: 15 conversas
- Clientes recorrentes: 15 conversas
- Casos de suporte: 15 conversas
Bom para: Capturar diferentes jornadas
```

#### Por Tamanho/Complexidade
```
Selecionar conversas de diferentes tamanhos:
- Curtas (< 20 msgs): Casos simples
- Médias (20-50 msgs): Casos típicos
- Longas (> 50 msgs): Casos complexos
Bom para: Capturar exceções e fluxos alternativos
```

### 2.3 Tamanho da Amostra Recomendado

| Objetivo | Tamanho Mínimo |
|----------|----------------|
| Identificar processos principais | 30-50 conversas |
| Mapear variações e exceções | 80-150 conversas |
| Documentação completa | 150-300 conversas |
| Validação estatística | 300+ conversas |

---

## 3. PROCESSAMENTO PARALELO COM AGENTES

### 3.1 Arquitetura de Análise

```
┌─────────────────────────────────────────────────────────┐
│                    COORDENADOR                          │
│  (Claude principal - orquestra e consolida)             │
└─────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │ Agente 1 │    │ Agente 2 │    │ Agente 3 │
    │ Lote A   │    │ Lote B   │    │ Lote C   │
    └──────────┘    └──────────┘    └──────────┘
          │               │               │
          ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │Resultados│    │Resultados│    │Resultados│
    │ Parciais │    │ Parciais │    │ Parciais │
    └──────────┘    └──────────┘    └──────────┘
                          │
                          ▼
              ┌─────────────────────┐
              │    CONSOLIDAÇÃO     │
              │ (Claude principal)  │
              └─────────────────────┘
                          │
                          ▼
              ┌─────────────────────┐
              │  PROCESSOS AS-IS    │
              │    MODELADOS        │
              └─────────────────────┘
```

### 3.2 Divisão em Lotes

**Critérios para divisão:**
1. Tamanho similar (em tokens/caracteres)
2. Diversidade dentro de cada lote
3. Sem dependências entre lotes

**Exemplo de divisão para 100 conversas:**
```
Lote 1: Conversas 1-33 (clientes tipo A)
Lote 2: Conversas 34-66 (clientes tipo B)
Lote 3: Conversas 67-100 (casos especiais)
```

### 3.3 Template de Prompt para Agentes

O prompt para cada agente deve conter:

```markdown
## Tarefa: Análise de Conversas para Modelagem BPMN

Você receberá [N] conversas de [CONTEXTO].

### Objetivo
Analisar as conversas e identificar:
1. Processos de negócio existentes
2. Etapas/atividades de cada processo
3. Atores envolvidos (quem faz o quê)
4. Pontos de decisão (onde há bifurcações)
5. Problemas/exceções recorrentes
6. Sistemas/ferramentas mencionados

### Formato de Saída Esperado

Para CADA PROCESSO identificado, fornecer:

#### PROCESSO: [Nome do Processo]

**Escopo:**
- Início: [O que dispara o processo]
- Fim: [Como o processo termina]

**Atores:**
- [Ator 1]: [Papel/responsabilidade]
- [Ator 2]: [Papel/responsabilidade]

**Etapas Principais:**
1. [Etapa 1] - Ator: X - Canal: Y
2. [Etapa 2] - Ator: X - Canal: Y
...

**Pontos de Decisão:**
- [Decisão 1]: Opções A, B, C
- [Decisão 2]: Opções X, Y

**Exceções/Problemas:**
- [Problema 1]: Como é tratado
- [Problema 2]: Como é tratado

**Sistemas/Ferramentas:**
- [Sistema 1]: Para que é usado
- [Sistema 2]: Para que é usado

**Observações:**
- [Insights relevantes]
- [Padrões notados]
```

### 3.4 Lançamento de Agentes Paralelos

Usar a ferramenta **Task** com múltiplas invocações simultâneas:

```
Task 1: description="Analisar lote 1", subagent_type="general-purpose"
Task 2: description="Analisar lote 2", subagent_type="general-purpose"
Task 3: description="Analisar lote 3", subagent_type="general-purpose"
```

**IMPORTANTE:** Lançar TODOS os agentes em UMA ÚNICA mensagem para execução paralela.

### 3.5 Recuperação de Resultados

Após os agentes completarem, usar **TaskOutput** para coletar:

```
TaskOutput: task_id="[ID do agente 1]"
TaskOutput: task_id="[ID do agente 2]"
TaskOutput: task_id="[ID do agente 3]"
```

---

## 4. CONSOLIDAÇÃO DOS RESULTADOS

### 4.1 Processo de Consolidação

1. **Coletar outputs** de todos os agentes
2. **Identificar processos únicos** (remover duplicatas)
3. **Mesclar informações** de diferentes lotes sobre o mesmo processo
4. **Resolver conflitos** (diferentes visões do mesmo processo)
5. **Criar lista unificada** de processos para modelagem

### 4.2 Template de Consolidação

```markdown
## PROCESSOS IDENTIFICADOS (Consolidado)

### Processo 1: [Nome]
- Identificado em: Lote 1, Lote 3
- Frequência: Alta (aparece em X conversas)
- Variações encontradas: [listar]

### Processo 2: [Nome]
- Identificado em: Lote 2
- Frequência: Média
- Variações encontradas: [listar]

...

### DECISÕES PARA MODELAGEM:
1. Processo X será modelado como principal
2. Processo Y será subprocesso de X
3. Processo Z será modelo separado
```

### 4.3 Critérios para Priorização

| Critério | Peso |
|----------|------|
| Frequência (quantas vezes aparece) | Alto |
| Impacto no negócio | Alto |
| Complexidade | Médio |
| Problemas/exceções associadas | Médio |
| Clareza das etapas | Baixo |

---

## 5. CHECKLIST DA FASE DE ANÁLISE

### Antes de Começar
- [ ] Volume de dados avaliado
- [ ] Formato dos arquivos identificado
- [ ] Estratégia de amostragem definida
- [ ] Número de lotes calculado
- [ ] Template de análise preparado

### Durante a Análise
- [ ] Agentes lançados em paralelo
- [ ] Todos os lotes cobertos
- [ ] Resultados parciais coletados
- [ ] Erros/falhas tratados

### Após a Análise
- [ ] Resultados consolidados
- [ ] Processos únicos identificados
- [ ] Duplicatas removidas
- [ ] Lista priorizada criada
- [ ] Decisões de modelagem tomadas

---

## 6. EXEMPLO REAL: Caso UniFECAF

### Contexto
- **Volume:** ~103.000 mensagens em 3.459 conversas
- **Formato:** JSON exportado do WhatsApp Business
- **Período:** Vários meses de operação

### Estratégia Utilizada

1. **Diagnóstico:**
   - 3.459 conversas totais
   - 14 grupos + 3.445 conversas individuais
   - Média de ~30 mensagens por conversa

2. **Amostragem:**
   - Seleção de ~150 conversas representativas
   - Estratificação por tipo (cliente novo, suporte, financeiro)
   - Inclusão de casos longos (complexos)

3. **Divisão em Lotes:**
   - Lote 1: Conversas de clientes/leads
   - Lote 2: Conversas de clientes/leads (continuação)
   - Lote 3: Conversas internas (equipe, coordenação)

4. **Análise Paralela:**
   - 3 agentes simultâneos
   - Cada um com ~50 conversas
   - Tempo total: ~5 minutos

5. **Consolidação:**
   - 4 processos principais identificados
   - Subprocessos e variações mapeados
   - Priorização por frequência e impacto

### Processos Resultantes

1. **Captação e Matrícula** (mais frequente)
2. **Pós-Venda e Acompanhamento** (segundo mais frequente)
3. **Retenção e Cancelamento** (crítico para negócio)
4. **Análise Curricular** (específico para 2ª graduação)

---

## 7. TROUBLESHOOTING

### Problema: Agente retorna análise incompleta
**Solução:** Reduzir tamanho do lote, aumentar especificidade do prompt

### Problema: Processos duplicados entre lotes
**Solução:** Etapa de consolidação com critérios claros de merge

### Problema: Volume muito grande mesmo após amostragem
**Solução:** Análise em ondas (primeira onda identifica, segunda detalha)

### Problema: Conversas muito curtas/longas
**Solução:** Filtrar por tamanho, tratar extremos separadamente

### Problema: Contexto insuficiente nas conversas
**Solução:** Incluir metadados (data, participantes) no prompt

---

## 8. MÉTRICAS DE QUALIDADE

### Cobertura
- % de tipos de conversa analisados
- % de período temporal coberto
- % de atores/departamentos representados

### Completude
- Todos os processos principais identificados?
- Exceções e variações mapeadas?
- Sistemas e ferramentas listados?

### Consistência
- Processos descritos de forma similar entre lotes?
- Nomenclatura padronizada?
- Nível de detalhe uniforme?
