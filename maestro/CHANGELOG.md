# Changelog: maestro

## 0.1.0

- **Uma skill por etapa,** cada uma chamável sozinha: elaborar a solução, planejar, implementar o plano, revisar a entrega e publicar. `ciclo-completo` encadeia as quatro primeiras e para antes de publicar.
- **Modo leve é o padrão:** um executor em sequência, sem revisor por fase, só revisão da entrega. O completo entra com schema novo, integração externa, permissão ou mais de cerca de 10 tasks.
- **Caçador de bugs só nas fases de risco** (permissão, acesso a dado, dinheiro, isolamento, dado sensível, integração externa, schema destrutivo). Nas outras, só o revisor de fase.
- **Teto padrão de 2 a 3 executores em paralelo,** cada um em worktree próprio.
- **Suíte completa uma vez por fase,** no fechamento. Depois de correção, só os arquivos tocados.
- **Reconferência leve:** quem achou reconfere só os seus achados, lendo o diff da correção.
- **Testes enxutos:** cada comportamento provado no nível mais baixo que consegue, no máximo um teste por borda, e achado fortalece o teste que já existe.
- **Modelos:** executor em Sonnet esforço médio, alto em task de risco; revisor e caçador em Sonnet alto; Opus pra planejar e pras tasks que o plano marcar. Gemini como executor é opcional.
- **Publicação só por ordem do responsável.**

Referências: as skills do Matt Pocock e um estudo de equipes de agentes apresentado pela Cohere.
