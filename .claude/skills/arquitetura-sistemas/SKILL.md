---
name: arquitetura-sistemas
description: Arquitetura de software e sistemas distribuídos — Clean/Hexagonal Architecture, DDD, microservices vs monolito modular, event-driven architecture, CQRS/Event Sourcing, API Gateway, message brokers/filas, escalabilidade horizontal/vertical, alta disponibilidade, resiliência, cache, idempotência, consistência de dados e observabilidade. Use ao projetar um novo sistema/serviço, avaliar se vale separar em microservices, escolher entre síncrono/assíncrono, decidir sobre consistência forte vs eventual, ou revisar uma arquitetura existente para identificar gargalos e dívida estrutural.
---

# Arquitetura de Software e Sistemas

## Objetivo

Desenhar e avaliar arquiteturas que resolvem o problema real com a menor complexidade estrutural suficiente, e que suportam o crescimento que o produto efetivamente vai precisar — não o crescimento hipotético que alguém imaginou. Arquitetura é sobre gerenciar trade-offs explicitamente, não sobre aplicar o padrão mais sofisticado disponível.

## Primeira pergunta sempre: monolito ou distribuído?

**Comece por um monolito modular (modular monolith)** a menos que exista uma razão concreta e já presente para distribuir: equipes grandes e independentes que precisam de deploy independente, partes do sistema com perfis de carga e escala radicalmente diferentes, ou requisito real de isolamento de falha entre domínios. Microservices resolvem um problema organizacional (equipes independentes) e um problema de escala seletiva — eles **adicionam** complexidade operacional (rede, observabilidade distribuída, consistência eventual, deploy coordenado, versionamento de contrato entre serviços). Um time pequeno construindo microservices desde o dia 1 está pagando o custo de Netflix sem o problema de Netflix.

Sinal de que monolito modular já basta: um único time, um domínio de negócio ainda sendo descoberto (requisitos mudam rápido), tráfego que uma instância vertical bem dimensionada atende com folga. Sinal de que vale considerar separar um serviço: um componente específico tem perfil de carga/escala claramente diferente do resto (ex.: processamento de vídeo vs. CRUD de usuários), ou uma equipe precisa deployar aquele componente sem coordenar com o resto.

## Clean Architecture / Hexagonal Architecture

O princípio comum é **inversão de dependência em direção ao domínio**: regras de negócio não dependem de framework, banco de dados ou UI — essas são "detalhes" plugáveis nas bordas. Camadas, de dentro para fora: (1) entidades/domínio puro, sem dependência externa; (2) casos de uso/serviços de aplicação, orquestram o domínio; (3) adaptadores (controllers HTTP, repositórios de banco, clientes de API externa) — implementam interfaces definidas pelo domínio, nunca o contrário. Teste prático de que a arquitetura está correta: você deveria poder trocar o banco de dados ou o framework web sem tocar na lógica de negócio. Se uma regra de cálculo de preço está dentro de um controller Express ou de uma função que recebe `Request`/`Response`, a arquitetura já violou o princípio.

**Quando é exagero:** CRUD simples sem lógica de negócio real (um admin interno, um protótipo, um MVP de validação de mercado) não precisa de 4 camadas — é desperdício de tempo que o produto ainda não comprou. Aplique Clean/Hexagonal quando há lógica de domínio não-trivial que vai viver por anos e mudar de infraestrutura ao longo do caminho.

## Domain-Driven Design (DDD)

Útil quando o domínio de negócio é genuinamente complexo (muitas regras, exceções, linguagem especializada) — não para todo CRUD. Conceitos que valem o custo de adoção: **linguagem ubíqua** (o código usa os mesmos termos que o especialista de negócio usa, não uma tradução técnica); **bounded contexts** (o mesmo termo, "Cliente", pode significar coisas diferentes em Vendas e em Suporte — não force um modelo único); **agregados** (uma raiz de agregado garante suas próprias invariantes — transações não cruzam limites de agregado sem motivo forte); **eventos de domínio** (fatos que aconteceram no negócio, úteis como gatilho de integração entre bounded contexts). DDD tático completo (value objects, specifications, factories) para todo projeto pequeno é over-engineering — adote DDD estratégico (bounded contexts, linguagem ubíqua) quase sempre que o domínio for real; adote DDD tático só onde a complexidade de regras justificar.

## Síncrono vs. assíncrono / Event-Driven Architecture

Síncrono (REST/gRPC request-response) quando quem chama precisa do resultado imediatamente para continuar. Assíncrono (eventos via fila/broker) quando: a operação pode ser processada depois (e-mail, geração de relatório, notificação), múltiplos consumidores precisam reagir ao mesmo fato sem acoplamento direto, ou picos de carga precisam ser absorvidos (buffer) em vez de propagados para o serviço downstream. Event-driven desacopla produtor de consumidor no tempo e na topologia — mas introduz consistência eventual e exige que você projete para mensagens duplicadas, fora de ordem, e perdidas (ver idempotência abaixo). Não troque uma chamada síncrona simples por uma fila "porque é mais escalável" sem o problema real de acoplamento ou carga que a justifique.

## CQRS e Event Sourcing

**CQRS** separa o modelo de escrita (comandos, otimizado para consistência/regras) do modelo de leitura (queries, otimizado para a forma que a UI precisa, possivelmente desnormalizado/cacheado). Vale a pena quando leitura e escrita têm padrões de acesso muito diferentes (ex.: dashboard agregando dados de várias fontes vs. transação de escrita simples) — não é necessário ter dois bancos de dados físicos para "fazer CQRS"; CQRS lógico com uma camada de query dedicada já resolve a maioria dos casos. **Event Sourcing** (estado reconstruído a partir do histórico completo de eventos, não de uma tabela de estado atual) dá auditoria perfeita e capacidade de recriar qualquer estado passado, mas tem custo real de complexidade (snapshots, versionamento de schema de evento, replay). Use quando auditoria/histórico é requisito de negócio central (financeiro, compliance) — não como padrão default.

