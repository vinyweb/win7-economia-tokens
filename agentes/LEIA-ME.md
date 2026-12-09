# Agentes prontos, cada um com o modelo certo

Dez agentes que servem a qualquer projeto: não trazem caminho, nome de sistema nem comando de um projeto específico. O campo `model:` no cabeçalho de cada arquivo é o que aplica a [Regra 1](../regras/01-modelo-por-tarefa.md): ao chamar o agente pelo nome, ele já roda no modelo mais barato que dá conta.

| Agente | Modelo | Esforço | Para quê |
|---|---|---|---|
| `pesquisa-web` | Haiku | baixo | pesquisa na web, leitura de página e documentação |
| `levantamento` | Haiku | baixo | busca e leitura nos arquivos do projeto, sem editar; devolve a conclusão |
| `mecanico` | Sonnet | baixo | trabalho a partir de padrão pronto: tela, teste, tradução, variação de texto, planilha, conserto pequeno |
| `revisor` | Sonnet | médio | revisão independente de qualquer entrega (código, texto, página, planilha); só lê |
| `qa-funcional` | Sonnet | médio | testa a função como o usuário final usaria |
| `qa-exploratorio` | Sonnet | médio | tenta quebrar fora do caminho feliz; acessibilidade |
| `qa-automacao` | Sonnet | médio | escreve os testes que faltam (só arquivos de teste) |
| `construtor` | Opus | médio | o que é novo: módulo, página, texto original, análise, conserto com várias partes |
| `qa-seguranca` | Opus | alto | ataca a função em instância local |
| `seguranca` | Fable | alto | dados, isolamento, autenticação, permissão, pagamento, dado sensível, o que move dinheiro |

## Como usar

1. Copiar os arquivos para `.claude/agents/` do projeto. Essa pasta costuma ficar fora do git: se a equipe precisa dos agentes, versionar `.claude/agents/` de propósito.
2. Não é preciso trocar caminho nenhum. O que é próprio do projeto (comando de verificação, regras de segurança, idiomas, ambiente de teste) fica no `AGENTS.md` ou `CLAUDE.md` dele, que todo agente lê antes de começar.
3. Colar no `AGENTS.md` o trecho que está no fim da Regra 1.
4. Se o uso semanal do Fable passar de 80%, trocar `model: fable` por `model: opus` no `seguranca` até a janela renovar ([Regra 1](../regras/01-modelo-por-tarefa.md)).
5. Copiar só os agentes que o projeto usa: a descrição de cada um entra no contexto de toda sessão. Projeto sem sistema (só páginas, textos, vídeos, campanhas) costuma precisar de `pesquisa-web`, `levantamento`, `mecanico`, `revisor`, `construtor` e `seguranca`.

## O que todo agente traz

- `model` e `effort` no cabeçalho.
- A primeira linha do relatório diz o modelo usado, para o registro de uso ([Regra 12](../regras/12-medir-todo-mes.md)).
- A regra de parar após duas falhas e avisar que a tarefa precisa subir de nível, em vez de insistir ([Regra 6](../regras/06-piso-de-seguranca-e-subida-de-nivel.md)).
- Quem só lê tem a lista de ferramentas presa (`tools`): `pesquisa-web`, `levantamento` e `revisor`. Quem testa e não conserta tem a edição bloqueada (`disallowedTools: Edit, NotebookEdit`): `qa-funcional`, `qa-exploratorio` e `qa-seguranca`; eles ainda gravam arquivo novo (relatório, print, teste de prova). O que está no cabeçalho a ferramenta impõe; o que está no texto o agente pode esquecer ([Regra 10](../regras/10-revisao-independente.md)).

Para delegar, usar o [modelo de briefing](../modelos/BRIEFING.md).
