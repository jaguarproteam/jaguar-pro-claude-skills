# Exemplos de Processos Modelados

Exemplos reais de processos BPMN criados com esta metodologia.

---

## Caso: UniFECAF - Universidade EAD

### Contexto
- **Cliente**: Universidade de ensino a distância
- **Fonte de Dados**: ~103.000 mensagens de WhatsApp Business
- **Objetivo**: Modelar processos AS-IS da operação comercial e acadêmica

### Processos Identificados

#### 1. Captação e Matrícula
**Escopo**: Lead → Aluno matriculado

**Lanes**:
| Lane | Cor | Ator |
|------|-----|------|
| Cliente/Lead | Azul (#1E88E5) | Pessoa interessada no curso |
| Consultor Comercial | Verde (#43A047) | Equipe de vendas |
| Coordenação Pedagógica | Roxo (#8E24AA) | Gestão acadêmica |
| Sistemas | Cinza (#78909C) | Automações e integrações |

**Fases do Processo**:
1. **Captação**: Primeiro contato, qualificação inicial
2. **Qualificação**: Identificação de necessidades e perfil
3. **Apresentação**: Envio de proposta e materiais
4. **Inscrição**: Coleta de documentos e dados
5. **Matrícula**: Pagamento e formalização
6. **Onboarding**: Acesso ao portal e orientações iniciais

**Métricas Documentadas**:
- Taxa de conversão lead→matrícula: 35%
- Tempo médio do ciclo: 7-15 dias
- Pico de demanda: Janeiro/Fevereiro e Julho/Agosto

---

#### 2. Pós-Venda e Acompanhamento
**Escopo**: Primeiro dia de aula → Ciclo contínuo de suporte

**Lanes**:
| Lane | Cor | Ator |
|------|-----|------|
| Aluno | Azul (#1E88E5) | Estudante matriculado |
| Consultor Comercial | Verde (#43A047) | Ponto de contato inicial |
| Coordenação Pedagógica | Roxo (#8E24AA) | Suporte acadêmico |
| Suporte Técnico | Cinza (#546E7A) | Help desk técnico |
| Setor Financeiro | Laranja (#FF8F00) | Cobranças e negociações |

**Tipos de Suporte Modelados**:
- Suporte técnico (acesso, plataforma)
- Suporte acadêmico (conteúdo, avaliações)
- Suporte financeiro (boletos, negociações)

**Processo Cíclico**: Termina com evento de "ciclo contínuo" pois o acompanhamento é permanente durante o curso.

---

#### 3. Retenção e Cancelamento
**Escopo**: Solicitação de cancelamento → Retenção ou Processamento

**Lanes**:
| Lane | Cor | Ator |
|------|-----|------|
| Aluno | Azul (#1E88E5) | Solicitante do cancelamento |
| Coordenação Pedagógica | Roxo (#8E24AA) | Primeiro nível de retenção |
| Diretoria | Roxo escuro (#6A1B9A) | Escalonamento |
| Setor Financeiro | Laranja (#FF8F00) | Processamento de reembolsos |

**Motivos de Cancelamento Documentados**:
- Financeiro (maior incidência)
- Falta de tempo
- Expectativa frustrada
- Problemas pessoais

**Técnicas de Retenção**:
- Empatia e escuta ativa
- Soluções financeiras (parcelamento, desconto)
- Trancamento temporário
- Suporte adicional personalizado

**Text Annotation Usado**:
```
TÉCNICAS DE RETENÇÃO:
• Empatia e escuta ativa
• Renegociação financeira
• Trancamento temporário
• Suporte personalizado
```

---

#### 4. Análise Curricular
**Escopo**: Solicitação → Grade atualizada

**Lanes**:
| Lane | Cor | Ator |
|------|-----|------|
| Aluno (2ª Graduação) | Azul (#1E88E5) | Solicitante |
| Consultor Comercial | Verde (#43A047) | Orientação e comunicação |
| Coordenação Pedagógica | Roxo (#8E24AA) | Análise técnica |
| Secretaria Acadêmica | Laranja (#FF8F00) | Registro e documentação |

**Documentos Necessários** (Text Annotation):
```
DOCUMENTOS NECESSÁRIOS:
• Diploma/Certificado de conclusão
• Histórico escolar completo
• Ementas (recomendado)
• RG e CPF
```

**Critérios de Aproveitamento** (Text Annotation):
```
CRITÉRIOS DE APROVEITAMENTO:
• Mínimo 75% de equivalência
• Carga horária compatível
• Nota de aprovação na origem
• Curso reconhecido MEC
```

---

## Padrões Identificados

### Nomenclatura de Tarefas
| Tipo | Padrão | Exemplos |
|------|--------|----------|
| Ação | Verbo + Objeto | "Enviar proposta", "Analisar documentos" |
| Comunicação | Comunicar/Informar + O quê | "Comunicar resultado", "Informar prazo" |
| Verificação | Verificar/Validar + O quê | "Verificar pagamento", "Validar documentos" |
| Decisão humana | Avaliar/Analisar + O quê | "Avaliar recurso", "Analisar solicitação" |

### Gateways Comuns
| Pergunta | Caminhos |
|----------|----------|
| "Cliente interessado?" | Sim → Qualificar / Não → Encerrar |
| "Documentação completa?" | Sim → Processar / Não → Solicitar complemento |
| "Pagamento confirmado?" | Sim → Ativar / Não → Cobrar |
| "Problema resolvido?" | Sim → Encerrar / Não → Escalonar |

### Fluxo de Escalonamento Típico
```
Atendente → Coordenação → Diretoria → Encerrar (com ou sem resolução)
```

---

## Exemplo de Documentação Real

### Tarefa: "Apresentar opções de curso"
```xml
<bpmn:userTask id="Task_ApresentarCursos" name="Apresentar opções de curso">
  <bpmn:documentation>
ATOR: Consultor Comercial
CANAL: WhatsApp

ENTRADA:
- Perfil do lead qualificado
- Área de interesse identificada
- Disponibilidade de tempo informada

SAÍDA:
- Opções de cursos apresentadas
- Material informativo enviado
- Próximo passo definido (visita ao portal, ligação, etc.)

DESCRIÇÃO:
O consultor apresenta as opções de cursos que melhor se adequam ao perfil
do lead, destacando diferenciais, grade curricular resumida, investimento
e formas de pagamento. Utiliza materiais visuais (PDFs, links) para
facilitar a compreensão.

MATERIAIS UTILIZADOS:
- PDF institucional do curso
- Link do portal com grade curricular
- Tabela de preços atualizada
- Depoimentos de alunos (quando disponível)

SCRIPTS:
- "Com base no que você me contou, tenho duas opções que combinam com seu perfil..."
- "Vou te enviar o PDF com todas as informações do curso..."

TEMPO MÉDIO: 15-20 minutos

PROBLEMAS COMUNS:
- Lead não responde após envio do material → Follow-up em 24h
- Dúvidas sobre reconhecimento MEC → Enviar link do e-MEC
- Comparação com concorrentes → Destacar diferenciais
  </bpmn:documentation>
</bpmn:userTask>
```

### Gateway: "Cliente aprovou proposta?"
```xml
<bpmn:exclusiveGateway id="Gateway_AprovouProposta" name="Cliente aprovou proposta?">
  <bpmn:documentation>
DECISÃO: Verificar se o cliente aceitou a proposta comercial apresentada

CRITÉRIOS:
- SIM: Cliente confirmou interesse em prosseguir com a matrícula
- NÃO: Cliente recusou, pediu tempo para pensar, ou não respondeu

SINAIS DE APROVAÇÃO:
- "Quero fazer a matrícula"
- "Como faço para me inscrever?"
- "Pode me enviar o link de pagamento?"

SINAIS DE RECUSA/OBJEÇÃO:
- "Vou pensar e te retorno"
- "Achei caro"
- "Preciso consultar minha família"

TAXA TÍPICA:
- Aprovação imediata: 40%
- Objeções/Negociação: 35%
- Recusa: 25%

TEMPO PARA DECISÃO: Imediato a 7 dias
  </bpmn:documentation>
</bpmn:exclusiveGateway>
```

---

## Lições Aprendidas

1. **Análise de Conversas**: Buscar padrões de perguntas/respostas para identificar etapas
2. **Exceções são Processos**: Fluxos de exceção frequentes merecem modelagem própria
3. **Documentação Rica**: Quanto mais contexto na documentação, mais útil o modelo
4. **Cores Ajudam**: Padronização visual acelera a compreensão
5. **Text Annotations**: Excelentes para destacar regras e métricas importantes
