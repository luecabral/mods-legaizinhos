# maestro

**Versão 0.1.0.** Ciclo de uma feature com agentes, da ideia à publicação. É enxuto de propósito: economiza token e tempo e mantém as conferências que acham bug de verdade (revisor de fase, caçador nas fases de risco, revisão da entrega).

## Skills

| Comando | O que faz |
| --- | --- |
| `/maestro:ciclo-completo` | encadeia elaborar a solução, planejar, implementar o plano e revisar a entrega; para antes de publicar |
| `/maestro:1-elaborar-solucao` | da ideia vaga à solução escolhida |
| `/maestro:2-planejar` | plano com critérios, casos de borda, tasks e uma aprovação única |
| `/maestro:3-implementar-plano` | implementa um plano aprovado, tudo local (modo leve por padrão) |
| `/maestro:4-revisar-entrega` | revisa a entrega contra o plano e os padrões do projeto |
| `/maestro:5-publicar` | homologação, ajustes, PR, merge e deploy; só roda quando você chama |
| `/maestro:cacar-bugs` | tenta quebrar uma branch e prova cada bug com um teste que falha |
| `/maestro:casos-de-borda` | levanta os casos de borda de uma regra, critério ou task |

`ciclo-completo` e `5-publicar` só rodam quando você chama. `maestro:regras` guarda as regras comuns.

## Como ele economiza

Modo leve padrão, 2 a 3 executores no máximo, caçador só em fase de risco, suíte completa uma vez por fase, reconferência leve, testes mais enxutos, relatórios curtos, executor em Sonnet médio.

## Instalar

```bash
git clone https://github.com/luecabral/mods-legaizinhos
claude plugin marketplace add ./mods-legaizinhos/maestro
claude plugin install maestro@maestro-local
```

Testar sem instalar: `claude --plugin-dir ./mods-legaizinhos/maestro`. Validar: `claude plugin validate ./mods-legaizinhos/maestro --strict`.
