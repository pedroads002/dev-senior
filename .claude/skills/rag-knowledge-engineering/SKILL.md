---
name: rag-knowledge-engineering
description: RAG (Retrieval-Augmented Generation), vector databases e knowledge engineering — RAG tradicional/avançado/agentic, hybrid/semantic/keyword search, chunking (recursivo/semântico), embeddings, reranking, metadata filtering, contextual retrieval, query rewriting/expansion, knowledge graphs, bancos vetoriais (pgvector, Pinecone, Qdrant, Weaviate, Chroma, Milvus, Elasticsearch/OpenSearch) e métricas de avaliação (recall, precision, MRR, NDCG, faithfulness). Use ao projetar busca semântica, sistema de recuperação de conhecimento, ou qualquer RAG — especialmente quando múltiplos clientes/organizações compartilham a mesma base e o isolamento de dados é crítico.
---

# RAG, Vector Databases e Knowledge Engineering

## Objetivo

Construir sistemas de recuperação de conhecimento que entregam ao LLM exatamente o contexto relevante, correto e autorizado para aquela pergunta e aquele usuário — nem mais (ruído, custo, alucinação) nem menos (resposta incompleta). RAG é, antes de tudo, um problema de engenharia de recuperação de informação — o LLM no final é a parte mais fácil.

## Quando RAG é a resposta certa (e quando não é)

RAG resolve: informação que muda com o tempo, é específica de um cliente/organização, ou é grande demais para caber no contexto do modelo. **RAG não é a resposta** quando a informação é estável e pequena (cabe direto no system prompt — mais simples e sem risco de falha de retrieval) ou quando o que falta é raciocínio/comportamento, não fato (aí o problema é prompt/fine-tuning, ver Skill `fine-tuning-model-customization`). Antes de montar um pipeline de RAG, confirme que o problema real é "o modelo não tem essa informação", não "o modelo tem a informação mas está respondendo mal" — soluções diferentes para problemas diferentes.

## Pipeline — visão completa

Ingestão → chunking → embedding → indexação (vector DB) → (tempo de query) query do usuário → reescrita/expansão de query → retrieval (vetorial e/ou lexical) → filtro por metadata/permissão → reranking → montagem do contexto final → geração pelo LLM. Cada etapa é um ponto de falha e de medição independente — quando a resposta final está errada, diagnostique por etapa (o chunk certo foi recuperado? Ele continha a informação? O LLM usou o que foi dado?) em vez de só re-tentar prompts diferentes.

## Chunking

**Chunking recursivo** (dividir por estrutura — parágrafo, depois frase, respeitando um tamanho máximo) é o ponto de partida sólido para a maioria dos documentos. **Chunking semântico** (dividir onde o significado muda, usando embeddings para detectar a fronteira) melhora coerência de chunk em documentos longos e heterogêneos, com custo computacional maior na ingestão. Tamanho de chunk é um trade-off direto: chunks pequenos aumentam precisão de recuperação (menos ruído por chunk) mas podem perder contexto que só existe olhando o entorno; chunks grandes preservam contexto mas diluem a relevância e aumentam custo. **Contextual retrieval** (prefixar cada chunk com um resumo curto do documento/seção de onde ele vem, gerado uma vez na ingestão) reduz drasticamente erros de um chunk "descontextualizado" parecer relevante por semelhança lexical/semântica isolada. Nunca quebre chunk no meio de uma tabela, código ou unidade semântica indivisível sem necessidade.

## Embeddings e busca

Embedding é um modelo separado do LLM de geração — escolha por qualidade para o domínio (multilíngue é necessário se o conteúdo/consultas não são só em inglês), dimensão (trade-off custo de armazenamento/busca vs. qualidade) e se o provedor permite fine-tuning/ajuste de domínio quando necessário. **Busca vetorial (semântica)** encontra similaridade de significado, mas é fraca para correspondência exata (código de produto, nome próprio raro, acrônimo). **Busca por palavra-chave (lexical/BM25)** é forte exatamente onde a vetorial é fraca. **Hybrid search** (combinar as duas, com fusão de score — ex. RRF) é o padrão recomendado para a maioria dos casos de produção reais, não uma ou outra isoladamente.

## Reranking

Um reranker (modelo especializado, geralmente um cross-encoder) reavalia os top-K candidatos retornados pela busca inicial e reordena por relevância real à query — a busca vetorial/lexical inicial otimiza para recall (não perder o relevante) e velocidade; o reranker otimiza para precisão no topo (o que entra de fato no prompt). Use retrieval inicial generoso (recuperar mais candidatos do que você vai usar) seguido de reranking para reduzir para o conjunto final — isso consistentemente supera aumentar só o K da busca inicial.

## Metadata filtering e isolamento multi-tenant (ponto crítico)

