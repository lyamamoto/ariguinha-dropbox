---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 4
week_title: "Digital Assets & Electronic Trading"
lesson_number: 17
lesson_id: "aqf-w04-l17"
title: "Stablecoins e infraestrutura de pagamentos"
version: "0.1.0"
status: "draft"
guiding_question: "Como um token que busca acompanhar o valor de uma moeda fiduciária permite transferir valor entre diferentes sistemas de pagamento, e quais riscos permanecem?"
prerequisites: ["aqf-w01-l02", "aqf-w01-l05", "aqf-w02-l06", "aqf-w02-l09", "aqf-w03-l11", "aqf-w03-l12", "aqf-w03-l13", "aqf-w03-l14", "aqf-w03-l15", "aqf-w04-l16"]
learning_objectives:
  - "Distinguir stablecoins, depósitos, moeda de banco central e outros mecanismos de representação monetária."
  - "Explicar emissão, circulação e resgate, relacionando oferta, reservas, cobertura e liquidez."
  - "Interpretar a paridade e desvios de preço a partir da relação entre mercados primário e secundário, custos e restrições."
  - "Descrever os fluxos de um pagamento com on-ramp, transferência on-chain, off-ramp e liquidação fiduciária."
  - "Calcular o custo efetivo da jornada e identificar riscos de preço, liquidez, custódia, operação e reconciliação."
estimated_minutes:
  guided_study: 55
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 20
next_lesson_id: "aqf-w04-l18"
tags: ["stablecoins", "mint", "burn", "redemption", "reserves", "peg", "on-ramp", "off-ramp", "payments", "liquidity"]
---

# Stablecoins e infraestrutura de pagamentos

## 1. Motivação — É possível pagar em dólares sem enviar dólares pelo sistema bancário internacional?

Imagine que uma empresa brasileira precise pagar US$ 1.000 a um fornecedor nos Estados Unidos. Conforme vimos na Aula 14, uma rota tradicional pode envolver conversão BRL/USD, contas de correspondentes e transferências fiduciárias.

Uma rota alternativa usa uma stablecoin. O prestador recebe reais, adquire tokens que buscam valer US$ 1 cada, transfere os tokens por uma blockchain e outro prestador os converte em dólares para pagar o fornecedor.

O token circula entre os intermediários, mas o fornecedor continua podendo receber dólares em uma conta bancária. Por que o token deveria valer um dólar? Quem oferece a conversão? Uma transação confirmada na rede significa que o fornecedor foi pago? A economia dessa rota é sempre superior à convencional?

Responder exige combinar a base econômica e operacional das aulas anteriores: moeda, câmbio, tesouraria, formação de preços, liquidação, custódia e ledgers.

Usaremos uma stablecoin fictícia chamada **USDx**, com referência de US$ 1 por unidade. Todos os números dos simuladores e dos pagamentos são hipotéticos, sem correspondência com um produto ou instituição real.

## 2. Objetivos de aprendizagem

- Distinguir stablecoins, depósitos, moeda de banco central e outros mecanismos de representação monetária.
- Explicar emissão, circulação e resgate, relacionando oferta, reservas, cobertura e liquidez.
- Interpretar a paridade e desvios de preço a partir da relação entre mercados primário e secundário, custos e restrições.
- Descrever os fluxos de um pagamento com on-ramp, transferência on-chain, off-ramp e liquidação fiduciária.
- Calcular o custo efetivo da jornada e identificar riscos de preço, liquidez, custódia, operação e reconciliação.

**Pré-requisitos:** moeda, posições, funding, tesouraria, câmbio, pagamentos, ciclo de vida de negócios, custódia e ativos digitais.

## 3. O que torna uma moeda digital “estável”?

Uma **stablecoin** é um criptoativo cujo mecanismo busca manter seu valor próximo a uma referência, por exemplo USD, EUR ou outro ativo. O valor-alvo é chamado de *peg*, ou paridade-alvo. Uma stablecoin de dólar procura valer um dólar, não manter seu poder de compra constante no Brasil: se USD/BRL sobe, seu valor em reais pode subir mesmo quando a paridade em USD permanece perfeita.

A palavra stablecoin descreve uma finalidade econômica, não uma garantia. Protocolos e emissores podem adotar mecanismos muito diferentes.

| Modelo de estabilidade | Como funciona | Riscos centrais |
|---|---|---|
| Reservas externas (fiat-backed) | Emissão associada a recebimento de recursos; reservas em ativos denominados na moeda de referência; conversão segundo regras de resgate. | Crédito, composição e custódia de reservas, liquidez, acesso a resgate, operações. |
| Colateral em criptoativos | Tokens emitidos contra ativos digitais imobilizados, frequentemente com colateral excedente e mecanismos de liquidação. | Volatilidade do colateral, liquidação, oráculos, smart contracts, congestionamento. |
| Mecanismos principalmente algorítmicos | Regras de emissão, redução de oferta ou outras promessas de conversão procuram estabilizar o preço. | Fragilidade dos incentivos, perda de confiança e colapso da capacidade de recompor a paridade. |

Os mecanismos podem ser híbridos; o curso não pressupõe que a denominação ou a presença de um colateral, isoladamente, assegure estabilidade. Nesta aula aprofundaremos o modelo de reservas externas e converteremos a intuição em um modelo de balanço.

### Stablecoin, depósito bancário e moeda do banco central

Um depósito bancário representa uma obrigação de uma instituição depositária perante o cliente. Uma moeda fiduciária de banco central representa outro tipo de ativo monetário, e uma CBDC (*central bank digital currency*) seria uma forma digital de passivo de banco central, conforme sua estrutura. Um depósito tokenizado usa infraestrutura de tokens para representar um depósito bancário. Uma stablecoin privada com reservas externas pode circular como um token e depende da estrutura de direitos, conversão e obrigações de seu emissor e prestadores.

Em todos os casos, o valor monetário depende de regras e relações de confiança, mas **o risco da contraparte, o regime jurídico e o mecanismo de liquidação não são automaticamente equivalentes**. Um token referenciado em USD não se torna depósito bancário em USD ou moeda de banco central simplesmente pelo nome.

## 4. Emissão, circulação e resgate: a economia do emissor

Considere o emissor fictício de USDx. Para facilitar o raciocínio, ele recebe US$ 1 e emite uma unidade de USDx ao participante elegível; para resgatar uma unidade, entrega US$ 1 e retira a unidade de circulação. O dinheiro recebido compõe as reservas. Essa é uma descrição econômica simplificada, não a contabilidade ou os direitos legais de um produto específico.

| Evento | Reservas do emissor (USD) | Oferta em circulação (USDx) |
|---|---:|---:|
| Emissão (*mint*) de 1.000 USDx contra USD recebidos | +1.000 | +1.000 |
| A transfere 1.000 USDx a B na blockchain | 0 | 0 |
| B vende USDx a C no mercado secundário | 0 | 0 |
| Resgate (*redeem*) e retirada de 400 USDx (__burn__, neste modelo) | −400 | −400 |

O emissor não movimenta os ativos de reserva a cada transferência de token. Os tokens trocam de titular, enquanto as reservas e a oferta total permanecem iguais, salvo emissão, resgate ou outros eventos pertinentes. Na operação real, o recebimento dos fundos, a cunhagem, a disponibilização, a queima e o pagamento podem ocorrer em instantes diferentes; deve-se reconciliar também pedidos pendentes de emissão/resgate.

Por exemplo, a documentação da Circle descreve serviços de emissão e resgate de USDC envolvendo dólares via contas bancárias e participantes elegíveis. A existência de um mecanismo primário não implica acesso direto universal, ausência de custos ou capacidade de todas as pessoas resgatarem instantaneamente; termos, jurisdição, elegibilidade e canais aplicáveis importam.

### Lastro não é o mesmo que liquidez

Suponha que o emissor tenha 10 milhões de USDx em circulação, com valor-alvo de US$ 10 milhões. Suas reservas contêm US$ 2 milhões de caixa imediatamente disponível e US$ 8 milhões em títulos. Ignore outros ativos, obrigações, capital e custos, e suponha, inicialmente, que os títulos valham integralmente seu valor de referência.

Um indicador de cobertura econômica simplificado é:

$$\text{cobertura}=\frac{\text{valor de mercado das reservas em USD}}{\text{USDx em circulação}\times1\text{ USD/USDx}}.$$

O índice é 100%. Entretanto, se houver pedidos de resgate de US$ 5 milhões e, na janela considerada, apenas um quarto dos títulos puder ser convertido em caixa, o emissor consegue mobilizar US$ 4 milhões (US$ 2 milhões já líquidos e US$ 2 milhões provenientes dos títulos). Fica US$ 1 milhão pendente, apesar da cobertura integral.

Se os títulos sofrerem uma redução de valor, surge também um problema de cobertura. A diferença importa muito: um ativo pode ser valioso mas indisponível no momento exigido, ou até estar disponível para venda mas valer menos do que o necessário para cobrir todas as obrigações.

