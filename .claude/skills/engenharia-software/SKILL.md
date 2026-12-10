---
name: engenharia-software
description: Engenharia de software multilinguagem — paradigmas, estruturas de dados e algoritmos, Clean Code, SOLID, design patterns, concorrência, tratamento de erros, performance e debugging em qualquer linguagem (JavaScript/TypeScript, Python, Java, C/C++/C#, Go, Rust, PHP, Ruby, Swift, Kotlin, Dart, R, Julia, Scala, Elixir/Erlang, Haskell, Lua, Perl, Bash/PowerShell, SQL, Solidity, Assembly/WASM). Use sempre que a tarefa envolver escrever, ler, refatorar ou revisar código-fonte em qualquer linguagem, escolher entre linguagens/paradigmas, ou aplicar boas práticas de código.
---

# Engenharia de Software Multilinguagem

## Objetivo

Garantir que qualquer código escrito, revisado ou refatorado seja correto, legível, idiomático na linguagem usada, seguro e proporcional ao problema — independentemente de qual das dezenas de linguagens e paradigmas esteja em jogo. Esta Skill ensina **como pensar e decidir**, não uma lista de sintaxes. Para notas rápidas de decisão por linguagem específica, ver [references/matriz-linguagens.md](references/matriz-linguagens.md).

## Como escolher linguagem e paradigma (antes de escrever uma linha)

Nunca escolha uma linguagem por preferência pessoal ou hype. Avalie, em ordem:

1. **O que já existe no projeto.** Se o projeto é Python/Django, não proponha reescrever um módulo em Go "porque é mais rápido" sem uma razão de negócio concreta (gargalo medido, não hipotético).
2. **Natureza do problema.** CPU-bound e paralelo pesado → linguagens compiladas com controle de memória (Go, Rust, C++, Java/C# com JIT maduro). I/O-bound e alta concorrência de rede → Node.js, Go, Elixir. Scripts e automação → Python, Bash, Node. Dados e ML → Python, R, Julia. Sistemas embarcados/baixo nível → C, Rust, Assembly. Contratos inteligentes → Solidity. Front-end de navegador → JavaScript/TypeScript (não há alternativa real), com WebAssembly para hot paths numéricos pesados.
3. **Maturidade do ecossistema para o domínio** (bibliotecas, drivers, comunidade, disponibilidade de contratação).
4. **Capacidade da equipe e custo de manutenção futura** — a linguagem "ideal" que ninguém no time sabe manter é uma dívida técnica no dia 1.
5. **Tipagem.** Prefira tipagem estática (TypeScript, Rust, Go, Kotlin, Swift, C#, Java) sempre que o projeto crescer além de um script descartável — ela elimina uma classe inteira de bugs em tempo de compilação/CI, não em produção.

Paradigma: orientação a objetos quando o domínio tem entidades com identidade e comportamento próprios e estado mutável coeso (ex.: sistemas de negócio clássicos); programação funcional quando o problema é transformação de dados, pipelines, concorrência sem estado compartilhado, ou quando previsibilidade/imutabilidade reduzem bugs (ex.: processamento de eventos, cálculos financeiros); procedural/script para automações simples. Linguagens modernas misturam paradigmas (TS, Python, Kotlin, Scala, Rust) — use o paradigma certo para cada parte do código, não um dogma único.

## Estruturas de dados e algoritmos

Não escolha a estrutura de dados "que sempre usa" — escolha pela operação dominante:

- **Busca frequente por chave:** hash map / dict (O(1) amortizado) em vez de array/lista (O(n)).
- **Ordem de inserção importa + busca por chave:** mapa ordenado (`LinkedHashMap`, `dict` do Python 3.7+, `Map` do JS já preserva ordem).
- **Intervalos, prioridade, top-k:** heap/priority queue, não ordenar tudo repetidamente.
- **Relações hierárquicas/grafos:** árvore ou grafo com a representação certa (lista de adjacência para grafos esparsos, matriz para densos).
- **Deduplicação/pertinência:** set, não array com `.includes()` em loop (isso é O(n²) escondido — o antipadrão mais comum em código júnior).
- **Fila de processamento FIFO/LIFO:** deque/queue/stack nativos da linguagem, não array simulando um.

Complexidade: toda função que processa uma coleção deve ter sua complexidade (Big-O) compreendida antes de assumir que "vai escalar". Um `O(n²)` que roda bem com 50 registros em dev quebra em produção com 50.000. Ao revisar código, procure ativamente por: loops aninhados sobre a mesma coleção, busca linear dentro de loop, concatenação de string em loop (use builder/join), chamadas de rede ou banco dentro de loop (N+1), e re-cálculo do que já foi calculado.

## Clean Code (critérios concretos, não slogans)

- **Nomes revelam intenção**: `diasAteExpirar` em vez de `d`; função que calcula deve ter verbo (`calcularTotal`), não substantivo (`total`).
- **Funções fazem uma coisa.** Se a descrição da função precisa de "e" ("busca o usuário E envia o e-mail"), ela faz duas coisas — separe.
- **Tamanho é efeito, não meta.** Não corte uma função só para caber em N linhas; corte quando ela mistura níveis de abstração diferentes no mesmo bloco.
- **Comentários explicam o "porquê" não-óbvio** (uma decisão, uma limitação de API, um workaround específico), nunca o "o quê" (isso o código já diz, se bem nomeado).
- **Sem efeitos colaterais escondidos.** Uma função chamada `validar()` que também grava no banco é uma armadilha para quem a lê depois.
- **Falhe rápido e explicitamente.** Erros engolidos silenciosamente (`catch {}` vazio, retorno `null` sem documentar) são a causa mais comum de bugs "impossíveis de reproduzir".

## SOLID (quando aplica e quando é over-engineering)

- **S — Responsabilidade única.** Uma classe/módulo tem um motivo para mudar. Em serviços pequenos ou scripts, aplicar isso à risca pode ser exagero — use julgamento proporcional ao tamanho real do sistema.
- **O — Aberto/fechado.** Extensível sem modificar código existente testado (via interface/composição), mas não crie uma abstração para um único caso de uso "pensando no futuro" — isso é a violação inversa (especulação).
- **L — Substituição de Liskov.** Uma subclasse nunca deve violar o contrato da classe-base (lançar exceção onde a base não lança, exigir pré-condição mais forte). Se você sente a tentação de fazer `if (obj instanceof SubclasseX)`, a hierarquia está errada.
- **I — Segregação de interface.** Interfaces pequenas e específicas em vez de uma interface gigante que força implementações vazias.
- **D — Inversão de dependência.** Módulos de alto nível dependem de abstrações, não de implementações concretas — crucial para testabilidade (permite mock/stub), não um fim em si mesmo.

**Antipadrão de aplicar SOLID demais:** criar uma interface para toda classe que só tem uma implementação "para seguir o princípio" é complexidade acidental. SOLID serve para reduzir o custo de mudança real, não para gerar hierarquia de arquivos.

## Design Patterns — critério de uso

Use um padrão quando ele **nomeia e resolve** um problema que você já tem, não para parecer mais "profissional". Os mais úteis no dia a dia:

- **Strategy** — comportamento intercambiável em runtime (ex.: diferentes formas de cálculo de frete). Evita `if/else`/`switch` gigante que cresce a cada novo caso.
- **Factory/Builder** — construção de objetos complexos com várias configurações opcionais; builder é melhor que construtor com 8 parâmetros posicionais.
- **Adapter** — integrar uma API externa sem acoplar o resto do sistema ao formato dela.
- **Decorator** — adicionar comportamento (log, cache, retry) sem alterar a função original.
- **Observer/Pub-Sub** — desacoplar produtor de evento de quem reage a ele.
- **Repository** — isolar acesso a dados da lógica de negócio, essencial para testar sem banco real.

**Red flag:** se você precisa explicar o padrão antes de explicar o problema que ele resolve, provavelmente foi aplicado por reflexo, não por necessidade.

## Tratamento de erros

Erros são parte do contrato de uma função, não um detalhe de implementação. Regras:

- Trate erros nos **limites do sistema** (entrada do usuário, chamada de API externa, I/O, parsing) — não espalhe `try/catch` defensivo em código interno que já tem invariantes garantidas.
- Erros esperados (validação, regra de negócio) são diferentes de erros excepcionais (falha de rede, bug). Não use exceção para fluxo de controle normal.
- Em linguagens com `Result`/`Either` (Rust, Scala, Kotlin, F#) ou convenção de erro como primeiro retorno (Go), prefira isso a exceções para erros esperados — torna o caminho de erro visível na assinatura da função.
- Nunca engula um erro sem logar ou repropagar. `catch (e) {}` é proibido sem justificativa explícita em comentário.
- Mensagens de erro para quem opera o sistema devem ter contexto suficiente para diagnosticar sem precisar reproduzir (o que falhou, com qual input, em qual etapa).

## Concorrência e paralelismo

Identifique primeiro se o problema é **I/O-bound** (espera de rede/disco — resolvido com async/await, event loop, não-bloqueante) ou **CPU-bound** (cálculo pesado — resolvido com paralelismo real: threads, processos, goroutines, workers). Usar o modelo errado é a causa mais comum de "otimização" que piora a performance (ex.: criar threads para I/O-bound em vez de usar async, gerando overhead de context switch sem ganho).

- **JS/Node, Python (asyncio):** single-threaded + event loop — ótimo para I/O-bound, péssimo para CPU-bound (bloqueia o loop; usar worker threads/processos para cálculo pesado).
- **Go:** goroutines + channels — leves, para I/O e paralelismo moderado, com `sync` para exclusão mútua quando necessário.
- **Rust:** paralelismo seguro em tempo de compilação (ownership evita data races) — para CPU-bound crítico com segurança de memória.
- **Java/C#/Kotlin:** threads reais + pools, ou corrotinas (Kotlin) para I/O.
- **Elixir/Erlang:** modelo de atores (processos isolados, sem memória compartilhada) — excelente para sistemas concorrentes tolerantes a falha.

Sempre identifique e proteja seções críticas (race conditions), use idempotência em operações que podem ser repetidas (retry, reprocessamento), e nunca assuma ordem de execução entre tarefas concorrentes sem sincronização explícita.

## Performance e profiling

Nunca otimize por intuição. Meça primeiro (profiler da linguagem, tempo real de execução, uso de memória), identifique o gargalo real (geralmente I/O, não CPU), e só então otimize o ponto medido. As otimizações de maior retorno, em ordem de frequência real: eliminar N+1 de banco/API, adicionar índice certo, cachear o que é caro e estável, eliminar loop O(n²) escondido, usar paginação/streaming em vez de carregar tudo em memória, lazy-load do que não é necessário de imediato.

## Debugging e refatoração

Ver a Skill `debugging-incident-response` para metodologia completa de investigação de causa raiz. Ao refatorar: nunca refatore e adicione funcionalidade no mesmo commit/PR; garanta que existe teste cobrindo o comportamento atual antes de mudar a estrutura interna; refatore em passos pequenos e verificáveis, não em uma reescrita monolítica "big bang".

## Gerenciamento de dependências

Toda dependência nova é uma decisão arquitetural, não um `npm install` impulsivo: avalie manutenção ativa, tamanho do pacote (bundle/binário), superfície de vulnerabilidade (ver `cybersecurity-appsec` para supply chain), licença compatível com o projeto, e se o ganho justifica o acoplamento. Trave versões (lockfile) em todo projeto. Prefira a biblioteca padrão da linguagem quando ela já resolve o problema sem dependência externa.

## Antipadrões a vigiar ativamente

Código morto não removido; configuração hardcoded que deveria ser variável de ambiente; lógica de negócio dentro de componente de UI ou de controller HTTP (deveria estar em uma camada de serviço/domínio); funções com mais de 4-5 parâmetros (sinal de que deveriam ser um objeto); mutação de estado compartilhado sem controle; cópia-e-cola de bloco de lógica em 3+ lugares sem extrair (regra dos três); abstração genérica construída para "o futuro" sem um segundo caso de uso real hoje.

## Critérios de validação antes de considerar o código pronto

O código compila/roda sem erro; lint e type-check (quando a stack tiver) passam; existe teste cobrindo o caminho principal e pelo menos um caso de erro; não há segredo, credencial ou dado sensível hardcoded; não há regressão nas funcionalidades existentes (executada, não assumida); o código segue o estilo e as convenções já estabelecidas no repositório; nomes e estrutura permitem que outro engenheiro entenda sem precisar perguntar ao autor.
