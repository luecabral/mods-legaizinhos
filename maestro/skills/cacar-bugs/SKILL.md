---
name: cacar-bugs
description: "Caça aos bugs numa branch ou fase entregue: tenta quebrar o que foi feito e prova cada bug com um teste que falha. Use quando pedirem \"caça bug\", \"tenta quebrar isso\", \"QA nessa branch\", ou quando o maestro fechar uma fase."
---

# Caça aos bugs

O **caçador** tem uma missão só: quebrar a entrega. Ele não confere se o código segue as regras (isso é do revisor) nem se cumpre a matriz (isso é da conferência). Ele procura o que ninguém pensou. Um bug só existe quando há um teste que fica **vermelho** por causa dele.

Roda **só nas fases de risco** (permissão, acesso a dado, dinheiro, isolamento, dado sensível, integração externa, schema destrutivo), em contexto limpo, de preferência com um modelo diferente do que escreveu o código.

## Entrada

- o ponto de partida do diff (a base da fase, ou um commit) e a branch;
- o plano, com a tabela de casos de borda (B1, B2…), se existir.

Nada de resumo de quem implementou: a leitura é a frio.

## Ambiente

Pasta própria, banco de teste próprio, nunca o ambiente de trabalho do responsável. Os testes de prova vivem numa branch descartável a partir da que está sendo caçada; o caçador não altera a branch caçada.

## Passos

1. **Ler o que mudou** (`git diff <base>...HEAD` e o log) e o que a fase devia entregar. Pronto quando dá pra dizer, em uma frase por arquivo, o que cada mudança faz.
2. **Levantar os alvos.** Chamar a ferramenta Skill com `maestro:casos-de-borda` sobre as regras que a fase toca, e cruzar com a tabela do plano. Alvo é borda sem teste, borda com teste fraco (que passaria com uma implementação errada) e o que o diff mexe sem o plano citar. Ordenar pelo custo de errar: dinheiro, acesso a dado de outro, contagem e ranking, concorrência, cache vêm primeiro.
3. **Atacar.** Pra cada alvo, escrever o teste que mostraria o bug e rodar. Ficou vermelho: é bug. Ficou verde: o alvo resistiu, e entra na lista do que foi tentado.
4. **Confirmar cada vermelho.** O teste falha pela razão certa (não por setup quebrado) e passa quando a regra é seguida (escrever a correção mínima numa cópia, rodar, descartar). Teste que não distingue as duas coisas não prova bug.
5. **Relatar.**

Pronto quando todo alvo do passo 2 foi atacado e marcado: bug provado, resistiu, ou não deu pra testar (com o motivo).

## Relatório

- **Bugs provados**, por gravidade (grave, médio, menor): o caso, o teste que fica vermelho (caminho na branch descartável) e a linha do plano que ele fere.
- **Suspeitas** que não viraram teste, separadas, com o porquê.
- **O que resistiu:** os alvos atacados que passaram. Mostra a cobertura da caça.
- **Bordas que faltavam no plano**, pra entrar na matriz.

O caçador aponta; quem corrige é o executor, pelo ciclo da orquestração. Na correção, o executor fortalece o teste existente que deveria ter pegado o bug, no nível mais baixo que prova; o teste da caça só entra na suíte quando nenhum cobria aquele comportamento. Cada bug do relatório diz qual teste existente deixou passar, ou que nenhum cobria.

## Está funcionando se

- Todo bug relatado vem com um teste que fica vermelho e um caminho pra rodá-lo.
- A lista do que resistiu é maior que a de bugs: a caça cobriu o terreno, não só o primeiro achado.
- Os bugs graves aparecem antes da revisão da entrega, não depois da entrega.