```aqf-widget
schema_version: '1.0'
id: stablecoin-reserve-liquidity
type: financial-simulator
title: Lastro integral garante liquidez para resgates?
learning_objective: Reconciliar emissão/resgate com oferta, ativos de reserva, cobertura e disponibilidade de caixa
  durante uma janela de liquidação.
instruction: Altere a composição inicial das reservas, novos mints, pedidos de resgate e desvalorização dos títulos.
  Compare valor de mercado e caixa mobilizável.
data:
  kind: hypothetical
  initial_supply_m_USDx: 10
  initial_reserve_m_USD: 10
  target_USD_per_USDx: 1
  sale_fraction_of_marked_securities: 0.25
assumptions:
- Emissor hipotético com 10 milhões de USDx em circulação, valor-alvo de 1 USD por unidade e reservas inicialmente
  de USD 10 milhões. cash_pct é fração do valor inicial em caixa disponível, restante em uma carteira de títulos.
  Outros ativos, obrigações, capital, receitas e custos não modelados; cobertura não é indicador de solvência total.
- 'Sequência única: emissão mint_m contra entrada de igual montante em USD milhões ao caixa; choque percentual instantâneo
  no valor da carteira de títulos inicial; pedidos de resgate de redemption_m milhões de USDx. A emissão sempre
  ocorreu integralmente antes do choque. Preço teórico de resgate 1 USD/USDx sem taxas. Não modelar variação do
  preço de mercado secundário.'
- Apenas 25% dos títulos marcados podem ser vendidos e liquidados na janela, pelo valor já marcado sem desconto
  adicional. Usar primeiro caixa, vender apenas o necessário até o limite e processar o máximo possível de resgates
  com os fundos mobilizados. Queimar somente unidades efetivamente pagas; pedidos pendentes permanecem na oferta/obrigações
  modeladas. É uma simplificação de restrição de liquidez, não regra de resgate recomendada ou de produto real.
- Cálculos em milhões (USD para reservas e USDx para oferta), com equivalência-alvo de 1 USD/USDx, não assumir preço
  negociado. Nenhum empréstimo, aporte de capital ou outro fluxo. Cobertura medida antes e depois dos resgates pagos;
  pedido pendente não é nova obrigação adicional àquelas unidades que seguem em circulação.
inputs:
- id: mint_m
  label: Nova emissão contra USD já recebidos
  type: slider
  unit: milhões USDx
  min: 0
  max: 2
  step: 0.5
  default: 0
- id: redemption_m
  label: Pedidos de resgate na janela
  type: slider
  unit: milhões USDx
  min: 0
  max: 5
  step: 0.5
  default: 5
- id: cash_pct
  label: Caixa nas reservas iniciais
  type: slider
  unit: '%'
  min: 10
  max: 50
  step: 10
  default: 20
- id: shock_pct
  label: Desvalorização dos títulos iniciais
  type: slider
  unit: '%'
  min: 0
  max: 10
  step: 2
  default: 0
model:
  definitions:
  - symbol: mint_m
    unit: milhões USDx
    meaning: Emissão após receber USD equivalentes
  - symbol: redemption_m
    unit: milhões USDx
    meaning: Pedidos totais de resgate
  - symbol: cash_pct
    unit: '%'
    meaning: Alocação inicial de reservas em caixa
  - symbol: shock_pct
    unit: '%'
    meaning: Choque de valor dos títulos
  - symbol: supply_initial
    unit: milhões USDx
    meaning: Oferta inicial
  - symbol: reserves_initial
    unit: milhões USD
    meaning: Valor inicial de reserva
  - symbol: cash_initial
    unit: milhões USD
    meaning: Caixa inicial
  - symbol: securities_initial
    unit: milhões USD
    meaning: Valor inicial dos títulos
  - symbol: mint_cash
    unit: milhões USD
    meaning: USD recebidos pela emissão
  - symbol: supply_before
    unit: milhões USDx
    meaning: Oferta após mint, antes de resgate
  - symbol: cash_before
    unit: milhões USD
    meaning: Caixa após mint
  - symbol: valuation_loss
    unit: milhões USD
    meaning: Perda de valor da carteira no choque
  - symbol: securities_marked
    unit: milhões USD
    meaning: Títulos marcados após choque
  - symbol: reserve_before
    unit: milhões USD
    meaning: Reservas depois do choque e emissão
  - symbol: coverage_before
    unit: '%'
    meaning: Cobertura antes de resgate
  - symbol: sale_capacity
    unit: milhões USD
    meaning: Capacidade de conversão em caixa na janela
  - symbol: mobilizable
    unit: milhões USD
    meaning: Caixa mais capacidade de venda
  - symbol: redemption_due
    unit: milhões USD
    meaning: Valor de pedidos a par
  - symbol: need_sale
    unit: milhões USD
    meaning: Caixa faltante para atender todos pedidos
  - symbol: securities_sold
    unit: milhões USD
    meaning: Títulos de fato vendidos/convertidos em caixa
  - symbol: redeemed_paid
    unit: milhões USD
    meaning: Valor resgatado pago
  - symbol: burned
    unit: milhões USDx
    meaning: Unidades retiradas de circulação após pagamento
  - symbol: pending_m
    unit: milhões USDx
    meaning: Pedidos não atendidos na janela
  - symbol: cash_after
    unit: milhões USD
    meaning: Caixa após pagamento
  - symbol: securities_after
    unit: milhões USD
    meaning: Títulos restantes marcados
  - symbol: reserve_after
    unit: milhões USD
    meaning: Reservas finais
  - symbol: supply_after
    unit: milhões USDx
    meaning: Oferta final incluindo pendentes
  - symbol: coverage_after
    unit: '%'
    meaning: Cobertura após resgates pagos
  - symbol: coverage_gap
    unit: milhões USD
    meaning: Diferença entre valor-alvo das unidades em circulação e reservas
  expressions:
  - target: supply_initial
    formula: '10'
  - target: reserves_initial
    formula: '10'
  - target: cash_initial
    formula: reserves_initial*cash_pct/100
  - target: securities_initial
    formula: reserves_initial-cash_initial
  - target: mint_cash
    formula: mint_m
  - target: supply_before
    formula: supply_initial+mint_m
  - target: cash_before
    formula: cash_initial+mint_cash
  - target: valuation_loss
    formula: securities_initial*shock_pct/100
  - target: securities_marked
    formula: securities_initial-valuation_loss
  - target: reserve_before
    formula: cash_before+securities_marked
  - target: coverage_before
    formula: 100*reserve_before/supply_before
  - target: sale_capacity
    formula: 0.25*securities_marked
  - target: mobilizable
    formula: cash_before+sale_capacity
  - target: redemption_due
    formula: redemption_m
  - target: need_sale
    formula: max(0,redemption_due-cash_before)
  - target: securities_sold
    formula: min(need_sale,sale_capacity)
  - target: redeemed_paid
    formula: min(redemption_due,cash_before+securities_sold)
  - target: burned
    formula: redeemed_paid
  - target: pending_m
    formula: redemption_m-burned
  - target: cash_after
    formula: cash_before+securities_sold-redeemed_paid
  - target: securities_after
    formula: securities_marked-securities_sold
  - target: reserve_after
    formula: cash_after+securities_after
  - target: supply_after
    formula: supply_before-burned
  - target: coverage_after
    formula: 100*reserve_after/supply_after
  - target: coverage_gap
    formula: supply_after-reserve_after
visualization:
  kind: reserve-balance-and-liquidity
  layout: 'Visualizar três momentos alinhados: inicial, após mint e choque, após resgates pagos. Em cada momento,
    barra de reserva empilhada por caixa (USD milhões) e títulos a valor de mercado (USD milhões), lado a lado com
    barra de valor-alvo das unidades circulantes (USD milhões equivalentes, mostrar número de USDx na legenda, não
    preço de mercado). Eixo linear fixo 0..12 milhões USD para saldos e valor-alvo, labels com valores. Antes de
    resgate, gráfico horizontal separado de liquidez da janela: mobilizable decomposto em cash_before e sale_capacity,
    comparado com redemption_due e seus componentes redeemed_paid e pending_m, eixo USD milhões fixo 0..10, com
    labels. Mostrar que sale_capacity é teto e securities_sold é venda efetiva, não descontar capacidade não usada.
    Tabela de reconciliação de mint (+ caixa e oferta), choque (−valor dos títulos, sem mudança oferta), venda (reclassificação
    em caixa) e resgate (−caixa e oferta) com sinais e moedas explícitas. Cartões coverage_before e coverage_after
    em %, saldo pendente e coverage_gap. Mensagem de dois diagnósticos independentes: cobertura abaixo de 100% e
    resgate pendente >0. Se pendentes, indicar que unidades permanecem em circulação; não sugerir haircut aplicado
    ao token resgatado. Quando não há pedido, mostrar zero e não dividir por demanda. Mobile empilhar; rótulos e
    estados não dependem apenas de cores.'
outputs:
- id: supply-before
  variable: supply_before
  label: Oferta antes dos resgates
  unit: milhões USDx
  decimals: 2
- id: reserve-before
  variable: reserve_before
  label: Reservas antes dos resgates
  unit: milhões USD
  decimals: 2
- id: coverage-before
  variable: coverage_before
  label: Cobertura antes dos resgates
  unit: '%'
  decimals: 2
- id: cash-before
  variable: cash_before
  label: Caixa disponível após emissão
  unit: milhões USD
  decimals: 2
- id: sale-capacity
  variable: sale_capacity
  label: Teto de conversão de títulos na janela
  unit: milhões USD
  decimals: 2
- id: mobilizable
  variable: mobilizable
  label: Recursos mobilizáveis na janela
  unit: milhões USD
  decimals: 2
- id: securities-sold
  variable: securities_sold
  label: Títulos convertidos em caixa
  unit: milhões USD
  decimals: 2
- id: redeemed-paid
  variable: redeemed_paid
  label: Resgates efetivamente pagos
  unit: milhões USD
  decimals: 2
- id: pending-m
  variable: pending_m
  label: Pedidos ainda pendentes
  unit: milhões USDx
  decimals: 2
- id: supply-after
  variable: supply_after
  label: Oferta final (pendentes incluídos)
  unit: milhões USDx
  decimals: 2
- id: reserve-after
  variable: reserve_after
  label: Reservas finais
  unit: milhões USD
  decimals: 2
- id: coverage-after
  variable: coverage_after
  label: Cobertura final
  unit: '%'
  decimals: 2
- id: coverage-gap
  variable: coverage_gap
  label: Insuficiência de valor de reservas
  unit: milhões USD
  decimals: 2
behavior:
  update: Recalcular toda sequência a partir do mesmo balanço inicial para cada mudança de controles, sem acumular
    mints, choques ou resgates. Valor do choque só reduz marcação dos títulos, não caixa nem oferta. Quando não
    há necessidade de venda, não vender títulos apenas por haver capacidade. Processar resgate até recursos mobilizados,
    com pagamento e burn simultâneos no modelo. Saldo pendente não é queimado nem somado duas vezes. Exibir diferenças
    com unidades; para valores fracionários cálculo interno integral, arredondar só exibição. Reset retorna 0/5/20/0.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: 'Padrão: cash_pct=20%, pedidos 5 milhões, sem novas emissões nem choque.'
  question: Cobertura de 100% garante cumprimento de todos os pedidos nesta janela?
  expected_insight: Não. Caixa 2 + venda possível 2 = USD 4 milhões mobilizáveis, paga 4, 1 milhão USDx pendente.
    Oferta e reservas finais 6 milhões; cobertura 100%.
- action: Mantenha parâmetros e aplique redução de 10% nos títulos.
  question: Quais dimensões pioram?
  expected_insight: Valor de títulos cai de 8 para 7,2 milhões; cobertura anterior 92%. Recursos mobilizáveis 3,8;
    pendentes 1,2. Cobertura final cerca de 87,10%; déficit absoluto de reservas de USD 0,8 milhão.
- action: Volte choque a zero e altere nova emissão para 2 milhões.
  question: Por que maior emissão neste cenário aumenta caixa e não dilui a cobertura?
  expected_insight: Os USD recebidos entram integralmente no caixa. Com 4 de caixa e capacidade de 2, paga 5, vende
    1; oferta final 7, reservas 7. A emissão pressupõe recebimento prévio.
fallback:
  description: 'Padrão: 10 milhões USDx inicialmente, caixa USD 2 mi e títulos USD 8 mi, mint zero, choque zero.
    Pedidos 5 mi; vende máximo USD 2 mi em títulos, mobiliza 4 mi, paga e retira 4 mi USDx. Pendências 1 mi USDx,
    caixa final zero, títulos 6 mi, reserva 6 mi, oferta 6 mi, cobertura 100% sempre.'
  default_inputs:
    mint_m: 0
    redemption_m: 5
    cash_pct: 20
    shock_pct: 0
  default_outputs:
    cash_initial: 2
    securities_initial: 8
    supply_before: 10
    cash_before: 2
    valuation_loss: 0
    securities_marked: 8
    reserve_before: 10
    coverage_before: 100
    sale_capacity: 2
    mobilizable: 4
    need_sale: 3
    securities_sold: 2
    redeemed_paid: 4
    burned: 4
    pending_m: 1
    cash_after: 0
    securities_after: 6
    reserve_after: 6
    supply_after: 6
    coverage_after: 100
    coverage_gap: 0
  alternative_text: As reservas cobrem integralmente a oferta, mas apenas parte é mobilizável na janela. Um milhão
    de tokens com pedido de resgate ainda não foi pago nem retirado de circulação.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      mint_m: 0
      redemption_m: 5
      cash_pct: 20
      shock_pct: 0
    expected:
      coverage_before: 100
      mobilizable: 4
      redeemed_paid: 4
      pending_m: 1
      reserve_after: 6
      supply_after: 6
      coverage_after: 100
    tolerance: 1.0e-06
  - name: shock
    inputs:
      mint_m: 0
      redemption_m: 5
      cash_pct: 20
      shock_pct: 10
    expected:
      valuation_loss: 0.8
      securities_marked: 7.2
      coverage_before: 92
      mobilizable: 3.8
      redeemed_paid: 3.8
      pending_m: 1.2
      supply_after: 6.2
      reserve_after: 5.4
      coverage_after: 87.09677419354838
      coverage_gap: 0.8
    tolerance: 1.0e-06
  - name: mint_liquidity
    inputs:
      mint_m: 2
      redemption_m: 5
      cash_pct: 20
      shock_pct: 0
    expected:
      supply_before: 12
      cash_before: 4
      mobilizable: 6
      securities_sold: 1
      redeemed_paid: 5
      pending_m: 0
      supply_after: 7
      reserve_after: 7
      coverage_after: 100
    tolerance: 1.0e-06
  - name: cash_sufficient
    inputs:
      mint_m: 0
      redemption_m: 5
      cash_pct: 50
      shock_pct: 0
    expected:
      cash_before: 5
      sale_capacity: 1.25
      securities_sold: 0
      redeemed_paid: 5
      cash_after: 0
      reserve_after: 5
      supply_after: 5
    tolerance: 1.0e-06
  - name: no_demand_shock
    inputs:
      mint_m: 0
      redemption_m: 0
      cash_pct: 10
      shock_pct: 10
    expected:
      valuation_loss: 0.9
      reserve_before: 9.1
      coverage_before: 91
      redeemed_paid: 0
      pending_m: 0
      reserve_after: 9.1
      supply_after: 10
      coverage_after: 91
    tolerance: 1.0e-06
  - name: mint_without_redemption
    inputs:
      mint_m: 2
      redemption_m: 0
      cash_pct: 10
      shock_pct: 0
    expected:
      supply_before: 12
      cash_before: 3
      redeemed_paid: 0
      supply_after: 12
      reserve_after: 12
      coverage_after: 100
    tolerance: 1.0e-06
  - name: partial_sale
    inputs:
      mint_m: 0.5
      redemption_m: 3
      cash_pct: 20
      shock_pct: 0
    expected:
      cash_before: 2.5
      securities_sold: 0.5
      redeemed_paid: 3
      pending_m: 0
      supply_after: 7.5
      reserve_after: 7.5
    tolerance: 1.0e-06
  invariants:
  - Oferta antes=10+mint; reservas antes=10+mint−valuation_loss. Resgate pago e burn correspondem um a um no modelo,
    pending_m=pedido−burned>=0.
  - 0<=securities_sold<=sale_capacity; caixa/títulos após nunca negativos; reserve_after=reserve_before−redeemed_paid;
    supply_after=supply_before−burned e >=5; evitar divisão por zero.
  - coverage_gap=valuation_loss em todos estados; se choque=0, cobertura 100% antes e depois; se choque>0, cobertura<100%,
    não se conclui automaticamente valor de mercado do token.
  - Pendência de resgate depende de liquidez e demanda; não acrescentar obrigação em duplicidade. Os valores cabem
    nos eixos; mobilizable<=8,25 milhões USD.
  interactions:
  - Testar zero e máximo de demanda; se demanda zero, não vender títulos nem queimar tokens.
  - Subir cash_pct mantendo os demais parâmetros; a liquidez muda independentemente da cobertura sem choque.
  - Testar estresse e mint; confirmar atualização coerente dos três momentos e reset.
```

