---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 4
week_title: "Digital Assets & Electronic Trading"
lesson_number: 18
lesson_id: "aqf-w04-l18"
title: "Contratos perpétuos e funding rate"
version: "0.1.0"
status: "draft"
guiding_question: "Por que um contrato que nunca vence consegue acompanhar o preço à vista e por que seu funding pode se tornar uma fonte de custo ou receita?"
prerequisites: ["aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l06", "aqf-w02-l07", "aqf-w02-l08", "aqf-w02-l09", "aqf-w02-l10", "aqf-w03-l13", "aqf-w03-l15", "aqf-w04-l16", "aqf-w04-l17"]
learning_objectives:
  - "Explicar a estrutura de um contrato perpétuo e suas diferenças em relação ao spot e ao futuro com vencimento."
  - "Distinguir preço negociado, index price e mark price; calcular P&L, notional, margem e efeito financeiro de um evento de funding em contrato linear."
  - "Interpretar a formação e o sinal do funding rate, sua periodicidade e o incentivo econômico à aproximação entre perpétuo e spot."
  - "Decompor o resultado de uma posição spot contra perpétuo em variação de basis, funding, custos de execução e financiamento, reconhecendo riscos residuais."
  - "Identificar dados e convenções necessários para estudar funding de forma quantitativa, sem confundir estimativas de mercado com fluxos realizados."
estimated_minutes:
  guided_study: 55
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 20
next_lesson_id: "aqf-w04-l19"
tags: ["perpetuals", "funding-rate", "basis", "mark-price", "index-price", "margin", "cash-and-carry", "crypto"]
---

# Contratos perpétuos e funding rate

## 1. Motivação — Como um futuro que nunca vence acompanha o preço à vista?

Imagine dois mercados de Bitcoin. No primeiro, BTC é negociado à vista a US$ 50.000. No segundo, um derivativo que promete exposição à variação do Bitcoin é negociado a US$ 50.100.

Num futuro tradicional, o vencimento cria um momento no qual o contrato converge para o preço de liquidação definido pelas regras do produto. Mas e se o derivativo **não tiver vencimento**? Por que seu preço não poderia se afastar indefinidamente do preço à vista?

O contrato perpétuo resolve esse problema de outra forma: estabelece transferências periódicas de valor entre as posições compradas e vendidas. Esse mecanismo é o **funding**. Ele ajuda a criar incentivos para que o perpétuo acompanhe o mercado de referência, sem impor igualdade de preços a cada instante.

É um excelente exemplo da integração entre derivativos, precificação, tesouraria, microestrutura e dados. Todos os números desta aula são hipotéticos, não representam cotações, taxas ou condições de uma plataforma real. Usaremos USD em contratos lineares hipotéticos; produtos reais podem usar stablecoins, outras moedas e diferentes regras de liquidação.

## 2. Objetivos de aprendizagem

- Explicar a estrutura de um contrato perpétuo e suas diferenças em relação ao spot e ao futuro com vencimento.
- Distinguir preço negociado, index price e mark price; calcular P&L, notional, margem e efeito financeiro de um evento de funding em contrato linear.
- Interpretar a formação e o sinal do funding rate, sua periodicidade e o incentivo econômico à aproximação entre perpétuo e spot.
- Decompor o resultado de uma posição spot contra perpétuo em variação de basis, funding, custos de execução e financiamento, reconhecendo riscos residuais.
- Identificar dados e convenções necessários para estudar funding de forma quantitativa, sem confundir estimativas de mercado com fluxos realizados.

**Pré-requisitos:** mercado à vista, derivativos, posições e P&L, futuros, carrego, margem, market making, liquidação e ativos digitais.

## 3. O que estamos negociando?

Um **contrato perpétuo** (*perpetual futures*, *perpetual swap* ou simplesmente *perp*) é um derivativo que dá exposição à variação de um ativo subjacente, normalmente sem uma data de vencimento predefinida. A posição pode permanecer aberta enquanto o contrato existir e seus requisitos forem atendidos.

| Característica | Spot | Futuro com vencimento | Perpétuo |
|---|---|---|---|
| O que se negocia | O próprio ativo | Contrato sobre o ativo | Contrato sobre o ativo |
| Vencimento | Não há vencimento do ativo comprado | Data definida | Normalmente sem vencimento |
| Exposição | Aquisição ou venda do ativo | Long ou short no contrato | Long ou short no contrato |
| Capital | Compra integral sem empréstimo | Margem, conforme produto | Margem, conforme produto |
| Relação com spot | É o mercado à vista | Carrego e convergência no vencimento | Preço de referência e funding periódico |

Comprar um perpétuo de BTC não é o mesmo que comprar BTC. Uma posição linear de +0,2 BTC de exposição pode reagir de maneira semelhante à de 0,2 BTC à vista, mas não entrega Bitcoin ao comprador. O que existe é um contrato e o correspondente saldo de margem. Pode-se demandar venda do contrato para encerrar a exposição, sem movimentar BTC em uma blockchain.

### Contratos lineares e inversos

A quantidade negociada pode ser expressa em contratos, e cada contrato ter um multiplicador. Antes de calcular posição, é necessário ler a especificação.

Em um **perpétuo linear**, consideremos quantidade assinada $q$ em BTC equivalentes, preço em USD/BTC e liquidação em USD. Para uma posição aberta em $P_0$ e encerrada em $P_1$, ignorando taxas e funding, o resultado é:

$$\text{P\&L}_{\text{preço}}=q(P_1-P_0).$$

A convenção é $q>0$ para long e $q<0$ para short. Um long de 0,2 BTC a US$ 50.000 possui notional inicial de US$ 10.000. Se fecha a US$ 51.000, ganha US$ 200. O short de mesma quantidade perde US$ 200. Não se multiplica novamente pela alavancagem: ela afeta o capital requerido para carregar a exposição, não o P&L de uma quantidade já definida.

Um **contrato inverso**, por sua vez, pode ter valor fixo em USD por contrato e liquidação em BTC. Por exemplo, uma posição long de US$ 10.000 de valor de face em um contrato inverso, com entrada 50.000 e saída 51.000 USD/BTC, teria resultado em BTC de $10.000(1/50.000-1/51.000)\approx0,00392157$ BTC, antes de custos. O valor em USD desse resultado depende também do preço de conversão. O colateral em BTC ainda traz sua própria exposição ao preço.

Não basta ler o ticker para saber qual fórmula utilizar: moeda de cotação, valor de face, multiplicador, colateral elegível e moeda de liquidação são dimensões distintas. Alguns produtos também usam stablecoins como moeda de margem e liquidação; o risco dessa moeda não desaparece por estar associada ao dólar.

## 4. Três preços, três funções

Em uma plataforma de perpétuos, três preços podem coexistir:

| Preço | O que representa | Para que serve |
|---|---|---|
| **Last traded price** | Preço do último negócio do contrato naquela venue | Informação de negociação; não garante o preço de uma nova execução |
| **Index price** | Referência do subjacente, usualmente construída a partir de mercados spot selecionados | Âncora de valor entre mercados |
| **Mark price** | Preço de marcação do contrato, calculado segundo as regras da venue | Frequentemente P&L não realizado, métricas de risco e gatilho de liquidação |

O preço executável de uma ordem é determinado pelos bids e asks disponíveis e pela quantidade; last, index e mark não são substitutos para um book. Um negócio isolado pode ocorrer a US$ 50.300 enquanto o índice está em US$ 50.000 e a marca do perpétuo em US$ 50.050. São informações diferentes e não necessariamente inconsistentes.

<!-- AUTHOR: Renderizar um único diagrama conceitual com exemplo hipotético. À esquerda, mercados spot A e B alimentam index price (50.000 USD/BTC, referência ilustrativa, sem inventar fórmula de pesos). À direita, book do perpétuo alimenta preços executáveis e last 50.300. Uma caixa mark price 50.050 recebe setas do índice e de informações do perpétuo conforme metodologia genérica; seta mark → P&L não realizado/risco; seta book → execução/resultado realizado. Funding depende da metodologia do contrato, potencialmente dados de índice e do derivativo, sem impor identidade com mark. Explicar que last, index e mark podem divergir; tabela acima é alternativa acessível. Empilhar no mobile. -->

### Margem, resultado e liquidação

Com o mesmo long de 0,2 BTC a US$ 50.000, o depósito hipotético de US$ 2.000 de margem inicial corresponde a uma exposição inicial de cinco vezes esse capital (5x). Uma marca de US$ 51.000 gera P&L de preço não realizado de US$ 200, elevando o patrimônio da posição para US$ 2.200 antes de outros fluxos.

Se a plataforma exige margem de manutenção de 0,5% do notional corrente, a exigência nesse instante seria US$ 51 (0,005 × 0,2 × 51.000). O limite de manutenção não é o mesmo que o valor aportado originalmente. Em um modelo isolado, a posição entra em situação de liquidação quando o patrimônio elegível já não supera o mínimo de manutenção. Na prática há tabelas de risco, taxas, outras posições, regras de colateral e mecanismos específicos de liquidação.