**Nunca confie apenas na similaridade semântica para isolar dados entre clientes/organizações.** Um documento de um tenant pode ser semanticamente "parecido" com a query de outro tenant e ser recuperado se o filtro de permissão não for aplicado **antes ou junto** da busca vetorial, não depois como um "filtro de exibição". Toda busca em um sistema multi-tenant aplica filtro de metadata (tenant_id, organização, nível de permissão do usuário) como parte da própria query ao vector DB (filtro nativo do banco vetorial), nunca como pós-processamento que já viu o conteúdo de outro tenant em algum ponto do pipeline. Trate isso com o mesmo rigor que RLS em banco relacional (ver Skill `supabase-rls`) — a pergunta de validação é a mesma: um usuário sem permissão, testado de fato, consegue recuperar algum chunk que não deveria ver?

**Hierarquia de fontes:** quando existem camadas de conhecimento (base global do produto, base da organização do cliente, base pessoal do usuário), defina explicitamente a precedência (o que prevalece em conflito) e garanta que a camada mais específica nunca "vaza" para um escopo mais amplo — uma política de organização A nunca deve aparecer no contexto de um usuário da organização B, mesmo que a pergunta seja idêntica.

## Query rewriting, expansion e multi-query

Query do usuário raramente é a melhor forma de busca: **query rewriting** reformula a pergunta para melhorar recall (remover ambiguidade, resolver referência de conversa anterior — "e esse outro?" precisa ser resolvido antes de buscar). **Query expansion** adiciona termos relacionados/sinônimos para cobrir vocabulário diferente do mesmo conceito. **Multi-query retrieval** gera variações da pergunta original e busca com cada uma, unindo os resultados — útil quando a pergunta tem múltiplas interpretações válidas ou cobre múltiplos subtemas.

## RAG avançado e agentic RAG

**RAG avançado** adiciona as técnicas acima (reranking, hybrid search, query rewriting) ao pipeline básico de "buscar uma vez e gerar". **Agentic RAG** dá ao modelo controle sobre o processo de recuperação: decidir se precisa buscar, formular a própria query, avaliar se o resultado é suficiente, buscar de novo com outra estratégia se não for, ou buscar em múltiplas fontes/ferramentas diferentes antes de responder. Vale a complexidade quando a pergunta real do produto frequentemente exige múltiplos saltos de informação (multi-hop) ou fontes heterogêneas — é desperdício de latência/custo para perguntas simples de fato único, onde RAG tradicional de uma busca já basta.

## Knowledge graphs

Útil quando a pergunta real depende de **relação** entre entidades, não só de similaridade textual (ex.: "quais fornecedores do cliente X tiveram atraso em pedidos do produto Y no último trimestre") — isso é uma consulta estrutural, não semântica, e um grafo (ou mesmo um banco relacional bem modelado) resolve melhor que busca vetorial pura. Combine RAG vetorial (para texto não-estruturado) com grafo/SQL (para relação estruturada) quando o domínio tiver as duas naturezas — não force tudo em um único mecanismo.

## Vector databases — critério de escolha

**pgvector (extensão do PostgreSQL)** quando o projeto já usa Postgres e o volume/escala não exige um motor vetorial dedicado — evita operar um sistema extra, mantém tudo transacional junto, e já resolve metadata filtering combinando com `WHERE` SQL normal. **Pinecone/Qdrant/Weaviate/Milvus** quando o volume de vetores e o requisito de performance de busca em escala muito grande justificam um motor dedicado, ou quando recursos específicos (filtros avançados nativos, hybrid search nativo, multi-tenancy nativo) economizam engenharia própria. **Elasticsearch/OpenSearch** quando busca lexical robusta já é requisito (logs, texto rico) e busca vetorial é um complemento, não o centro do sistema. Comece pela opção mais simples que atende o volume real — trocar de motor depois que o padrão de uso está claro é mais fácil que over-engenheirar um motor dedicado para um volume que pgvector resolveria.

## Avaliação

**Recall** — a proporção de documentos relevantes que foram de fato recuperados (não perder o que importa). **Precision** — a proporção do que foi recuperado que é de fato relevante (não poluir com ruído). **MRR (Mean Reciprocal Rank)** e **NDCG** — qualidade da ordenação, não só do conjunto (o relevante está no topo?). **Faithfulness** — a resposta gerada é sustentada pelo contexto recuperado, sem o modelo inventar além do que foi dado. **Context relevance** — o contexto recuperado é de fato pertinente à pergunta. **Answer relevance** — a resposta final responde à pergunta feita (pode ser faithful ao contexto e ainda assim não responder a pergunta). Construa um conjunto de avaliação real (perguntas + respostas/documentos esperados) antes de declarar que o RAG "funciona" — teste manual pontual não substitui isso para sistemas que vão para produção.

## Critérios de validação

Isolamento entre tenants testado com usuário real sem permissão (não apenas assumido pelo filtro existir); chunking preserva unidades semânticas sem quebra arbitrária; hybrid search cobre tanto correspondência exata quanto semântica; reranking aplicado quando o volume de candidatos justifica; hierarquia de fontes definida e respeitada em caso de conflito; métricas de recall/precision/faithfulness medidas em um conjunto de avaliação real, não apenas observadas informalmente.