A simulação é propositalmente restrita. O resgate parcial é uma hipótese para mostrar a restrição de recursos; não pretende descrever procedimentos reais ou sugerir que uma instituição possa deixar de cumprir obrigações. Na prática, qualidade, segregação, disponibilidade, titularidade e custódia dos ativos, concentração de bancos, maturidade e gestão de liquidez são relevantes. Uma atestação de reservas em uma data não assegura liquidez em todas as datas, nem demonstra isoladamente todas as obrigações e riscos da organização.

O emissor pode obter remuneração de parte dos ativos de reserva, conforme a estrutura. Isso não significa que o detentor do token receba essa remuneração. Um produto que paga rendimento sobre stablecoins pode introduzir relações econômicas adicionais — empréstimo, investimento, risco de contraparte ou outras estruturas — distintas da mera posse do token.

## 5. O peg: mercado primário e secundário

Por que uma stablecoin que busca representar um dólar normalmente negocia próximo de um dólar? Para uma stablecoin com emissão e resgate a par, existem duas relações:

- **Mercado primário:** relação com o emissor, em que participantes habilitados podem criar ou resgatar tokens nas condições aplicáveis.
- **Mercado secundário:** relações entre participantes que negociam tokens a preços de mercado, em exchanges, OTC ou outros ambientes.

Se a cotação secundária cair abaixo de US$ 1, um participante com acesso ao resgate e capital disponível pode comprar tokens e tentar convertê-los em USD a par. Se negociar acima de US$ 1, pode buscar emissão e venda. Essa pressão econômica tende a aproximar os valores, mas depende da possibilidade de executar e cumprir os fluxos.

**Exemplo resolvido.** Uma instituição pode comprar USDx na exchange ao ask de 0,99 USD/USDx e resgatar cada unidade pelo equivalente líquido de 0,998 USD, após custos hipotéticos conhecidos. Em 100.000 tokens, a diferença econômica seria US$ 800, se as duas etapas forem cumpridas pelo preço e prazo assumidos.

O raciocínio inverso vale para o prêmio: se o custo total de emissão for 1,002 USD/USDx e a instituição puder vender no bid de 1,01, a diferença potencial seria US$ 800 para 100.000 unidades.

Não basta observar que o mid está diferente de 1. Para comprar, importa o ask; para vender, importa o bid. Taxas, mínimos, custo de oportunidade, tempo, disponibilidade de saldos, transferências e risco de falha do resgate influenciam o resultado.

