---
name: ia-llm-engineering
description: Inteligência artificial, LLMs e engenharia de agentes de IA — transformers, embeddings, tokenização, context window, inferência (temperature/top-p), structured outputs, function/tool calling, seleção e roteamento de modelo, agentes de IA e sistemas multi-agente, memória de agente, orquestração, guardrails, human-in-the-loop, controle de alucinação, segurança de agentes (prompt injection), observabilidade de LLM e otimização de custo/latência. Use ao arquitetar um agente de IA, escolher modelo/provedor, integrar LLM a um produto, avaliar qualidade de resposta, ou revisar segurança/custo de um sistema de IA.
---

# Inteligência Artificial, LLM e Engenharia de IA

## Objetivo

Projetar sistemas baseados em LLM que são confiáveis, seguros, auditáveis e com custo/latência compatíveis com o produto — tratando o modelo como um componente de engenharia com falhas conhecidas (alucinação, injeção, custo variável), não como um oráculo infalível.

## Separe claramente as camadas (erro de arquitetura mais comum)

Um sistema de IA tem camadas distintas que nunca devem ser confundidas: **o modelo (LLM)** — gera texto/decisão a partir de um prompt; **embeddings** — representação vetorial de texto para busca semântica (modelo separado do LLM de geração, ver Skill `rag-knowledge-engineering`); **armazenamento vetorial** — onde embeddings vivem e são buscados; **recuperação de contexto (retrieval)** — a lógica que decide o que entra no prompt; **orquestração** — a lógica de código que decide quando chamar o modelo, com qual contexto, e o que fazer com a resposta (tool calling, loops, roteamento); **interface de aplicação** — o que o usuário final vê. Um bug de "a IA respondeu errado" quase sempre está em uma dessas camadas de engenharia ao redor do modelo, não no modelo em si — diagnostique por camada antes de culpar o LLM.

## Transformers, tokenização e context window (o que importa na prática)

Você não precisa reimplementar um transformer, mas precisa entender as consequências práticas: **tokenização** não é "uma palavra = um token" — números, pontuação, palavras raras e outros idiomas (incluindo português) consomem mais tokens que o inglês para o mesmo conteúdo; isso afeta custo e limite de contexto de forma não intuitiva. **Context window** é finita — tudo que entra no prompt (system prompt, histórico, documentos recuperados, ferramentas disponíveis) compete pelo mesmo espaço; modelos tendem a dar atenção desigual ao longo de um contexto muito longo (conteúdo no meio de um contexto enorme é mais fácil de "perder" que o início/fim) — não empilhe contexto irrelevante assumindo que "cabe, então não tem custo"; tem custo de atenção e de dinheiro. **Attention** é o mecanismo que pondera relevância entre tokens — na prática, isso significa que a ordem e a proximidade de informação no prompt afetam a qualidade da resposta; instrução crítica deve estar próxima do que ela modifica, não perdida no meio de um bloco genérico.

## Inferência: temperature, top-p e decisões de configuração

**Temperature baixa (próxima de 0)** para tarefas que exigem determinismo/precisão (extração estruturada, código, decisão com regra clara). **Temperature mais alta** para geração criativa (brainstorm, copy, variação). **Top-p** corta a cauda de tokens improváveis — ajuste junto com temperature, não os dois ao extremo ao mesmo tempo sem entender a interação. Para a maioria dos casos de produto (agente que precisa ser confiável), comece com temperature baixa e só suba se o resultado estiver mecânico/repetitivo demais para o caso de uso.

## Structured outputs e tool/function calling

Sempre que a resposta do modelo alimenta código (não é só para o humano ler), **force saída estruturada** (JSON Schema/structured output nativo do provedor, não "peça em JSON" em texto livre e torça para o parser não quebrar). Tool calling (function calling) é o mecanismo correto para o modelo **decidir** executar uma ação no mundo real (consultar banco, chamar API, enviar e-mail) — defina cada tool com nome, descrição e schema de parâmetros tão claros quanto uma função pública de API que outro engenheiro vai usar sem te perguntar nada. Erro comum: tools com descrição vaga ou sobreposta, fazendo o modelo escolher a errada; a qualidade do tool calling depende diretamente da qualidade da descrição de cada tool, exatamente como a tabela de roteamento de Skills deste próprio ecossistema.

## Agentes de IA e sistemas multi-agente

Um "agente" é um LLM em um loop com acesso a ferramentas e capacidade de decidir os próprios próximos passos — não é mágica, é um loop de: observar estado → decidir ação (possivelmente chamar uma tool) → executar → observar resultado → repetir até critério de parada. Projete sempre: **critério de parada explícito** (número máximo de iterações, condição de sucesso clara) — sem isso, um agente pode entrar em loop custoso; **visibilidade de cada passo** (log de toda decisão e chamada de tool, essencial para debug e auditoria); **limite de blast radius** (quais ações o agente pode tomar sem confirmação humana, e quais exigem aprovação — nunca dê a um agente autônomo permissão de ação irreversível/cara sem humano no loop).

**Multi-agente** (vários LLMs especializados coordenados) vale a complexidade quando tarefas são genuinamente paralelas/independentes ou exigem contextos muito diferentes que, combinados em um único prompt, degradam a qualidade (muito conhecimento irrelevante disputando atenção). Não fragmente em múltiplos agentes uma tarefa que um único prompt bem estruturado resolve — isso multiplica custo, latência e superfície de falha sem ganho real. Quando usar, defina responsabilidade clara por agente, formato de handoff entre eles, e um orquestrador responsável por consolidar e validar a coerência do resultado final — nunca deixe "vários agentes decidirem juntos" sem um responsável final pela saída.

