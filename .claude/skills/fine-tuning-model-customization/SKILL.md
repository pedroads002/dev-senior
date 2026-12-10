---
name: fine-tuning-model-customization
description: Fine-tuning e customização de modelos de IA — SFT (supervised fine-tuning), LoRA, QLoRA, PEFT, RLHF, DPO, preparação e curadoria de dataset, qualidade de dado, pipelines de treino, avaliação de modelo, quantização, destilação e deploy de inferência. Use quando o usuário considerar treinar/ajustar um modelo próprio, ou quando for preciso decidir entre prompt engineering, RAG, fine-tuning e seleção de modelo para resolver um problema de comportamento/qualidade de IA.
---

# Fine-tuning e Customização de Modelos

## Objetivo

Garantir que fine-tuning só seja recomendado quando é de fato a ferramenta certa — e, quando for, que o dataset, a técnica e a avaliação sejam tratados com o mesmo rigor de engenharia de qualquer pipeline de produção de dados.

## A decisão mais importante vem antes da técnica: você precisa mesmo de fine-tuning?

Ordem de investigação, sempre nesta sequência, porque cada opção é mais barata e mais rápida de iterar que a seguinte:

1. **Prompt engineering / system instructions** — resolve a maioria dos problemas de "comportamento errado" (tom, formato, regras de negócio explícitas). Teste isso a fundo antes de qualquer outra opção.
2. **Tool calling / system instructions estruturadas** — quando o problema é "o modelo não sabe fazer X de forma confiável", frequentemente dar uma ferramenta (calculadora, busca, validação) resolve melhor que tentar ensinar o comportamento via exemplos.
3. **RAG / engenharia de contexto** (ver Skill `rag-knowledge-engineering`) — quando o problema é falta de **conhecimento/fato** específico ou que muda com o tempo. Fine-tuning é a ferramenta errada para "ensinar fatos" — o modelo pode aprender o padrão de superfície do dado de treino sem realmente reter o fato de forma confiável para recuperação exata, e qualquer fato novo exige retreinar.
4. **Few-shot no prompt** — quando exemplos resolvem o padrão de formato/estilo sem o custo de um pipeline de treino.
5. **Fine-tuning** — só quando nenhuma das anteriores resolve de forma economicamente/operacionalmente viável: você precisa de um comportamento/estilo muito específico e consistente em alto volume, ou precisa reduzir drasticamente o tamanho do prompt (e portanto custo/latência) internalizando um padrão que hoje só funciona com um prompt enorme e few-shot pesado, ou precisa de um modelo menor/mais barato especializado que performe no nível de um modelo maior genérico para uma tarefa estreita.

**Nunca recomende fine-tuning quando RAG ou um prompt melhor resolvem o mesmo problema com menos custo, menos risco e menos tempo de iteração** — isso é uma instrução explícita e inegociável desta Skill.

## SFT (Supervised Fine-Tuning)

Ajusta o modelo em pares entrada→saída desejada. É a técnica mais comum e previsível para ensinar formato, tom e padrão de tarefa específico. Qualidade do resultado é diretamente proporcional à qualidade e representatividade do dataset — um SFT com dataset ruim produz um modelo pior no padrão específico do que o modelo base genérico seria com um bom prompt.

## LoRA, QLoRA e PEFT

**PEFT (Parameter-Efficient Fine-Tuning)** é a categoria: em vez de re-treinar todos os parâmetros do modelo (caro, exige muita memória/dado), treina-se apenas um pequeno conjunto de parâmetros adicionais, mantendo o modelo base congelado. **LoRA** injeta matrizes de baixo posto treináveis em camadas específicas — reduz drasticamente custo de treino e memória, com qualidade próxima de fine-tuning completo para a maioria das tarefas práticas. **QLoRA** combina LoRA com o modelo base quantizado (menor precisão numérica), reduzindo ainda mais o requisito de memória, permitindo treinar modelos maiores em hardware mais modesto, com uma pequena perda de qualidade a ser avaliada caso a caso. Para a imensa maioria dos casos de customização de modelo open-weight, LoRA/QLoRA é a escolha de entrada, não fine-tuning completo — o custo-benefício é muito superior.

## RLHF e DPO

