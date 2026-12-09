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

## Como aplicar

- Na dúvida entre dois modelos, começar pelo mais barato e subir se o resultado vier fraco.
- Dividir a fase para que só a parte sensível vá ao Fable.
- Usar os agentes prontos de [`../agentes/`](../agentes/), que já trazem o modelo certo no cabeçalho.
- **Atenção:** `subagent_type: "fork"` ignora o modelo e roda no modelo da sessão. Para economizar, abrir agente novo (general-purpose ou um dos agentes prontos) com `model`, nunca fork.

## Atualizações

- **05/12/2026:** com o limite semanal do Fable em 82%, Fable vetado até o Owner liberar; o agente `seguranca` passa a rodar com `model: opus`.
- **05/12/2026, à tarde:** teto semanal de 65% → 80% → "sem teto" por ora. Se o limite acabar, quem clica em "redefinir uso" é o Owner, nunca o Claude. Continua valendo o modelo mais barato que dá conta.

## O que vale hoje (revisto em 09/12/2026)

- **A tabela acima vale inteira.** O que muda de semana para semana é o veto e o teto, abaixo.
- **Fable:** vetado em 05/12/2026 "até o Owner liberar". Este repositório não tem registro da liberação. Enquanto o veto valer, o agente `seguranca` roda com `model: opus`; é uma exceção ao piso da [Regra 6](06-piso-de-seguranca-e-subida-de-nivel.md), decidida pelo Owner. Quando ele liberar, anotar aqui a data e voltar o agente para `model: fable`.
- **Teto semanal:** pelas datas, o último registrado é "máximo 10%" (06/12/2026, [Regra 4](04-teto-de-consumo-semanal.md)), posterior ao "sem teto" de 05/12. Vale sempre o último que o Owner disse.
- **Subir e descer de modelo:** [Regra 6](06-piso-de-seguranca-e-subida-de-nivel.md).

## Trecho para colar no `AGENTS.md` de um projeto

```markdown
- **Modelo de IA por tarefa — regra imutável (Owner, 04/12/2026):** cada tarefa vai ao modelo **mais barato que dá conta**, para economizar tokens, e todo subagente declara o modelo. Os agentes prontos (`pesquisa-web` e `levantamento` em Haiku, `mecanico` em Sonnet, `construtor` em Opus, `seguranca` em Fable) ficam em `.claude/agents/`.
  - **Haiku:** pesquisa na web, leitura de página e documentação, busca e levantamento no código, resumo, conferência simples.
  - **Sonnet:** trabalho mecânico e bem especificado: tela a partir de padrão pronto, teste, tradução dos textos, documentação do módulo, conserto pequeno com achado claro, revisão de padrão e de fase.
  - **Opus:** construção de fase ou módulo novo, conserto com várias partes, desenho comum.
  - **Fable:** só o que exige o mais forte: desenho de dados, isolamento entre clientes, autenticação, permissão, pagamento, dado sensível, auditoria e revisão de segurança e correção de achado de segurança.
```
