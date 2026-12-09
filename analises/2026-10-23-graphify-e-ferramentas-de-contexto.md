# Análise de 23/10/2026 — Graphify e outras ferramentas que prometem poupar tokens

Pedido do Owner: "Por enquanto só a análise, não instala nada." **Nada foi instalado.**

## Graphify (`github.com/Graphify-Labs/graphify`, pacote `graphifyy`, com dois "y")

Promete "71x menos tokens" montando um mapa (grafo) do projeto.

**Veredito: não instalar do jeito que o guia ensina. No máximo, um teste isolado.**

- **Imaturo:** 6 meses e 262 versões publicadas. A mais nova que passava na quarentena de 14 dias era a 0.9.80.
- **`graphify install` escreve no `~/.claude/CLAUDE.md` global**, e o `uninstall` não apaga esse bloco. Instala também uma skill "para qualquer pergunta sobre código", que passa a valer em todos os projetos.
- **Falha de injeção de comando sem correção na skill `/graphify`** (issue #4309): monta comandos com texto dos arquivos do projeto. Com o Claude rodando sem pedir permissão, nada seria barrado.
- **Ganho não provado:**
  - o "71x" foi medido pelo próprio autor, em 52 arquivos;
  - um usuário acompanhou 14 dias em dois projetos TypeScript: o hook lembrou o Claude de usar o grafo cerca de 1.500 vezes e o Claude consultou o grafo zero vezes;
  - num teste de terceiros, o grep sozinho acertou 8 de 10 perguntas; com o Graphify, 5.
- Lido no código e nas issues (não conferido pessoalmente): o schema do Prisma fica fora do grafo e há bug com monorepo pnpm.

**Se um dia testar:**
1. Instalar a versão fixa `graphifyy==0.9.80`, **sem** `graphify install` e **sem** `/graphify`.
2. Gerar só o grafo do código, sem enviar nada para fora: `GRAPHIFY_BACKEND=none graphify extract . --code-only`.
3. Fazer numa cópia separada (worktree), numa pasta só (ex.: `apps/backend` de um monorepo).
4. Comparar 6 a 8 tarefas reais com e sem o grafo; manter só se cortar pelo menos 30% dos tokens com o mesmo acerto.

**Alternativa mais confiável para o mesmo problema:** o plugin oficial `typescript-lsp`, que acha definições e referências pelo próprio compilador.

## Outras citadas na mesma análise

| Ferramenta | O que faz | Veredito |
|---|---|---|
| **Context7** (`upstash/context7`) | o Claude consulta a documentação atual da biblioteca em vez da memória | ✅ vale; manda só o nome da biblioteca e a pergunta, não o código |
| **Serena** (`oraios/serena`), **claude-context** (`zilliztech/claude-context`), **code-review-graph** | busca semântica / mapa do código para gastar menos contexto | não avaliadas a fundo; mesma regra do Graphify: só teste isolado, dentro do projeto, medindo antes e depois |

## Regra geral que saiu daqui

Toda skill, plugin, MCP ou hook do agente é tratado como **dependência** (candidata DEP-AGENT-01 do Padrão): ler o arquivo antes de instalar, origem oficial, instalação no projeto por padrão, hook global só com ADR. Instalar um por vez: skills demais com nomes parecidos fazem o Claude escolher a errada — e isso também gasta tokens.

## Outro item guardado, nunca analisado

Numa planilha interna de links (30/09/2026) há um post do Instagram do perfil "O Guia da IA" sobre um "proxy" para "economizar bastante tokens" no Claude Code. Só o link foi guardado; nunca foi aberto nem avaliado.
