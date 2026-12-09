# Histórico de mudanças

## 09/12/2026 — terceira versão: para qualquer tarefa com IA

O repositório deixa de falar de um sistema específico e passa a servir a qualquer trabalho feito com IA: código, pesquisa, texto, página, vídeo, planilha, campanha.

- **Agentes reescritos para qualquer projeto.** Saíram o caminho, os nomes de documentos e os comandos do projeto de origem. O que é próprio de cada projeto fica no `AGENTS.md` ou `CLAUDE.md` dele, que todo agente lê antes de começar.
- **Agente novo: `revisor`** (Sonnet, só leitura), para revisão independente de qualquer entrega.
- **Regra 1:** tabela "Fora do código", com o mesmo critério aplicado a pesquisa, texto, página, vídeo e campanha.
- **Regra 5, 6, 9 e 10:** exemplos fora do código; a Regra 9 ganhou a tabela de critério de pronto por tipo de entrega.

**Decisões do Owner (09/12/2026):**

- **Fable liberado só para o agente `seguranca`.** O veto de 05/12 acabou. Acima de 80% do uso semanal do Fable, o agente roda em Opus até renovar.
- **Teto semanal de 80%** para abrir agentes novos. Substitui o "máximo 10%" de 06/12.
- **Esforço:** `mecanico` em baixo; revisão e QA em médio; segurança em alto.
- **Quem testa e não conserta não edita:** `qa-funcional`, `qa-exploratorio` e `qa-seguranca` com `disallowedTools: Edit, NotebookEdit`.
- **Licença:** CC BY-ND 4.0.

**Correção.** Um envio intermediário deste mesmo dia saiu com três arquivos de agentes em codificação errada e trechos quebrados nas Regras 1 e 4. Esta versão corrige tudo.

**Pendente:** primeira revisão mensal ([Regra 12](regras/12-medir-todo-mes.md)) em janeiro de 2027.

## 09/12/2026 — segunda versão

Revisão completa, com pesquisa na documentação oficial da Anthropic e em repositórios públicos.

**Regras novas (6 a 13).** Não são ordens diretas do Owner: vêm da documentação oficial e da prática dos projetos, e cada uma diz isso no topo.

- 6: piso de segurança e subida de nível após duas falhas.
- 7: contexto enxuto (sessão por tarefa, arquivo de memória com até 200 linhas, exploração em subagente).
- 8: leitura e saída econômicas.
- 9: briefing completo, com critério de pronto.
- 10: revisão por quem não construiu.
- 11: quando abrir agentes, e quantos.
- 12: medir todo mês.
- 13: ferramenta nova é dependência (saiu da análise de 23/10/2026).

**Agentes.** Esforço de raciocínio no cabeçalho (`effort`), declaração do modelo na primeira linha do relatório e a regra de parar após duas falhas.

**Modelos prontos.** `modelos/BRIEFING.md`, `modelos/USO-DE-MODELOS.md` e `modelos/CHECKLIST.md`.

**Sobre os números.** Os valores citados (200 linhas, 4 e 15 vezes, 1 a 2 mil tokens) estão nas páginas oficiais indicadas em cada regra, consultadas em 09/12/2026 por leitura resumida. Conferir na página antes de citar em outro lugar.

## 09/12/2026 — primeira versão

Cinco regras, nove agentes e a análise do Graphify.