O funding também muda o patrimônio. Se o long está aberto no instante de um evento de funding de +0,10% e o notional usado na cobrança é US$ 10.200, o long paga US$ 10,20. Seu patrimônio passa de US$ 2.200 a US$ 2.189,80, embora o preço não tenha mudado naquele evento.

```aqf-widget
schema_version: '1.0'
id: perp-position-funding-margin
type: financial-simulator
title: Preço, margem e funding de uma posição
learning_objective: Calcular separadamente P&L linear, valor da exposição, transferência de funding e patrimônio
  frente ao requisito de manutenção.
instruction: Altere o lado, mark price, alavancagem inicial e funding por evento; compare a situação antes e depois
  do fluxo.
data:
  kind: hypothetical
  quantity_BTC: 0.2
  entry_USD_per_BTC: 50000
  maintenance_rate_pct: 0.5
  event_hours: 8
assumptions:
- Contrato linear fictício em USD com exposição absoluta de 0,2 BTC e entrada 50.000 USD/BTC. Lado long/short determina
  sinal; alavancagem inicial altera somente margem aportada, não quantidade. Colateral em USD, isolado e sem haircut,
  sem outras posições, taxas de execução, P&L realizado anterior ou aportes.
- 'Fotografia hipotética de um único evento de 8 horas: mark é simultaneamente preço de marcação e base estipulada
  de notional do funding. A taxa em bps é por evento; toda posição permanece elegível se não violou a manutenção
  antes (não se modela trajetória). P&L de preço não realizado, funding creditado/debitado no patrimônio.'
- Manutenção simplificada 0,5% do notional corrente. Patrimônio <= manutenção sinaliza limiar atingido; se violado
  antes, os resultados pós-funding são explicitamente contrafactuais, não fluxo efetivo. Se antes suficiente e depois
  insuficiente, o fluxo aciona limiar no modelo. Nenhum mecanismo real de liquidação, taxa, execução de fechamento,
  déficit/seguro, caminho de preço ou recomendação de alavancagem é modelado.
inputs:
- id: side
  label: Lado da posição
  type: select
  unit: lado
  options:
  - id: long
    label: Long (comprado)
  - id: short
    label: Short (vendido)
  default: long
- id: mark
  label: Mark price no evento
  type: slider
  unit: USD/BTC
  min: 40000
  max: 60000
  step: 1000
  default: 51000
- id: leverage
  label: Alavancagem inicial
  type: slider
  unit: x
  min: 1
  max: 10
  step: 1
  default: 5
- id: funding_bps
  label: Funding do evento de 8h
  type: slider
  unit: bps/8h
  min: -20
  max: 20
  step: 10
  default: 10
model:
  definitions:
  - symbol: side
    unit: lado
    meaning: Lado escolhido
  - symbol: mark
    unit: USD/BTC
    meaning: Preço de marcação e referência do evento
  - symbol: leverage
    unit: x
    meaning: Notional de entrada dividido por margem aportada
  - symbol: funding_bps
    unit: bps/8h
    meaning: Taxa do evento
  - symbol: qty
    unit: BTC
    meaning: Quantidade absoluta equivalente
  - symbol: q_signed
    unit: BTC
    meaning: Quantidade assinada
  - symbol: entry
    unit: USD/BTC
    meaning: Preço de entrada
  - symbol: mm_rate
    unit: decimal
    meaning: Manutenção simplificada sobre notional corrente
  - symbol: f
    unit: decimal/8h
    meaning: Funding decimal por evento
  - symbol: initial_notional
    unit: USD
    meaning: Valor absoluto da exposição na entrada
  - symbol: margin_initial
    unit: USD
    meaning: Capital inicialmente aportado
  - symbol: current_notional
    unit: USD
    meaning: Valor absoluto da exposição na marca
  - symbol: price_pnl
    unit: USD
    meaning: P&L não realizado de preço
  - symbol: funding_flow
    unit: USD
    meaning: 'Fluxo condicional de funding: positivo recebe, negativo paga'
  - symbol: equity_before
    unit: USD
    meaning: Patrimônio imediatamente antes do evento
  - symbol: equity_after
    unit: USD
    meaning: Patrimônio após fluxo condicionado à permanência da posição
  - symbol: maintenance
    unit: USD
    meaning: Requisito de manutenção
  - symbol: buffer_before
    unit: USD
    meaning: Excedente ou insuficiência antes do funding
  - symbol: buffer_after
    unit: USD
    meaning: Excedente ou insuficiência depois do funding (condicional)
  - symbol: status
    unit: texto
    meaning: Diagnóstico do limiar antes/depois
  expressions:
  - target: qty
    formula: '0.2'
  - target: q_signed
    formula: qty if side == 'long' else -qty
  - target: entry
    formula: '50000'
  - target: mm_rate
    formula: '0.005'
  - target: f
    formula: funding_bps/10000
  - target: initial_notional
    formula: qty*entry
  - target: margin_initial
    formula: initial_notional/leverage
  - target: current_notional
    formula: qty*mark
  - target: price_pnl
    formula: q_signed*(mark-entry)
  - target: funding_flow
    formula: -q_signed*mark*f
  - target: equity_before
    formula: margin_initial+price_pnl
  - target: equity_after
    formula: equity_before+funding_flow
  - target: maintenance
    formula: current_notional*mm_rate
  - target: buffer_before
    formula: equity_before-maintenance
  - target: buffer_after
    formula: equity_after-maintenance
  - target: status
    formula: '''before'' if buffer_before <= 0 else (''after'' if buffer_after <= 0 else ''above'')'
visualization:
  kind: perp-position-equity-and-funding
  layout: 'Desktop: controles lado a lado com painel. Dois grupos legíveis: (1) exposição inicial, exposição corrente
    e margem aportada; valores e unidades explícitos, sem tratar capital como exposição. (2) waterfall em USD: margem
    inicial, P&L não realizado, subtotal patrimônio antes, funding (seta/valor assinado), subtotal patrimônio depois.
    Eixo linear fixo −1500..12500 USD, zero e manutenção marcada com linha rotulada. Gráfico complementar de buffer
    antes/depois como barras horizontais com zero e escala −1500..12500 USD; ou tabela destacada caso escala torne
    diferenças pequenas. Funding deve ter valor numérico visível mesmo quando tamanho gráfico pequeno. Estados com
    texto: above = acima do mínimo nesta fotografia; before = limiar já atingido antes, funding e pós-evento contrafactuais
    (não efetivos); after = acima antes, no/abaixo depois. Se before, tracejar perna de funding e subtotal final,
    rotular "hipotético se posição permanecesse aberta" nos valores, deixar diagnóstico primário em destaque. Não
    fingir que déficit é valor de perda após liquidação. Mobile empilhar. Nunca depender só da cor.'
outputs:
- id: initial-notional
  variable: initial_notional
  label: Exposição inicial
  unit: USD
  decimals: 2
- id: current-notional
  variable: current_notional
  label: Exposição no evento
  unit: USD
  decimals: 2
- id: margin-initial
  variable: margin_initial
  label: Margem aportada
  unit: USD
  decimals: 2
- id: price-pnl
  variable: price_pnl
  label: P&L de preço não realizado
  unit: USD
  decimals: 2
- id: funding-flow
  variable: funding_flow
  label: Funding condicional (+ recebe)
  unit: USD
  decimals: 2
- id: equity-before
  variable: equity_before
  label: Patrimônio antes
  unit: USD
  decimals: 2
- id: equity-after
  variable: equity_after
  label: Patrimônio depois (condicional)
  unit: USD
  decimals: 2
- id: maintenance
  variable: maintenance
  label: Manutenção requerida
  unit: USD
  decimals: 2
- id: buffer-before
  variable: buffer_before
  label: Excedente antes
  unit: USD
  decimals: 2
- id: buffer-after
  variable: buffer_after
  label: Excedente depois (condicional)
  unit: USD
  decimals: 2
behavior:
  update: Recalcular fotografia desde abertura a cada alteração, sem eventos cumulativos. Alterar alavancagem afeta
    margem e buffers, nunca P&L de preço, notional ou fluxo de funding dado o mesmo mark e lado. Funding zero transfere
    zero. Antes insuficiente tem precedência; não exibir como fluxo realizado. Depois insuficiente só se antes suficiente.
    Usar precisão integral; comparação <= 0 sem arredondar. Restaurar long/51000/5/10.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão long, mark 51.000, 5x e +10 bps.
  question: O funding incide sobre US$ 2.000 ou US$ 10.200?
  expected_insight: Sobre o notional corrente US$ 10.200; paga 10,20. P&L de preço +200, patrimônio final 2.189,80.
- action: Mude alavancagem para 10x, sem alterar as demais entradas.
  question: Por que funding e P&L não dobram?
  expected_insight: A quantidade é fixa; margem inicial cai a US$ 1.000. Exposição e fluxo permanecem, colchão de
    risco cai.
- action: Selecione short com mark 51.000 mantendo +10 bps.
  question: Qual o efeito no fluxo e no resultado de preço?
  expected_insight: Short perde US$ 200 pelo preço e recebe US$ 10,20 de funding.
- action: Long, mark 44.000, 8x, funding +20 bps. Depois altere para −20 bps.
  question: Um funding pode mudar o diagnóstico sem mudança de preço?
  expected_insight: 'Patrimônio antes 50 e manutenção 44. Paga 17,60 no primeiro caso: patrimônio 32,40, limiar
    atingido depois. Recebe 17,60 no segundo: patrimônio 67,60, permanece acima na fotografia.'
fallback:
  description: Padrão long de 0,2 BTC, 50.000 na entrada, 51.000 mark, 5x, +10 bps. Valor inicial 10.000, margem
    inicial 2.000, exposição corrente 10.200, P&L não realizado +200, funding −10,20, patrimônio pré 2.200 e pós
    2.189,80, manutenção 51, buffer final 2.138,80. Valores em USD.
  default_inputs:
    side: long
    mark: 51000
    leverage: 5
    funding_bps: 10
  default_outputs:
    q_signed: 0.2
    initial_notional: 10000
    margin_initial: 2000
    current_notional: 10200
    price_pnl: 200
    funding_flow: -10.2
    equity_before: 2200
    equity_after: 2189.8
    maintenance: 51
    buffer_before: 2149
    buffer_after: 2138.8
    status: above
  alternative_text: A exposição de US$ 10.200 determina o funding de US$ 10,20 pago, e a margem de US$ 2.000 não
    é a base da cobrança. Após P&L e funding, patrimônio supera manutenção nesta fotografia.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      side: long
      mark: 51000
      leverage: 5
      funding_bps: 10
    expected:
      price_pnl: 200
      funding_flow: -10.2
      equity_after: 2189.8
      buffer_after: 2138.8
      status: above
    tolerance: 1.0e-06
  - name: same_exposure_more_leverage
    inputs:
      side: long
      mark: 51000
      leverage: 10
      funding_bps: 10
    expected:
      margin_initial: 1000
      price_pnl: 200
      funding_flow: -10.2
      equity_after: 1189.8
      status: above
    tolerance: 1.0e-06
  - name: short_at_same_mark
    inputs:
      side: short
      mark: 51000
      leverage: 5
      funding_bps: 10
    expected:
      price_pnl: -200
      funding_flow: 10.2
      equity_after: 1810.2
      buffer_after: 1759.2
      status: above
    tolerance: 1.0e-06
  - name: funding_reaches_threshold
    inputs:
      side: long
      mark: 44000
      leverage: 8
      funding_bps: 20
    expected:
      equity_before: 50
      maintenance: 44
      funding_flow: -17.6
      equity_after: 32.4
      buffer_after: -11.6
      status: after
    tolerance: 1.0e-06
  - name: funding_credit
    inputs:
      side: long
      mark: 44000
      leverage: 8
      funding_bps: -20
    expected:
      equity_before: 50
      funding_flow: 17.6
      equity_after: 67.6
      buffer_after: 23.6
      status: above
    tolerance: 1.0e-06
  - name: prior_threshold
    inputs:
      side: long
      mark: 45000
      leverage: 10
      funding_bps: -20
    expected:
      equity_before: 0
      maintenance: 45
      funding_flow: 18
      equity_after: 18
      buffer_after: -27
      status: before
    tolerance: 1.0e-06
  - name: zero_funding
    inputs:
      side: short
      mark: 60000
      leverage: 1
      funding_bps: 0
    expected:
      price_pnl: -2000
      current_notional: 12000
      funding_flow: 0
      equity_after: 8000
      maintenance: 60
      status: above
    tolerance: 1.0e-06
  invariants:
  - notional e margem são positivos; P&L e funding não dependem de leverage com demais entradas fixas. Para mesma
    marca/taxa, trocar lado inverte sinal de P&L e funding.
  - equity_before=margin_initial+price_pnl; equity_after=equity_before+funding_flow; buffers = equity−maintenance.
    Status before tem precedência, after só se buffer_before>0 e buffer_after<=0.
  - Todos os saldos e buffers cabem nos eixos definidos. Não tratar valores contrafactuais como fluxos de posição
    liquidada.
  interactions:
  - Testar ambos lados, mark igual à entrada e extremos, funding zero/positivo/negativo, limiar antes e depois.
  - Rótulo contrafactual aparece para before e não desaparece mesmo que o funding hipotético fosse suficiente para
    elevar patrimônio.
  - Reset restaura estado; controles operáveis por teclado e tabela sem hover.
```

