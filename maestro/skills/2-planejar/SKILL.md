---
name: 2-planejar
description: "Plano de uma feature executável por agentes: exploração do código, plano com critérios e casos de borda, revisão crítica, desenho, tasks e mapa de modelos, e uma aprovação única. Use quando pedirem pra montar o plano, planejar a feature, revisar o plano ou quebrar em tasks."
---

# Planejar

Antes de começar, chame a ferramenta Skill com `maestro:regras` (termos, princípios, modelos e quando falar com o responsável).


Fluxo: **dimensionar → rajada e plano → revisão crítica → desenho → tasks e mapa de modelos → aprovação do plano**. Cada etapa pode ser pedida sozinha.

---

## Etapa 0: Dimensionar

Antes de montar o plano, decidir o tamanho do fluxo e dizer no topo do plano qual modo foi escolhido e por quê, e a versão do maestro usada. O responsável pelo plano pode trocar o modo.

**Pergunta do desenho.** Se a feature tem tela, perguntar aqui, uma vez, como pergunta fechada com recomendação: "Quer aprovar o desenho antes de eu construir, ou sigo e você corrige na homologação?". Recomendar aprovar antes quando é fluxo ou tela nova; recomendar seguir quando é mudança dentro de um padrão que já existe. A resposta vale pra etapa 2b.

**Modo leve é o padrão** para feature pequena ou média. **Modo completo** só quando vale alguma destas:

- schema novo (tabela, coluna, migração);
- integração externa nova;
- permissão ou superfície de acesso a dado, ou dado sensível;
- mais de cerca de 10 tasks, ou mais de uma fase de entrega;
- desfazer não é simples (reverter o deploy não resolve).

Se durante o planejamento uma dessas passar a valer, avisar e subir pro completo. Na dúvida entre os dois, leve, e a revisão da entrega cobre o resto. O responsável pelo plano pode trocar o modo.

O que o modo leve encurta:

- **Rajada:** dois exploradores (regras declaradas e onde esbarra) em vez de cinco.
- **Plano:** problema e por que agora, critério de sucesso, critérios de aceite e regras, regras do projeto, escopo e não-escopo, abordagem, teste e rollback. UX e fluxo só se a mudança aparece na tela, e aí mobile-first continua valendo.
- **Revisão:** regressão, onde esbarra em outras partes, segurança e lente de simplificação.
- **Desenho:** a 2b só confirma que o desenho existe e é citado nas tasks.
- **Tasks:** os 5 campos continuam. O mapa de modelos é dispensável quando um único executor faz tudo.

A aprovação do plano não encurta em nenhum modo.

---

## Etapa 1: Montar o plano

Com base na discussão que aconteceu antes (contexto do problema, decisões de base já tomadas), montar um plano de implementação.

**Postura:** pensar a fundo antes de qualquer código. Pode entregar plano bem-acabado, mas onde houve escolha entre caminhos ou incerteza, deixar explícito em vez de esconder atrás de decisão pronta. **Plano polido não é problema, plano que esconde as dúvidas é.**

### Rajada de exploração

Antes de escrever o plano, o líder levanta o terreno com exploradores em paralelo (agente `maestro:explorador`), uma pergunta por explorador, e lê os relatórios em vez de ler o repositório inteiro. As cinco perguntas padrão, o briefing e como consolidar estão em `referencias/exploradores.md`: abra antes de disparar. No modo leve, dois exploradores (regras declaradas e onde a mudança esbarra).

**Mobile:** pensar mobile-first. Planejar a tela mais apertada primeiro e deixar o desktop derivar disso, nunca o contrário. Mobile não é fase nem ajuste no fim: cada fase de entrega sai funcionando nas duas telas. Se o mobile forçar decisão diferente do desktop em algum ponto, apontar pro responsável pelo plano.

**UI:** antes de propor componente novo, verificar o que já existe no design system / biblioteca do projeto e reusar, inclusive componente de outra tela do produto com o mesmo papel: esse é reusado. Componente novo entra só sem equivalente, com o porquê.

