# Histórico de mudanças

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

**Regras ajustadas.**

- Regra 1: seção "O que vale hoje", que resolve a dúvida entre "sem teto" (05/12) e "máximo 10%" (06/12) e deixa claro o veto ao Fable.
- Regra 4: como conferir o consumo também no terminal (`/usage`).

**Agentes.** Cada um ganhou esforço de raciocínio no cabeçalho (`effort`), a declaração do modelo na primeira linha do relatório e a regra de parar após duas falhas. `qa-automacao` continua sendo o único de QA que escreve arquivos.

**Modelos prontos.** `modelos/BRIEFING.md`, `modelos/USO-DE-MODELOS.md` e `modelos/CHECKLIST.md`.

**Sobre os números.** Os valores citados (200 linhas, 4 e 15 vezes, 1 a 2 mil tokens) estão nas páginas oficiais indicadas em cada regra, consultadas em 09/12/2026 por leitura resumida. Conferir na página antes de citar em outro lugar.

## 09/12/2026 — primeira versão

Cinco regras, nove agentes e a análise do Graphify.
