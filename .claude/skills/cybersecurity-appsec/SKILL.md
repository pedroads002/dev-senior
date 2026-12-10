---
name: cybersecurity-appsec
description: Cybersegurança e AppSec — OWASP Top 10 e OWASP API Security Top 10, secure coding, threat modeling, security by design, least privilege, zero trust, autenticação/autorização, session management, segurança de JWT/OAuth, XSS, CSRF, SSRF, SQL/NoSQL injection, IDOR/BOLA, broken access control, RCE, upload de arquivo, secrets management, criptografia/TLS, segurança de dependências/supply chain, security headers, rate limiting, audit logs e resposta a incidente. Use SEMPRE que a tarefa tocar autenticação, autorização, dado sensível, API exposta, upload de arquivo, ou quando o usuário pedir uma auditoria/revisão de segurança.
---

# Cybersegurança e AppSec

## Objetivo

Garantir que todo sistema seja projetado e revisado com modelagem de ameaça real, não apenas "parece seguro". Segurança é parte do design, não uma camada adicionada no final. Testes ofensivos (pentest) só são executados com autorização explícita e documentada do dono do sistema-alvo — nunca contra sistema de terceiro sem essa autorização.

## OWASP Top 10 (web) — o que verificar em cada categoria

**Broken Access Control** — a vulnerabilidade mais comum na prática. Verifique se toda rota/ação valida permissão no servidor (nunca confie em esconder botão no frontend), e se a validação checa o recurso específico (não só "está autenticado", mas "este usuário pode agir sobre este recurso específico" — ver IDOR abaixo). **Cryptographic Failures** — dado sensível em trânsito sem TLS, dado sensível em repouso sem criptografia quando exigido, uso de algoritmo fraco/obsoleto (MD5/SHA1 para senha, por exemplo) em vez de hash de senha adequado (bcrypt/Argon2/scrypt). **Injection** — qualquer input de usuário que chega a um interpretador (SQL, comando de shell, query NoSQL, template) sem parametrização/sanitização. **Insecure Design** — falha estrutural que nenhuma correção de código resolve (ex.: fluxo de recuperação de senha sem rate limit, permitindo força bruta). **Security Misconfiguration** — configuração padrão não alterada, serviço de debug exposto em produção, CORS liberado para `*` com credenciais, headers de segurança ausentes. **Vulnerable and Outdated Components** — dependência com CVE conhecida não atualizada (ver supply chain abaixo). **Identification and Authentication Failures** — senha fraca permitida, sessão sem expiração, falta de MFA onde o risco justifica, enumeração de usuário via mensagem de erro diferente para "usuário não existe" vs "senha errada". **Software and Data Integrity Failures** — atualização/dependência instalada sem verificação de integridade (assinatura/checksum), deserialização de dado não confiável sem validação. **Security Logging and Monitoring Failures** — ação sensível (login, mudança de permissão, exclusão) sem log de auditoria, impossibilitando detectar/investigar incidente depois. **SSRF (Server-Side Request Forgery)** — servidor fazendo requisição para uma URL fornecida por usuário sem restringir destino, permitindo acessar recursos internos (metadata de cloud, rede interna) através do próprio servidor.

## OWASP API Security Top 10 — pontos específicos de API

**BOLA/IDOR (Broken Object Level Authorization)** — o padrão mais comum: um endpoint `/pedidos/123` retorna o pedido 123 para qualquer usuário autenticado, sem verificar se o pedido pertence a quem está pedindo. Toda rota que recebe um ID de recurso no path/query **tem que** validar posse/permissão sobre aquele ID específico, nunca só "o token é válido". **Broken Authentication**, **Broken Object Property Level Authorization** (endpoint retorna/aceita campos que o usuário não deveria ver/alterar — ex.: um `PATCH /usuario` que aceita e aplica um campo `role` enviado pelo próprio cliente), **Unrestricted Resource Consumption** (sem rate limit/paginação, um cliente pode esgotar recursos do servidor com uma única requisição mal-intencionada ou mal-feita), **Server Side Request Forgery**, **Security Misconfiguration**, **Improper Inventory Management** (endpoint antigo/de debug esquecido e exposto, sem o mesmo rigor de segurança do resto da API), **Unsafe Consumption of APIs** (confiar sem validar na resposta de uma API de terceiro).

## Autenticação e sessão

Senha: hash com algoritmo adequado para senha (bcrypt, Argon2, scrypt — nunca hash genérico rápido como SHA256 puro, que é vulnerável a força bruta por GPU) e salt único por senha (os algoritmos citados já cuidam disso). MFA para ações/contas de maior risco. Sessão: cookie de sessão `httpOnly` (inacessível a JS, mitiga roubo via XSS), `Secure` (só HTTPS) e `SameSite=Lax/Strict` (mitiga CSRF); expiração razoável e invalidação real no logout (não só no cliente). JWT: trate como um token de acesso de curta duração, nunca como sessão de longa duração armazenada em local acessível por JS; valide assinatura, emissor e expiração em toda verificação — nunca decodifique sem verificar assinatura e trate o payload como confiável sem essa verificação.