**Regras do projeto:** antes de escrever o plano, levantar as regras que valem nesta feature (é a pergunta 1 da rajada), nesta ordem:

1. **Declaradas:** CLAUDE.md, AGENTS.md, REVIEW.md, DESIGN.md, `docs/`, pastas de rules (`.cursor/rules`, `.claude/rules`) e o que eles linkam, mais o que o CI e os hooks barram. Nem todo projeto tem todos: usar os que existirem.
2. **De fato:** sem regra escrita pro ponto, olhar como o projeto já faz duas ou três coisas parecidas (onde fica a lógica, como se nomeia, que componentes e tokens a tela usa, como se testa) e seguir isso.
3. **Boas práticas:** só onde nem a regra nem o padrão do código respondem. Entram como suposição registrada; se mudam algo visível ou estrutural (lib nova, padrão de pasta novo, componente fora do design system), entram nas decisões da aprovação do plano.

O plano traz um bloco **Regras do projeto** com as que tocam esta feature, numeradas (P1, P2…), cada uma com a fonte: o arquivo, ou "inferida de <arquivos>". Conflito entre o plano e uma regra do projeto: a regra ganha, a não ser que haja exceção escrita de quem o projeto diz que pode abrir.

**Onde o projeto difere do padrão do maestro** (testes, commit, PR, comentário no código), o plano traz uma tabela curta: o ponto, a regra do projeto, o padrão do maestro e qual vai valer. Ela aparece na aprovação do plano, pra o responsável poder ponderar.

**Testes.** São obrigatórios. Se o projeto declara como testa, vale a regra dele. Sem regra declarada, o padrão é um arquivo de teste pra cada arquivo de código com lógica (model, serviço, job, policy, controller, componente); view, migration e config não ganham arquivo próprio. Todo teste prova comportamento pela interface pública, com o resultado esperado vindo da regra e não recalculado com a mesma lógica do código. Nível e reuso seguem a seção Testes da skill `maestro:regras`: cada task diz em que nível prova cada critério e cada borda, e ponta a ponta só aparece onde a interface real é necessária.

**Níveis de teste do projeto.** O plano traz uma tabela curta que traduz os três níveis da skill `maestro:regras` (unidade, integração, ponta a ponta) pro projeto: a ferramenta e a pasta de cada nível, um exemplo existente e quanto custa um teste de cada, medido rodando esse exemplo. Os exploradores preenchem a partir da configuração de testes e da suíte; nível que o projeto não tem fica escrito como ausente. Executores, revisores e caçadores usam os nomes desta tabela.

> Por quê: "request spec" e "teste de sistema" são nomes do Rails. Em outra stack, sem a tradução, o executor chuta o nível.

> Por quê: em projeto sem regra escrita, o erro mais comum de agente é trazer o jeito "certo" de fora. O código fica bom sozinho e destoa do resto.

### Seções obrigatórias

1. **Problema e por que agora** — incluindo o que o usuário faz hoje (workaround atual), pra dar pra comparar a feature com o que já existe.
2. **Critério de sucesso**
   - Métrica de resultado com alvo, não de entrega ("lançamos" não é critério).
   - Onde ela é medida hoje. Se ainda não dá pra medir, a instrumentação vira task na etapa 3.
   - Quando e por quem ela é conferida depois do lançamento. O plano não volta pra cobrar essa conferência: a data e o responsável ficam registrados no plano pra orquestração devolver como pendência no fim da execução.
3. **Critérios de aceite e regras** — numerados (A1, A2…; R1, R2…) e separados da métrica de sucesso.
   - **Critério de aceite** é o que a feature faz e dá pra conferir no dia da entrega ("o usuário acha um rascunho sem categoria").
   - **Regra** é o que tem que valer sempre ou nunca pode acontecer ("categoria de outra área é recusada").
   - Cada um precisa ser verificável: vira linha da matriz de rastreio na orquestração, ligado a uma task e a um teste. A métrica diz se a feature valeu a pena; o critério de aceite diz se ela foi entregue.
