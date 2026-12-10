---
name: debugging-incident-response
description: Debugging, incident response e root cause analysis — Five Whys, fault tree analysis, hypothesis-driven debugging, binary isolation, log analysis, distributed tracing, stack trace analysis, memory/CPU profiling, diagnóstico de rede e banco, gestão de incidente e postmortem. Use ao investigar um bug cuja causa não é evidente, um erro intermitente, um incidente em produção, ou qualquer situação de "não sei por que isso está acontecendo".
---

# Debugging, Incident Response e Root Cause Analysis

## Objetivo

Investigar problemas complexos com método — evidência antes de hipótese, hipótese antes de mudança — em vez de tentativa e erro aleatório que pode mascarar a causa real ou introduzir um segundo problema por cima do primeiro.

## Princípio central: nunca mude código como "tentativa" sem hipótese

Cada mudança feita durante uma investigação deve testar uma hipótese específica e verificável, não ser um palpite. Se a mudança não resolver, você aprendeu algo real (a hipótese estava errada) — se foi um palpite sem hipótese, você não aprendeu nada e pode ter introduzido uma variável nova que confunde a investigação seguinte. Nunca repita uma tentativa que já falhou sem uma hipótese nova e justificável por que desta vez seria diferente.

## Metodologia: evidência → hipótese → teste → confirmação

1. **Reúna evidência antes de teorizar.** Mensagem de erro completa (não resumida de memória), stack trace completo, logs próximos ao momento do erro, o input exato que disparou o problema, se é reproduzível e com qual frequência/condição. Não comece a mudar código antes de ter isso.
2. **Separe sintoma de causa.** "A tela mostra erro 500" é sintoma. A causa está em alguma camada específica (banco, lógica, rede, dependência externa) — a evidência da etapa 1 indica em qual camada procurar.
3. **Formule uma hipótese específica e verificável.** Não "deve ser algo relacionado a X" — sim "a hipótese é que a query falha quando o campo Y está nulo, porque o stack trace aponta para a linha Z que assume Y não-nulo".
4. **Teste a hipótese da forma mais barata e de menor risco possível** antes de alterar código de produção — reproduzir localmente, adicionar um log temporário, inspecionar o dado real que causou o problema.
5. **Confirme a causa antes de corrigir.** Só depois de confirmar (não apenas suspeitar) que a hipótese é a causa real, implemente a correção — corrigir uma hipótese não confirmada é sorte, não engenharia.
6. **Depois de corrigir, confirme que o sintoma original desaparece** (não apenas que o código mudou) e **verifique que não surgiu uma regressão** em algo próximo.

## Five Whys

Para entender a causa raiz por trás de um sintoma, pergunte "por quê" repetidamente até chegar a algo que, se corrigido, previne a recorrência (não só o incidente específico de agora). Exemplo: "o site caiu" → por quê? "o banco ficou sem conexão disponível" → por quê? "o pool de conexões esgotou" → por quê? "uma query ficou presa sem timeout" → por quê? "aquele endpoint não tinha timeout configurado" → por quê? "não existe padrão de timeout obrigatório no projeto" — a causa raiz real (ausência de padrão) é diferente e mais valiosa de corrigir que o sintoma imediato (uma query específica).

## Fault tree analysis

Para um sintoma com múltiplas causas possíveis, mapeie a árvore de possibilidades (este sintoma pode vir de A, B ou C; A por sua vez pode vir de A1 ou A2) antes de investigar — isso evita gastar tempo testando hipóteses na ordem errada. Priorize testar primeiro o ramo mais provável **e** mais barato de verificar, não necessariamente o mais provável isoladamente.

## Binary isolation (bisecção)

Quando o problema apareceu em algum ponto entre um estado que funcionava e um que não funciona (uma mudança de código, uma migração, uma atualização de dependência), isole por bisecção: teste o ponto médio entre os dois estados conhecidos, decida de qual lado o problema está, e repita — isso encontra a causa exata em passos logarítmicos em vez de revisar linearmente todo o histórico. `git bisect` automatiza exatamente isso para regressão de código.

