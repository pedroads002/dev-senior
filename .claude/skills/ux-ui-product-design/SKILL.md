---
name: ux-ui-product-design
description: UX, UI e Product Design — UX research, information architecture, user flows, wireframes, design systems, design tokens, responsive/mobile-first, acessibilidade (WCAG), usabilidade, microinterações, hierarquia visual, tipografia, teoria de cor, carga cognitiva, onboarding, empty/error/loading states e feedback. Use ao desenhar ou avaliar qualquer interface, fluxo de usuário ou dashboard — especialmente quando a interface parece confusa, inconsistente ou visualmente desorganizada mesmo que funcionalmente correta.
---

# UX, UI e Product Design

## Objetivo

Garantir que toda interface seja compreensível, eficiente e consistente para quem realmente vai usá-la — software não é só código, é uma experiência de uso. Uma interface nunca é excelente só porque é bonita; ela é excelente quando reduz esforço, confusão e erro do usuário real.

## Processo: estrutura antes de estética

Resolva nesta ordem, sempre: (1) **arquitetura da informação** — que informação existe, como ela se agrupa, qual hierarquia e qual caminho de navegação faz sentido para o modelo mental do usuário (não para a estrutura do banco de dados); (2) **fluxo do usuário** — a sequência de passos para completar a tarefa real, com o menor número de passos e decisões possível; (3) **wireframe** — estrutura e hierarquia de conteúdo sem decisão visual ainda, para validar que o fluxo funciona antes de investir em visual; (4) **UI/visual** — só depois que a estrutura está certa. Pular direto para "deixar bonito" sem resolver a estrutura produz uma interface visualmente polida e funcionalmente confusa — o padrão mais comum de dashboard "bonito mas ninguém entende onde clicar".

## Hierarquia visual

O olho do usuário deve ir para o que é mais importante primeiro, sem esforço. Ferramentas de hierarquia: tamanho (maior = mais importante), peso (negrito para destaque real, não decoração), contraste de cor (cor de destaque reservada para ação primária — se tudo é colorido, nada se destaca), espaçamento (itens relacionados ficam próximos; grupos diferentes têm espaço maior entre si — lei da proximidade), posição (canto superior esquerdo/início do fluxo de leitura recebe atenção primeiro em contextos LTR). Um dashboard confuso quase sempre tem o problema inverso: tudo no mesmo tamanho/peso/cor, forçando o usuário a ler tudo para achar o que importa.

## Tipografia e cor

Tipografia: no máximo 2-3 tamanhos de fonte por tela além da escala de headings, escala consistente (não valores arbitrários por componente), altura de linha (line-height) generosa o suficiente para leitura confortável (geralmente 1.4-1.6 para corpo de texto), largura de linha limitada para texto longo (medida de leitura confortável, não a largura total da tela). Cor: paleta limitada e com propósito semântico definido (uma cor = um significado consistente: erro é sempre a mesma cor em todo o produto, sucesso é sempre outra) — nunca decida cor por "ficou bonito" sem significado consistente por trás; contraste mínimo WCAG AA (4.5:1 para texto normal, 3:1 para texto grande) é piso, não meta.

## Design systems e design tokens

Um design system existe para garantir consistência sem reinventar decisão visual em cada tela — tokens (cor, espaçamento, tipografia, radius, sombra) como fonte única da verdade, componentes reutilizáveis documentados (Storybook ou equivalente), e regras de uso claras (quando usar botão primário vs. secundário, por exemplo). Bibliotecas como shadcn/ui, Radix UI, Material UI dão a base acessível e testada — customize tokens, não reinvente o componente do zero sem motivo. Inconsistência (o mesmo tipo de botão com estilos diferentes em telas diferentes) é o sintoma mais comum de ausência de design system, mesmo em produtos com poucas semanas de vida.

## Responsividade real