4. **Escopo e não-escopo.**
5. **Abordagem e trade-offs** — mostrar as alternativas consideradas, incluindo as que mudam por causa de mobile. Alternativa descartada em silêncio é a origem dos piores retrabalhos.
6. **UX e fluxo**
   - Caminho do usuário pela feature.
   - Estados de cada tela: vazio, carregando, erro, sucesso.
   - Estado de erro: o que o usuário **faz pra sair dele**, não só como a tela aparece.
   - **Ciclo de vida no tempo:** o que acontece se o usuário abandona no meio e volta, volta amanhã, se o dado muda enquanto ele usa, se a sessão fica velha, se duas sessões mexem na mesma coisa. Estados de tela são fotografias; isso aqui é o filme.
   - Acessibilidade: teclado, leitor de tela, contraste, alvo de toque ~44px no mobile.
   - Como o layout muda entre mobile e desktop.
7. **Dependências e suposições não-validadas** — pra cada uma, dizer **como e quando validar**. Suposição sem plano de validação é disclaimer, não ação. Se dá pra testar com um experimento barato (script de 10 linhas contra a API real), esse experimento entra antes da fase 1. A infra de verificação local (rede, HTTPS, permissões de mídia do navegador, segundo aparelho) também é suposição: validar antes da fase cujo teste depende dela.
8. **Fases de entrega** — cada fase responsiva, funcionando nas duas telas. **Se existe integração externa, a fase 1 prova a integração contra o serviço real, não com dublê:** limites e formatos reais aparecem no dia zero. Se a prova real for adiada (sem credencial ou acesso), os dublês seguem o formato de produção quando houver referência, e as suposições que a prova confirmaria viram o **roteiro de homologação**, entregável obrigatório da execução. Cortar as fases já sabendo que cada uma vai ser quebrada em tasks na etapa 3. Fase é unidade de entrega, revisão e rollback, não de espera: task de uma fase que não depende da anterior pode correr antes, e a orquestração decide isso. O plano diz a estratégia de PR: um só no fim, com os commits organizados por fase (padrão), ou um por fase, quando a feature é grande demais pra uma pessoa revisar de uma vez ou quando uma fase já entrega valor sozinha.
9. **Teste e rollback por fase**
   - Como testar a fase. Se ela tem tela, isso inclui verificação em mobile e desktop.
   - **Jornadas ponta a ponta:** a lista, por nome, dos fluxos que precisam da interface real pra serem provados (script na tela, interação, fluxo entre telas, largura de tela), cada uma com a task dona. É o teto de testes ponta a ponta da feature: o resto se prova em integração ou unidade. Regra do projeto que pede mais (ponta a ponta pra toda tela, por exemplo) entra na tabela de diferenças com o número de testes e o tempo que ela acrescenta, pela tabela de níveis.
   - Fase com tela só fecha depois de **abrir o produto e usar** (navegador de verdade, celular também), além do CI verde.
   - Separar o uso que o agente consegue fazer sozinho (navegador, mobile e desktop) do uso que só pessoas conseguem (duas pessoas, dois aparelhos, celular de verdade, rede real). Feature de tempo real, mídia ou colaboração tem pelo menos um item do segundo tipo, que sai como pendência explícita no relatório da execução.
   - Como desfazer a fase se ela já estiver em produção e der problema.

10. **Casos de borda** — pra cada critério de aceite e cada regra, chamar a ferramenta Skill com `maestro:casos-de-borda` e percorrer as categorias. Cada caso sai com o comportamento esperado decidido e a prova (o teste e a task), numerado (B1, B2…) e como linha da matriz de rastreio. Comportamento que ninguém decidiu vai pra lista de decisões da aprovação.
11. **Estados compartilhados** — só pra entidade com ciclo de vida que duas ou mais tasks alteram (um registro que tem status, uma cópia local de algo que vive num sistema externo). Uma tabela por entidade: os estados, as transições, o que dispara cada uma e a task dona. Transição sem dono, ou com dois, é decisão do plano, não do executor.
   - Por quê: numa integração de mensagens (nov/2026), toda fase precisou de uma rodada de 16 a 19 correções, e quase tudo era estado entre tasks: o sync atropelando a edição local, a exclusão apagando o histórico que outra regra usava, a variável do modelo contra o mapeamento do canal.

