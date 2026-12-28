---
name: 3-implementar-plano
description: "Implementação de um plano aprovado com agentes em paralelo: agenda, executores em worktrees, revisão e caça aos bugs por fase, conferência e relatório final, tudo local. Use quando pedirem pra implementar, executar ou orquestrar um plano já aprovado."
---

# Implementar o plano

Antes de começar, chame a ferramenta Skill com `maestro:regras` (termos, princípios, modelos e quando falar com o responsável).


Fluxo: **receber o plano → modelar a orquestração → revisar → aviso → prompt de execução → conduzir → revisão da entrega e relatório final**. Começa com o plano aprovado e termina com tudo commitado na branch local, conferido, e um relatório. Cada etapa pode ser pedida sozinha.

Neste arquivo, **orquestrador** é o líder enquanto conduz a execução.

**Onde ficam os artefatos:** o documento de execução (etapa 1) e o relatório final (etapa 5) ficam junto do plano, onde o plano mora (projeto do Linear, doc, pasta do repositório). O `.context/` do workspace serve só como cópia de trabalho durante a condução: some quando o workspace é arquivado e o time não vê.

---

## Etapa 0: Receber o plano

Antes de modelar qualquer coisa, conferir se o plano dá pra executar sem o responsável. O que faltar volta pro plano: decisão de produto que falta no plano não é completada aqui em silêncio: segue a regra de decidir e registrar (na skill `maestro:regras`).

**Entrada mínima**

- Tasks com os 5 campos (contexto, escopo, definição de pronto, depende de, verificação).
- Critérios de aceite e regras do plano numerados (A1, A2…; R1, R2…).
- Regras do projeto numeradas (P1, P2…), cada uma com a fonte (arquivo ou "inferida de").
- As decisões da aprovação do plano, com a fonte de cada uma, e a resposta sobre o desenho.
- Mapa de modelos, quando houver mais de um executor.
- Desenho aprovado (prancha ou desenho do responsável) pras fases com tela nova ou mudança de layout.

**Matriz de rastreio (checklist curto).** Uma tabela enxuta, com uma linha por critério de aceite, por regra do plano e por regra do projeto: qual task entrega, qual teste ou verificação prova. Linha P costuma valer pra várias tasks; a verificação diz como se confere (lint, hook, revisor, navegador). Linha sem task ou sem verificação é buraco no plano: o líder fecha o buraco, registra, e segue. O desenho aprovado de cada tela é uma linha própria, provada pela captura da tela pronta ao lado do desenho: sem essa linha, a conferência não enxerga tela construída fora do desenho. A matriz acompanha a execução inteira e é o gabarito da etapa 5.

> Por quê: no projeto de origem, duas das quatro execuções perderam o critério nº 1 do plano. Nada ligava o critério a uma task, então ninguém notou até a revisão da entrega.

**Regras do repositório.** Ler os mesmos arquivos da etapa 1 do plano (CLAUDE.md, AGENTS.md, REVIEW.md, DESIGN.md, `docs/`, rules), o CI e os hooks, e montar duas listas pros executores:

- **Operação:** onde teste pode ficar, quais suítes de contrato existem (invariantes, acesso, segurança), comandos proibidos, portão de push, o que acontece com PR fora de draft.
- **Convenção de código e de design:** o bloco P do plano, completado com o que ele esqueceu. Plano sem bloco P: o orquestrador monta pela mesma ordem (declarada, de fato, boa prática como suposição) e registra.

No pedido do executor vão escritas a lista de operação inteira e só as regras P que tocam a task dele, com um ponteiro pro bloco completo. Quem cobra todas as regras P é o revisor da fase, que lê o diff com pouco contexto e tem folga pra isso; o executor gasta a atenção dele implementando. Executor de outra família recebe tudo escrito, porque não carrega o CLAUDE.md sozinho.

O levantamento pode ir pra exploradores, com uma pergunta por explorador, o mapa de onde o código mora e a resposta com `caminho:linha`. O que entra escrito no prompt tem a fonte conferida pelo orquestrador.

**Modo.**