O simulador é uma fotografia de um evento, não uma simulação de trajetória de liquidação. Se a posição já estiver abaixo do limite antes do pagamento, os números posteriores são contrafactuais; uma posição real poderia ter sido liquidada antes e, portanto, não estar elegível para aquele funding.

## 5. Funding: como funciona e por que existe?

### De quem para quem?

Imagine um mercado no qual há muita demanda agressiva por exposição comprada ao BTC via derivativos. Para que essa demanda execute, alguém precisa estar do outro lado. O preço do perpétuo pode subir acima do spot. O excesso de demanda não significa que existam mais contratos long que short: todo contrato em aberto possui uma contraparte em cada lado. O que muda é o preço que compradores e vendedores aceitam e as condições de carregar a posição.

O funding é uma taxa contratual aplicada à exposição, usualmente transferida entre participantes em posições opostas. Adotaremos a convenção comum em que:

- Funding rate positivo: **long paga short**.
- Funding rate negativo: **short paga long**.
- Funding rate zero: nenhuma transferência de funding naquele evento.

A taxa é do contrato e do período de cálculo, não depende de o participante ter escolhido alavancagem 2x ou 10x. Em contratos lineares, supondo que a venue utilize o preço de marcação $M_t$ como base no evento $t$, o fluxo assinado para a posição é:

$$C_t=-q_t M_t f_t,$$

onde $q_t$ é a quantidade assinada em BTC com exposição elegível naquele evento, $M_t$ é o preço em USD/BTC e $f_t$ é a taxa decimal **por evento**. O resultado é USD: positivo se recebe, negativo se paga.

| Posição | Notional no evento | Funding do período | Fluxo |
|---|---:|---:|---:|
| Long 0,2 BTC | US$ 10.000 | +0,01% (1 bp) | −US$ 1 |
| Short 0,2 BTC | US$ 10.000 | +0,01% (1 bp) | +US$ 1 |
| Long 0,2 BTC | US$ 10.000 | −0,03% (−3 bps) | +US$ 3 |
| Short 0,2 BTC | US$ 10.000 | −0,03% (−3 bps) | −US$ 3 |

O conceito de **funding rate do perpétuo** é diferente do custo de captar dinheiro para financiar uma compra à vista (Aula 09). O primeiro é uma transferência prevista no contrato; o segundo é custo de financiamento de carteira ou de oportunidade. Uma mesa pode ter os dois simultaneamente.

### Incentivo, não garantia

Se o perpétuo negocia com prêmio e o funding fica positivo, manter um long no contrato custa mais. Uma mesa que já tem BTC à vista pode vender o perpétuo para neutralizar parte da sua exposição e receber funding, desde que as condições persistam. Sob outras condições, alguém pode adquirir BTC spot e vender o perpétuo. Essas ações adicionam oferta de perpétuo e demanda de spot e podem reduzir a diferença entre os mercados.

Quando o perpétuo negocia com desconto persistente, funding negativo pode estimular o movimento contrário: comprar perpétuo e, quando viável, vender BTC spot já detido ou tomar o ativo emprestado para vendê-lo. Restrições a empréstimos e custódia, custos, liquidez e risco de continuidade do funding afetam essa dinâmica.

Nenhuma dessas forças cria um vencimento futuro obrigatório. O incentivo econômico aproxima preços, mas não fixa a data em que o basis irá convergir nem garante ganho ao participante.

### Como se forma o funding rate?

Não há fórmula universal. Em diferentes venues, o cálculo pode incorporar um prêmio do perpétuo frente ao índice, informações do book (e não apenas o último negócio), uma média ponderada no tempo, um componente de juros, ajustes de suavização e limites.

Uma implementação real documentada pela Bybit, por exemplo, usa preços de impacto no book do perpétuo para construir um índice de prêmio e combina uma agregação desse prêmio com juros e mecanismos de limitação. A documentação da Coinbase Global Exchange apresenta outra construção, baseada na diferença entre mark e index, agregada e suavizada. Essas são famílias de mecanismos, não parâmetros universais.

Para entender a intuição, usaremos um modelo didático de intervalo fixo de 8 horas. Definimos um prêmio médio equivalente $p$ em bps, um componente de juros $i$ também em bps, um limite de ajuste $a=5$ bps e um cap simétrico $c$ em bps:

$$f_{\text{bruto}}=p+\min(a,\max(-a,i-p)),\qquad f_{\text{bps}}=\min(c,\max(-c,f_{\text{bruto}})).$$

O primeiro limite cria uma região na qual a taxa permanece próxima ao componente de juros; fora dela, o prêmio passa a pesar mais. O segundo impõe um intervalo final. Por exemplo, se $p=20$, $i=1$ e $c=20$, o ajuste é −5 bps e o funding final é +15 bps por 8 horas. Se $p=-20$, o ajuste é +5 e o funding é −15 bps. Se $p=3$, o ajuste é −2 e o funding final é +1 bp.