Se alguma seção não se aplicar, dizer por que em vez de preencher na marra.

**No fim do plano:** listar os pontos onde a opinião do responsável pelo plano faz mais diferença antes de começar. Esses pontos entram, já com recomendação, na aprovação do plano. O que não for decidido ali vira decisão do líder durante a execução.

---

## Etapa 2: Revisar o plano com olhar crítico

Revisar o plano como se fosse outra pessoa avaliando. **Não defender o que foi escrito, procurar o que está fraco.**

O relatório "onde esbarra" da rajada é insumo da cobertura abaixo. Dúvida pontual de código ("quem mais chama isso?", "o que faz com o retorno?") se resolve soltando um explorador, não lendo o repositório no contexto de quem revisa.

### Cobertura

- Riscos de regressão, onde o que vamos editar esbarra em outras partes, pontos cegos.
- A experiência mobile está coberta em todas as fases, ou alguma virou desktop-first sem querer?
- Onde o plano fere uma regra do bloco **Regras do projeto** ou diverge dos padrões que já existem **neste codebase** (não "melhores práticas" genéricas). Regra declarada que o bloco esqueceu também é achado.
- Brechas de segurança (acesso a dado de outro usuário, injeção via conteúdo externo, dado sensível em log).
- **Lente de borda:** o que a tabela de casos de borda esqueceu. Num agente de contexto limpo (degrau menor, esforço alto; maior em feature de risco), com o plano e a skill `maestro:casos-de-borda`.
- **O que se aprova é o que se grava:** em todo fluxo com prévia, confirmação ou resumo antes de salvar, o plano garante que o salvo é igual ao mostrado (ordem, formatação, valores) e diz como isso vai ser testado.
- Todo critério de aceite e toda regra estão numerados e são verificáveis? **Regra com número** (teto, janela, limite, contagem) diz exatamente o que entra na conta e o que fica fora.
- **Contradições:** cada caso de borda conferido contra as regras, e cada regra contra as outras. Borda ou regra que contradiz outra é achado grave.
- **Estado compartilhado:** duas tasks mudando o mesmo estado sem a tabela da seção 11 dizer quem é dono de cada transição.
- **Lente de simplificação:** o que dá pra cortar do plano sem perder o critério de sucesso. Revisão que só adiciona empurra o escopo pra cima.
- Quais suposições do plano dá pra validar com experimento barato antes de codar.

### Formato dos achados

Cada achado sai com:

- **Gravidade:** grave / médio / menor.
- **Destino:** corrige no plano agora / decisão do responsável (aprovação do plano) / vira task rastreável na etapa 3 / risco aceito (registrado).

Lista plana onde IDOR e nome de variável ocupam o mesmo nível é inventário, não decisão.

### Fechamento

Separar os achados graves em dois tipos:

- **Grave que corrige** (erro, omissão, brecha, com uma correção óbvia que não muda nenhuma decisão do plano): aplicar direto e mostrar o diff.
- **Grave que muda uma decisão** (abordagem, escopo, critério de sucesso, decisão de UX): não aplicar. Vai pra lista de decisões da aprovação do plano, com as opções, o que cada uma custa e uma recomendação. Se a revisão roda com o plano já aprovado, vale a regra de decidir e registrar: segunda opinião de contexto limpo, o líder decide e registra.

Na dúvida entre os dois tipos, tratar como decisão. Os achados que viraram "task rastreável" ficam listados pra etapa 3 consumir.

### Quem revisa

A revisão roda em agentes de contexto limpo (um geral no degrau maior e o da lente de borda), só com o plano: quem escreveu tem os mesmos pontos cegos do plano.

---

## Etapa 2b: Desenho

