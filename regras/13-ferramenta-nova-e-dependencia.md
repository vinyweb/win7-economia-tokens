# Regra 13 — Ferramenta nova é dependência

**Origem:** regra geral que saiu da [análise de 23/10/2026](../analises/2026-10-23-graphify-e-ferramentas-de-contexto.md), promovida a regra em 09/12/2026. Não é ordem direta do Owner; ele pode mudar ou revogar.

Toda skill, plugin, conector (MCP) ou gancho (hook) instalado no agente roda com as permissões dele. Promessa de "71x menos tokens" não é medição.

## Antes de instalar

- **Ler o arquivo** que será instalado. Skill e hook de terceiros são código não confiável até prova em contrário.
- **Origem oficial,** versão fixa, publicada há 14 dias ou mais.
- **Instalar no projeto,** não no usuário. Nada escreve no `~/.claude/CLAUDE.md` nem liga gancho global sem decisão registrada.
- **Um por vez.** Skills demais com nomes parecidos fazem o agente escolher a errada, e isso também gasta tokens.
- **Código de cliente não sai da máquina.** Ferramenta que manda o código para serviço de fora fica de fora.
- **Nenhuma ferramenta de economia aprova comando sozinha.** O que o agente perguntaria continua sendo perguntado.

## Medir antes de manter

- Ganho medido pelo próprio autor não conta. Comparar de 6 a 8 tarefas reais com e sem a ferramenta.
- Manter só se cortar pelo menos 30% dos tokens com o mesmo acerto.
- De projeto com licença restritiva, telemetria ou execução de código na máquina, aproveitar a ideia e escrever a versão própria.

## O que a pesquisa de 09/12/2026 achou

Não há medição independente e reproduzível de economia de tokens em nenhuma das coleções populares de agentes e skills. Servem como fonte de ideias, não como pacote a instalar:

| Repositório | Para que serve aqui |
|---|---|
| `anthropics/skills` | formato oficial de skill, carregada sob demanda |
| `anthropics/claude-plugins-official` | diretório oficial de plugins (os de terceiros ali dentro passam por esta regra) |
| `shanraisshan/claude-code-best-practice` (MIT) | exemplos de comandos, agentes, skills e ganchos |
| `wshobson/agents` (MIT) | agentes e skills com validação |
| `hesreallyhim/awesome-claude-code` | índice para procurar, não código |
