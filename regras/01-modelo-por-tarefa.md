# Regra 1 — Modelo de IA por tarefa (troca de modelo conforme o que vai ser executado)

**Regra imutável do Owner, 04/12/2026.** Substitui o "Opus por padrão" de 29/11/2026 e a liberação do Fable de 03/12/2026.

Nas palavras do Owner:

> "coloque como regra imultável vamos usar todo os modelos exemplos tarefas que somente o fable consegue use ele tarefas que so o opus usa use ele mais tarefas que o sonnet consegue usar use ele e ate mesmo o haiku exemplo pesquisa na web e etc ... vamos economizar tokesns"

## O que diz

Cada tarefa vai ao modelo **mais barato que dá conta**. Todo subagente declara o modelo (`model`) explicitamente.

| Modelo | Tarefas |
|---|---|
| **Haiku** | pesquisa na web; leitura de página ou documentação; busca e levantamento de arquivos no código; resumos; conferências simples (versão, nome de pacote, contagem); tradução de chaves já escritas |
| **Sonnet** | trabalho mecânico e bem especificado: tela a partir de padrão pronto; testes; tradução dos textos; documentação de módulo; consertos pequenos com achado claro; revisão de padrão e de fase; junção de mensagens |
| **Opus** | construir uma fase ou um módulo novo; consertos com várias partes; decisões de desenho comuns |
| **Fable** | só o que exige o mais forte: desenho de dados; isolamento entre clientes (RLS); autenticação; permissão e alcance; pagamento; dado sensível (saúde, crianças, pastoral); revisão e auditoria de segurança; correção de achado de segurança |

## Fora do código

A regra vale para qualquer tarefa feita com IA, não só para programar. A tabela do Owner usa exemplos de sistema; o mesmo critério, em outras áreas (complemento de 09/12/2026):

| Modelo | Pesquisa e dados | Texto | Página, design e vídeo | Anúncio e campanha |
|---|---|---|---|---|
| **Haiku** | busca na web, leitura de documento, conferência de número, triagem de lista | resumo, extração de dados de um texto | inventário de arquivos e de materiais do cliente | leitura de relatório, listagem de campanhas |
| **Sonnet** | planilha a partir de modelo, limpeza de dados com regra clara | tradução, revisão, variações de um texto aprovado, legenda | seção a partir de padrão pronto, corte e legenda de vídeo com roteiro fechado, redimensionar peça | variações de anúncio aprovado, relatório no formato de sempre |
| **Opus** | análise com conclusão própria, comparação entre opções | texto original, roteiro, proposta | página ou identidade nova, edição de vídeo com decisão criativa | estrutura de campanha nova, estratégia |
| **Fable** | dado pessoal ou sensível (saúde, criança, documento de cliente) | contrato, texto com efeito jurídico, alegação de saúde | o que publica dado de cliente | o que move dinheiro ou vai ao ar sem revisão humana |

O teste é o mesmo em qualquer área: **o que acontece se sair errado?** Se dá para conferir e refazer barato, modelo barato. Se o erro custa dinheiro, expõe dado ou não tem volta, modelo forte.

## Como aplicar

- Na dúvida entre dois modelos, começar pelo mais barato e subir se o resultado vier fraco.
- Dividir a fase para que só a parte sensível vá ao Fable.
- Usar os agentes prontos de [`../agentes/`](../agentes/), que já trazem o modelo certo no cabeçalho.
- **Atenção:** `subagent_type: "fork"` ignora o modelo e roda no modelo da sessão. Para economizar, abrir agente novo (general-purpose ou um dos agentes prontos) com `model`, nunca fork.

## Atualizações

- **05/12/2026:** com o limite semanal do Fable em 82%, Fable vetado até o Owner liberar; o agente `seguranca` passa a rodar com `model: opus`.
- **05/12/2026, à tarde:** teto semanal de 65% → 80% → "sem teto" por ora. Se o limite acabar, quem clica em "redefinir uso" é o Owner, nunca o Claude. Continua valendo o modelo mais barato que dá conta.
- **09/12/2026:** Owner libera o Fable só para o agente `seguranca` e fixa o teto semanal em 80%.

## O que vale hoje (revisto em 09/12/2026)

- **A tabela acima vale inteira.** O que muda de semana para semana é o veto e o teto, abaixo.
- **Fable:** liberado pelo Owner em 09/12/2026, **só para o agente `seguranca`** (a parte sensível). O veto de 05/12 acabou. Condição automática: uso semanal do Fable acima de 80%, o `seguranca` roda com `model: opus` até a janela renovar; é a única exceção ao piso da [Regra 6](06-piso-de-seguranca-e-subida-de-nivel.md).
- **Teto semanal:** 80% do uso semanal do plano (Owner, 09/12/2026, [Regra 4](04-teto-de-consumo-semanal.md)). Substitui o "máximo 10%" de 06/12 e o "sem teto" de 05/12.
- **Subir e descer de modelo:** [Regra 6](06-piso-de-seguranca-e-subida-de-nivel.md).

## Trecho para colar no `AGENTS.md` de um projeto

```markdown
- **Modelo de IA por tarefa — regra imutável (Owner, 04/12/2026):** cada tarefa vai ao modelo **mais barato que dá conta**, para economizar tokens, e todo subagente declara o modelo. Os agentes prontos (`pesquisa-web` e `levantamento` em Haiku, `mecanico` e `revisor` em Sonnet, `construtor` em Opus, `seguranca` em Fable) ficam em `.claude/agents/`.
  - **Haiku:** pesquisa na web, leitura de página e documentação, busca e levantamento no código, resumo, conferência simples.
  - **Sonnet:** trabalho mecânico e bem especificado: tela a partir de padrão pronto, teste, tradução dos textos, documentação do módulo, conserto pequeno com achado claro, revisão de padrão e de fase.
  - **Opus:** construção de fase ou módulo novo, conserto com várias partes, desenho comum.
  - **Fable:** só o que exige o mais forte: desenho de dados, isolamento entre clientes, autenticação, permissão, pagamento, dado sensível, auditoria e revisão de segurança e correção de achado de segurança.
```
