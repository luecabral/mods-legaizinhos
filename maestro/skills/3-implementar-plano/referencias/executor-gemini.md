# Executor Gemini

Referência da skill `maestro:3-implementar-plano` pra quando o mapa de modelos manda uma task pro Gemini. O líder continua Claude, e quem revisa, caça e confere também: execução de uma família com conferência de outra é o arranjo mais forte que já rodou.

## Quando usar

- A cota do Claude está apertada, ou o responsável pediu Gemini.
- **Sempre com ok ou orçamento escrito do responsável:** roda por API cobrada por uso, então é gasto de dinheiro (ex.: "Gemini até US$ 20 nesta feature"). O líder soma o custo que cada executor devolve e pausa as tasks Gemini se o orçamento acabar.
- Precisa do OpenCode instalado e com o Google autenticado. Sem isso, a task volta pro executor Claude e o relatório registra.

## Degraus

| Degrau | Modelo no OpenCode | Esforço |
| --- | --- | --- |
| menor | `google/gemini-3.8-flash` | `#low`, `#medium` ou `#high` |
| maior | `google/gemini-4-argon` | `#low`, `#medium` ou `#high` |

Calibração (indício, uma feature): o Flash passou de primeira em 6 de 8 tasks, o Argon em 10 de 11; o Argon leva cerca de 1,5 vez mais tempo por ação. Migration e models com contrato pronto couberam no Flash em esforço alto; tela com cache ou estado compartilhado pediu Argon alto; docs pedem Flash médio, com ordem de conferir cada nome no código.

## Como despachar

Pelo agente `maestro:executor-gemini`, uma ponte no degrau de exploração que roda o OpenCode no worktree dele, roda os comandos de prova, commita na própria branch e devolve a evidência com o custo. A ponte não julga: **o líder confere cada task Gemini** como confere as do Claude, rodando ele mesmo a definição de pronto e a prova dos testes antes de integrar, e o revisor e o caçador da fase julgam a qualidade. O pedido leva:

- a task e os caminhos do plano e das notas dos exploradores;
- o modelo com o esforço (`google/gemini-4-argon#high`);
- a branch de integração;
- as regras de operação do projeto;
- o ok ou o saldo do orçamento.

## Briefing pro Gemini

O Gemini não carrega o CLAUDE.md nem as skills, então a ponte escreve tudo por extenso. O modelo do briefing mora no próprio agente `maestro:executor-gemini`, que é quem o usa; o pedido do líder só precisa trazer o conteúdo (a task, as bordas, o território, as regras).

## Explorador Gemini

O mesmo caminho serve pro fallback do explorador, com o agente só de leitura do OpenCode (`--agent plan`). O líder manda no pedido a pergunta e o mapa de pastas, como faria pro explorador do Claude. A ponte devolve o relatório em vez de commitar.