```aqf-widget
schema_version: '1.0'
id: peg-primary-secondary-band
type: financial-simulator
title: Quando o desvio do peg supera os custos modelados?
learning_objective: Distinguir peg, bid/ask e valor líquido de emissão/resgate e calcular margem condicional em
  duas direções.
instruction: Altere o mid secundário, o custo completo simplificado de acesso ao emissor e a disponibilidade de
  conversão primária. Compare as duas rotas hipotéticas.
data:
  kind: hypothetical
  peg_USD_per_USDx: 1
  secondary_halfspread_USD_per_USDx: 0.0005
  amount_USDx: 100000
assumptions:
- USDx fictício, referência 1 USD por USDx. Mercado secundário com meio-spread absoluto fixo 0,0005 USD/USDx em
  torno do mid, mesma profundidade hipotética suficiente para 100.000 tokens em ambos lados. Preços e custos fixos
  para o cenário.
- Custo primário agregado simétrico em bps do peg (1 USD) por token, inclui por hipótese todos custos modelados
  de conversão e movimentação; mint custa 1+c USD/USDx, redeem dá 1−c USD/USDx líquidos. Não modelar prazos, funding
  variável, tamanho mínimo, risco de mudança de preço, resgate não honrado, crédito ou capacidade efetiva de liquidar.
  O resultado é margem condicional às premissas, não garantia de arbitragem.
- 'Rota abaixo do peg: comprar USDx no ask e converter por resgate. Rota acima: emitir USDx e vender no bid. Se
  primary_access=no, valores de margem são estritamente contrafactuais; nenhuma rota primária disponível neste modelo.
  Se margem <=0, condição econômica de diferença positiva não atendida.'
- Não recomendar operação e não gerar ordens. Os thresholds são para valores de mid nesta estrutura fixa de spread/custo,
  não banda universal do peg.
inputs:
- id: secondary_mid
  label: Mid secundário USD/USDx
  type: slider
  unit: USD/USDx
  min: 0.97
  max: 1.03
  step: 0.005
  default: 0.99
- id: primary_cost_bps
  label: Custo agregado por token na conversão primária
  type: slider
  unit: bps do peg
  min: 0
  max: 100
  step: 10
  default: 20
- id: primary_access
  label: Acesso elegível ao mercado primário (hipótese)
  type: select
  unit: estado
  options:
  - id: 'yes'
    label: Disponível no cenário
  - id: 'no'
    label: Indisponível no cenário
  default: 'yes'
model:
  definitions:
  - symbol: secondary_mid
    unit: USD/USDx
    meaning: Referência secundária
  - symbol: primary_cost_bps
    unit: bps
    meaning: Custo primário relativo ao peg
  - symbol: primary_access
    unit: estado
    meaning: Acesso a mint/redeem
  - symbol: peg
    unit: USD/USDx
    meaning: Paridade-alvo
  - symbol: halfspread
    unit: USD/USDx
    meaning: Meio-spread absoluto
  - symbol: amount
    unit: USDx
    meaning: Quantidade em ambas rotas
  - symbol: cost_unit
    unit: USD/USDx
    meaning: Custo total primário por token
  - symbol: secondary_bid
    unit: USD/USDx
    meaning: Preço obtido ao vender
  - symbol: secondary_ask
    unit: USD/USDx
    meaning: Preço pago ao comprar
  - symbol: mint_cost
    unit: USD/USDx
    meaning: Custo total de emissão
  - symbol: redeem_net
    unit: USD/USDx
    meaning: Recebimento líquido no resgate
  - symbol: redeem_margin
    unit: USD
    meaning: Compra no ask, resgate líquido menos valor pago
  - symbol: mint_margin
    unit: USD
    meaning: Venda no bid, descontado custo total de emissão
  - symbol: lower_mid
    unit: USD/USDx
    meaning: Limite inferior de mid em que compra/resgate zera
  - symbol: upper_mid
    unit: USD/USDx
    meaning: Limite superior de mid em que emissão/venda zera
  - symbol: best_conditional_margin
    unit: USD
    meaning: Maior margem positiva teórica, zero se nenhuma
  - symbol: accessible_positive_margin
    unit: USD
    meaning: Maior margem positiva condicional se houver acesso, senão zero de oportunidade disponível, não P&L
      realizado
  - symbol: scenario_state
    unit: texto
    meaning: Estado econômico hipotético
  expressions:
  - target: peg
    formula: '1'
  - target: halfspread
    formula: '0.0005'
  - target: amount
    formula: '100000'
  - target: cost_unit
    formula: primary_cost_bps/10000
  - target: secondary_bid
    formula: secondary_mid-halfspread
  - target: secondary_ask
    formula: secondary_mid+halfspread
  - target: mint_cost
    formula: peg+cost_unit
  - target: redeem_net
    formula: peg-cost_unit
  - target: redeem_margin
    formula: amount*(redeem_net-secondary_ask)
  - target: mint_margin
    formula: amount*(secondary_bid-mint_cost)
  - target: lower_mid
    formula: redeem_net-halfspread
  - target: upper_mid
    formula: mint_cost+halfspread
  - target: best_conditional_margin
    formula: max(0,redeem_margin,mint_margin)
  - target: accessible_positive_margin
    formula: best_conditional_margin if primary_access == 'yes' else 0
  - target: scenario_state
    formula: '''blocked'' if primary_access == ''no'' else (''redeem-positive'' if redeem_margin > 0 else (''mint-positive''
      if mint_margin > 0 else ''neither-positive''))'
visualization:
  kind: peg-executable-band
  layout: 'Régua de preços em USD/USDx fixa [0,965;1,035], pontos e etiquetas de peg=1, mid, bid e ask. Em linha
    separada na mesma escala, mostrar preços líquidos primários redeem_net e mint_cost. Banda [lower_mid,upper_mid]
    sombreada e rotulada como região de mid sem margem positiva sob o custo e spread modelados; não confundir com
    intervalo de confiança. Se primary_access=no, preservar valores para aprendizado com rótulo contrafactual e
    estilo tracejado nas referências primárias. Dois cartões de rotas com fluxos USD: compra e resgate, emissão
    e venda; mostrar custos já incluídos e quantidade 100 mil; não somar novamente o custo unitário. Gráfico de
    barras divergentes do resultado condicional de cada rota em USD, eixo fixo [−4500,3500] com zero demarcado,
    label positivo ou negativo. Se não tem acesso, barras visíveis mas marcadas contrafactuais e estado bloqueado
    (não mostrar zero como se fosse margem originalmente calculada). Estado de saída: blocked=sem acesso no cenário;
    redeem-positive=compra/resgate tem margem condicional positiva; mint-positive=emissão/venda tem margem condicional
    positiva; neither-positive=nenhuma das duas supera custos. Evitar sinais ou cores de call-to-action financeiro,
    não chamar de sinal de recomendação. Tabela de preços e cálculo acessível com sinais. Mobile empilhar.'
outputs:
- id: secondary-bid
  variable: secondary_bid
  label: Bid secundário
  unit: USD/USDx
  decimals: 4
- id: secondary-ask
  variable: secondary_ask
  label: Ask secundário
  unit: USD/USDx
  decimals: 4
- id: mint-cost
  variable: mint_cost
  label: Emissão, custo total hipotético
  unit: USD/USDx
  decimals: 4
- id: redeem-net
  variable: redeem_net
  label: Resgate, recebimento líquido hipotético
  unit: USD/USDx
  decimals: 4
- id: lower-mid
  variable: lower_mid
  label: Limite inferior de mid sem margem positiva
  unit: USD/USDx
  decimals: 4
- id: upper-mid
  variable: upper_mid
  label: Limite superior de mid sem margem positiva
  unit: USD/USDx
  decimals: 4
- id: redeem-margin
  variable: redeem_margin
  label: Margem hipotética compra/resgate
  unit: USD
  decimals: 2
- id: mint-margin
  variable: mint_margin
  label: Margem hipotética emissão/venda
  unit: USD
  decimals: 2
- id: best-conditional-margin
  variable: best_conditional_margin
  label: Melhor margem positiva teórica (ou zero)
  unit: USD
  decimals: 2
behavior:
  update: Ao alterar qualquer controle, recalcular bid, ask, referências, banda e margens. Se acesso indisponível,
    manter cálculos contrafactuais e exibir diagnóstico, não simular transação. Limiar estrito margem>0; uma igualdade
    não é ganho. Exibir custo em bps transformado para taxa por unidade, preços 4 casas e USD 2. Manter eixos fixos
    e rótulos. Reset 0,99/20/yes.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: 'Padrão: mid 0,99, custo de 20 bps, com acesso.'
  question: Qual preço entra no cálculo para comprar no secundário?
  expected_insight: Ask 0,9905, resgate líquido 0,9980, diferença 0,0075 por token; margem condicional USD 750.
- action: Eleve mid a 1,00 mantendo custo.
  question: Estar exatamente no peg elimina o custo de negociar?
  expected_insight: Ambas rotas têm perda teórica de USD 250 com spread e custo. Banda de mid sem margem positiva
    0,9975 a 1,0025.
- action: Mude mid a 1,02 e compare custo e disponibilidade de acesso.
  question: Qual papel tem a infraestrutura primária?
  expected_insight: 'Com 20 bps e acesso, venda no bid 1,0195 menos mint 1,0020: margem USD 1.750. Sem acesso essa
    rota é indisponível, mesmo com diferença positiva contrafactual.'
fallback:
  description: 'Padrão: peg 1, mid 0,9900, bid 0,9895, ask 0,9905. Custo primário 20 bps=0,002 USD/USDx: mint 1,0020,
    redeem líquido 0,9980. Margem compra/resgate USD 750, margem emissão/venda −USD 1.250. Mid sem margem positiva
    de 0,9975 até 1,0025. Acesso assumido disponível; execução e liquidação não garantidas.'
  default_inputs:
    secondary_mid: 0.99
    primary_cost_bps: 20
    primary_access: 'yes'
  default_outputs:
    peg: 1
    halfspread: 0.0005
    amount: 100000
    cost_unit: 0.002
    secondary_bid: 0.9895
    secondary_ask: 0.9905
    mint_cost: 1.002
    redeem_net: 0.998
    redeem_margin: 750
    mint_margin: -1250
    lower_mid: 0.9975
    upper_mid: 1.0025
    best_conditional_margin: 750
    accessible_positive_margin: 750
    scenario_state: redeem-positive
  alternative_text: O ask de mercado ficou abaixo do resgate líquido hipotético e a diferença cobre os custos modelados.
    Quando o acesso não existe, os valores são contrafactuais, não uma oportunidade executável.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      secondary_mid: 0.99
      primary_cost_bps: 20
      primary_access: 'yes'
    expected:
      secondary_bid: 0.9895
      secondary_ask: 0.9905
      redeem_net: 0.998
      mint_cost: 1.002
      redeem_margin: 750
      mint_margin: -1250
      scenario_state: redeem-positive
    tolerance: 1.0e-06
  - name: parity
    inputs:
      secondary_mid: 1
      primary_cost_bps: 20
      primary_access: 'yes'
    expected:
      redeem_margin: -250
      mint_margin: -250
      best_conditional_margin: 0
      lower_mid: 0.9975
      upper_mid: 1.0025
      scenario_state: neither-positive
    tolerance: 1.0e-06
  - name: premium
    inputs:
      secondary_mid: 1.02
      primary_cost_bps: 20
      primary_access: 'yes'
    expected:
      mint_margin: 1750
      redeem_margin: -2250
      accessible_positive_margin: 1750
      scenario_state: mint-positive
    tolerance: 1.0e-06
  - name: blocked
    inputs:
      secondary_mid: 0.99
      primary_cost_bps: 20
      primary_access: 'no'
    expected:
      redeem_margin: 750
      best_conditional_margin: 750
      accessible_positive_margin: 0
      scenario_state: blocked
    tolerance: 1.0e-06
  - name: discount_max_cost
    inputs:
      secondary_mid: 0.97
      primary_cost_bps: 100
      primary_access: 'yes'
    expected:
      redeem_margin: 1950
      mint_margin: -4050
      lower_mid: 0.9895
      upper_mid: 1.0105
    tolerance: 1.0e-06
  - name: premium_zero_cost
    inputs:
      secondary_mid: 1.03
      primary_cost_bps: 0
      primary_access: 'yes'
    expected:
      redeem_margin: -3050
      mint_margin: 2950
      lower_mid: 0.9995
      upper_mid: 1.0005
    tolerance: 1.0e-06
  - name: discount_insufficient
    inputs:
      secondary_mid: 0.995
      primary_cost_bps: 50
      primary_access: 'yes'
    expected:
      redeem_margin: -50
      mint_margin: -1050
      best_conditional_margin: 0
      scenario_state: neither-positive
    tolerance: 1.0e-06
  invariants:
  - Bid<=mid<=ask; mint_cost>=peg>=redeem_net; lower_mid<=peg<=upper_mid. Todas grandezas cabem nos eixos.
  - redeem_margin>0 se e somente se secondary_mid<lower_mid; mint_margin>0 se e somente se secondary_mid>upper_mid.
    As duas rotas não podem ter margens positivas simultâneas.
  - Soma das margens = −2*amount*(cost_unit+halfspread), constante em mid. Acesso altera diagnóstico e oportunidade
    disponível, não os preços ou margens contrafactuais. Nenhum resultado é P&L realizado.
  interactions:
  - Mover mid para desconto/par/prêmio e elevar custo mantendo mid; verificar banda.
  - Alternar acesso e garantir impedimento das rotas mesmo quando margem positiva.
  - Reset restaura parâmetros; eixo e rótulos acessíveis sem hover.
```

