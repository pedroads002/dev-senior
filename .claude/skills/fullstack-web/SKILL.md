---
name: fullstack-web
description: Desenvolvimento full stack web — frontend (React, Next.js, Vue/Nuxt, Angular, Svelte/SvelteKit, Astro, TypeScript, Tailwind, SSR/SSG/ISR/SPA, gerenciamento de estado) e backend (Node/Express/Fastify/NestJS, Python/FastAPI/Django/Flask, Laravel, Spring Boot, .NET, Go), APIs REST/GraphQL/WebSockets/gRPC, autenticação/autorização, middleware e validação. Use ao construir, revisar ou depurar qualquer aplicação web ponta a ponta, escolher framework/renderização, ou integrar frontend com backend.
---

# Frontend, Backend e Desenvolvimento Full Stack

## Objetivo

Construir aplicações web completas — da interface ao banco — que sejam rápidas, acessíveis, seguras e fáceis de evoluir, escolhendo a estratégia de renderização e a stack certas para o produto real, não a mais badalada no momento.

## Escolhendo estratégia de renderização (a decisão mais importante do frontend)

- **SPA (Single Page App)** — app interno, dashboard logado, ferramenta B2B onde SEO não importa e a experiência interativa domina. Custo: tempo de carregamento inicial maior, SEO ruim sem esforço extra.
- **SSR (Server-Side Rendering)** — conteúdo que precisa de SEO e é dinâmico por requisição (e-commerce, conteúdo personalizado logado). Custo: servidor precisa renderizar a cada request (latência, custo de infra).
- **SSG (Static Site Generation)** — conteúdo que muda raramente (marketing site, blog, docs). Mais rápido e barato possível — serve de CDN, zero renderização em runtime.
- **ISR (Incremental Static Regeneration)** — meio-termo: estático na maior parte do tempo, revalidado em intervalo ou sob demanda (catálogo de produto que muda algumas vezes por dia). Normalmente a melhor opção para conteúdo que "quase sempre" é estático.

Escolha por página, não por projeto inteiro — um app moderno (Next.js, Nuxt, SvelteKit) mistura as quatro estratégias conforme a necessidade real de cada rota. Nunca force SSR em uma página que poderia ser estática "porque o framework suporta" — isso é custo de infraestrutura sem benefício.

## Frameworks de frontend — critério de escolha

- **React / Next.js** — ecossistema maior, mais contratação disponível, App Router do Next.js integra server components, ótimo default quando não há restrição forte.
- **Vue / Nuxt** — curva de aprendizado mais suave, sintaxe de template mais próxima de HTML, boa opção para equipes menores ou migrando de jQuery/Blade.
- **Angular** — framework completo (DI, forms reativos, roteamento robusto) com forte opinião estrutural, comum em times enterprise que já usam TypeScript pesado e querem convenção rígida.
- **Svelte / SvelteKit** — compila para JS vanilla, bundle menor e menos boilerplate de runtime; bom quando performance de bundle é prioridade e a comunidade/ecossistema menor é aceitável.
- **Astro** — "islands architecture" para sites com muito conteúdo estático e pouca interatividade (marketing, docs, blog) com componentes interativos pontuais em qualquer framework.

Em qualquer um, **componentização correta** significa: componente de apresentação (recebe props, renderiza) separado de componente com lógica/estado; sem duplicação de lógica de fetch em múltiplos componentes (extrair hook/composable); sem prop drilling profundo (usar context/store quando passar de 2-3 níveis).

## Gerenciamento de estado

Nem todo estado precisa de uma lib global. Hierarquia de decisão: (1) estado local do componente (`useState`/`ref`) — padrão até prova em contrário; (2) estado de servidor/cache de dados remotos (React Query/TanStack Query, SWR, Apollo Client) — **nunca** trate dado vindo de API como estado global manual (isso reinventa cache, revalidação e loading state que a lib já resolve); (3) estado global de UI real compartilhado entre partes não relacionadas da árvore (tema, usuário autenticado, carrinho) — Zustand/Redux/Pinia/Context, escolhido pelo tamanho do app, não por padrão. O erro mais comum é usar Redux/Context para dado de servidor — isso produz bugs de cache obsoleto que uma lib de data-fetching já resolveria de fábrica.

## Acessibilidade e performance web (ver também `ux-ui-product-design`)

HTML semântico primeiro (`button`, não `div onClick`); todo elemento interativo alcançável por teclado e com foco visível; `alt` em imagem com conteúdo informativo (vazio `alt=""` em decorativa); contraste de cor conforme WCAG AA no mínimo; labels associados a inputs. Performance: lazy-load de imagem/rota fora do viewport inicial; code-splitting por rota; evitar re-render desnecessário (memoização correta, não excessiva); medir com Core Web Vitals real (LCP, CLS, INP), não achismo.

