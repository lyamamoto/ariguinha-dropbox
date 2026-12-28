---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 3
week_title: "Banking & Treasury"
lesson_number: 11
lesson_id: "aqf-w03-l11"
title: "Balanço patrimonial de uma instituição financeira"
version: "0.1.0"
status: "draft"
guiding_question: "Onde aparecem os recursos, as obrigações, os resultados e os riscos que um banco assume ao realizar uma operação financeira?"
prerequisites: ["aqf-w01-l02", "aqf-w01-l03", "aqf-w01-l05", "aqf-w02-l06", "aqf-w02-l09", "aqf-w02-l10"]
learning_objectives:
  - "Interpretar ativos, passivos e patrimônio líquido na perspectiva de uma instituição financeira."
  - "Reconciliar os efeitos da concessão de crédito, dos depósitos, dos pagamentos e das captações em balanços bancários."
  - "Relacionar saldos de balanço, receitas e despesas financeiras, margem financeira e resultado."
  - "Distinguir patrimônio líquido, capital regulatório e liquidez, identificando como perdas de crédito e saídas de recursos afetam grandezas diferentes."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 45
  review_or_mentoring: 25
next_lesson_id: "aqf-w03-l12"
tags: ["balance sheet", "banking", "bank deposits", "capital", "liquidity", "net interest income"]
---

# Balanço patrimonial de uma instituição financeira

## 1. Motivação — O dinheiro na sua conta é de quem?

Imagine que você tenha R$ 20 mil em uma conta bancária. Para você, esse saldo é um ativo: um recurso que pode utilizar conforme as condições da conta.

Para o banco, entretanto, os mesmos R$ 20 mil representam uma obrigação. Se você transferir esse valor para outra instituição, o banco terá de liquidar o pagamento.

Agora imagine um financiamento de R$ 200 mil concedido pelo mesmo banco. Para o cliente que tomou o empréstimo, trata-se de uma dívida. Para o banco, é um ativo: um direito de receber pagamentos futuros.

Essa inversão de perspectiva é a chave para entender como um banco funciona. **O balanço patrimonial registra os recursos e direitos da instituição, as suas obrigações e a parcela residual atribuída aos proprietários.** Ao aprender a ler esse balanço, conseguimos entender quais atividades geram exposição, resultado e necessidade de funding.

Os valores e instituições dos exemplos são fictícios. Utilizamos modelos contábeis econômicos simplificados, sem reproduzir um plano de contas ou calcular requisitos regulatórios reais.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Interpretar ativos, passivos e patrimônio líquido na perspectiva de uma instituição financeira.
- Reconciliar os efeitos da concessão de crédito, dos depósitos, dos pagamentos e das captações em balanços bancários.
- Relacionar saldos de balanço, receitas e despesas financeiras, margem financeira e resultado.
- Distinguir patrimônio líquido, capital regulatório e liquidez, identificando como perdas de crédito e saídas de recursos afetam grandezas diferentes.

**Pré-requisitos principais:** Aulas 02, 03, 05, 06, 09 e 10.

## 3. A anatomia do balanço de um banco

Um balanço é uma fotografia dos saldos contábeis de uma entidade em determinada data. Seu princípio fundamental é:

$$
\mathrm{Ativos}=\mathrm{Passivos}+\mathrm{Patrimônio\ líquido}
$$

- **Ativos (A):** recursos controlados e direitos econômicos reconhecidos pela instituição.
- **Passivos (P):** obrigações reconhecidas perante terceiros, como depositantes e outros credores.
- **Patrimônio líquido (PL):** diferença residual entre os ativos e os passivos reconhecidos. Inclui, entre outros componentes, capital dos proprietários e resultados acumulados.

Na linguagem de balanço, por vezes chama-se todo o lado das fontes de recursos de “passivo”. Para evitar ambiguidade, nesta aula, P indica exclusivamente as obrigações, sem incluir PL.

Considere um banco fictício. Todos os valores da tabela estão em milhões de reais (R$ mi), na mesma data:

| Ativos | R$ mi | Passivos e patrimônio líquido | R$ mi |
|---|---:|---|---:|
| Caixa e reservas utilizáveis | 10 | Depósitos de clientes | 70 |
| Títulos financeiros | 30 | Captações institucionais e dívidas emitidas | 20 |
| Carteira de crédito | 60 | Patrimônio líquido | 10 |
| **Total de ativos** | **100** | **Total de passivos + PL** | **100** |

A instituição tem R$ 100 milhões de ativos, R$ 90 milhões de obrigações e R$ 10 milhões de patrimônio líquido. Esse patrimônio líquido não é necessariamente R$ 10 milhões de dinheiro livre em uma conta separada: é a parcela residual do valor contábil dos ativos depois das obrigações.

### O que encontramos em cada lado?

| Rubrica | Significado econômico para o banco |
|---|---|
| Caixa e reservas | Recursos monetários próprios. Um banco pode manter saldos no banco central e em outras instituições; alguns saldos têm restrições, por exemplo, relacionadas a recolhimentos compulsórios. |
| Carteira de crédito | Direitos de receber principal e juros dos tomadores, sujeitos a risco de inadimplência. |
| Títulos | Instrumentos de dívida e outros investimentos, sujeitos às condições de liquidez, risco e critérios de avaliação aplicáveis. |
| Derivativos | Direitos ou obrigações cujo valor depende do mercado e do contrato; podem aparecer como ativos ou passivos. |
| Depósitos e captações | Obrigações, com diferentes prazos, taxas, condições de resgate e moedas. |
| Patrimônio líquido | Participação residual dos proprietários, afetada por resultados, aportes, distribuições e outros movimentos patrimoniais. |

O banco não registra como seu ativo todo bem que custodia ou administra para clientes. Por exemplo, um título mantido em custódia por conta de um investidor não se torna automaticamente um investimento próprio da instituição custodiante. Importa identificar titularidade econômica, direitos e obrigações reconhecidos pela entidade.

> **Intuição** — O ativo mostra onde estão aplicados os recursos e quais direitos existem. O passivo mostra o que a instituição deve. O patrimônio líquido expressa a diferença contábil entre os dois. A relação é uma identidade, não uma garantia de que os ativos serão líquidos ou de que todas as obrigações poderão ser pagas no vencimento.

## 4. O balanço em movimento — Crédito, depósitos e pagamentos

Na Aula 03, vimos que um banco mantém contratos diferentes com depositantes e tomadores. Vamos agora observar o que acontece quando esses contratos são criados ou liquidados.

Suponha que um banco conceda R$ 20 milhões de novos empréstimos, creditando o valor nas contas dos tomadores na própria instituição. No momento da concessão, ignorando custos e perdas de crédito iniciais para isolar o mecanismo:

- Ativo: surge um direito de receber R$ 20 milhões (carteira de crédito aumenta).
- Passivo: surge um depósito de R$ 20 milhões (saldo devido aos tomadores aumenta).
- Patrimônio líquido: permanece constante. Conceder o principal do empréstimo não é obter um lucro de R$ 20 milhões.

Considere, para essa sequência, um banco com ativos iniciais de R$ 120 milhões (incluindo R$ 30 milhões de reservas utilizáveis), passivos de R$ 110 milhões e PL de R$ 10 milhões. Após a concessão, terá ativos de R$ 140 milhões e passivos de R$ 130 milhões. Os depósitos foram criados simultaneamente ao crédito, não por transferência de um depósito específico de outro cliente.

Mas, se os tomadores utilizarem R$ 15 milhões desses depósitos para pagar fornecedores com contas em outro banco, o primeiro banco terá de liquidar a transferência entre instituições. Supondo liquidação direta em reservas:

| Alteração | Banco que concedeu o crédito | Banco que recebe o pagamento |
|---|---:|---:|
| Reservas próprias | −R$ 15 mi | +R$ 15 mi |
| Depósitos de clientes | −R$ 15 mi | +R$ 15 mi |
| Carteira de crédito | Sem mudança nesta etapa | Sem mudança |
| Patrimônio líquido | Sem mudança | Sem mudança |

O empréstimo continua no ativo do banco que o concedeu. Os depósitos agora estão, em parte, em outra instituição. O dinheiro dos bancos para liquidar pagamentos entre si (reservas no banco central, nesse exemplo) é diferente dos depósitos dos clientes. Um banco comercial não cria saldos de reservas do banco central simplesmente realizando um lançamento de crédito aos clientes.

Finalmente, se um tomador usar parte do depósito que permaneceu no banco original para amortizar o principal do empréstimo, o ativo de crédito e o passivo de depósitos diminuirão simultaneamente. Se os recursos de pagamento estiverem em outro banco, haverá antes uma transferência de liquidação correspondente.

