# Regra 8 — Leitura e saída econômicas

**Origem:** documentação oficial da Anthropic, conferida em 09/12/2026, e prática dos projetos. Não é ordem direta do Owner; ele pode mudar ou revogar.

## Como aplicar

- **Buscar antes de ler.** Achar o ponto com busca (Grep, Glob) e ler só o trecho. Arquivo grande nunca é lido inteiro sem motivo.
- **Não reler** arquivo que já está na conversa e não mudou.
- **Editar por trecho.** Substituição pontual, nunca reescrever o arquivo inteiro para mudar poucas linhas.
- **Saída volumosa entra filtrada.** De teste, build e log, só as falhas e as últimas linhas. O log inteiro fica em arquivo, com busca depois.
- **Pedido específico:** arquivo, função e critério de pronto. Pedido vago faz o agente varrer o repositório inteiro.
- **Tamanho da resposta se pede no pedido** ("até 200 palavras"). Esforço baixo não garante resposta curta.
- **Agente devolve conclusão,** com referências `arquivo:linha`, nunca o conteúdo dos arquivos (ver [Regra 5](05-verificacao-sem-repeticao.md)).

## Exemplo de filtro de saída

A documentação oficial traz um gancho (hook) que corta a saída dos testes antes de ela chegar ao modelo. A versão manual, sem instalar nada:

```bash
npm test > .tmp/teste.log 2>&1; grep -nE "FAIL|Error|✗" .tmp/teste.log | head -40; tail -n 30 .tmp/teste.log
```

Nenhum filtro pode aprovar comando sozinho: filtro só encurta o que volta.

## Fonte

- https://code.claude.com/docs/en/costs
