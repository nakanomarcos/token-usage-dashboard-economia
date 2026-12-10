# Especialistas genéricos — exemplos reutilizáveis

No TOKEN SURVIVOR, um **especialista** é um agente temático que reúne as skills da área dele. Uma skill pode ser **compartilhada** (serve a vários especialistas ao mesmo tempo) ou **exclusiva** (só daquele especialista), e cada skill — ou o especialista inteiro — pode ser ligada e desligada.

O especialista abaixo é um **exemplo genérico**, pensado para qualquer instalação: só nomes de skills e a finalidade de cada uma, sem nenhum dado de nenhuma instalação específica. Use-o como ponto de partida e monte os seus.

## Construtor de Micro Apps

Especialista para especificar, construir, testar e documentar micro apps (dashboards, formulários, rastreadores, calculadoras e ferramentas internas).

- **microapp-discovery** — especifica o problema antes de construir: usuário, entradas, saídas, regras, permissões e critério de pronto.
- **data-contract** — define o contrato de dados antes da implementação: campos, tipos, validações, fontes e regras de duplicidade.
- **connector-risk-review** — revisa uma integração antes de conectá-la: finalidade, dados acessados, escopos, riscos e revogação.
- **app-qa** — testa o micro app antes da entrega: fluxo principal, entradas válidas e inválidas, cálculos, duplicidades e mobile.
- **app-release-notes** — documenta cada entrega: objetivo, mudanças, dados, integrações, limitações, testes e próximos passos.

## Skill de design incluída neste repositório

- **slate-bento-ui** — sistema visual Dark Slate Glassmorphic Bento UI usado pelo aplicativo; o arquivo completo está em [`skill/slate-bento-ui/SKILL.md`](skill/slate-bento-ui/SKILL.md) e pode ser compartilhada por qualquer especialista que construa interfaces.
