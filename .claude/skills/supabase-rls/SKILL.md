---
name: supabase-rls
description: Supabase e PostgreSQL com Row Level Security — Auth, Database, Storage, Realtime, Edge Functions, RPC, PostgREST, migrations, policies de SELECT/INSERT/UPDATE/DELETE, auth.uid()/auth.jwt(), roles, grants, multi-tenancy e isolamento de dados entre usuários/organizações. Use SEMPRE que o projeto usar Supabase, sempre que houver suspeita de usuário acessando dado de outro usuário/organização, ao criar ou revisar qualquer policy de RLS, ou ao decidir onde validar autorização (banco vs. aplicação).
---

# Supabase, PostgreSQL e Row Level Security

## Regra mestra, acima de qualquer outra nesta Skill

**Nunca presuma que o frontend protege dado.** Qualquer chave `anon`/pública pode ser lida no DevTools do navegador por qualquer usuário. Toda autorização que protege dado sensível **tem que** estar garantida no banco (RLS) ou em uma camada de backend confiável (Edge Function/API com `service_role`, nunca exposta ao cliente) — nunca apenas em um `if` de componente React escondendo um botão. Um botão escondido não impede uma chamada direta à API REST do Supabase com o mesmo token do usuário.

## Checklist obrigatório antes de considerar qualquer tabela seguro

1. RLS está **habilitado** na tabela (`ALTER TABLE x ENABLE ROW LEVEL SECURITY`) — tabela nova no Supabase não tem RLS habilitado por padrão em todos os fluxos de criação; verifique explicitamente, nunca assuma.
2. Existe policy para **cada operação** que a tabela permite (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) — ausência de policy para uma operação com RLS habilitado bloqueia totalmente aquela operação (fail-closed, correto), mas se alguém "resolveu" isso desabilitando RLS, é uma falha grave que deve ser revertida, não aceita.
3. Toda policy foi **testada logada como usuário sem permissão**, não só como o usuário que deveria ter acesso — "a policy existe" não é prova de que ela funciona; prove tentando acessar como quem não deveria conseguir.
4. Nenhuma policy usa `USING (true)` ou equivalente permissivo "para destravar rápido" sem ser a intenção real (dado público de fato).
5. A `service_role key` nunca aparece em código que roda no navegador/app cliente — só em ambiente de servidor confiável (Edge Function, backend próprio). Ela ignora RLS completamente.

## Como as policies funcionam

RLS filtra linhas por operação, usando duas cláusulas: **`USING`** — condição para a linha ser **visível/afetável** (aplica a `SELECT`, e à parte de leitura de `UPDATE`/`DELETE`); **`WITH CHECK`** — condição para a linha **poder ser escrita** com aqueles valores (aplica a `INSERT`, e à parte de escrita de `UPDATE`). Uma policy de `UPDATE` sem `WITH CHECK` permite que a linha seja alterada para um estado que a policy de `USING` não deixaria ver depois — sempre defina os dois quando a operação for `UPDATE`.

```sql
-- SELECT: só vê registros da própria organização
create policy "select_own_org" on public.documentos
for select using (organizacao_id = (select auth.jwt() ->> 'organizacao_id')::uuid);

-- INSERT: só pode criar registro para a própria organização
create policy "insert_own_org" on public.documentos
for insert with check (organizacao_id = (select auth.jwt() ->> 'organizacao_id')::uuid);

-- UPDATE: só altera o que já pode ver, e não pode "mudar de organização"
create policy "update_own_org" on public.documentos
for update
using (organizacao_id = (select auth.jwt() ->> 'organizacao_id')::uuid)
with check (organizacao_id = (select auth.jwt() ->> 'organizacao_id')::uuid);
```

`auth.uid()` retorna o UUID do usuário autenticado (do JWT); `auth.jwt()` dá acesso a qualquer claim customizado do token (útil para `organizacao_id`, `role`, `plano` quando colocados no JWT via custom claims/hook). Prefira **envolver a chamada de `auth.uid()`/`auth.jwt()` em `(select ...)`** dentro da policy — isso permite que o planejador do Postgres trate o valor como estável por execução (initplan) em vez de reavaliar por linha, o que é crítico de performance em tabelas grandes.

## Multi-tenancy e isolamento entre organizações

O erro mais comum que leva a "usuário vê dado de outra empresa": policy baseada só em `auth.uid()` (dono individual do registro) em um sistema que na verdade é multi-tenant por organização/equipe — isso vaza dado entre membros da mesma organização para fora dela incorretamente ou, pior, não impede um usuário autenticado de forjar um `organizacao_id` em uma tabela de associação mal protegida. Projete a cadeia de confiança completa: de onde vem o `organizacao_id` usado na policy? Se vier de uma tabela `membros(usuario_id, organizacao_id)` controlada por policy própria, a policy da tabela de dados deve fazer `EXISTS (select 1 from membros where membros.organizacao_id = documentos.organizacao_id and membros.usuario_id = auth.uid())` — nunca confiar em um campo `organizacao_id` enviado pelo próprio cliente na requisição de escrita sem validar que o usuário de fato pertence a ela.

