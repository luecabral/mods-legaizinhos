---
name: ciclo-completo
description: "Ciclo completo de uma feature com agentes: encadeia elaborar a solução, planejar, implementar o plano e revisar a entrega, e para antes de publicar."
disable-model-invocation: true
---

# Ciclo completo

Encadeia as etapas do maestro, uma depois da outra, sem esperar pedido entre elas. Cada etapa é uma skill própria, que também pode ser chamada sozinha; aqui elas rodam em sequência.

Antes de começar, chame a ferramenta Skill com `maestro:regras`.

## Etapas

| # | Etapa | Entra quando | Chame a ferramenta Skill com |
| --- | --- | --- | --- |
| 1 | Elaborar a solução | a ideia ainda não tem desenho de solução | `maestro:1-elaborar-solucao` |
| 2 | Planejar | a solução está clara | `maestro:2-planejar` |
| 3 | Implementar o plano | o plano foi aprovado | `maestro:3-implementar-plano` |
| 4 | Revisar a entrega | a última fase fechou | `maestro:4-revisar-entrega` (a etapa de implementação já dispara) |

Comece pela primeira etapa que ainda falta: feature já discutida entra direto no plano; plano já aprovado entra direto na execução. Uma chamada da ferramenta Skill por etapa, no momento em que ela começa.

Cada skill de etapa termina dizendo qual é a próxima. Dentro deste ciclo, siga pra ela sem perguntar, até a revisão da entrega. O responsável fala duas vezes no caminho: na pergunta do desenho e na aprovação do plano.

## Fim do ciclo

O ciclo termina com tudo commitado na branch local, revisado, e o relatório final entregue. A homologação e a publicação são do responsável: o relatório diz a ele pra rodar `/maestro:5-publicar`.

## Entre uma etapa e outra

O que passa de uma etapa pra outra são arquivos (plano, matriz, decisões, relatório). Na fronteira, se a sessão está longa (perto de 150 mil tokens) ou a próxima etapa não precisa do raciocínio da anterior palavra por palavra, a próxima começa numa sessão nova, a partir dos arquivos. Do plano pra execução, continue na mesma sessão enquanto houver folga: a execução usa o raciocínio do plano.

## Está funcionando se

- O responsável foi chamado na pergunta do desenho e na aprovação do plano, e voltou só pra homologar, fora as pausas de frente que eram dele.
- Cada etapa começou carregando a skill dela.
- O relatório abre com as decisões que o líder tomou, cada uma com como desfazer.
