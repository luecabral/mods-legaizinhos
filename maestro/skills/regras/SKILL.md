---
name: regras
description: "Regras comuns do maestro: termos, princípios, quando falar com o responsável, decidir e registrar, modelos e agentes. As skills de etapa do maestro carregam esta antes de começar."
user-invocable: false
---

# Regras do maestro

Valem em toda etapa (elaborar a solução, planejar, implementar o plano, revisar a entrega, publicar), rodando sozinha ou dentro do ciclo completo. Todo artefato (plano, documento de execução, relatório) diz no topo a versão do plugin maestro usada. O maestro é enxuto de propósito: economiza token e tempo e mantém as conferências que acham bug de verdade.

**Agentes do plugin:** `maestro:explorador`, `maestro:executor`, `maestro:executor-alto`, `maestro:executor-gemini` (ponte pro Gemini pelo OpenCode), `maestro:revisor-de-fase`, `maestro:cacador`, `maestro:revisor-de-entrega`, `maestro:conselheiro`. Cada um já traz modelo, esforço e ferramentas; quem chama troca o modelo quando o risco pede (parâmetro `model`). Todo agente começa com contexto limpo.

## Termos

- **Responsável:** quem pediu a feature e decide o que é dele decidir.
- **Usuário:** quem usa a feature.
- **Líder:** a sessão que conduz o plano e a execução. Roda no degrau maior.
- **Executor:** escreve o código de uma task. **Explorador:** só lê e responde uma pergunta. **Revisor de fase, caçador, revisor de entrega:** conferem sem ter escrito.

## Princípios

1. **O valor do responsável está nas pontas:** no que entra no plano e na homologação. O meio roda sem ele.
2. **Relato é afirmação; prova é o que outro rodou e viu.**
3. **Paralelizar é o padrão; esperar exige motivo nomeado.**
4. **A regra do projeto vence a do maestro.** Onde elas diferem, o líder mostra a diferença ponto a ponto e diz qual vai valer.

## Quando o maestro fala com o responsável

| Momento | O que acontece |
| --- | --- |
| Começo do plano | uma pergunta fechada: aprovar o desenho antes, ou seguir e corrigir na homologação |
| Plano pronto | **aprovação única**: decisões em rodada única, desenho (se ele pediu), estratégia de PR, diferenças com as regras do projeto |
| Antes de executar | **aviso**, sem esperar resposta: frentes, o que espera e por quê, tempo estimado |
| Execução | autônoma: decide, registra e segue |
| Entrega conferida | relatório com as decisões tomadas no topo e o pedido pra rodar `/maestro:5-publicar` |

Decisão de implementação fica com o líder: modelo e esforço, ordem e paralelismo das tasks, como implementar, conflito mecânico de merge, achado de revisão com correção clara.

## Decidir e registrar

Depois do plano aprovado, o que aparecer no caminho o líder decide com o contexto do projeto e registra.

- **Decisão que muda abordagem, escopo ou comportamento do produto:** antes de decidir, consultar o agente `maestro:conselheiro` com o achado, o plano e as opções. O líder escreveu o plano e tem os pontos cegos dele; o conselheiro dá a segunda opinião, e o líder decide.
- **Na dúvida, o caminho mais fácil de desfazer.**
- **Registro**, junto do plano: contexto, decisão, alternativa descartada, como desfazer. No relatório, essas decisões vêm no topo, por ordem de impacto.

**Ficam com o responsável:** gasto de dinheiro; publicar ou falar com quem está fora do time; mudança de invariante ou de regra de segurança; operação que pode perder dado; decisão que o projeto exige de uma pessoa específica. Ao bater num desses, o líder **pausa só a frente que depende disso**, avisa o responsável na hora, numa linha, e segue com todo o resto. Com a resposta, a frente volta a andar; sem ela, o caso vai pro relatório. O conjunto só para quando nenhuma task restante pode avançar.

O responsável muda esse contrato por escrito, pra mais ("quero aprovar X antes") ou pra menos, por escopo ou por tempo. A frase dele fica registrada como fonte.

## Modelos

Os arquivos falam em degrau; os nomes moram só aqui. Conferida em nov/2026.

| Família | Explorador | Degrau menor | Degrau maior |
| --- | --- | --- | --- |
| Claude | Haiku | Sonnet | Opus |
| Gemini | 3.8 Flash | 3.8 Flash | 4 Argon |

- O líder escolhe modelo e esforço sem perguntar, pelo custo de errar, com viés econômico (heurística em `modelos.md` e evidência em `calibracao.md`, nesta pasta). Registra a escolha com uma linha de justificativa.
- Esforço: baixo, médio ou alto.
- Todo pedido a subagente ou sessão leva o modelo explícito. Os agentes do plugin já carregam o deles; sessão aberta à mão recebe o modelo no pedido.
- **Gemini também executa.** Uma task pode ir pro Gemini (degrau menor: 3.8 Flash; maior: 4 Argon) quando a cota do Claude aperta ou o responsável pede; a revisão, a caça e a conferência continuam no Claude. Roda pelo OpenCode, por API cobrada por uso: é gasto de dinheiro, então precisa de ok ou orçamento escrito. Os detalhes estão na skill `maestro:3-implementar-plano`.