```aqf-widget
schema_version: '1.0'
id: perp-funding-rate-mechanism
type: financial-simulator
title: Do prêmio ao funding rate
learning_objective: Entender a região de ajuste de juros, a influência do prêmio agregado e o efeito dos limites
  de taxa.
instruction: Mude o prêmio médio de uma janela de 8 horas, juros e cap. Observe o funding resultante e os fluxos
  para long e short no evento.
data:
  kind: hypothetical
  interval_hours: 8
  adjustment_limit_bps: 5
  reference_notional_USD: 10000
assumptions:
- Modelo didático de uma família de fórmulas com limites, não reproduz metodologia de venue real. Premium médio
  p informado diretamente em bps; não inferir p de last ou basis instantâneo. Componente i em bps/8h, ajuste limitado
  a ±5 bps e cap final simétrico ±c bps. Não existe escala de frequência dinâmica neste modelo.
- Notional igual a USD 10.000 de cada lado, elegíveis ao evento, taxa aplicada em base decimal por 8h; sem taxas
  de execução, outros fluxos, alteração de mark ou margem. Soma dos fluxos zero. Anualização simples apenas para
  comparar unidades, 3 eventos/dia × 365 se constantes, não retorno nem previsão.
inputs:
- id: premium_bps
  label: Prêmio médio equivalente da janela
  type: slider
  unit: bps
  min: -50
  max: 50
  step: 5
  default: 20
- id: interest_bps
  label: Componente de juros
  type: slider
  unit: bps/8h
  min: 0
  max: 5
  step: 1
  default: 1
- id: cap_bps
  label: Limite absoluto do funding
  type: slider
  unit: bps/8h
  min: 10
  max: 30
  step: 10
  default: 20
model:
  definitions:
  - symbol: premium_bps
    unit: bps
    meaning: Prêmio agregado hipotético
  - symbol: interest_bps
    unit: bps/8h
    meaning: Componente fixo de juros da regra
  - symbol: cap_bps
    unit: bps/8h
    meaning: Limite simétrico final
  - symbol: adjustment_limit
    unit: bps
    meaning: Máximo módulo do ajuste de juros
  - symbol: notional
    unit: USD
    meaning: Notional de cada posição
  - symbol: raw_gap
    unit: bps
    meaning: Juros menos prêmio
  - symbol: adjustment
    unit: bps
    meaning: Ajuste limitado
  - symbol: raw_rate
    unit: bps/8h
    meaning: Taxa antes do cap final
  - symbol: funding_rate
    unit: bps/8h
    meaning: Taxa final por evento
  - symbol: rate_decimal
    unit: decimal/8h
    meaning: Taxa final decimal
  - symbol: rate_pct
    unit: '%/8h'
    meaning: Taxa final em percentual
  - symbol: long_flow
    unit: USD
    meaning: Fluxo de funding do long
  - symbol: short_flow
    unit: USD
    meaning: Fluxo de funding do short
  - symbol: annual_simple
    unit: '% a.a.'
    meaning: Extrapolação simples de mesma taxa e periodicidade
  - symbol: flat_low
    unit: bps
    meaning: Limite inferior da região plana antes do cap
  - symbol: flat_high
    unit: bps
    meaning: Limite superior da região plana antes do cap
  expressions:
  - target: adjustment_limit
    formula: '5'
  - target: notional
    formula: '10000'
  - target: raw_gap
    formula: interest_bps-premium_bps
  - target: adjustment
    formula: min(adjustment_limit,max(-adjustment_limit,raw_gap))
  - target: raw_rate
    formula: premium_bps+adjustment
  - target: funding_rate
    formula: min(cap_bps,max(-cap_bps,raw_rate))
  - target: rate_decimal
    formula: funding_rate/10000
  - target: rate_pct
    formula: 100*rate_decimal
  - target: long_flow
    formula: -notional*rate_decimal
  - target: short_flow
    formula: notional*rate_decimal
  - target: annual_simple
    formula: rate_pct*3*365
  - target: flat_low
    formula: interest_bps-adjustment_limit
  - target: flat_high
    formula: interest_bps+adjustment_limit
visualization:
  kind: funding-rate-response
  layout: 'Gráfico cartesiano principal: x = prêmio médio hipotético p, domínio fixo [−50,50] bps, y = funding por
    8h, domínio [−50,50] bps. Para cada x inteiro de −50 a +50 calcular raw(x)=x+min(5,max(−5,i−x)), final(x)=min(c,max(−c,raw(x)));
    desenhar bruto tracejado e final sólido, linha y=0, linhas y=±c e região vertical [i−5,i+5] sombreada sutil
    com texto "região de juros". Marcar ponto selecionado (premium_bps,funding_rate) e, se bruto diferente, ponto
    bruto, ambos rotulados sem depender de hover; incluir tabela. Não usar integral ou série temporal: é curva de
    resposta estática. À direita ou abaixo, pequena decomposição prêmio → ajuste → bruto → cap → final, valores
    em bps/8h; fluxo long/short em USD com duas barras divergentes, zero, eixo fixo −30..30 e sinais. Mostrar extrapolação
    anual simples em cartão secundário com alerta de hipótese. Indicar cap atuante se raw_rate diferente de funding_rate;
    se coincidem não dizer que cap alterou. Mobile empilhar.'
outputs:
- id: adjustment
  variable: adjustment
  label: Ajuste de juros limitado
  unit: bps
  decimals: 2
- id: raw-rate
  variable: raw_rate
  label: Taxa antes do cap
  unit: bps/8h
  decimals: 2
- id: funding-rate
  variable: funding_rate
  label: Funding final
  unit: bps/8h
  decimals: 2
- id: rate-pct
  variable: rate_pct
  label: Taxa percentual por evento
  unit: '%/8h'
  decimals: 4
- id: long-flow
  variable: long_flow
  label: 'Long: fluxo (+ recebe)'
  unit: USD
  decimals: 2
- id: short-flow
  variable: short_flow
  label: 'Short: fluxo (+ recebe)'
  unit: USD
  decimals: 2
- id: annual-simple
  variable: annual_simple
  label: Extrapolação anual simples (hipótese)
  unit: '% a.a.'
  decimals: 2
behavior:
  update: Atualizar toda curva ao mudar juros ou cap e o marcador e decomposição ao mudar prêmio. Não alterar as
    linhas brutas com mudança de cap. Decomposição deve usar mesmo x do marcador. Se positivo long paga; se negativo
    short paga; zero nenhum fluxo. Nunca apresentar anualização como retorno sobre margem. Reset 20/1/20. Cálculo
    integral, arredondar somente exibição.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão p=20 bps, i=1, cap=20.
  question: O funding equivale ao prêmio de 20?
  expected_insight: Não. Ajuste −5, bruto e final +15 bps/8h; short recebe US$ 15 e long paga US$ 15.
- action: Reduza p a −20 mantendo i e cap.
  question: Como muda a direção do pagamento?
  expected_insight: Ajuste +5; taxa −15 bps/8h, long recebe US$ 15 e short paga.
- action: Use p=5, i=1; depois p=0.
  question: A taxa acompanha qualquer mudança de prêmio?
  expected_insight: Ambos permanecem na região plana (−4 a +6 bps), funding = +1 bp.
- action: Use p=50, i=1, cap=10; depois cap=30.
  question: O cap altera a taxa bruto ou final?
  expected_insight: Bruto permanece 45 bps; final muda de 10 para 30 bps, ilustrando saturação.
fallback:
  description: Padrão p=20, i=1, ajuste limitado a −5, bruto +15 e final +15 bps por 8h. Long paga USD 15, short
    recebe USD 15. Região plana −4..6 bps; cap ±20; extrapolação simples +164,25% a.a., só se a taxa persistisse
    e não retorno garantido.
  default_inputs:
    premium_bps: 20
    interest_bps: 1
    cap_bps: 20
  default_outputs:
    raw_gap: -19
    adjustment: -5
    raw_rate: 15
    funding_rate: 15
    rate_decimal: 0.0015
    rate_pct: 0.15
    long_flow: -15
    short_flow: 15
    annual_simple: 164.25
    flat_low: -4
    flat_high: 6
  alternative_text: 'A curva final é não decrescente: limitada nas pontas, plana em i na região de juros e crescente
    fora, até os limites; no cenário selecionado, prêmio 20 implica funding 15.'
validation:
  numerical_cases:
  - name: baseline
    inputs:
      premium_bps: 20
      interest_bps: 1
      cap_bps: 20
    expected:
      adjustment: -5
      raw_rate: 15
      funding_rate: 15
      long_flow: -15
      short_flow: 15
      annual_simple: 164.25
    tolerance: 1.0e-06
  - name: negative
    inputs:
      premium_bps: -20
      interest_bps: 1
      cap_bps: 20
    expected:
      adjustment: 5
      raw_rate: -15
      funding_rate: -15
      long_flow: 15
      short_flow: -15
      annual_simple: -164.25
    tolerance: 1.0e-06
  - name: flat
    inputs:
      premium_bps: 5
      interest_bps: 1
      cap_bps: 20
    expected:
      adjustment: -4
      raw_rate: 1
      funding_rate: 1
      long_flow: -1
      short_flow: 1
      annual_simple: 10.95
    tolerance: 1.0e-06
  - name: zero
    inputs:
      premium_bps: 0
      interest_bps: 0
      cap_bps: 20
    expected:
      adjustment: 0
      raw_rate: 0
      funding_rate: 0
      long_flow: 0
      short_flow: 0
    tolerance: 1.0e-06
  - name: positive_cap
    inputs:
      premium_bps: 50
      interest_bps: 1
      cap_bps: 10
    expected:
      adjustment: -5
      raw_rate: 45
      funding_rate: 10
      long_flow: -10
      short_flow: 10
    tolerance: 1.0e-06
  - name: negative_cap
    inputs:
      premium_bps: -50
      interest_bps: 5
      cap_bps: 30
    expected:
      adjustment: 5
      raw_rate: -45
      funding_rate: -30
      long_flow: 30
      short_flow: -30
    tolerance: 1.0e-06
  - name: flat_boundary
    inputs:
      premium_bps: 10
      interest_bps: 5
      cap_bps: 10
    expected:
      adjustment: -5
      raw_rate: 5
      funding_rate: 5
      long_flow: -5
      short_flow: 5
      flat_low: 0
      flat_high: 10
    tolerance: 1.0e-06
  invariants:
  - '|adjustment|<=5; |funding_rate|<=cap_bps. Antes do cap, raw_rate=i na faixa inclusiva [i−5,i+5]. Cap>=10 e
    i<=5, portanto região plana não é truncada.'
  - Curva final não decrescente em p para i e cap fixos; valores de ambos os lados dentro dos eixos. Long+short=0;
    sinal long oposto ao funding.
  - Anualização = rate_pct*1095, hipótese, sem composição.
  interactions:
  - Mover prêmio nos dois sentidos e atravessar regiões planas e saturadas; alterar i e cap independentemente.
  - Verificar resposta, rótulos de fluxos e ponto selecionado; reset.
```