```aqf-widget
schema_version: "1.0"
id: two-banks-credit-and-payment
type: financial-simulator
title: "Como um empréstimo se transforma em um depósito — e depois em pagamento"
learning_objective: "Reconciliar balanços de dois bancos em cada etapa e distinguir dinheiro bancário de reservas interbancárias."
instruction: "Defina o novo crédito, a parcela transferida ao outro banco e a amortização com o depósito que ficou no banco original. Percorra as etapas de 0 a 3 e compare os dois balanços com os saldos iniciais."
data:
  kind: hypothetical
  scale: "Todos os montantes em milhões de reais (R$ mi)."
  bank_A_initial: {reserves: 30, securities: 20, loans: 70, deposits: 90, borrowing: 20, equity: 10}
  bank_B_initial: {reserves: 20, securities: 20, loans: 80, deposits: 100, borrowing: 10, equity: 10}
  stages:
    - {id: 0, label: "Abertura"}
    - {id: 1, label: "Concessão de crédito no Banco A"}
    - {id: 2, label: "Pagamento ao Banco B"}
    - {id: 3, label: "Amortização com saldo retido no Banco A"}
assumptions:
  - "Dois bancos comerciais fictícios A e B. Ativos e fontes de recursos iniciais de R$ 120 mi em cada banco. Reservas próprias no banco central são integralmente utilizáveis neste modelo."
  - "Novo empréstimo ao cliente de A cria depósito de igual valor em A. O cliente paga uma fração desse valor a um cliente de B; transferência liquidada integralmente em reservas de A para B. A parcela transferida nunca excede o novo empréstimo nem as reservas iniciais de A no domínio do widget."
  - "Na última etapa, o cliente de A utiliza a fração selecionada do novo depósito que restou em A para amortizar apenas principal; não usa depósitos antigos e não há transferência adicional. Não modelamos juros, perdas de crédito iniciais ou posteriores, tarifas, capital regulatório, tributos, outras transações ou restrições a reservas. Viabilidade contábil não implica autorização regulatória ou comercial para conceder crédito."
  - "As etapas são snapshots de uma sequência definida, não lançamentos incrementais ao mover sliders. Alterar qualquer controle recalcula toda a sequência a partir do mesmo balanço inicial."
inputs:
  - {id: loan, label: "Novo crédito concedido pelo Banco A", type: slider, unit: "R$ mi", min: 0, max: 30, step: 5, default: 20}
  - {id: transfer_pct, label: "Parcela do novo depósito transferida ao Banco B", type: slider, unit: "% do novo crédito", min: 0, max: 100, step: 25, default: 75}
  - {id: repay_pct, label: "Amortização com o depósito remanescente no Banco A", type: slider, unit: "% do saldo novo remanescente", min: 0, max: 100, step: 25, default: 50}
  - {id: stage, label: "Etapa do percurso", type: slider, unit: "etapa", min: 0, max: 3, step: 1, default: 2}
model:
  definitions:
    - {symbol: loan, unit: "R$ mi", meaning: "Principal programado do empréstimo"}
    - {symbol: transfer_pct, unit: "%", meaning: "Proporção do novo depósito a transferir"}
    - {symbol: repay_pct, unit: "%", meaning: "Proporção do depósito novo remanescente usada para amortizar principal"}
    - {symbol: stage, unit: "etapa", meaning: "0 abertura; 1 concessão; 2 transferência; 3 amortização"}
    - {symbol: planned_transfer, unit: "R$ mi", meaning: "Transferência prevista na etapa 2"}
    - {symbol: planned_repay, unit: "R$ mi", meaning: "Amortização prevista na etapa 3"}
    - {symbol: originated, unit: "R$ mi", meaning: "Crédito novo já concedido na etapa selecionada"}
    - {symbol: transferred, unit: "R$ mi", meaning: "Pagamento já liquidado de A para B"}
    - {symbol: repaid, unit: "R$ mi", meaning: "Principal já amortizado em A"}
    - {symbol: new_deposit_A, unit: "R$ mi", meaning: "Depósito novo ainda em A, após transferência e amortização efetivadas"}
    - {symbol: reserves_A, unit: "R$ mi", meaning: "Reservas próprias do Banco A"}
    - {symbol: securities_A, unit: "R$ mi", meaning: "Títulos do Banco A"}
    - {symbol: loans_A, unit: "R$ mi", meaning: "Ativo de crédito do Banco A"}
    - {symbol: deposits_A, unit: "R$ mi", meaning: "Depósitos de clientes no Banco A"}
    - {symbol: borrowing_A, unit: "R$ mi", meaning: "Outras dívidas do Banco A"}
    - {symbol: equity_A, unit: "R$ mi", meaning: "Patrimônio líquido do Banco A"}
    - {symbol: assets_A, unit: "R$ mi", meaning: "Total de ativos do Banco A"}
    - {symbol: liabilities_A, unit: "R$ mi", meaning: "Obrigações sem PL do Banco A"}
    - {symbol: sources_A, unit: "R$ mi", meaning: "Passivos + PL do Banco A"}
    - {symbol: reserves_B, unit: "R$ mi", meaning: "Reservas próprias do Banco B"}
    - {symbol: securities_B, unit: "R$ mi", meaning: "Títulos do Banco B"}
    - {symbol: loans_B, unit: "R$ mi", meaning: "Ativo de crédito do Banco B"}
    - {symbol: deposits_B, unit: "R$ mi", meaning: "Depósitos de clientes no Banco B"}
    - {symbol: borrowing_B, unit: "R$ mi", meaning: "Outras dívidas do Banco B"}
    - {symbol: equity_B, unit: "R$ mi", meaning: "Patrimônio líquido do Banco B"}
    - {symbol: assets_B, unit: "R$ mi", meaning: "Total de ativos do Banco B"}
    - {symbol: liabilities_B, unit: "R$ mi", meaning: "Obrigações sem PL do Banco B"}
    - {symbol: sources_B, unit: "R$ mi", meaning: "Passivos + PL do Banco B"}
    - {symbol: total_reserves, unit: "R$ mi", meaning: "Soma de reservas dos dois bancos neste universo"}
    - {symbol: total_deposits, unit: "R$ mi", meaning: "Soma de depósitos de clientes dos dois bancos"}
    - {symbol: delta_deposits, unit: "R$ mi", meaning: "Mudança em depósitos agregados frente ao estado inicial"}
    - {symbol: total_loans, unit: "R$ mi", meaning: "Soma das carteiras de crédito"}
    - {symbol: total_equity, unit: "R$ mi", meaning: "Soma de PL contábil dos dois bancos"}
  expressions:
    - {target: planned_transfer, formula: "loan*transfer_pct/100"}
    - {target: planned_repay, formula: "(loan-planned_transfer)*repay_pct/100"}
    - {target: originated, formula: "loan if stage>=1 else 0"}
    - {target: transferred, formula: "planned_transfer if stage>=2 else 0"}
    - {target: repaid, formula: "planned_repay if stage>=3 else 0"}
    - {target: new_deposit_A, formula: "originated-transferred-repaid"}
    - {target: reserves_A, formula: "30-transferred"}
    - {target: securities_A, formula: "20"}
    - {target: loans_A, formula: "70+originated-repaid"}
    - {target: deposits_A, formula: "90+new_deposit_A"}
    - {target: borrowing_A, formula: "20"}
    - {target: equity_A, formula: "10"}
    - {target: assets_A, formula: "reserves_A+securities_A+loans_A"}
    - {target: liabilities_A, formula: "deposits_A+borrowing_A"}
    - {target: sources_A, formula: "liabilities_A+equity_A"}
    - {target: reserves_B, formula: "20+transferred"}
    - {target: securities_B, formula: "20"}
    - {target: loans_B, formula: "80"}
    - {target: deposits_B, formula: "100+transferred"}
    - {target: borrowing_B, formula: "10"}
    - {target: equity_B, formula: "10"}
    - {target: assets_B, formula: "reserves_B+securities_B+loans_B"}
    - {target: liabilities_B, formula: "deposits_B+borrowing_B"}
    - {target: sources_B, formula: "liabilities_B+equity_B"}
    - {target: total_reserves, formula: "reserves_A+reserves_B"}
    - {target: total_deposits, formula: "deposits_A+deposits_B"}
    - {target: delta_deposits, formula: "total_deposits-190"}
    - {target: total_loans, formula: "loans_A+loans_B"}
    - {target: total_equity, formula: "equity_A+equity_B"}
visualization:
  kind: two-banks-balance-sheet
  layout: "Mostrar seletor de etapa com quatro posições discretas nomeadas (pode ser slider com quatro marcas e nome visível, não só o número). No desktop, dois painéis paralelos Banco A e Banco B. Cada painel contém duas colunas empilhadas, Ativos (reservas, títulos, crédito) e Passivos + PL (depósitos, outras dívidas, PL, este último com estilo próprio). Mesma escala vertical 0–150 R$ mi para as quatro colunas; linha de referência comum no total inicial 120. Rótulos de total acima das colunas, montantes de cada rubrica em legenda/tabela; não mostrar áreas fictícias se componente zero. Tabela para cada banco lado a lado com valor inicial, valor da etapa e variação com sinal. Na etapa 1, destacar entradas de crédito e depósitos +originated em A; na etapa 2, destacar reservas e depósitos −transferred em A e +transferred em B, seta única rotulada 'liquidação em reservas' de A para B, não desenhar a carteira de crédito como se transferida; na etapa 3, destacar queda de empréstimo e depósito −repaid dentro de A. Etapa 0 sem setas de movimento. Para cada etapa, mostrar os valores efetivamente registrados até ali, e identificar a programação de etapas posteriores como ainda não realizada. Métricas agregadas total de depósitos (e variação), total de reservas (constante) e PL agregado (constante); informação em texto e gráficos, não usar cor como único indicador. Mobile empilha bancos mantendo a mesma escala e tabela acessível."
outputs:
  - {id: originated, variable: originated, label: "Crédito novo já concedido", unit: "R$ mi", decimals: 4}
  - {id: transferred, variable: transferred, label: "Pagamento já liquidado A → B", unit: "R$ mi", decimals: 4}
  - {id: repaid, variable: repaid, label: "Principal já amortizado", unit: "R$ mi", decimals: 4}
  - {id: new_deposit_A, variable: new_deposit_A, label: "Novo depósito ainda em A", unit: "R$ mi", decimals: 4}
  - {id: assets_A, variable: assets_A, label: "Ativos A", unit: "R$ mi", decimals: 4}
  - {id: sources_A, variable: sources_A, label: "Passivos + PL A", unit: "R$ mi", decimals: 4}
  - {id: assets_B, variable: assets_B, label: "Ativos B", unit: "R$ mi", decimals: 4}
  - {id: sources_B, variable: sources_B, label: "Passivos + PL B", unit: "R$ mi", decimals: 4}
  - {id: total_deposits, variable: total_deposits, label: "Depósitos agregados", unit: "R$ mi", decimals: 4}
  - {id: delta_deposits, variable: delta_deposits, label: "Variação dos depósitos agregados", unit: "R$ mi", decimals: 4}
  - {id: total_reserves, variable: total_reserves, label: "Reservas agregadas", unit: "R$ mi", decimals: 4}
  - {id: total_equity, variable: total_equity, label: "PL agregado", unit: "R$ mi", decimals: 4}
behavior:
  update: "A etapa é inteiro 0–3 com nome conforme data.stages. As expressões condicionais são seleções (condição ? valor : 0). Recalcular a partir do balanço de abertura, nunca acumular lançamentos pela navegação; mover de etapa para trás restaura exatamente o snapshot correspondente. Atualizar totais, rubricas, variações, setas e cartões juntos. Etapa 0 ignora operações ainda não efetivadas e mostra a programação selecionada separadamente; etapa 1 ignora parâmetros de transferência e amortização nos saldos; etapa 2 não inclui amortização; etapa 3 inclui todos os lançamentos. Mostrar zero quando não há fluxo; quando reservas_A=0, aviso de ausência de folga naquele recurso no modelo, sem interpretar como instituição habilitada a operar sem reservas. Não arredondar intermediários; rótulos compactos retiram zeros decimais finais sem alterar valores."
  reset: true
  invalid_input: "Não aceitar valor não numérico ou fora do domínio/passo de qualquer controle; manter último estado válido. Etapa só admite 0,1,2,3."
  persistence: false
experiments:
  - action: "Use crédito R$ 20 mi, transferência 75% e amortização 50%; navegue pelas etapas 0, 1, 2 e 3."
    question: "Quando aumentam e quando diminuem os depósitos agregados?"
    expected_insight: "De 190 para 210 após crédito, continuam 210 na transferência de R$ 15 mi, caem a 207,5 após amortização de R$ 2,5 mi. Reservas agregadas ficam sempre em 50."
  - action: "Na etapa 2, compare transferir 0% e 100% de um empréstimo de R$ 20 mi."
    question: "A transferência altera o principal do crédito ou o total de reservas dos dois?"
    expected_insight: "Não. Crédito de A permanece em 90; reserva de A cai de 30 para 10, a de B sobe de 20 para 40. Depósitos migram entre bancos."
  - action: "Com crédito R$ 30 mi e transferência zero, escolha amortização 100% e etapa 3."
    question: "Qual é o efeito sobre os balanços após a devolução integral do principal com o depósito recém-criado?"
    expected_insight: "Todas as rubricas voltam ao estado inicial, porque não houve juros ou outros fluxos no modelo."
fallback:
  description: "Em R$ mi, A inicialmente tem ativos (reservas 30, títulos 20, crédito 70), passivos 90 em depósitos e 20 em outras dívidas, PL 10. B tem ativos (reservas 20, títulos 20, crédito 80), depósitos 100, outras dívidas 10, PL 10. Estado padrão: crédito novo 20; transferência 15; etapa 2 antes da amortização de 2,5 programada. A: reservas 15, títulos 20, crédito 90; depósitos 95, outras dívidas 20, PL 10, total 125. B: reservas 35, títulos 20, crédito 80; depósitos 115, outras dívidas 10, PL 10, total 135. Depósitos agregados 210 (aumento de 20); reservas 50 e PL 20, ambos inalterados."
  default_inputs: {loan: 20, transfer_pct: 75, repay_pct: 50, stage: 2}
  default_outputs: {planned_transfer: 15, planned_repay: 2.5, originated: 20, transferred: 15, repaid: 0, new_deposit_A: 5, reserves_A: 15, securities_A: 20, loans_A: 90, deposits_A: 95, borrowing_A: 20, equity_A: 10, assets_A: 125, liabilities_A: 115, sources_A: 125, reserves_B: 35, securities_B: 20, loans_B: 80, deposits_B: 115, borrowing_B: 10, equity_B: 10, assets_B: 135, liabilities_B: 125, sources_B: 135, total_reserves: 50, total_deposits: 210, delta_deposits: 20, total_loans: 170, total_equity: 20}
  alternative_text: "O empréstimo aumenta simultaneamente o ativo de crédito e o passivo de depósitos de A. O pagamento desloca reservas e depósitos para B, mas não o empréstimo. A amortização com depósito em A reduz o crédito e os depósitos."
validation:
  numerical_cases:
    - {name: baseline, inputs: {loan: 20, transfer_pct: 75, repay_pct: 50, stage: 2}, expected: {planned_repay: 2.5, originated: 20, transferred: 15, repaid: 0, new_deposit_A: 5, reserves_A: 15, loans_A: 90, deposits_A: 95, assets_A: 125, sources_A: 125, reserves_B: 35, deposits_B: 115, assets_B: 135, sources_B: 135, total_reserves: 50, total_deposits: 210, total_equity: 20}, tolerance: 0.000001}
    - {name: opening, inputs: {loan: 20, transfer_pct: 75, repay_pct: 50, stage: 0}, expected: {originated: 0, transferred: 0, repaid: 0, assets_A: 120, sources_A: 120, assets_B: 120, sources_B: 120, total_deposits: 190, total_reserves: 50}, tolerance: 0.000001}
    - {name: origination, inputs: {loan: 20, transfer_pct: 75, repay_pct: 50, stage: 1}, expected: {originated: 20, transferred: 0, repaid: 0, reserves_A: 30, loans_A: 90, deposits_A: 110, assets_A: 140, sources_A: 140, assets_B: 120, total_deposits: 210, total_reserves: 50}, tolerance: 0.000001}
    - {name: partial_repayment, inputs: {loan: 20, transfer_pct: 75, repay_pct: 50, stage: 3}, expected: {repaid: 2.5, new_deposit_A: 2.5, loans_A: 87.5, deposits_A: 92.5, assets_A: 122.5, sources_A: 122.5, assets_B: 135, total_deposits: 207.5, total_reserves: 50, total_equity: 20}, tolerance: 0.000001}
    - {name: full_repayment, inputs: {loan: 30, transfer_pct: 0, repay_pct: 100, stage: 3}, expected: {originated: 30, transferred: 0, repaid: 30, loans_A: 70, deposits_A: 90, assets_A: 120, sources_A: 120, assets_B: 120, total_deposits: 190}, tolerance: 0.000001}
    - {name: all_transferred, inputs: {loan: 30, transfer_pct: 100, repay_pct: 100, stage: 3}, expected: {transferred: 30, repaid: 0, new_deposit_A: 0, reserves_A: 0, reserves_B: 50, loans_A: 100, deposits_A: 90, assets_A: 120, assets_B: 150, sources_B: 150, total_deposits: 220}, tolerance: 0.000001}
    - {name: zero_credit, inputs: {loan: 0, transfer_pct: 100, repay_pct: 100, stage: 3}, expected: {originated: 0, transferred: 0, repaid: 0, assets_A: 120, assets_B: 120, total_deposits: 190, total_equity: 20, total_reserves: 50}, tolerance: 0.000001}
  invariants:
    - "assets_A=sources_A; assets_B=sources_B; total_reserves=50; total_equity=20."
    - "total_deposits=190+originated-repaid; total_loans=150+originated-repaid; total_deposits-total_loans=40."
    - "Todos os saldos não negativos, totais por banco entre R$ 120 e R$ 150 mi. Transferência nunca produz novos depósitos agregados nem altera principal de crédito."
    - "planned_repay nunca excede loan-planned_transfer; repaid efetivado só na etapa 3."
  interactions:
    - "Verificar avanço e retorno de etapas e mudança de parâmetros em qualquer etapa sem duplicar registros."
    - "Com transferência integral, amortização com depósito remanescente é zero independentemente de repay_pct; com loan=0 todas as operações zeram. Neste caso, controles percentuais permanecem válidos e resultado zero deve ser explicado."
    - "Restaurar volta aos defaults e etapa 2; permitir teclado e tabela com mesma escala para comparação."
```

