# scrum-master

Prepara as cerimônias pra quem cuida de um time, com ou sem o cargo de Scrum Master. Você entrega o que tiver (transcrição, anotação, print ou exportação do quadro) e ela devolve o material pronto pra reunião.

| Cerimônia | O que sai |
|---|---|
| Daily | o que tá ligado à meta, parado, sem responsável ou combinado e ainda aberto |
| Planning | o que sobrou, as ações da retro em aberto e o que falta informação pra começar |
| Review | rascunho do que ficou pronto, notas de versão e itens prontos que ficaram fora da lista |
| Retro | ações anteriores, fatos da sprint e, depois da conversa, o que o time decidiu |

Toda entrega termina com **Confira antes de usar** e **O que eu não sei**. Quando uma frase dá pra entender de dois jeitos, ela mostra as duas leituras em vez de escolher.

## Como usar

```
/scrum-master prepara a daily de hoje
```

Cole a transcrição, anexe o arquivo ou diga onde tá o quadro. Se o seu Claude já estiver conectado à ferramenta do time, pode pedir pra ele buscar lá.

Quer ver funcionando antes de usar com o seu time? A pasta [exemplo](exemplo) tem uma sprint inventada, com quadro, transcrição e anotações de retro, e [a daily que saiu dela](exemplo/daily-pronta.md):

```
/scrum-master hoje é segunda, 08/03/2027. prepara a daily com os arquivos quadro.csv e daily-05-03.md da pasta exemplo
```

## O que fica com gente

- Decidir prioridade e o que entra na sprint
- Escolher responsável
- Conversar com quem tá com dificuldade
- Conduzir a reunião e perceber o que ninguém falou
- Apoiar PO e lidar com o resto da empresa

Se você pedir uma decisão dessas, ela responde com os fatos e uma pergunta pra levar pro time.

Transcrição tem fala de gente. Combine com o time antes de passar pra uma IA.

## De onde veio a ideia

Do relato de yukichi, da Bitkey, que testou IA no papel de Scrum Master por quatro semanas: [AI はスクラムマスターになれるか？](https://zenn.dev/bitkey_dev/articles/1378dc6b088919) (em japonês). Vêm de lá a divisão entre o que a IA prepara e o que fica com gente e os limites de prioridade, responsável e nome em atraso. O texto da skill foi escrito do zero.

As funções de Scrum Master estão no [Scrum Guide](https://scrumguides.org/scrum-guide.html), de Ken Schwaber e Jeff Sutherland.
