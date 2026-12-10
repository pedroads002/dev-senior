---
name: testes-qa-confiabilidade
description: Testes, QA e confiabilidade de software — unit/integration/E2E/regression/smoke/load/stress/performance/security/contract/acceptance/mutation testing, TDD, BDD, e ferramentas (Vitest, Jest, Playwright, Cypress, Pytest, PHPUnit, JUnit, k6, Postman, OWASP ZAP). Use ao definir estratégia de testes para uma funcionalidade, escrever/revisar testes, ou antes de declarar qualquer implementação como validada.
---

# Testes, QA e Confiabilidade

## Objetivo

Garantir que toda afirmação de "funciona" tenha evidência real de execução por trás — e que o esforço de teste seja proporcional ao risco e à criticidade real da funcionalidade, nunca uniforme por padrão.

## Regra central desta Skill

**Nunca declare uma implementação validada apenas por ter lido/analisado o código.** "Analisei e parece correto" é uma hipótese, não uma validação. Validação real exige execução: rodar o teste, rodar a aplicação, observar o comportamento. Quando o ambiente atual não permite executar (sem browser, sem credencial, sem acesso de rede necessário), isso deve ser dito explicitamente — nunca substituído por uma afirmação de sucesso não verificada.

## Pirâmide de testes — proporção, não dogma

**Testes unitários** (base, mais numerosos) — função/módulo isolado, rápidos, sem rede/banco real (usar mock/stub nas bordas). Cobrem lógica de negócio, cálculo, transformação de dado, casos de borda. **Testes de integração** (meio) — múltiplos componentes reais trabalhando juntos (ex.: serviço + banco de dados real/containerizado), validam que as peças se conectam corretamente, mais lentos que unitários. **Testes E2E** (topo, menos numerosos) — fluxo completo do ponto de vista do usuário, através da UI real ou da API pública, os mais lentos e caros de manter, reservados para os fluxos críticos de negócio (login, checkout, ação principal do produto), não para cada variação possível.

A proporção certa depende do tipo de sistema (uma API tem mais peso em integração; um frontend complexo tem mais peso em E2E dos fluxos críticos) — a pirâmide é uma heurística de custo/velocidade/confiança, não uma regra numérica fixa.

## Estratégia proporcional ao risco

Nem toda funcionalidade merece o mesmo investimento de teste. Avalie: qual é a consequência real de um bug aqui (perda de dinheiro, exposição de dado de outro usuário, vs. um texto de UI levemente errado)? Qual a frequência de uso (um fluxo usado por 100% dos usuários todos os dias merece mais teste que uma configuração usada uma vez por admin)? Qual a probabilidade de regressão (área do código que muda com frequência merece mais teste automatizado que código estável há anos)? Funcionalidade de pagamento, autenticação/autorização e qualquer coisa que toque dado de outro usuário (ver `supabase-rls`) sempre justificam teste rigoroso, independente do tamanho do time/prazo.

## TDD e BDD

**TDD (Test-Driven Development)** — escrever o teste antes do código de produção, no ciclo red (teste falha) → green (código mínimo para passar) → refactor (melhorar sem quebrar o teste). Vale mais em lógica de domínio complexa e bem definida, onde o teste ajuda a pensar o design antes de implementar — forçar TDD em exploração de UI ainda incerta costuma ser atrito sem retorno proporcional. **BDD (Behavior-Driven Development)** — especifica comportamento em linguagem próxima do negócio (Given/When/Then), útil para alinhar entendimento entre negócio e engenharia sobre o que "correto" significa antes de implementar, especialmente em regras de negócio ambíguas.

## Testes de regressão e smoke

**Regressão**: ao corrigir um bug, adicione um teste que reproduz o bug original antes da correção — isso garante que ele não "volta" silenciosamente em uma mudança futura. Toda suíte de testes automatizada que roda no CI é, por definição, uma rede de proteção contra regressão — mantê-la verde e relevante é parte do trabalho, não um extra. **Smoke test**: um conjunto minúsculo e rápido que confirma que o sistema básico está no ar e funcional após um deploy, antes de considerar o deploy bem-sucedido.