O exemplo ajuda a evitar dois equívocos. Bancos não precisam identificar previamente o depósito de um poupador específico para cada empréstimo que concedem. Tampouco podem expandir crédito sem limites: precisam administrar o risco de crédito, a capacidade de liquidar pagamentos, a rentabilidade, o funding e as exigências prudenciais.

A criação de moeda bancária não representa, por si só, criação de riqueza líquida. O depósito novo tem como contrapartida uma dívida do tomador.

### Outras operações em linguagem de balanço

| Operação realizada pelo banco | Efeito simplificado |
|---|---|
| Receber depósito por transferência de outro banco | Aumentam reservas e depósitos. |
| Captar R$ 10 mi via emissão de dívida paga em caixa | Aumentam reservas/caixa e passivos de captação em R$ 10 mi. |
| Comprar título à vista com caixa próprio | Diminuem caixa e aumentam títulos; composição do ativo muda. |
| Receber novo aporte de capital dos acionistas em dinheiro | Aumentam caixa e patrimônio líquido; não há receita operacional. |
| Amortizar dívida própria em caixa | Diminuem caixa e passivo de financiamento. |
| Reconhecer perda de crédito, sem recebimento compensatório | Diminui ativo líquido de crédito e, por meio do resultado, o PL, mantendo os demais componentes. |

Essas operações preservam a identidade contábil. Não é necessário que toda operação aumente ou diminua o tamanho do balanço: algumas apenas mudam sua composição. Da mesma forma, um aumento de caixa pode vir de dívida ou aporte, não necessariamente de lucro.

## 5. Como o balanço gera resultado financeiro?

Se uma instituição possui títulos e operações de crédito que pagam juros, e capta recursos por meio de depósitos remunerados e outras dívidas, ela pode obter resultado a partir da diferença entre suas receitas e despesas financeiras.

Retomemos o banco da seção 3, agora utilizando seus valores como saldos médios de referência de um ano. Suponha juros anuais sobre a base indicada, sem capitalizações durante o período e sem mudança de saldos. O caixa de R$ 10 milhões não é remunerado neste modelo.

| Componente | Saldo de referência (R$ mi) | Taxa a.a. | Juros no ano (R$ mi) |
|---|---:|---:|---:|
| Carteira de crédito | 60 | 14% | +8,4 |
| Títulos | 30 | 8% | +2,4 |
| Depósitos | 70 | 8% | −5,6 |
| Outras dívidas | 20 | 10% | −2,0 |
| **Resultado líquido de juros** | | | **+3,2** |

