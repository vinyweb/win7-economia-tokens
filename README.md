# Win7 — Economia de tokens

Tudo o que a Win7 combinou e montou para gastar menos do limite semanal do Claude, num lugar só.

## Regras

| # | Regra | Desde |
|---|---|---|
| 1 | [Modelo de IA por tarefa](regras/01-modelo-por-tarefa.md): Haiku, Sonnet, Opus ou Fable conforme o que vai ser executado — **regra imutável** | 04/12/2026 |
| 2 | [Fable só onde precisa](regras/02-fable-so-onde-precisa.md) (e nunca `fork` para economizar) | 29/11/2026 |
| 3 | [Cópia cara (Drive) só a pedido](regras/03-copias-caras-so-a-pedido.md); GitHub e cópia local a cada fase | 03/12/2026 |
| 4 | [Conferir o consumo antes de abrir agentes](regras/04-teto-de-consumo-semanal.md) | 06/12/2026 |
| 5 | [Verificação completa uma vez só](regras/05-verificacao-sem-repeticao.md) | 05/12/2026 |

## Agentes

[`agentes/`](agentes/LEIA-ME.md): nove agentes prontos (pesquisa, levantamento, mecânico, construtor, segurança e a equipe de QA), cada um já com o modelo certo no cabeçalho.

## Análises

- [Graphify e ferramentas de contexto](analises/2026-10-23-graphify-e-ferramentas-de-contexto.md) (23/10/2026): o que promete poupar tokens, o que se provou e o que não instalar.

## Como usar num projeto novo

1. Copiar `agentes/*.md` para `.claude/agents/` do projeto e ajustar os caminhos.
2. Colar no `AGENTS.md` o trecho que está no fim da Regra 1.
3. Seguir as regras 2 a 5 no dia a dia.