## Log analysis e distributed tracing

Correlacione logs pelo ID de correlação/trace (se o sistema não tiver isso, essa é a primeira lacuna a registrar para resolver — sem correlação, debugar um sistema com múltiplos serviços é muito mais lento). Procure o primeiro erro na cadeia temporal, não o mais visível — um erro "ruidoso" aparecendo em vários lugares é frequentemente efeito, não causa; a causa costuma ser o primeiro evento anômalo antes da cascata. Em sistemas distribuídos, trace a requisição completa através dos serviços para identificar em qual salto específico o comportamento diverge do esperado.

## Stack trace e profiling

Leia o stack trace de baixo para cima até achar a primeira linha do **seu** código (não de biblioteca/framework) — geralmente é ali que a causa real está, mesmo que o erro apareça em uma camada mais profunda. Profiling de CPU para identificar onde o tempo de execução realmente é gasto (frequentemente surpreendente — a função "óbvia" raramente é o gargalo real sem medir). Profiling de memória para leak (crescimento contínuo sem liberação) ou uso excessivo pontual (um processamento que carrega tudo em memória de uma vez quando deveria streamar).

## Diagnóstico de rede e banco

Rede: confirme se é latência (lento mas funciona), timeout (trunca antes de completar), ou falha de conexão (nem chega a conectar) — são causas e correções diferentes. Banco: use `EXPLAIN ANALYZE` real antes de assumir que uma query é o problema; verifique lock/contenção quando o sintoma é "trava" em vez de "erro"; verifique se o pool de conexões está esgotado antes de assumir que o banco "está lento" quando na verdade a aplicação está esperando uma conexão disponível.

## Falha intermitente — atenção especial

"Intermitente" quase sempre tem uma causa determinística que só se manifesta sob uma condição específica (concorrência, horário de pico, um valor de input raro, estado acumulado ao longo do tempo) — nunca é verdadeiramente aleatória. Procure o padrão: acontece sempre no mesmo horário? Com o mesmo tipo de input? Depois de X tempo de uptime (sugerindo leak/acúmulo)? Sob carga concorrente específica (sugerindo race condition)? Ver também Skill `automacoes-integracoes` para diagnóstico específico de workflow.

## Gestão de incidente em produção

Prioridade imediata: **conter o impacto** (mitigar, isolar, reverter para a última versão estável conhecida) antes de investigar a causa completa — restaurar o serviço para o usuário vem primeiro, entender tudo vem depois, salvo quando conter exigiria uma ação de risco ainda maior sem entendimento mínimo. Comunique status com transparência (o que se sabe, o que não se sabe, o que está sendo feito) para quem precisa saber, no ritmo que a criticidade exigir. Preserve evidência (logs, estado) antes que seja sobrescrita/rotacionada — isso pode ser a única chance de encontrar a causa raiz real depois.

## Postmortem

Depois de qualquer incidente relevante, documente: linha do tempo real (o que aconteceu, quando, o que foi feito em resposta), causa raiz confirmada (não suposta), impacto real (usuários afetados, duração, dado perdido se houver), e ação de prevenção concreta (não "ter mais cuidado" — uma mudança real de processo, código ou monitoramento que torna a recorrência menos provável ou mais rápida de detectar). Postmortem é sobre o sistema e o processo, nunca sobre culpar uma pessoa.

## Antipadrões a vigiar

Mudar código "para ver se resolve" sem hipótese; declarar causa raiz encontrada sem confirmação real (parar no sintoma, não na causa); ignorar um erro intermitente até ele se tornar crítico, assumindo que "sumiu sozinho"; corrigir sem adicionar teste de regressão para o bug encontrado; investigar sem preservar evidência que depois já não existe mais; repetir a mesma tentativa já testada sem hipótese nova.
