# Processo de QA que eu criei

## O problema

Trabalho como QA/suporte em uma empresa pequena, sem processo de testes definido.

Na prática, acontecia isto:

- Eu reportava um bug.
- O bug era corrigido.
- A correção não voltava para mim.
- Eu não fazia o reteste nem a regressão.
- A correção podia chegar ao cliente sem validação.

Também não havia uma lista de requisitos dos sistemas. Sem saber o comportamento esperado, fica difícil afirmar o que é bug.

## O que eu fiz

1. Criei uma planilha para organizar todo o processo de testes: requisitos, casos de teste, execuções, bugs, retestes e um painel com os números principais.
2. Criei um fluxo simples para cada bug:
   `Open → In Analysis → In Progress → Ready for Retest → In Test → Closed`
   Se o reteste falhar, o bug volta como `Reopened`.
3. Criei uma mensagem padrão para avisar quando uma correção estiver pronta para testar, com versão, ambiente e comportamento esperado.
4. Propus testar esse fluxo por duas semanas, sem precisar comprar ou adotar nenhuma ferramenta nova.

## O que eu aprendi

- Processo vem antes da ferramenta.
- Quem corrige um bug não deve fechar o próprio bug.
- Sem requisito ou critério de aceite, não dá para saber se um comportamento é bug.
- Uma proposta pequena e fácil de testar tem mais chance de ser aceita.

## Resultado

Preencher depois da reunião e das duas semanas de teste:

- Correções que passaram por reteste:
- Bugs que voltaram depois da correção:
- Requisitos documentados:
- O que foi aceito ou mudou no processo:

## Arquivos deste projeto

- Planilha de gestão de testes, sem dados da empresa.
- Proposta de fluxo de QA.
- Modelo de reporte de bug.

## Cuidados

Não publico nome da empresa, clientes, telas reais, dados de produção, senhas ou conversas internas. Publico apenas o processo que criei, os modelos vazios e os resultados em números gerais.
