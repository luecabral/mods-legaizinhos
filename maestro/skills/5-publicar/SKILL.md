---
name: 5-publicar
description: "Homologação, bloco de ajustes e publicação (push, PR, merge e deploy) de uma entrega do maestro. Só roda quando o responsável chama."
disable-model-invocation: true
---

# Homologação e publicação

Começa com a entrega conferida e tudo commitado na branch local. Três partes: o responsável homologa, pede ajustes se precisar, e manda publicar. **Nada daqui roda sem ele.**

**Responsável** é quem pediu a feature; **líder** é esta sessão. Valem aqui as regras do ciclo: toda decisão citada tem fonte; as proteções do projeto (hook, CI, revisão) ficam ligadas; o que não foi verificado aparece escrito como não verificado; o ambiente de trabalho do responsável fica intocado.

---

## 1. Homologação

Junto do relatório final, entregar um **roteiro de homologação** que alguém que não programa consegue seguir:

- cada fluxo afetado, o feliz e os alternativos (erro, vazio, cancelamento): o que abrir, o que clicar, o resultado exato esperado;
- a checagem dos fluxos vizinhos, que não podem ter mudado;
- onde ver: o endereço do ambiente, e a confirmação de que a versão no ar é o topo da branch conferida;
- o que só pessoas conseguem testar (dois aparelhos, celular de verdade, rede real), marcado como pendência.

Perguntar, uma vez: "Está tudo local, nada foi publicado. Achou o que ajustar? Me manda a lista. Se estiver bom, eu publico."

## 2. Bloco de ajustes

Quando o responsável volta com pedidos depois de usar o produto. Ajuste único e pequeno: corrigir direto, provar e commitar. Vários: seguir o bloco.

**Triagem, antes de mexer.** Juntar os pedidos que são a mesma coisa e classificar cada um:

| Tipo | O que é | Pra onde vai |
| --- | --- | --- |
| Ajuste | texto, estilo, detalhe que não muda comportamento | task, no ciclo da orquestração |
| Bug | o comportamento existe e está errado | task: reproduzir primeiro, corrigir a causa, fortalecer o teste que deveria ter pegado (ou criar um, se nenhum cobria) |
| Comportamento novo | a feature ganha algo que não tinha | task com os cinco campos, teste antes, linha nova na matriz |
| Mudança de regra ou de escopo | contradiz ou amplia o que o plano aprovado diz | **volta pro plano**: atualiza a regra, a matriz e os docs, passa pela revisão do que mudou, e só então vira task |
| Remendo | o pedido conserta o sintoma de um problema de desenho | não corrigir calado: dizer qual é a correção de raiz e deixar o responsável escolher |

> Por quê: numa feature, quatro tasks vieram depois do "terminei". Uma delas mudava uma regra do plano e correu como task avulsa, sem voltar pra matriz.

**Execução.** Pedidos em arquivos diferentes correm em paralelo; no mesmo arquivo, em série. Cada pedido segue o mesmo ciclo da execução: um agente `maestro:executor` (ou `executor-alto`, se for caro de errar) implementa com teste vermelho antes do código; o líder confere rodando a definição de pronto e a prova dos testes; só então o commit entra na branch da feature. Com vários pedidos, um agente `maestro:cacador` olha o conjunto do que mudou. Linha da matriz que mudou é reconferida por um agente `maestro:revisor-de-entrega` do eixo do plano, só nela e no que a correção pode ter mexido.

**Fechamento honesto:** o que entrou, o que não deu e por quê. Nenhum pedido some em silêncio. Depois, de novo: "manda mais uma lista, ou publico?".

## 3. Publicar

**Só por ordem do responsável, depois da homologação.** Nenhuma aprovação anterior cobre publicar, e nenhuma delegação também.

### Regras do projeto primeiro