- **Leve (padrão):** um executor, em sequência, sem worktree por task e sem revisor nem caçador por fase. Pula a agenda paralela e o isolamento por agente, e a revisão da etapa 2 cabe em cinco linhas. Fica só a revisão da entrega (etapa 5), que faz também o papel do revisor da fase. A suíte completa roda uma vez, antes da revisão da entrega.
- **Completo:** todas as etapas. Entra quando o plano tem schema novo, integração externa, permissão ou mais de cerca de 10 tasks.

Herda o modo do plano. Na dúvida, leve; o plano pode ter subido pro completo.

---

## Etapa 1: Modelar a orquestração

A saída é o **documento de execução**: como as tasks vão rodar, quem faz e quem confere cada uma, e quando o responsável é chamado. A etapa 4 executa esse documento, então tudo que não estiver nele vira improviso.

### Seções obrigatórias

1. **Agenda.** Paralelizar é o padrão; esperar exige motivo nomeado. Uma task começa assim que o que ela precisa existe, não quando a onda ou a fase anterior fecha. Ela só espera por um destes motivos, escrito ao lado dela no documento:
   1. **Dependência de resultado:** lê algo que outra task produz e que ainda não está comitado (tipo, rota, migração, contrato). Se dá pra fixar o contrato antes, o orquestrador fixa, comita e solta as duas.
   2. **Arquivo quente:** arquivo com lógica sutil que mais de uma task toca tem um dono por vez. O documento lista os arquivos quentes. Só a parte da task que toca o arquivo espera; o resto dela (backend, testes, desenho) segue.
   3. **Recurso compartilhado sem isolamento** (banco de teste, porta, fila). Antes de serializar, estimar quanto custa isolar; se custa menos que a soma das esperas, isolar primeiro.
   4. **Decisão que só o responsável toma** (lista na skill `maestro:regras`), ou desenho que ele pediu pra aprovar antes. Só a task que depende disso para; o resto segue.
   5. **Resultado que pode mudar o plano** (spike, prova da integração, medição). Roda primeiro, e o que não depende dele roda junto.

   O corte é por território (os arquivos que cada task cria e edita, que o plano lista), e só depois por feature. **O teto padrão é de 2 a 3 executores ao mesmo tempo**, para reduzir merge, conflito e retomada; só passa disso com motivo escrito (território totalmente separado e máquina folgada). Executores podem ser fixos por frente, cada um com seu worktree reaproveitado de task em task, quando criar worktree é caro.
   - Por quê: duas execuções (nov/2026) pararam frentes inteiras sem motivo real: uma task de cada vez a noite toda, o backend esperando a aprovação de um desenho que não o afetava, uma frente inteira esperando outra por causa de um arquivo que só uma parte dela tocava. Nas duas, foi o responsável quem teve de perguntar o que dava pra adiantar, e a resposta era quase tudo.
2. **Contratos antes dos agentes.** Nome, assinatura e formato que duas tasks paralelas compartilham são escritos pelo orquestrador e **comitados na branch de onde os worktrees nascem** antes de despachar: worktree nasce de commit, e contrato só na árvore de trabalho não chega ao executor, que então inventa o próprio. Executor não combina contrato com outro executor. Identificador sequencial que mais de um executor pode criar (número de migração, versão) é reservado por executor antes de despachar.
3. **Isolamento por executor.** Cada um com worktree, branch, banco, porta e porta de depuração do navegador automatizado próprios, numa faixa reservada (ex.: executor 1 usa 11–19, executor 2 usa 21–29). Nunca dois executores no mesmo diretório. O ambiente que o responsável usa no dia a dia (o banco de trabalho dele, o servidor que ele está olhando) é intocável por executor e verificador. Os agentes `maestro:executor` e `maestro:executor-alto` já nascem em worktree próprio. Se o projeto tem servidor de desenvolvimento observando a pasta, os worktrees dentro dela (`.claude/worktrees/`) entram na lista de ignorados do observador antes de despachar, ou o servidor recarrega em laço.
   - Por quê: em outro projeto, duas sessões dividiram a porta de depuração e uma fechou as abas da outra, e um executor apontou o servidor de teste pro banco de trabalho do responsável e alterou dados reais.
