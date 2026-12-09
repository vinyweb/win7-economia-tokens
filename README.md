# Win7 — Economia de tokens

Tudo o que a Win7 combinou e montou para gastar menos do limite semanal do Claude sem perder qualidade na execução, num lugar só.

**Serve a qualquer tarefa feita com IA:** sistema, página, texto, pesquisa, vídeo, planilha, campanha. Nada aqui depende de um projeto específico.

**Princípio:** cada tarefa vai ao modelo mais barato que dá conta dela. Economia nunca vale mais que correção: o barato que erra e obriga a refazer saiu caro. O teste, em qualquer área: **o que acontece se sair errado?** Se dá para conferir e refazer barato, modelo barato; se o erro custa dinheiro, expõe dado ou não tem volta, modelo forte.

## Onde está a economia, da maior para a menor

1. **Modelo certo para a tarefa** (Regras 1, 2 e 6).
2. **Contexto enxuto:** a cada mensagem o modelo relê a sessão inteira (Regra 7).
3. **Agentes só quando compensam** (Regras 4 e 11).
4. **Leitura e saída econômicas** (Regras 5 e 8).
5. **Menos retrabalho:** briefing com critério de pronto e revisão independente (Regras 9 e 10).

## Regras

Ordens do Owner:

| # | Regra | Desde |
|---|---|---|
| 1 | [Modelo de IA por tarefa](regras/01-modelo-por-tarefa.md): Haiku, Sonnet, Opus ou Fable conforme o que vai ser executado — **regra imutável** | 04/12/2026 |
| 2 | [Fable só onde precisa](regras/02-fable-so-onde-precisa.md) (e nunca `fork` para economizar) | 29/11/2026 |
| 3 | [Cópia cara (Drive) só a pedido](regras/03-copias-caras-so-a-pedido.md); GitHub e cópia local a cada fase | 03/12/2026 |
| 4 | [Conferir o consumo antes de abrir agentes](regras/04-teto-de-consumo-semanal.md): teto de 80% do uso semanal | 09/12/2026 |
| 5 | [Verificação completa uma vez só](regras/05-verificacao-sem-repeticao.md) | 05/12/2026 |

Complementos, tirados da documentação oficial da Anthropic e da prática dos projetos (o Owner pode mudar ou revogar):

| # | Regra | Desde |
|---|---|---|
| 6 | [Piso de segurança e subida de nível](regras/06-piso-de-seguranca-e-subida-de-nivel.md): duas falhas, sobe; o sensível nunca desce | 09/12/2026 |
| 7 | [Contexto enxuto](regras/07-contexto-enxuto.md): uma sessão por tarefa, memória com até 200 linhas | 09/12/2026 |
| 8 | [Leitura e saída econômicas](regras/08-leitura-e-saida-economicas.md): buscar antes de ler, saída filtrada | 09/12/2026 |
| 9 | [Briefing completo, com critério de pronto](regras/09-briefing-com-criterio-de-pronto.md), por tipo de entrega | 09/12/2026 |
| 10 | [Revisão por quem não construiu](regras/10-revisao-independente.md) | 09/12/2026 |
| 11 | [Quando abrir agentes, e quantos](regras/11-quando-abrir-agentes.md) | 09/12/2026 |
| 12 | [Medir todo mês](regras/12-medir-todo-mes.md) | 09/12/2026 |
| 13 | [Ferramenta nova é dependência](regras/13-ferramenta-nova-e-dependencia.md) | 09/12/2026 |

## Agentes

[`agentes/`](agentes/LEIA-ME.md): dez agentes prontos para qualquer projeto (pesquisa, levantamento, mecânico, revisor, construtor, segurança e a equipe de QA), cada um já com o modelo e o esforço certos no cabeçalho.

## Modelos prontos

- [`modelos/CHECKLIST.md`](modelos/CHECKLIST.md): as treze regras em uma página, na ordem do trabalho.
- [`modelos/BRIEFING.md`](modelos/BRIEFING.md): o que todo pedido a um agente precisa ter.
- [`modelos/USO-DE-MODELOS.md`](modelos/USO-DE-MODELOS.md): registro de uso e revisão mensal.

## Análises

- [Graphify e ferramentas de contexto](analises/2026-10-23-graphify-e-ferramentas-de-contexto.md) (23/10/2026): o que promete poupar tokens, o que se provou e o que não instalar.

## Como usar num projeto novo

1. Copiar de `agentes/` para `.claude/agents/` do projeto só os agentes que ele vai usar. Não há caminho para ajustar.
2. Colar no `AGENTS.md` (ou `CLAUDE.md`) do projeto o trecho que está no fim da Regra 1, e escrever ali o que é próprio dele: comando de verificação, ambiente de teste, regras de segurança. Manter esse arquivo com até 200 linhas.
3. Copiar `modelos/USO-DE-MODELOS.md` para `docs/` do projeto.
4. Seguir o [checklist](modelos/CHECKLIST.md) no dia a dia.

Mudanças em [`CHANGELOG.md`](CHANGELOG.md). Licença: [CC BY-ND 4.0](LICENSE), uso livre com atribuição; adaptar para uso interno é permitido; não redistribuir versão modificada.
