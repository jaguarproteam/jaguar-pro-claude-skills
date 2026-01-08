# Guia de Documentação BPMN

Padrões de documentação para cada tipo de elemento BPMN.

## Princípios Gerais

1. **Todo elemento deve ter documentação** - Não deixe nenhum elemento sem `<bpmn:documentation>`
2. **Seja específico** - Evite descrições genéricas
3. **Pense no leitor** - Quem não conhece o processo deve entender
4. **Inclua métricas** - Tempos, taxas, frequências sempre que possível

---

## Documentação do Processo (Collaboration)

```xml
<bpmn:documentation>
PROCESSO: Nome completo do processo

VERSÃO: 1.0
DATA DE MODELAGEM: Mês/Ano
TIPO: AS-IS (Estado Atual) | TO-BE (Estado Futuro)
FONTE: De onde vieram as informações (entrevistas, documentos, conversas)

OBJETIVO DO PROCESSO:
Descrição clara do propósito do processo em 2-3 linhas.
O que ele entrega? Qual problema resolve?

ESCOPO:
- Início: Evento que dispara o processo
- Fim: Resultado final esperado

ATORES ENVOLVIDOS:
- Ator 1: Breve descrição do papel
- Ator 2: Breve descrição do papel

VOLUMES E FREQUÊNCIA:
- Volume médio: X ocorrências por período
- Picos: Quando ocorrem os picos

MÉTRICAS DO PROCESSO:
- Tempo médio de ciclo: X dias/horas
- Taxa de sucesso: X%
- Gargalos conhecidos: Onde ocorrem atrasos

SISTEMAS UTILIZADOS:
- Sistema 1: Para que é usado
- Sistema 2: Para que é usado

DOCUMENTOS RELACIONADOS:
- Políticas, manuais, outros processos relacionados
</bpmn:documentation>
```

---

## Documentação de Lanes (Atores)

```xml
<bpmn:documentation>
ATOR: Nome do ator/papel
PERFIL: Descrição do perfil (cargo, departamento, tipo de pessoa)

RESPONSABILIDADES:
- Responsabilidade principal 1
- Responsabilidade principal 2
- Responsabilidade principal 3

COMPETÊNCIAS NECESSÁRIAS:
- Conhecimento/habilidade 1
- Conhecimento/habilidade 2

CANAIS DE COMUNICAÇÃO:
- Canal 1 (ex: WhatsApp)
- Canal 2 (ex: E-mail)

FERRAMENTAS/SISTEMAS:
- Ferramenta 1: Para que usa
- Ferramenta 2: Para que usa

MÉTRICAS DE DESEMPENHO:
- Tempo de resposta esperado
- Metas/SLAs
</bpmn:documentation>
```

---

## Documentação de Tarefas (Tasks)

### Formato Padrão

```xml
<bpmn:documentation>
ATOR: Quem executa esta tarefa
CANAL: Onde/como a tarefa é realizada (WhatsApp, Sistema X, Presencial)

ENTRADA: O que é necessário para iniciar esta tarefa
- Item de entrada 1
- Item de entrada 2

SAÍDA: O que é produzido ao final desta tarefa
- Item de saída 1
- Item de saída 2

DESCRIÇÃO:
Explicação detalhada do que acontece nesta tarefa.
Inclua o passo a passo se necessário.
Mencione regras de negócio aplicáveis.

REGRAS DE NEGÓCIO:
- Regra 1: Condição e ação
- Regra 2: Condição e ação

TEMPO MÉDIO: X minutos/horas/dias

PROBLEMAS COMUNS:
- Problema 1: Como é tratado
- Problema 2: Como é tratado

SCRIPTS/TEMPLATES: (se aplicável)
- "Texto padrão usado..."
</bpmn:documentation>
```

### Por Tipo de Tarefa

#### User Task (Tarefa Humana)
```xml
ATOR: Nome do executor humano
CANAL: Onde executa (sistema, telefone, presencial)
ENTRADA: Dados/documentos necessários
SAÍDA: Resultado da ação humana
DESCRIÇÃO: O que a pessoa faz manualmente
TEMPO MÉDIO: Quanto demora
DECISÕES: Que julgamentos são necessários
```

#### Send Task (Envio de Mensagem)
```xml
ATOR: Quem envia
CANAL: Meio de comunicação (WhatsApp, E-mail, SMS)
DESTINATÁRIO: Quem recebe
ENTRADA: Informações para compor a mensagem
SAÍDA: Mensagem enviada, confirmação de entrega
DESCRIÇÃO: Conteúdo/propósito da comunicação
TEMPLATE: Modelo de mensagem usado
TEMPO MÉDIO: Tempo de preparação e envio
```

#### Service Task (Tarefa de Sistema)
```xml
SISTEMA: Nome do sistema que executa
INTEGRAÇÃO: APIs/serviços envolvidos
ENTRADA: Dados de entrada para o sistema
SAÍDA: Dados/ações gerados pelo sistema
DESCRIÇÃO: O que o sistema faz automaticamente
REGRAS: Lógica de processamento
TRATAMENTO DE ERROS: O que acontece se falhar
```

