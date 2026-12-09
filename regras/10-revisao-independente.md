# Regra 10 — Revisão por quem não construiu

**Origem:** documentação oficial da Anthropic, conferida em 09/12/2026, e a equipe de QA já usada nos projetos. Não é ordem direta do Owner; ele pode mudar ou revogar.

Quem construiu tende a confirmar o próprio trabalho. Revisor que começa sem o histórico da conversa enxerga o que o autor não vê.

## Como aplicar

- A revisão roda em **agente novo**, que não recebe o relatório de quem construiu: recebe o código, o critério de pronto e a regra que vale.
- A missão do revisor é **achar erro**, não confirmar que funciona. Zero defeito só se declara mostrando tudo o que foi tentado.
- **Quem só revisa não edita.** A restrição vai no cabeçalho do agente (`tools: Read, Grep, Glob`), não só no texto: o que está no cabeçalho a ferramenta impõe, o que está no texto o agente pode esquecer.
- Revisão pede **só correção**: dizer ao revisor para deixar estilo de lado evita sugestão de abstração desnecessária.
- Cada achado vem com gravidade, `arquivo:linha`, passos para reproduzir e conserto sugerido. Confirmado separado de suspeita.
- A revisão segue a [Regra 1](01-modelo-por-tarefa.md): revisão de padrão em Sonnet; revisão de segurança no modelo forte.
- Vale para qualquer entrega, não só código: texto, página, vídeo, planilha, proposta. Para isso serve o agente `revisor`.
- Os agentes `revisor`, `qa-funcional`, `qa-exploratorio`, `qa-automacao` e `qa-seguranca` de [`../agentes/`](../agentes/LEIA-ME.md) já seguem esta regra.

## Fonte

- https://code.claude.com/docs/en/best-practices
