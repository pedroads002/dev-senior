---
name: devops-cloud-infra
description: DevOps, cloud e infraestrutura — Linux, Docker/Docker Compose, Kubernetes, Terraform, Ansible, Git/GitHub/GitLab, CI/CD (GitHub Actions/GitLab CI), AWS/GCP/Azure/DigitalOcean/Vercel/Netlify/Railway/Render/Fly.io, serverless, CDN, DNS, SSL/TLS, reverse proxy (Nginx), monitoring/logging/tracing/observability, backup e disaster recovery. Use ao containerizar/deployar uma aplicação, configurar CI/CD, escolher provedor de cloud/hosting, diagnosticar problema de infraestrutura/deploy, ou revisar observabilidade de um sistema em produção.
---

# DevOps, Cloud e Infraestrutura

## Objetivo

Garantir que deploy, infraestrutura e operação sejam reproduzíveis, versionados, observáveis e seguros — nunca configuração manual não documentada ("funciona no meu servidor e ninguém sabe por quê").

## Infraestrutura como código

Toda infraestrutura relevante é descrita em código versionado (Terraform para provisionamento multi-cloud/cloud-specific, Ansible para configuração de servidor, Dockerfile/Compose para ambiente de aplicação) — não criada manualmente no console do provedor. Isso garante reprodutibilidade (recriar o ambiente do zero é possível), revisão (mudança de infra passa por PR como código de aplicação) e histórico (o que mudou, quando, por quê). Clique manual no console para uma mudança "rápida" cria drift entre o que o Terraform declara e o que realmente existe — evite, ou importe a mudança de volta para o código imediatamente.

## Docker e containerização

Container empacota a aplicação com suas dependências para rodar de forma idêntica em qualquer ambiente. Boas práticas de Dockerfile: imagem base mínima necessária (`-slim`/`-alpine` quando compatível, nunca a imagem completa "porque funciona"); multi-stage build (etapa de build separada da etapa de runtime, para a imagem final não carregar ferramenta de compilação desnecessária); camadas ordenadas do que muda menos para o que muda mais (dependências antes do código da aplicação, para aproveitar cache de build); usuário não-root dentro do container (rodar como root em container é risco de segurança desnecessário); `.dockerignore` excluindo `node_modules`, segredos e arquivos de desenvolvimento. Docker Compose para orquestrar múltiplos serviços localmente (app + banco + cache) com paridade próxima de produção.

## Kubernetes — quando realmente precisa

Kubernetes resolve orquestração de containers em escala (auto-scaling, self-healing, rollout controlado, service discovery) — com custo real de complexidade operacional. Antes de adotar K8s, confirme que o problema existe de fato: múltiplos serviços, necessidade real de auto-scaling dinâmico, ou requisito de portabilidade entre clouds que justifique a camada extra. Para uma aplicação única ou poucas, uma plataforma gerenciada (Vercel, Railway, Render, Fly.io, ECS/Cloud Run) entrega a maior parte do benefício sem o custo operacional de manter um cluster. Se K8s for a escolha certa, prefira um serviço gerenciado (EKS/GKE/AKS) a operar o control plane por conta própria, salvo necessidade explícita.

## CI/CD

Pipeline mínimo de qualquer projeto real: build → lint/type-check → testes automatizados → build de artefato/imagem → deploy. Cada etapa falha o pipeline e bloqueia o merge/deploy se não passar — nunca pipeline "informativo" que todo mundo ignora quando vermelho. Separe ambientes (dev/staging/produção) com promoção controlada entre eles, nunca deploy direto em produção sem passar por um ambiente de validação quando o risco da mudança justificar. Secrets de CI (credencial de deploy, chave de API) ficam no cofre de segredos da própria plataforma de CI (GitHub Actions secrets, GitLab CI variables), nunca hardcoded no arquivo de pipeline versionado.

## Escolhendo provedor de cloud/hosting

**Vercel/Netlify** — frontend e apps Next.js/Jamstack, deploy por git push, CDN e edge functions prontos, ótimo para a maioria dos produtos web modernos sem necessidade de infraestrutura customizada. **Railway/Render/Fly.io** — backend/full stack com simplicidade de configuração próxima de PaaS, bom meio-termo entre controle e operação mínima. **AWS/GCP/Azure** — quando o projeto precisa de serviços específicos de nível enterprise (compliance, rede privada complexa, serviços gerenciados específicos do provedor) ou escala que justifica a complexidade adicional de configurar cada peça manualmente — não escolha um hyperscaler "porque é o que as grandes empresas usam" para um produto que uma PaaS resolveria com uma fração do esforço operacional. **DigitalOcean** — meio-termo com VMs/serviços gerenciados mais simples que os hyperscalers, bom para times menores que querem mais controle que uma PaaS sem a complexidade de AWS completa.

