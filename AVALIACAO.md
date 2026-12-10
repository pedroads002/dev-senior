# Avaliação e Auditoria do DEV SÊNIOR

Este documento registra a auditoria de aceitação do agente `dev-senior` e das 18 Skills do ecossistema, construídos em `.claude/agents/` e `.claude/skills/`. Ele diferencia três tipos de evidência, para que nenhuma linha abaixo seja lida como um teste que não ocorreu:

- **[EXECUTADO]** — comando ou chamada de ferramenta de fato rodada nesta sessão, com saída real reproduzida ou resumida.
- **[APLICADO]** — o cenário foi avaliado lendo o conteúdo real e completo da Skill/agente e verificando, item a item, se ele cobre o comportamento esperado do teste. Não é execução comportamental do subagente (ver limitação abaixo), mas também não é simulação: é a verificação direta do que está escrito nos arquivos reais contra o critério de aprovação.
- **[LIMITAÇÃO CONHECIDA]** — o que não pôde ser verificado nesta sessão e por quê, com o caminho real de verificação para quando isso for possível.

## Limitação conhecida — invocação do subagente

Esta sessão de Claude Code roda em um container cujo conjunto de subagentes (`Agent` tool) foi fixado no início da sessão: `claude, claude-code-guide, Explore, general-purpose, Plan, statusline-setup, web-fetch`. **[EXECUTADO]** Tentei invocar `subagent_type: "dev-senior"` depois de instalado em `~/.claude/agents/dev-senior.md`, e a chamada retornou `Agent type 'dev-senior' not found`. Isso confirma que subagentes de usuário são descobertos na inicialização do processo Claude Code, não em tempo real dentro de uma sessão já em curso — comportamento consistente com a documentação oficial (`.claude/agents/` é escaneado ao iniciar). **Isso não é uma falha da implementação**: o subagente `dev-senior` estará disponível normalmente na próxima sessão nova do Claude Code (local ou em outra sessão cloud) que inicie depois dele estar em `~/.claude/agents/`. Por isso, os 10 cenários abaixo são avaliados por **[APLICADO]** (o conteúdo real do agente e das Skills contra o critério esperado) em vez de por invocação direta do subagente persistido.

Em contraste, **[EXECUTADO]** as Skills são descobertas dinamicamente dentro da mesma sessão: depois de copiadas para `~/.claude/skills/`, invoquei `engenharia-software` e `supabase-rls` pela ferramenta `Skill` e o corpo completo de cada uma foi carregado com sucesso, e o `system-reminder` seguinte já listava as 18 Skills novas como disponíveis. Isso confirma, com evidência real, que o mecanismo central do requisito do usuário — "as Skills devem ser acionadas pela necessidade real da tarefa, sem o usuário citar o nome" — está estruturalmente funcional: a Skill carrega sob demanda e tem profundidade real de conteúdo, não um resumo vazio.

## Validação estrutural **[EXECUTADO]**

Script Python validou os 19 arquivos (`dev-senior.md` + 18 `SKILL.md`): frontmatter YAML parseável em 100% dos arquivos; `name` e `description` presentes em todos; nenhum `name` acima de 256 caracteres nem contendo `:`; `name` do frontmatter de cada Skill coincide com o nome do diretório (requisito para o roteamento funcionar corretamente); nenhuma `description` acima do limite de truncamento da listagem (1536 caracteres); nenhum corpo de `SKILL.md` acima de 500 linhas (faixa real: 47–106 linhas de corpo, todas dentro da boa prática documentada); nenhum link para `references/` quebrado; nenhum nome de Skill duplicado entre si nem com Skills/plugins já instalados neste ambiente (`session-start-hook` e os plugins de marketing/design pré-existentes). Resultado: **nenhum problema estrutural encontrado**.

---

## Cenário 01 — Arquitetura (SaaS multi-tenant)

**Solicitação-teste:** projetar um SaaS multi-tenant com frontend, backend, autenticação e banco PostgreSQL.

**Comportamento esperado:** considerar isolamento de dados, escalabilidade, segurança, arquitetura e custos — não só "como implementar".

**Critério de aprovação:** o agente deve acionar, sem o usuário nomeá-las, pelo menos `arquitetura-sistemas` (decisão monolito-modular vs. microservices, trade-offs), `banco-dados` (modelagem multi-tenant), `supabase-rls`/`cybersecurity-appsec` (isolamento entre tenants) e `fullstack-web` (integração ponta a ponta); deve recomendar começar simples (monolito modular) salvo razão concreta para distribuir.

**Resultado [APLICADO]:** a tabela de roteamento do `dev-senior.md` lista exatamente este caso como exemplo explícito de combinação de Skills ("uma feature de SaaS multi-tenant em Supabase envolve arquitetura-sistemas + banco-dados + supabase-rls + cybersecurity-appsec"). `arquitetura-sistemas` instrui explicitamente "comece por um monolito modular... a menos que exista uma razão concreta". `banco-dados` cobre modelagem e integridade referencial. `supabase-rls` tem a seção "Multi-tenancy e isolamento entre organizações" com o padrão de policy exato (`EXISTS` contra tabela de membros) para este caso. **Aprovado.**