Antes de qualquer comando, levantar como o projeto publica: regra de PR no AGENTS.md ou nas rules, template de PR, skill própria do projeto pra commit ou PR, o que o CI e os hooks exigem, se PR fora de draft entra no ar sozinho.

Onde a regra do projeto difere do padrão abaixo, **mostrar a diferença ponto a ponto** (o ponto, a regra do projeto, o padrão do maestro) e dizer qual vai valer. A do projeto vence, a não ser que o responsável diga o contrário. Se o projeto ou o time tem skill própria de commit, PR ou deploy, usar a dela e mostrar onde ela difere do padrão abaixo.

### Padrão, na ordem

1. **Árvore limpa** e commits novos na branch. Em `main`, ou sem commits novos: avisar e parar.
2. **Histórico em ordem de leitura**, só se a branch ainda não foi publicada. Reagrupar os commits por fase da entrega, na ordem em que a feature se constrói; correção de algo que só existe nesta branch entra no commit que ela conserta. Sempre com uma tag de backup antes e a prova depois: `git diff <tag> HEAD` vazio. Qualquer diferença: voltar pra tag e publicar o histórico original. Branch já publicada com PR aberto: perguntar antes.
3. **Atualizar com a main** (`fetch` e `rebase`). Conflito mecânico se resolve e se relata em uma linha; conflito de conteúdo real para e pede.
4. **Push** da branch.
5. **PR**, seguindo a estratégia que o plano aprovou. Padrão: **um PR só**, em **draft**, com cada fase como seção da descrição. Se a branch já tem PR, atualizar o que existe; nunca abrir um segundo.
6. **Descrição do PR:**
   - **Resumo** com a menor visão que deixa a mudança clara (pseudocódigo, árvore de componentes, diagrama, diff curto), uma seção por fase.
   - **Prova de que funciona**, antes e depois: captura de tela vale mais que log de execução, que vale mais que descrição.
   - **Perigo do merge:** se a mudança é reversível (porta de duas vias) ou não (porta de uma via, como migração que apaga dado), e o tamanho do estrago se der errado.
   - O que foi verificado e o que não foi; decisões relevantes e alternativas descartadas.
   - Variáveis de ambiente e serviços novos, em seção própria.
   - O que homologar.
7. **CI.** Vermelho bloqueia: ler o log, corrigir a causa, e só seguir com tudo verde.
8. **Merge:** perguntar. Antes, conferir se a main andou; se andou, atualizar e esperar o CI de novo.
9. **Deploy:** perguntar. Antes: as variáveis de ambiente novas existem em produção; se há mudança de banco que pode perder dado, backup de produção feito e conferido imediatamente antes. Backup impossível: parar.

### Travas

- Push só na branch da feature; reescrita de histórico já publicado só com `--force-with-lease`.
- Commits novos, com hook ligado; a branch continua existindo depois do merge.
- PR sempre em draft onde o repositório faz merge ou deploy sozinho; sair do draft é do responsável.
- Merge e deploy pedem confirmação, cada um, toda vez.
- CI vermelho se resolve pela causa, com o CI ligado.
- Segredo, token e credencial: quem digita é o responsável.

## 4. Depois de publicar

- **Métrica de sucesso.** O plano diz a métrica, o alvo, a data e quem confere. Registrar a pendência onde o time acompanha trabalho (issue com data, ou lembrete agendado, se a ferramenta permitir), pra conferência não depender de alguém lembrar.
- **Retrospectiva e calibração.** O que apareceu depois do "terminei" e o que cada modelo acertou ou errou vão pro relatório. O que se repetir entre features vira edição do maestro na próxima versão.
- **Limpeza.** Worktree integrado é worktree removido; a branch fica.

## Está funcionando se

- Nada saiu da máquina antes de o responsável mandar publicar.
- Todo pedido de ajuste foi classificado, e mudança de regra voltou pro plano antes de virar task.
- O PR mostra prova antes e depois e o perigo do merge.
- Merge e deploy tiveram, cada um, a sua confirmação.