## Backend — critério de escolha de framework

- **Node (Express/Fastify/NestJS)** — mesma linguagem do frontend (produtividade de time full stack JS), ecossistema enorme. NestJS para projeto grande que quer estrutura opinativa (DI, módulos) parecida com Angular/Spring; Fastify quando performance pura de I/O importa mais que convenção.
- **Python (FastAPI/Django/Flask)** — FastAPI para API moderna com validação automática via tipos e OpenAPI gerado; Django quando o projeto precisa de admin, ORM robusto e "baterias inclusas" prontas; Flask para serviço pequeno e simples sem a estrutura do Django.
- **Laravel (PHP)** — produtividade alta para CRUD/backend web tradicional com ORM (Eloquent) e convenções maduras.
- **Spring Boot (Java)** — backend enterprise robusto, DI maduro, forte em ambientes corporativos já investidos em JVM.
- **.NET** — equivalente Microsoft, forte tipagem, bom desempenho, comum em ambientes corporativos Windows/Azure.
- **Go** — microservices/APIs de alta performance e baixo overhead, quando simplicidade operacional (binário único) importa.

## REST, GraphQL, WebSockets, gRPC — quando usar cada um

- **REST** — default saudável para a maioria das APIs públicas e internas; simples de cachear (HTTP cache), fácil de documentar (OpenAPI), fácil de debugar.
- **GraphQL** — quando o cliente precisa compor dados de múltiplas fontes/entidades de forma flexível e evitar over-fetching/under-fetching (apps mobile com variação de tela, produtos com muitos clientes diferentes consumindo a mesma API). Custo: complexidade de servidor (resolvers, N+1 de GraphQL — usar DataLoader), cache HTTP tradicional não funciona direto.
- **WebSockets** — comunicação bidirecional em tempo real (chat, colaboração live, notificação instantânea). Exige gerenciar estado de conexão, reconexão, e escalar com um backplane (Redis pub/sub) se houver múltiplas instâncias do servidor.
- **gRPC** — comunicação serviço-a-serviço interna de alta performance com contrato fortemente tipado (Protobuf); não é a escolha natural para consumo direto de navegador.

## Autenticação e autorização (nível de aplicação — ver `cybersecurity-appsec` e `supabase-rls` para profundidade de segurança)

Autenticação (quem é o usuário) via sessão com cookie `httpOnly`+`secure`+`SameSite`, ou JWT com expiração curta + refresh token rotativo — nunca armazene JWT de longa duração em `localStorage` acessível por JS (risco de XSS roubar o token). Autorização (o que o usuário pode fazer) nunca deve depender só do frontend esconder um botão — toda rota/ação sensível valida permissão no backend, sempre. Middleware de auth deve rodar antes de qualquer lógica de negócio na cadeia de request.

## Validação

Valide entrada no backend sempre, mesmo que o frontend já valide (frontend é UX, backend é segurança/integridade). Use uma lib de schema (Zod, Yup, Pydantic, class-validator, Joi) na borda da API — rejeite e retorne erro claro antes de a lógica de negócio sequer começar. Nunca confie em tipo do TypeScript como validação em runtime — tipo desaparece na compilação; dado de rede sempre precisa de validação real.

## Middleware

Use middleware para preocupações transversais (auth, logging, rate limiting, CORS, tratamento de erro centralizado) — não replique essa lógica em cada handler. Ordem de middleware importa: auth antes de autorização, antes da lógica de negócio; tratamento de erro geralmente é o último da cadeia (captura o que escapou).

## Integração frontend-backend

Defina o contrato de API antes de implementar os dois lados em paralelo (OpenAPI/schema compartilhado) — evita retrabalho por desalinhamento. Gere tipos a partir do contrato quando possível (ex.: tipos TS a partir de OpenAPI/GraphQL schema) em vez de duplicar manualmente — duplicação manual gera dessincronia silenciosa. Trate todo estado de rede explicitamente na UI: loading, sucesso, erro e vazio — uma tela sem esses quatro estados tratados é uma tela incompleta.

## Antipadrões a vigiar

Lógica de negócio dentro de componente React/Vue (deveria estar em serviço/hook isolado, testável sem renderizar UI); fetch direto dentro de componente sem camada de cliente de API centralizada; CORS liberado com `*` em produção com credenciais; validação só no frontend; chave de API/segredo exposto em código que roda no navegador; estado de servidor replicado manualmente em estado global; paginação ausente em lista que pode crescer sem limite; WebSocket sem lógica de reconexão.