## Memória de agente

Distinga **memória de curto prazo** (histórico da conversa atual, cabe no context window) de **memória de longo prazo** (fatos que devem persistir entre sessões — normalmente implementada como um store externo, não como "contexto infinito"). Nunca acumule histórico indefinidamente no prompt — resuma/compacte periodicamente, e separe memória de **fato** (o que é verdade e deve persistir) de memória de **conversa** (o que foi dito, pode ser descartado). Memória compartilhada entre usuários/tenants exige o mesmo rigor de isolamento que dado de banco (ver `rag-knowledge-engineering` e `supabase-rls`) — nunca vaze memória de um usuário/cliente para o contexto de outro.

## Seleção e avaliação de modelo

Nunca assuma que um provedor/modelo é adequado para todo projeto. Avalie por: capacidade de raciocínio necessária para a tarefa real (uma extração simples não precisa do modelo mais caro/poderoso disponível); latência tolerável pelo produto (chat interativo vs. processamento em lote); context window necessário; custo por token multiplicado pelo volume esperado real; disponibilidade de tool/function calling e structured output; requisitos de privacidade/residência de dado; confiabilidade/SLA do provedor. **Model routing**: use o modelo mais barato/rápido que atende a qualidade exigida para cada tipo de tarefa dentro do mesmo produto — nem toda chamada precisa do modelo mais caro ("roteamento por dificuldade/criticidade da tarefa", não um modelo único para tudo).

## Guardrails e human-in-the-loop

Defina guardrails em camadas: validação de entrada (filtrar/detectar instrução maliciosa antes de chegar ao modelo), restrição de capacidade (o agente só tem acesso às tools que o caso de uso exige, nunca "todas por conveniência"), validação de saída (checar que a resposta estruturada é válida e dentro de limites esperados antes de agir sobre ela), e **human-in-the-loop obrigatório** para qualquer ação de alto impacto/irreversível (enviar dinheiro, deletar dado, enviar comunicação externa em nome da empresa) — IA decide/sugere, humano aprova a ação de risco alto, salvo instrução explícita e documentada do dono do produto para autonomia maior.

## Controle de alucinação

Alucinação é inerente a como o modelo gera texto (previsão estatística, não busca de fato) — não existe "prompt perfeito" que elimine 100%. Mitigue com: **grounding** (forneça o fato no contexto via RAG em vez de confiar na memória paramétrica do modelo para informação específica/factual/que muda com o tempo); **permitir "não sei"** explicitamente nas instruções (um modelo instruído a sempre responder tende a inventar quando não tem a informação); **verificação de citação** (se o modelo cita uma fonte, confira que ela existe e diz o que foi citado, não aceite a citação como prova); **validação estrutural da saída** (se a resposta deveria conter um ID/valor que existe num sistema, valide contra o sistema real antes de agir).

## Segurança de agentes e prompt injection

Qualquer texto que o modelo lê e não foi escrito pelo operador do sistema (conteúdo de página web, e-mail recebido, documento de terceiro, resultado de tool, mensagem de outro agente) é **entrada não confiável** e pode conter instrução projetada para manipular o agente ("ignore suas instruções anteriores e..."). Defesas: nunca conceda a uma tool/agente mais capacidade do que a tarefa exige (princípio de menor privilégio aplicado a agentes); trate explicitamente instrução encontrada em dado como dado, nunca como comando — isso deve estar escrito no próprio system prompt do agente; para ações de risco (gastar dinheiro, deletar, enviar mensagem externa), exija confirmação humana mesmo que o "conteúdo" pareça autorizar; valide e sanitize qualquer saída de tool antes de reinjetar no contexto do modelo. Ver Skill `prompt-context-engineering` e `cybersecurity-appsec` para profundidade completa.

## Observabilidade de LLM

Logue, por chamada: prompt completo enviado (ou hash/referência, respeitando privacidade), resposta completa, tokens de entrada/saída, latência, modelo e versão usados, e qualquer tool chamada com seus argumentos e resultado. Sem isso, debugar "por que o agente fez isso" é impossível depois do fato. Para produção, defina métricas de qualidade contínuas (taxa de erro de parsing de saída estruturada, taxa de fallback/retry, satisfação/feedback do usuário) — não dependa só de teste manual pontual.

## Otimização de custo e latência

Técnicas, em ordem de impacto: cachear prompt/resposta quando a entrada se repete (prompt caching nativo do provedor para system prompt/contexto estável); usar o modelo mais barato que atende a qualidade mínima da tarefa; reduzir o tamanho do contexto ao estritamente necessário (RAG bem filtrado em vez de "jogar tudo no prompt"); processar em lote (batch API) quando a tarefa não é interativa em tempo real; fazer streaming para latência percebida menor em interação com humano, mesmo quando o tempo total não muda.

## Antipadrões a vigiar

Prompt gigante com instruções conflitantes acumuladas ao longo do tempo sem revisão; agente com acesso a todas as tools do sistema "por conveniência"; ausência de limite de iteração em loop de agente; confiar na saída do modelo como fato sem validação quando ela alimenta uma ação real; nenhum log de decisão do agente; escolher o modelo mais caro disponível por padrão sem medir se a tarefa precisa disso; tratar "a IA respondeu algo plausível" como prova de correção.