```sql
create policy "select_by_membership" on public.documentos
for select using (
  exists (
    select 1 from public.membros m
    where m.organizacao_id = documentos.organizacao_id
      and m.usuario_id = (select auth.uid())
  )
);
```

## Controle de acesso baseado em papéis (roles) dentro da aplicação

Role de aplicação (admin, editor, leitor dentro de uma organização) não é o mesmo que role do Postgres (`anon`, `authenticated`, `service_role`). Modele role de aplicação como dado (coluna `role` na tabela de membros) e refira-se a ela dentro da policy via subquery, nunca confiando em um claim de role que o próprio usuário possa influenciar sem controle (ex.: nunca deixe o usuário autenticado dar `UPDATE` na própria linha de `membros` para virar `admin`). Previna escalonamento de privilégio protegendo a própria tabela de papéis com sua policy restritiva (só admin da organização pode alterar o papel de outro membro, e nenhum usuário altera o próprio papel).

## Auth (Supabase Auth)

JWT emitido pelo Supabase Auth expira — trate expiração e refresh no cliente usando o SDK oficial, nunca decodificando/validando o JWT manualmente de forma incompleta. Para dado extra necessário em toda policy (tenant, plano), prefira **custom claims** via Auth Hook (adicionados ao JWT no login) em vez de uma subquery cara repetida em toda policy — isso move o custo de lookup para o momento de login, não para cada leitura.

## Edge Functions, RPC e service role

Edge Functions rodam com a chave que você passar — se usarem `service_role`, elas **ignoram RLS inteiramente**, então toda a responsabilidade de autorização passa a ser do código da função: valide o JWT recebido, confirme que o usuário tem permissão para a operação, antes de usar o client com `service_role` para executar a ação. Nunca exponha um endpoint de Edge Function que aceita `service_role` implicitamente sem verificar identidade/permissão do chamador primeiro — isso recria, do zero, a falha que RLS existe para prevenir. Funções `RPC` (`SECURITY DEFINER` vs. `SECURITY INVOKER`) merecem atenção extra: uma function `SECURITY DEFINER` roda com o privilégio de quem a criou, não de quem a chama — só use quando necessário (ex.: lógica que precisa ignorar RLS de forma controlada e auditada) e sempre valide dentro da própria function quem está chamando e com qual direito.

## Storage

Buckets do Supabase Storage também têm policies próprias (via RLS na tabela `storage.objects`), seguindo a mesma lógica: nunca marque um bucket sensível como público "para simplificar", e replique a mesma checagem de posse/organização usada nas tabelas de dados para os objetos de storage associados a elas.

## Realtime

Realtime respeita RLS nas subscriptions de Postgres Changes — mas confirme a versão/configuração em uso, porque históricamente isso já teve particularidades por produto/canal; nunca assuma que "é realtime, então é automaticamente filtrado" sem testar com um usuário sem permissão tentando se inscrever no mesmo canal.

## Migrations

Toda policy nova ou alterada é parte de uma migration versionada, revisável e testável — nunca uma alteração manual direto no painel de produção sem registro. Antes de criar uma policy nova numa tabela, **liste as policies já existentes** (podem já existir políticas conflitantes, redundantes ou permissivas demais que a nova política não substitui, apenas se soma a elas — Postgres RLS combina múltiplas policies permissivas com `OR`, o que significa que uma policy antiga permissiva demais continua valendo mesmo depois de você adicionar uma mais restrita).

## Regras críticas (resumo operacional)

1. Nunca presumir que a aplicação frontend protege dados — a prova de segurança vive no banco/backend, não na UI.
2. Toda autorização sensível é validada no backend ou no banco, nunca só no cliente.
3. `service_role key` nunca aparece em código frontend/cliente.
4. Nunca desabilitar RLS para "resolver" um erro sem análise de segurança explícita e aprovação — desabilitar RLS é a ação de maior risco possível nesta Skill e exige confirmação antes de executar.
5. Toda policy nova é testada com usuário autorizado **e** com usuário não autorizado.
6. Antes de criar uma policy, verificar as que já existem na tabela (conflito/redundância/permissão excessiva acumulada).
7. Avaliar sempre se a policy fecha a cadeia completa de confiança (de onde vem cada valor usado na condição) — não só o caso feliz.
8. A existência de uma policy nunca é, por si só, prova de que o sistema está seguro — só o teste real prova isso.

## Critérios de validação

RLS habilitado em toda tabela com dado não-público; policy cobrindo todas as operações permitidas; teste real com usuário sem permissão confirmando bloqueio; nenhuma policy com condição trivialmente verdadeira sem justificativa; nenhum segredo (`service_role`) acessível ao cliente; cadeia de confiança de multi-tenancy validada ponta a ponta (tabela de associação também protegida); migration registrando a mudança.
