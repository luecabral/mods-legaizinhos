---
name: casos-de-borda
description: "Levanta os casos de borda de uma regra, critério de aceite ou task e transforma cada um em comportamento esperado e teste. Use quando pedirem \"casos de borda\" ou \"o que pode dar errado nessa regra\", ao montar o plano, ao começar uma task e ao caçar bugs."
---

# Casos de borda

Um **caso de borda** é uma entrada, um momento ou uma combinação em que a regra costuma quebrar: o vazio, o limite, a virada do dia, as duas sessões ao mesmo tempo. Levantar as bordas antes do código transforma o erro mais comum de implementação em teste que falha primeiro.

## Como usar

Pra cada item (uma regra, um critério de aceite ou uma task), percorrer **todas** as categorias abaixo. Em cada uma, ou sai um caso concreto, ou sai "não se aplica" com o motivo em meia linha. A lista está pronta quando toda categoria tem uma das duas respostas.

Cada caso concreto ganha:

- **o caso**, escrito como situação ("a loja bateu a meta e teve um reembolso depois do fechamento");
- **o comportamento esperado**, decidido (se é decisão de produto que ninguém tomou, vai pra lista de decisões, com recomendação);
- **a prova**: o teste que falha sem o código, em que nível (unidade, integração, ponta a ponta, como na skill `maestro:regras`) e em que task ele mora. O nível é o mais baixo que prova; ponta a ponta só quando a borda depende da interface real.

Quando a pergunta é de fato e não de decisão ("o que mais grava nessa coluna?", "esse job roda em paralelo?"), um explorador responde, com a fonte.

## Categorias

- **Dados:** vazio, nulo, um só, muitos, exatamente no limite, um acima do limite, duplicado, formato inválido, texto longo, caracteres especiais, dado antigo que não tem o campo novo.
- **Tempo:** fuso horário, virada de dia, semana e mês, data de corte da regra, evento que chega fora de ordem, a mesma ação repetida (idempotência), job que roda de novo depois de falhar.
- **Concorrência:** duas sessões do mesmo usuário, dois jobs na mesma linha, clique duplo, o dado que muda enquanto a pessoa decide.
- **Acesso:** dado de outro usuário ou de outra conta, plano que não tem o recurso, flag desligada, papel sem permissão, sessão expirada.
- **Falha de fora:** serviço externo fora do ar, lento, com resposta parcial ou num formato inesperado. O que se grava quando ele falha.
- **Estado:** cache que guarda o valor antigo ou o de outro usuário, tela aberta há horas, migração pela metade, rollout com a feature desligada no dia de uma data da regra.
- **Escala:** a conta com dez mil itens, a consulta dentro de um laço, o job que não cabe na janela.
- **Dinheiro e contagem:** arredondamento, valor negativo, estorno, total que precisa bater com outra tela.

## Formato

| # | Item | Caso | Comportamento esperado | Prova (teste e task) |
| --- | --- | --- | --- | --- |
| B1 | R3 | o serviço externo falha às 23h | mantém o último valor e marca "atualizado às HH:MM" | teste de serviço da falha da API, T4 |

No plano, as bordas entram numeradas (B1, B2…) como linhas da matriz de rastreio. Assim a revisão da entrega confere cada uma.

## Está funcionando se

- Toda categoria aparece com um caso ou com o motivo de não se aplicar.
- Cada caso tem comportamento decidido e um teste que falha sem o código.
- Cada borda tem um nível de prova, e a maioria fica abaixo do ponta a ponta.