4. **Orçamento.** Da máquina: quantos processos pesados rodam ao mesmo tempo (suíte completa, servidor, navegador) e quais serviços são compartilhados; suíte completa vai em fila, uma por vez. De uso de modelo: a suíte completa roda **uma vez por fase**, no fechamento (e uma única vez antes da revisão da entrega); no meio, só os arquivos de teste tocados. Apertando mais, o revisor por fase cai pro esforço médio, e o relatório diz o que isso deixou de cobrir. Exploradores rodam no degrau de exploração do Claude. Executor e explorador Gemini são gasto de dinheiro: precisam de ok ou orçamento escrito, e o orquestrador soma o custo que cada um devolve e pausa as tasks Gemini quando o orçamento acaba.
   - Por quê: no projeto de origem, o banco compartilhado caiu por falta de memória com três suítes rodando juntas.
5. **Mapa de modelos fechado.** O plano propõe e o orquestrador confirma task a task, ou troca com uma linha de justificativa, sem perguntar. Onde errar é caro, o verificador é de outra família ou de outro contexto que o executor.
   - O orquestrador é do degrau maior. Sem degrau maior disponível pra orquestrar, vale mais um executor só, em sequência, do que um time.
   - Por quê: num estudo de equipes de agentes apresentado pela Cohere (nov/2026), líder intermediário com executores baratos ficou abaixo do modelo de topo trabalhando sozinho. Já líder forte com executores baratos chegou perto do time todo forte, custando bem menos. O líder define o teto; os executores, o preço.
6. **Tabela de verificação.** Pra cada linha da matriz de rastreio: quem confere, como (teste, script descartável, revisor limpo, navegador, responsável) e em que momento. Inclui onde cada permissão ou regra de segurança é conferida no código.
7. **Testes.**
   - Escritos antes do código ou às cegas pelo verificador.
   - Só contam se falham sem o código novo e, quando a task nomeia um conserto plausível e errado, também com esse conserto ("teste que reprova o conserto errado"). Esse teste não é reescrito pra caber na implementação.
   - Ficam só nas pastas que o repositório aceita, na convenção do projeto. Sem convenção declarada: um arquivo de teste pra cada arquivo de código com lógica.
   - No nível mais baixo que prova, estendendo o teste que já cobre antes de criar outro (seção Testes da skill `maestro:regras`). Na conferência da task, que é mecânica: ponta a ponta que não cita uma jornada da lista do plano volta pro executor, ou fica e vira decisão registrada com o motivo.
   - **Limite:** no máximo um teste por borda e nenhum mock repetido em vários arquivos: o dublê compartilhado vira um helper único. O revisor de fase recusa teste duplicado.
   - **Ponto de partida medido:** antes do primeiro despacho, rodar a suíte completa uma vez e anotar o tempo e o número de testes por nível, com os nomes da tabela de níveis do plano. O relatório compara com o fim.
8. **Commits e entregas.**
   - Uma branch da feature, local. Cada executor commita na branch do próprio worktree; quem integra na branch da feature é o orquestrador.
   - Um commit por task, **só depois de o orquestrador conferir a task** (definição de pronto e prova dos testes): todo commit na branch da feature é um estado verificado.
   - Mensagem na convenção do projeto; sem convenção, `tipo: Mensagem` (verbo no presente, sem ponto final).
   - Todo commit é novo: hook que falhou se corrige com outro commit, com o hook ligado.
   - Nada sai da máquina: sem push e sem PR. Publicar é outra skill (`/maestro:5-publicar`), que só o responsável dispara. A estratégia de PR (um no fim, ou um por fase) é a que o plano aprovado diz.