Quando o preço se afasta da referência, falamos em *depeg*. Um desvio temporário pode refletir desequilíbrio de liquidez, restrições horárias ou custos; um desvio relevante também pode expressar expectativa de insuficiência ou indisponibilidade das reservas, risco de contraparte ou falha do mecanismo de estabilidade. A própria confiança dos participantes pode influenciar a procura por resgate. Não devemos concluir a causa apenas observando o preço.

> **Quant Perspective —** Uma mesa distingue o peg (referência), preço secundário (bid/ask no mercado e volume executável), valor líquido de resgate/emissão (condições contratuais e operacionais) e marca utilizada em risco e P&L. A diferença entre essas grandezas é economicamente importante. USDx/USD não é necessariamente uma constante igual a 1.

## 6. On-ramp, off-ramp e o caminho do dinheiro

Na Aula 14, separamos câmbio, pagamentos e mensageria. Com stablecoins, surge um ativo que pode servir de meio intermediário entre registros e sistemas distintos.

Um **on-ramp** permite entrar no ecossistema de ativos digitais a partir de moeda fiduciária, por exemplo comprar USDx usando BRL e receber crédito na plataforma ou em carteira. Um **off-ramp** permite converter ativos digitais em moeda fiduciária e entregar ou disponibilizar essa moeda. Esses mecanismos não se confundem com emissão e resgate: um participante pode comprar ou vender tokens existentes sem modificar sua oferta total.

### Duas arquiteturas de uso

- **Entrega em stablecoin:** pagador compra USDx e transfere ao beneficiário, que decide manter ou converter os tokens. A obrigação comercial deve admitir essa forma de pagamento.
- **Stablecoin como trilho intermediário:** pagador entrega BRL e beneficiário recebe USD fiduciário. Prestadores utilizam USDx na etapa intermediária; o usuário não precisa necessariamente manter o token. O arranjo pode usar carteiras, exchanges, provedores de liquidez e sistemas bancários locais.

No segundo cenário, considere dois prestadores genéricos, A no lado de origem e B no destino. Não é necessário que sejam a mesma entidade. Cada um possui acesso às contas e serviços necessários sob as regras aplicáveis. 

| Etapa | O que ocorre | Registro que deve ser reconciliado |
|---|---|---|
| 1. Cotação | Estima-se quantidade de USDx, taxa de compra em BRL, preço de venda no destino, custos e valor líquido. | Quote, validade, valor e moeda, identificador do pagamento. |
| 2. Entrada fiat/on-ramp | A recebe BRL e compra USDx de um provedor, ou usa seu inventário existente. | Pagamento local confirmado, aquisição ou baixa de inventário. |
| 3. Transferência on-chain | Tokens são enviados em rede e ativo compatíveis para carteira de B. | Instrução, aprovação, hash/evento, quantidade, estado do bloco. |
| 4. Recepção e off-ramp | B reconhece o crédito conforme sua política e vende USDx ou o resgata, se tiver acesso. | Recebimento válido, ledger interno, negócio ou resgate. |
| 5. Pagamento fiat | B instrui o crédito em USD ao destinatário, com recursos efetivamente disponíveis. | Instrução bancária, liquidação e confirmação do crédito. |
| 6. Reconciliação e recomposição | Prestadores verificam compromissos, saldos e entregas; recompõem inventário e caixa conforme necessário. | Posições, extratos, eventos pendentes e custos. |

<!-- AUTHOR: Renderizar como diagrama de fluxo horizontal em três domínios: trilho BRL de origem, trilho on-chain USDx, trilho USD fiduciário de destino. Acima, mensagens/estados de cada etapa; abaixo, valores/ativos em moeda correta e quem detém o saldo; não desenhar BRL nem USD fiat diretamente dentro da blockchain. Indicar que A e B são prestadores hipotéticos; conexão distinta a conversão, carteira e conta local. Reconciliação é transversal. Em mobile usar vertical e conservar rótulos; tabela acima é alternativa acessível. Não inserir instituições, logotipos, tempos ou taxas reais. -->

Uma transferência na blockchain não é uma ordem de crédito a uma conta bancária. A etapa on-chain pode ocorrer em horário distinto dos sistemas fiduciários. Se o cliente exige moeda local, ainda é necessário o off-ramp e uma forma de pagar no destino. A rede também não garante que uma stablecoin negociada numa blockchain esteja disponível em outra: representações nativas e tokens representados por pontes (*bridges*) podem ter mecanismos e riscos diferentes.

### Precificação ponta a ponta

Retomemos o pagamento para que o fornecedor receba US$ 1.000 líquidos. Assumimos:

- Referência cambial 5,00 BRL/USD; peg-alvo 1 USD/USDx.
- Ask local de 5,05 BRL/USDx (1% acima da referência conjunta à paridade).
- Bid do destino de 0,995 USD/USDx; tarifa fixa do off-ramp de US$ 5 deduzida do valor convertido.
- R$ 10 de tarifa na origem e R$ 10 de custo de rede convertido para BRL e repassado separadamente; a taxa de rede é efetivamente paga na moeda exigida pela rede, sem descontar tokens da quantidade enviada.

Para entregar US$ 1.000, o provedor precisa converter US$ 1.005 brutos. A quantidade de tokens necessária, sob essas hipóteses, é

$$Q=\frac{1.005}{0,995}\approx1.010,050251\text{ USDx}.$$

O cliente paga $Q\times5,05+20\approx\text{R\$ }5.120,75$, um custo por dólar entregue de aproximadamente 5,1208 BRL/USD. A diferença para o contravalor de referência de R$ 5.000 inclui o custo associado à aquisição em BRL, o preço secundário no destino, a tarifa de saída, a tarifa de entrada e a rede. O custo do cliente não é automaticamente receita líquida do provedor.

