# Calibração dos modelos

O que as execuções já mostraram sobre cada modelo e esforço. Serve pra montar o mapa de modelos com dado, não com palpite. O registro por task de cada feature fica no relatório final dela; aqui entra só o consolidado, atualizado a cada versão do maestro.

> O dado mais recente vem de um projeto real (nov/2026): 11 bugs reais achados na revisão e na caça da fase 1, mas a suíte foi de 2.520 pra 3.284 testes (391 → 490 s), a reconferência levou horas e os subagentes caíram. Daí o executor em esforço médio, o caçador só em fase de risco e a reconferência leve.

**Como ler:** "confirmado" é padrão visto em mais de uma feature; "indício" veio de uma só e ainda não é regra.

## Exploradores (só leitura)

Backtest de nov/2026 em duas features já entregues (projetos A e B), cinco perguntas por modelo, nota de 0 a 3 por pergunta conferida contra o que o time implementou. Uma execução por célula e um avaliador só: dá direção, não variância.

| Modelo | Nota | Tempo médio | Buscas por pergunta |
| --- | --- | --- | --- |
| Claude, degrau de exploração (Haiku) | 30/30 | 98 s | 19 |
| Gemini 3.8 Flash | 30/30 | 165 s | 31 |
| Claude, degrau menor (Sonnet) | 27/30 | 43 s | 10 |
| Gemini 4 Argon (só a 1ª feature) | 15/15 | 237 s | 40 |
| Gemini 3.5 Flash-Lite (só a 1ª feature) | 5/15 | 21 s | 12 |

- **Confirmado:** o degrau de exploração do Claude basta pra exploração, e foi o que mais trouxe risco fora do gabarito.
- **Confirmado:** a confiança que o explorador declara não diz nada. Respostas erradas vieram com "alta".
- **Indício:** o erro do degrau menor foi de amplitude (não olhou `engines/`), no repositório com código espalhado. Daí o mapa de onde o código mora no briefing.
- **Reprovado:** Flash-Lite, que errou as perguntas que decidem o desenho.

## Executores

Feature 1 (nov/2026): Claude orquestrando, Gemini executando, 19 tasks e 4 blocos de correção. Uma feature, então tudo abaixo é **indício**.

| Modelo | Tasks | Aprovadas na 1ª entrega | Ritmo |
| --- | --- | --- | --- |
| Gemini 3.8 Flash | 8 | 6 | ~15 s por ação |
| Gemini 4 Argon | 11 + 4 correções | 10 | ~22 s por ação |

- Migration e models com contrato pronto couberam no degrau menor em esforço alto.
- Tela com cache ou estado compartilhado pediu o degrau maior em esforço alto; os erros só apareceram na revisão de fase. O enunciado deve citar o fragmento de cache.
- Docs em esforço baixo inventou nome de classe: esforço médio, com a ordem de conferir cada nome com busca no código.
- Teste de sistema veio com um caso só em duas tasks. A lição da feature 2 mudou a correção: o enunciado diz o nível de cada borda, e o teste de sistema cobre só a jornada.

### Feature 2: integração de mensagens (nov/2026)

Claude executando e conferindo, 26 tasks, até 5 executores em paralelo, plano com 26 regras e 65 casos de borda. Uma feature, então tudo abaixo é **indício**.

| Modelo · esforço | Tasks | Passaram direto da revisão de fase | Rodadas em média |
| --- | --- | --- | --- |
| Opus · alto | 9 | 0 | 1 |
| Sonnet · alto | 7 | 3 | 0,6 |
| Sonnet · médio | 4 | 0 | 1,25 |

- O que mais voltou foi **modelagem entre tasks** (sync contra edição local, exclusão contra histórico, variável contra mapeamento), não implementação. Opus alto não evitou isso: o gargalo foi o plano, e daí a tabela de estados compartilhados.
- Task que integra estado com sistema externo (sync, webhook) pediu degrau maior com esforço alto; em médio voltou por erro de modelagem.
- Três tasks de tela mediram 500 px achando que mediam 375: o navegador sem tela não encolhe a janela abaixo disso. O pedido de tela emula o dispositivo.
- Regra ambígua no plano (o que conta pra pausa automática) fez uma task voltar duas vezes.
- **Suíte inchada (medido pelo time depois do merge):** 1.480 exemplos, cerca de 300 repetidos ou desnecessários. Dos 114 testes de sistema (o ponta a ponta do Rails), só 63 precisavam de navegador: 32 repetiam um request spec (integração) e 18 cabiam num teste sem navegador. O CI foi de 2,3 pra 5,6 minutos. Duas causas: o pedido de "um teste por critério e um por borda" sem dizer o nível, e um teste novo por achado de revisão ou caça. Daí a seção Testes da skill `regras`.

**A acompanhar:** se, com a tabela de estados, as tasks em Opus alto continuarem voltando tanto quanto as em Sonnet alto, testar mais tasks em Sonnet. Resultado parecido por menos.

## Revisão e conferência

- **Indício (feature 1):** revisor de fase no degrau menor em esforço alto achou 16 problemas em três fases, incluindo o único grave. A revisão da entrega no degrau maior achou 4, um deles transversal (rollout contra a data do fechamento) que nenhuma fase tinha visto.
- **Confirmado (features 1 e 2):** revisor e caçador por fase acham o que os testes das tasks deixaram passar. Na feature 2 foram cerca de 50 problemas reais em três fases, mais 18 na revisão da entrega, com 30 de 31 mutações pegas pelos testes.
- **A testar:** rodar a revisão da entrega nos dois degraus sobre a mesma entrega e comparar os achados. Na feature 2 os dois eixos rodaram em Opus; o custo não foi medido.

## Orquestração

- **Indício (estudo de equipes de agentes apresentado pela Cohere, nov/2026, lido por resumo):** líder intermediário com executores baratos ficou abaixo do modelo de topo sozinho; líder forte com executores baratos chegou perto do time todo forte. Daí o líder no degrau maior.