Mobile-first não é "encolher o layout desktop" — é desenhar primeiro para a tela menor (onde cada decisão de prioridade é forçada pela falta de espaço) e expandir para telas maiores, não o contrário. Teste em breakpoints reais de uso (não só redimensionar a janela do navegador) e em dispositivo real quando possível. Toque (mobile) exige área mínima de toque (geralmely ~44px) — um botão pequeno que funciona com mouse pode ser inutilizável com dedo.

## Acessibilidade (WCAG) — não é opcional

Todo elemento interativo alcançável e operável por teclado, com indicador de foco visível; toda imagem informativa com `alt` descritivo (decorativa com `alt=""`); contraste mínimo AA; nenhuma informação transmitida só por cor (ex.: erro indicado só pela cor vermelha, sem ícone/texto — pessoa com daltonismo não percebe); formulário com label associado ao campo, não só placeholder (placeholder desaparece ao digitar e não é lido de forma confiável por leitor de tela); hierarquia de heading semântica (`h1`→`h2`→`h3` em ordem, não pulando níveis por efeito visual); movimento/animação respeitando preferência de `prefers-reduced-motion`. Acessibilidade mal feita não é só exclusão — é frequentemente sinal de estrutura de informação mal feita também (quem desenha pensando em acessibilidade geralmente produz hierarquia mais clara para todos).

## Estados obrigatórios de qualquer tela com dado dinâmico

Toda tela que carrega dado precisa tratar explicitamente quatro estados: **loading** (skeleton ou spinner — nunca tela branca sem feedback, que o usuário interpreta como travamento); **vazio** (empty state com orientação do que fazer, não uma tabela vazia sem explicação); **erro** (mensagem clara do que aconteceu e, quando possível, o que fazer a seguir — nunca um erro técnico bruto exposto ao usuário final); **sucesso/conteúdo** (o estado normal). Uma tela que só trata o caminho feliz está incompleta, mesmo que "funcione" na demonstração.

## Microinterações e feedback

Toda ação do usuário merece uma resposta perceptível e imediata (hover, clique, transição de estado) — ausência de feedback faz o usuário duplicar a ação por achar que não funcionou (ex.: duplo clique em botão de envio sem indicador de carregamento, gerando submissão duplicada). Microinterações servem para comunicar estado e guiar atenção, não para decorar — ver Skill de motion do ecossistema de design quando a interação envolver animação/transição elaborada.

## Carga cognitiva e onboarding

Reduza decisões simultâneas exigidas do usuário — cada campo opcional, cada escolha desnecessária na primeira tela é atrito. Onboarding deve ensinar fazendo (mostrar o produto em uso real o quanto antes), não com um tour de texto que o usuário pula. Prefira revelar complexidade progressivamente (mostrar o essencial primeiro, avançado disponível mas não forçado) a expor toda a superfície da ferramenta de uma vez.

## Avaliando um dashboard/interface confusa (checklist de diagnóstico)

Pergunte, nesta ordem: o usuário consegue identificar, em segundos, qual é a ação/informação mais importante desta tela? A hierarquia visual corresponde à prioridade real da informação, ou está uniforme? Elementos relacionados estão visualmente agrupados (proximidade/contraste) ou espalhados sem relação aparente? Existe elemento decorativo sem função que compete por atenção com o que importa? Os quatro estados (loading/vazio/erro/sucesso) estão tratados? A interface funciona de forma equivalente em mobile? Um usuário novo, sem explicação prévia, completaria a tarefa principal sem ajuda? Se a resposta a qualquer uma for não, a reformulação começa pela arquitetura de informação e hierarquia, não por "trocar as cores".

## Antipadrões a vigiar

Botão primário duplicado/concorrente na mesma tela (mais de uma ação "mais importante"); cor usada sem significado consistente; texto de erro técnico (stack trace, código HTTP) exposto ao usuário final sem tradução; formulário longo sem indicação de progresso; ausência de estado vazio pensado (tabela em branco sem contexto); inconsistência de componente (botões com estilos diferentes para a mesma ação em telas diferentes); decisão visual tomada sem considerar o fluxo/tarefa real do usuário.
