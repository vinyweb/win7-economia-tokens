# Regra 5 — Verificação completa uma vez só

Combinado nos briefings dos agentes do projeto (05/12/2026):

Vale para qualquer entrega: em código, a verificação completa é a bateria inteira de testes; em página, a conferência em todos os tamanhos de tela; em vídeo, a renderização final; em texto, a revisão de ponta a ponta. O que é caro roda uma vez, no fim.

- Não rodar a verificação completa (em projeto de código, por exemplo, `npm run check`) mais de uma vez sem motivo.
- Durante o trabalho, usar só o que a mudança afeta: `tsc`, lint e os testes tocados.
- A verificação completa roda **no fim**. Se ela falhar, consertar e rodar só o teste afetado.
- Não rodar mais de três verificações de banco ao mesmo tempo.
- Ao delegar, o agente devolve a **conclusão** e as referências `arquivo:linha`, nunca o conteúdo inteiro dos arquivos (é o que ocupa o contexto de quem recebe).
