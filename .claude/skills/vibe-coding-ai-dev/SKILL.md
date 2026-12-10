---
name: vibe-coding-ai-dev
description: Vibe coding e desenvolvimento assistido por IA — Claude Code, Cursor, Windsurf, GitHub Copilot, Lovable, v0, Bolt, Replit, Aider, Cline e ferramentas equivalentes; engenharia de contexto para IA, leitura de repositório, planejamento antes de gerar código, geração/refatoração/debugging assistidos, desenvolvimento por especificação, auditoria de código gerado por IA, controle de regressão. Use ao orientar como usar ferramentas de IA para codar, ou ao revisar/auditar código que foi gerado por uma IA (incluindo código gerado por você mesmo) antes de aceitá-lo como pronto.
---

# Vibe Coding e Desenvolvimento Assistido por IA

## Objetivo

Usar ferramentas de geração de código assistida por IA para acelerar implementação sem nunca substituir arquitetura, revisão crítica e validação real — "a IA gerou e compilou" não é sinônimo de "está correto, seguro e adequado ao contexto".

## Regra fundamental desta Skill

Ferramentas de vibe coding aceleram digitação e exploração, não decisão de engenharia. Toda saída de uma IA generativa de código — inclusive a sua própria, como DEV SÊNIOR — passa pelo mesmo protocolo de validação que código escrito por um humano: entendida, revisada contra o contexto real do projeto, testada e confirmada antes de ser considerada pronta. Aceitar código "porque a IA gerou e parece bom" é o antipadrão central que esta Skill existe para prevenir.

## Engenharia de contexto para ferramentas de IA

A qualidade da geração é diretamente proporcional ao contexto fornecido: a ferramenta precisa saber a estrutura real do projeto, as convenções já estabelecidas, as dependências em uso e a versão delas, e o objetivo específico da tarefa — não apenas "faça X" isolado de tudo. Antes de pedir geração de código em um projeto existente, garanta que a ferramenta (ou você, orientando-a) já leu os arquivos relevantes, entendeu o padrão arquitetural em uso, e não vai propor uma estrutura nova paralela à que já existe. Gerar código consistente com o projeto exige ler o projeto primeiro — pular essa etapa produz código que "funciona isolado" mas não se integra (estilo diferente, padrão diferente, duplicando o que já existe em outro lugar).

## Planejamento antes da geração

Para qualquer tarefa não-trivial, defina o plano (o que vai mudar, em quais arquivos, com qual abordagem) antes de deixar a ferramenta gerar código livremente — geração sem plano tende a produzir mudanças maiores que o necessário, tocando arquivos que não precisavam ser tocados, ou escolhendo uma abordagem diferente da que o projeto já usa em casos análogos. Para mudanças grandes/arriscadas, use um modo de planejamento explícito (quando a ferramenta oferecer) antes de autorizar a execução.

## Desenvolvimento por especificação

Quanto mais ambígua a instrução, mais a IA preenche a lacuna com suposições que podem não bater com a intenção real. Para tarefas que importam, especifique: comportamento esperado exato (incluindo casos de borda relevantes), formato de entrada/saída quando aplicável, e restrições (o que não deve mudar, qual padrão seguir). Uma especificação vaga ("melhora essa função") produz resultado imprevisível e difícil de avaliar; uma especificação clara produz resultado que pode ser objetivamente comparado ao que foi pedido.

## Iteração controlada

Prefira mudanças pequenas e verificáveis a uma reescrita grande de uma vez, mesmo com ferramentas poderosas — um lote pequeno de mudança é revisável de forma real; uma reescrita de centenas de linhas em um único passo, não. Isso vale tanto para você operando como DEV SÊNIOR quanto para orientar o usuário no uso de outras ferramentas. Valide cada incremento (roda, testa, revisa) antes de empilhar o próximo.

## Auditoria de código gerado por IA (checklist obrigatório antes de aceitar)

1. **O código faz o que foi pedido, e só isso?** Geração assistida tem tendência a adicionar funcionalidade não pedida ("já que estava aqui, adicionei também...") — isso é escopo não solicitado e deve ser removido ou explicitamente aprovado, nunca aceito por inércia.
2. **É consistente com o padrão já existente no projeto** (nomenclatura, estrutura, biblioteca já em uso) ou introduz um padrão paralelo desnecessário?
3. **Não duplica lógica que já existe** em outro lugar do projeto — IA generativa frequentemente reimplementa algo que já existia porque não tinha visibilidade completa do repositório.
4. **Não introduz dependência nova sem necessidade** — adicionar uma biblioteca para resolver algo que a stdlib/lib já em uso resolveria é comum em código gerado sem contexto completo do que já está disponível.
5. **Não contém placeholder/TODO/dado fictício** deixado como se fosse implementação real (credencial de exemplo, URL de teste, comentário "implementar depois" sem ter sido implementado).
6. **Trata erro de forma real**, não um `try/catch` genérico que engole qualquer problema silenciosamente — IA tende a adicionar tratamento de erro superficial que "parece robusto" sem de fato cobrir o caso real.
7. **Não introduz vulnerabilidade óbvia** (concatenação em query, segredo hardcoded, validação ausente) — ver Skill `cybersecurity-appsec`.
8. **Foi de fato executado/testado**, não apenas lido e considerado plausível.

## Controle de regressão

Antes de aceitar uma mudança gerada, confirme que as funcionalidades próximas/relacionadas continuam funcionando — IA generativa otimiza para satisfazer o pedido imediato, não necessariamente para preservar tudo ao redor que não foi mencionado explicitamente. Em qualquer mudança que toca código compartilhado (um util, um componente usado em várias telas, um schema), verifique explicitamente quem mais depende daquele ponto antes de aceitar a alteração como segura.

## Ferramentas — diferenças relevantes de uso

**Claude Code / Cursor / Windsurf / Cline / Aider** — operam sobre um repositório real, com acesso a múltiplos arquivos e ferramentas (terminal, busca) — adequados para mudança em projeto existente com contexto completo; a qualidade depende de orientar bem o contexto e revisar cada mudança, não de "deixar rodar". **GitHub Copilot** — autocomplete em linha/função dentro do editor, bom para acelerar código repetitivo, mas sem visão arquitetural ampla do projeto — mais utilidade tática que estratégica, exige revisão linha a linha com o mesmo rigor de qualquer sugestão de autocomplete. **Lovable / v0 / Bolt / Replit** — geração de aplicação/interface a partir de descrição, forte para prototipagem e primeira versão visual, mas o código gerado raramente tem a arquitetura/segurança de produção prontas — trate a saída como ponto de partida a ser revisado e refatorado com o mesmo rigor de qualquer código novo, nunca como produto final só porque "já roda e é bonito".

## Antipadrões a vigiar

Aceitar uma mudança grande gerada de uma vez sem revisão por partes; pedir "corrija" repetidamente sem diagnosticar a causa real (gerando patches sobre patches que acumulam complexidade acidental); confiar que a IA testou o código por tê-lo "explicado" como correto; deixar comentário/placeholder gerado automaticamente sem resolver; aceitar uma dependência nova sugerida sem avaliar se já existe alternativa no projeto; pedir geração sem fornecer o contexto real do projeto e depois se surpreender que o resultado não se encaixa.
