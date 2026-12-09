# Regra 7 — Contexto enxuto

**Origem:** documentação oficial da Anthropic, conferida em 09/12/2026, e prática dos projetos. Não é ordem direta do Owner; ele pode mudar ou revogar.

O maior gasto não é a resposta: a cada mensagem o modelo relê tudo o que já está na sessão. Sessão longa que leu dez arquivos grandes paga esses arquivos de novo em toda mensagem.

## Como aplicar

- **Uma sessão por tarefa.** Ao trocar de assunto, `/clear` ou sessão nova. Antes de limpar, o estado vai para o `ESTADO.md` do projeto, nunca fica só na conversa.
- **Compactar com foco** quando a sessão ficar longa: `/compact manter as decisões de API e os testes que falham`, em vez de deixar a ferramenta compactar às cegas.
- **Arquivo de memória com até 200 linhas** (`CLAUDE.md`, `AGENTS.md`). Acima disso gasta mais contexto e o agente segue pior. Fluxo específico vai para skill, que só carrega quando usada, ou para regra por caminho em `.claude/rules/`, que só carrega quando o arquivo correspondente entra na conversa.
- **Exploração ampla vai para subagente barato** (`levantamento`, `pesquisa-web`): ele lê em janela própria e devolve só a conclusão. O contexto principal fica limpo.
- **Conectores e plugins sem uso no projeto, desligados.** Quando a linha de comando resolve (`gh`, `git`), preferir a linha de comando.
- **Descrições curtas** em agentes e skills: elas entram no contexto de toda sessão.
- **Não trocar de modelo nem de esforço no meio de uma sessão longa:** isso descarta o cache e a sessão inteira é relida a preço cheio. Decidir no início ou delegar a subagente.
- **Olhar o que ocupa a janela** com `/context` antes de culpar o modelo.

## Fontes

- https://code.claude.com/docs/en/costs
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/skills
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
