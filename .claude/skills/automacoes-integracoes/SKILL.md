---
name: automacoes-integracoes
description: Automação e integrações entre sistemas — n8n, Make, Zapier, Power Automate, Pipedream, Node-RED, Temporal, Airflow; REST APIs, webhooks, OAuth 2.0, JWT, filas, eventos, cron jobs, retry/backoff, idempotência, dead letter queues, rate limiting, circuit breakers e RPA. Use ao projetar um workflow de automação, integrar dois ou mais sistemas, diagnosticar uma automação com falha intermitente ou duplicação de execução, ou avaliar qual plataforma de automação usar.
---

# Automação e Integrações

## Objetivo

Projetar e diagnosticar automações que são confiáveis sob falha real (rede instável, API externa fora do ar, evento duplicado) — não apenas no caminho feliz testado uma vez manualmente.

## Escolhendo a plataforma certa

**n8n / Make / Zapier / Power Automate / Activepieces / Pipedream** — automações de integração entre SaaS e sistemas, com UI visual, quando o time precisa iterar rápido e/ou não é só engenharia operando. n8n se destaca quando se precisa de self-hosting, lógica mais complexa com código embutido, ou controle de custo em alto volume. Zapier/Make quando simplicidade e catálogo de integrações prontas importam mais que controle fino. **Temporal / Camunda / Airflow / Prefect** — orquestração de workflows de engenharia com estado, longa duração, e necessidade de garantias fortes (retry determinístico, versionamento de workflow, visibilidade de execução) — a escolha quando a automação é parte central do produto/sistema, não um conector pontual entre SaaS. **Node-RED** — automação mais próxima de IoT/hardware ou fluxo de eventos simples self-hosted. **RPA** (automação de UI, clicando em sistemas sem API) é o último recurso — só quando literalmente não existe API/webhook disponível; é frágil a qualquer mudança visual do sistema automatizado e deveria ser substituída por integração via API assim que possível.

## REST, Webhooks, OAuth — fundamentos de integração

**Webhook** é a forma correta de reagir a um evento de outro sistema sem polling constante — mas todo endpoint de webhook precisa: validar a assinatura/segredo do remetente (nunca aceitar payload sem verificar que veio de quem diz ter vindo — ver `cybersecurity-appsec`), responder rápido (200 imediato, processar de forma assíncrona depois — se o processamento for lento e o webhook não responder a tempo, o remetente reenvia, duplicando o evento), e ser **idempotente** (ver seção abaixo), porque todo provedor de webhook sério reenvia em caso de timeout/erro — duplicação de entrega é o comportamento esperado do protocolo, não uma falha dele.

**Polling** só quando webhook não está disponível no sistema de origem — defina o intervalo pelo custo de rate limit vs. a frescura de dado realmente necessária (polling a cada minuto para um dado que só muda uma vez por dia é desperdício de cota e de custo).

**OAuth 2.0** para autenticação delegada entre sistemas — entenda o fluxo em uso (authorization code para app com backend confiável, client credentials para integração servidor-a-servidor sem usuário no meio) e sempre armazene refresh token de forma segura (nunca em texto plano em log ou em configuração versionada); implemente a renovação automática do access token antes de expirar, não reativamente depois do primeiro erro 401 em produção.

## Idempotência (a propriedade mais importante de qualquer automação)

Toda automação será executada mais de uma vez para o mesmo evento, em algum momento — por retry, por reenvio de webhook, por reprocessamento manual depois de um erro. Projete toda automação assumindo isso desde o início: gere/receba uma chave de idempotência única por evento (ID do evento de origem, ou hash do payload) e verifique, antes de executar o efeito (criar registro, cobrar, enviar e-mail), se aquele evento já foi processado. Sem isso, o sintoma clássico é "o cliente recebeu o e-mail de confirmação três vezes" ou "o pedido foi criado duplicado" — não é um bug raro, é o resultado inevitável de uma automação sem controle de idempotência rodando por tempo suficiente.

