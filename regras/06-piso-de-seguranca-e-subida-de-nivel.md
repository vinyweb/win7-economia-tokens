# Regra 6 — Piso de segurança e subida de nível

**Origem:** complemento da [Regra 1](01-modelo-por-tarefa.md), escrito em 09/12/2026 a partir da prática dos projetos e da documentação oficial da Anthropic. Não é ordem direta do Owner; ele pode mudar ou revogar.

Economia nunca vale mais que correção: o barato que erra e obriga a refazer saiu caro.

## Piso de segurança

- Tarefa que toque desenho de dados, isolamento entre clientes, autenticação, permissão, pagamento ou dado sensível roda **sempre no modelo mais forte liberado**. Pressa e orçamento não rebaixam esse piso.
- Fora do código, o piso é o mesmo: dado pessoal de cliente, saúde, criança, contrato, e tudo o que move dinheiro ou vai ao ar sem revisão humana.
- Só o Owner rebaixa o piso, e por escrito (hoje a única exceção é a do Fable acima de 80% na semana, anotada na Regra 1).
- Tarefa mista (tela nova que também mexe em permissão) é dividida: a parte sensível vai ao modelo forte, o resto ao modelo dela. Se não der para dividir, sobe tudo.

## Subir

- **Duas falhas na mesma verificação** (teste, build, revisão) no modelo atual: parar e subir um nível. Não insistir uma terceira vez no barato.
- Também sobe quando o resultado veio raso, inventado ou fora do pedido.
- Antes de subir, conferir se o problema era o pedido: depois de duas correções sem sucesso, a documentação oficial manda limpar a sessão e reescrever o pedido com o que se aprendeu, em vez de corrigir por cima.
- A subida vai anotada no relatório e no registro de uso: `subiu sonnet→opus: 2 falhas no teste X`.

## Descer

- Quando o trabalho virou mecânico, desce: o modelo forte desenhou o módulo; as telas que seguem o padrão vão ao `mecanico`.
- Subida que se repete no mesmo tipo de tarefa é sinal de que a tabela da Regra 1 está errada para aquele tipo: ajustar na revisão mensal ([Regra 12](12-medir-todo-mes.md)).

## Fonte

- https://code.claude.com/docs/en/best-practices (limpar e reescrever após duas correções; conferido em 09/12/2026)
