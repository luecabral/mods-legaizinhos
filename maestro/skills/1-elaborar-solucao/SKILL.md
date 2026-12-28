---
name: 1-elaborar-solucao
description: "Elaboração da solução de uma feature: da ideia vaga à solução escolhida, com pesquisa, decisões de base, riscos e alternativas, antes de existir plano. Use quando pedirem pra elaborar, descobrir, explorar ou desenhar a solução de uma feature, ou perguntarem como fazer algo que ainda não tem solução definida."
---

# Elaborar a solução

Antes de começar, chame a ferramenta Skill com `maestro:regras` (termos, princípios, modelos e quando falar com o responsável).


Da ideia ao desenho da solução, antes de existir plano. É a etapa em que o responsável mais participa: o que não for decidido aqui ou na aprovação do plano vira decisão do líder durante a execução. Nenhum código nesta etapa. As pesquisas e as lentes de alternativas rodam pelo agente `maestro:explorador`.

**Quando pular:**

- a feature já foi discutida e a solução está clara → skill `maestro:2-planejar`;
- é bug em algo que existe → investigar e corrigir, sem este fluxo;
- é mudança pontual e trivial → fazer direto.

**Projeto sem contexto escrito.** Se o repositório não tem AGENTS.md, CLAUDE.md ou README dizendo como sobe, como testa e quais são as convenções, oferecer criar um antes de desenhar. Esse contexto alimenta todas as etapas seguintes.

---

## 1. Como o mundo já resolveu

Antes de opinar sobre como construir, levantar em paralelo, com exploradores (subagentes só de leitura, um por frente):

- **Padrão de mercado:** como esse tipo de feature costuma ser resolvido, e por que virou padrão.
- **Onde costuma dar errado:** o que quebra em produção, armadilha conhecida.
- **O que dá pra reaproveitar:** biblioteca, projeto aberto ou padrão de modelagem, e o que não serve.

Conferir cada afirmação contra a fonte e descartar o que não se confirma; citar de onde veio cada conclusão. Entregar só o que muda a decisão. Feature sem paralelo (regra de negócio interna, integração própria): dizer isso em uma linha e pular.

Se a feature tem paralelo em produto conhecido, perguntar se o responsável tem uma referência (um produto, uma tela, um print) e usá-la como âncora dos fluxos.

## 2. Entender o problema

Mapear suposições escondidas antes de perguntar. Perguntar **uma coisa por vez**, em ordem de dependência, sempre com uma resposta recomendada. Foco: o quê, pra quem, o que o usuário faz hoje, critério de sucesso, restrições, casos de borda, o que mais é afetado.

## 3. Decisões de base

Fechar o que condiciona o resto, cada item como decisão com recomendação:

- **Regras de negócio.** É o terreno do responsável: levantar todas, inclusive as que ele não disse mas o problema implica.
- **Stack.** Recomendar o que o projeto já usa; dependência nova exige justificativa.
- **Arquitetura.** Onde a feature mora e como conversa com o que existe.
- **Dados.** O que é guardado, em que forma, o que é derivado. Mudança que pode perder dado aparece aqui, não no deploy.

Stack, arquitetura e dados são técnicos: apresentar a recomendação pelo efeito no produto (custo, prazo, limite futuro). Se o responsável não tem preferência, o líder decide e registra. Regra de negócio é sempre dele.

## 4. O que pode dar errado (se toca acesso, dado sensível, dinheiro ou integração externa)

- **O que proteger:** quais dados são sensíveis, se há dinheiro envolvido.
- **Quem ataca:** usuário logado mal-intencionado, alguém de fora, robô, alguém de dentro.
- **Por onde**, explicando cada um em linguagem simples: acesso ao dado de outro usuário trocando o id (IDOR), injeção em consulta, script no navegador de outra pessoa (XSS), ação forjada (CSRF), duas operações ao mesmo tempo (race condition), upload malicioso, força bruta, injeção de instrução em IA, servidor forçado a chamar endereço interno (SSRF), endpoint que não confere permissão.

Classificar por probabilidade e impacto. **Todo risco alto vira task própria no plano** e linha de regra na matriz.

## 5. Alternativas

Não ancorar na primeira ideia. Em feature não trivial, disparar em paralelo três subagentes só de leitura, cada um com uma lente e o mesmo briefing:

1. a solução mais simples, com menor superfície;
2. a mais robusta e segura;
3. a mais rápida de entregar.

Cada um devolve abordagem, vantagem, risco principal e custo. O líder descarta a que deixa risco alto sem cobertura, recomenda uma e diz o que vale aproveitar das outras. O responsável escolhe.

## 6. Desenho da solução

Com a abordagem escolhida, descrever de uma vez como a feature vai se comportar:

- o que é criado e o que muda (telas, endpoints, dados);
- o caminho do usuário, passo a passo: o feliz e os alternativos (erro, vazio, cancelamento);
- o que acontece em cada ação (carregando, sucesso, erro);
- as regras de negócio, todas;
- o que fica fora do escopo.

## Saída e passagem

Um resumo do que foi decidido: problema, solução escolhida e alternativas descartadas, referência, escopo e não-escopo, fluxos, regras de negócio, critério de sucesso, riscos. Fica como arquivo junto de onde o plano vai morar.

Perguntar uma vez: "Solução definida. Sigo pro plano?". Com o sim, a próxima etapa é o plano: dentro do ciclo completo, siga chamando a ferramenta Skill com `maestro:2-planejar`; chamada sozinha, esta skill termina aqui e diz isso ao responsável. A descoberta já responde parte das seções do plano (problema, abordagem, UX); o plano parte dela, sem refazer.

## Está funcionando se

- Cada afirmação da pesquisa tem fonte, e o que não se confirmou foi descartado.
- As perguntas chegaram uma por vez, cada uma com a resposta recomendada.
- Todo risco alto virou candidato a task.
- O resumo final responde às seções de problema, abordagem e UX do plano, que parte dele sem refazer.