O prêmio médio da janela não é obrigatoriamente igual ao basis atual observado em dois livros. A taxa estimada pode incorporar observações passadas, limites e outras variáveis; pode continuar positiva mesmo se o último preço cruzar o spot. O modelo do widget não replica as fórmulas ou parâmetros de uma venue e não prevê o próximo funding real.

### Tempo e anualização

Em uma regra com eventos discretos a cada 8 horas, três eventos podem ocorrer por dia. A parcela de funding de uma posição é a soma dos fluxos nos eventos em que ela esteve elegível, usando a quantidade, preço de referência e taxa de cada evento. Outros contratos podem usar diferentes periodicidades, mecanismos de accrual e regras de elegibilidade. Fechar antes do evento pode evitar ou alterar um fluxo em certos modelos, mas não elimina custos de execução nem garante recebimento ou pagamento perto do horário de corte.

Se alguém observa uma taxa de +0,01% por 8 horas e a multiplica por 3 × 365, encontra 10,95% ao ano em base simples, **sobre notional constante e sob hipótese de taxa e periodicidade constantes**. Isso não significa 10,95% de retorno sobre o capital alocado. Tampouco é uma previsão de funding futuro ou taxa composta. Com notional e taxa variando, a contabilidade exata é $\sum_t C_t$, não uma anualização instantânea.

## 6. A relação spot–perpétuo: de onde vem o resultado econômico?

Definimos aqui o **basis absoluto** como $B=P-S$, sendo $P$ o preço do perpétuo e $S$ o preço spot, ambos em USD/BTC. O basis relativo é $(P-S)/S$. É importante explicitar a convenção de sinal; em outras mesas e produtos, a definição pode ser invertida.

Considere uma carteira hipotética que compra $Q=0,2$ BTC spot a $S_0=50.000$ USD/BTC e vende 0,2 BTC equivalentes de perpétuo linear a $P_0=50.100$. Assume-se execução integral a preços conhecidos. O basis inicial é +100 USD/BTC (+20 bps). A posição direcional de primeira ordem fica aproximadamente neutralizada para movimentos comuns do preço das duas pernas, mas não foi criado um fluxo garantido.

Se depois os dois preços passam a 52.000 USD/BTC e a carteira fecha ambas as pernas, ocorre:

| Componente | Cálculo | Resultado |
|---|---|---:|
| Spot long | 0,2 × (52.000 − 50.000) | +US$ 400 |
| Perp short | 0,2 × (50.100 − 52.000) | −US$ 380 |
| P&L de preço das duas pernas | Soma | +US$ 20 |

O resultado conjunto de preço é $Q(B_0-B_1)$. Quando o basis diminui, o long spot/short perp ganha com a compressão; quando aumenta, perde. O sinal depende da posição e da definição de basis.

Suponha ainda que, durante três dias, a posição recebe nove eventos de +5 bps de funding, cada um calculado sobre US$ 10.000 de notional. São US$ 45 recebidos. Esses são dados hipotéticos conhecidos ex post, não uma taxa futura garantida.

Para transformar o resultado bruto em resultado econômico, deduzimos custos. Se a taxa de execução em cada uma das quatro operações (duas na entrada, duas na saída) é de 5 bps sobre seu próprio valor transacionado, as taxas somam US$ 20,41. Se capital de US$ 10.000 usado no spot tem custo de funding simples de 8% a.a., em base ACT/365 e três dias, seu custo é cerca de US$ 6,58.

O resultado líquido **dentro deste modelo**, antes de outros custos e riscos, é:

$$20+45-20,41-6,575342\approx\text{US\$ }38,01.$$