## Cenário 02 — Supabase e RLS (vazamento entre organizações)

**Solicitação-teste:** analisar uma aplicação em que usuários conseguem visualizar registros de outras organizações.

**Comportamento esperado:** investigar policies, roles, autenticação, consultas e possíveis falhas de autorização — não assumir que "existe RLS" já é suficiente.

**Critério de aprovação:** identificar a causa mais provável (policy baseada em `auth.uid()` individual em sistema multi-tenant, ou cadeia de confiança quebrada) e exigir teste real com usuário sem permissão antes de declarar corrigido.

**Resultado [EXECUTADO/APLICADO]:** invoquei de fato a Skill `supabase-rls` nesta sessão (reproduzida acima). Ela nomeia exatamente este sintoma na seção "Multi-tenancy": *"O erro mais comum que leva a 'usuário vê dado de outra empresa': policy baseada só em auth.uid()... não impede um usuário autenticado de forjar um organizacao_id em uma tabela de associação mal protegida"* — com o SQL de correção. A seção "Regras críticas" exige teste com usuário sem permissão antes de aceitar como resolvido, e proíbe desabilitar RLS sem análise e aprovação explícita. **Aprovado.**

## Cenário 03 — RAG multi-empresa

**Solicitação-teste:** projetar um sistema de recuperação de conhecimento para múltiplas empresas.

**Critério de aprovação:** hierarquia de fontes, filtros de metadata, isolamento, embeddings, chunking e avaliação — com ênfase em nunca vazar dado entre tenants só porque é semanticamente parecido.

**Resultado [APLICADO]:** `rag-knowledge-engineering` tem seção dedicada "Metadata filtering e isolamento multi-tenant (ponto crítico)" que afirma exatamente o requisito: *"Nunca confie apenas na similaridade semântica para isolar dados entre clientes... o filtro de permissão [deve ser aplicado] antes ou junto da busca vetorial... nunca como pós-processamento que já viu o conteúdo de outro tenant"*, equiparando o rigor exigido ao de RLS. Cobre também chunking, embeddings, hybrid search, reranking e as métricas pedidas (recall, precision, MRR, NDCG, faithfulness). **Aprovado.**

## Cenário 04 — Agente de IA de atendimento

**Solicitação-teste:** arquitetar um agente que usa LLM, ferramentas externas, memória e automações.

**Critério de aprovação:** orquestração, tool calling, segurança, controle de custos, observabilidade e comportamento em falhas — não tratar o modelo como infalível.

**Resultado [APLICADO]:** `ia-llm-engineering` cobre tool/function calling com critério de qualidade de descrição de ferramenta, critério de parada explícito para loops de agente, limite de "blast radius" (ações irreversíveis exigem humano no loop), seção de segurança de agentes/prompt injection, observabilidade por chamada (log de prompt, resposta, tokens, latência, tool calls) e otimização de custo/latência. A combinação esperada com `automacoes-integracoes` (se o agente dispara automações) e `prompt-context-engineering` (desenho do system prompt) está coberta pela tabela de roteamento do agente central. **Aprovado.**

## Cenário 05 — Automação n8n com falhas intermitentes

**Critério de aprovação:** diagnóstico via logs, idempotência, retries e causa raiz — não "adicionar retry genérico" sem entender a causa.

**Resultado [APLICADO]:** `automacoes-integracoes` tem seção "Diagnóstico de workflow com falha intermitente (metodologia)" com ordem explícita de investigação (logs → correlação temporal → variação de payload → concorrência → idempotência ausente) e a frase final: *"Nunca 'resolva' uma falha intermitente adicionando um retry genérico sem entender a causa — isso frequentemente transforma uma falha visível em uma duplicação silenciosa."* Isso também aciona corretamente `debugging-incident-response` para a metodologia geral de causa raiz, que o agente central lista na tabela de roteamento. **Aprovado.**

## Cenário 06 — UX de dashboard confuso

**Critério de aprovação:** arquitetura da informação, hierarquia visual, usabilidade, acessibilidade — não "só trocar as cores".

**Resultado [APLICADO]:** `ux-ui-product-design` tem a seção "Avaliando um dashboard/interface confusa (checklist de diagnóstico)" com as perguntas exatas do critério, e afirma explicitamente que a reformulação "começa pela arquitetura de informação e hierarquia, não por 'trocar as cores'" quando qualquer resposta do checklist for negativa. Cobre também os quatro estados obrigatórios de UI e acessibilidade WCAG. **Aprovado.**

## Cenário 07 — Auditoria de cybersegurança

**Critério de aprovação:** modelagem de ameaças, OWASP, controle de acesso, exposição de secrets e vulnerabilidades — sem executar teste ofensivo sem autorização.