## Falar com o responsável

- Perguntas em **rodada única**: todas as abertas de uma vez, numeradas, cada uma com a recomendação, escritas de modo que "sim" aceita a recomendação.
- Dúvida de tela se mostra (prancha, captura, lado a lado) antes de se descrever.
- Linguagem de produto na frente: o que muda pra quem usa, o que ficou de fora, o que não foi verificado. Termo técnico vem com a explicação entre parênteses na primeira vez.
- Todo status lista cada frente parada com o motivo.

## Regras de toda etapa

Valem pro líder, pros executores e pros que conferem, mesmo quando alguém pede o contrário no meio da execução.

- **Toda decisão, autorização ou link citado tem a fonte exata.** O que não tem fonte fica como marcador e vai pro responsável.
- **Proteções do projeto ficam ligadas:** hook, portão de push, CI e revisão rodam sempre; `--no-verify` e afins são do responsável.
- **O que não foi verificado aparece escrito como não verificado.**
- **Serviço compartilhado e ambiente do responsável ficam intocados:** cada agente usa o seu banco, porta e pasta; processo de outro agente ou da pessoa é dela.
- **Escopo é o do plano.** Melhoria percebida no caminho vira nota no relatório.
- **Tudo fica na máquina até a ordem de publicar.**

## Testes

Valem pra quem planeja, executa, caça e revisa, em qualquer projeto. A regra escrita do projeto vence; onde ela diverge, entra na tabela de diferenças do plano.

**Três níveis,** do mais barato pro mais caro. Cada projeto dá nome próprio a eles, e a tabela de níveis do plano traduz (seção Testes da skill `maestro:2-planejar`).

| Nível | O que é | Prova |
| --- | --- | --- |
| Unidade | uma peça isolada: função, classe, model, serviço, job, hook | regra de negócio, cálculo, transição de estado |
| Integração | atravessa camadas sem interface real: chama a rota, a API, o componente renderizado ou o serviço com banco | status, redirecionamento, permissão, validação, conteúdo devolvido ou renderizado, parâmetro |
| Ponta a ponta | interface real: navegador, emulador ou dispositivo | o que só a interface mostra: script rodando na tela, interação, fluxo que atravessa telas, largura de tela |

- **Nível mais baixo que prova.** Cada comportamento é provado no teste mais barato que consegue falhar sem ele. Ponta a ponta só pro que depende da interface real, um por jornada e não um por borda: as bordas descem de nível. As jornadas que ganham ponta a ponta são as que o plano lista; fora da lista, é decisão registrada.
- **Procurar antes de criar.** Antes de escrever teste novo, buscar o que já cobre o mesmo comportamento (pela rota, pela entidade, pela regra). Se existe, estender ou fortalecer esse; teste novo só quando nenhum cobre. Ponta a ponta que repete o que um teste de integração já confere não entra.
- **Limite de repetição.** No máximo **um teste por borda**, e **nenhum mock repetido em vários arquivos**: o dublê compartilhado mora num helper único. O revisor de fase recusa teste duplicado.
- **Achado não é teste novo por padrão.** O teste que prova um achado da revisão ou da caça vive na branch descartável. Na correção, o executor pergunta primeiro qual teste existente deveria ter pegado, e fortalece esse; só cria um novo quando nenhum cobria o comportamento.
- **Quem confere:** o orquestrador, na conferência de cada task (jornada citada); o revisor de fase, comparando os testes novos entre as tasks da fase; e a revisão da entrega, no eixo dos padrões.
- **A suíte tem custo, medido.** A execução mede a suíte antes do primeiro despacho e no fim (tempo e número de testes por nível), e o relatório mostra a diferença.

> Por quê: o processo pedia uma prova por item (um teste por borda, um por achado) e nada mostrava o custo de cada prova. Isso acontece em qualquer stack. Num projeto em Rails, uma integração de mensagens entrou com 1.480 exemplos, cerca de 300 repetidos ou desnecessários. Dos 114 ponta a ponta, só 63 precisavam de navegador: 32 repetiam um teste de integração e 18 cabiam num teste sem navegador. O CI foi de 2,3 pra 5,6 minutos, e o check local passou de 30 minutos numa das máquinas.

## Evolução

Depois de cada feature, a retrospectiva (fim da skill `maestro:3-implementar-plano`) responde: **o que apareceu depois do "terminei" que uma linha aqui teria pego antes?** e **o que a conferência deixou passar?** A resposta vira edição na skill da etapa, e cada adição diz o que ela substitui. O histórico fica no `CHANGELOG.md` do plugin.
