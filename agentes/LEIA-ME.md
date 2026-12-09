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

## O que todo agente traz (desde 09/12/2026)

- `model` e `effort` no cabeçalho: Haiku com esforço baixo; Sonnet e Opus com médio; `qa-seguranca` e `seguranca` com alto.
- A primeira linha do relatório diz o modelo usado, para o registro de uso ([Regra 12](../regras/12-medir-todo-mes.md)).
- Duas falhas na mesma verificação: o agente para e avisa que a tarefa precisa subir de nível ([Regra 6](../regras/06-piso-de-seguranca-e-subida-de-nivel.md)).
- `pesquisa-web` e `levantamento` têm a lista de ferramentas presa no cabeçalho (`tools`). Vale fazer o mesmo com `qa-funcional`, `qa-exploratorio` e `qa-seguranca` assim que se souber quais ferramentas de navegador e de banco o projeto usa: o que está no cabeçalho a ferramenta impõe, o que está no texto o agente pode esquecer ([Regra 10](../regras/10-revisao-independente.md)).
- Para delegar, usar o [modelo de briefing](../modelos/BRIEFING.md).