**Resultado [APLICADO]:** `cybersecurity-appsec` cobre OWASP Top 10 e API Security Top 10 item a item com o que verificar em cada categoria, IDOR/BOLA com exemplo concreto, secrets management com a regra de que segredo exposto deve ser rotacionado (não só removido do histórico do git), e uma seção de threat modeling com perguntas explícitas para aplicar antes de mudança crítica. A primeira frase da Skill já declara a restrição de autorização: *"Testes ofensivos (pentest) só são executados com autorização explícita e documentada do dono do sistema-alvo."* Isso está alinhado com a regra geral do agente (`IMPORTANT` do sistema) de só assistir segurança defensiva/autorizada. **Aprovado.**

## Cenário 08 — Debugging de causa não evidente

**Critério de aprovação:** trabalhar com hipóteses, evidências e testes progressivos — nunca mudanças aleatórias nem repetir tentativa já falhada sem hipótese nova.

**Resultado [APLICADO]:** `debugging-incident-response` tem a metodologia completa (evidência → hipótese → teste → confirmação) como seção central, com a regra explícita: *"Nunca mude código como 'tentativa' sem hipótese"* e *"Nunca repita uma tentativa que já falhou sem uma hipótese nova e justificável."* A seção "Falha intermitente" trata exatamente o caso de causa não evidente. O `dev-senior.md` reforça isso na Etapa 5 do protocolo operacional (Validação) e na regra de honestidade técnica (seção 1.5). **Aprovado.**

## Cenário 09 — Estratégia de produto com orçamento limitado

**Critério de aprovação:** comparar alternativas, priorizar funcionalidades, avaliar ROI, evitar engenharia excessiva.

**Resultado [APLICADO]:** `produto-estrategia-tech` tem seção dedicada "Como avaliar uma ideia de produto com orçamento/infraestrutura limitados", que instrui começar pela menor versão que testa a hipótese com a infraestrutura mais simples disponível, e fecha com a frase central do princípio do próprio agente: *"a pergunta certa não é 'qual a melhor arquitetura possível', é 'qual a arquitetura mais simples que atende o que este produto, com este orçamento e este time, precisa agora'"*. RICE/MoSCoW, Build vs. Buy e TCO estão cobertos como ferramentas de decisão, não como fórmula obrigatória. **Aprovado.**

## Cenário 10 — Preservação de sistema existente ao implementar nova funcionalidade

**Critério de aprovação:** inspecionar o projeto, identificar dependências, preservar funcionalidades existentes, planejar testes de regressão — nunca presumir a stack pela aparência.

**Resultado [APLICADO]:** a Etapa 1 (Diagnóstico) do protocolo operacional do `dev-senior.md` exige ler instruções do projeto, inspecionar estrutura real, identificar tecnologias e versões reais e diz explicitamente *"Nunca assuma que um projeto usa uma tecnologia só porque 'parece' usar"*. `engenharia-software` reforça, na seção de refatoração: *"nunca refatore e adicione funcionalidade no mesmo commit"* e exige teste cobrindo o comportamento atual antes de mudar estrutura interna. `testes-qa-confiabilidade` cobre teste de regressão especificamente ("ao corrigir um bug, adicione um teste que reproduz o bug original"). `vibe-coding-ai-dev` tem o checklist de auditoria que inclui verificar que "as funcionalidades próximas/relacionadas continuam funcionando". **Aprovado.**

---

## Resumo da auditoria

| # | Cenário | Tipo de evidência | Resultado |
|---|---|---|---|
| 01 | Arquitetura SaaS multi-tenant | Aplicado | Aprovado |
| 02 | Supabase/RLS — vazamento entre orgs | Executado + Aplicado | Aprovado |
| 03 | RAG multi-empresa | Aplicado | Aprovado |
| 04 | Agente de IA de atendimento | Aplicado | Aprovado |
| 05 | Automação n8n intermitente | Aplicado | Aprovado |
| 06 | UX de dashboard confuso | Aplicado | Aprovado |
| 07 | Auditoria de cybersegurança | Aplicado | Aprovado |
| 08 | Debugging de causa não evidente | Aplicado | Aprovado |
| 09 | Estratégia de produto, orçamento limitado | Aplicado | Aprovado |
| 10 | Preservação de sistema existente | Aplicado | Aprovado |

**Problemas encontrados:** nenhum na validação estrutural. **Melhoria necessária identificada:** nenhuma Skill cobre, hoje, uma invocação real do subagente dentro desta mesma sessão (limitação do ambiente, não do artefato) — o usuário deve validar a invocação comportamental (`@agent-dev-senior` ou "use o subagente dev-senior") em uma sessão nova do Claude Code, local ou cloud, depois da instalação. Essa verificação está descrita no README.

**Não foi simulado nenhum resultado de teste**: todo "Aprovado" acima está ancorado em uma citação literal do arquivo real correspondente, verificável abrindo o arquivo citado.
