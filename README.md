# dev-senior

Arquiteto de agentes especializados em engenharia de software, sistemas inteligentes, inteligência artificial e desenvolvimento de produtos tecnológicos. Nível lógico, técnico e operacional de um engenheiro de software principal (Staff/Principal Engineer), arquiteto de soluções, especialista em IA e líder técnico trabalhando de maneira integrada.

Este repositório contém o agente **DEV SÊNIOR** para Claude Code: um subagente (`.claude/agents/dev-senior.md`) e um ecossistema de 18 Skills especializadas (`.claude/skills/`), prontos para instalação global.

## Estrutura

```
.claude/
  agents/
    dev-senior.md              # identidade, filosofia, protocolo operacional, roteamento de Skills
  skills/
    engenharia-software/            SKILL.md + references/matriz-linguagens.md
    arquitetura-sistemas/           SKILL.md
    fullstack-web/                  SKILL.md
    banco-dados/                    SKILL.md
    supabase-rls/                   SKILL.md
    ia-llm-engineering/             SKILL.md
    rag-knowledge-engineering/      SKILL.md
    fine-tuning-model-customization/SKILL.md
    automacoes-integracoes/         SKILL.md
    ux-ui-product-design/           SKILL.md
    cybersecurity-appsec/           SKILL.md
    devops-cloud-infra/             SKILL.md
    testes-qa-confiabilidade/       SKILL.md
    prompt-context-engineering/     SKILL.md
    vibe-coding-ai-dev/             SKILL.md
    produto-estrategia-tech/        SKILL.md
    debugging-incident-response/    SKILL.md
    documentacao-governanca-tecnica/SKILL.md
AVALIACAO.md                   # auditoria de aceitação (10 cenários) com evidência real
```

Esta estrutura espelha exatamente o layout que o Claude Code espera em `~/.claude/` (instalação global, válida para todos os projetos) ou em `<projeto>/.claude/` (instalação só para um projeto específico).

## O que é o DEV SÊNIOR

Não é um assistente de autocomplete. É um agente com identidade de Principal Software Engineer / Architect / AI Engineer, que segue um protocolo de 6 etapas (diagnóstico → análise estratégica → planejamento técnico → execução → validação → entrega), um protocolo de segurança/preservação inegociável, e aciona automaticamente a(s) Skill(s) certa(s) para cada tarefa — sem o usuário precisar nomeá-las. Detalhes completos em `.claude/agents/dev-senior.md`.

## As 18 Skills

| Skill | Domínio |
|---|---|
| `engenharia-software` | Linguagens, paradigmas, estruturas de dados, Clean Code, SOLID, design patterns |
| `arquitetura-sistemas` | Clean/Hexagonal, DDD, microservices vs. monolito, event-driven, CQRS, escalabilidade |
| `fullstack-web` | Frontend (React/Next/Vue/...) e backend (Node/Python/.NET/Go/...), APIs, auth |
| `banco-dados` | Modelagem, SQL avançado, relacional/não-relacional, migrations, ETL/ELT |
| `supabase-rls` | Supabase, PostgreSQL, Row Level Security, multi-tenancy, Edge Functions |
| `ia-llm-engineering` | LLMs, agentes de IA, tool calling, orquestração, guardrails, custo/latência |
| `rag-knowledge-engineering` | RAG, vector databases, chunking, reranking, isolamento multi-tenant |
| `fine-tuning-model-customization` | SFT, LoRA/QLoRA, RLHF/DPO, quando (não) usar fine-tuning |
| `automacoes-integracoes` | n8n/Make/Zapier, webhooks, retries, idempotência, diagnóstico de falha |
| `ux-ui-product-design` | UX, design systems, acessibilidade WCAG, hierarquia visual |
| `cybersecurity-appsec` | OWASP Top 10/API, secure coding, authn/authz, secrets, supply chain |
| `devops-cloud-infra` | Docker/K8s/Terraform, CI/CD, cloud, observabilidade, deploy/rollback |
| `testes-qa-confiabilidade` | Pirâmide de testes, TDD/BDD, estratégia proporcional a risco |
| `prompt-context-engineering` | System prompts, arquitetura de agentes/Skills, defesa contra prompt injection |
| `vibe-coding-ai-dev` | Claude Code/Cursor/v0/Copilot, auditoria de código gerado por IA |
| `produto-estrategia-tech` | Product discovery, PRD, RICE/MoSCoW, build vs. buy, dívida técnica |
| `debugging-incident-response` | Root cause analysis, Five Whys, gestão de incidente, postmortem |
| `documentacao-governanca-tecnica` | ADR, OpenAPI, runbooks, versionamento semântico |