#### Manual Task (Tarefa Manual/Física)
```xml
ATOR: Quem executa fisicamente
LOCAL: Onde acontece
ENTRADA: Materiais/informações necessárias
SAÍDA: Resultado físico/tangível
DESCRIÇÃO: Trabalho físico realizado
EQUIPAMENTOS: Ferramentas necessárias
TEMPO MÉDIO: Duração da atividade física
```

---

## Documentação de Gateways

### Gateway Exclusivo (XOR)
```xml
<bpmn:documentation>
DECISÃO: Pergunta que define o caminho (deve ser sim/não ou múltipla escolha)

CRITÉRIOS:
- CAMINHO 1 (nome): Condição que leva a este caminho
- CAMINHO 2 (nome): Condição que leva a este caminho

RESPONSÁVEL: Quem toma a decisão (se humano)
BASE DA DECISÃO: Que informação é analisada

TAXAS TÍPICAS: (se conhecido)
- Caminho 1: X% dos casos
- Caminho 2: Y% dos casos

TEMPO DE DECISÃO: Quanto demora para decidir
</bpmn:documentation>
```

### Gateway Paralelo (AND)
```xml
<bpmn:documentation>
TIPO: Divisão paralela / Sincronização

DIVISÃO:
- Atividades que ocorrem simultaneamente
- Por que são paralelas (independentes)

SINCRONIZAÇÃO:
- Todas devem completar antes de prosseguir
- Tratamento se uma falhar
</bpmn:documentation>
```

### Gateway Inclusivo (OR)
```xml
<bpmn:documentation>
DECISÃO: Quais caminhos serão ativados

CONDIÇÕES:
- CAMINHO 1: Condição para ativar
- CAMINHO 2: Condição para ativar
- CAMINHO 3: Condição para ativar

OBSERVAÇÃO: Um ou mais caminhos podem ser ativados simultaneamente
CAMINHO PADRÃO: Qual é ativado se nenhuma condição for verdadeira
</bpmn:documentation>
```

---

## Documentação de Eventos

### Start Event
```xml
<bpmn:documentation>
EVENTO: Nome descritivo do início
GATILHO: O que dispara o processo
CANAL: Como o gatilho chega (mensagem, sistema, tempo)

PRÉ-REQUISITOS:
- Condição 1 que deve existir
- Condição 2 que deve existir

FREQUÊNCIA: Com que frequência ocorre
HORÁRIOS: Se há horários específicos
SAZONALIDADE: Se há variação ao longo do tempo
</bpmn:documentation>
```

### End Event
```xml
<bpmn:documentation>
EVENTO: Nome descritivo do fim
RESULTADO: Estado final alcançado
TIPO: Sucesso / Erro / Cancelamento

ENTREGAS:
- O que foi produzido/entregue
- Documentos gerados
- Status atualizados

PRÓXIMOS PASSOS:
- O que acontece depois deste processo
- Processos relacionados que iniciam

NOTIFICAÇÕES: Quem é avisado da conclusão
</bpmn:documentation>
```

### Intermediate Event
```xml
<bpmn:documentation>
EVENTO: Nome do evento intermediário
TIPO: Timer / Message / Signal / Error

GATILHO: O que causa este evento
IMPACTO: O que acontece quando ocorre
TRATAMENTO: Como o processo reage
</bpmn:documentation>
```

---

## Text Annotations

Use para informações visuais importantes que não cabem na documentação:

### Quando Usar
- Métricas e KPIs destacados
- Regras de negócio críticas
- Avisos e alertas
- Listas de verificação
- Informações de contexto

### Formato Sugerido
```xml
<bpmn:textAnnotation id="TextAnnotation_Metricas">
  <bpmn:text>MÉTRICAS:
• Taxa de conversão: 35%
• Tempo médio: 48h
• SLA: 72h</bpmn:text>
</bpmn:textAnnotation>
```

### Exemplos de Uso

**Para Decisões:**
```
CRITÉRIOS DE APROVAÇÃO:
• Documentação completa
• Score de crédito > 600
• Renda compatível
```

**Para Alertas:**
```
ATENÇÃO:
Prazo legal de 5 dias úteis
para resposta ao cliente
```

**Para Listas:**
```
DOCUMENTOS NECESSÁRIOS:
• RG e CPF
• Comprovante de residência
• Comprovante de renda
```

---

## Dicas de Qualidade

1. **Seja Consistente** - Use o mesmo formato em todos os elementos
2. **Evite Jargões** - Explique termos técnicos
3. **Atualize Sempre** - Documentação desatualizada é pior que nenhuma
4. **Revise com Stakeholders** - Valide com quem executa o processo
5. **Versione** - Mantenha histórico de alterações
