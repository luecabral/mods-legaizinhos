---
name: 4-revisar-entrega
description: "Revisão final de uma entrega feita por agentes, por quem não fez, em dois eixos paralelos: o código faz o que o plano pediu (matriz de critérios, regras e bordas) e segue os padrões do projeto. Prova cada achado e emite o veredito. Use quando pedirem \"revisa a entrega\", \"revisa essas branches contra o plano\", \"confere a entrega\", \"revisão final\", \"compara as execuções\", ou quando o maestro fechar a última fase."
---

# Revisão da entrega

Quem revisa não conduziu a execução. O relato de quem fez é afirmação; o que vale é o que o revisor rodou e viu. O gabarito é a matriz de rastreio do plano.

## Entrada

Só três coisas: o plano, a matriz de rastreio (critérios A, regras R, regras do projeto P, bordas B e a linha do desenho aprovado, cada uma com a task e a prova) e as branches. Resumo ou conclusão de quem conduziu fica de fora, porque contamina a leitura.

Faltou um deles: pedir ao orquestrador antes de começar.

## Quem faz o quê

Dois papéis, e esta skill serve aos dois:

- **Coordenador:** a sessão principal (a do líder, ou a de quem pediu a conferência). Só ela consegue abrir agentes. Ela fixa o ponto de partida, abre **um agente `maestro:revisor-de-entrega` por eixo**, em paralelo, e junta os dois relatórios sem editar. O coordenador não lê o código nem julga: quem conduziu a execução pode coordenar justamente porque o julgamento fica todo com os revisores.
- **Revisor de um eixo:** o agente, em contexto limpo. Recebe o eixo (plano ou padrões) e os três itens da entrada, faz os passos do eixo dele e devolve o relatório.

> Por quê: no projeto de origem, o orquestrador corrigiu quase tudo do executor, mas não viu as lacunas do próprio plano. Elas só apareceram na conferência de fora.

## Ambiente

Checkout próprio, com banco de teste próprio, separado de onde a suíte, o servidor de demo ou os executores rodam: a conferência troca arquivos de propósito pra provar os testes, e outro processo na mesma pasta vê esse estado e dá falso vermelho. Nunca o ambiente de trabalho do responsável. Teste ou script de prova vive numa branch descartável; as branches conferidas ficam intactas.

## Passos do coordenador

1. **Fixar o ponto de partida** (a base da feature) e confirmar que o diff não está vazio. Ref errada ou diff vazio param aqui, antes de abrir os agentes.
2. **Abrir os dois revisores em paralelo,** cada um com: o eixo, o ponto de partida, e os caminhos do plano, da matriz e das branches. No eixo que a matriz mostra ser de risco (segurança, isolamento, dado sensível, escrita em sistema de fora), passar o degrau maior no parâmetro `model`.
3. **Juntar os relatórios** em duas seções, uma por eixo, como vieram.
4. **Versão certa:** antes de qualquer uso do produto em homologação, confirmar que a versão no ar é o topo da branch conferida.
   - Por quê: em outro projeto, um teste com usuária real rodou contra uma versão 139 commits atrás, e metade dos achados já estava resolvida.
5. **Veredito,** por regra e sem julgamento: **pronto pra homologar** quando nenhum eixo traz linha "não cumpre" nem achado grave ou médio aberto; senão, a lista do que corrigir antes, tirada dos relatórios.

Pronto quando os dois eixos responderam, toda linha da matriz tem marcação e evidência, e o veredito segue a regra.

## Passos do revisor: eixo do plano

1. **Rodar os testes de novo** no topo de cada branch, depois sem o código novo e com o conserto plausível e errado que cada task nomeia, contando quantos falham. Teste que passa sem o código, ou que aceita o conserto errado, não prova a linha dele.
2. **Marcar cada linha A, R e B da matriz:** cumpre, cumpre em parte (dizendo o que falta) ou não cumpre, citando a linha do plano. A linha do desenho se confere pela captura da tela pronta ao lado do desenho.
3. **Responder três perguntas:** o que o diff faz que o plano não pediu; o que parece feito mas está errado; o que cruza linhas e nenhuma cobre (rollout contra datas da regra, cache entre telas, flag desligada).
4. **Conferir a descrição do PR,** se já existir, como afirmação a testar: números, "falha sem o código", links de decisão.
5. **Provar cada achado** com um teste ou script que o reproduz, mais a gravidade (grave, médio, menor). O que ficou sem prova vai numa lista de **suspeitas**.