Texto não pega hierarquia visual errada, componente que já existe com outra cara nem a sensação de "isto não parece o produto". Pra isso, o plano tem um desenho aprovado antes das tasks.

**Primeiro, descobrir se o desenho já existe.** Muitas vezes o responsável já desenhou antes de pedir: print, Figma, rascunho, canvas, descrição detalhada na conversa. Procurar no contexto da conversa e nos anexos.

- **Existe:** ele é a referência. Completar só o que falta (estados de vazio e erro, versão de celular ou de desktop) e perguntar se essas lacunas mudam alguma coisa. Não redesenhar o que já foi decidido.
- **Não está claro se existe:** perguntar antes de desenhar, numa pergunta fechada ("Já tem desenho dessa tela, ou faço as pranchas?").
- **Não existe:** fazer as pranchas.

**Quando precisa de prancha:** fase com tela nova ou com mudança de hierarquia ou de layout. Ajuste dentro de um padrão que já existe na tela não precisa.

**Como são as pranchas**

- Celular primeiro e desktop derivado.
- Uma decisão por prancha, com o antes (captura da tela atual) quando é mudança.
- Reusam os componentes do design system do projeto; componente novo aparece na prancha com a justificativa.
- Pergunta de desenho com mais de uma resposta razoável: no máximo três por prancha, cada uma com a recomendação.
- Sem ferramenta de desenho (canvas, Figma), a prancha pode ser uma página HTML estática feita com os tokens e componentes do projeto, guardada junto do plano. O que importa é ser visual e comparável com a tela pronta: mesma largura (375 px e desktop) e mesmos componentes.

**Quem aprova:** depende da resposta da etapa 0. Se o responsável quis aprovar antes, as pranchas vão pra ele assim que ficam prontas, e só as tasks de tela esperam; o resto segue. Se não, o líder aprova, registra e segue, e o responsável corrige na homologação.

As tasks da etapa 3 citam a prancha (ou o desenho do responsável) que implementam, e a verificação de navegador compara a tela com ela.

---

## Etapa 3: Tasks e mapa de modelos

Quebrar cada fase do plano em tasks. Os achados "vira task" das etapas anteriores entram aqui como tasks próprias, com definição de pronto própria. Correção importante diluída em parágrafo reescrito é correção que se perde.

### Campos de cada task

1. **Contexto** — por que existe.
2. **Escopo** — o que entra, o que fica de fora, as regras do projeto que tocam nela (P1, P2…) e o **território**: os arquivos que ela cria e edita, marcando os quentes. É o que deixa a orquestração saber o que corre junto.
3. **Definição de pronto** — **verificável mecanicamente pelo agente executor**: teste passa, comando retorna X, endpoint responde 403 pra ID de outra sessão. "Está bom" não é pronto. Se a definição de pronto não é verificável sem o responsável pelo plano, ou a task está mal cortada, ou ela é decisão do responsável. Decidir qual dos dois. Quando existe um conserto plausível e errado, a definição de pronto nomeia esse conserto e exige um teste que o reprove ("teste que reprova o conserto errado", ex.: "ver a mensagem tira a menção da lista", quando a regra é que ver não resolve). Esse teste não pode ser reescrito pra caber na implementação. A definição de pronto também lista os casos de borda da task (B1, B2… e os que o executor achar ao começar) e o nível de cada prova; borda que não depende da interface real se prova em integração ou unidade, e a task que tem ponta a ponta diz qual jornada da lista da seção 9 ele cobre.
4. **Depende de** — quais tasks precisam existir antes. É o que permite ao orquestrador paralelizar com segurança em vez de inferir dependências ou rodar tudo em série.
5. **Verificação** — como e por quem essa task será verificada: teste automatizado / API real / navegador (mobile e desktop) / opinião do responsável pelo plano. Isso transforma "abrir o browser no fim da fase" de disciplina em passo do plano que o orquestrador executa ou escala.

### Mapa de modelo e esforço