9. **Quando uma frente pausa.** A execução não para pra perguntar: decide e registra (na skill `maestro:regras`). O orquestrador pausa **só a task ou frente afetada**, avisa o responsável numa linha e segue com o resto quando:
    - bate em algo que fica com o responsável (dinheiro, falar pra fora, invariante ou regra de segurança, perda de dado, decisão de pessoa específica);
    - uma task passa de 3 rodadas de correção sem convergir (geralmente é a task que está mal cortada);
    - um teste não consegue falhar sem o código, ou não reprova o conserto errado que a task nomeia;
    - um serviço compartilhado cai.

    **Sono, timeout e limite de uso:** ao retomar depois de queda, timeout ou limite, use SendMessage no mesmo agente antes de despachar outro: ele ainda tem o contexto. Ao pausar, grave uma **nota de pausa** junto do plano com o estado de cada frente (task, branch, último commit, o que falta, próximo passo), pra retomar sem reler tudo.

    O que a execução pede fora do escopo do plano não vira código: vira nota no relatório. Se nenhuma task restante pode avançar, a execução termina ali e o relatório explica o que impediu.

Se uma seção não se aplica, dizer por que, como no plano.

---

## Etapa 2: Revisar a orquestração

**Modo leve: cinco linhas** (cobertura de arquivo quente, isolamento, matriz com quem confere, decisão escondida, lente de simplificação) e segue. O formato completo abaixo é do modo completo.

Revisar o documento de execução como se fosse outra pessoa, no mesmo formato de achados do plano: **gravidade** (grave, médio, menor) e **destino** (corrige agora, decisão registrada do líder, risco aceito).

> Por quê: no projeto de origem, as três orquestrações tiraram 7,5, 8,5 e 5,5 na primeira versão e 9, 9 e 8,5 depois de uma rodada de correção. A revisão é a etapa mais barata do fluxo.

### Cobertura

- Duas tasks paralelas tocam o mesmo arquivo?
- Todo executor tem worktree, branch, banco e porta próprios?
- O orçamento da máquina aguenta o momento mais carregado da agenda?
- Alguma task está esperando sem um dos cinco motivos escrito ao lado? Esse é o achado mais comum e o mais caro em tempo.
- Toda linha da matriz de rastreio tem quem confere e como?
- Os testes vão pras pastas que o repositório aceita?
- Toda regra do projeto (P) tem quem confere e como?
- Alguma decisão de produto ficou escondida dentro de uma task?
- O que está em paralelo e vai gerar retrabalho? Duas frentes no mesmo arquivo quente, ou contrato ainda não fixado, é paralelismo que agride o projeto.
- **Lente de simplificação:** a orquestração está maior que a feature? Menos frentes, menos agentes e o modo leve são respostas válidas.

Pra feature de maior risco, a revisão roda numa **sessão limpa**, só com o plano e o documento de execução.

---

## Aviso antes de despachar

Não é parada: o orquestrador avisa e segue. **Três linhas:** (1) as frentes e o que corre junto; (2) o que espera e por qual dos cinco motivos; (3) tempo estimado e uso de modelo previsto. Gasto de dinheiro (Gemini) ainda pede ok.

---

## Etapa 3: Gerar o prompt de execução

O prompt que solta a execução tem que funcionar sozinho. O orquestrador pode rodar em outra ferramenta ou em outro modelo que não tem o maestro, então as regras de condução da etapa 4 vão escritas dentro dele.

O prompt leva só os links de decisão e autorização que recebeu. O que depende de algo que o líder não decide sozinho fica com o marcador `<LINK_DECISAO>` e a ordem de pausar essa frente quando chegar nele.

O modelo do prompt está em `referencias/prompt-de-execucao.md`.

---

## Etapa 4: Conduzir

O orquestrador roda o documento de execução fase por fase e só declara a fase pronta com prova. O que o executor relata é afirmação; prova é o que o orquestrador roda e vê.

### Três níveis de conferência

Conferir não é revisar cada task com um modelo. O critério é onde o erro deixa de ser barato de corrigir.