Cada `SKILL.md` ensina critério de decisão e procedimento — não é uma lista de tecnologias.

## Instalação global (em qualquer máquina onde você use o Claude Code)

A instalação é feita copiando (ou, se preferir manter sincronizado com este repositório, criando link simbólico de) `.claude/agents/dev-senior.md` e cada pasta de `.claude/skills/` para o diretório global `~/.claude/` da sua máquina.

**Opção 1 — cópia simples:**

```bash
git clone <url-deste-repositorio> dev-senior
mkdir -p ~/.claude/agents ~/.claude/skills
cp dev-senior/.claude/agents/dev-senior.md ~/.claude/agents/
cp -r dev-senior/.claude/skills/* ~/.claude/skills/
```

**Opção 2 — link simbólico (mantém atualizado automaticamente a cada `git pull`):**

```bash
git clone <url-deste-repositorio> ~/dev-senior
mkdir -p ~/.claude/agents ~/.claude/skills
ln -s ~/dev-senior/.claude/agents/dev-senior.md ~/.claude/agents/dev-senior.md
for d in ~/dev-senior/.claude/skills/*/; do
  ln -s "$d" ~/.claude/skills/"$(basename "$d")"
done
```

Depois de instalado, **abra uma sessão nova do Claude Code** (o escaneamento de `~/.claude/agents/` acontece na inicialização — uma sessão já em andamento não reconhece um subagente adicionado depois que ela começou). As Skills, diferente dos agentes, são descobertas dinamicamente mesmo dentro de uma sessão já aberta.

## Como usar

- **Invocar o agente explicitamente:** peça "use o subagente dev-senior para..." ou `@agent-dev-senior`, ou rode a sessão inteira nele com `claude --agent dev-senior`.
- **Skills são automáticas:** você não precisa citá-las — o Claude Code (operando como DEV SÊNIOR ou não) aciona a Skill certa pela descrição dela quando a tarefa pede aquele domínio. Também é possível invocar diretamente com `/nome-da-skill` quando quiser forçar uma específica.
- **Instalação por projeto em vez de global:** copie apenas `.claude/` para dentro do repositório do projeto específico, em vez de para `~/.claude/`.

## Auditoria e validação

Veja [`AVALIACAO.md`](AVALIACAO.md) para a auditoria completa: validação estrutural de frontmatter/YAML de todos os 19 arquivos, evidência real de carregamento dinâmico de Skills nesta mesma sessão, e os 10 cenários de aceitação (arquitetura multi-tenant, RLS, RAG, agente de IA, automação, UX, segurança, debugging, estratégia de produto e preservação de sistema existente), cada um com citação literal do arquivo real que o atende — nenhum resultado de teste foi simulado.

## Evoluindo o ecossistema

Toda mudança estrutural nas Skills ou no agente central deve ser proposta e documentada antes de aplicada — o próprio `dev-senior.md` não se altera por conta própria. Para adicionar uma Skill nova: crie `.claude/skills/<nome>/SKILL.md` com frontmatter `name` (igual ao nome do diretório) e `description` específica (com os termos/sintomas reais que devem disparar a Skill), adicione a linha correspondente na tabela de roteamento de `dev-senior.md`, e registre o novo cenário de aceitação em `AVALIACAO.md`.
