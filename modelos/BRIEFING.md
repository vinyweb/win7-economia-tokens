# Modelo de briefing para delegar uma tarefa

Copiar, preencher e passar ao agente (ou salvar em arquivo e passar o caminho). Aplica a [Regra 9](../regras/09-briefing-com-criterio-de-pronto.md).

```markdown
Modelo: <haiku | sonnet | opus | fable> — <por que este nível>

## Objetivo
<uma frase: o que entregar e para que vai servir>

## O que já se sabe
- <fato conferido, com arquivo:linha>
- <o que já foi tentado ou descartado, para não refazer>

## Onde mexer
- Pode: <arquivos, pastas>
- Não pode: <arquivos, pastas>
- Ramo, porta e banco: <...>

## Critério de pronto
- Comando: `<comando que prova>`
- Saída esperada: <o que tem de aparecer>

## Resposta
- Primeira linha: `Modelo: <id>`
- Depois: conclusão, evidência (comando e saída), o que ficou em aberto
- Tamanho máximo: <ex.: 300 palavras>
- Referências como `arquivo:linha`; não colar arquivo inteiro

## Limites
- <sem commit / sem push / sem migração / sem enviar dado para fora>
- Duas falhas na mesma verificação: parar e dizer que precisa subir de nível
```
