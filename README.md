# caderno-llms-prompts
## 🤖 Caderno Temático: LLMs e Engenharia de Prompts aplicados à Análise de Dados

Projeto desenvolvido como parte do curso "IA Generativa e LLMs" na DIO — desafio prático de uso do NotebookLM como ferramenta de aprendizagem ativa.

## 📌 Contexto e Objetivos
**Por que esse tema?**

Atuo com Análise de Dados, BI, visualização de dados, social listening e monitoramento, e atualmente aprofundo minha formação em Ciência de Dados e IA. Ao longo dessa jornada, percebi que compreender LLMs em profundidade — e não apenas utilizá-los como ferramentas — é um diferencial para quem trabalha com dados, inteligência analítica, monitoramento e apoio à tomada de decisão..

Escolhi como tema central: **Large Language Models (LLMs) e Engenharia de Prompts com foco em aplicações práticas para análise de dados.**

**Objetivos de Estudo**

- Compreender a arquitetura e o funcionamento dos LLMs (transformers, atenção, tokenização)
- Dominar técnicas de engenharia de prompts: zero-shot, few-shot, chain-of-thought, role prompting
- Entender como aplicar LLMs em pipelines de análise de dados (limpeza, categorização, sumarização, geração de insights)
- Construir um glossário técnico consolidado para uso futuro
- Criar prompts reutilizáveis que possam apoiar meu trabalho profissional em social listening e projetos de dados

## 📚 Curadoria de Fontes

As fontes foram selecionadas com critério: priorizei textos em acesso aberto, com rigor técnico e aplicabilidade prática. Todas foram carregadas no NotebookLM para análise.