## Passos do revisor: eixo dos padrões

1. **Levantar as fontes:** cada regra P do plano e cada documento do projeto que diz como escrever código (AGENTS.md, CLAUDE.md, REVIEW.md, guias de estilo, rules).
2. **Conferir o diff contra elas,** citando a regra violada (arquivo e linha da regra). O que o lint ou o CI já barram fica de fora.
3. **Passar a lista de base abaixo,** sempre como julgamento ("possível inveja de dados"), e só onde a regra do projeto não diz o contrário.
4. **Provar cada achado,** com gravidade; o que ficou sem prova vai pras suspeitas.

Cada revisor devolve: as marcações ou os achados do eixo, com evidência; as suspeitas, separadas; e o que não verificou.

### Lista de base do eixo dos padrões

Do *Refactoring* do Fowler. A regra escrita do projeto vence: onde ela aceita algo da lista, o achado some.

- **Nome que não diz o que é** → renomear; se não sai nome honesto, o desenho está confuso.
- **Código duplicado** no diff → extrair a forma comum.
- **Inveja de dados:** método que mexe mais nos dados de outro objeto que nos seus → mover pra junto dos dados.
- **Parâmetros que sempre andam juntos** → um tipo só.
- **Primitivo no lugar de conceito do domínio** → um tipo pequeno próprio.
- **O mesmo `if` ou `case` sobre o mesmo tipo** repetido → um mapa ou polimorfismo.
- **Uma mudança espalhada por muitos arquivos** → juntar o que muda junto.
- **Generalidade especulativa:** gancho ou parâmetro pra necessidade que o plano não tem → remover.
- **Intermediário que só repassa** → chamar o alvo direto.
- **Teste acima do nível necessário:** ponta a ponta pro que um teste de integração ou de unidade prova → descer de nível (níveis da skill `maestro:regras`, nomes da tabela de níveis do plano).
- **Teste repetido:** teste novo que confere o que outro já confere → juntar no existente.

## Os dois eixos ficam separados

Os achados dos dois eixos aparecem em seções próprias, sem misturar nem reordenar um contra o outro. Código que segue todos os padrões e faz a coisa errada passa num eixo e falha no outro, e vice-versa; juntar as listas deixa um esconder o outro. O resumo final diz quantos achados cada eixo teve e o pior de cada um.

## Quando reprova

- Os achados voltam pro orquestrador, cada um com a prova. O revisor aponta; não corrige.
- O orquestrador corrige pelo ciclo da orquestração e abre de novo o revisor do eixo afetado, só com as linhas mexidas e as que a correção pode ter tocado. O veredito sai de novo pela regra.
- Três rodadas sem convergir: a linha fica como achado aberto no relatório.
- Achado que pede mudança de plano ou de escopo volta pro líder, que decide e registra, ou deixa pro responsável se for do que o líder nunca decide sozinho.

## O que entrega

A parte do relatório final que é de quem revisou. O orquestrador publica junto do plano e não edita esta parte.

- A matriz, com marcação e evidência de cada linha.
- Os achados de cada eixo, com gravidade e prova.
- As suspeitas, separadas.
- O que não foi verificado, dito com essas palavras.
- O veredito.

Quando o mesmo plano roda em mais de uma execução, a mesma tabela vira o comparativo, com uma coluna por execução.

## Está funcionando se

- Os dois eixos rodaram em paralelo, cada um num agente próprio aberto pela sessão principal.
- Todo achado tem um teste ou script que o reproduz.
- O que a matriz não cobre apareceu por causa da pergunta "o que cruza linhas", e não por sorte.