| Nível | Quando | Quem | O que faz |
| --- | --- | --- | --- |
| Task | Cada task entregue | O orquestrador, rodando comando | Confere a definição de pronto, prova que o teste falha sem o código e com o conserto plausível e errado que a task nomeia, e confere que todo ponta a ponta novo cita uma jornada da lista do plano. Checagem mecânica, sem revisão de modelo. |
| Fase | Fim de cada fase (modo completo) | Revisor de contexto limpo, um por fase, em Sonnet esforço alto; caçador só se a fase for de risco | Lê o diff da fase contra as regras do plano e as do projeto. É o último ponto antes de a fase seguinte ser empilhada em cima. |
| Plano | Uma vez, no fim | Revisão da entrega (etapa 5), modelo conforme o risco | Passa a matriz inteira contra todas as branches e pega o que nenhuma fase vê sozinha. |

Revisão de modelo por task só vale pra task marcada como alto risco no mapa (permissão, isolamento, dado sensível), com o mesmo critério de modelo da etapa 5.

### Ciclo por fase

1. **Despachar** tudo que a agenda libera (no máximo 2 a 3 executores ao mesmo tempo), pelo agente `maestro:executor` (esforço médio) ou `maestro:executor-alto` (esforço alto), passando o modelo do mapa no parâmetro `model`. Task que o mapa manda pro Gemini vai pelo agente `maestro:executor-gemini`, com o modelo e o esforço no pedido. A ponte só executa e traz evidência; a conferência da task (passos 2 e 3 abaixo) é do orquestrador, igual às tasks Claude. Como despachar, o orçamento e o briefing estão em `referencias/executor-gemini.md`. Cada executor recebe o pedido por ponteiros (o plano, a task, as notas dos exploradores, os commits anteriores) em vez de cópia. Ele começa listando as bordas da task (as do plano e as que achar, com a skill `maestro:casos-de-borda`) e prova cada uma com um teste vermelho antes do código, no nível mais baixo que prova e estendendo o que já existe; antes de entregar, traz a ponta da branch de integração pra própria branch, pra o merge entrar sem conflito. Quando uma task termina, despachar na hora o que ela destrava, sem esperar as outras. **O executor devolve no máximo cerca de 30 linhas:** o que entrou, decisões, comandos e resultado, o que não verificou, e o range de commits. Nada de despejar log. Enquanto o executor roda, o orquestrador decide a partir do relatório dele, e dúvida de código no meio do caminho vai pra um explorador.
   - Por quê: no estudo de equipes de agentes, o líder que implementava no palpite enquanto os executores rodavam depois refazia ou descartava o que eles traziam. Num projeto, uma sessão aberta sem modelo herdou o do orquestrador, e seis frentes queimaram o limite de uso em minutos.
2. **Conferir a definição de pronto** de cada task rodando o comando, sem confiar no relato.
3. **Provar os testes:** rodar sem o código novo (todos os testes novos falham) e com ele (todos passam). Quando a task nomeia um conserto plausível e errado, aplicar esse conserto e ver o teste reprovar. Teste que não falha sem o código, ou que aceita o conserto errado nomeado, não conta.
4. **Revisor de fase sempre; caçador só em fase de risco** (modo completo). Cada um em contexto limpo e sem a conclusão do orquestrador:
   - **Revisor** (agente `maestro:revisor-de-fase`): roda em toda fase. Lê o diff da fase contra as regras do plano e **todas** as regras P do projeto (com o REVIEW.md, se existir), e **recusa teste duplicado** (seção Testes da skill `maestro:regras`). Cada achado vem com prova reproduzível.
   - **Caçador** (agente `maestro:cacador`, que segue a skill `maestro:cacar-bugs`): **só nas fases de risco**: permissão, acesso a dado, dinheiro, isolamento, dado sensível, integração externa, schema destrutivo. Nas outras, só o revisor. Prova cada bug com um teste vermelho na branch descartável; na correção, o executor fortalece o teste existente que deveria ter pegado o bug, e teste novo só entra quando nenhum cobria.
   - Os dois rodam em Sonnet, esforço alto; na fase de dinheiro, acesso a dado, isolamento ou dado sensível, o orquestrador pode passar o degrau maior no parâmetro `model`. No modo leve, ficam só na revisão da entrega.
   - O executor corrige o que eles acharem, e **quem achou reconfere só os seus achados, lendo o diff da correção** (não refaz a revisão inteira). Reconferência que encontra problema novo no diff abre nova rodada; fora isso, não há segunda leitura da fase.
   - Por quê: no projeto de origem, onde houve revisor limpo ele achou defeitos reais que o executor e o orquestrador tinham deixado passar. O caçador achou bugs reais, mas a reconferência de todas as fases custou horas e os agentes caíram; por isso ele fica nas fases de risco.