Essa diferença é frequentemente chamada de *net interest income* (NII). Medidas contábeis e gerenciais de margem financeira podem ter escopos diferentes; aqui utilizamos exclusivamente receitas de juros menos despesas de juros.

Podemos relacioná-la ao volume médio de ativos que geram juros. A *net interest margin* (NIM) é uma medida relativa, definida no modelo como:

$$
\mathrm{NIM} = \frac{\mathrm{NII\ anual}}{\mathrm{Ativos\ remunerados\ médios}}
$$

Nesse exemplo, a base de ativos remunerados é R$ 90 milhões. A NIM é de aproximadamente 3,56% ao ano. Não é simplesmente a taxa de empréstimos menos a taxa de depósitos: existem produtos com taxas distintas, diferentes tamanhos de saldos e recursos que não geram juros.

O NII não é o lucro do banco. Vamos adicionar R$ 600 mil de outras receitas líquidas diretamente relacionadas a serviços, R$ 1,5 milhão de despesas operacionais e R$ 1,2 milhão de perdas de crédito reconhecidas no período. O resultado antes de impostos fica em:

R$ 3,2 mi + R$ 0,6 mi − R$ 1,5 mi − R$ 1,2 mi = **R$ 1,1 milhão**.

As perdas esperadas de crédito reconhecidas contabilmente podem reduzir o valor líquido da carteira antes que o tomador efetivamente deixe de pagar. No nosso cálculo, a despesa de crédito é uma hipótese de cenário, e não o resultado de um modelo regulatório ou contábil de perda esperada.

```aqf-widget
schema_version: "1.0"
id: bank-income-bridge
type: financial-simulator
title: "Da receita de juros ao resultado do banco"
learning_objective: "Calcular NII, NIM e resultado antes dos impostos, observando como juros de ativos, captação e perdas de crédito afetam grandezas distintas."
instruction: "Altere taxas médias de crédito e captação e a despesa de crédito do ano. Observe a formação da margem de juros e do resultado, sem mudar os saldos de referência."
data:
  kind: hypothetical
  scale: "Montantes em R$ mi e taxas em % a.a."
  average_assets: {non_interest_bearing_cash: 10, securities: 30, loans: 60}
  funding_reference: {deposits: 70, other_borrowing: 20, equity: 10}
  security_yield_pct: 8
  other_net_revenue_BRL_mi: 0.6
  operating_expenses_BRL_mi: 1.5
assumptions:
  - "Exercício anual estático de resultado com saldos médios de referência fixos (R$ 100 mi de ativos totais, R$ 90 mi remunerados, R$ 90 mi de passivos e R$ 10 mi de PL de referência). Não é uma projeção dinâmica de balanço; taxas incidem sobre saldos fixos durante um ano e não representam taxas oferecidas em mercado."
  - "Caixa sem remuneração; títulos rendem 8% a.a. A despesa de crédito é simulada como percentual do saldo de empréstimos de R$ 60 mi neste ano, não como probabilidade de default nem como perda já paga em caixa."
  - "Outras receitas líquidas de serviços fixas de R$ 0,6 mi, despesas operacionais R$ 1,5 mi. Ignorar impostos, resultados de negociação, variações de valor justo e outras linhas não modeladas. NIM anual é NII anual sobre ativos remunerados médios; resultado antes de impostos relativo ao PL de referência é apenas indicador didático, não ROE líquido divulgado."
inputs:
  - {id: loan_yield_pct, label: "Taxa da carteira de crédito", type: slider, unit: "% a.a.", min: 8, max: 18, step: 2, default: 14}
  - {id: deposit_cost_pct, label: "Custo médio dos depósitos", type: slider, unit: "% a.a.", min: 4, max: 12, step: 2, default: 8}
  - {id: borrowing_cost_pct, label: "Custo das demais captações", type: slider, unit: "% a.a.", min: 6, max: 14, step: 2, default: 10}
  - {id: credit_expense_pct, label: "Despesa de crédito em relação à carteira", type: slider, unit: "% no ano", min: 0, max: 8, step: 1, default: 2}
model:
  definitions:
    - {symbol: loan_yield_pct, unit: "% a.a.", meaning: "Taxa anual sobre saldo médio de crédito"}
    - {symbol: deposit_cost_pct, unit: "% a.a.", meaning: "Taxa anual de remuneração média dos depósitos"}
    - {symbol: borrowing_cost_pct, unit: "% a.a.", meaning: "Taxa anual de custo médio das outras dívidas"}
    - {symbol: credit_expense_pct, unit: "% no ano", meaning: "Despesa de crédito reconhecida como fração do saldo de empréstimos"}
    - {symbol: loan_interest, unit: "R$ mi", meaning: "Receitas de juros de crédito no ano"}
    - {symbol: security_interest, unit: "R$ mi", meaning: "Receitas de juros de títulos no ano"}
    - {symbol: interest_income, unit: "R$ mi", meaning: "Receitas de juros totais no ano"}
    - {symbol: deposit_interest, unit: "R$ mi", meaning: "Despesas de juros de depósitos (magnitude positiva)"}
    - {symbol: borrowing_interest, unit: "R$ mi", meaning: "Despesas de juros de outras captações (magnitude positiva)"}
    - {symbol: interest_expense, unit: "R$ mi", meaning: "Despesas totais de juros (magnitude positiva)"}
    - {symbol: nii, unit: "R$ mi", meaning: "Resultado líquido de juros anual"}
    - {symbol: earning_assets, unit: "R$ mi", meaning: "Ativos remunerados médios"}
    - {symbol: nim_pct, unit: "% a.a.", meaning: "NII anual dividido pelos ativos remunerados médios"}
    - {symbol: other_net_revenue, unit: "R$ mi", meaning: "Outras receitas líquidas de serviços"}
    - {symbol: opex, unit: "R$ mi", meaning: "Despesas operacionais em magnitude positiva"}
    - {symbol: credit_expense, unit: "R$ mi", meaning: "Despesa de crédito reconhecida em magnitude positiva"}
    - {symbol: pre_tax_profit, unit: "R$ mi", meaning: "Resultado anual antes dos impostos e demais linhas não modeladas"}
    - {symbol: pre_tax_on_equity_pct, unit: "% no ano", meaning: "Resultado antes de impostos dividido pelo PL de referência de R$ 10 mi"}
  expressions:
    - {target: loan_interest, formula: "60*loan_yield_pct/100"}
    - {target: security_interest, formula: "30*8/100"}
    - {target: interest_income, formula: "loan_interest+security_interest"}
    - {target: deposit_interest, formula: "70*deposit_cost_pct/100"}
    - {target: borrowing_interest, formula: "20*borrowing_cost_pct/100"}
    - {target: interest_expense, formula: "deposit_interest+borrowing_interest"}
    - {target: nii, formula: "interest_income-interest_expense"}
    - {target: earning_assets, formula: "90"}
    - {target: nim_pct, formula: "100*nii/earning_assets"}
    - {target: other_net_revenue, formula: "0.6"}
    - {target: opex, formula: "1.5"}
    - {target: credit_expense, formula: "60*credit_expense_pct/100"}
    - {target: pre_tax_profit, formula: "nii+other_net_revenue-opex-credit_expense"}
    - {target: pre_tax_on_equity_pct, formula: "100*pre_tax_profit/10"}
visualization:
  kind: bank-income-waterfall
  layout: "Waterfall em R$ mi com eixo fixo de −10 a +14 e linha zero. Sete colunas: receita total de juros (0→interest_income), despesa de juros (delta −interest_expense, da receita até nii), NII (subtotal de 0 a nii), outras receitas (delta +other_net_revenue), despesas operacionais (delta −opex), despesa de crédito (delta −credit_expense), resultado antes de impostos (subtotal de 0 a pre_tax_profit). Conectores nos saldos cumulativos; se subtotal negativo, barra parte de zero para baixo. Colunas de deltas atravessando zero devem ser desenhadas corretamente com um segmento contínuo entre valores de início/fim; zero sem área artificial. Não somar subtotais aos fluxos. Ao lado ou abaixo, tabela compacta de saldos médios, taxas e juros de empréstimos, títulos, depósitos e outras dívidas para identificar a origem da receita e despesa. Cartões NII em R$ mi, NIM em % a.a., resultado antes dos impostos em R$ mi; retorno antes de impostos sobre PL de referência como medida secundária claramente rotulada. Maiores receitas/despesas e prejuízos indicados por sinal e texto. Mobile empilha, com fallback de tabela acessível para todas as parcelas."
outputs:
  - {id: loan_interest, variable: loan_interest, label: "Juros da carteira de crédito", unit: "R$ mi", decimals: 2}
  - {id: security_interest, variable: security_interest, label: "Juros dos títulos", unit: "R$ mi", decimals: 2}
  - {id: deposit_interest, variable: deposit_interest, label: "Despesa de juros de depósitos", unit: "R$ mi", decimals: 2}
  - {id: borrowing_interest, variable: borrowing_interest, label: "Despesa de juros das demais captações", unit: "R$ mi", decimals: 2}
  - {id: nii, variable: nii, label: "Resultado líquido de juros (NII)", unit: "R$ mi", decimals: 2}
  - {id: nim, variable: nim_pct, label: "NIM anual", unit: "% a.a.", decimals: 2}
  - {id: credit_expense, variable: credit_expense, label: "Despesa reconhecida de crédito", unit: "R$ mi", decimals: 2}
  - {id: pre_tax_profit, variable: pre_tax_profit, label: "Resultado antes dos impostos", unit: "R$ mi", decimals: 2}
  - {id: pre_tax_on_equity, variable: pre_tax_on_equity_pct, label: "Resultado pré-impostos / PL de referência", unit: "% no ano", decimals: 2}
behavior:
  update: "Recalcular fluxos com toda a precisão; as despesas são calculadas em magnitudes positivas e subtraídas uma única vez no waterfall. Renderizar o subtotal NII de 0 a nii, mantendo o nível cumulativo inalterado ao passar por ele. Recompor lucro pela soma algébrica. Não mover a base de ativos remunerados ou projetar capital final por conta dos fluxos. Usar escala fixa e mensagens coerentes: resultado negativo, zero ou positivo (tratar pequenas imprecisões de ponto flutuante próximas de zero com tolerância de R$ 0,000001 mi apenas para estado/signo)."
  reset: true
  invalid_input: "Rejeitar valor fora do intervalo ou passo, não numérico ou não finito; manter estado anterior e informar."
  persistence: false
experiments:
  - action: "Mantenha as taxas padrão e altere a despesa de crédito de 2% para 4%."
    question: "A margem de juros se altera? E o resultado antes de impostos?"
    expected_insight: "NII permanece R$ 3,2 mi; NIM permanece 3,56% a.a.; a despesa passa de R$ 1,2 mi a R$ 2,4 mi e o resultado de +R$ 1,1 mi para −R$ 0,1 mi."
  - action: "Use carteira de crédito 14%, outras captações 10%, despesa de crédito 2%; aumente custo dos depósitos de 8% para 10%."
    question: "Por que o aumento de 2 pontos percentuais no custo de uma única fonte não reduz necessariamente a NIM em 2 pontos?"
    expected_insight: "A despesa se eleva em R$ 1,4 mi sobre R$ 70 mi de depósitos. A NIM reduz aproximadamente 1,56 ponto percentual porque a base remunerada é R$ 90 mi."
  - action: "Configure crédito 10%, depósitos 8%, outras captações 14%, despesa de crédito 2%."
    question: "É possível ter NII zero e ainda assim registrar prejuízo?"
    expected_insight: "Receitas e despesas de juros são ambas R$ 8,4 mi. NII=0, mas resultado antes dos impostos é −R$ 2,1 mi devido às outras linhas."
fallback:
  description: "Saldos médios de referência: crédito 60 mi (14%), títulos 30 mi (8%), depósitos 70 mi (8%), outras dívidas 20 mi (10%). Receita de juros 10,8 mi, despesa 7,6 mi, NII 3,2 mi, NIM 3,56% a.a. Outras receitas +0,6 mi, despesa operacional −1,5 mi e despesa de crédito −1,2 mi (2% de 60 mi). Resultado antes dos impostos 1,1 mi, equivalente a 11% do PL de referência de 10 mi (não ROE líquido)."
  default_inputs: {loan_yield_pct: 14, deposit_cost_pct: 8, borrowing_cost_pct: 10, credit_expense_pct: 2}
  default_outputs: {loan_interest: 8.4, security_interest: 2.4, interest_income: 10.8, deposit_interest: 5.6, borrowing_interest: 2, interest_expense: 7.6, nii: 3.2, earning_assets: 90, nim_pct: 3.55555555555556, other_net_revenue: 0.6, opex: 1.5, credit_expense: 1.2, pre_tax_profit: 1.1, pre_tax_on_equity_pct: 11}
  alternative_text: "O NII resulta das receitas menos despesas de juros, e o resultado antes dos impostos acrescenta outras receitas e deduz despesas operacionais e de crédito. A NIM utiliza a base remunerada média."
validation:
  numerical_cases:
    - {name: baseline, inputs: {loan_yield_pct: 14, deposit_cost_pct: 8, borrowing_cost_pct: 10, credit_expense_pct: 2}, expected: {interest_income: 10.8, interest_expense: 7.6, nii: 3.2, nim_pct: 3.55555555555556, credit_expense: 1.2, pre_tax_profit: 1.1, pre_tax_on_equity_pct: 11}, tolerance: 0.000001}
    - {name: more_credit_losses, inputs: {loan_yield_pct: 14, deposit_cost_pct: 8, borrowing_cost_pct: 10, credit_expense_pct: 4}, expected: {nii: 3.2, nim_pct: 3.55555555555556, credit_expense: 2.4, pre_tax_profit: -0.1, pre_tax_on_equity_pct: -1}, tolerance: 0.000001}
    - {name: costlier_deposits, inputs: {loan_yield_pct: 14, deposit_cost_pct: 10, borrowing_cost_pct: 10, credit_expense_pct: 2}, expected: {deposit_interest: 7, interest_expense: 9, nii: 1.8, nim_pct: 2, pre_tax_profit: -0.3, pre_tax_on_equity_pct: -3}, tolerance: 0.000001}
    - {name: zero_nii, inputs: {loan_yield_pct: 10, deposit_cost_pct: 8, borrowing_cost_pct: 14, credit_expense_pct: 2}, expected: {interest_income: 8.4, interest_expense: 8.4, nii: 0, nim_pct: 0, pre_tax_profit: -2.1}, tolerance: 0.000001}
    - {name: no_losses, inputs: {loan_yield_pct: 14, deposit_cost_pct: 8, borrowing_cost_pct: 10, credit_expense_pct: 0}, expected: {nii: 3.2, credit_expense: 0, pre_tax_profit: 2.3, pre_tax_on_equity_pct: 23}, tolerance: 0.000001}
    - {name: best_in_domain, inputs: {loan_yield_pct: 18, deposit_cost_pct: 4, borrowing_cost_pct: 6, credit_expense_pct: 0}, expected: {interest_income: 13.2, interest_expense: 4, nii: 9.2, nim_pct: 10.2222222222222, pre_tax_profit: 8.3, pre_tax_on_equity_pct: 83}, tolerance: 0.000001}
    - {name: worst_in_domain, inputs: {loan_yield_pct: 8, deposit_cost_pct: 12, borrowing_cost_pct: 14, credit_expense_pct: 8}, expected: {interest_income: 7.2, interest_expense: 11.2, nii: -4, nim_pct: -4.44444444444444, credit_expense: 4.8, pre_tax_profit: -9.7, pre_tax_on_equity_pct: -97}, tolerance: 0.000001}
  invariants:
    - "nii=interest_income-interest_expense; earning_assets=90; nim_pct=100*nii/90."
    - "pre_tax_profit=nii+0.6-1.5-credit_expense; despesas de crédito não alteram NII neste modelo."
    - "Aumento de taxa de crédito eleva receita e resultado; aumento de custo de funding reduz NII e resultado; aumento de despesa de crédito reduz somente o resultado após despesas de crédito."
    - "Todos os níveis cumulativos do waterfall cabem no eixo −10 a +14 R$ mi."
  interactions:
    - "Alterar cada taxa muda apenas as parcelas relacionadas e os resultados derivados; alterar despesa de crédito não muda NII nem NIM."
    - "Exibir NII negativo e zero corretamente, além de resultado negativo apesar de NII positivo. Não tratar despesas como receitas pela convenção de magnitude."
    - "Restaurar volta aos quatro defaults; tabela e gráfico exibem os mesmos números sem depender de hover."
```