## Serverless

Funções serverless (Lambda, Cloud Functions, Vercel/Netlify Functions, Edge Functions) quando a carga é esporádica/imprevisível (paga-se pelo uso, não por capacidade ociosa) e a lógica é stateless e de execução curta. Atenção a cold start (latência da primeira invocação após período ocioso — relevante para experiência interativa), limite de tempo de execução (não serve para processamento longo sem redesenho em etapas), e custo em volume muito alto e constante (onde uma instância sempre ativa pode ficar mais barata que invocação por invocação).

## DNS, TLS e CDN

DNS: TTL baixo antes de uma migração planejada (propagação mais rápida), TTL mais alto em regime normal (menos consulta, mais estável); sempre confirme propagação antes de considerar uma migração de DNS concluída. TLS: certificado válido e renovação automatizada (Let's Encrypt via provedor/ACME, a maioria das plataformas modernas já resolve isso automaticamente) — nunca deixe certificado expirar sem alerta prévio. CDN: sirva ativos estáticos (imagem, JS, CSS) e, quando aplicável, páginas estáticas/ISR, pelo edge mais próximo do usuário — reduz latência e carga no servidor de origem; defina cache-control correto para cada tipo de ativo (imutável com hash de versão no nome do arquivo para cache agressivo seguro).

## Reverse proxy (Nginx) e deploy

Nginx (ou equivalente) na borda para terminar TLS, balancear carga entre instâncias, servir ativo estático direto sem passar pela aplicação, e aplicar rate limiting/headers de segurança antes de chegar à aplicação. Estratégias de deploy: **rolling** (substitui instâncias gradualmente, sem downtime, padrão para a maioria dos casos); **blue-green** (ambiente novo completo ao lado do antigo, troca de tráfego instantânea, rollback instantâneo trocando de volta — bom quando rollback rápido é crítico); **canary** (uma fração pequena do tráfego vai para a versão nova primeiro, expandindo gradualmente conforme confiança — bom para mudança de risco maior em produto de alto tráfego). Sempre tenha plano de rollback testado antes de um deploy de risco, não descoberto na hora do incidente.

## Observabilidade (logging, monitoring, tracing)

**Logs** estruturados (JSON) com nível (debug/info/warn/error) e contexto de correlação (request ID/trace ID) — log não estruturado em texto livre é inviável de consultar em volume. **Métricas**: latência (p50/p95/p99 — média sozinha esconde os piores casos que mais afetam usuário), taxa de erro, saturação de recurso (CPU, memória, conexões de banco) — com alerta configurado para limiar relevante, não apenas um dashboard que ninguém olha até o incidente acontecer. **Tracing distribuído** para seguir uma requisição através de múltiplos serviços, essencial a partir do momento em que existe mais de um serviço na cadeia de uma requisição. Monte isso antes do sistema ir para produção com usuário real — adicionar observabilidade depois que já está quebrando é tarde para diagnosticar o incidente atual.

## Backup e disaster recovery

Nunca presuma que existe backup — verifique a política real (o que é salvo, com qual frequência, por quanto tempo é retido) e, mais importante, **confirme que um restore real já foi testado** — backup nunca testado é uma suposição, não uma proteção. Defina RPO (quanto dado você pode perder, na pior hipótese, entre o último backup e um desastre) e RTO (quanto tempo leva para restaurar o serviço) alinhados com a criticidade real do negócio, e valide que a infraestrutura atual de fato atende esses números, não apenas que "existe backup configurado".

## Antipadrões a vigiar

Configuração de infraestrutura feita manualmente no console sem equivalente versionado; segredo de produção em arquivo de CI versionado; deploy direto em produção sem ambiente de staging para mudança de risco; container rodando como root sem necessidade; ausência de limite de recurso (CPU/memória) em container, permitindo que um processo descontrolado afete os demais; monitoramento "configurado" mas sem alerta real associado a limiar que importa; backup nunca restaurado em teste; Kubernetes operado por conta própria sem a necessidade real de escala/portabilidade que o justifique.
