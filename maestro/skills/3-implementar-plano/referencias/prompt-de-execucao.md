# Prompt de execução

Modelo da etapa 3 da skill `maestro:3-implementar-plano`. O prompt funciona sozinho: quem conduz pode estar em outra ferramenta ou outro modelo, sem o maestro instalado.

```markdown
# Execução: <feature>

## Objetivo
<uma frase> · Plano: <link ou colado abaixo> · Documento de execução: <link ou colado abaixo>

## Decisões já tomadas
- <ponto>: <decisão> (<fonte da decisão>)
- <ponto que só o responsável decide>: <LINK_DECISAO>, pause esta frente quando chegar aqui e siga com o resto

## Pode e não pode
- Pode: <ex.: commit local nas branches abaixo>
- Não pode: <push, abrir PR, comandos proibidos do repositório>
- Regras do repositório (operação): <lista da etapa 0, escrita aqui>

## Regras do projeto
- P1: <regra> (<fonte: arquivo ou "inferida de ...">)
- P2: ...

## Onde trabalhar
| Executor | Worktree | Branch | Banco | Porta |

## Agenda
<do documento de execução: cada task com modelo, esforço, território e, se espera, o motivo>

## Como conduzir
<o ciclo da etapa 4, por fase>

## Quando pausar uma frente
<a lista da etapa 1, seção 9>

## Relatório final
Publique junto do plano (<onde o plano mora>), no formato da etapa 5. O .context/ do workspace é só cópia de trabalho.
```