## Autorização

Modele por **least privilege**: todo usuário/serviço/chave de API tem exatamente a permissão necessária para sua função, nada além. Separe autenticação (quem você é) de autorização (o que você pode fazer) explicitamente nas camadas do sistema. Revalide autorização em toda operação sensível mesmo que o usuário já tenha passado por uma checagem anterior na mesma sessão — permissão pode mudar no meio de uma sessão longa (usuário removido de um time, por exemplo).

## XSS, CSRF, SSRF, Injection

**XSS** — nunca injete dado de usuário em HTML sem escapar (frameworks modernos escapam por padrão; cuidado especial com `dangerouslySetInnerHTML`/`v-html`/equivalentes, que desligam essa proteção). **CSRF** — ação de estado mutável (POST/PUT/DELETE) protegida por token CSRF ou `SameSite` cookie adequado quando a autenticação é baseada em cookie. **SSRF** — valide/restrinja destino de qualquer requisição que o servidor faz a partir de uma URL fornecida externamente (allowlist de domínio quando possível, bloqueio de IP privado/metadata interno). **SQL/NoSQL Injection** — sempre prepared statement/query parametrizada ou ORM que parametiza por padrão; nunca concatenação de string de input em query, em nenhuma linguagem, sem excepção.

## Upload de arquivo

Valide tipo real do arquivo (não confie só na extensão ou no `Content-Type` declarado pelo cliente — ambos são facilmente falsificados; verifique o conteúdo/magic bytes), limite tamanho, armazene fora da pasta servida diretamente como executável/script quando possível, gere nome de arquivo novo (nunca use o nome original diretamente em path — risco de path traversal), e sirva com `Content-Disposition` apropriado para prevenir execução no navegador de um arquivo malicioso disfarçado.

## Secrets management

Segredo (API key, senha de banco, chave privada) nunca em código versionado, nunca em log, nunca em variável de ambiente exposta ao cliente (qualquer `NEXT_PUBLIC_`/`VITE_`/equivalente é público, mesmo "variável de ambiente"). Use um cofre de segredos (Vault, variáveis de ambiente do provedor de deploy não expostas ao build do cliente, secret manager de cloud) e rotacione periodicamente e sempre após qualquer suspeita de exposição. Se um segredo foi commitado por engano, a correção é **revogar/rotacionar o segredo**, não só remover do histórico do git — o segredo exposto já deve ser considerado comprometido permanentemente.

## Dependências e supply chain

Audite dependências por CVE conhecida (`npm audit`, `pip-audit`, Dependabot/Snyk ou equivalente) regularmente, não só na criação do projeto. Avalie a fonte de uma dependência nova (manutenção ativa, não um pacote abandonado ou com poucos mantenedores para algo crítico) antes de adicionar. Trave versões com lockfile e revise atualizações de dependência como uma mudança de código normal, não um `update` automático sem revisão em produção.

## Headers de segurança, rate limiting e logs de auditoria

Headers mínimos em qualquer app web: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`, `X-Frame-Options`/`frame-ancestors` (proteção contra clickjacking). Rate limiting em todo endpoint de autenticação (login, recuperação de senha) e em qualquer endpoint custoso/público, para mitigar força bruta e abuso. Log de auditoria (quem fez o quê, quando) para toda ação sensível — login, mudança de permissão, exclusão de dado, acesso a dado sensível — com retenção suficiente para investigar incidente depois do fato.

## Threat modeling — como aplicar na prática

Antes de uma mudança crítica (nova funcionalidade de pagamento, novo endpoint público, nova integração com terceiro), pergunte explicitamente: quem são os atores que podem tentar abusar disso (usuário malicioso autenticado, atacante externo não autenticado, usuário comprometido)? Qual é o dado/ação de maior valor exposto? Qual é a pior consequência realista de um abuso bem-sucedido? Qual controle existe hoje para cada cenário, e qual lacuna permanece? Documente isso para qualquer feature de risco alto — não precisa de um processo formal pesado para toda mudança pequena, mas toda mudança que toca dado sensível ou dinheiro merece essa análise explícita antes do deploy.

## Resposta a incidente

Ao identificar um incidente de segurança real (dado exposto, credencial comprometida, exploração ativa): priorize conter (revogar credencial, desativar o vetor, isolar o sistema afetado) antes de investigar a fundo a causa completa; preserve evidência (logs) para análise posterior; comunique ao dono do sistema imediatamente — você nunca decide unilateralmente notificar terceiros/usuários finais, isso é decisão do dono do produto/negócio, mas a conteção técnica imediata não espera aprovação quando o risco é ativo e claro.

## Antipadrões a vigiar

Autorização validada só no frontend; mensagem de erro que revela se um e-mail/usuário existe no sistema; CORS com `*` e credenciais habilitadas; segredo em `.env` commitado ou em variável pública do frontend; upload de arquivo confiando na extensão declarada; `eval`/execução dinâmica de string vinda de input externo; dependência com CVE crítica conhecida ignorada; desabilitar uma proteção de segurança "temporariamente" para destravar um erro sem plano explícito de reativação.