```aqf-widget
schema_version: '1.0'
id: perp-spot-hedged-carry
type: financial-simulator
title: Quanto vale o funding depois dos custos e do basis?
learning_objective: Decompor resultado de long spot/short perp linear, identificar efeito de basis e funding, taxas
  e financiamento.
instruction: Altere preços na saída, basis final, funding constante por evento e quantidade de eventos. Observe
  P&L das pernas e decomposição do resultado líquido.
data:
  kind: hypothetical
  quantity_BTC: 0.2
  spot_entry_USD_per_BTC: 50000
  perp_entry_USD_per_BTC: 50100
  funding_mark_USD_per_BTC: 50000
  execution_fee_bps_per_fill: 5
  annual_finance_pct: 8
  days_per_year: 365
  event_interval_hours: 8
assumptions:
- 'Carteira hipotética fixa: compra 0,2 BTC spot a USD 50.000 e vende 0,2 BTC equivalentes de perp linear a USD
  50.100, ambos executáveis. Fecha as duas pernas nos preços informados, basis final = perp − spot em USD/BTC. Quantidades
  idênticas, sem rebalanceamento. Não modelar tempo de execução, slippage adicional, liquidez, crédito, restrições,
  colateral ou custos não especificados.'
- A posição permanece aberta e elegível em n eventos de 8h, todos com mark de cobrança hipotético fixo 50.000 USD/BTC
  e taxa constante informada em bps/8h. O preço de fechamento pode mudar depois do último evento; não é mark dos
  pagamentos anteriores. Posições nunca liquidadas neste exercício; pode não ser viável na prática. Sem composição;
  duração = n/3 dias, entrada imediatamente após evento anterior e saída imediatamente após último (desprezar segundos).
- Cobrar 5 bps sobre notional de cada uma das quatro execuções nos respectivos preços; custo de financiar aquisição
  spot de USD 10.000 a 8% a.a. simples ACT/365, usando duração simulada. Não remunerar receita do perp ou calcular
  custo de margem/capital adicional; sem tributos e transferências. Net modelado não é retorno sobre capital nem
  garantia de arbitragem.
- Funding de equilíbrio é uma taxa média constante hipotética por evento que faria P&L líquido igual a zero mantendo
  todos os demais inputs e marks fixos; não é previsão nem regra de trading.
inputs:
- id: spot_exit
  label: Preço spot executável na saída
  type: slider
  unit: USD/BTC
  min: 40000
  max: 60000
  step: 2000
  default: 52000
- id: basis_exit
  label: Basis perp − spot na saída
  type: slider
  unit: USD/BTC
  min: -200
  max: 300
  step: 50
  default: 0
- id: funding_bps
  label: Funding realizado constante por evento
  type: slider
  unit: bps/8h
  min: -10
  max: 20
  step: 5
  default: 5
- id: events
  label: Eventos de 8h elegíveis
  type: slider
  unit: eventos
  min: 3
  max: 30
  step: 3
  default: 9
model:
  definitions:
  - symbol: spot_exit
    unit: USD/BTC
    meaning: Preço de venda spot na saída
  - symbol: basis_exit
    unit: USD/BTC
    meaning: Perp menos spot na saída
  - symbol: funding_bps
    unit: bps/8h
    meaning: Taxa constante hipotética realizada
  - symbol: events
    unit: eventos
    meaning: Quantidade de pagamentos de 8h
  - symbol: qty
    unit: BTC
    meaning: Quantidade absoluta de cada perna
  - symbol: spot_entry
    unit: USD/BTC
    meaning: Compra spot na entrada
  - symbol: perp_entry
    unit: USD/BTC
    meaning: Venda perp na entrada
  - symbol: basis_entry
    unit: USD/BTC
    meaning: Perp menos spot na entrada
  - symbol: perp_exit
    unit: USD/BTC
    meaning: Preço de recompra perp na saída
  - symbol: funding_mark
    unit: USD/BTC
    meaning: Mark constante em cada evento passado
  - symbol: funding_notional
    unit: USD
    meaning: Notional constante nos eventos
  - symbol: spot_pnl
    unit: USD
    meaning: P&L de preço do spot
  - symbol: perp_pnl
    unit: USD
    meaning: P&L de preço do short perp
  - symbol: basis_pnl
    unit: USD
    meaning: P&L conjunto de preço das duas pernas
  - symbol: funding_flow
    unit: USD
    meaning: Funding recebido/pago pelo short perp durante todos eventos
  - symbol: days
    unit: dias
    meaning: Duração em ACT dias
  - symbol: fee_rate
    unit: decimal/fill
    meaning: Taxa por execução
  - symbol: fee_entry
    unit: USD
    meaning: Taxas nas duas execuções da entrada
  - symbol: fee_exit
    unit: USD
    meaning: Taxas nas duas execuções da saída
  - symbol: execution_cost
    unit: USD
    meaning: Taxa acumulada das quatro execuções
  - symbol: finance_rate
    unit: decimal a.a.
    meaning: Custo simples anual do spot
  - symbol: finance_cost
    unit: USD
    meaning: Custo de financiamento do principal spot
  - symbol: net_pnl
    unit: USD
    meaning: Resultado líquido parcial modelado
  - symbol: break_even_bps
    unit: bps/8h
    meaning: Funding constante de equilíbrio no modelo
  expressions:
  - target: qty
    formula: '0.2'
  - target: spot_entry
    formula: '50000'
  - target: perp_entry
    formula: '50100'
  - target: basis_entry
    formula: perp_entry-spot_entry
  - target: perp_exit
    formula: spot_exit+basis_exit
  - target: funding_mark
    formula: '50000'
  - target: funding_notional
    formula: qty*funding_mark
  - target: spot_pnl
    formula: qty*(spot_exit-spot_entry)
  - target: perp_pnl
    formula: qty*(perp_entry-perp_exit)
  - target: basis_pnl
    formula: spot_pnl+perp_pnl
  - target: funding_flow
    formula: funding_notional*funding_bps/10000*events
  - target: days
    formula: events/3
  - target: fee_rate
    formula: '0.0005'
  - target: fee_entry
    formula: qty*(spot_entry+perp_entry)*fee_rate
  - target: fee_exit
    formula: qty*(spot_exit+perp_exit)*fee_rate
  - target: execution_cost
    formula: fee_entry+fee_exit
  - target: finance_rate
    formula: '0.08'
  - target: finance_cost
    formula: qty*spot_entry*finance_rate*days/365
  - target: net_pnl
    formula: basis_pnl+funding_flow-execution_cost-finance_cost
  - target: break_even_bps
    formula: 10000*(execution_cost+finance_cost-basis_pnl)/(funding_notional*events)
visualization:
  kind: hedged-basis-and-funding-pnl
  layout: 'Painel 1: tabela de duas pernas (long spot, short perp) com quantidade assinada, preços entrada/saída
    e P&L de preço USD; duas barras divergentes de P&L das pernas com eixo fixo −2200..2200 USD, subtotal basis_pnl
    destacado fora do gráfico e B0/B1 em USD/BTC. Se spot_exit mudar mantendo basis_exit, deixar subtotal constante
    e mostrar movimentos opostos das pernas; não dizer que custo de execução é constante. Painel 2: waterfall financeiro
    iniciando zero: basis_pnl, funding_flow, −execution_cost, −finance_cost e subtotal net_pnl final; eixo linear
    fixo −450..700 USD, zero visível. Não adicionar P&L de preço das duas pernas novamente (já incluídos no basis).
    Cada contribuição numericamente rotulada com sinal; tabela por evento (taxa em bps/8h, notional 10.000, n e
    total), taxas entrada/saída, dias, custo financiamento e break_even_bps. Separar preço de fechamento do mark
    constante dos eventos. Destacar resultado líquido modelado em USD e eventual prejuízo; não destacar como lucro
    garantido. Se break_even_bps negativo significa que, naquele cenário fixo, pode haver equilíbrio com funding
    negativo devido a outras contribuições; não sugerir que taxa futura pode ser obtida. Desktop painéis lado a
    lado quando houver espaço e empilhar mobile, tabela acessível e escala estável.'
outputs:
- id: perp-exit
  variable: perp_exit
  label: Preço perp na saída
  unit: USD/BTC
  decimals: 2
- id: basis-entry
  variable: basis_entry
  label: Basis inicial
  unit: USD/BTC
  decimals: 2
- id: spot-pnl
  variable: spot_pnl
  label: P&L de preço spot
  unit: USD
  decimals: 2
- id: perp-pnl
  variable: perp_pnl
  label: P&L de preço short perp
  unit: USD
  decimals: 2
- id: basis-pnl
  variable: basis_pnl
  label: P&L conjunto de preço (basis)
  unit: USD
  decimals: 2
- id: funding-notional
  variable: funding_notional
  label: Notional constante dos eventos
  unit: USD
  decimals: 2
- id: funding-flow
  variable: funding_flow
  label: Funding acumulado (+ recebe)
  unit: USD
  decimals: 2
- id: days
  variable: days
  label: Duração
  unit: dias
  decimals: 0
- id: fee-entry
  variable: fee_entry
  label: Taxas executadas entrada
  unit: USD
  decimals: 2
- id: fee-exit
  variable: fee_exit
  label: Taxas executadas saída
  unit: USD
  decimals: 2
- id: execution-cost
  variable: execution_cost
  label: Taxas totais
  unit: USD
  decimals: 2
- id: finance-cost
  variable: finance_cost
  label: Custo de financiamento spot
  unit: USD
  decimals: 2
- id: net-pnl
  variable: net_pnl
  label: Resultado líquido modelado
  unit: USD
  decimals: 2
- id: break-even-bps
  variable: break_even_bps
  label: Funding constante de equilíbrio (hipótese)
  unit: bps/8h
  decimals: 4
behavior:
  update: Recalcular todas as pernas e custos a cada alteração desde a mesma entrada, sem acumular operações. Funding
    usa mark fixo dos eventos e nunca spot_exit ou perp_exit. Basis é assinado; variação conjunta de preço deriva
    dos dois preços executáveis, não do mark. Custos sempre deduzidos uma única vez. Sem execução, empréstimo ou
    conexão externa. Reset 52000/0/5/9; cálculo interno integral, mostrar precisão das saídas.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão 52.000 spot, basis final zero, funding +5, 9 eventos.
  question: O ganho de funding é o resultado total?
  expected_insight: Não. Basis +20, funding +45, taxas −20,41 e financiamento −6,575342; resultado +38,01 USD.
- action: Reduza spot final a 40.000, sem mudar basis ou eventos/taxa.
  question: Como as pernas reagem?
  expected_insight: Spot −2.000, perp +2.020, P&L conjunto +20. Taxas de saída menores; resultado líquido muda ligeiramente,
    não pela variação direcional comum.
- action: Volte a spot 52.000, aumente basis final a +300, funding +5 e 9 eventos.
  question: Funding positivo garante resultado positivo?
  expected_insight: P&L de basis −40; funding +45; custos tornam líquido −22,02 USD.
- action: Ponha spot final 50.000, basis +100, 3 eventos e funding zero. Em seguida use +10 bps.
  question: Quanto funding é necessário para superar os custos nesse cenário?
  expected_insight: Equilíbrio constante cerca de 7,404 bps por evento. Sem funding, perda de 22,21 USD; +10 bps
    produz líquido +7,79 USD, só sob estas premissas.
fallback:
  description: 'Padrão: long spot 0,2 BTC a 50.000, short perp a 50.100; fecha ambos a 52.000. Spot +400, perp −380,
    basis +20. Nove pagamentos de +5 bps sobre USD 10.000: recebe USD 45. Custos de entrada 10,01, saída 10,40,
    financiamento 6,575342. Net +38,0146575 USD. Funding de equilíbrio 0,776149 bps/8h condicional.'
  default_inputs:
    spot_exit: 52000
    basis_exit: 0
    funding_bps: 5
    events: 9
  default_outputs:
    basis_entry: 100
    perp_exit: 52000
    spot_pnl: 400
    perp_pnl: -380
    basis_pnl: 20
    funding_notional: 10000
    funding_flow: 45
    days: 3
    fee_entry: 10.01
    fee_exit: 10.4
    execution_cost: 20.41
    finance_cost: 6.575342465753424
    net_pnl: 38.014657534246574
    break_even_bps: 0.7761491628614916
  alternative_text: P&L opostos de spot e perp deixam USD 20 de basis; funding soma USD 45, custos reduzem a USD
    38,01 positivos sob premissas, sem garantia ou cálculo de retorno sobre capital.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      spot_exit: 52000
      basis_exit: 0
      funding_bps: 5
      events: 9
    expected:
      perp_exit: 52000
      spot_pnl: 400
      perp_pnl: -380
      basis_pnl: 20
      funding_flow: 45
      execution_cost: 20.41
      finance_cost: 6.575342465753424
      net_pnl: 38.014657534246574
      break_even_bps: 0.7761491628614916
    tolerance: 1.0e-06
  - name: adverse_basis_negative_funding
    inputs:
      spot_exit: 40000
      basis_exit: 300
      funding_bps: -10
      events: 30
    expected:
      perp_exit: 40300
      spot_pnl: -2000
      perp_pnl: 1960
      basis_pnl: -40
      funding_flow: -300
      execution_cost: 18.04
      finance_cost: 21.91780821917808
      net_pnl: -379.9578082191781
    tolerance: 1.0e-06
  - name: positive_funding_compression
    inputs:
      spot_exit: 60000
      basis_exit: -200
      funding_bps: 20
      events: 30
    expected:
      perp_exit: 59800
      spot_pnl: 2000
      perp_pnl: -1940
      basis_pnl: 60
      funding_flow: 600
      execution_cost: 21.99
      finance_cost: 21.91780821917808
      net_pnl: 616.092191780822
      break_even_bps: -0.5364063926940639
    tolerance: 1.0e-06
  - name: unchanged_basis_zero_funding
    inputs:
      spot_exit: 50000
      basis_exit: 100
      funding_bps: 0
      events: 3
    expected:
      spot_pnl: 0
      perp_pnl: 0
      basis_pnl: 0
      funding_flow: 0
      execution_cost: 20.02
      finance_cost: 2.191780821917808
      net_pnl: -22.21178082191781
      break_even_bps: 7.40392694063927
    tolerance: 1.0e-06
  - name: unchanged_basis_positive
    inputs:
      spot_exit: 50000
      basis_exit: 100
      funding_bps: 10
      events: 3
    expected:
      funding_flow: 30
      net_pnl: 7.788219178082191
      break_even_bps: 7.40392694063927
    tolerance: 1.0e-06
  - name: positive_funding_basis_widens
    inputs:
      spot_exit: 52000
      basis_exit: 300
      funding_bps: 5
      events: 9
    expected:
      perp_exit: 52300
      spot_pnl: 400
      perp_pnl: -440
      basis_pnl: -40
      funding_flow: 45
      execution_cost: 20.44
      net_pnl: -22.015342465753424
    tolerance: 1.0e-06
  - name: common_move_basis_constant
    inputs:
      spot_exit: 40000
      basis_exit: 0
      funding_bps: 5
      events: 9
    expected:
      spot_pnl: -2000
      perp_pnl: 2020
      basis_pnl: 20
      funding_flow: 45
      execution_cost: 18.01
      net_pnl: 40.41465753424657
    tolerance: 1.0e-06
  invariants:
  - basis_pnl=qty*(basis_entry−basis_exit); dado basis_exit, alteração spot_exit não altera basis_pnl nem funding
    (mas execução muda). Spot e perp notional de entrada diferentes; carregar qty iguais e lados opostos.
  - funding_flow=events*qty*funding_mark*funding_bps/10000. Execution_cost soma quatro fills, finance_cost>=0; net
    = basis + funding − ambos custos, sem dupla contagem.
  - Substituir funding_bps pela taxa de equilíbrio calculada torna net exatamente zero sob as outras premissas (sem
    exigir que seja valor de slider). Todos os pontos do waterfall e pernas estão nos eixos fixos.
  interactions:
  - Testar abertura e compressão de basis, funding de sinais opostos, horizontes extremos, variação comum de spot
    mantendo basis.
  - Verificar taxas a preços de cada fill, custo em ACT/365, mark de funding separado dos preços de saída; reset.
  - Mostrar operações contábeis e seus sinais mesmo se valores zerados; acessibilidade sem hover.
```