| # | Fonte | Tipo | Link |
|---|-------|------|------|
| 1 | Attention Is All You Need — Vaswani et al. (2017) | Artigo científico (PDF) | [arxiv.org](https://arxiv.org/abs/1706.03762) |
| 2 | A Survey of Large Language Models — Zhao et al. (2023) | Survey acadêmico (PDF) | [arxiv.org](https://arxiv.org/abs/2303.18223) |
| 3 | Prompt Engineering Guide — DAIR.AI | Documentação técnica | [promptingguide.ai](https://www.promptingguide.ai/) |
| 4 | Language Models are Few-Shot Learners — Brown et al. (2020) | Artigo científico (PDF) | [arxiv.org](https://arxiv.org/abs/2005.14165) |
| 5 | Augmenting Humans with LLMs — Towards Data Science | Artigo técnico | [towardsdatascience.com](https://towardsdatascience.com) |

> Critério de seleção: Busquei combinar a base teórica (papers fundacionais) com guias práticos e aplicados. O objetivo era ter fontes que me permitissem ir do "como funciona" ao "como usar no meu trabalho" dentro do mesmo caderno.

## 🧪 Engenharia de Prompts e "Cicatrizes"

Esta seção documenta minha jornada de exploração no NotebookLM — incluindo os prompts que funcionaram bem, os que precisaram de ajuste e o raciocínio por trás de cada escolha.

## Bloco 1 — Compreensão do mecanismo de atenção

**Prompt inicial:**

O que é o mecanismo de atenção (attention) nos transformers? Explique de forma clara,
usando as fontes carregadas.

**Resultado:** Resposta correta mas muito densa, com muita referência direta ao paper técnico. Difícil de absorver de primeira.

**Iteração — Chain-of-Thought:**

Explique o mecanismo de atenção nos transformers em 3 etapas:
1. O problema que ele resolve
2. Como funciona de forma intuitiva (use uma analogia)
3. O que muda na prática para o desempenho do modelo
Use as fontes disponíveis.

**Resultado:** Muito melhor. A estrutura em etapas forçou a IA a organizar a resposta progressivamente. A analogia usada (atenção como "lupa seletiva" sobre o texto) ficou clara e memorizável.

**Aprendizado:** Prompts abertos geram respostas abrangentes mas difusas. Pedir estrutura explícita (etapas, analogias, separação de conceitos) melhora drasticamente a qualidade pedagógica.

## Bloco 2 — Diferença entre técnicas de prompting

**Prompt inicial:**

Qual a diferença entre zero-shot, few-shot e chain-of-thought prompting?

**Resultado:** Definições corretas, mas sem profundidade sobre quando usar cada técnica.

**Iteração — Role Prompting + contexto:**

Você é uma instrutora de engenharia de prompts ensinando uma analista de dados
que nunca trabalhou com LLMs. Explique a diferença entre zero-shot, few-shot e
chain-of-thought prompting com exemplos práticos voltados para análise de dados
— como categorizar sentimentos em comentários ou classificar tópicos em respostas abertas.

**Resultado:** Excelente. A persona da instrutora ajustou o tom; o contexto "analista de dados" direcionou os exemplos para algo diretamente aplicável ao meu trabalho em social listening.

**Dificuldade encontrada:** O NotebookLM tentou basear a resposta estritamente nas fontes, e o guia de prompting (fonte 3) tinha exemplos genéricos de NLP, não de análise de dados. Precisei combinar as fontes com meu contexto profissional no próprio prompt.

## Bloco 3 — Aplicação em análise de dados reais

**Prompt:**

- Quais são as principais formas de usar LLMs em pipelines de análise de dados?
- Liste as aplicações por tipo de tarefa (ex: limpeza, categorização, sumarização, geração de insights) e indique limitações conhecidas de cada uma.
- Baseie-se nas fontes disponíveis.

**Resultado:** Resposta bem estruturada. O NotebookLM conectou o survey de LLMs (fonte 2) com o artigo do Towards Data Science (fonte 5) de forma integrada.

**Iteração para aprofundamento:**

Dentre as aplicações listadas, qual apresenta maior risco de alucinação do modelo?
Como detectar e mitigar esse risco em um contexto de análise de dados profissional?

**Resultado:** Resposta sólida sobre alucinação em tarefas de extração de informação estruturada (ex: extrair números ou datas de texto). A IA citou técnicas como grounding, verificação cruzada e uso de temperatura baixa.

**Aprendizado:** Fazer perguntas de segundo nível ("e os riscos?", "como mitigar?") depois de uma resposta inicial é uma estratégia eficaz para extrair profundidade sem precisar reformular tudo do zero.

## Bloco 4 — Troubleshooting
| Problema encontrado | O que tentei | O que funcionou |
|---|---|---|
| Respostas muito técnicas e densas | Pedir "versão simplificada" | Pedir estrutura explícita em etapas + analogia |
| Exemplos genéricos, sem contexto da minha área | Reescrever pedindo exemplos de "social listening" | Role prompting com persona + contexto profissional |
| NotebookLM citava uma só fonte, ignorando as outras | Perguntar de forma ampla | Pedir explicitamente "com base em todas as fontes" |
| Resposta superficial em conceitos centrais | Repetir a mesma pergunta | Reformular com chain-of-thought ou perguntas de segundo nível |

# 📖 Miniguia de Estudo — Entrega Final
## Parte 1 — Resumos Estruturados

**🔹 O que são LLMs**

Large Language Models são modelos de aprendizado de máquina treinados em enormes volumes de texto com o objetivo de prever e gerar linguagem. Sua capacidade emergente de realizar tarefas complexas — raciocínio, tradução, síntese — sem treinamento específico por tarefa os torna fundamentalmente diferentes de modelos anteriores de NLP.

A arquitetura base é o Transformer (Vaswani et al., 2017), que substituiu redes recorrentes ao introduzir o mecanismo de atenção: em vez de processar texto palavra por palavra em sequência, o modelo pondera dinamicamente a relevância de cada token em relação a todos os outros, capturando relações de longa distância no texto.

**🔹 Como o mecanismo de atenção funciona (intuitivamente)**

Imagine que você está relendo uma frase longa e sublinha as palavras que mais importam para entender o verbo principal. O mecanismo de atenção faz isso automaticamente, em paralelo, para cada elemento da sequência — calculando pesos que indicam "quanto esse token deve influenciar a representação daquele outro token". O resultado é uma representação contextual rica, não estática.

**🔹 Técnicas de Engenharia de Prompts**
| Técnica | O que é | Quando usar |
|---|---|---|
| Zero-shot | Pede a tarefa sem exemplos | Tarefas simples ou bem definidas |
| Few-shot | Fornece 2–5 exemplos antes da tarefa | Quando o modelo precisa entender um padrão específico |
| Chain-of-thought | Pede raciocínio passo a passo | Tarefas complexas, lógicas ou analíticas |
| Role prompting | Atribui uma persona ao modelo | Ajuste de tom, nível técnico e foco temático |
| Prompt estruturado | Define formato de saída explicitamente | Quando a resposta precisa ser padronizada ou parseável |

**🔹 LLMs aplicados à análise de dados**

**O que funciona bem:**

- Categorização e classificação de texto aberto (ex: categorizar temas em respostas a pesquisas)
- Sumarização de documentos longos
- Limpeza e padronização de dados textuais (ex: normalizar nomes de entidades)
- Geração de insights interpretativos a partir de métricas

**O que exige cuidado:**

- Extração de dados estruturados (números, datas): risco de alucinação — sempre validar
- Tarefas que dependem de conhecimento atual (o modelo tem data de corte)
- Classificação em domínios muito específicos sem exemplos: few-shot melhora muito

## Parte 2 — Glossário de Conceitos

| Termo | Definição |
|---|---|
| LLM | Large Language Model — modelo de linguagem de grande escala treinado para geração e compreensão de texto |
| Transformer | Arquitetura de rede neural baseada em mecanismos de atenção, base dos LLMs modernos |
| Token | Unidade mínima de texto processada pelo modelo (pode ser uma palavra, sílaba ou caractere) |
| Atenção (Attention) | Mecanismo que pondera a relevância de cada token em relação aos demais na sequência |
| Embeddings | Representações vetoriais de tokens que capturam relações semânticas |
| Prompt | Instrução ou entrada de texto fornecida ao modelo para orientar sua resposta |
| Zero-shot | Capacidade do modelo de realizar tarefas sem exemplos prévios |
| Few-shot | Uso de poucos exemplos no prompt para guiar o comportamento do modelo |
| Chain-of-thought | Técnica de prompting que solicita raciocínio intermediário passo a passo |
| Alucinação | Fenômeno em que o modelo gera informações falsas com aparência de confiança |
| Grounding | Ancoragem da resposta do modelo em fontes ou dados verificáveis |
| Temperatura | Parâmetro que controla a aleatoriedade das respostas (valores baixos = mais determinístico) |
| Fine-tuning | Ajuste fino de um modelo pré-treinado em um conjunto de dados específico |
| RAG | Retrieval-Augmented Generation — técnica que combina busca em base de conhecimento com geração de LLM |
| Contexto (Context window) | Limite máximo de tokens que o modelo consegue processar em uma única interação |

## Parte 3 — Prompts Reutilizáveis

**Para aprendizado e revisão de conceitos**

Explique [conceito] em 3 etapas:
1. O problema que ele resolve
2. Como funciona de forma intuitiva (use uma analogia)
3. Um exemplo prático aplicado a [minha área de atuação]
   
Compare [conceito A] e [conceito B] em uma tabela com as colunas:
definição, caso de uso ideal e limitação principal.

**Para análise de texto e social listening**

Você é uma analista de dados especializada em social listening.
Classifique os comentários abaixo nas categorias [lista de categorias].
Para cada comentário, indique: categoria, confiança (alta/média/baixa) e justificativa em uma frase.
Comentários: [inserir dados]

Sumarize os principais temas presentes nos textos abaixo em no máximo 5 tópicos,
ordenados por frequência de menção. Para cada tópico, inclua 3 exemplos de frases representativas.
Textos: [inserir dados]

**Para exploração crítica de fontes (uso no NotebookLM)**

Com base nas fontes disponíveis, quais são os pontos de convergência e divergência
entre os autores sobre [tema]? Organize em: consenso, debate em aberto e lacunas identificadas.

Quais limitações ou ressalvas os próprios autores apontam sobre [abordagem ou técnica]?
Cite as fontes correspondentes.


**Para troubleshooting de respostas insatisfatórias**

Sua resposta anterior foi muito genérica. Reformule considerando que:
- Meu contexto é [descrever contexto profissional]
- Preciso de um exemplo concreto de [especificar]
- O nível técnico desejado é [iniciante / intermediário / avançado]
  
## 🗂️ Estrutura do Repositório

```
📁 caderno-llms-prompt-engineering/
├── README.md          ← Este arquivo (projeto completo)
└── fontes/            ← PDFs das fontes utilizadas (quando permitido por licença)
```


🔗 Sobre a autora

**Ellen Alfredo** | Analista de Dados | Social Listening | BI | Data Science  
Formação: Serviço Social (UFRN) e Pós-graduada em Ciência de Dados  
Em transição de Analista de Dados para Cientista de Dados e IA.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?style=flat&logo=linkedin)](https://linkedin.com/in/seu-perfil)
[![GitHub](https://img.shields.io/badge/GitHub-black?style=flat&logo=github)](https://github.com/seu-usuario)

---

*Projeto desenvolvido em agosto de 2026 para o desafio prático da DIO — Formação IA Generativa e LLMs.*
