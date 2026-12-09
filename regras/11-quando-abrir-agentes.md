# Regra 11 — Quando abrir agentes, e quantos

**Origem:** documentação e artigos oficiais da Anthropic, conferidos em 09/12/2026. Não é ordem direta do Owner; ele pode mudar ou revogar.

Agente não é de graça. Segundo a Anthropic, um agente gasta cerca de 4 vezes os tokens de uma conversa comum, e um sistema com vários agentes, cerca de 15 vezes. Subagente economiza quando tira leitura pesada do contexto principal; fora disso, só multiplica o gasto.

## Abrir

- Trabalho **isolável**: dá para explicar num briefing e o resultado volta resumido.
- Exploração ampla (muitos arquivos, logs, documentação), que sujaria o contexto principal.
- Partes independentes que podem rodar ao mesmo tempo.
- Revisão independente ([Regra 10](10-revisao-independente.md)).

## Não abrir

- Tarefa de poucas chamadas, ou busca cujo alvo já se conhece: fazer direto.
- Trabalho que depende de todo o contexto da conversa: o agente novo teria de reunir tudo de novo.
- Duas tarefas que mexem nos mesmos arquivos: juntar numa só.
- Conferência que cabe em um comando.

## Quantos e como

- **De 2 a 5 em paralelo** por rodada. Acima disso o custo sobe mais que o ganho.
- Antes de abrir, conferir o consumo ([Regra 4](04-teto-de-consumo-semanal.md)).
- Todo agente com `model` declarado; nunca `fork` para economizar ([Regra 1](01-modelo-por-tarefa.md)).
- O agente devolve **resumo curto**, na ordem de 1 a 2 mil tokens, não a transcrição.
- **Não ficar consultando o andamento** de agente em segundo plano: esperar o aviso de término.
- Equipes de agentes (vários agentes conversando entre si): poucos membros, Sonnet, e desligar ao terminar.

## Fontes

- https://www.anthropic.com/engineering/multi-agent-research-system
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://code.claude.com/docs/en/costs
- https://code.claude.com/docs/en/best-practices
