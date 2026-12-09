# Regra 12 — Medir todo mês

**Origem:** prática dos projetos e documentação oficial da Anthropic, conferida em 09/12/2026. Não é ordem direta do Owner; ele pode mudar ou revogar.

Sem medição não há como saber se a tabela de modelos está certa. Não existe número oficial de quanto cada prática economiza: quem diz é a medição do próprio projeto.

## Registro

Cada projeto tem `docs/USO-DE-MODELOS.md`, com uma linha por tarefa relevante (não por mensagem): data, tarefa, modelo, subiu?, retrabalho?. Modelo pronto em [`../modelos/USO-DE-MODELOS.md`](../modelos/USO-DE-MODELOS.md).

## Revisão mensal

1. Olhar o consumo: `/usage` (por sessão e por modelo; nos planos pagos, também por skill, subagente e conector) e `/context` (o que ocupa a janela).
2. Cruzar com o registro: o que subiu de nível, o que deu retrabalho.
3. Ajustar a tabela da [Regra 1](01-modelo-por-tarefa.md) e anotar no [`CHANGELOG.md`](../CHANGELOG.md).

**Sinal de alerta:** quase todo o custo em Opus e Fable enquanto a maior parte das tarefas é leitura e trabalho mecânico.

## Ferramenta de apoio

`ccusage` (`ryoppippi/ccusage`, MIT, 19,8 mil estrelas em 09/12/2026) lê os registros que o Claude Code já grava no computador e estima custo por dia e por modelo. Cuidado com cópias de nome parecido. Entra pela [Regra 13](13-ferramenta-nova-e-dependencia.md), como qualquer ferramenta.

## Fonte

- https://code.claude.com/docs/en/costs
