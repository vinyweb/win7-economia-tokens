# Regra 4 — Conferir o consumo antes de abrir agentes

**Teto em vigor: 80% do uso semanal do plano** (Owner, 09/12/2026). Em 80%, não se abre agente novo; a margem que sobra é para terminar o que está rodando. O Fable tem a mesma marca: acima de 80% na semana, o agente `seguranca` roda em Opus até renovar ([Regra 1](01-modelo-por-tarefa.md)).

Histórico — **Owner, 06/12/2026:** "ajuste o consumo para maximo 10%" — é o uso semanal do plano Claude (janela "Weekly · all models"), não a máquina.

## Como aplicar

- Antes de abrir qualquer agente novo (construtor, QA, conserto), conferir o uso com `mcp__ccd_session_mgmt__get_usage`.
- No terminal, o mesmo número aparece em `/usage`.
- Agente só se abre quando compensa: ver a [Regra 11](11-quando-abrir-agentes.md).
- Chegou perto do teto combinado: não abrir agentes novos. Deixar terminar os que estão rodando, juntar e copiar o que estiver pronto e avisar o Owner do ponto em que a esteira parou.
- Ao renovar a janela semanal, o limite volta a valer do zero. O `get_usage` informa o horário exato (`resetsAt`, em UTC; em Brasília são 3 horas a menos).
- O teto é decisão do Owner e muda conforme a semana (já foi 65%, 80%, "sem teto", 10% e, desde 09/12/2026, 80%). Vale o último que ele disse.
