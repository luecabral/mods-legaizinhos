# Mapa de modelos

Referência do mapa de modelos, usada no plano e na execução. A tabela de degraus está no `SKILL.md` desta pasta; a evidência por modelo, em `calibracao.md`.

**O critério é quanto custa errar, não quão difícil é**, e vale igual pras duas famílias. Migration é fácil e barata de errar (roda de novo); endpoint de acesso a dado é médio de dificuldade e caríssimo de errar.

Heurística de partida (maestro):

- **Executor padrão: Sonnet, esforço médio.** Serve pra quase tudo que o plano já especificou (migrations, CRUD, telas dentro de padrão, eventos, testes).
- **Task de risco** (permissão, acesso a dado, dinheiro, isolamento, dado sensível, integração com estado complexo, sync ou webhook): Sonnet, **esforço alto**.
- **Opus só pra planejar e pras tasks que o plano marcar** como caras de errar e de julgamento difícil (decisão que mistura negócio e técnica, design de componente central). Marcar é exceção, com uma linha de justificativa.
- Exploração: Haiku.

Justificar em uma linha as atribuições que fogem da heurística.

## Família do executor

O mapa diz, por task, a família além do degrau e do esforço. Claude por padrão. Gemini quando a cota do Claude aperta ou o responsável pede, sempre com ok ou orçamento escrito; a calibração e os ajustes por tipo de task estão na skill `maestro:3-implementar-plano`. Quando executa Gemini, quem revisa, caça e confere segue no Claude.

## Agentes que conferem

| Agente | Padrão | Sobe pra degrau maior quando |
| --- | --- | --- |
| Revisor de fase | Sonnet, esforço alto | a fase mexe com dinheiro, acesso a dado, isolamento ou dado sensível (opcional) |
| Caçador de bugs | Sonnet, esforço alto, só em fase de risco | as mesmas fases, se o orçamento permitir |
| Revisor de entrega (cada eixo) | Sonnet, esforço alto | a matriz tem linha de segurança, isolamento, dado sensível ou escrita em sistema de fora (opcional) |
| Conselheiro | Opus, esforço alto | sempre; só em decisão que muda abordagem, escopo ou produto |
| Explorador | Haiku | nunca |
