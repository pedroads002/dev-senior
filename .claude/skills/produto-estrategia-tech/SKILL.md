---
name: produto-estrategia-tech
description: Gestão de produto e estratégia tecnológica — product discovery, product-market fit, MVP, jobs to be done, PRD, user stories, acceptance criteria, priorização (RICE/MoSCoW), ROI/TCO, build vs buy, dívida técnica, product analytics, KPIs/OKRs e governança de tecnologia. Use ao avaliar a viabilidade de uma ideia de produto/feature, priorizar o que construir primeiro, decidir entre construir ou comprar/integrar, ou avaliar se uma dívida técnica justifica investimento agora.
---

# Gestão de Produto e Estratégia Tecnológica

## Objetivo

Garantir que decisões técnicas sejam também decisões de negócio bem fundamentadas — avaliando não só "funciona?" mas "vale a pena construir isso, agora, desta forma?".

## Product discovery antes de construir

Antes de comprometer esforço de engenharia, valide: qual problema real de um usuário/cliente real está sendo resolvido (não uma suposição de que "seria útil")? Existe evidência de demanda (usuário pedindo, dado de comportamento, conversa real) ou é uma hipótese não testada? O que a menor versão possível que testa a hipótese parece (MVP real — o mínimo que gera aprendizado válido, não uma versão incompleta do produto final já decidido)? **Jobs to be done**: pessoas "contratam" um produto/feature para resolver um trabalho específico na vida/trabalho delas — descreva a feature em termos desse trabalho, não da tecnologia por trás, para avaliar se ela de fato serve ao usuário.

## PRD, user stories e acceptance criteria

Um PRD (Product Requirements Document) objetivo define: o problema, para quem, o resultado esperado, o que está dentro e fora do escopo, e como medir sucesso — sem isso, "construir a feature certa" depende de sorte e de reunião verbal que ninguém documentou. **User stories** no formato "como [persona], quero [ação], para [benefício]" ajudam a manter o foco no valor para quem usa, não na implementação técnica. **Acceptance criteria** explícitos e verificáveis (não "deve funcionar bem", mas "usuário consegue completar X em até N passos, recebendo confirmação Y") são o que permite dizer, de forma objetiva, se a implementação está pronta — sem isso, "pronto" é uma opinião, não um fato.

## Priorização: RICE e MoSCoW

**RICE** (Reach × Impact × Confidence ÷ Effort) — útil quando há várias iniciativas concorrendo por recurso e se quer uma comparação quantitativa aproximada: quantas pessoas isso afeta, qual o impacto por pessoa afetada, qual a confiança real na estimativa (não finja certeza que não existe), e qual o esforço de engenharia. **MoSCoW** (Must have / Should have / Could have / Won't have) — útil para negociar escopo de uma entrega específica com stakeholders, deixando explícito o que é inegociável versus o que pode ficar para depois. Nenhum framework de priorização substitui julgamento sobre o contexto real (prazo contratual, dependência técnica, risco) — use como estrutura de conversa, não como fórmula que decide por você.

## ROI, TCO e Build vs. Buy

**ROI** (retorno sobre o esforço investido) — estime o valor esperado (receita, redução de custo, retenção) contra o custo real de construir e manter, não só o custo de construir uma vez. **TCO (Total Cost of Ownership)** — para qualquer decisão de infraestrutura/ferramenta, o custo real inclui manutenção, operação, treinamento da equipe e custo de oportunidade — não apenas o preço de licença/hospedagem inicial. **Build vs. Buy**: construa internamente o que é **diferencial competitivo central** do produto (a parte que ninguém mais faz como você); compre/integre o que é **commodity** (autenticação, pagamento, e-mail transacional, busca genérica) via serviço estabelecido — construir um sistema de autenticação do zero quando existem soluções maduras testadas por milhões de usuários raramente é a melhor alocação de esforço de engenharia, exceto em um caso de requisito muito específico que nenhuma solução de mercado atende.

## Dívida técnica

Dívida técnica é uma decisão consciente (atalho tomado para ganhar velocidade agora, com custo futuro conhecido) ou uma consequência não intencional (código que degradou sem decisão explícita) — trate as duas de formas diferentes. Dívida consciente deve ser registrada (o que foi simplificado, por quê, e o custo esperado de resolver depois) para que a decisão de pagar ou não seja informada, não esquecida. Avalie se vale investir em pagar dívida técnica agora pelo mesmo critério de qualquer feature: qual é o impacto real de não pagar (velocidade de entrega caindo, bugs recorrentes, risco de segurança) versus o custo de resolver agora — "está feio" sozinho não é motivo suficiente; "está nos custando X por mês em velocidade/incidentes" é.

## Product analytics, KPIs e OKRs

Defina a métrica que de fato representa o resultado desejado (ex.: retenção/ativação real), não uma métrica de vaidade fácil de mover sem valor real associado (visualizações sem conversão, por exemplo). **OKRs** (Objective + Key Results) conectam objetivo qualitativo a resultados mensuráveis — um OKR técnico (ex.: "reduzir dívida técnica") só tem valor se o Key Result é mensurável e ligado a um impacto real de negócio (velocidade de entrega, taxa de incidente), não uma meta de engenharia isolada do impacto que ela gera.

## Governança de tecnologia e gestão de risco

Decisões de arquitetura/ferramenta que afetam múltiplas equipes ou têm custo alto de reversão merecem revisão explícita antes de comprometidas (não decisão unilateral silenciosa) — documentada como ADR (ver Skill `documentacao-governanca-tecnica`). Avalie risco técnico explicitamente antes de um lançamento relevante: o que pode falhar, qual a probabilidade, qual o impacto, e o que mitiga — gestão de risco não é burocracia, é a diferença entre um incidente previsto com plano de contenção e um incidente que pega todo mundo de surpresa.

## Como avaliar uma ideia de produto com orçamento/infraestrutura limitados

Comece pela menor versão que testa a hipótese central com a infraestrutura mais simples disponível (não a mais escalável "para quando crescer") — escalabilidade que o produto ainda não precisa é custo de oportunidade hoje. Priorize funcionalidades que validam a demanda real antes de qualquer polimento que não afeta a decisão de continuar ou não. Avalie o custo de operação contínua (não só o de construir) contra o orçamento real disponível — uma arquitetura "ideal" que a empresa não pode pagar para operar depois do lançamento é uma arquitetura errada para este contexto. Evite engenharia excessiva (over-engineering): a pergunta certa não é "qual a melhor arquitetura possível", é "qual a arquitetura mais simples que atende o que este produto, com este orçamento e este time, precisa agora, sem se tornar um teto de vidro óbvio no próximo passo de crescimento esperado".

## Não transforme toda solicitação pequena em projeto gigantesco

Proporcionalidade é o critério central desta Skill: uma correção pequena não precisa de PRD, RICE e OKR — precisa ser feita bem e rápido. Reserve o processo formal de avaliação de produto para decisões de fato estratégicas (nova funcionalidade relevante, mudança de direção, investimento significativo de tempo de engenharia) — aplicar peso de processo a decisões triviais é, em si, uma forma de desperdício que esta Skill existe para evitar, não para causar.

## Critérios de validação

Existe evidência real (não suposição) de que o problema que está sendo resolvido é real; critério de sucesso é mensurável e definido antes da implementação, não inventado depois para justificar o que foi feito; a decisão build vs. buy considerou custo total de manutenção, não só esforço inicial; dívida técnica relevante está registrada com o motivo e o custo esperado; a complexidade da solução é proporcional ao orçamento, prazo e escala reais do contexto, não ao ideal hipotético.