### Balanço, resultado e caixa são três perspectivas

O balanço é uma fotografia em determinada data. A Demonstração do Resultado (DRE) registra receitas, despesas e resultado ao longo de um período. Os fluxos de caixa registram entradas e saídas de recursos monetários.

Uma receita de juros pode ser reconhecida antes de ser recebida, dependendo do regime de competência e do instrumento. Uma amortização de principal pode aumentar o caixa do credor ou reduzir seu passivo de depósitos, sem representar receita de juros. Captar uma dívida aumenta caixa, mas não é lucro.

Quando um lucro líquido é retido, tende a aumentar o patrimônio líquido, mantidos os demais movimentos patrimoniais. Se houver distribuição de dividendos, aportes ou outros ajustes de patrimônio, eles precisam ser considerados. Indicadores como ROA (*return on assets*) e ROE (*return on equity*) relacionam resultado, normalmente líquido de impostos, a bases de ativos e patrimônio líquido, em geral médias do período. A definição e a anualização precisam ser comparáveis; essas medidas de rentabilidade não são indicadores de disponibilidade imediata de caixa.

## 6. Capital, solvência e liquidez

Um banco pode ter patrimônio líquido positivo e, ao mesmo tempo, não ter recursos disponíveis para pagar uma obrigação imediata. A situação oposta também é possível: ele dispõe de caixa no momento, mas seus ativos reconhecidos valem menos que suas obrigações.

Considere outra configuração de balanço, com R$ 100 milhões de ativos: caixa de R$ 15 mi, títulos de R$ 25 mi e carteira de crédito de R$ 60 mi. As obrigações somam R$ 90 mi e o PL é de R$ 10 mi.

Imagine, separadamente, dois acontecimentos:

| | Perda de crédito de R$ 6 mi | Saída de depósitos de R$ 12 mi |
|---|---:|---:|
| Ativos após evento | R$ 94 mi | R$ 88 mi |
| Passivos após evento | R$ 90 mi | R$ 78 mi |
| PL após evento | R$ 4 mi | R$ 10 mi |
| Caixa após evento | R$ 15 mi | R$ 3 mi |

No primeiro, o reconhecimento de perda reduz o valor contábil do crédito e o patrimônio, sem desembolso contemporâneo neste exemplo. No segundo, a instituição paga depositantes usando seu caixa. A redução de ativos e passivos é de igual magnitude; o PL não muda pelo pagamento do principal.

**Solvência** está relacionada à capacidade econômica da instituição de sustentar suas obrigações com o valor de seus ativos e seus recursos. O PL contábil é uma informação importante nessa avaliação, mas não é uma prova conclusiva de solvência: valores de recuperação de ativos, obrigações contingentes e outras informações podem alterar o diagnóstico.

**Liquidez** é a capacidade de disponibilizar recursos no montante, prazo e moeda das obrigações. Nem todo ativo pode ser liquidado imediatamente. Uma carteira de empréstimos com vencimento em anos não necessariamente pode ser convertida em caixa sem perda quando os depositantes exigem recursos hoje.

Ao avaliar um banco, é útil analisar não apenas o volume de ativos e obrigações como também os seus vencimentos, a capacidade de mobilizar garantias, a disponibilidade de captação e as condições em que ativos podem ser vendidos.