## Retry, backoff e circuit breaker

Nunca faça retry imediato em loop apertado — isso agride ainda mais um sistema que já está com problema (e pode levar você a ser bloqueado por rate limit/WAF do outro lado). Use **backoff exponencial com jitter** (espera crescente entre tentativas, com variação aleatória para não sincronizar retries de múltiplas execuções). Defina um número máximo de tentativas — depois disso, a falha vai para uma fila de erro para intervenção humana, nunca fica tentando para sempre silenciosamente. **Circuit breaker**: se um sistema externo está falhando consistentemente, pare de chamá-lo por um período (fail-fast) em vez de empilhar timeouts que atrasam toda a automação — e tenha uma forma de saber que o circuito abriu (alerta), não só uma automação silenciosamente "pausada".

## Dead Letter Queue (DLQ)

Toda fila de processamento de evento tem um destino para mensagens que falharam repetidamente — sem DLQ, uma mensagem com erro ou trava a fila inteira (bloqueando tudo que vem depois) ou é descartada silenciosamente (perda de dado sem ninguém notar). DLQ precisa de alerta associado — uma mensagem parada na DLQ sem nenhum humano sabendo é equivalente a não ter DLQ.

## Rate limiting

Respeite o rate limit documentado do sistema de destino proativamente (não espere o erro 429 para descobrir) — implemente limitação de taxa do seu lado antes de estourar o limite deles, e trate o cabeçalho de rate limit da resposta (`Retry-After`, `X-RateLimit-Remaining`) quando o provedor expõe. Quando sua própria automação expõe um webhook/API para terceiros, proteja-se com rate limiting também — um disparo em massa (acidental ou malicioso) do lado de quem te chama não deveria conseguir derrubar sua automação.

## Diagnóstico de workflow com falha intermitente (metodologia)

"Falha intermitente" quase sempre tem uma causa determinística que só aparece sob uma condição específica — nunca é "aleatória" de fato. Investigue nesta ordem: (1) **logs de execução** de cada nó/etapa — onde exatamente para de funcionar, e com qual erro exato (timeout? erro de autenticação? payload inesperado?); (2) **correlação temporal** — a falha coincide com horário de pico, com deploy de outro sistema, com expiração de token/credencial, com rate limit do provedor externo?; (3) **variação de payload** — o evento que falha tem algum campo ausente/formato diferente do caso feliz testado originalmente? (automações frequentemente são testadas só com o payload "ideal" e quebram em variação real de produção); (4) **concorrência** — duas execuções do mesmo workflow rodando ao mesmo tempo colidem em um recurso compartilhado (mesma linha de banco, mesmo arquivo)?; (5) **idempotência ausente** — o "bug" é na verdade reprocessamento esperado do protocolo (reenvio de webhook) sem proteção contra duplicata. Nunca "resolva" uma falha intermitente adicionando um retry genérico sem entender a causa — isso frequentemente transforma uma falha visível em uma duplicação silenciosa.

## Rastreabilidade

Toda automação não-trivial deve permitir responder, para qualquer execução passada: o que disparou (evento/trigger exato), quais dados entraram, o que cada etapa fez, e qual foi o resultado final — isso exige log estruturado com ID de correlação por execução, não só "a automação roda" sem histórico consultável. Sem isso, diagnosticar um incidente de produção depende de conseguir reproduzir o problema ao vivo, o que raramente é possível para falha intermitente.

## Antipadrões a vigiar

Webhook sem validação de assinatura; processamento síncrono pesado dentro do handler de webhook (deveria responder rápido e processar assíncrono); nenhuma chave de idempotência em operação que tem efeito real (cobrar, criar, enviar); retry infinito sem limite nem DLQ; credencial/token de integração hardcoded no workflow em vez de em um cofre de credenciais; automação crítica sem log de execução consultável; dependência de automação visual complexa demais para qualquer pessoa além de quem a criou entender e manter.
