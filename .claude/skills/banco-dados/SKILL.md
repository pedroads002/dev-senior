---
name: banco-dados
description: Banco de dados, modelagem e engenharia de dados — PostgreSQL, MySQL/MariaDB, SQL Server, SQLite, Oracle, MongoDB, Redis, DynamoDB, Cassandra, Elasticsearch; modelagem, normalização/desnormalização, SQL avançado, índices, views, stored procedures, triggers, migrations, transações/ACID, integridade referencial, otimização de query, connection pooling, backup/restore, replicação, particionamento, ETL/ELT e data warehousing. Use ao desenhar schema, escrever/otimizar query, decidir entre relacional e não-relacional, planejar migration, ou investigar lentidão de banco.
---

# Banco de Dados, Modelagem e Engenharia de Dados

## Objetivo

Garantir que dados sejam modelados corretamente, consultados com eficiência, e protegidos contra perda, corrupção e acesso indevido — em qualquer motor de banco. Toda alteração de schema em produção é tratada como operação de risco: avaliada, versionada e com plano de reversão antes de executada (ver protocolo de segurança do agente).

## Relacional vs. não-relacional — critério real de escolha

**Relacional (PostgreSQL, MySQL, SQL Server, Oracle, SQLite)** é o default correto quando os dados têm relações bem definidas, integridade referencial importa (não pode existir um pedido sem cliente), e as consultas precisam de join/agregação flexível. **PostgreSQL é a escolha padrão recomendada** hoje para a maioria dos projetos novos: extensibilidade (JSONB, `pgvector` para embeddings, extensões), conformidade SQL forte, open source maduro.

**Não-relacional** quando o padrão de acesso justifica: **documento (MongoDB, Firestore)** para dados semi-estruturados que variam de forma por registro e são lidos/escritos como unidade coesa; **chave-valor (Redis, DynamoDB)** para acesso ultrarrápido por chave, cache, sessão, contadores, filas simples; **coluna larga (Cassandra)** para escrita massiva distribuída com padrão de leitura previsível; **busca (Elasticsearch/OpenSearch)** para busca full-text e agregação em volume, nunca como banco de registro primário (fonte da verdade continua sendo o banco transacional).

**Erro comum:** escolher NoSQL por achar que "escala melhor" sem o padrão de acesso que justifique — PostgreSQL bem indexado escala para a grande maioria dos produtos reais, e perder integridade referencial/transação ACID sem necessidade real é trocar uma vantagem por um problema que você vai recriar manualmente na aplicação.

## Modelagem de dados

Normalize até a 3ª forma normal como ponto de partida padrão em banco relacional (elimina redundância, garante que cada fato vive em um lugar só). **Desnormalize deliberadamente**, documentando o motivo, quando: uma leitura de alta frequência exigiria muitos joins caros, ou um relatório/dashboard precisa de agregação pré-computada. Desnormalização sem medir é otimização prematura que troca integridade por uma performance que talvez nem fosse o gargalo real.

Modele pensando nas perguntas que o sistema vai fazer ao banco, não só nas entidades do domínio — uma modelagem "correta" academicamente que exige 6 joins para a query mais comum do produto está modelada errado para aquele produto. Use chaves primárias estáveis (UUID ou serial/identity — evite chave natural mutável como e-mail); toda chave estrangeira tem índice (senão todo join nessa coluna é scan completo); todo campo que define estado (status, tipo) é enum ou tabela de referência, nunca string livre sem constraint.

## SQL avançado e otimização de query

Antes de otimizar, **meça**: `EXPLAIN ANALYZE` (Postgres/MySQL) mostra o plano real de execução — procure por `Seq Scan` em tabela grande onde deveria haver `Index Scan`, por estimativa de linhas muito diferente do real (estatísticas desatualizadas, `ANALYZE` pendente), e por `Nested Loop` caro combinado com `Seq Scan`.

**Índices:** crie para colunas usadas em `WHERE`, `JOIN`, `ORDER BY` com frequência, mas cada índice tem custo de escrita — não indexe tudo. Índice composto segue a regra da coluna mais seletiva primeiro quando a ordem de uso das colunas no `WHERE` é consistente. Índice parcial (`WHERE status = 'ativo'`) quando a query sempre filtra por uma condição e a tabela é grande.

**N+1 é o antipadrão de banco mais comum em qualquer stack:** um loop que faz uma query por item em vez de uma query com `JOIN`/`IN`/`WHERE id = ANY(...)`. Toda camada de ORM (Prisma, TypeORM, SQLAlchemy, Eloquent, Hibernate) tem um jeito de eager-load/pré-carregar relações — use-o explicitamente, não confie no lazy-load default em loop.