```aqf-widget
schema_version: "1.0"
id: bank-capital-and-cash-stress
type: financial-simulator
title: "Patrimônio positivo não é dinheiro disponível"
learning_objective: "Separar os efeitos de perda de crédito, saque de depósitos e captação sobre balanço, PL e disponibilidade imediata de caixa."
instruction: "Simule uma perda no ativo de crédito, saídas imediatas de depósitos e uma nova captação em dinheiro. Observe se existem recursos para cumprir os pagamentos e quanto patrimônio permanece."
data:
  kind: hypothetical
  scale: "Montantes em milhões de reais (R$ mi)."
  initial: {cash: 15, securities: 25, net_loans: 60, deposits: 70, borrowing: 20, equity: 10, assets: 100, liabilities: 90}
assumptions:
  - "Carteira de crédito inicialmente líquida de ajustes de R$ 60 mi. Perda adicional reconhecida de uma só vez reduz seu valor e o PL por meio do resultado, sem saída imediata de caixa, efeito fiscal ou outro fluxo."
  - "Horizonte imediato: títulos e carteira de crédito não são vendidos, entregues em garantia nem utilizados para pagamentos; caixa inicial inteiro disponível. Nova captação, se selecionada, é dívida hipoteticamente recebida em dinheiro antes das solicitações de retirada, sem juros no instante do teste, não há garantia de acesso real à fonte."
  - "Saída solicitada de depósitos é a obrigação de pagamento no instante modelado. Para diagnóstico, supomos que o banco consegue desembolsar no máximo o caixa disponível: parte não atendida permanece como passivo e é exibida como insuficiência. Isso não prescreve uma política real de pagar parcialmente, nem permite tratar pagamentos não atendidos como liquidados."
  - "Não simular efeitos posteriores, recompra de dívida, exigências de capital, colchões regulatórios, venda forçada, recuperação de crédito, seguros de depósitos ou intervenção. PL contábil não é capital regulatório nem diagnóstico conclusivo de solvência."
inputs:
  - {id: credit_loss, label: "Perda adicional reconhecida na carteira de crédito", type: slider, unit: "R$ mi", min: 0, max: 15, step: 1, default: 6}
  - {id: withdrawal, label: "Saída solicitada de depósitos", type: slider, unit: "R$ mi", min: 0, max: 30, step: 5, default: 20}
  - {id: funding, label: "Nova captação de dívida já recebida em dinheiro", type: slider, unit: "R$ mi", min: 0, max: 20, step: 5, default: 0}
model:
  definitions:
    - {symbol: credit_loss, unit: "R$ mi", meaning: "Perda de crédito reconhecida no horizonte"}
    - {symbol: withdrawal, unit: "R$ mi", meaning: "Volume de depósitos cuja retirada é solicitada"}
    - {symbol: funding, unit: "R$ mi", meaning: "Nova dívida assumida com recebimento de caixa antes dos pagamentos"}
    - {symbol: cash_available, unit: "R$ mi", meaning: "Caixa utilizável antes do pagamento dos depósitos"}
    - {symbol: payout, unit: "R$ mi", meaning: "Pagamento factível com o caixa modelado"}
    - {symbol: gap, unit: "R$ mi", meaning: "Parte da saída solicitada não coberta pelas fontes de caixa modeladas"}
    - {symbol: cash, unit: "R$ mi", meaning: "Caixa após os pagamentos factíveis"}
    - {symbol: securities, unit: "R$ mi", meaning: "Títulos ao valor contábil constante nesta hipótese"}
    - {symbol: net_loans, unit: "R$ mi", meaning: "Carteira de crédito após reconhecimento da perda"}
    - {symbol: deposits, unit: "R$ mi", meaning: "Passivo de depósitos após os pagamentos efetivos; inclui insuficiência não atendida"}
    - {symbol: borrowing, unit: "R$ mi", meaning: "Dívidas de captação após nova captação"}
    - {symbol: assets, unit: "R$ mi", meaning: "Total de ativos após os eventos"}
    - {symbol: liabilities, unit: "R$ mi", meaning: "Total de obrigações reconhecidas após os eventos"}
    - {symbol: equity, unit: "R$ mi", meaning: "Patrimônio líquido contábil residual"}
    - {symbol: equity_pct, unit: "%", meaning: "PL contábil/ativos contábeis após eventos; não é índice regulatório"}
    - {symbol: change_assets, unit: "R$ mi", meaning: "Mudança total de ativos frente à abertura"}
    - {symbol: change_liabilities, unit: "R$ mi", meaning: "Mudança de passivos sem PL frente à abertura"}
  expressions:
    - {target: cash_available, formula: "15+funding"}
    - {target: payout, formula: "min(withdrawal,cash_available)"}
    - {target: gap, formula: "withdrawal-payout"}
    - {target: cash, formula: "cash_available-payout"}
    - {target: securities, formula: "25"}
    - {target: net_loans, formula: "60-credit_loss"}
    - {target: deposits, formula: "70-payout"}
    - {target: borrowing, formula: "20+funding"}
    - {target: assets, formula: "cash+securities+net_loans"}
    - {target: liabilities, formula: "deposits+borrowing"}
    - {target: equity, formula: "assets-liabilities"}
    - {target: equity_pct, formula: "100*equity/assets"}
    - {target: change_assets, formula: "assets-100"}
    - {target: change_liabilities, formula: "liabilities-90"}
visualization:
  kind: capital-liquidity-stress
  layout: "Separar dois painéis principais. Painel patrimonial: barras empilhadas de ativos (caixa, títulos, crédito líquido) e passivos estritos (depósitos, outras dívidas) sobre mesma escala 0 a R$ 120 mi; linha/contorno inicial em 100 para ativos e 90 para passivos. Exibir PL=ativos−passivos como cartão de valor COM SINAL e conector mostrando a diferença entre os topos das barras. Se PL negativo, passivos superam ativos; destacar o déficit patrimonial entre os topos, não desenhar PL negativo como componente positivo. Se PL=0, rótulo 'ativos e passivos iguais'. Ao lado, PL inicial 10 → perda −credit_loss → PL final equity em reconciliação textual, e tabela abertura/estado/variação com as rubricas e total de passivos + PL. Painel liquidez: barra de capacidade 0→cash_available (segmentos caixa inicial 15 e nova captação funding), e barra de retirada solicitada composta por payout pago e gap não atendido com hachura/alerta; escala comum 0 a R$ 35 mi. Mostrar caixa remanescente e parcela não atendida. Fixar as duas escalas em todos os estados. Informar separadamente estado patrimonial 'PL contábil positivo/zero/negativo' e estado de caixa 'solicitação integralmente coberta neste cenário' ou 'insuficiência de caixa de ...' (inclusive caso simultâneo). Não classificar instituição como solvente/inadimplente segundo normas reais; o balanço é consequência somente dos pagamentos factíveis do modelo. Desktop dois painéis, mobile empilha; tabela e rótulos independem de hover e de cor."
outputs:
  - {id: assets, variable: assets, label: "Ativos após eventos", unit: "R$ mi", decimals: 2}
  - {id: liabilities, variable: liabilities, label: "Passivos após eventos (sem PL)", unit: "R$ mi", decimals: 2}
  - {id: equity, variable: equity, label: "Patrimônio líquido contábil", unit: "R$ mi", decimals: 2}
  - {id: equity_pct, variable: equity_pct, label: "PL / ativos contábeis (não regulatório)", unit: "%", decimals: 2}
  - {id: cash_available, variable: cash_available, label: "Caixa disponível antes de retiradas", unit: "R$ mi", decimals: 2}
  - {id: payout, variable: payout, label: "Pagamento factível de depósitos", unit: "R$ mi", decimals: 2}
  - {id: gap, variable: gap, label: "Insuficiência imediata de caixa", unit: "R$ mi", decimals: 2}
  - {id: cash, variable: cash, label: "Caixa remanescente", unit: "R$ mi", decimals: 2}
behavior:
  update: "Recalcular da abertura em cada ajuste. Reconhecer perda e captação antes dos pagamentos. Não subtrair a solicitação inteira do caixa ou depósitos se não houver caixa; subtrair somente payout e manter gap identificado como passivo ainda não liquidado. Não reduzir PL pelo pagamento do principal, e não elevar PL pela captação de dívida. Exibir PL negativo e caixa zero sem ocultar sinais. A razão PL/ativos é sempre definida no domínio, mas não implica reprovação ou aprovação prudencial. Mudanças de inputs não persistem operações."
  reset: true
  invalid_input: "Rejeitar valor não finito, fora de domínio ou do passo; manter estado anterior e informar."
  persistence: false
experiments:
  - action: "Use perda 6, saída solicitada 20 e captação 0, todos em R$ mi; depois aumente captação para 5."
    question: "A captação resolve a insuficiência? Ela recompõe o patrimônio?"
    expected_insight: "Inicialmente PL 4 e gap 5; com captação de 5, paga-se a retirada integral, gap zero e PL continua 4. A nova dívida não recupera a perda de crédito."
  - action: "Selecione perda 12, retirada 5, captação 0."
    question: "Uma conta com caixa remanescente pode ter PL negativo?"
    expected_insight: "Caixa 10, ativos 83, passivos 85, PL −2. A solicitação foi coberta, mas o patrimônio contábil está negativo."
  - action: "Escolha perda zero, retirada 30, captação zero."
    question: "O pagamento não coberto já pode reduzir o passivo de depósitos?"
    expected_insight: "Não. Somente R$ 15 mi são pagos; restam R$ 15 mi em solicitação não coberta, incluídos nos R$ 55 mi de depósitos ainda devidos. PL permanece 10."
fallback:
  description: "Abertura: caixa 15 mi, títulos 25 mi, crédito 60 mi; depósitos 70 mi, dívidas 20 mi e PL 10 mi. Estado padrão: perda de crédito 6 mi sem saída imediata de caixa, retirada solicitada 20 mi e captação zero. São factíveis pagamentos de 15 mi, insuficiência 5 mi permanece no passivo. Caixa 0, títulos 25, crédito líquido 54, ativos 79; depósitos 55, dívidas 20, passivos 75; PL positivo de 4 mi. PL/ativos 5,06% (não regulatório)."
  default_inputs: {credit_loss: 6, withdrawal: 20, funding: 0}
  default_outputs: {cash_available: 15, payout: 15, gap: 5, cash: 0, securities: 25, net_loans: 54, deposits: 55, borrowing: 20, assets: 79, liabilities: 75, equity: 4, equity_pct: 5.06329113924051, change_assets: -21, change_liabilities: -15}
  alternative_text: "A perda de crédito reduz ativos e PL; retirada paga reduz caixa e depósitos; nova captação aumenta caixa e dívida. No padrão, há PL positivo, mas R$ 5 mi de retiradas não cobertas."
validation:
  numerical_cases:
    - {name: baseline, inputs: {credit_loss: 6, withdrawal: 20, funding: 0}, expected: {cash_available: 15, payout: 15, gap: 5, cash: 0, net_loans: 54, deposits: 55, borrowing: 20, assets: 79, liabilities: 75, equity: 4, equity_pct: 5.06329113924051}, tolerance: 0.000001}
    - {name: funded_gap, inputs: {credit_loss: 6, withdrawal: 20, funding: 5}, expected: {cash_available: 20, payout: 20, gap: 0, cash: 0, net_loans: 54, deposits: 50, borrowing: 25, assets: 79, liabilities: 75, equity: 4}, tolerance: 0.000001}
    - {name: cash_positive_equity_negative, inputs: {credit_loss: 12, withdrawal: 5, funding: 0}, expected: {payout: 5, gap: 0, cash: 10, assets: 83, liabilities: 85, equity: -2, equity_pct: -2.40963855421687}, tolerance: 0.000001}
    - {name: loss_zero_outflow, inputs: {credit_loss: 0, withdrawal: 30, funding: 0}, expected: {payout: 15, gap: 15, cash: 0, net_loans: 60, deposits: 55, assets: 85, liabilities: 75, equity: 10}, tolerance: 0.000001}
    - {name: equity_exactly_zero, inputs: {credit_loss: 10, withdrawal: 0, funding: 0}, expected: {cash: 15, assets: 90, liabilities: 90, equity: 0, equity_pct: 0, gap: 0}, tolerance: 0.000001}
    - {name: no_events, inputs: {credit_loss: 0, withdrawal: 0, funding: 0}, expected: {cash: 15, assets: 100, liabilities: 90, equity: 10, equity_pct: 10, gap: 0}, tolerance: 0.000001}
    - {name: upper_assets, inputs: {credit_loss: 0, withdrawal: 0, funding: 20}, expected: {cash: 35, borrowing: 40, assets: 120, liabilities: 110, equity: 10, equity_pct: 8.33333333333333, gap: 0}, tolerance: 0.000001}
    - {name: joint_stress, inputs: {credit_loss: 15, withdrawal: 30, funding: 0}, expected: {net_loans: 45, cash: 0, payout: 15, gap: 15, deposits: 55, assets: 70, liabilities: 75, equity: -5, equity_pct: -7.14285714285714}, tolerance: 0.000001}
  invariants:
    - "assets=liabilities+equity; equity=10-credit_loss; funding e retirada paga não alteram PL no modelo."
    - "assets=100-credit_loss+funding-payout; liabilities=90+funding-payout."
    - "payout+gap=withdrawal; cash+ payout=15+funding; cash>=0; deposits=70-payout inclui parte da retirada ainda não paga."
    - "Ativos positivos (mínimo 70 R$ mi), escala patrimonial 0–120 R$ mi e escala de caixa 0–35 R$ mi cobrem todos os componentes e totais. PL pode ser negativo."
  interactions:
    - "Perda altera patrimônio e valor da carteira, mas não caixa nem gap; retirada altera caixa e depósitos apenas até o valor pago; funding adiciona caixa e dívida e pode cobrir gap sem elevar PL."
    - "Validar simultaneamente PL negativo/gap positivo, PL negativo/gap zero, PL positivo/gap positivo e limites iguais a zero."
    - "Reset volta aos defaults; leitura do saldo residual e do gap independente de hover."
```