```aqf-widget
schema_version: '1.0'
id: stablecoin-payment-cost
type: financial-simulator
title: Quanto custa entregar USD no exterior?
learning_objective: Calcular de trás para frente a quantidade de tokens, o BRL total, a taxa cambial efetiva e a
  decomposição de custo da rota.
instruction: Escolha o USD líquido que o destinatário deve receber. Altere a cotação de aquisição e o bid no destino;
  observe a quantidade de tokens e o custo total em BRL.
data:
  kind: hypothetical
  reference_fx_BRL_per_USD: 5
  target_USD_per_USDx: 1
  origin_fee_BRL: 10
  network_fee_BRL: 10
  destination_fee_USD: 5
  direct_rate_BRL_per_USD: 5.04
  direct_fee_BRL: 25
assumptions:
- Cotações e tarifas hipotéticas, ambas as rotas entregam o mesmo USD líquido. Referência USD/BRL fixa em 5 BRL/USD,
  valor-alvo 1 USD/USDx. Ask de origem em BRL/USDx calculado sobre paridade cruzada de referência; bid do destino
  em USD/USDx é cotação executável independente, podendo desviar nos dois sentidos. Não confundir preço de mercado
  com peg.
- Não há desconto de tokens durante transferência. Tarifa de rede é paga na moeda exigida pela rede e custo equivalente
  em BRL é repassado ao cliente separadamente; origem cobra R$ 10 e rede R$ 10. Destino vende tokens, deduz USD
  5, paga o líquido. Todas quantidades e preços são executáveis integralmente, sem slippage adicional, arredondamento,
  mudança de preço ou atraso.
- Rota fiat direta alternativa hipotética converte ao preço de 5,04 BRL/USD e cobra R$ 25, sem outras tarifas. Não
  modelar juros, impostos, risco de contraparte, crédito, tempo, qualidade, limites, capital ou regras regulatórias
  de nenhuma rota. Não oferecer recomendação ou alegar vantagem real.
inputs:
- id: net_usd
  label: USD líquidos a entregar
  type: slider
  unit: USD
  min: 100
  max: 2000
  step: 100
  default: 1000
- id: origin_markup_bps
  label: Desvio do ask de origem sobre a referência
  type: slider
  unit: bps
  min: 0
  max: 200
  step: 50
  default: 100
- id: dest_bid
  label: Bid de venda no destino
  type: slider
  unit: USD/USDx
  min: 0.98
  max: 1.02
  step: 0.005
  default: 0.995
model:
  definitions:
  - symbol: net_usd
    unit: USD
    meaning: Valor líquido desejado
  - symbol: origin_markup_bps
    unit: bps
    meaning: Prêmio do ask local sobre paridade cruzada
  - symbol: dest_bid
    unit: USD/USDx
    meaning: Preço de venda secundária no destino
  - symbol: reference_fx
    unit: BRL/USD
    meaning: Referência fixa
  - symbol: peg
    unit: USD/USDx
    meaning: Valor-alvo, referência
  - symbol: dest_fee
    unit: USD
    meaning: Tarifa deduzida do valor convertido
  - symbol: origin_fee
    unit: BRL
    meaning: Tarifa cobrada na origem
  - symbol: network_fee
    unit: BRL
    meaning: Custo de rede repassado em BRL
  - symbol: direct_rate
    unit: BRL/USD
    meaning: Preço executável hipotético da rota direta
  - symbol: direct_fee
    unit: BRL
    meaning: Tarifa direta
  - symbol: origin_ask
    unit: BRL/USDx
    meaning: Ask local executável
  - symbol: gross_dest_usd
    unit: USD
    meaning: Valor antes da tarifa de saída
  - symbol: token_qty
    unit: USDx
    meaning: Quantidade necessária
  - symbol: token_sent
    unit: USDx
    meaning: Quantidade enviada
  - symbol: token_received
    unit: USDx
    meaning: Quantidade recebida
  - symbol: usd_converted
    unit: USD
    meaning: USD obtidos pela venda
  - symbol: usd_delivered
    unit: USD
    meaning: USD efetivamente entregues após tarifa
  - symbol: origin_principal
    unit: BRL
    meaning: Custo de aquisição dos tokens
  - symbol: total_brl
    unit: BRL
    meaning: BRL total cobrado
  - symbol: effective_rate
    unit: BRL/USD
    meaning: Custo em BRL por USD líquido
  - symbol: base_brl
    unit: BRL
    meaning: Contravalor de referência do valor líquido
  - symbol: dest_fee_brl
    unit: BRL
    meaning: Tarifa de saída avaliada à referência
  - symbol: dest_basis_brl
    unit: BRL
    meaning: Contribuição assinada da diferença entre valor-alvo e bid no destino
  - symbol: origin_markup_brl
    unit: BRL
    meaning: Prêmio sobre referência na aquisição dos tokens
  - symbol: extra_cost
    unit: BRL
    meaning: Diferença do total contra contravalor referencial
  - symbol: direct_brl
    unit: BRL
    meaning: Custo da rota fiat direta
  - symbol: direct_effective
    unit: BRL/USD
    meaning: Custo efetivo da rota direta
  - symbol: route_diff
    unit: BRL
    meaning: 'Diferença assinada: custo via token menos direto'
  expressions:
  - target: reference_fx
    formula: '5'
  - target: peg
    formula: '1'
  - target: dest_fee
    formula: '5'
  - target: origin_fee
    formula: '10'
  - target: network_fee
    formula: '10'
  - target: direct_rate
    formula: '5.04'
  - target: direct_fee
    formula: '25'
  - target: origin_ask
    formula: reference_fx*peg*(1+origin_markup_bps/10000)
  - target: gross_dest_usd
    formula: net_usd+dest_fee
  - target: token_qty
    formula: gross_dest_usd/dest_bid
  - target: token_sent
    formula: token_qty
  - target: token_received
    formula: token_sent
  - target: usd_converted
    formula: token_received*dest_bid
  - target: usd_delivered
    formula: usd_converted-dest_fee
  - target: origin_principal
    formula: token_qty*origin_ask
  - target: total_brl
    formula: origin_principal+origin_fee+network_fee
  - target: effective_rate
    formula: total_brl/net_usd
  - target: base_brl
    formula: net_usd*reference_fx
  - target: dest_fee_brl
    formula: dest_fee*reference_fx
  - target: dest_basis_brl
    formula: token_qty*(peg-dest_bid)*reference_fx
  - target: origin_markup_brl
    formula: token_qty*(origin_ask-reference_fx*peg)
  - target: extra_cost
    formula: total_brl-base_brl
  - target: direct_brl
    formula: net_usd*direct_rate+direct_fee
  - target: direct_effective
    formula: direct_brl/net_usd
  - target: route_diff
    formula: total_brl-direct_brl
visualization:
  kind: payment-route-and-cost-decomposition
  layout: 'Diagrama horizontal de fluxo desktop: BRL total do cliente → aquisição (origin_principal, origin_ask;
    tarifa origem e custo rede destacados separadamente) → USDx enviados/recebidos na rede (mesma quantidade) →
    venda a dest_bid em USD/USDx (USD bruto) → dedução USD 5 → USD líquido entregue. Cada caixa explicita a moeda;
    sem barra única misturando unidades. Não representar BRL ou USD fiat dentro da rede. Mostrar base_brl como cartão
    separado. Gráfico divergente por componente em BRL, eixo linear fixo −250 a +250, zero visível: dest_fee_brl,
    dest_basis_brl, origin_markup_brl, origin_fee, network_fee; sinais e valores explícitos, inclusive contribuição
    negativa quando bid>peg. Identidade em texto base + soma dos cinco componentes = total; extra_cost é soma, não
    componente adicional. Exibir total e effective_rate em destaque. Quadro duas rotas com USD líquido idêntico,
    BRL total, taxa efetiva, diferença assinada em BRL; rótulo "via token mais caro", "via token menos caro" ou
    "mesmo custo" neste cenário, não recomendação. Sem alegações de velocidade ou preço de produtos reais. Mobile
    empilhar fluxo e manter valores textuais e tabela acessível.'
outputs:
- id: origin-ask
  variable: origin_ask
  label: Ask aquisição
  unit: BRL/USDx
  decimals: 4
- id: token-qty
  variable: token_qty
  label: Quantidade a adquirir e transferir
  unit: USDx
  decimals: 6
- id: token-received
  variable: token_received
  label: Quantidade recebida no destino
  unit: USDx
  decimals: 6
- id: gross-dest-usd
  variable: gross_dest_usd
  label: USD antes da tarifa do destino
  unit: USD
  decimals: 2
- id: usd-delivered
  variable: usd_delivered
  label: USD líquido entregue
  unit: USD
  decimals: 2
- id: origin-principal
  variable: origin_principal
  label: Aquisição de tokens
  unit: BRL
  decimals: 2
- id: base-brl
  variable: base_brl
  label: Contravalor à referência do USD líquido
  unit: BRL
  decimals: 2
- id: dest-fee-brl
  variable: dest_fee_brl
  label: Tarifa do destino à referência
  unit: BRL
  decimals: 2
- id: dest-basis-brl
  variable: dest_basis_brl
  label: Desvio de preço no destino
  unit: BRL
  decimals: 2
- id: origin-markup-brl
  variable: origin_markup_brl
  label: Prêmio no ask de origem
  unit: BRL
  decimals: 2
- id: origin-fee
  variable: origin_fee
  label: Tarifa origem
  unit: BRL
  decimals: 2
- id: network-fee
  variable: network_fee
  label: Custo rede
  unit: BRL
  decimals: 2
- id: extra-cost
  variable: extra_cost
  label: Custo adicional líquido contra referência
  unit: BRL
  decimals: 2
- id: total-brl
  variable: total_brl
  label: Total via stablecoin
  unit: BRL
  decimals: 2
- id: effective-rate
  variable: effective_rate
  label: Taxa efetiva via stablecoin
  unit: BRL/USD
  decimals: 4
- id: direct-brl
  variable: direct_brl
  label: Total via fiat direto (hipótese)
  unit: BRL
  decimals: 2
- id: direct-effective
  variable: direct_effective
  label: Taxa efetiva direta (hipótese)
  unit: BRL/USD
  decimals: 4
- id: route-diff
  variable: route_diff
  label: Diferença via token − direto
  unit: BRL
  decimals: 2
behavior:
  update: Recalcular toda rota a partir do USD líquido; gross-up da tarifa de saída antes de dividir pelo bid. Preço
    local não depende do bid destino; mostrar cotações independentes. Alterar cada controle atualiza diagramas,
    tabela e valores. Nunca arredondar a quantidade intermediária para calcular o total. Exibir quantidade com 6
    casas e resultado BRL com 2. Tarifa de rede não é deduzida dos tokens; evitar dupla contagem das tarifas; nenhuma
    operação real. Rótulo de comparação segue sinal de route_diff calculado; em empate numérico exibir "mesmo custo".
    Reset 1000/100/0,995.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: 'Padrão: USD 1.000 líquidos, 100 bps, bid 0,995.'
  question: Por que a compra precisa superar 1.000 tokens?
  expected_insight: São necessários USD 1.005 brutos e cada USDx obtém USD 0,995; quantidade 1.010,050251. Total
    R$ 5.120,75; direto hipotético R$ 5.065,00.
- action: Aumente o bid para 1,000, mantendo as outras escolhas.
  question: Qual custo desaparece?
  expected_insight: Desvio do destino passa a zero; quantidade 1.005 e total R$ 5.095,25. Permanecem prêmio de aquisição
    e tarifas.
- action: Reduza a origem para 0 bps e ponha bid 1,020.
  question: Por que a contribuição do destino fica negativa?
  expected_insight: Neste cenário o destino compra acima do valor-alvo; para entregar USD 1.000 compra-se menos
    USDx. Total R$ 4.946,47, mas não é garantia de preço simultaneamente executável no mercado real.
- action: Ponha bid em 1,000 e origem em 0 bps; compare USD 100 e USD 2.000 líquidos.
  question: Qual efeito das tarifas fixas no custo efetivo?
  expected_insight: As tarifas somam R$ 45 na rota token; a taxa efetiva é 5,45 para 100 e 5,0225 para 2.000. A
    mesma tarifa pesa mais na remessa pequena.
fallback:
  description: 'No padrão cliente deseja USD 1.000 líquidos. Ask 5,05 BRL/USDx, bid 0,995 USD/USDx. USD bruto 1.005;
    quantidade 1.010,050251 USDx; principal R$ 5.100,75 e duas tarifas BRL 10+10; entrega USD 1.000 após saída USD
    5. Total R$ 5.120,75; direto hipotético R$ 5.065,00; diferença R$ 55,75. Componentes em BRL: referência 5.000;
    USD 5 avaliados à referência =25; desvio destino 25,251256; prêmio origem 50,502513; origem 10 e rede 10.'
  default_inputs:
    net_usd: 1000
    origin_markup_bps: 100
    dest_bid: 0.995
  default_outputs:
    origin_ask: 5.05
    gross_dest_usd: 1005
    token_qty: 1010.0502512562814
    token_sent: 1010.0502512562814
    token_received: 1010.0502512562814
    usd_converted: 1005
    usd_delivered: 1000
    origin_principal: 5100.753768844221
    total_brl: 5120.753768844221
    effective_rate: 5.120753768844221
    base_brl: 5000
    dest_fee_brl: 25
    dest_basis_brl: 25.251256281407034
    origin_markup_brl: 50.50251256281407
    origin_fee: 10
    network_fee: 10
    extra_cost: 120.7537688442211
    direct_brl: 5065
    direct_effective: 5.065
    route_diff: 55.753768844221106
  alternative_text: A origem vende a quantidade de tokens que assegura USD 1.005 antes da tarifa de saída. O valor
    final líquido é USD 1.000 em ambas as rotas. Custo via token supera a hipótese direta em R$ 55,75 no cenário
    padrão.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      net_usd: 1000
      origin_markup_bps: 100
      dest_bid: 0.995
    expected:
      token_qty: 1010.0502512562814
      total_brl: 5120.753768844221
      effective_rate: 5.120753768844221
      route_diff: 55.753768844221106
      dest_basis_brl: 25.251256281407034
      origin_markup_brl: 50.50251256281407
      usd_delivered: 1000
    tolerance: 1.0e-06
  - name: small_at_par
    inputs:
      net_usd: 100
      origin_markup_bps: 0
      dest_bid: 1
    expected:
      token_qty: 105
      total_brl: 545
      effective_rate: 5.45
      route_diff: 16
      dest_basis_brl: 0
      origin_markup_brl: 0
    tolerance: 1.0e-06
  - name: max_cost
    inputs:
      net_usd: 2000
      origin_markup_bps: 200
      dest_bid: 0.98
    expected:
      token_qty: 2045.9183673469388
      total_brl: 10454.183673469388
      effective_rate: 5.227091836734694
      route_diff: 349.18367346938777
      dest_basis_brl: 204.59183673469389
      origin_markup_brl: 204.59183673469389
    tolerance: 1.0e-06
  - name: premium
    inputs:
      net_usd: 1000
      origin_markup_bps: 0
      dest_bid: 1.02
    expected:
      token_qty: 985.2941176470588
      total_brl: 4946.470588235294
      effective_rate: 4.946470588235294
      route_diff: -118.52941176470588
      dest_basis_brl: -98.52941176470588
      origin_markup_brl: 0
    tolerance: 1.0e-06
  - name: premium_max_amount
    inputs:
      net_usd: 2000
      origin_markup_bps: 0
      dest_bid: 1.02
    expected:
      token_qty: 1965.686274509804
      total_brl: 9848.43137254902
      effective_rate: 4.9242156862745095
      route_diff: -256.5686274509804
      dest_basis_brl: -196.5686274509804
    tolerance: 1.0e-06
  - name: par_with_markup
    inputs:
      net_usd: 1000
      origin_markup_bps: 100
      dest_bid: 1
    expected:
      token_qty: 1005
      total_brl: 5095.25
      effective_rate: 5.09525
      route_diff: 30.25
      dest_basis_brl: 0
      origin_markup_brl: 50.25
    tolerance: 1.0e-06
  - name: small_max_prices
    inputs:
      net_usd: 100
      origin_markup_bps: 200
      dest_bid: 0.98
    expected:
      token_qty: 107.14285714285714
      total_brl: 566.4285714285714
      effective_rate: 5.664285714285715
      route_diff: 37.42857142857143
      dest_basis_brl: 10.714285714285714
      origin_markup_brl: 10.714285714285714
    tolerance: 1.0e-06
  invariants:
  - token_qty=token_sent=token_received>0; usd_converted=gross_dest_usd; usd_delivered=net_usd em todo domínio.
  - total_brl=base_brl+dest_fee_brl+dest_basis_brl+origin_markup_brl+origin_fee+network_fee; extra_cost=total_brl−base_brl;
    sinal de dest_basis_brl contrário ao desvio bid−peg. Componentes no eixo −250..250. Preços e totais positivos;
    contribuição assinada pode ser negativa.
  - direct_brl=net_usd*direct_rate+direct_fee; diferença refere-se ao mesmo valor líquido entregue. Custo total
    diminui quando bid aumenta, mantidos alvo e ask; aumenta com markup maior, mantidos alvo e bid.
  interactions:
  - Testar desconto/par/prêmio no destino, markup zero e máximo, valores líquidos extremos; conferir unidade BRL/USDx
    e USD/USDx.
  - Checar sinais do gráfico, soma dos cinco componentes, comparação de rotas e quantidade igual enviada/recebida.
  - Reset, sem acumular transações; manter o valor líquido exato dentro do modelo apesar de arredondamentos visuais.
```