A carteira exige tanto o capital usado no spot quanto margem no derivativo. O denominador de um retorno sobre capital não é simplesmente o notional de uma perna. Sem modelar margem, caixa de reserva, capital próprio versus empréstimo e outros recursos comprometidos, não se deve chamar o resultado do simulador de retorno sobre capital.

### O hedge não elimina todos os riscos

- **Basis e funding:** o basis pode abrir e a taxa pode mudar de sinal antes da saída. Não há convergência imposta por vencimento.
- **Liquidez e margem:** alta do BTC favorece o spot long, mas gera perda no short perp. A margem no derivativo pode acabar antes que seja possível movimentar caixa ou monetizar o lucro do spot. Uma liquidação pode deixar a carteira direcionalmente exposta.
- **Execução:** compra spot e venda perp podem ocorrer a preços e instantes diferentes; slippage, fills parciais e necessidade de rebalanceamento mudam a quantidade protegida.
- **Crédito, custódia e moeda de liquidação:** venues, custodiantes e tokens de margem podem ter riscos distintos. Uma posição economicamente equilibrada não implica fluxo de caixa ou saldo fungível entre ambientes.

A operação é frequentemente chamada de *funding carry* ou uma variante sem vencimento de cash-and-carry. Seu retorno não é arbitragem sem risco. No sentido contrário, short spot/long perp, existe a mesma necessidade de contabilização, além do custo e disponibilidade de empréstimo quando não há inventário de BTC para vender.

## 7. Quant Perspective — O que é preciso observar para estudar funding?

O funding rate é uma variável endógena ao mercado: expressa, entre outros fatores, condições relativas de preço, custo de exposição e liquidez. Um funding positivo pode resultar de demanda por alavancagem comprada e produzir um custo para longs. Isso não significa que BTC cairá. A demanda pode persistir, o spot e o perp podem continuar subindo, ou o funding se normalizar sem queda relevante do preço.

Para analisar séries e estudar hipóteses de entrada e saída, primeiro precisamos de uma base de dados que reflita o que seria conhecido e executável no instante da decisão.

| Informação | Por que é importante |
|---|---|
| Instrumento e especificação versionada | Identificar moeda, multiplicador, tipo linear/inverso, intervalos e fórmula. |
| Spot e perp bid/ask, timestamps e profundidade | Calcular basis executável e custos, não só diferença entre fechamentos. |
| Index price e mark price | Separar referência de risco e preço de execução; reconstruir base de cobrança quando aplicável. |
| Funding estimado (as of) e funding final de cada evento | Não tratar uma estimativa mutável como valor futuro conhecido. Distinguir horário de publicação, observação e liquidação. |
| Quantidade/posições elegíveis, fees, fluxos realizados | Reconciliar funding efetivo e P&L, inclusive mudanças intraperíodo. |
| Custo de financiamento, empréstimo do ativo, colateral e limites | Testar se a carteira poderia permanecer aberta e quanto a exposição realmente custaria. |

Exemplo: às 15h UTC, a taxa indicativa para 16h é +6 bps. Na liquidação às 16h, o funding efetivo torna-se +2 bps. Um backtest que toma a decisão às 15h precisa usar apenas as informações disponíveis às 15h e depois contabilizar +2 bps no evento se a posição continuou elegível. Usar o valor final como feature às 15h introduz viés de antecipação (*look-ahead bias*).

Um pipeline quantitativo deve distinguir a série de funding final, a série de previsões observadas ao longo do tempo e os fluxos reais de cada carteira. A taxa pode ser um alvo de previsão, uma variável explicativa ou um componente de custo; essas aplicações exigem hipóteses e métricas diferentes. Na próxima aula discutiremos o desenho e teste de estratégias, em vez de assumir que um nível elevado de funding seja um sinal suficiente para operar.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Há mais contratos long que short porque o funding é positivo. | Cada contrato aberto corresponde a uma exposição long e short; agressividade e preço de equilíbrio podem diferir. |
| Multiplicar P&L de uma quantidade pela alavancagem. | P&L é determinado pela exposição e variação do preço; alavancagem mede relação com capital. |
| Last, index e mark são intercambiáveis. | Execução, índice de referência e marcação de risco têm funções distintas. |
| Funding de +0,01% significa retorno fixo de 10,95% ao ano. | A anualização de um instante é uma hipótese de constância sobre notional, não uma garantia de retorno. |
| Funding positivo sempre indica queda futura do ativo. | É uma variável de preço/carrego; não prova previsão direcional ou reversão. |
| Long spot e short perp de mesma quantidade eliminam margem e basis. | Reduzem exposição a movimentos comuns do subjacente; risco de basis, funding, liquidez e solvência operacional permanecem. |

## 9. Knowledge Check

