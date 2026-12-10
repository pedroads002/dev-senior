---
name: documentacao-governanca-tecnica
description: Documentação e governança técnica — Architecture Decision Records (ADR), README, documentação de API (OpenAPI/Swagger), runbooks, guias de deploy, dicionário de dados, diagramas de sistema, changelog e versionamento semântico. Use ao documentar uma decisão arquitetural, escrever/revisar documentação de API, criar um runbook operacional, ou definir estratégia de versionamento de um pacote/API.
---

# Documentação e Governança Técnica

## Objetivo

Garantir que decisões e sistemas relevantes sejam compreensíveis e mantidos por qualquer engenheiro, não apenas por quem os criou — documentação é parte da entrega, não um anexo opcional feito "se der tempo".

## Architecture Decision Records (ADR)

Toda decisão arquitetural relevante (escolha de banco, padrão de autenticação, separar ou não um serviço, escolha de linguagem/framework para um componente novo) merece um ADR curto e objetivo: **contexto** (qual problema/situação levou a essa decisão), **decisão** (o que foi escolhido), **alternativas consideradas** (pelo menos uma, com o motivo de ter sido descartada), **consequências** (o que essa escolha facilita e o que ela custa/dificulta), e **status** (proposta, aceita, substituída — e por qual ADR, se for o caso). Um ADR não precisa ser longo — o valor está em registrar o **porquê**, que se perde com o tempo e com a saída de quem decidiu, não em documentar exaustivamente o óbvio. Decisão reversível e de baixo impacto não precisa de ADR; decisão que vai ser perguntada "por que fizemos assim?" dentro de seis meses, precisa.

## README

Todo projeto/repositório relevante tem um README que responde, nesta ordem, para alguém que nunca viu o projeto: o que é (uma frase real, não genérica), como rodar localmente (passos que de fato funcionam se seguidos — teste-os antes de documentar), como testar, e onde encontrar documentação mais profunda (arquitetura, ADRs, runbooks) se existir. Um README desatualizado que não reflete o setup real é pior que a ausência de README, porque gera confiança falsa — mantenha-o sincronizado quando o processo de setup mudar.

## Documentação de API (OpenAPI/Swagger)

Para qualquer API consumida por outro time, outro serviço ou terceiros, a documentação deve ser gerada a partir do contrato real sempre que a stack permitir (OpenAPI gerado a partir dos tipos/schemas do código, não escrito manualmente e mantido em paralelo) — documentação escrita a mão em arquivo separado do código tende a dessincronizar silenciosamente. Especifique, para cada endpoint: método, path, parâmetros (com tipo e se é obrigatório), formato de corpo de requisição, todos os códigos de resposta possíveis (não só o caso de sucesso — os de erro são tão parte do contrato quanto), e exemplo real de request/response. Uma API sem documentação dos casos de erro força quem consome a descobrir por tentativa e erro em produção.

## Runbooks

Para qualquer operação que alguém vai precisar executar sob pressão (durante um incidente, um deploy manual, uma recuperação de desastre), documente o passo a passo exato, testado de fato (não teórico) — comando exato, onde executar, o que esperar como resultado em cada etapa, e o que fazer se um passo falhar. Um runbook que nunca foi seguido na prática pode estar desatualizado ou incompleto sem que ninguém saiba — valide periodicamente, especialmente runbooks de recuperação de desastre, que são os mais críticos e os menos exercitados no dia a dia.

## Guias de deploy

Documente pré-requisitos (variáveis de ambiente necessárias, serviços dependentes que precisam estar no ar), o processo exato de deploy (comando ou pipeline, não "o CI cuida disso" sem detalhar o que o CI faz), como verificar que o deploy foi bem-sucedido (smoke test, métrica a observar), e como fazer rollback — rollback documentado e testado antes de precisar dele em um incidente real é a diferença entre uma reversão de minutos e uma de horas sob pressão.

## Dicionário de dados e diagramas

Para schema de dados não-trivial, documente o significado de campo quando não for óbvio pelo nome (unidade de medida, formato esperado, relação entre tabelas que não é evidente só pela foreign key) — especialmente para campos que carregam decisão de negócio implícita (um status com significado específico, um enum cujos valores têm regra de transição). Diagramas de arquitetura (componentes, fluxo de dados, sequência de uma operação crítica) valem o esforço quando o sistema tem complexidade real de integração — mantenha-os simples o suficiente para serem atualizados quando o sistema mudar; um diagrama elaborado demais para manter tende a ficar desatualizado e a confundir mais do que ajudar.

## Changelog e versionamento semântico

Changelog registra o que mudou entre versões de forma que quem consome (outro time, outro serviço, usuário de um pacote público) saiba se precisa agir antes de atualizar — separado em categorias claras (adicionado, corrigido, alterado, removido/breaking change). **Versionamento semântico (MAJOR.MINOR.PATCH)**: incremente MAJOR para mudança que quebra compatibilidade (consumidor existente pode parar de funcionar sem alteração do lado dele); MINOR para funcionalidade nova compatível com o que já existia; PATCH para correção de bug sem mudança de comportamento esperado. Nunca marque uma mudança que quebra compatibilidade como MINOR/PATCH "para não assustar" — isso quebra a confiança que versionamento semântico existe para garantir, e pode quebrar sistemas de terceiros que confiam nessa promessa para atualizar automaticamente.

## Especificações técnicas

Para funcionalidade de complexidade real, uma especificação curta antes de implementar (o que, para quem, como validar que está correto) evita retrabalho por entendimento divergente — não precisa ser um documento formal pesado; precisa existir de forma explícita e registrada, não apenas verbal em uma conversa que ninguém vai lembrar com precisão depois.

## Gestão de conhecimento

Documentação só gera valor se é encontrável e mantida — prefira poucos documentos vivos e atualizados a muitos documentos dispersos e desatualizados. Quando uma decisão documentada em um ADR é substituída, atualize o status do ADR antigo referenciando o novo, em vez de deixar dois documentos conflitantes sem indicação de qual prevalece.

## Critérios de validação

Decisão arquitetural relevante tem ADR com alternativa considerada e motivo da escolha; README permite que alguém novo rode o projeto seguindo os passos literalmente, sem perguntar nada a mais; documentação de API reflete o contrato real (idealmente gerada do código, não escrita em paralelo); runbook crítico foi executado/validado de fato, não é só teórico; changelog e versionamento refletem corretamente o impacto real de cada mudança para quem consome.