5. **O que se aprova é o que se grava.** Em todo fluxo com prévia e confirmação, comparar a prévia com o que fica salvo, incluindo ordem e formatação.
   - Por quê: no projeto de origem, duas execuções mostravam na prévia "Passo 1, Passo 2" e gravavam "Passo 2, Passo 1".
6. **Usar o produto.** Fase com tela só fecha depois de abrir no navegador, no celular e no desktop, comparar com o desenho aprovado (prancha ou desenho do responsável) e guardar as capturas. Abrir e capturar é verificação, feita com o navegador ou um script descartável, e não vira ponta a ponta na suíte. O uso que só pessoas conseguem fazer (duas pessoas, dois aparelhos, rede real) não se simula: vira pendência no relatório.
7. **Suíte completa uma vez por fase**, no fechamento, no topo da branch da feature, na fila do orçamento da máquina. Depois de correção de achado, **só os arquivos de teste tocados**; a suíte completa volta uma única vez antes da revisão da entrega. As suítes de contrato do repositório (invariantes, acesso, segurança) são portão fixo de toda fase e nunca ficam vermelhas, nem temporariamente.
8. **Atualizar a matriz de rastreio:** cada linha da fase marcada com a evidência (teste, script, captura), publicada junto do plano ao fechar a fase.
9. **Escrever o resumo da fase:** o que foi verificado e o que não foi. Ele vira a seção da fase na descrição do PR, na publicação.
10. **Encerrar os executores da fase** assim que o resultado for recolhido, pra o painel de sessões mostrar só o que está rodando.

Fim de fase não segura a próxima. Fase é unidade de revisão e rollback: só esperam a revisão da fase as tasks que dependem de algo que essa revisão pode mudar. O resto já anda. As regras de parada da etapa 1 valem a qualquer momento.

---

## Etapa 5: Revisão da entrega e relatório final

**Disparar a revisão da entrega.** Quando a última fase fecha, rodar a suíte completa uma única vez e então chamar a ferramenta Skill com `maestro:4-revisar-entrega` e faz o papel de coordenador: abre um agente `maestro:revisor-de-entrega` por eixo (plano e padrões), em paralelo, entregando só o plano, a matriz de rastreio e as branches, e junta os relatórios sem editar. O julgamento é dos revisores de entrega; o veredito sai pela regra da skill.

**Quando a revisão da entrega reprova.** Os achados chegam com prova. A correção entra no ciclo da etapa 4 pela task dona da linha: o executor corrige, o orquestrador prova os testes de novo e roda a suíte, e devolve ao revisor de entrega, que reconfere só as linhas afetadas, lendo o diff da correção (rodar a suíte completa de novo só se a correção tocou código compartilhado). Três rodadas sem convergir: a linha fica como achado aberto no relatório. Achado que pede mudança de plano ou de escopo não se corrige aqui: segue a regra de decidir e registrar, ou fica pro responsável se for do que o líder não decide.

### Relatório final

Um relatório só, publicado pelo orquestrador junto do plano e do documento de execução, com duas partes:

- **De quem conferiu:** a parte que a conferência produz (matriz com evidência, achados, suspeitas, o que não foi verificado e o veredito). O orquestrador não edita essa parte.
- **Do orquestrador:** entregas, pendências, custo, calibração, retrospectiva e regras inferidas, que dependem do que só ele viu (rodadas por task, o que cada modelo errou).

O que entra, nesta ordem:

- **Decisões que o líder tomou pelo responsável**, por ordem de impacto: contexto, decisão, alternativa descartada, como desfazer.
- O que ficou pausado, com o motivo e o que falta decidir.
- A branch entregue, local, e o que cada fase entrega em linguagem de produto.
- A matriz de rastreio com a evidência de cada linha.
- O que não foi verificado, dito com essas palavras.
- Achados abertos com gravidade.
- Pendências:
  - a conferência da métrica de sucesso, com a data e o responsável que o plano registrou;
  - uso real em homologação e no celular, quando não coube na execução;
  - **roteiro de homologação**, obrigatório quando a prova contra o serviço real foi adiada: as suposições que ela confirmaria, cada uma com o passo que a confirma, os passos que só uma pessoa faz e o que fazer se algo falhar. Vai num arquivo próprio, junto do plano;
  - o uso que só pessoas conseguem fazer (duas pessoas, dois aparelhos, rede real), obrigatório em feature de tempo real, mídia ou colaboração.
- **Custo,** medido e não estimado: o tempo de cada fase (início e fim) e da execução inteira; quantos agentes rodaram em cada modelo e esforço (executores, revisores de fase, caçadores, revisores de entrega, conselheiro); as rodadas de correção por fase; o gasto em dólar das tasks Gemini; e o tempo da suíte completa e o número de testes por nível no ponto de partida e no fim, com a diferença. É o que permite cobrar o viés econômico e calibrar o mapa.
- **Calibração dos modelos** (abaixo).
- **Retrospectiva:** o que apareceu depois do "terminei" que uma linha no maestro teria pego antes, e o que o ambiente do projeto pode mudar pra o próximo agente errar menos, do mais grave pro menos:
  - **Checagem automática:** erro mecânico (padrão fixo, API proibida, arquivo no lugar errado) vira regra no lint, hook ou job de CI do projeto. Regra escrita fica só pro que exige julgamento.
  - **Navegação:** o que o agente demorou pra achar, e o ponteiro que teria encurtado.
  - **Informação:** o que faltou ao agente (log do servidor, acesso só de leitura a um serviço).
  - **Instruções que não mudam nada:** linha do CLAUDE.md ou do AGENTS.md que o agente já seguiria sem ela.
  - **Ferramenta cara:** chamada que gastou muito e tem atalho.
- **Regras inferidas:** as regras "inferidas de" que se confirmaram, como sugestão ao responsável de virar regra declarada no projeto. Sugestão, não edição do repositório.

### Calibração dos modelos

A retrospectiva olha o processo; a calibração olha o mapa de modelos. Os erros contam de onde vierem: checagem da task, revisor da fase ou revisão da entrega, sempre atribuídos à task e ao modelo que a fez.

- **Por task:** modelo e esforço usados; rodadas de correção; o que acertou e onde errou, com um exemplo; e se a escolha seria a mesma ou outra, e por quê.
- **Consolidado por modelo e esforço:** quantas vezes a primeira entrega passou direto; média de rodadas; erros que se repetem; custo aproximado.
- **Recomendações pro mapa:** uma linha cada, no formato da heurística do mapa de modelos (ex.: "migration com contrato pronto cabe no modelo menor em esforço médio").
- **Modo leve:** três linhas por task bastam (modelo e esforço, rodadas de correção, se a escolha se repetiria); o consolidado e as recomendações só quando houver mais de um modelo.
- **Onde fica:** o registro por task vai no relatório final, junto do plano. O consolidado entre features mora na skill `maestro:regras`, no arquivo `calibracao.md`, atualizado a cada versão do maestro: padrão que se repete em mais de uma feature vira linha lá e ajuste na heurística do mapa. A pasta da skill é trocada a cada atualização, então nada se escreve nela durante a execução.

**Passagem.** O relatório termina dizendo ao responsável que está tudo local e conferido, e que a homologação e a publicação começam quando ele rodar `/maestro:5-publicar`.

## Está funcionando se

- Vários executores rodam ao mesmo tempo sempre que a agenda permite, e cada task começa assim que o último bloqueio dela entra na branch de integração.
- Toda task mostra um teste vermelho antes do código, com as bordas dela cobertas.
- Os merges na branch de integração entram sem resolver conflito.
- Toda fase fechou com revisor e caçador, e os bugs graves apareceram antes da revisão da entrega.
- Todo status disse o motivo de cada frente parada.