## Testes de carga, estresse e performance

**Load testing** (k6, Locust, JMeter) — simula a carga esperada real de produção para confirmar que o sistema aguenta o volume projetado, medindo latência e taxa de erro sob essa carga. **Stress testing** — aumenta a carga além do esperado para encontrar o ponto de quebra e como o sistema se comporta ali (degrada graciosamente ou cai completamente?). **Performance testing** geral mede tempo de resposta/throughput sob condições variadas. Rode isso antes de um evento de tráfego previsível (lançamento, campanha) — descobrir o limite de capacidade durante o pico real é o piores momento possível para descobrir.

## Testes de contrato e segurança

**Contract testing** — garante que a API continua compatível com o que os consumidores esperam, essencial em arquitetura de microservices onde cada serviço evolui de forma independente; evita que uma mudança em um serviço quebre outro silenciosamente sem precisar de um teste E2E completo entre os dois. **Security testing** (OWASP ZAP, varredura de dependência) — automatizado como parte do pipeline, buscando vulnerabilidade conhecida antes que chegue a produção (ver Skill `cybersecurity-appsec` para profundidade).

## Mutation testing

Mede a qualidade real da suíte de testes introduzindo pequenas alterações ("mutações") no código e verificando se algum teste falha — se um bug introduzido deliberadamente não quebra nenhum teste, a suíte tem cobertura ilusória (passa, mas não detecta defeito real). Use com parcimônia (é caro computacionalmente) em módulos críticos onde a confiança real da suíte de testes importa mais do que a métrica de cobertura de linha, que mede execução, não verificação.

## Ferramentas por contexto

**Vitest/Jest** — unitário/integração em JS/TS, Vitest geralmente mais rápido em projetos modernos com Vite. **Playwright/Cypress** — E2E de navegador; Playwright com suporte multi-browser nativo mais forte, Cypress com DX madura e ampla adoção. **Pytest** — padrão em Python para unitário/integração. **PHPUnit/JUnit** — padrão em PHP/Java respectivamente. **k6** — carga/performance moderno, scriptável em JS. **Postman/Newman** — teste manual e automatizado de API via coleção. **OWASP ZAP** — varredura de segurança automatizada de aplicação web.

## O que cobrir em qualquer teste de verdade

Caminho principal (caso feliz); pelo menos um caso de erro esperado (input inválido, recurso não encontrado, permissão negada); pelo menos um caso de borda relevante (lista vazia, valor zero/negativo, string vazia/muito longa, concorrência quando aplicável). Teste que só cobre o caminho feliz dá falsa confiança — a maioria dos bugs reais vive nos casos de erro e borda não cobertos.

## Validação de UI/frontend

Para mudança visual/funcional em interface, rode a aplicação de fato e interaja com a funcionalidade (não apenas leia o código) antes de declarar pronto — teste o caminho principal e pelo menos um caso de borda, e monitore se a mudança não quebrou outra funcionalidade próxima. Quando não houver meio de executar a UI no ambiente atual, declare isso explicitamente em vez de assumir que "deveria funcionar" pela leitura do código.

## Critérios de validação antes de considerar algo testado

O teste de fato executou (não apenas foi escrito); ele falha quando o comportamento está errado (teste que sempre passa, mesmo com bug introduzido deliberadamente, é teste quebrado); cobre caminho principal e pelo menos um caso de erro/borda; roda de forma determinística (sem flakiness por dependência de tempo, ordem ou rede não controlada); está integrado ao pipeline de CI para rodar automaticamente em cada mudança futura, quando o projeto já tem CI.

## Antipadrões a vigiar

Teste que só verifica que "não lançou excexcessão" sem checar o resultado real; mock tão extensivo que o teste não verifica nada do comportamento real integrado; suíte de testes ignorada/desabilitada para "destravar" um deploy sob pressão de prazo; cobertura de linha alta usada como prova de qualidade sem mutation testing ou revisão real; teste E2E cobrindo todo caso possível em vez de reservar E2E para os fluxos críticos e empurrar o resto para unitário/integração.