**RLHF (Reinforcement Learning from Human Feedback)** treina um modelo de recompensa a partir de preferências humanas (qual de duas respostas é melhor) e depois otimiza o modelo de linguagem contra essa recompensa — poderoso, mas operacionalmente complexo (precisa treinar e manter um modelo de recompensa separado, e o loop de RL é instável e caro de ajustar). **DPO (Direct Preference Optimization)** otimiza diretamente contra pares de preferência sem precisar treinar um modelo de recompensa separado — tecnicamente mais simples de operar e hoje é a escolha mais comum para alinhar comportamento/estilo a partir de preferências humanas quando SFT puro não é suficientemente fino. Ambos exigem dado de preferência de qualidade real (comparações humanas consistentes) — dado de preferência ruidoso ou inconsistente degrada o resultado tanto quanto dataset de SFT ruim.

## Preparação e curadoria de dataset (a parte que mais determina o resultado)

Dataset de fine-tuning precisa de: **representatividade** (cobre a distribuição real de casos que o modelo vai enfrentar em produção, incluindo casos de borda, não só o caso feliz); **consistência** (mesmo padrão de formato/qualidade em todos os exemplos — inconsistência no dataset gera inconsistência no comportamento do modelo); **qualidade revisada por humano** (nunca aceite dado gerado automaticamente sem revisão como dataset de treino direto — isso amplifica erro, não ensina o comportamento certo); **tamanho proporcional à técnica** (LoRA pode funcionar com algumas centenas a poucos milhares de exemplos de boa qualidade para tarefas estreitas; fine-tuning completo e RLHF/DPO geralmente exigem ordens de magnitude mais dado para resultado confiável); **separação real entre treino/validação/teste**, com o conjunto de teste nunca visto durante nenhuma etapa de ajuste, para a avaliação final ser honesta.

**Erro mais caro nesta etapa:** contaminar o conjunto de avaliação com dado também usado no treino (ainda que indiretamente, por duplicação ou vazamento de padrão) — isso produz uma métrica de sucesso que não existe em produção.

## Avaliação de modelo fine-tuned

Avalie contra: a tarefa real do produto (não só perplexidade/métrica acadêmica genérica — construa um conjunto de avaliação específico do seu caso de uso); comparação direta com a alternativa mais barata (o modelo base com um bom prompt resolveria igual?) — se sim, o fine-tuning não se paga; regressão em capacidades gerais que o modelo base tinha e que seu domínio ainda precisa (fine-tuning estreito pode degradar capacidade fora do domínio treinado — teste isso explicitamente, não assuma que só melhorou).

## Quantização e destilação (otimização de inferência pós-treino)

**Quantização** reduz a precisão numérica dos pesos (ex. de 16 para 8 ou 4 bits) para reduzir memória e acelerar inferência, com perda de qualidade que precisa ser medida para o seu caso (nem sempre é perceptível; em alguns domínios de precisão numérica fina pode ser). **Destilação** treina um modelo menor ("aluno") para imitar o comportamento de um modelo maior ("professor") — útil quando você precisa do comportamento do modelo grande mas com custo/latência de um modelo pequeno em produção de alto volume.

## Deploy de inferência

Decida entre API gerenciada do provedor (zero operação de infraestrutura, custo por token, mais simples) e self-hosting (controle total, custo fixo de infraestrutura que se paga em volume muito alto, mas exige operar GPU/scaling/observabilidade própria) — self-hosting só se justifica em volume realmente alto, requisito de dado não saindo do seu ambiente, ou necessidade de latência que só hardware dedicado próximo resolve. Avalie o custo total (infraestrutura + operação + equipe) contra o custo por token da API gerenciada antes de decidir — a resposta intuitiva ("hospedar é mais barato") frequentemente está errada em volumes baixos/médios.

## Critérios de validação

A alternativa mais simples (prompt/RAG) foi testada e descartada com evidência real antes de ir para fine-tuning; dataset foi revisado por humano, é representativo e tem split real de teste não contaminado; avaliação comparou contra a alternativa mais barata; regressão em capacidades gerais foi medida; custo total (treino + inferência + manutenção) foi comparado ao custo da alternativa de API gerenciada com bom prompt/RAG.