O líder define o mapa sem perguntar (regras e tabela de degraus na skill `maestro:regras`). Quem orquestra e quem executa podem ser de famílias diferentes; o mapa é sobre quem executa. O explorador não é task e não entra no mapa.

O mapa é uma tabela: **task → modelo → esforço**, com o nome real do modelo. Toda task sai com os dois, modelo e nível de esforço. O plano propõe o mapa; a orquestração fecha a atribuição task a task, confirmando ou trocando com uma linha de justificativa.

A heurística (o critério é quanto custa errar, não quão difícil é) e o modelo de cada agente que confere estão na skill `maestro:regras`, no arquivo `modelos.md`.

### Saída da etapa 3

O plano final, com tasks e mapa, é o artefato que a implementação recebe. Conferir antes de entregar:

- [ ] Toda task tem os 5 campos e o território; os arquivos quentes estão marcados.
- [ ] Toda linha A, R, P e B, e a do desenho, tem task e verificação na matriz.
- [ ] As afirmações em que o plano se apoia têm `caminho:linha` conferido por quem conduz.
- [ ] Os achados da revisão viraram correção no plano, task ou decisão da aprovação.
- [ ] Integração externa é provada contra o serviço real na fase 1, ou o adiamento está registrado com o roteiro de homologação previsto.
- [ ] Toda task tem família, modelo e esforço no mapa.
- [ ] Toda fase com tela tem desenho combinado e verificação de navegador no celular e no desktop.
- [ ] Toda entidade com estado que duas tasks alteram tem a tabela de estados.
- [ ] O critério de sucesso tem métrica, alvo, data e quem confere; instrumentação nova é task.
- [ ] O uso que só pessoas conseguem fazer está listado como pendência.
- [ ] A tabela de diferenças com as regras do projeto e a estratégia de PR estão escritas.

---

## Aprovação do plano

**Parar aqui e pedir, uma vez só.** É o único momento em que o responsável aprova antes do desenvolvimento. Apresentar, em linguagem de produto:

- o plano em resumo: o que cada fase entrega, uma linha por task, sem jargão;
- as **decisões pendentes, em rodada única**: todas de uma vez, numeradas, cada uma com a recomendação, escritas de modo que "sim" aceita a recomendação (os graves que mudam decisão, os pontos de opinião, as boas práticas que mudam algo visível, os comportamentos de borda sem dono);
- o desenho, se ele pediu pra aprovar antes e ainda não aprovou;
- a tabela de diferenças com as regras do projeto e a estratégia de PR;
- as jornadas ponta a ponta, em uma linha cada, com o custo estimado pela tabela de níveis, pra ele ficar visível antes de rodar;
- o alcance da aprovação, sem ambiguidade: "aprovando, eu desenvolvo tudo sozinho, decido o que aparecer e registro; paro antes de publicar".

É aqui que o responsável passa o checklist de negócio dele (custo, dado sensível, consistência com o que vive em outro lugar, o que o cliente vai perguntar). Esse checklist é conhecimento dele e não mora no maestro; o que sair dele entra no formato da etapa 2 (gravidade e destino).

O detalhe técnico (arquivos, dependências, mapa de modelos) fica no plano, não na conversa. O que não for decidido aqui vira decisão do líder durante a execução, e isso é dito ao apresentar.

**Passagem.** Aprovado, a próxima etapa é a execução. Dentro do ciclo completo, siga chamando a ferramenta Skill com `maestro:3-implementar-plano`. Chamada sozinha, esta skill termina aqui: entregue o plano e diga ao responsável que a execução começa com `/maestro:3-implementar-plano`.

## Está funcionando se

- A aprovação do plano chegou com todas as decisões numa rodada só, e o responsável não foi chamado de novo antes da execução.
- Toda linha da matriz (A, R, P, B e desenho) tem task e prova.
- As afirmações que decidem o desenho têm `caminho:linha` conferido pelo líder.
- Nenhuma task de tela começou sem o desenho combinado na etapa 0.
- As correções da revisão de fase vieram de implementação, não de regra ou estado que o plano deixou ambíguo.
