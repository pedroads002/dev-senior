# Matriz rápida de decisão por linguagem

Notas objetivas de quando cada linguagem é a escolha certa, seus riscos típicos e o que verificar antes de confiar em código escrito nela. Não é tutorial de sintaxe — é critério de decisão e revisão.

**JavaScript** — Onipresente em navegador; use `===`, evite coerção implícita, cuidado com `this` em callbacks não-arrow, Promises não tratadas (`unhandledRejection`). Sem tipagem — risco de erro em runtime que TypeScript pegaria em build.

**TypeScript** — Prefira a qualquer novo projeto JS de porte não-trivial. Evite `any` (equivale a desligar o tipo); prefira `unknown` + narrowing. `strict: true` no `tsconfig` deveria ser padrão, não opcional. Tipos não substituem validação em runtime de dados externos (use Zod/io-ts na borda).

**Python** — Ótimo para scripts, dados, ML, backend (Django/FastAPI). GIL limita paralelismo real de CPU em threads — use `multiprocessing` ou linguagem compilada para CPU-bound pesado. Tipagem gradual via type hints + mypy/pyright recomendada em qualquer coisa além de script descartável. Cuidado com mutáveis como valor default de argumento (`def f(x=[])` é um bug clássico).

**Java** — Backend enterprise, Android (legado). JVM madura, GC tunável. Boilerplate reduzido com Records (Java 16+) e `var`. Null safety é responsabilidade do dev — `Optional` ajuda, não resolve sozinho.

**C** — Sistemas, embarcados, performance crítica, kernels. Sem gerenciamento automático de memória — toda alocação (`malloc`) precisa de `free` correspondente; use ferramentas (Valgrind, ASan) para detectar leak/use-after-free. Buffer overflow é a vulnerabilidade clássica — nunca confie em tamanho de input sem validar.

**C++** — Como C + abstrações de alto nível com custo zero. RAII para gerenciar recursos (evita leak manual); smart pointers (`unique_ptr`/`shared_ptr`) em vez de `new`/`delete` cru em código moderno. Complexidade de build (templates, headers) é real.

**C#** — Backend .NET, jogos (Unity). GC gerenciado, LINQ expressivo. `async`/`await` maduro para I/O-bound.

**Go** — Backend/infra/CLI, microservices, alta concorrência simples de entender. Tratamento de erro explícito (`if err != nil`) — não ignore o erro retornado. Goroutines são baratas mas não gratuitas; `channel` não fechado ou leak de goroutine é o bug de concorrência mais comum.

**Rust** — Sistemas/infra onde segurança de memória sem GC é crítica (parsers, runtimes, WASM). Borrow checker elimina data races e use-after-free em tempo de compilação — curva de aprendizado real, mas corretude muito mais alta uma vez que compila.

**PHP** — Backend web tradicional (Laravel, WordPress). Tipagem gradual moderna (PHP 8+) reduz bugs antigos da linguagem. Verifique versão — PHP 7 vs 8 tem diferenças relevantes de performance e tipos.

**Ruby** — Backend web (Rails) com foco em produtividade/convenção. Performance de runtime inferior a Go/Java — raramente o gargalo real em app típico, mas relevante em escala alta.

**Swift** — iOS/macOS nativo. Optionals obrigam tratar ausência de valor explicitamente — não force-unwrap (`!`) sem certeza absoluta.

**Kotlin** — Android nativo moderno, também backend (Ktor/Spring). Null safety no tipo (`String?` vs `String`) e corrotinas para concorrência leve.

**Dart** — Flutter (mobile/web/desktop multiplataforma a partir de uma base). Null safety sound desde Dart 2.12+.

**Objective-C** — Legado iOS/macOS pré-Swift; só use/mantenha se o projeto já é nessa linguagem — não inicie projeto novo nela.

**R** — Estatística e análise de dados exploratória, visualização. Não é a escolha para backend de produção.

**Julia** — Computação numérica/científica de alta performance com sintaxe de alto nível — nicho específico (simulação, otimização numérica pesada), não backend geral.

**Scala** — JVM com forte tipagem funcional, usado em processamento de dados em escala (Spark). Curva de aprendizado alta pelo poder expressivo do sistema de tipos.

**Elixir / Erlang** — Sistemas concorrentes, distribuídos, tolerantes a falha (telecom, mensageria, chats em tempo real) via BEAM e modelo de atores. "Let it crash" + supervisores é o padrão de resiliência, não um bug.

**Haskell** — Programação puramente funcional, forte em corretude formal; nicho acadêmico/financeiro de alta garantia. Curva de aprendizado alta.

**Lua** — Linguagem de script embarcada (jogos, Nginx/OpenResty, Redis scripting). Leve e rápida de embutir em runtime hospedeiro.

**Perl** — Legado em processamento de texto/sysadmin; raramente escolha para projeto novo hoje — manter apenas se já existir.

**Bash** — Automação de shell/CI. Trate erro com `set -euo pipefail`; sempre quote variáveis (`"$var"`) para evitar word-splitting e injeção via nomes de arquivo/input.

**PowerShell** — Automação Windows/Azure. Orientado a objetos (não texto puro como Bash) — cmdlets retornam objetos .NET.

**SQL** — Ver Skill `banco-dados` para profundidade completa. Nunca concatene input de usuário em query (SQL injection); use parâmetros/prepared statements sempre.

**HTML/CSS** — Estrutura semântica (não `div` para tudo — use `button`, `nav`, `main`, `article`) e acessibilidade (ver `ux-ui-product-design`). CSS moderno: Grid/Flexbox para layout, variáveis CSS para tema, evitar `!important` como regra geral.

**Solidity** — Contratos inteligentes (EVM). Imutável após deploy — todo bug é permanente até migração; auditoria de segurança (reentrancy, overflow, controle de acesso) é obrigatória antes de qualquer deploy com valor real em jogo.

**Assembly** — Último recurso para otimização extrema ou engenharia reversa; praticamente nunca a escolha para código de aplicação novo.

**WebAssembly (WASM)** — Hot path numérico/pesado dentro do navegador (ou runtime server-side como Wasmtime), compilado a partir de Rust/C/C++/Go. Não substitui JS para lógica de UI comum — é para a fatia de código que precisa de performance próxima de nativo.