A identidade contábil permanece verdadeira em todos os cenários, inclusive naqueles com patrimônio negativo ou obrigações pendentes. Um balanço que fecha aritmeticamente não prova que a instituição esteja saudável.

### Patrimônio líquido versus capital regulatório

Na gestão prudencial, o capital regulatório é uma medida definida por regras de elegibilidade, deduções e outras condições. Não se deve assumir que seja idêntico ao PL registrado na contabilidade. A adequação de capital é avaliada em relação a medidas de exposição e risco, que podem incluir posições e compromissos não refletidos integralmente nos ativos contábeis. A formulação de Basileia também distingue exigências de capital de padrões de liquidez.

No balanço da seção 3, R$ 100 milhões de ativos para R$ 10 milhões de PL representam uma alavancagem contábil de ativos/PL de 10x. Mantidos os passivos, uma perda reconhecida de 10% sobre os ativos iniciais consumiria todo o patrimônio. Essa é uma relação contábil do exemplo, **não** o cálculo do índice de alavancagem regulatório de Basileia.

## 7. O que uma operação de trading exige do balanço?

Para quem desenvolve sistemas ou modelos de trading eletrônico, esta aula ajuda a interpretar informações que aparecem fora do motor de execução:

| Atividade | Implicações para a instituição |
|---|---|
| Comprar títulos ou outros ativos spot | Mobiliza caixa, modifica a composição de ativos, gera exposição e pode demandar funding. |
| Operar derivativo | Gera exposições futuras além do valor justo hoje; pode exigir garantias e ajustes ao longo do tempo, como visto na Aula 10. |
| Manter estoque para prover liquidez | Imobiliza recursos e expõe o banco ao risco de mercado; a avaliação do resultado deve considerar carrego e custos. |
| Entregar ativos em garantia | Pode restringir sua capacidade de uso em outras operações. O ativo registrado contabilmente não corresponde automaticamente a recurso livre. |
| Assumir compromisso de crédito ou garantia financeira | Pode gerar exposição contingente mesmo sem desembolso do valor contratado naquele momento; o tratamento contábil e prudencial depende do instrumento. |

Um derivativo com nocional de R$ 1 milhão e valor justo próximo de zero na contratação não adiciona automaticamente R$ 1 milhão ao ativo nem implica risco zero. Seu nocional mede a escala de referência; a mensuração contábil do contrato e a exposição de risco são grandezas diferentes. Um derivativo positivo, por exemplo, pode representar ativo por seu valor mensurado, e um negativo, passivo, de acordo com as normas aplicáveis. Alguns instrumentos geram liquidações frequentes e a apresentação contábil pode depender da sua estrutura e natureza dos ajustes.

Em ambientes reais, é importante saber se um limite ou um relatório se refere a determinado portfólio, à entidade jurídica específica ou ao conglomerado consolidado. A visão consolidada elimina determinados saldos internos, mas não significa que recursos possam ser transferidos de uma entidade para outra instantaneamente ou sem restrições.

No Brasil, uma fonte pública útil para conhecer a estrutura dos demonstrativos é o IF.data do Banco Central, que apresenta relatórios de ativos, passivos, resultado e informações de capital. Ao comparar instituições, é necessário observar a mesma data-base, o perímetro de consolidação e a metodologia dos relatórios. Os exemplos desta aula não utilizam dados de nenhuma instituição real.