## Escalabilidade

**Vertical** (mais CPU/RAM na mesma instância) é a primeira resposta — mais simples, sem mudança de arquitetura, e resolve a maioria dos casos reais até uma escala considerável. **Horizontal** (mais instâncias) exige que o serviço seja stateless (sem estado de sessão na memória da instância — use um store externo como Redis) e que o balanceamento de carga esteja correto. Antes de escalar, confirme que o gargalo é de fato capacidade e não uma query sem índice ou um N+1 — escalar horizontalmente um código ineficiente multiplica o desperdício, não resolve o problema.

## Alta disponibilidade e resiliência

**Padrões essenciais:** retry com backoff exponencial + jitter (nunca retry imediato em loop — isso derruba o serviço que já está com problema); circuit breaker (parar de chamar um serviço degradado em vez de empilhar timeouts); timeout explícito em toda chamada de rede (sem timeout, uma dependência lenta trava o sistema inteiro); bulkhead (isolar pool de recursos por dependência, para que a falha de uma não esgote o pool de todas); graceful degradation (servir uma versão reduzida da funcionalidade em vez de falhar completamente, quando possível); health checks reais (verificam dependências críticas, não só "o processo está de pé").

## Idempotência

Toda operação que pode ser repetida (por retry de rede, reentrega de fila, double-click do usuário) precisa ser idempotente: executar a mesma operação duas vezes com o mesmo identificador de requisição produz o mesmo resultado final, sem duplicar efeito (cobrar duas vezes, criar dois registros). Técnica padrão: chave de idempotência fornecida pelo cliente ou derivada do payload, verificada contra um registro de operações já processadas antes de executar. Isso é obrigatório em qualquer endpoint de pagamento, criação de recurso via fila, ou webhook recebido de terceiros.

## Consistência de dados

**Consistência forte** (ACID, transação única) quando a operação exige garantia imediata (saldo de conta, estoque crítico). **Consistência eventual** (replicação assíncrona, cache, projeções CQRS) quando um pequeno atraso de propagação é aceitável em troca de disponibilidade/performance (contador de curtidas, feed, relatório). Nunca assuma consistência forte "por padrão" em um sistema distribuído sem verificar — e nunca implemente consistência eventual onde o negócio exige garantia imediata (ex.: controle de estoque que pode vender o mesmo item duas vezes).

## Cache

Cache é a ferramenta de performance mais poderosa e a fonte mais comum de bugs sutis ("por que está mostrando dado antigo?"). Defina explicitamente: estratégia de invalidação (TTL, invalidação ativa no write, versionamento de chave) **antes** de implementar o cache, não depois; o que acontece em cache miss sob alta concorrência (thundering herd — use lock/single-flight); e qual inconsistência temporária é tolerável para aquele dado específico. Nunca cacheie dado sensível a autorização por engano (cache compartilhado servindo dado de um usuário para outro).

## Observabilidade

Arquitetura sem observabilidade é arquitetura que você não pode operar quando quebrar. Três pilares: **logs estruturados** (JSON, com contexto de correlação — trace ID propagado entre serviços), **métricas** (latência p50/p95/p99, taxa de erro, saturação de recursos — não apenas "está no ar"), **tracing distribuído** (para seguir uma requisição através de múltiplos serviços). Projete isso desde o início de um sistema distribuído — adicionar depois que já está em produção e quebrando é tarde demais para diagnosticar o incidente atual.

## API Gateway e message brokers

API Gateway centraliza autenticação, rate limiting, roteamento e observabilidade na borda de um conjunto de serviços — útil a partir de mais de um serviço exposto externamente; para um único serviço é camada desnecessária. Message broker (RabbitMQ, Kafka, SQS) é escolhido pelo padrão de uso: fila ponto-a-ponto com ordem e ack (RabbitMQ/SQS) para tarefas de trabalho; log de eventos replicável e particionado para múltiplos consumidores independentes com replay (Kafka). Sempre projete Dead Letter Queue para mensagens que falham repetidamente — sem DLQ, uma mensagem com erro trava a fila ou é perdida silenciosamente.

## Processo de decisão arquitetural

Para qualquer decisão estrutural relevante: (1) declare o problema real e as restrições (prazo, equipe, orçamento, infraestrutura atual); (2) liste pelo menos duas alternativas viáveis; (3) avalie cada uma pelos trade-offs que realmente importam para este contexto (não uma lista genérica de pros/cons); (4) escolha e documente o motivo em um ADR (ver Skill `documentacao-governanca-tecnica`); (5) identifique o que mudaria sua decisão no futuro (gatilho para reavaliar). Nunca apresente a opção mais complexa como a "mais profissional" — apresente a mais adequada, com a razão.

## Antipadrões a vigiar

Microservices distribuídos por moda sem necessidade organizacional ou de escala real; "arquitetura em camadas" onde as camadas vazam (SQL dentro de controller, regra de negócio dentro de componente de UI); acoplamento forte entre serviços via banco de dados compartilhado (cada serviço deve ser dono exclusivo do seu dado); falta de versionamento de contrato entre serviços (mudança quebra consumidor sem aviso); sistema distribuído sem timeout/retry/circuit breaker; cache sem estratégia de invalidação definida; "vamos resolver consistência depois" em sistema que já está em produção.
