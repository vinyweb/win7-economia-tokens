# Agentes prontos, cada um com o modelo certo

Copiados de um projeto real em 09/12/2026. O campo `model:` no cabeçalho de cada arquivo é o que aplica a [Regra 1](../regras/01-modelo-por-tarefa.md): ao chamar o agente pelo nome, ele já roda no modelo mais barato que dá conta.

| Agente | Modelo | Para quê |
|---|---|---|
| `pesquisa-web` | Haiku | pesquisa na web, leitura de página e documentação |
| `levantamento` | Haiku | busca e leitura no código, sem editar; devolve a conclusão |
| `mecanico` | Sonnet | tela a partir de padrão, testes, traduções, docs, conserto pequeno |
| `qa-funcional` | Sonnet | testa a função no navegador como o usuário usaria |
| `qa-exploratorio` | Sonnet | tenta quebrar fora do caminho feliz, acessibilidade |
| `qa-automacao` | Sonnet | escreve os testes que faltam (só arquivos de teste) |
| `construtor` | Opus | fase ou módulo novo, conserto com várias partes |
| `qa-seguranca` | Opus | ataca a função em instância local |
| `seguranca` | Fable | dados, isolamento, autenticação, permissão, pagamento, dado sensível |

## Como usar em outro projeto

1. Copiar os arquivos para `.claude/agents/` do projeto (a pasta `.claude/` fica fora do git).
2. Trocar o caminho `<pasta do projeto>` e as referências específicas (ADRs, `docs/SEGURANCA.md`, `npm run check`) pelas do projeto novo.
3. Colar no `AGENTS.md` o trecho da Regra 1.
4. Enquanto o Fable estiver vetado, trocar `model: fable` por `model: opus` no `seguranca`.
