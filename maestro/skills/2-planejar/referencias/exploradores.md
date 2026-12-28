# Rajada de exploração

Referência da etapa 1 da skill `maestro:2-planejar`.

Antes de escrever o plano, quem conduz levanta o terreno com **exploradores** em paralelo: agentes do degrau de exploração (tabela na skill `maestro:regras`), só leitura, contexto limpo, uma pergunta cada. Quem conduz não lê o repositório inteiro: lê os relatórios e confere as fontes que importam.

O explorador roda como o agente `maestro:explorador` (degrau de exploração, só leitura), dentro do turno de quem consolida: o relatório volta inteiro pra quem vai escrever o plano, e o explorador termina ali. O fallback do Gemini roda pelo agente `maestro:executor-gemini` em modo de exploração (OpenCode, agente só de leitura), com ok de custo.

Perguntas padrão, cada uma alimentando uma seção do plano:

1. **Regras declaradas** que valem nesta feature (as fontes de Regras do projeto, mais CI e hooks) → bloco Regras do projeto.
2. **Como o projeto já faz** duas ou três coisas parecidas (onde fica a lógica, como nomeia, como testa) → regras de fato e Abordagem.
3. **O que reusar na tela:** design system, componentes de outras telas com o mesmo papel e desenho que já exista da feature (canvas, Figma, pasta de esboços, pranchas antigas) → UX e etapa 2b.
4. **Onde a mudança esbarra:** quem chama o que vamos mudar e o que faz com o retorno; quem lê ou expõe; quais arquivos com lógica sutil mais de uma parte da feature vai tocar (arquivos quentes) → riscos de regressão, revisão e corte das tasks.
5. **Dado e integração:** onde mora o dado, quem o mantém, quando muda; comportamento real da API → suposições e experimento barato.

Pergunta que não se aplica sai; pergunta própria da feature entra. No modo leve, só a 1 e a 4.

**Briefing de cada explorador**, sempre com:

- a feature em duas frases, avisando que ainda não existe código dela;
- uma pergunta só;
- o mapa de onde o código mora no repositório (ex.: `app/`, `engines/*`, `lib/`, `config/`), pra a busca não parar no lugar óbvio;
- o formato: relatório curto, toda afirmação com `caminho:linha`, e "não encontrei" quando a busca não achou.

**Consolidar:**

- A confiança que o explorador declara não conta.
- Antes de escrever, quem conduz abre a fonte das afirmações em que o plano se apoia: de onde vem o dado, quem usa o retorno, a regra que muda o desenho.
- "Não existe" dito por explorador é suspeita até ser conferido.
- O plano leva as conclusões com a fonte, não os relatórios.

> Por quê: num backtest com duas features já entregues (nov/2026), o explorador do Claude acertou todas as perguntas que decidem o desenho, inclusive riscos que o time só tratou na implementação. O único erro grave veio de um explorador que buscou só em `app/`, com o código em `engines/`, e concluiu que "ninguém mantém esse contador". Respostas erradas vieram com confiança "alta".


**As notas ficam pros executores.** Os relatórios vão pra uma pasta fora do repositório, junto do plano, que todo executor pode ler. Assim o executor implementa em vez de explorar de novo.

## Está funcionando se

- O plano cita `caminho:linha` nas afirmações em que se apoia.
- Toda frase "não existe" do plano foi conferida por quem consolida.
- Os executores leem as notas em vez de repetir a busca.