O modelo compara um caminho via USDx com uma hipótese de pagamento fiat direto de taxa 5,04 e tarifa fixa R$ 25, valor líquido entregue idêntico e sem outros custos. É uma comparação didática de preços hipotéticos, não de qualidade, velocidade ou ofertas de mercado. Um caminho mais curto ou uma taxa de blockchain baixa não garante menor custo final: as duas pontas podem dominar a economia da rota.

## 7. Tesouraria, riscos e automação: o que uma mesa precisa administrar?

### Inventário e liquidez em várias formas de dinheiro

Uma tesouraria pode comprar tokens conforme cada demanda, ou manter inventário para agilizar a entrega. Essa decisão troca custo de manter capital e risco de preço/contraparte por disponibilidade imediata. O mesmo vale para o provedor de destino: pode manter USD em uma conta bancária para pagar antes de receber o produto da conversão do token.

**Exemplo.** B tem US$ 10.000 de caixa disponível para pagamentos, recebe stablecoins e se compromete, em três operações, a creditar US$ 3.000 líquidos cada. Se já paga os três beneficiários antes de liquidar as conversões correspondentes para USD, restam US$ 1.000 de caixa; um quarto pagamento de US$ 3.000 exigiria outros US$ 2.000, a menos que o caixa seja recomposto. Tokens disponíveis não são caixa bancário disponível até a conversão e entrega pela infraestrutura pertinente.

O balanço da mesa pode conter BRL, USD, stablecoins em diferentes custodians/venues e exposições de derivativos. Um hedge de USD/BRL pode reduzir exposição à variação cambial do valor em reais do inventário, mas não elimina a oscilação de USDx/USD nem risco de crédito, custo de transferência ou indisponibilidade de saldo. São dois preços diferentes:

$$\text{BRL por USDx}\ (\text{paridade cruzada de referência})=\underbrace{\text{BRL por USD}}_{\text{FX}}\times\underbrace{\text{USD por USDx}}_{\text{preço do token}}.$$

A cotação executável pode incluir ainda spread de cada mercado, custos de rota e basis específicos. Inventário consolidado e caixa utilizável são dimensões distintas: um token em uma carteira, um saldo na exchange e um crédito a receber podem representar exposições semelhantes, mas ter disponibilidade diferente.

### Onde a jornada pode falhar?

| Risco | Exemplo | Relevância para o controle |
|---|---|---|
| Depeg e contraparte | Preço de USDx cai, resgate fica indisponível ou reserva perde valor. | Exposição por emissor, termos, preço secundário e liquidez. |
| Preço cambial e execução | Cliente recebe cotação fixa antes de o provedor executar a compra e venda. | Validade da cotação, limites, hedge e resultado realizado. |
| Funding e liquidez | Conversão ou resgate não credita USD antes do prazo do fornecedor. | Caixa por moeda, conta, horário, obrigações pendentes e recomposição. |
| Tecnologia e custódia | Rede/token/endereço incorretos, custódia indisponível, execução revertida ou reorg. | Identidade de ativo, autorizações, prevenção de duplicidade, monitoramento da rede. |
| Compliance e operação | Dados inconsistentes de pagador ou beneficiário, instrução bloqueada, necessidade de revisão. | Identificação, controle de finalidade e regras aplicáveis, tratamento de exceções e registros auditáveis. |

Do ponto de vista de automação, é particularmente importante separar a aceitação de uma cotação, o recebimento de BRL, a aquisição do token, a confirmação on-chain, a venda/resgate e a liquidação final do pagamento em USD. Um timeout em uma chamada não prova que a etapa falhou; repetir uma transferência ou payout sem verificar o estado poderá duplicá-lo.

Um possível modelo de dados associa um identificador único de pagamento aos registros de cada perna, às quantidades efetivamente transferidas, às referências de preço e aos eventos de confirmação. O sistema precisa reconciliar cada ativo em cada ambiente e distinguir obrigações do cliente de saldos próprios, conforme a estrutura. Os controles de autorização, monitoramento e tratamento de falhas são tão importantes quanto a fórmula de preço; integrações automatizadas não eliminam responsabilidade sobre etapas financeiras.

As exigências legais, cambiais, tributárias e de prevenção a ilícitos dependem da atividade, do desenho contratual e das jurisdições. Usar um token em vez de uma transferência fiduciária intermediária não determina sozinho a natureza regulatória da operação, nem dispensa os controles aplicáveis. A aula é econômica e operacional, não um parecer sobre enquadramento de arranjos concretos.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Uma stablecoin equivale juridicamente a um dólar em conta bancária. | Referência de preço, direitos, contraparte e meio de liquidação são dimensões diferentes. |
| Se as reservas cobrem a emissão, todo resgate é instantâneo. | Cobertura a valor de mercado não garante caixa utilizável na janela. |
| Transferir tokens cria novas reservas no emissor. | A circulação secundária não implica emissão/resgate. |
| A paridade obriga toda exchange a negociar a 1,00. | Preço secundário é executável a bid/ask; arbitragem depende de custos, acesso e riscos. |
| Pagamento “em stablecoin” significa que o usuário final recebeu USD bancário. | O destino pode receber o token ou depender de conversão e de uma última etapa fiduciária. |
| Taxa de rede baixa garante pagamento barato. | Devem-se comparar todas as conversões, tarifas, slippage, capital e entrega líquida. |

## 9. Knowledge Check