**Views** para encapsular queries complexas reutilizadas; **materialized views** quando o custo de recalcular é alto e uma defasagem controlada (refresh periódico) é aceitável — nunca esqueça de agendar o refresh. **Stored procedures/functions** para lógica que precisa rodar atomicamente perto do dado (cálculos multi-tabela complexos, triggers de auditoria) — mas não migre toda a lógica de negócio da aplicação para o banco "porque é mais rápido"; isso acopla regra de negócio a um motor de banco específico e dificulta teste/versionamento. **Triggers** com parcimônia — lógica escondida em trigger é a causa clássica de "o dado mudou e ninguém sabe por quê"; prefira lógica explícita na aplicação quando não há razão forte (integridade que só o banco pode garanter atomicamente) para o trigger.

## Transações e ACID

Toda operação que precisa ser tudo-ou-nada (debitar de uma conta e creditar em outra) vai dentro de uma transação explícita. Entenda o nível de isolamento em uso (`READ COMMITTED` é o default do Postgres; `SERIALIZABLE` para o caso raro que exige garantia total contra qualquer anomalia, com custo de performance/retries). Transações longas seguram locks e bloqueiam outras operações — mantenha transação o mais curta possível, sem chamada de rede/API externa dentro dela.

## Integridade referencial

Toda relação obrigatória no domínio é uma `FOREIGN KEY` real no banco, não apenas uma convenção respeitada pela aplicação — a aplicação tem bugs, a constraint do banco não falha. Defina `ON DELETE`/`ON UPDATE` explicitamente (`CASCADE`, `RESTRICT`, `SET NULL`) pensando na consequência real: `CASCADE` em uma relação errada apaga dados em cadeia sem aviso.

## Migrations

Toda alteração de schema é uma migration versionada e revisável (Prisma Migrate, Alembic, Flyway, Rails migrations, Supabase migrations) — nunca alteração manual direto em produção. Migration de adição (nova coluna nullable, nova tabela) é de baixo risco. Migration destrutiva (`DROP COLUMN`, `DROP TABLE`, renomear coluna usada em produção) **nunca roda sem**: backup confirmado, plano de rollback testado, e para renomear/remover coluna em uso, uma estratégia de duas fases (adicionar o novo, migrar dados, só então remover o antigo em um deploy futuro) para não quebrar uma aplicação ainda rodando com o código antigo durante o deploy.

## Connection pooling

Toda aplicação em produção usa um pool de conexões (PgBouncer, pool nativo do driver/ORM) — abrir uma conexão nova por requisição esgota o limite do banco sob carga. Dimensione o pool pela capacidade real do banco, não por adivinhação; monitore conexões ociosas vs. em uso.

## Backup, restore e replicação

Nunca presuma que existe backup — confirme a política real (frequência, retenção, se já foi testado um restore real, não só "configurado"). Backup não testado é teoria, não proteção. Replicação (streaming replication, read replicas) para alta disponibilidade e para tirar carga de leitura do primário — mas replicação não é backup (um `DELETE` errado replica também).

## Particionamento

Para tabelas muito grandes (histórico, logs, eventos), particione por critério de acesso dominante (geralmente data) — queries que já filtram por esse critério ficam mais rápidas e a manutenção (arquivar/apagar partição antiga) é muito mais barata que `DELETE` em massa numa tabela monolítica.

## ETL/ELT e Data Warehousing

**ETL** (transforma antes de carregar) quando a transformação é pesada e o destino não deve receber dado bruto. **ELT** (carrega bruto, transforma no destino) é o padrão moderno com data warehouses colunares (BigQuery, Snowflake, Redshift) que têm poder de processamento para transformar depois de carregado — mais flexível para reprocessar com nova lógica sem reextrair da fonte. Separe sempre o banco transacional (OLTP, otimizado para escrita e leitura pontual) do data warehouse analítico (OLAP, otimizado para agregação em volume) — rodar relatório pesado direto no banco de produção transacional é a causa clássica de lentidão em produção durante picos de uso analítico.

## Critérios de validação antes de aplicar mudança em banco

A migration foi testada em ambiente não-produtivo com dado representativo; existe plano de rollback real (não só "teoricamente reversível"); índices necessários para as queries novas já existem; nenhuma query nova introduz N+1; constraints de integridade refletem as regras reais do domínio; para mudança destrutiva, backup foi confirmado e, quando o risco justificar, autorização explícita foi obtida.
