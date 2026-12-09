# Regra 2 — Fable só onde precisa (antecessora da Regra 1)

**Pedido geral do Owner, 29/11/2026**, no meio de um projeto de site:

> "em momentos que a tarefa não precisar do Fable use o Opus para que não zere o limite semanal rápido"

Ele já tinha pedido o mesmo em outro projeto; a partir daí passou a valer para todos os projetos. Em 04/12/2026 ela foi ampliada para os quatro modelos ([Regra 1](01-modelo-por-tarefa.md)).

## Como aplicar

- Em tarefa grande, a sessão principal fica com a direção, as decisões de design, a revisão e o que for delicado.
- A execução volumosa (escrever páginas, backend, scripts, conversões, buscas) vai para subagentes com o modelo mais barato que dá conta, com briefing completo **em arquivo**.
- `subagent_type: "fork"` ignora o modelo e roda no modelo da sessão: para economizar, usar agente novo, não fork.
- Não vale para trabalho já em andamento que seria refeito do zero.