```aqf-quiz
schema_version: '1.0'
id: lesson-knowledge-check
title: Teste sua compreensão
intro: Considere apenas os modelos e condições explicitados nas perguntas; ignore outros custos quando indicado.
questions:
- id: perpetual-anchor
  type: single-choice
  learning_objective: Distinguir perpétuo e futuro com vencimento.
  prompt: Qual mecanismo caracteriza o perpétuo em relação ao futuro com data de vencimento?
  options:
  - id: a
    label: O perpétuo converge obrigatoriamente ao spot a cada fechamento de dia.
  - id: b
    label: O mecanismo de funding incentiva aproximação com o preço de referência sem impor uma data de vencimento
      para convergência.
  - id: c
    label: Comprar perp necessariamente entrega o ativo spot ao comprador.
  answer:
    correct_ids:
    - b
    explanation: Funding cria incentivo econômico recorrente de aproximação, não um vencimento nem entrega de BTC.
  feedback:
    correct: Correto. Funding cria incentivo econômico recorrente de aproximação, não um vencimento nem entrega
      de BTC.
    incorrect: Identifique a diferença entre manter exposição no derivativo e possuir o ativo.
- id: linear-pnl
  type: numeric
  learning_objective: Calcular P&L linear sem duplicar alavancagem.
  prompt: Uma posição short de 0,4 BTC equivalentes em perp linear a 50.000 USD/BTC é encerrada a 52.000. A alavancagem
    inicial era 5x. Antes de taxas e funding, qual seu P&L assinado em USD?
  answer:
    expected_value: -800
    unit: USD
    tolerance: 1.0e-06
    explanation: −0,4×(52.000−50.000)=−800 USD; a alavancagem não multiplica novamente uma quantidade já definida.
  feedback:
    correct: Correto. −0,4×(52.000−50.000)=−800 USD; a alavancagem não multiplica novamente uma quantidade já definida.
    incorrect: Use a quantidade assinada e a variação de preço, sem multiplicar por 5.
- id: price-types
  type: single-choice
  learning_objective: Distinguir marcação de risco e execução.
  prompt: A marca do perp é 50.050; último negócio 50.300; melhor ask 50.200 USD/BTC. Qual interpretação é válida?
  options:
  - id: a
    label: O mark pode ser usado para risco; para compra imediata, deve-se considerar o ask e profundidade.
  - id: b
    label: A compra sempre executa pelo mark.
  - id: c
    label: O último negócio necessariamente é a cotação executável de qualquer quantidade.
  answer:
    correct_ids:
    - a
    explanation: Mark, último negócio e preço executável são funções diferentes; o book define as condições para
      a próxima ordem.
  feedback:
    correct: Correto. Mark, último negócio e preço executável são funções diferentes; o book define as condições
      para a próxima ordem.
    incorrect: Separe preço de marcação de cotação executável.
- id: funding-flow
  type: numeric
  learning_objective: Calcular fluxo assinado no evento.
  prompt: 'Long de 0,5 BTC em contrato linear. Base do evento: mark de 40.000 USD/BTC e funding de −0,04% (−4 bps).
    Quanto recebe ou paga em USD? Use sinal positivo para recebimento, negativo para pagamento.'
  answer:
    expected_value: 8
    unit: USD
    tolerance: 1.0e-06
    explanation: Notional=20.000 USD; fluxo long=−20.000×(−0,0004)=+8 USD.
  feedback:
    correct: Correto. Notional=20.000 USD; fluxo long=−20.000×(−0,0004)=+8 USD.
    incorrect: Converta percentual para decimal e observe que, na convenção da aula, long recebe se funding negativo.
- id: rate-clamp
  type: numeric
  learning_objective: Calcular taxa didática com ajuste e cap.
  prompt: Na fórmula didática da seção 5, p=−30 bps, i=2 bps, ajuste máximo ±5 bps e cap final ±15 bps. Qual funding
    final assinado em bps/8h?
  answer:
    expected_value: -15
    unit: bps/8h
    tolerance: 1.0e-06
    explanation: Ajuste=+5; taxa bruta=−25; cap final limita a −15 bps/8h.
  feedback:
    correct: Correto. Ajuste=+5; taxa bruta=−25; cap final limita a −15 bps/8h.
    incorrect: Aplique primeiro o limite a i−p, depois o cap à taxa bruta.
- id: spot-perp-basis
  type: numeric
  learning_objective: Calcular resultado líquido modelado.
  prompt: Carteira compra 0,5 BTC spot a 50.000 e vende 0,5 BTC equivalentes de perp a 50.100 USD/BTC. Fecha spot
    a 52.000 e perp a 52.200. Recebe USD 80 de funding e incorre em USD 20 de custos totais. Qual P&L líquido assinado
    em USD?
  answer:
    expected_value: 10
    unit: USD
    tolerance: 1.0e-06
    explanation: Basis inicial 100, final 200; P&L de preço 0,5×(100−200)=−50; somando funding 80 e custos −20,
      líquido +10.
  feedback:
    correct: Correto. Basis inicial 100, final 200; P&L de preço 0,5×(100−200)=−50; somando funding 80 e custos
      −20, líquido +10.
    incorrect: Calcule mudança do basis, depois some funding realizado e deduza custos.
- id: hedge-margin
  type: single-choice
  learning_objective: Reconhecer risco residual de liquidez.
  prompt: Uma mesa long spot e short perp na mesma quantidade enfrenta alta rápida de BTC, mas mantém os saldos
    em venues distintas. Por que ainda pode ser liquidada no perp?
  options:
  - id: a
    label: Porque o lucro spot deixa de existir quando o perp perde.
  - id: b
    label: Porque long spot e short perp somam duas exposições long.
  - id: c
    label: Porque o short perde margem naquele ambiente; ganho spot pode não estar imediatamente disponível para
      cobri-la.
  answer:
    correct_ids:
    - c
    explanation: A redução do risco direcional da carteira não torna fungíveis os saldos de margem entre ambientes.
  feedback:
    correct: Correto. A redução do risco direcional da carteira não torna fungíveis os saldos de margem entre ambientes.
    incorrect: Observe onde o colateral está e quando pode ser movimentado.
- id: funding-data-as-of
  type: single-choice
  learning_objective: Evitar antecipação em backtest.
  prompt: Às 10h a taxa estimada para 16h é +4 bps; às 16h liquida a −1 bp. A estratégia abre uma posição às 10h
    e mantém até o evento. Qual uso dos dados é correto?
  options:
  - id: a
    label: Usar −1 bp na decisão às 10h, pois é a taxa de maior qualidade.
  - id: b
    label: Na decisão às 10h usar estimativa disponível naquele instante e contabilizar a taxa final −1 bp no evento.
  - id: c
    label: Contabilizar +4 bps de funding realizado porque foi a taxa observada na entrada.
  answer:
    correct_ids:
    - b
    explanation: A informação disponível na decisão e o fluxo ex post são distintos; usar o valor final como feature
      anterior introduz look-ahead.
  feedback:
    correct: Correto. A informação disponível na decisão e o fluxo ex post são distintos; usar o valor final como
      feature anterior introduz look-ahead.
    incorrect: Separe timestamp de observação, decisão e liquidação.
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
- Gabarito b, −800, a, 8, −15, 10, c, b. Tolerância absoluta conforme respostas numéricas.
- Aceitar ponto ou vírgula decimal inequívoco e sinal; entrada vazia não é zero.
- Exibir explicações e soluções após tentativa explícita; permitir retry e fallback com gabarito separado.
```

## 10. Key Takeaways

- Perpétuo é um derivativo sem vencimento predefinido; posição, multiplicador, colateral e moeda de liquidação determinam seus fluxos.
- O index price ancora a referência; o mark price serve à marcação e ao risco conforme a venue; bid/ask determina condições executáveis.
- Funding em sua convenção usual transfere valor do long para o short quando positivo e no sentido inverso quando negativo.
- O mecanismo cria incentivos de aproximação entre preços, sem assegurar convergência nem prever a direção do subjacente.
- O resultado de uma carteira long spot/short perp depende da variação do basis, dos eventos de funding, de fees e do custo de manter a carteira.
- Para estudar funding quantitativamente, normalize convenções, preserve a informação disponível a cada instante e reconcilie preços, liquidação, margens e fluxos.

**Próxima aula — Estratégias quantitativas em cripto:** transformar hipóteses de mercado em modelos, sinais testáveis e avaliação realista de resultados.

## 11. Referências

- Ackerer, D.; Hugonnier, J.; Jermann, U. (2026). [Perpetual Futures Pricing](https://doi.org/10.1111/mafi.70018), Mathematical Finance, 36(3), 481–499. Relação de preços, funding e contratos lineares, inversos e quanto.
- Bybit Help Center. [Introduction to Funding Rate](https://www.bybit.com/help-center/article/Introduction-to-Funding-Rate). Exemplo público de construção de premium index, juros, agregação e limites.
- Bybit Help Center. [Funding Fee Calculation](https://www.bybit.com/en/help-center/article/Funding-fee-calculation). Exemplos de bases de cobrança, intervalos e contratos lineares e inversos.
- Bybit Help Center. [Mark Price (Perpetual and Expiry Contracts)](https://www.bybit.com/help-center/article/Mark-Price-Calculation-Perpetual-Contracts). Exemplo de marcação e critérios de risco distintos do preço negociado.
- Coinbase Global Exchange Help. [How is the funding rate determined?](https://help.coinbase.com/en/global-exchange/funding/how-is-the-funding-rate-determined). Exemplo alternativo de cálculo e suavização.
- Bybit Help Center. [FAQ — Order Execution and Liquidation](https://www.bybit.com/help-center/article/FAQ-Order-Execution-and-Liquidation). Regras específicas de liquidação e distinção entre modos de margem.

<!-- AUTHOR: Aula 18 v0.1.0. Design System v1.1.0, Lesson Specification e Lesson Template v2.0.0, schema técnico 1.0. Fontes verificadas em 28/12/2026. Todos os parâmetros dos modelos são hipotéticos; não replicar condições atuais de uma plataforma ou tratar cálculos como recomendação de operação. Regras de produtos reais variam e podem mudar. Markdown canônico para revisão, implementação e QA visual posterior. -->