```aqf-quiz
schema_version: '1.0'
id: lesson-knowledge-check
title: Teste sua compreensão
intro: Use os cenários e hipóteses da questão. USDx é fictício; não presuma cotação ou acesso real ao emissor.
questions:
- id: peg-vs-fx
  type: single-choice
  learning_objective: Separar valor-alvo do token e câmbio.
  prompt: USDx permanece negociado a 1 USD/USDx. A referência USD/BRL sobe de 5,00 para 5,50 BRL/USD. Sem outros
    custos, o que ocorre com a paridade em reais?
  options:
  - id: a
    label: USDx perde a paridade com USD.
  - id: b
    label: A referência passa de R$ 5,00 para R$ 5,50 por USDx, sem ocorrer depeg frente ao dólar.
  - id: c
    label: Permanece R$ 5,00 porque a stablecoin tem preço fixo.
  answer:
    correct_ids:
    - b
    explanation: 'Paridade é relativa ao ativo de referência: 1 USD/USDx × 5,50 BRL/USD = 5,50 BRL/USDx.'
  feedback:
    correct: 'Correto. Paridade é relativa ao ativo de referência: 1 USD/USDx × 5,50 BRL/USD = 5,50 BRL/USDx.'
    incorrect: Diferencie USD/USDx de BRL/USD.
- id: supply-ledger
  type: numeric
  learning_objective: Reconciliar emissão e resgate.
  prompt: Há 10 milhões de USDx em circulação. O emissor realiza mint de 2 milhões contra USD, e depois paga resgate
    e queima 1 milhão. Qual a oferta final, em milhões de USDx?
  answer:
    expected_value: 11
    unit: milhões USDx
    tolerance: 1.0e-06
    explanation: 10 + 2 − 1 = 11.
  feedback:
    correct: Correto. 10 + 2 − 1 = 11.
    incorrect: A emissão aumenta a oferta; somente o resgate efetivamente queimado a reduz.
- id: liquidity-window
  type: numeric
  learning_objective: Distinguir cobertura de liquidez.
  prompt: Emissor possui 12 milhões USDx, reservas de USD 12 milhões (caixa 3, títulos 9), mas consegue converter
    apenas USD 1 milhão de títulos em caixa durante a janela. Pedidos de resgate a par de 5 milhões USDx. Quantos
    milhões USDx ficam pendentes se paga o possível e queima só o pago?
  answer:
    expected_value: 1
    unit: milhões USDx
    tolerance: 1.0e-06
    explanation: Paga 3+1=4 milhões USD; 5−4=1 milhão USDx pendente embora haja cobertura integral.
  feedback:
    correct: Correto. Paga 3+1=4 milhões USD; 5−4=1 milhão USDx pendente embora haja cobertura integral.
    incorrect: Calcule caixa efetivamente mobilizável, não valor total de reserva.
- id: redeem-margin
  type: numeric
  learning_objective: Calcular margem condicionada da rota primária.
  prompt: Um participante com acesso ao resgate pode comprar 50.000 USDx ao ask 0,985 USD/USDx e resgatar a 0,997
    USD líquidos por USDx após custos. Supondo toda execução e pagamento certos, qual a margem em USD?
  answer:
    expected_value: 600
    unit: USD
    tolerance: 1.0e-06
    explanation: 50.000 × (0,997−0,985)=600.
  feedback:
    correct: Correto. 50.000 × (0,997−0,985)=600.
    incorrect: Use o ask pago pela compra e o valor líquido efetivamente recebido do resgate.
- id: primary-access
  type: single-choice
  learning_objective: Identificar condições para arbitragem.
  prompt: A margem teórica de compra e resgate é positiva, mas o observador não tem acesso ao emissor e não demonstrou
    uma rota alternativa. Qual conclusão é válida?
  options:
  - id: a
    label: A margem é receita certa para o observador.
  - id: b
    label: A exchange é obrigada a pagar 1 USD para manter a paridade.
  - id: c
    label: A margem condicional não prova arbitragem executável para o observador.
  answer:
    correct_ids:
    - c
    explanation: Acesso, quantidade, custos, prazos e riscos de liquidação condicionam a possibilidade de capturar
      o desvio.
  feedback:
    correct: Correto. Acesso, quantidade, custos, prazos e riscos de liquidação condicionam a possibilidade de capturar
      o desvio.
    incorrect: Um cálculo contrafactual não equivale a duas pernas executáveis.
- id: on-ramp-secondary
  type: single-choice
  learning_objective: Distinguir conversão de emissão.
  prompt: Um prestador vende USDx de seu inventário a um cliente que paga BRL. Nenhuma transação é realizada com
    o emissor. O que aconteceu?
  options:
  - id: a
    label: Conversão de fiat para token existente; não exige emissão nova.
  - id: b
    label: Mint de tokens e crescimento obrigatório das reservas do emissor.
  - id: c
    label: Resgate primário contra USD bancário.
  answer:
    correct_ids:
    - a
    explanation: On-ramp pode usar inventário ou aquisição de tokens já em circulação no mercado secundário.
  feedback:
    correct: Correto. On-ramp pode usar inventário ou aquisição de tokens já em circulação no mercado secundário.
    incorrect: Identifique quem vendeu os tokens e se houve alteração na oferta pelo emissor.
- id: payment-gross-up
  type: numeric
  learning_objective: Calcular custo de pagamento líquido.
  prompt: Destinatário deve receber USD 485 líquidos. Off-ramp cobra USD 5 deduzidos do bruto e compra USDx ao bid
    0,98 USD/USDx. Origem vende USDx ao ask 5,10 BRL/USDx, cobra R$ 10 e repassa R$ 10 de rede separadamente. Qual
    o total em BRL? Sem outros custos.
  answer:
    expected_value: 2570
    unit: BRL
    tolerance: 1.0e-06
    explanation: USD bruto=490; 490/0,98=500 USDx; 500×5,10+20=R$ 2.570.
  feedback:
    correct: Correto. USD bruto=490; 490/0,98=500 USDx; 500×5,10+20=R$ 2.570.
    incorrect: Primeiro recomponha a tarifa de saída e converta o USD bruto para tokens; só então calcule aquisição
      e tarifas BRL.
- id: payout-finality
  type: single-choice
  learning_objective: Distinguir estado on-chain e liquidação fiduciária final.
  prompt: O prestador de destino reconheceu a transferência de USDx, mas o contrato exige crédito em USD bancário
    para o fornecedor. Qual estado pode ser afirmado apenas com a confirmação da transferência na rede?
  options:
  - id: a
    label: Pagamento fiduciário final necessariamente concluído.
  - id: b
    label: A perna on-chain avançou; é preciso verificar separadamente conversão e crédito fiduciário.
  - id: c
    label: O cliente necessariamente recebeu USD em sua conta.
  answer:
    correct_ids:
    - b
    explanation: A transferência on-chain e a entrega bancária pertencem a ledgers e processos distintos.
  feedback:
    correct: Correto. A transferência on-chain e a entrega bancária pertencem a ledgers e processos distintos.
    incorrect: Qual obrigação o beneficiário realmente contratou e qual registro foi atualizado?
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
- Gabarito b, 11, 1, 600, c, a, 2570, b. Respostas numéricas usam tolerância absoluta indicada.
- Aceitar vírgula ou ponto decimal inequívoco; não tratar campo vazio como zero.
- Exibir explicação e gabarito somente após tentativa explícita, permitir nova tentativa; fallback e impressão com
  respostas separadas.
```

## 10. Key Takeaways

- Stablecoin é um ativo com valor-alvo; referência monetária não é garantia de estabilidade ou equivalência jurídica com depósitos.
- Em modelos com reservas, emissão e resgate alteram oferta e reservas; transferências secundárias não as alteram diretamente.
- Cobertura, liquidez de resgate e preço de mercado são relacionados, mas não idênticos.
- On-ramp e off-ramp conectam ledgers fiduciários e de ativos digitais; podem operar sem emissão ou resgate direto.
- Pagamentos podem utilizar stablecoins apenas como trilho intermediário, sem que pagador ou beneficiário mantenham os tokens.
- O preço de uma jornada depende de FX, peg, cotações executáveis, custos e disponibilidade; a operação termina quando as obrigações pactuadas foram cumpridas e reconciliadas.

**Próxima aula — Contratos perpétuos e funding rate:** aprofundaremos derivativos de cripto, o mecanismo de funding e a relação entre mercado spot e perpétuos.

## 11. Referências

- Financial Stability Board (2023). [High-level Recommendations for the Regulation, Supervision and Oversight of Global Stablecoin Arrangements](https://www.fsb.org/2023/07/high-level-recommendations-for-the-regulation-supervision-and-oversight-of-global-stablecoin-arrangements-final-report/), especialmente recomendações 8 e 9 sobre transparência, mecanismos de estabilidade, reservas e resgate. Recomendações internacionais, não regras locais de aplicação automática.
- Circle. [Tokenizing and redeeming USDC](https://help.circle.com/support/en/tokenizing-and-redeeming-usdc?id=kb_article_view&sysparm_article=KB0010781), [Circle Mint](https://www.circle.com/circle-mint), [USDC Terms](https://www.circle.com/legal/usdc-terms). Exemplos documentais de emissão/resgate, acesso ao mercado primário e condições de conversão de um produto real. USDx e seus números não representam USDC.
- Garratt, R.; Shin, H. S. (2023). BIS Bulletin 73, [Stablecoins versus tokenised deposits: implications for the singleness of money](https://www.bis.org/publications/bulletin-73-stablecoins-versus-tokenised-deposits-implications-singleness-money). Distinção entre formas de dinheiro tokenizado.
- BIS (2023). [Will the real stablecoin please stand up?](https://www.bis.org/publications/paper-141-will-real-stablecoin-please-stand-up). Evidência histórica de desvios do peg e riscos de resgate de stablecoins.
- CPMI (2023). [Considerations for the use of stablecoin arrangements in cross-border payments](https://www.bis.org/publications/considerations-use-stablecoin-arrangements-cross-border-payments). Potenciais benefícios, limites e riscos de arranjos de pagamentos transfronteiriços.
- BIS (2022). [The future monetary system](https://www.bis.org/publications/aer-2022/future-monetary-system), Box A. Estudo histórico sobre fragilidades de mecanismos de estabilidade principalmente algorítmicos.

<!-- AUTHOR: Aula 17 v0.1.0. Design System v1.1.0, Lesson Specification e Lesson Template v2.0.0, schema técnico 1.0. Referências verificadas em 28/12/2026. USDx é token fictício; exemplos não representam estruturas, negócios, políticas, taxas ou instituições específicas. Sem recomendações financeiras, enquadramento regulatório concreto ou operações reais. Modelos simplificados para ensino de cobertura de reservas, liquidez, paridade e custo de pagamento. Markdown canônico para revisão e posterior geração e QA visual pelo agente implementador. -->
