# Regra 9 — Briefing completo, com critério de pronto

**Origem:** documentação oficial da Anthropic, conferida em 09/12/2026, e prática dos projetos. Não é ordem direta do Owner; ele pode mudar ou revogar.

O maior desperdício não é token de leitura: é o ciclo "tenta, erra, tenta de novo" de quem recebeu tarefa sem critério. Briefing curto demais também faz dois agentes repetirem o mesmo trabalho.

## O que todo briefing tem

1. **Objetivo** em uma frase, e para que o resultado vai servir.
2. **O que já se sabe e o que já foi descartado,** para o agente não refazer.
3. **Onde mexer e onde não mexer:** arquivos, pastas, ramo, porta e banco.
4. **Critério de pronto:** o comando que prova e a saída esperada.
5. **Formato da resposta:** primeira linha com o modelo, depois conclusão, evidência (comando e saída) e o que ficou em aberto; tamanho máximo.
6. **Limites:** o que não pode fazer (commit, push, migração, enviar dado para fora).

Modelo pronto em [`../modelos/BRIEFING.md`](../modelos/BRIEFING.md).

## Critério de pronto fora do código

| Entrega | O que prova que está pronta |
|---|---|
| Código | o comando de teste e a saída esperada |
| Pesquisa | cada fato com a fonte aberta, e o que não deu para conferir marcado |
| Texto | a lista do que tem de constar, o tamanho e o tom; nada inventado sobre o cliente |
| Página | print em tela de celular (375 px) e de computador, sem texto cortado, e os links funcionando |
| Vídeo | duração, formato e proporção pedidos; legenda conferida com a fala |
| Planilha e dados | os totais batendo com a fonte e a contagem de linhas |
| Campanha | conferência a seco do que será publicado, com orçamento, público e destino |

## Como aplicar

- Briefing grande vai **em arquivo**, e o agente recebe o caminho. Apontar para o documento em vez de colar o conteúdo.
- **Planejar antes de construir** em fase ou módulo novo (modo plano). Corrigir o rumo no plano custa uma fração de corrigir no código.
- **Caminho errado se corta cedo:** interromper e voltar ao ponto de restauração, não remendar por cima.
- Sem critério de pronto, a tarefa não é delegada.

## Fontes

- https://code.claude.com/docs/en/best-practices
- https://www.anthropic.com/engineering/multi-agent-research-system
