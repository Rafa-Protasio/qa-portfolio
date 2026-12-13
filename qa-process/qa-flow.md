# Proposta de fluxo de QA — PDV e ERP

**Objetivo:** nenhuma correção ou funcionalidade nova chega ao cliente sem passar por reteste/regressão, e nenhum bug volta por falta de validação.
**Sem ferramenta nova:** o fluxo funciona com a planilha atual e mensagens padronizadas. Quando a ferramenta interna da empresa existir, estes mesmos campos e status viram a especificação dela.

## O fluxo em 6 passos

1. **Registro** — Bug ou demanda entra com ID único (BUG-001, CT-PDV-02.2), sistema, módulo, passos para reproduzir, resultado atual e resultado esperado.
2. **Correção** — Desenvolvimento corrige e muda o status para **Ready for Retest**, informando a versão/build e o ambiente onde testar.
3. **Aviso** — Quem corrige avisa quem testa com a mensagem padrão abaixo. Sem aviso, a correção não é considerada entregue.
4. **Reteste** — QA muda o status para **In Test**, valida a correção na build informada e registra o resultado no histórico de execuções.
5. **Regressão** — QA roda o smoke dos fluxos críticos do módulo afetado para garantir que nada ao redor quebrou.
6. **Fechamento** — Passou: status **Closed**. Falhou: status **Reopened** com evidência, e o ciclo recomeça no passo 2.

## Status combinados

Fluxo principal:
`Open → In Analysis → In Progress → Ready for Retest → In Test → Closed`
Se falhar no reteste: `In Test → Reopened → In Progress` e o ciclo recomeça.

- **Open:** registrado, aguardando análise.
- **In Analysis:** desenvolvimento avaliando causa, impacto e prioridade.
- **In Progress:** correção ou desenvolvimento em andamento.
- **Ready for Retest:** corrigido e entregue para QA, com build e ambiente informados.
- **In Test:** QA está executando reteste e regressão agora. Evita a dúvida "já pegou ou ainda está na fila?".
- **Closed:** reteste aprovado.
- **Reopened:** reteste falhou, com evidência registrada.

Status de exceção, fora do fluxo principal:
- **Blocked:** travado por dependência, ambiente, acesso ou outra correção.
- **Awaiting Info:** aguardando informação de quem reportou, do cliente ou de quem define a regra.
- **Duplicate:** já existe outro registro do mesmo problema; indicar o ID original.
- **Not a Bug:** comportamento está de acordo com a regra; registrar a justificativa.
- **Deferred:** reconhecido, mas adiado por decisão de prioridade; registrar o motivo e, se houver, a versão prevista.

Demandas novas seguem o mesmo caminho, com requisito/critério de aceite anexado antes do desenvolvimento. Para funcionalidade nova, **Ready for Retest** pode ser lido como **Ready for Test**.

## Mensagem padrão de entrega para teste

```text
[Ready for Retest] BUG-___ — título curto
Sistema/módulo:
Versão/build:
Ambiente:
O que foi alterado:
Comportamento esperado agora:
Áreas relacionadas para regressão:
```

## O que cada um entrega

| Quem | Entrega |
|---|---|
| Desenvolvimento | Correção + build/ambiente + comportamento esperado + aviso |
| QA | Reteste + regressão do módulo + registro com evidência + fechamento ou reabertura |
| Ambos | Requisitos/critérios de aceite validados antes de testar funcionalidade nova |

## Regras simples

- Correção sem build informada volta para quem corrigiu.
- Bug só fecha depois de reteste aprovado; quem corrige não fecha o próprio bug.
- Funcionalidade nova só entra em teste com requisito ou critério de aceite, nem que seja a lista gerada por IA e validada.
- Urgência de cliente pode furar a fila, mas não pula o reteste: no mínimo smoke do fluxo afetado.
- Revisão rápida semanal de 15 minutos: bugs abertos, aguardando reteste e bloqueios.

## Piloto de 2 semanas

Aplicar o fluxo só aos bugs novos e às correções desse período, usando a planilha atual. Ao final, medir: quantas correções passaram por reteste, quantos bugs reabriram e quanto tempo cada etapa levou. Se funcionar, o fluxo vira padrão e a planilha vira a base de requisitos da ferramenta interna.

## Decisões para a reunião de 20 minutos

1. Aprovamos os status e a mensagem padrão de entrega?
2. Onde fica o registro oficial até a ferramenta interna existir: planilha compartilhada?
3. Quem gera/valida a lista de requisitos de cada módulo, começando pelo mais crítico?
4. Qual o prazo alvo entre "Ready for Retest" e o fechamento?
