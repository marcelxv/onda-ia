# Onda
## Missão

> Oferecer educação tecnológica gratuita e aberta para estudantes brasileiros, permitindo que aprendam, criem e compartilhem tecnologia para ajudar no crescimento econômico e tecnológico do Brasil.

---

# Visão

Construir um ecossistema de IA educacional open source pensado para o Brasil:

- acessível
- comunitário
- nativo e localizado em PT-BR
- transparente
- de baixo custo
- focado em ensinar compreensão, não apenas respostas

A Onda busca se tornar uma infraestrutura pública de educação tecnológica para o país.

---

# Princípios Fundamentais

## 1. Acesso Gratuito

Os recursos educacionais principais devem ser gratuitos para estudantes.

---

## 2. Código Aberto

Modelos, datasets, ferramentas e sistemas educacionais devem ser open source sempre que possível.

---

## 3. Educação Brasileira em Primeiro Lugar

Explicações em PT-BR com suporte à realidade educacional brasileira:

- ENEM
- BNCC
- cultura local
- contexto tecnológico brasileiro

---

## 4. Ensinar Compreensão

A Onda deve explicar raciocínio, lógica e conceitos - não apenas entregar respostas prontas.

---

## 5. Construção Comunitária

Professores, estudantes, desenvolvedores e especialistas podem contribuir para melhorar o ecossistema.

---

## 6. Acessibilidade

Suporte para:

- dispositivos simples
- inferência local
- uso offline
%% - experiências mobile e WhatsApp-first %%

---

# Problema Principal

Muitos estudantes brasileiros não possuem:

- acesso à educação tecnológica de qualidade
- mentoria em programação
- alfabetização em IA
- ferramentas educacionais acessíveis
- suporte personalizado

Grande parte das IAs atuais é:

- focada em inglês
- cara
- genérica
- distante da realidade brasileira

---

# Foco Inicial

## IA Educacional para Tecnologia

Áreas principais:

- programação
- alfabetização em IA
- STEM
- raciocínio lógico
- debugging
- pensamento computacional

---

# Público-Alvo

## Principal

- estudantes brasileiros
- iniciantes em programação
- autodidatas
- estudantes de escolas públicas

---

## Secundário

- professores
- universidades
- coletivos (bootcamps)
- ONGs educacionais

---

# PVV (Primeira Versão Viável)

## Funcionalidades

- chatbot educacional em PT-BR
- explicações passo a passo
- tutor de programação
- geração de quizzes
- simplificação de conceitos / ilustrar
- ajuda para debugging iniciante

---

# Coleção Técnica

## Modelos Base

Utilizar modelos open source já existentes:

- Qwen
- Gemma
- Mistral
- Llama

---

## Estratégia Técnica

- afinação (fine tunning) educacional em PT-BR
- Capacidade de obter contexto - RAG (busca contextual)
- distribuição (deploy) leve
- compatibilidade com GGUF/Ollama

---

# Diferenciais

## 1. Educação Nativa em PT-BR

Foco total em estudantes brasileiros.

---

## 2. Modo Explicação

Aprendizado guiado ao invés de apenas respostas prontas.

---

## 3. Dataset Educacional Aberto

Sistema simples para contribuição de professores e especialistas.

---

## 4. Evolução Comunitária

Melhoria contínua baseada em feedback real de educadores.

---

## 5. Execução Local

Projetado para funcionar em hardware acessível.

---

# Filosofia do Dataset

## Objetivo

Criar um sistema simples e acessível para professores contribuírem com conteúdo educacional sem precisar de conhecimento técnico.

---

# Princípios do Dataset

- legível por humanos
- fácil de contribuir
- estruturado
- revisável
- alinhado ao currículo
- exportável

---

# Exemplo de Unidade Educacional

```yaml
assunto: programação
topico: loops
dificuldade: iniciante

question:
  "O que é um for loop?"

correct_answer:
  "Uma estrutura usada para repetir código várias vezes."

explanation:
  "Loops ajudam a automatizar tarefas repetitivas..."

common_mistake:
  "Confundir while com for"
```

---

# Visão de Longo Prazo

## Ecossistema Onda

```text
Onda Base
Onda Edu
Onda Codi
Onda Voz
Onda Leve
```

---

# Possíveis Expansões Futuras

- tutor ENEM
- IA por voz
- integração com WhatsApp
- ferramentas para professores
- deploy em escolas
- plataforma de ensino de programação
- benchmarks educacionais
- aprendizado sem conexão

---

# Métricas de Sucesso

## Impacto Educacional

- melhoria de compreensão
- progresso em programação
- tempo economizado por professores
- alcance em regiões acessíveis
- qualidade das explicações em PT-BR

---

# Vantagem Estratégica

O valor da Onda não será apenas o modelo de IA, mas:

- datasets educacionais
- comunidade de professores
- pedagogia em PT-BR
- infraestrutura acessível
- confiança da comunidade
- ecossistema aberto

---

> "Conhecimento aberto para o futuro do Brasil."

/ model usado:

## Decisão Atual

Com base na análise feita, a decisão é:

1. **Modelo base prioritário (leve)**
   - Adotar **Qwen/Qwen3-0.6B** como base principal para:
     - diálogo em PT-BR;
     - leitura de contextos longos vindos de RAG;
     - raciocínio passo a passo em modo "thinking" quando necessário;
     - síntese didática orientada por prompts e, no futuro, por fine-tuning.
2. **Arquitetura de conhecimento e atualização**
   - Investir em um pipeline robusto de:
     - ingestão de documentações e materiais didáticos;
     - indexação vetorial (RAG);
     - rotinas de atualização contínua (monitoramento de novas versões, changelogs etc.).
3. **Evolução planejada**
   - Introduzir fine-tuning leve em Qwen3-0.6B para:
     - estilo pedagógico;
     - boas práticas de uso de contexto de RAG.
   - Avaliar, em etapa posterior, a introdução de um modelo "coder" de 1,5B-3B para:
     - melhorar profundidade em programação;
     - atuar como especialista de código sob orquestração do sistema.