Na próxima aula, veremos quem administra o funding, a liquidez e os descasamentos do balanço: a tesouraria e a função de *Asset and Liability Management* (ALM).

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| O depósito do cliente é um ativo do banco. | É obrigação do banco para com o cliente; os recursos e direitos próprios do banco aparecem no ativo. |
| Um empréstimo só nasce se houver antes um depósito específico de igual valor. | A concessão pode criar depósito simultaneamente; a instituição precisa administrar a possibilidade de saída, funding e suas restrições de capital e risco. |
| O banco cria reservas do banco central ao conceder crédito. | Cria depósito bancário no exemplo; as reservas necessárias para pagamentos interbancários são uma grandeza distinta. |
| NII, lucro e aumento de caixa são equivalentes. | Juros líquidos são apenas parte do resultado, que segue critérios contábeis e não necessariamente coincide com os fluxos de dinheiro. |
| PL positivo significa capacidade de pagar qualquer obrigação atual. | Importam liquidez, vencimento, disponibilidade, moeda e valor de recuperação dos ativos. |
| O balanço por si só captura todos os riscos. | Nocionais de derivativos, compromissos, garantias e outras exposições podem exigir medidas complementares. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Os números são fictícios. Use o ponto de vista do banco, ignore fluxos não mencionados e observe as unidades solicitadas."
questions:
  - id: equity-residual
    type: numeric
    learning_objective: "Calcular patrimônio líquido a partir de ativos e obrigações."
    prompt: "Um banco possui R$ 240 milhões de ativos e R$ 216 milhões de passivos, excluído o PL. Qual o patrimônio líquido, em R$ milhões?"
    answer:
      expected_value: 24
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "PL=240−216=R$ 24 milhões. Trata-se da diferença contábil dos ativos menos obrigações, não necessariamente do caixa livre."
    feedback:
      correct: "Correto. Patrimônio líquido é a grandeza residual do balanço."
      incorrect: "Use a identidade A=P+PL, tomando P como obrigações sem PL."
  - id: credit-origination
    type: single-choice
    learning_objective: "Reconhecer lançamentos simultâneos de uma concessão de crédito com depósito no próprio banco."
    prompt: "Um banco concede R$ 8 milhões de principal e credita o valor na conta do tomador na própria instituição, sem perdas iniciais, custos ou outros fluxos. Qual a alteração imediata?"
    options:
      - {id: a, label: "Ativo de crédito +8 mi, depósitos (passivo) +8 mi e PL inalterado."}
      - {id: b, label: "Reservas junto ao banco central +8 mi, crédito e depósitos inalterados."}
      - {id: c, label: "Ativo de crédito +8 mi, PL +8 mi, pois o principal constitui lucro."}
    answer:
      correct_ids: [a]
      explanation: "O empréstimo gera um direito de receber e a conta creditada gera obrigação de depósito. Não há criação automática de reservas próprias nem receita de principal."
    feedback:
      correct: "Isso. Os dois lados aumentam pelo mesmo principal, sem lucro nesse instante."
      incorrect: "Identifique o direito adquirido pelo banco e a obrigação com o tomador."
  - id: interbank-transfer
    type: numeric
    learning_objective: "Reconhecer que transferência entre bancos redistribui depósitos agregados sem criar depósitos novos por si."
    prompt: "Dois bancos somam R$ 150 mi de depósitos de clientes. Um cliente do Banco A paga R$ 12 mi a um cliente do Banco B, integralmente liquidado com transferência de reservas, sem novo crédito, tarifas ou outros fluxos. Qual o total de depósitos dos dois bancos após a transferência, em R$ mi?"
    answer:
      expected_value: 150
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "Os depósitos diminuem R$ 12 mi em A e aumentam R$ 12 mi em B. O total permanece R$ 150 mi. As reservas também se redistribuem entre os bancos."
    feedback:
      correct: "Exato. A transferência muda a localização dos depósitos, não o volume agregado do exemplo."
      incorrect: "Some a redução e o aumento em instituições diferentes."
  - id: net-interest-margin
    type: numeric
    learning_objective: "Calcular NIM anual com base nos ativos remunerados médios."
    prompt: "Um banco tem R$ 80 mi de ativos remunerados médios e R$ 100 mi de ativos totais médios. Reconheceu R$ 9 mi de receitas de juros e R$ 5 mi de despesas de juros no ano. Qual a NIM anual em %, segundo a definição da aula?"
    answer:
      expected_value: 5
      unit: "% a.a."
      tolerance: 0.000001
      explanation: "NII = 9−5 = R$ 4 mi. NIM=100×4/80=5% a.a. A base são os ativos remunerados médios, não todos os ativos."
    feedback:
      correct: "Correto. O resultado líquido de juros precisa ser normalizado pela base produtiva apropriada."
      incorrect: "Calcule NII primeiro e observe qual saldo médio deve aparecer no denominador."
  - id: income-vs-cash
    type: single-choice
    learning_objective: "Distinguir captação, caixa e resultado."
    prompt: "Uma instituição emite dívida de R$ 30 mi e recebe todo o valor em dinheiro, sem despesas de emissão nem outros fluxos. O que acontece imediatamente?"
    options:
      - {id: a, label: "Caixa e lucro aumentam R$ 30 mi; a dívida não é registrada até o vencimento."}
      - {id: b, label: "Caixa e passivo de captação aumentam R$ 30 mi; não surge lucro de principal."}
      - {id: c, label: "Patrimônio líquido aumenta R$ 30 mi, porque toda captação é aporte de acionistas."}
    answer:
      correct_ids: [b]
      explanation: "A instituição recebe dinheiro e assume uma obrigação de igual valor. Não há lucro nem aporte de PL pela emissão de dívida."
    feedback:
      correct: "Exato. O recebimento de caixa tem como contrapartida a dívida."
      incorrect: "Identifique a contrapartida do recebimento e lembre que dinheiro recebido não é sempre receita."
  - id: funding-liquidity-gap
    type: numeric
    learning_objective: "Calcular insuficiência de caixa sem confundir PL e liquidez."
    prompt: "Um banco tem R$ 7 mi de caixa utilizável e PL contábil positivo de R$ 15 mi. Precisa atender R$ 18 mi de pagamentos de depósitos hoje. Conseguiu receber R$ 6 mi em nova captação antes do pagamento; outros ativos não podem ser monetizados a tempo. Qual a insuficiência imediata de caixa, em R$ mi?"
    answer:
      expected_value: 5
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "Caixa utilizável após captação = 7+6=R$ 13 mi. A obrigação de pagamento é 18 mi, logo faltam 5 mi. PL positivo de 15 mi não é recurso livre adicional."
    feedback:
      correct: "Isso. Compare pagamentos exigidos com recursos disponíveis no instante."
      incorrect: "Use somente o caixa e a captação recebida, sem somar o PL como dinheiro disponível."
  - id: loss-equity
    type: numeric
    learning_objective: "Reconciliar uma perda de ativo e uma saída de depósitos com o PL."
    prompt: "Um banco inicia com R$ 120 mi de ativos e R$ 108 mi de passivos. Reconhece R$ 5 mi de perda de crédito (sem efeito imediato no caixa) e paga R$ 8 mi de depósitos com caixa existente. Ignore impostos e outros fluxos. Qual o PL final, em R$ mi?"
    answer:
      expected_value: 7
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "Inicialmente PL=120−108=12. Perda reduz ativos e PL em 5. O pagamento reduz ativos e passivos em 8. Ativos finais 107; passivos finais 100; PL=7 mi."
    feedback:
      correct: "Correto. Somente a perda altera o patrimônio nos eventos informados."
      incorrect: "Recalcule ativo e passivo separadamente; o pagamento de principal reduz ambos."
  - id: notional-vs-recognition
    type: single-choice
    learning_objective: "Distinguir nocional de derivativo, valor contabilizado e exposição."
    prompt: "Um derivativo tem nocional de R$ 10 mi e valor justo próximo de zero na contratação. Qual afirmação é correta?"
    options:
      - {id: a, label: "O banco reconhece necessariamente R$ 10 mi como ativo e não há risco futuro."}
      - {id: b, label: "Valor justo próximo de zero significa que o derivativo nunca poderá gerar obrigação ou necessidade de garantia."}
      - {id: c, label: "Nocional não é automaticamente o valor contábil; existem exposições futuras e possíveis exigências de margem ou liquidez."}
    answer:
      correct_ids: [c]
      explanation: "Nocional é base de referência do contrato; valor justo e exposição são medidas diferentes. A variação de preços e exigências de garantias podem gerar risco mesmo na contratação de valor justo próximo de zero."
    feedback:
      correct: "Correto. Não confunda tamanho de referência, mensuração contábil e exposição."
      incorrect: "Separe a escala contratual do valor atual e da variação potencial futura."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: 24, a, 150, 5, b, 5, 7, c. Tolerância absoluta conforme respostas numéricas."
  - "Aceitar vírgula ou ponto decimal inequívoco; informar que valores em R$ mi são números em milhões de reais, não valores em reais inteiros. Campo vazio não é zero."
  - "Exibir justificativas após tentativa, aceitar nova tentativa e não revelar respostas antecipadamente."
  - "Fallback e impressão mantêm enunciados e gabarito em locais separados."
```

## 10. Key Takeaways

- O balanço patrimonial registra ativos, obrigações e patrimônio líquido em uma data. A=P+PL é verdadeira mesmo em cenários de dificuldade financeira.
- Depósitos são obrigações do banco; empréstimos concedidos geram direitos de receber. Conceder crédito pode criar depósito, mas pagamentos interbancários exigem recursos de liquidação.
- Recursos captados financiam atividades com riscos e prazos diferentes. As receitas menos despesas de juros formam o NII; o lucro inclui demais resultados, despesas, perdas e impostos.
- Capital próprio, capital regulatório e caixa disponível são medidas distintas. Perdas reduzem patrimônio; pagamentos de principal podem reduzir caixa sem nova perda.
- Gerir uma carteira exige entender não só P&L e exposição a preços, mas também o efeito sobre o balanço, a necessidade de garantias e a disponibilidade de funding.

**Próxima aula — Tesouraria bancária e ALM:** como uma instituição organiza fontes de recursos, liquidez, descasamentos e o custo de funding entre suas atividades.

## 11. Referências

- McLeay, M.; Radia, A.; Thomas, R. (2014). [Money creation in the modern economy](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy). Bank of England Quarterly Bulletin. Criação de depósitos por crédito bancário, circulação entre bancos e restrições à expansão.
- Bank of England. [How is money created?](https://www.bankofengland.co.uk/explainers/how-is-money-created). Explicação introdutória sobre depósitos, reservas, amortização e limites ao crédito.
- IFRS Foundation. [IAS 32 — Financial Instruments: Presentation](https://www.ifrs.org/issued-standards/list-of-standards/ias-32-financial-instruments-presentation/) e [IFRS 9 — Financial Instruments](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/). Referências conceituais para distinção entre ativos, passivos e instrumentos patrimoniais, reconhecimento, mensuração e perdas de crédito; não substituem as regras contábeis específicas de cada instituição.
- FDIC. [Risk Management Manual of Examination Policies](https://www.fdic.gov/resources/supervision-and-examinations/examination-policies-manual/risk-management-manual-complete.pdf), seção Earnings. Origem da definição de NIM sobre ativos remunerados médios e métricas de rentabilidade.
- Basel Committee on Banking Supervision. [Basel Framework — LEV20: Calculation](https://www.bis.org/committees/bcbs/basel-framework/standard/lev/20/inforce/2023-01-01/published/2020-03-27) e [Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools](https://www.bis.org/publications/201301-standards-basel-iii-liquidity-coverage-ratio-and-liquidity-risk-monitoring-tools). Distinção entre medida regulatória de alavancagem, capital e padrões de liquidez. Não são parametrizações dos modelos didáticos.
- Banco Central do Brasil. [IF.data](https://www3.bcb.gov.br/ifdata/). Fonte pública de relatórios de balanço, resultado e capital, com metodologia e diferentes perímetros de consolidação.

<!-- AUTHOR: Aula 11 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema técnico 1.0. Exemplos fictícios em R$ e R$ mi. Contabilidade econômica simplificada: concessão sem provisões/juros na sequência de dois bancos, saldos médios fixos no modelo de juros, perda adicional e pagamento factível de depósitos no cenário de estresse; sem cálculo de índices regulatórios, avaliação de solvência ou capacidade real de captar. Referências consultadas em 28/12/2026. Markdown canônico para revisão, implementação e QA visual do HTML por agente gerador. -->
