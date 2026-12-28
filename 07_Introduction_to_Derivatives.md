---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 2
week_title: "Financial Instruments & Derivatives"
lesson_number: 7
lesson_id: "aqf-w02-l07"
title: "Introdução aos derivativos"
version: "0.1.0"
status: "draft"
guiding_question: "Como negociar ou transformar uma exposição econômica sem necessariamente comprar ou vender o ativo de referência hoje?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l02", "aqf-w01-l03", "aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l06"]
learning_objectives:
  - "Distinguir um derivativo de uma negociação à vista e interpretar ativo de referência, nocional, vencimento e liquidação."
  - "Explicar as motivações de hedge, especulação e arbitragem, incluindo o efeito de um hedge sobre uma exposição existente."
  - "Distinguir contratos a termo, futuros, opções e swaps pelas obrigações, direitos e fluxos que estabelecem."
  - "Interpretar payoffs lineares e não lineares, diferenciando desembolso inicial, resultado no vencimento e exposição ao risco."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 45
  review_or_mentoring: 25
next_lesson_id: "aqf-w02-l08"
tags: ["derivativos", "hedge", "payoff", "nocional", "forward", "futuros", "opções", "swaps"]
---

# Introdução aos derivativos

## 1. Motivação — Negociar um preço hoje sem comprar o produto hoje

Imagine um produtor de café que espera colher 1.000 kg daqui a três meses e uma indústria que precisará comprar essa quantidade na mesma data.

O produtor teme que o preço caia até a colheita. A indústria teme que o preço suba até o momento da compra. Os dois têm necessidades opostas, mas igualmente legítimas.

E se pudessem fixar hoje as condições econômicas da troca que acontecerá daqui a três meses, sem precisar entregar ou receber o café agora?

Esse é um dos problemas que os derivativos resolvem. Nesta aula, o foco será entender **quais direitos, obrigações e fluxos financeiros estamos negociando**, por que esses contratos existem e como respondem às mudanças de mercado. Os exemplos são hipotéticos.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Distinguir um derivativo de uma negociação à vista e interpretar ativo de referência, nocional, vencimento e liquidação.
- Explicar as motivações de hedge, especulação e arbitragem, incluindo o efeito de um hedge sobre uma exposição existente.
- Distinguir contratos a termo, futuros, opções e swaps pelas obrigações, direitos e fluxos que estabelecem.
- Interpretar payoffs lineares e não lineares, diferenciando desembolso inicial, resultado no vencimento e exposição ao risco.

**Pré-requisitos:** Aulas 01 a 06.

## 3. O que torna um contrato um derivativo?

Um **derivativo** é um instrumento financeiro contratual cujo valor depende de uma referência econômica, como o preço de uma ação, uma taxa de câmbio, uma commodity, um índice ou uma taxa de juros.

Essa referência é chamada de *underlying* (ativo ou fator subjacente). Não precisa ser um ativo que possa ser diretamente comprado: um contrato pode, por exemplo, depender de um índice ou da evolução de uma taxa.

Compare duas operações envolvendo café:

| Mercado à vista (*spot*) | Derivativo |
|---|---|
| A indústria compra 1.000 kg ao preço atual para entrega conforme a convenção do mercado. | A indústria contrata hoje uma exposição ao preço de 1.000 kg em uma data futura. |
| O objeto comprado é o café. | O objeto negociado é o contrato que tem o café como referência. |
| Há pagamentos e entrega do ativo segundo a operação à vista. | Os fluxos decorrem das regras do contrato, com entrega do ativo ou acerto financeiro, conforme previsto. |

Em um contrato linear de compra futura de 1.000 kg a R$ 20/kg, por exemplo, há uma escala contratada de R$ 20 mil a esse preço. Esse valor pode ser uma referência nocional (*notional*); não significa que a contratação exija pagar R$ 20 mil imediatamente nem que essa seja a perda máxima possível.

Se o café passar a valer R$ 24/kg na data final, a compra contratada a R$ 20 tem uma vantagem econômica de R$ 4/kg em relação ao mercado daquela data. Se o preço cair para R$ 16, ela terá uma desvantagem de R$ 4/kg.

Essa vantagem ou desvantagem ajuda a visualizar o **payoff**: o valor econômico previsto pelo contrato em função do estado da referência, em uma data ou condição definida, antes de considerar prêmios pagos ou recebidos e outros custos, quando aplicáveis. Antes do vencimento, o contrato também pode ter um valor de mercado, que pode mudar à medida que as condições mudam.

Termos fundamentais:

- **Quantidade e nocional:** definem a escala econômica do contrato. A base de cálculo depende do instrumento.
- **Preço ou taxa contratados:** condições fixadas no negócio; não são necessariamente iguais à referência à vista do dia.
- **Vencimento (*expiry/maturity*):** data ou condição de término e apuração, quando aplicável.
- **Liquidação:** entrega física ou escritural do ativo, ou pagamento financeiro definido pelo contrato. Alguns instrumentos têm fluxos periódicos.
- **Contrapartes:** partes que assumem os direitos e as obrigações; a infraestrutura de negociação e compensação pode intermediar sua relação.

Entender essa ficha é mais importante do que decorar a fórmula de cada produto.

## 4. Por que os derivativos existem?

### Hedge — Transformar uma exposição que já existe

Voltemos ao produtor. Ele espera vender 1.000 kg de café na colheita. Mesmo sem ter feito uma negociação financeira, sua receita futura depende do preço do produto: é economicamente exposto à alta e à queda do café.

Suponha que ele contrate uma venda futura com preço de referência de R$ 20/kg para a quantidade inteira. Para simplificar, o derivativo será liquidado financeiramente na mesma data em que o produtor venderá o café no mercado à vista, pela mesma referência de preço.

Se na colheita o café estiver cotado a R$ 15/kg, a venda física gera R$ 15.000. O derivativo vendido paga:

$$
1.000(20-15)=\text{R\$ }5.000
$$

A receita combinada é de R$ 20.000. Se o café estiver cotado a R$ 25/kg, a venda física gera R$ 25.000, mas o derivativo resulta em −R$ 5.000. A receita combinada continua sendo R$ 20.000.

| Preço na colheita | Venda física | Resultado do derivativo vendido | Receita combinada |
|---|---:|---:|---:|
| R$ 15/kg | R$ 15.000 | +R$ 5.000 | R$ 20.000 |
| R$ 20/kg | R$ 20.000 | R$ 0 | R$ 20.000 |
| R$ 25/kg | R$ 25.000 | −R$ 5.000 | R$ 20.000 |

O **hedge** busca reduzir uma exposição ao risco. Nesse exemplo, ao se proteger contra a queda, o produtor também deixa de capturar a alta sobre a quantidade protegida. O ganho ou a perda isolada do derivativo não mede o sucesso da proteção: é necessário olhar sua combinação com a exposição original.

```aqf-widget
schema_version: "1.0"
id: producer-hedge
type: scenario-analysis
title: "A receita do produtor com e sem hedge"
learning_objective: "Interpretar o hedge linear, a quantidade protegida, a exposição residual e o risco de uma proteção em excesso."
instruction: "Altere o preço na colheita e a quantidade coberta pela venda futura. Observe o resultado do contrato, a receita física e a inclinação da receita combinada."
data:
  kind: hypothetical
  physical_qty_kg: 1000
  contract_price_BRL_per_kg: 20
  maturity: "Colheita daqui a três meses"
assumptions:
  - "Colheita e venda física exatamente de 1.000 kg, no mesmo instante e pelo mesmo preço de referência que determina a liquidação financeira de uma venda linear a termo."
  - "Preço contratado de R$ 20/kg é dado, não foi calculado a partir do spot. Sem custos, impostos, risco de crédito, fluxos intermediários, margem, desconto temporal ou diferenças de qualidade/local/prazo. Comparação de receitas brutas, não lucro da produção."
  - "Hedge acima de 100% está disponível apenas para demonstrar o aparecimento de uma exposição vendida residual. Não constitui recomendação."
inputs:
  - {id: spot_T, label: "Preço do café na colheita", type: slider, unit: "BRL/kg", min: 12, max: 28, step: 1, default: 15}
  - {id: hedged_qty, label: "Quantidade vendida no derivativo", type: slider, unit: "kg", min: 0, max: 1500, step: 100, default: 800}
model:
  definitions:
    - {symbol: spot_T, unit: "BRL/kg", meaning: "Preço de referência na data final"}
    - {symbol: hedged_qty, unit: "kg", meaning: "Quantidade positiva em módulo da venda derivativa"}
    - {symbol: physical, unit: "kg", meaning: "Quantidade vendida fisicamente"}
    - {symbol: k, unit: "BRL/kg", meaning: "Preço fixado no derivativo"}
    - {symbol: hedge_pct, unit: "%", meaning: "Proporção nominal coberta em relação à quantidade física"}
    - {symbol: notional_k, unit: "BRL", meaning: "Quantidade derivativa multiplicada por preço contratado; escala, não pagamento"}
    - {symbol: residual, unit: "kg", meaning: "Exposição residual linear da receita a preço, com sinal"}
    - {symbol: physical_revenue, unit: "BRL", meaning: "Recebimento da venda física na colheita"}
    - {symbol: derivative_pnl, unit: "BRL", meaning: "Resultado do derivativo vendido na liquidação"}
    - {symbol: combined, unit: "BRL", meaning: "Receita física mais acerto financeiro do hedge"}
    - {symbol: effective_price, unit: "BRL/kg", meaning: "Receita combinada dividida pela quantidade produzida"}
    - {symbol: sensitivity_one, unit: "BRL", meaning: "Variação da receita combinada por alta adicional de R$ 1/kg"}
    - {symbol: x, unit: "BRL/kg", meaning: "Preço final de cada ponto do gráfico"}
    - {symbol: curve_physical, unit: "BRL", meaning: "Receita sem derivativo em cada x"}
    - {symbol: curve_combined, unit: "BRL", meaning: "Receita com o hedge escolhido em cada x"}
    - {symbol: curve_full, unit: "BRL", meaning: "Receita com hedge de exatamente 100% em cada x"}
  expressions:
    - {target: physical, formula: "1000"}
    - {target: k, formula: "20"}
    - {target: hedge_pct, formula: "100*hedged_qty/physical"}
    - {target: notional_k, formula: "hedged_qty*k"}
    - {target: residual, formula: "physical-hedged_qty"}
    - {target: physical_revenue, formula: "physical*spot_T"}
    - {target: derivative_pnl, formula: "hedged_qty*(k-spot_T)"}
    - {target: combined, formula: "physical_revenue+derivative_pnl"}
    - {target: effective_price, formula: "combined/physical"}
    - {target: sensitivity_one, formula: "residual*1"}
    - {target: x, algorithm: "Preços inteiros de 12 até 28, inclusive."}
    - {target: curve_physical, formula: "physical*x"}
    - {target: curve_combined, formula: "physical*x+hedged_qty*(k-x)"}
    - {target: curve_full, formula: "physical*k"}
visualization:
  kind: cartesian
  x_axis: {label: "Preço na colheita", unit: "BRL/kg", domain: [12, 28], scale: linear}
  y_axis: {label: "Receita bruta na colheita", unit: "BRL", domain: [0, 30000], scale: linear}
  series:
    - {variable: curve_physical, label: "Sem hedge — venda física", color_token: slate, line: dashed}
    - {variable: curve_combined, label: "Com hedge escolhido", color_token: blue, line: solid}
    - {variable: curve_full, label: "Referência: hedge de 100%", color_token: green, line: dotted}
  highlights:
    - "Linha vertical no spot_T e marcadores na receita física e combinada; referências fixas de k=20 e receita de R$ 20.000. A receita combinada cruza o ponto (20,20000) para toda quantidade protegida."
    - "Se hedged_qty=0, curvas física e combinada coincidem: enfatizar a curva escolhida e informar coincidência. Se hedged_qty=1000, mesma convenção para curva combinada e referência de 100%; não desenhar pontos deslocados que implicariam preços diferentes."
  layout: "Gráfico principal com controles e resultados; abaixo, conta assinada 'receita física + acerto do derivativo = receita combinada', com R$ de cada componente. Indicador visual/textual do hedge_pct e da posição residual: inferior a 100% = exposição comprada remanescente; igual a 100% = sensibilidade a este preço zero nas premissas; superior a 100% = exposição vendida residual. Não chamar receita de lucro. Mobile empilha controles e gráficos com legenda persistente."
outputs:
  - {id: hedge-pct, variable: hedge_pct, label: "Quantidade coberta", unit: "%", decimals: 0}
  - {id: notional, variable: notional_k, label: "Nocional ao preço contratado", unit: "BRL", decimals: 2}
  - {id: residual, variable: residual, label: "Exposição residual com sinal", unit: "kg", decimals: 0}
  - {id: physical, variable: physical_revenue, label: "Receita da venda física", unit: "BRL", decimals: 2}
  - {id: derivative, variable: derivative_pnl, label: "Acerto financeiro do derivativo", unit: "BRL", decimals: 2}
  - {id: combined, variable: combined, label: "Receita combinada", unit: "BRL", decimals: 2, emphasis: true}
  - {id: effective, variable: effective_price, label: "Receita efetiva por kg produzido", unit: "BRL/kg", decimals: 2}
  - {id: sensitivity, variable: sensitivity_one, label: "Variação da receita se preço subir R$ 1/kg", unit: "BRL", decimals: 2}
behavior:
  update: "Recalcular sempre a mesma colheita de 1.000 kg e o mesmo preço contratado. Não realizar novos negócios ao mover preço nem acumular pagamentos. A quantidade vendida no derivativo é inserida em módulo; sua contribuição tem sinal de venda. Mostrar zeros e sinais reais, sem confundir nocional com receita nem com quantia paga. Se hedged_qty>1000, indicar brevemente que a proteção em excesso inverte o sinal da exposição residual."
  reset: true
  invalid_input: "spot_T deve ser inteiro de 12 a 28; hedged_qty deve estar entre 0 e 1500 em lotes pedagógicos de 100 kg. Rejeitar entrada ausente, fora de domínio ou passo inválido, preservando o último cenário válido."
  persistence: false
experiments:
  - action: "Defina hedged_qty=1000. Alterne o preço entre R$ 12 e R$ 28."
    question: "O produtor deixou de ter resultado no derivativo?"
    expected_insight: "Não. O acerto contratual varia em sentido oposto à venda física. A receita combinada fica sempre em R$ 20.000."
  - action: "Defina hedged_qty=500 e mova o preço de R$ 20 para R$ 18."
    question: "Quanto da exposição continua sendo afetado pelo preço?"
    expected_insight: "500 kg permanecem economicamente comprados; a receita combinada cai R$ 1.000, de R$ 20.000 para R$ 19.000."
  - action: "Defina hedged_qty=1500 e eleve preço de R$ 20 para R$ 24."
    question: "Por que a receita combinada cai apesar da alta do café?"
    expected_insight: "A venda derivativa excede a quantidade física em 500 kg. A exposição residual é −500 kg e a alta reduz a receita combinada em R$ 2.000."
fallback:
  description: "Produção 1.000 kg, hedge de 800 kg vendidos a R$ 20, preço final R$ 15. Venda física R$ 15.000, acerto derivativo +R$ 4.000, receita combinada R$ 19.000, ou R$ 19/kg produzido. Restam 200 kg de exposição comprada. Com hedge de 1.000 kg a receita seria R$ 20.000 para qualquer preço nesse modelo."
  default_inputs: {spot_T: 15, hedged_qty: 800}
  default_outputs: {hedge_pct: 80, notional_k: 16000, residual: 200, physical_revenue: 15000, derivative_pnl: 4000, combined: 19000, effective_price: 19, sensitivity_one: 200}
  alternative_text: "A linha de receita sem hedge cresce com o preço. A linha com hedge parcial cresce menos; com hedge de 100% é horizontal. Acima de 100%, a inclinação torna-se negativa."
validation:
  numerical_cases:
    - {name: baseline, inputs: {spot_T: 15, hedged_qty: 800}, expected: {hedge_pct: 80, notional_k: 16000, residual: 200, physical_revenue: 15000, derivative_pnl: 4000, combined: 19000, effective_price: 19, sensitivity_one: 200}, tolerance: 0.000001}
    - {name: no_hedge, inputs: {spot_T: 12, hedged_qty: 0}, expected: {hedge_pct: 0, residual: 1000, derivative_pnl: 0, combined: 12000, effective_price: 12}, tolerance: 0.000001}
    - {name: full_low, inputs: {spot_T: 12, hedged_qty: 1000}, expected: {physical_revenue: 12000, derivative_pnl: 8000, combined: 20000, residual: 0}, tolerance: 0.000001}
    - {name: full_high, inputs: {spot_T: 28, hedged_qty: 1000}, expected: {physical_revenue: 28000, derivative_pnl: -8000, combined: 20000, effective_price: 20}, tolerance: 0.000001}
    - {name: half_hedge, inputs: {spot_T: 18, hedged_qty: 500}, expected: {derivative_pnl: 1000, combined: 19000, residual: 500}, tolerance: 0.000001}
    - {name: over_hedge, inputs: {spot_T: 24, hedged_qty: 1500}, expected: {hedge_pct: 150, notional_k: 30000, residual: -500, derivative_pnl: -6000, combined: 18000, sensitivity_one: -500}, tolerance: 0.000001}
    - {name: at_contract_price, inputs: {spot_T: 20, hedged_qty: 1500}, expected: {derivative_pnl: 0, combined: 20000, effective_price: 20}, tolerance: 0.000001}
  invariants:
    - "combined=physical_revenue+derivative_pnl=hedged_qty*k+residual*spot_T."
    - "Uma alta de R$ 1/kg muda combined em residual BRL, nos cenários válidos. Com hedged_qty=1000, combined=20000 para qualquer spot_T."
    - "spot_T=20 implica derivative_pnl=0 e combined=20000 para toda hedged_qty."
    - "Todas as curvas de receita estão no domínio do eixo; resultado do derivativo pode ser negativo, sem significar perda na receita combinada total."
  interactions:
    - "Mover cada controle isoladamente. O preço não altera nocional, quantidade coberta ou sensibilidade residual."
    - "Testar 0%, 100%, 150%, curvas coincidentes e estados de resultado contratual zero. Rotular a receita e o resultado com sinais."
    - "Restaurar retorna ao hedge parcial e preço R$ 15; valores e explicações acessíveis sem hover."
```

Por outro lado, uma indústria que precisa comprar café tem uma exposição econômica à alta do preço. Um contrato de compra futura pode compensar o encarecimento da compra física.

O hedge de 100% acima neutraliza a variação de receita apenas nas hipóteses apresentadas. Se a colheita for menor, se o preço local diferir da referência contratual ou se as datas não coincidirem, parte do risco permanecerá. A proteção também pode criar necessidades de caixa antes do recebimento da venda física. Voltaremos à margem na Aula 10.

### Especulação e arbitragem

Um participante sem café para vender ou comprar também pode negociar um derivativo para assumir exposição à variação esperada do preço. Essa é a **especulação**: aceitar deliberadamente risco de mercado para buscar resultado com os movimentos da referência. É possível ter especuladores nas duas pontas, com expectativas ou horizontes diferentes.

A **arbitragem** busca explorar inconsistências de preços entre instrumentos economicamente equivalentes ou entre combinações que reproduzem os mesmos fluxos. Em seu sentido estrito, uma estrutura sem aporte líquido inicial que não pode perder nos cenários considerados e pode produzir ganho em pelo menos um cenário de probabilidade positiva caracteriza uma arbitragem, sob as hipóteses do modelo. Se dois contratos com exatamente os mesmos direitos e fluxos puderem ser comprados e vendidos simultaneamente a preços diferentes, a diferença é uma candidata a arbitragem. Na prática, custos, disponibilidade para negociar as duas pontas, crédito e financiamento podem impedir que o ganho seja realizável ou livre de risco.

O mesmo instrumento pode servir às três motivações. A função econômica depende do contexto da carteira, não do código do produto.

## 5. Termos e futuros — Obrigações simétricas

Um **contrato a termo** (*forward*) estabelece condições para uma compra, venda ou acerto futuro de uma determinada referência. Tipicamente, é contratado no mercado de balcão, com condições negociadas entre as partes.

Um **contrato futuro** (*futures*) é da mesma família econômica de exposição linear, mas tem especificações padronizadas de negociação em bolsa e procedimentos próprios de compensação, garantias e ajustes financeiros. Essas diferenças importam muito para o fluxo de caixa e serão o tema central da Aula 08.

Em um termo linear com liquidação pela referência final, preço contratado $K$ em reais por unidade, quantidade $Q$ e preço final $S_T$:

$$
\text{Resultado comprado}=Q(S_T-K)
$$

$$
\text{Resultado vendido}=Q(K-S_T)
$$

Em um termo de US$ 10.000 com taxa contratada de R$ 5,00/USD, a compra ganha R$ 2.000 se o dólar acabar a R$ 5,20, enquanto a venda perde essa quantia. A R$ 4,80, as posições trocam de resultado. A linearidade aparece na inclinação constante: para cada R$ 0,01/USD de variação, o resultado do comprador muda R$ 100.

Em um contrato com entrega física, em vez de um acerto isolado da diferença, entregam-se os ativos e o valor contratado conforme as regras. A expressão acima representa a vantagem ou desvantagem econômica em relação à referência final. Para futuros, a variação total de preço pode ser distribuída em ajustes ao longo da vida do contrato. Não confunda esse resultado acumulado com um único pagamento no vencimento.

## 6. Opções — O valor econômico de poder escolher

Imagine uma indústria que pode precisar de matéria-prima no próximo mês, mas ainda não sabe se receberá um novo pedido de cliente. Um compromisso obrigatório de compra pode deixá-la com uma exposição que não deseja se o pedido não se concretizar.

Ao comprar uma **opção**, adquire-se um direito, sem a obrigação de exercê-lo. Em contrapartida, o vendedor da opção (*lançador*) assume uma obrigação condicional de cumprir o contrato quando houver exercício conforme suas regras. O titular paga um preço pelo contrato, chamado **prêmio** (*premium*).

As duas opções básicas são:

- **Call (opção de compra):** direito de comprar a referência pelo preço de exercício.
- **Put (opção de venda):** direito de vender a referência pelo preço de exercício.

O preço de exercício (*strike*) é $K$. Uma opção de estilo europeu pode ser exercida no vencimento; outras, como as americanas, admitem exercício antecipado conforme suas regras. Usaremos opções europeias simples, avaliadas no vencimento, com liquidação financeira, para não confundir direito contratual, operação física e resultado.

### Payoff e P&L não são a mesma coisa

Considere uma call sobre 100 ações, com strike de R$ 50 e prêmio de R$ 3 por ação.

Se o preço no vencimento for R$ 60, a opção tem benefício de R$ 10 por ação. Mas quem pagou R$ 3 para adquirí-la tem lucro bruto de R$ 7 por ação: R$ 700. Se o preço acabar a R$ 45, não há benefício em comprar por R$ 50 — a opção não tem valor de exercício, e o comprador perde o prêmio de R$ 300.

Para uma put com os mesmos strike e prêmio, a lógica é invertida. Um preço final de R$ 40 gera R$ 10 por ação de valor de exercício e lucro bruto de R$ 700 para o titular. Se o preço acabar a R$ 55, o valor de exercício é zero e o prejuízo do titular é R$ 300.

Para uma unidade da referência, com prêmio $p$ pago por unidade e preços em R$/unidade, os payoffs do titular na data final são:

$$
C_T=\max(S_T-K,0),\qquad P_T=\max(K-S_T,0)
$$

O P&L bruto do titular por unidade é $C_T-p$ ou $P_T-p$, respectivamente, ignorando valor do dinheiro no tempo e custos. Para o lançador, os sinais se invertem, pois ele recebe o prêmio e deve cumprir a liquidação.

Uma opção pode terminar com valor de exercício positivo (*in the money*) e, ainda assim, gerar prejuízo ao comprador se esse valor não superar o prêmio. O ponto de equilíbrio econômico do titular no vencimento é $K+p$ para call e $K-p$ para put, no modelo.

```aqf-widget
schema_version: "1.0"
id: option-payoff
type: interactive-chart
title: "Call e put: do direito ao resultado"
learning_objective: "Ler payoffs assimétricos e distinguir valor de exercício, prêmio, posição e P&L no vencimento."
instruction: "Experimente call e put, titular e lançador, diferentes prêmios e preços finais. Observe em que região há exercício economicamente vantajoso e onde o P&L fica positivo."
data:
  kind: hypothetical
  underlying: "Ação fictícia"
  strike_BRL: 50
  reference_quantity_shares: 100
assumptions:
  - "Opção europeia simples, quantidade equivalente a 100 ações e liquidação financeira pelo valor positivo de exercício no vencimento. Strike fixo de R$ 50 por ação. Prêmio inicial é escolhido como dado do cenário, não calculado por modelo de precificação."
  - "Exposição isolada à opção, sem posição no ativo subjacente e sem taxas, juros sobre o prêmio, proventos, custos de fechamento ou riscos de contraparte; não há exercício antecipado. A faixa de preços é pedagógica e não demonstra todo o risco possível."
inputs:
  - id: option_type
    label: "Tipo de opção"
    unit: "categoria"
    type: select
    options:
      - {id: call, label: "Call — direito de compra"}
      - {id: put, label: "Put — direito de venda"}
    default: call
  - id: side
    label: "Seu lado"
    unit: "categoria"
    type: select
    options:
      - {id: holder, label: "Titular (comprador)"}
      - {id: writer, label: "Lançador (vendedor)"}
    default: holder
  - {id: premium, label: "Prêmio contratado por ação", unit: "BRL/ação", type: slider, min: 1, max: 5, step: 0.5, default: 3}
  - {id: spot_T, label: "Preço da ação no vencimento", unit: "BRL/ação", type: slider, min: 30, max: 70, step: 1, default: 60}
model:
  definitions:
    - {symbol: option_type, unit: "categoria", meaning: "call ou put"}
    - {symbol: side, unit: "categoria", meaning: "holder ou writer"}
    - {symbol: premium, unit: "BRL/ação", meaning: "Preço pago pelo titular ao lançador na contratação"}
    - {symbol: spot_T, unit: "BRL/ação", meaning: "Preço final da referência"}
    - {symbol: k, unit: "BRL/ação", meaning: "Preço de exercício"}
    - {symbol: q, unit: "ações", meaning: "Quantidade de referência"}
    - {symbol: sign, unit: "dimensionless", meaning: "+1 para titular e -1 para lançador"}
    - {symbol: intrinsic, unit: "BRL/ação", meaning: "Valor de exercício da opção no vencimento, não negativo"}
    - {symbol: gross_payoff, unit: "BRL", meaning: "Acerto final da opção para o lado escolhido, com sinal"}
    - {symbol: premium_flow, unit: "BRL", meaning: "Fluxo financeiro inicial do prêmio, negativo para comprador"}
    - {symbol: pnl, unit: "BRL", meaning: "Resultado bruto até o vencimento para o lado escolhido"}
    - {symbol: counterparty_pnl, unit: "BRL", meaning: "Resultado bruto do lado oposto do mesmo contrato"}
    - {symbol: break_even, unit: "BRL/ação", meaning: "Preço que resulta em P&L zero nesse modelo"}
    - {symbol: x, unit: "BRL/ação", meaning: "Preço final da referência para cada ponto do gráfico"}
    - {symbol: curve_intrinsic, unit: "BRL/ação", meaning: "Valor de exercício não negativo no preço x"}
    - {symbol: curve_payoff, unit: "BRL", meaning: "Acerto financeiro antes do prêmio no preço x, lado escolhido"}
    - {symbol: curve_pnl, unit: "BRL", meaning: "Resultado total no preço x, lado escolhido"}
  expressions:
    - {target: k, formula: "50"}
    - {target: q, formula: "100"}
    - {target: sign, algorithm: "Se side=holder, +1; se side=writer, -1."}
    - {target: intrinsic, algorithm: "Se option_type=call, max(spot_T-k,0); se option_type=put, max(k-spot_T,0)."}
    - {target: gross_payoff, formula: "sign*q*intrinsic"}
    - {target: premium_flow, formula: "-sign*q*premium"}
    - {target: pnl, formula: "gross_payoff+premium_flow"}
    - {target: counterparty_pnl, formula: "-pnl"}
    - {target: break_even, algorithm: "Se call, k+premium; se put, k-premium."}
    - {target: x, algorithm: "Todos os preços inteiros de 30 a 70 inclusivos mais break_even, se ainda não estiver na lista; ordenar. Incluir k, que já é inteiro."}
    - {target: curve_intrinsic, algorithm: "Para cada x, usar max(x-k,0) na call, max(k-x,0) na put."}
    - {target: curve_payoff, formula: "sign*q*curve_intrinsic"}
    - {target: curve_pnl, formula: "curve_payoff+premium_flow"}
visualization:
  kind: cartesian
  x_axis: {label: "Preço final da ação", unit: "BRL/ação", domain: [30, 70], scale: linear}
  y_axis: {label: "Valor financeiro do contrato", unit: "BRL", domain: [-2500, 2500], scale: linear}
  series:
    - {variable: curve_payoff, label: "Acerto no vencimento (antes do prêmio)", color_token: slate, line: dashed}
    - {variable: curve_pnl, label: "P&L incluindo prêmio", color_token: blue, line: solid}
  highlights:
    - "Linha y=0, linha vertical em k=50 com rótulo 'Strike' e em break_even com rótulo 'Ponto de equilíbrio do P&L'. Assinalar a mudança de inclinação no strike. Não suavizar o ângulo."
    - "Marcar spot_T por linha vertical e pontos brutos e líquidos com rótulos monetários. Se o preço coincide com strike ou break-even, separar rótulos por linha/callout, não alterar suas coordenadas."
    - "Identificar por texto se a opção tem valor de exercício positivo (intrinsic>0, in the money), se está no strike (at the money) ou fora da região de exercício vantajoso (out of the money). Não equiparar in the money a lucro e não implicar regra operacional de exercício automático."
  layout: "Gráfico em destaque, dois controles de seleção e dois sliders; abaixo, conta assinada 'fluxo inicial do prêmio + acerto no vencimento = P&L'. Exibir valor de exercício por ação, quantidade fixa e resultado da contraparte em nota comparativa. Usar legendas e distinções por traço; mesma escala gráfica em todos os tipos e lados para comparar inclinações. Mobile mantém gráfico legível e métricas empilhadas."
outputs:
  - {id: intrinsic, variable: intrinsic, label: "Valor de exercício por ação", unit: "BRL/ação", decimals: 2}
  - {id: premium, variable: premium_flow, label: "Fluxo inicial do prêmio", unit: "BRL", decimals: 2}
  - {id: payoff, variable: gross_payoff, label: "Acerto no vencimento", unit: "BRL", decimals: 2}
  - {id: pnl, variable: pnl, label: "P&L total do lado escolhido", unit: "BRL", decimals: 2, emphasis: true}
  - {id: opposing, variable: counterparty_pnl, label: "P&L da contraparte", unit: "BRL", decimals: 2}
  - {id: break-even, variable: break_even, label: "Preço de equilíbrio no vencimento", unit: "BRL/ação", decimals: 2}
behavior:
  update: "Recalcular payoff, fluxos, P&L e curvas para o cenário selecionado. Não precificar a opção hoje nem supor que o prêmio é recalculado pela mudança do preço final; são hipóteses independentes de contratação e vencimento. Trocar lado inverte fluxo do prêmio, gross_payoff e pnl, mas não intrinsic, strike nem break_even. Mostrar categoria de moneyness apenas conforme intrinsic e spot_T em relação ao strike; em spot_T=k usar at the money e valor de exercício zero. Formatar sinais, sem contabilizar prêmio duas vezes. Sem animação que arredonde a quebra da curva."
  reset: true
  invalid_input: "Aceitar apenas call/put, holder/writer, prêmio entre 1 e 5 em passos de 0,50 e spot_T inteiro entre 30 e 70. Valores inválidos sinalizados localmente; preservar último estado válido."
  persistence: false
experiments:
  - action: "Titular de call, prêmio R$ 3. Mova spot_T para R$ 51."
    question: "Existe benefício de exercício? Existe lucro total?"
    expected_insight: "Sim, R$ 100 de valor de exercício total; não, P&L −R$ 200 depois do prêmio."
  - action: "Mova spot_T de R$ 45 para R$ 30 na mesma call comprada."
    question: "Por que a perda não continua aumentando?"
    expected_insight: "A call não tem valor de exercício nessa região. A perda de preço do titular continua limitada ao prêmio de R$ 300 no modelo."
  - action: "Escolha put, titular, prêmio R$ 3 e preço final R$ 40."
    question: "Como a assimetria mudou?"
    expected_insight: "Queda de preço beneficia a put: valor de exercício R$ 1.000, P&L +R$ 700, ponto de equilíbrio a R$ 47."
  - action: "Troque para lançador da mesma put."
    question: "Qual efeito de assumir a outra ponta?"
    expected_insight: "O prêmio é recebido, mas a obrigação financeira no vencimento é −R$ 1.000; P&L −R$ 700."
fallback:
  description: "Call sobre 100 ações, strike R$ 50, prêmio R$ 3, titular, preço final R$ 60. Valor de exercício R$ 10/ação e acerto +R$ 1.000. Prêmio inicial −R$ 300, P&L +R$ 700, preço de equilíbrio R$ 53. A contraparte tem P&L −R$ 700. A call comprada tem valor de exercício zero abaixo do strike; P&L nessas condições é −R$ 300."
  default_inputs: {option_type: call, side: holder, premium: 3, spot_T: 60}
  default_outputs: {intrinsic: 10, sign: 1, gross_payoff: 1000, premium_flow: -300, pnl: 700, counterparty_pnl: -700, break_even: 53}
  alternative_text: "A call titular tem payoff zero até o strike e cresce acima dele; o P&L desloca o payoff pelo prêmio pago. A put titular cresce quando o preço cai abaixo do strike. O lançador tem os sinais opostos."
validation:
  numerical_cases:
    - {name: call_holder, inputs: {option_type: call, side: holder, premium: 3, spot_T: 60}, expected: {intrinsic: 10, gross_payoff: 1000, premium_flow: -300, pnl: 700, break_even: 53}, tolerance: 0.000001}
    - {name: in_money_loss, inputs: {option_type: call, side: holder, premium: 3, spot_T: 51}, expected: {intrinsic: 1, gross_payoff: 100, pnl: -200, counterparty_pnl: 200}, tolerance: 0.000001}
    - {name: call_out_money, inputs: {option_type: call, side: holder, premium: 3, spot_T: 30}, expected: {intrinsic: 0, gross_payoff: 0, premium_flow: -300, pnl: -300}, tolerance: 0.000001}
    - {name: call_breakeven, inputs: {option_type: call, side: holder, premium: 3, spot_T: 53}, expected: {intrinsic: 3, gross_payoff: 300, pnl: 0, break_even: 53}, tolerance: 0.000001}
    - {name: call_writer, inputs: {option_type: call, side: writer, premium: 1, spot_T: 70}, expected: {intrinsic: 20, gross_payoff: -2000, premium_flow: 100, pnl: -1900, break_even: 51}, tolerance: 0.000001}
    - {name: put_holder, inputs: {option_type: put, side: holder, premium: 3, spot_T: 40}, expected: {intrinsic: 10, gross_payoff: 1000, premium_flow: -300, pnl: 700, break_even: 47}, tolerance: 0.000001}
    - {name: put_writer, inputs: {option_type: put, side: writer, premium: 3, spot_T: 40}, expected: {intrinsic: 10, gross_payoff: -1000, premium_flow: 300, pnl: -700, break_even: 47}, tolerance: 0.000001}
    - {name: at_strike, inputs: {option_type: put, side: writer, premium: 5, spot_T: 50}, expected: {intrinsic: 0, gross_payoff: 0, premium_flow: 500, pnl: 500, break_even: 45}, tolerance: 0.000001}
    - {name: put_breakeven, inputs: {option_type: put, side: holder, premium: 5, spot_T: 45}, expected: {intrinsic: 5, gross_payoff: 500, pnl: 0, break_even: 45}, tolerance: 0.000001}
    - {name: fractional_premium, inputs: {option_type: call, side: holder, premium: 2.5, spot_T: 52}, expected: {intrinsic: 2, gross_payoff: 200, premium_flow: -250, pnl: -50, break_even: 52.5}, tolerance: 0.000001}
  invariants:
    - "intrinsic>=0; pnl=gross_payoff+premium_flow; pnl+counterparty_pnl=0."
    - "Em todos os cenários, alterar side não muda intrinsic nem break_even; inverte exatamente payoff, prêmio e P&L."
    - "Titular: pnl>=-q*premium; lançador: pnl<=q*premium dentro e fora do domínio de preços, para estes contratos simples e hipóteses."
    - "No strike intrinsic=0; no break_even a curva de P&L cruza zero, incluindo preços fracionários."
    - "Curvas dentro dos eixos para todo controle disponível; preço de equilíbrio sempre visível. Não confundir limite do gráfico com limite teórico de risco."
  interactions:
    - "Testar put/call, titular/lançador independentemente, preço final no strike, no break-even e nas regiões de valor de exercício zero."
    - "Em break_even fracionário, mostrar o marcador a coordenada correta, mesmo que o slider de preço use reais inteiros."
    - "Em strike ou break-even coincidente com preço escolhido, não sobrepor rótulos. Restaurar retorna à call titular, prêmio 3, preço final 60."
```

> **Intuição** — Em um contrato linear, o tamanho do efeito financeiro por variação de preço é constante. Na opção, pode haver uma região em que não existe valor de exercício e outra em que ele cresce com a variação favorável. O prêmio é o preço pago por essa assimetria.

No caso simples de compra isolada de uma opção, a perda do titular no vencimento está limitada ao prêmio, sem considerar outros custos. Já o lançador de uma call isolada, sem proteção, pode ter perdas de preço teoricamente ilimitadas se a referência não tiver limite superior. Para a put sobre uma ação cujo preço não pode ficar negativo, há um limite inferior de preço, mas as perdas possíveis do lançador podem ser muito superiores ao prêmio recebido.

Outra forma de hedge ilustra a vantagem da assimetria: quem compra 100 ações a R$ 50 e paga R$ 3 por ação por uma put de strike R$ 50 protege a queda abaixo desse nível. Se o preço final for R$ 40, o resultado combinado será −R$ 300 (−R$ 1.000 nas ações e +R$ 700 na put). Se for R$ 60, será +R$ 700 (+R$ 1.000 nas ações e −R$ 300 na put). Diferentemente do termo que trava um preço, essa proteção preserva a alta, descontado o prêmio, nas hipóteses apresentadas.

Antes do vencimento, o prêmio negociável de uma opção não é apenas o valor de exercício calculado com o preço de mercado atual. O tempo restante, a possibilidade de o preço se mover, os juros e outros fatores influenciam sua avaliação. A figura do widget é uma função de resultado **no vencimento**, não um gráfico de preço da opção hoje.

## 7. Swaps — Trocar uma forma de exposição por outra

Agora, imagine uma empresa endividada em R$ 100.000, com juros que variam conforme uma taxa de referência. Sua atividade econômica é previsível, mas seu custo de financiamento pode mudar significativamente.

Ela pode negociar um **swap**, contrato em que duas partes trocam fluxos financeiros segundo critérios acordados. Um swap de juros comum troca uma remuneração prefixada por outra variável calculada sobre um nocional. Não é necessário transferir entre elas o principal nocional nesse tipo de swap na mesma moeda.

Suponha que a empresa tenha uma dívida remunerada pela mesma taxa variável que o swap recebe. No swap, ela paga uma taxa fixa de 10% ao ano e recebe a variável, sobre o mesmo nocional de R$ 100.000.

Se a taxa variável em um período anual for 13%:

| Fluxo de juros da empresa | Valor |
|---|---:|
| Pagamento da dívida variável | −R$ 13.000 |
| Recebimento da perna variável do swap | +R$ 13.000 |
| Pagamento da perna fixa do swap | −R$ 10.000 |
| Fluxo combinado de juros | −R$ 10.000 |

Se a taxa do período for 8%, a dívida custa R$ 8.000 e o swap então gera um pagamento líquido de R$ 2.000, mantendo o custo combinado de R$ 10.000.

A dívida original permanece existente. O contrato transforma economicamente sua exposição ao indexador variável em uma remuneração fixa no modelo. Se o financiamento tivesse também um spread contratado ou outra base de cálculo, esse componente não seria eliminado pelo swap descrito.

```aqf-widget
schema_version: "1.0"
id: interest-rate-swap
type: financial-simulator
title: "Swap de juros — da taxa variável à fixa"
learning_objective: "Reconciliar as pernas fixa e variável de um swap, os acertos periódicos e a transformação do custo de uma dívida indexada."
instruction: "Altere o nocional comum e as taxas variáveis em cada um dos dois anos. Veja os pagamentos da dívida, o fluxo líquido do swap e o custo de juros combinado."
data:
  kind: hypothetical
  fixed_rate_pct_per_year: 10
  periods_years: [1, 2]
assumptions:
  - "Dívida e swap na mesma moeda (BRL), principal igual e constante, dois períodos anuais de duração exata de um ano; taxas efetivas anuais já apuradas em cada período. Pagamento simples dentro de cada período, sem capitalizar juros entre anos."
  - "No swap a empresa paga fixo de 10% e recebe a mesma taxa variável da dívida; cada diferença é liquidada financeiramente ao fim de seu período. Nocional é referência de cálculo, não um desembolso nem uma troca de principal do swap."
  - "Sem amortização intermediária, spread adicional, custo de contratação, desconto temporal, crédito, garantias ou impostos. Não se avalia o preço justo nem o valor de mercado do swap. Principal da dívida é devido conforme seu próprio contrato; o painel inclui somente juros e acertos do swap."
inputs:
  - {id: notional, label: "Principal da dívida e nocional do swap", type: slider, unit: "BRL", min: 50000, max: 200000, step: 50000, default: 100000}
  - {id: rate1, label: "Taxa variável apurada — ano 1", type: slider, unit: "% a.a.", min: 6, max: 14, step: 1, default: 8}
  - {id: rate2, label: "Taxa variável apurada — ano 2", type: slider, unit: "% a.a.", min: 6, max: 14, step: 1, default: 13}
model:
  definitions:
    - {symbol: notional, unit: "BRL", meaning: "Principal constante da dívida e referência do swap"}
    - {symbol: rate1, unit: "% a.a.", meaning: "Taxa variável do primeiro período"}
    - {symbol: rate2, unit: "% a.a.", meaning: "Taxa variável do segundo período"}
    - {symbol: fixed_rate, unit: "% a.a.", meaning: "Taxa fixa contratada"}
    - {symbol: fixed_flow, unit: "BRL/ano", meaning: "Fluxo pago pela empresa na perna fixa, negativo"}
    - {symbol: float1, unit: "BRL", meaning: "Fluxo recebido da perna variável no ano 1"}
    - {symbol: float2, unit: "BRL", meaning: "Fluxo recebido da perna variável no ano 2"}
    - {symbol: loan1, unit: "BRL", meaning: "Pagamento dos juros da dívida no ano 1, negativo"}
    - {symbol: loan2, unit: "BRL", meaning: "Pagamento dos juros da dívida no ano 2, negativo"}
    - {symbol: swap1, unit: "BRL", meaning: "Acerto líquido do swap no ano 1, perspectiva da empresa"}
    - {symbol: swap2, unit: "BRL", meaning: "Acerto líquido do swap no ano 2, perspectiva da empresa"}
    - {symbol: combined1, unit: "BRL", meaning: "Fluxo líquido de juros e swap no ano 1"}
    - {symbol: combined2, unit: "BRL", meaning: "Fluxo líquido de juros e swap no ano 2"}
    - {symbol: loan_total, unit: "BRL", meaning: "Soma nominal de pagamentos de juros da dívida"}
    - {symbol: swap_total, unit: "BRL", meaning: "Soma nominal dos acertos do swap, não seu valor presente"}
    - {symbol: combined_total, unit: "BRL", meaning: "Soma nominal dos dois fluxos combinados"}
  expressions:
    - {target: fixed_rate, formula: "10"}
    - {target: fixed_flow, formula: "-notional*fixed_rate/100"}
    - {target: float1, formula: "notional*rate1/100"}
    - {target: float2, formula: "notional*rate2/100"}
    - {target: loan1, formula: "-float1"}
    - {target: loan2, formula: "-float2"}
    - {target: swap1, formula: "float1+fixed_flow"}
    - {target: swap2, formula: "float2+fixed_flow"}
    - {target: combined1, formula: "loan1+swap1"}
    - {target: combined2, formula: "loan2+swap2"}
    - {target: loan_total, formula: "loan1+loan2"}
    - {target: swap_total, formula: "swap1+swap2"}
    - {target: combined_total, formula: "combined1+combined2"}
visualization:
  kind: swap-cashflow
  layout: "Cartão superior de mecânica com dois nós 'Empresa' e 'Contraparte do swap'; duas setas paralelas: Empresa → Contraparte, 'paga 10% a.a. sobre o nocional'; Contraparte → Empresa, 'recebe taxa variável apurada'. Rótulos e setas sem sobreposição; explicitar que o acerto efetivo é a diferença, sem troca de principal. Abaixo, dois cartões anuais iguais em desktop e empilhados no mobile. Em cada ano, tabela de juros da dívida, perna variável recebida, perna fixa paga, swap líquido e fluxo combinado, com sinais e unidades. Gráfico divergente agrupado por ano com três séries loanN, swapN e combinedN (total agregado do ano identificado visualmente, não uma terceira obrigação), eixo comum fixo de -30000 a +10000 BRL e baseline zero. Exibir cada contribuição com rótulo numérico, fluxo zero como zero. Mostrar ao final soma nominal dos acertos do swap e dos juros combinados, não chamar de preço justo do swap. Duração de cada período visível. Alternativa textual usa tabela e conta loanN+swapN=combinedN."
outputs:
  - {id: fixed-flow, variable: fixed_flow, label: "Perna fixa paga por ano", unit: "BRL", decimals: 2}
  - {id: loan1, variable: loan1, label: "Juros da dívida — ano 1", unit: "BRL", decimals: 2}
  - {id: swap1, variable: swap1, label: "Acerto do swap — ano 1", unit: "BRL", decimals: 2}
  - {id: combined1, variable: combined1, label: "Fluxo combinado — ano 1", unit: "BRL", decimals: 2, emphasis: true}
  - {id: loan2, variable: loan2, label: "Juros da dívida — ano 2", unit: "BRL", decimals: 2}
  - {id: swap2, variable: swap2, label: "Acerto do swap — ano 2", unit: "BRL", decimals: 2}
  - {id: combined2, variable: combined2, label: "Fluxo combinado — ano 2", unit: "BRL", decimals: 2, emphasis: true}
  - {id: loan-total, variable: loan_total, label: "Pagamentos nominais de juros nos dois anos", unit: "BRL", decimals: 2}
  - {id: swap-total, variable: swap_total, label: "Soma nominal dos acertos do swap", unit: "BRL", decimals: 2}
  - {id: combined-total, variable: combined_total, label: "Soma nominal dos fluxos combinados", unit: "BRL", decimals: 2}
behavior:
  update: "Recalcular dois períodos independentes sempre com mesmo nocional e taxa fixa. Alterar rate1 não altera os fluxos do ano 2; alterar rate2 não altera os do ano 1. Nocional altera as magnitudes nas duas pernas e dívida. Acertos negativos são pagamentos da empresa; positivos são recebimentos. A soma de fluxos combinados não inclui devolução de principal, nem desconta fluxos a valor presente. Não acumular recebimentos a cada movimento de controle."
  reset: true
  invalid_input: "Nocional entre 50000 e 200000 em passos de 50000; taxas variáveis inteiras entre 6 e 14. Rejeitar entrada ausente ou fora do domínio e indicar erro sem sobrescrever último cenário válido."
  persistence: false
experiments:
  - action: "Com nocional de R$ 100.000, coloque as taxas dos dois anos em 14%."
    question: "Quanto a dívida paga e quanto o swap compensa ao longo de um ano?"
    expected_insight: "Dívida paga R$ 14.000, swap recebe R$ 4.000 líquidos; desembolso combinado de juros R$ 10.000 por ano."
  - action: "Coloque taxa do ano 1 em 6% e do ano 2 em 14%."
    question: "O swap precisa ganhar em ambos os períodos para cumprir seu objetivo de hedge?"
    expected_insight: "Não. Paga R$ 4.000 líquidos no primeiro, recebe R$ 4.000 no segundo; despesa combinada é R$ 10.000 em cada ano, nas hipóteses."
  - action: "Defina 10% nos dois anos."
    question: "Há pagamento de nocional ou acerto líquido do swap?"
    expected_insight: "Não. As pernas de juros se compensam em cada data; a dívida ainda paga R$ 10.000 de juros por ano sobre R$ 100.000."
fallback:
  description: "R$ 100.000 de nocional. Ano 1: taxa variável 8%; dívida −R$ 8.000, swap +R$ 8.000 variável −R$ 10.000 fixa = −R$ 2.000, combinado −R$ 10.000. Ano 2: taxa 13%; dívida −R$ 13.000, swap +R$ 13.000 −R$ 10.000 = +R$ 3.000, combinado −R$ 10.000. Acertos nominais do swap somam +R$ 1.000; juros combinados somam −R$ 20.000. Nenhum principal do swap é transferido."
  default_inputs: {notional: 100000, rate1: 8, rate2: 13}
  default_outputs: {fixed_rate: 10, fixed_flow: -10000, float1: 8000, float2: 13000, loan1: -8000, loan2: -13000, swap1: -2000, swap2: 3000, combined1: -10000, combined2: -10000, loan_total: -21000, swap_total: 1000, combined_total: -20000}
  alternative_text: "A empresa paga juros variáveis ao credor e, no swap, recebe a mesma componente variável e paga uma taxa fixa. O fluxo de juros combinado fica fixo sob as hipóteses de correspondência."
validation:
  numerical_cases:
    - {name: baseline, inputs: {notional: 100000, rate1: 8, rate2: 13}, expected: {fixed_flow: -10000, loan1: -8000, loan2: -13000, swap1: -2000, swap2: 3000, combined1: -10000, combined2: -10000, loan_total: -21000, swap_total: 1000, combined_total: -20000}, tolerance: 0.000001}
    - {name: high_both, inputs: {notional: 100000, rate1: 14, rate2: 14}, expected: {loan1: -14000, swap1: 4000, swap2: 4000, combined1: -10000, combined2: -10000, swap_total: 8000, combined_total: -20000}, tolerance: 0.000001}
    - {name: offset, inputs: {notional: 100000, rate1: 6, rate2: 14}, expected: {loan1: -6000, loan2: -14000, swap1: -4000, swap2: 4000, swap_total: 0, combined_total: -20000}, tolerance: 0.000001}
    - {name: identical_rates, inputs: {notional: 100000, rate1: 10, rate2: 10}, expected: {swap1: 0, swap2: 0, loan_total: -20000, swap_total: 0, combined_total: -20000}, tolerance: 0.000001}
    - {name: maximum_scale, inputs: {notional: 200000, rate1: 14, rate2: 6}, expected: {fixed_flow: -20000, loan1: -28000, loan2: -12000, swap1: 8000, swap2: -8000, combined1: -20000, combined2: -20000, combined_total: -40000}, tolerance: 0.000001}
    - {name: minimum_scale, inputs: {notional: 50000, rate1: 6, rate2: 6}, expected: {fixed_flow: -5000, loan1: -3000, swap1: -2000, swap_total: -4000, combined_total: -10000}, tolerance: 0.000001}
  invariants:
    - "loanN=-floatN, swapN=floatN+fixed_flow, combinedN=fixed_flow para N=1,2."
    - "combined_total=loan_total+swap_total=2*fixed_flow; alteração de rate1 não influencia fluxos de ano 2 e vice-versa."
    - "Acerto do swap positivo quando taxa variável supera 10%, negativo quando é menor, zero quando igual."
    - "Pagamentos periódicos e acertos dentro do domínio gráfico; somas nominais exibidas em métricas separadas, não no gráfico de fluxos anuais."
  interactions:
    - "Validar as duas direções do acerto financeiro, rótulos negativos/positivos e estado de taxa igual."
    - "As setas das pernas não sugerem que haja duas transferências efetivas quando o acerto é líquido nem trocas de principal."
    - "Restaurar retorna a 100000, 8% e 13%; os cartões anuais e a reconciliação exibem os mesmos valores."
```

Não há apenas swaps de juros: é possível trocar fluxos ligados a moedas, índices e outras referências. As regras variam com o contrato; alguns swaps cambiais, por exemplo, envolvem troca de principais. A ideia fundamental é a substituição de uma estrutura de fluxos por outra.

## 8. Um mapa dos derivativos e seus riscos

| Família | Direitos e obrigações | Característica econômica | Exemplo de motivação |
|---|---|---|---|
| Termo (*forward*) | Compromisso bilateral de termos futuros | Exposição linear simples; condições negociadas | Fixar preço de insumo ou moeda |
| Futuro (*futures*) | Compromisso padronizado | Exposição linear em contratos típicos; ajustes e compensação | Hedge ou exposição negociada em bolsa |
| Opção (*option*) | Direito do titular, obrigação condicional do lançador | Payoff não linear; prêmio | Limitar risco de uma exposição ou assumir cenário assimétrico |
| Swap | Troca contratada de fluxos | Depende da referência e regras de cada perna | Transformar pagamentos de juros ou moeda |

Em um derivativo pode existir exposição econômica material sem o desembolso de todo o nocional. Por exemplo, um contrato linear sobre R$ 100 mil de referência pode ganhar ou perder R$ 5 mil com uma variação de 5% do preço, mantendo as hipóteses de linearidade e escala. O fato de exigir um desembolso ou garantia inicial inferior ao nocional não reduz automaticamente essa sensibilidade.

A **alavancagem** relaciona a exposição econômica ao capital que a sustenta. Seus efeitos podem ampliar ganhos e perdas em relação a esse capital. O resultado do derivativo não é calculado simplesmente como uma porcentagem do valor depositado como garantia. O nocional também não é, por si só, medida suficiente de risco: o payoff, a posição, os fatores de mercado e a estrutura de fluxos importam.

Além da variação das referências, há risco de contraparte, liquidez, diferenças entre a referência contratual e a exposição que se pretende proteger, e necessidades de financiamento. A infraestrutura de compensação e garantias reduz ou administra determinados riscos, não elimina todos.

Quando um termo é contratado a condições de mercado, pode ter valor inicial próximo de zero, sem que sua exposição seja zero. Já a opção tipicamente tem um preço inicial (prêmio). Em posições lineares ou swaps, o valor de mercado antes da liquidação depende dos fluxos remanescentes avaliados nas condições correntes. Essa avaliação não é a mesma coisa que o resultado hipotético em um preço final arbitrário. Na próxima aula vamos trabalhar as convenções e a lógica de preço de futuros e termos.

> **Quant Perspective** — Ao integrar um derivativo a um sistema de negociação, perguntar apenas "qual preço e quantidade?" não basta. O cadastro precisa identificar referência, multiplicador, vencimento, regras de exercício quando aplicável, moeda de liquidação e perfil de fluxos. O cálculo de posição, P&L e risco depende dessa semântica. Modelar uma opção como uma ação, ou tratar o nocional de um swap como dinheiro pago na contratação, produz erros de negócio mesmo que o código esteja matematicamente correto.

## 9. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "Derivativo é necessariamente um ativo que será entregue." | A operação nasce de um contrato. Ele pode prever entrega, acerto financeiro ou fluxos periódicos. |
| "Meu hedge perdeu dinheiro, então não funcionou." | Avalie o resultado combinado com a exposição original e o objetivo de reduzir risco. |
| "O nocional é o que pago ou posso perder." | É uma referência de escala; desembolsos, valor de mercado e perdas possíveis dependem do contrato. |
| "Uma call in the money necessariamente deu lucro." | Valor de exercício positivo não garante que o ganho supere o prêmio e os custos. |
| "O preço de uma opção hoje é a sua curva de payoff final." | O valor antes do vencimento depende também das condições e dos fluxos futuros possíveis. |

## 10. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Analise os contratos pelos direitos, obrigações, fluxos e exposições. Considere os cenários hipotéticos sem custos, desconto temporal, impostos e risco de contraparte."
questions:
  - id: contract-versus-asset
    type: single-choice
    learning_objective: "Distinguir o instrumento derivativo de seu ativo ou fator de referência."
    prompt: "Uma mesa compra um contrato com liquidação financeira futura referenciado ao preço do ouro. O que comprou no negócio?"
    options:
      - {id: a, label: "Uma quantidade de ouro físico que já será necessariamente entregue à custódia."}
      - {id: b, label: "Um contrato cujo valor e acerto dependem do preço do ouro, conforme suas condições."}
      - {id: c, label: "Um direito a lucro certo, porque o ouro é o ativo de referência."}
    answer:
      correct_ids: [b]
      explanation: "O contrato usa ouro como referência, mas foi especificado com liquidação financeira. Não implica posse imediata do metal, nem garantia de lucro."
    feedback:
      correct: "Exato. Underlying e instrumento negociado não são sinônimos."
      incorrect: "Observe o objeto adquirido e as regras da liquidação."
  - id: partial-producer-hedge
    type: numeric
    learning_objective: "Combinar receita do ativo e resultado contratual de proteção parcial."
    prompt: "Um agricultor venderá 2.000 kg de um produto. Vendeu um termo financeiro sobre 1.500 kg a R$ 10/kg. Na data final, vende o produto no mercado físico a R$ 8/kg, exatamente a referência usada no termo. Qual a receita bruta combinada em reais?"
    answer:
      expected_value: 19000
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Receita física 2.000 × 8 = R$ 16.000. Derivativo vendido ganha 1.500 × (10 − 8) = R$ 3.000. Receita combinada R$ 19.000; 500 kg permanecem expostos à variação de preço."
    feedback:
      correct: "Correto. Some a venda física e o acerto financeiro da quantidade protegida."
      incorrect: "Aplique o hedge somente aos 1.500 kg contratados, sem alterar a quantidade vendida fisicamente."
  - id: linear-side
    type: numeric
    learning_objective: "Calcular payoffs lineares usando direção, quantidade e preço contratado."
    prompt: "Um termo de venda de US$ 20.000 tem taxa contratada de R$ 5,10/USD. Sua referência final é R$ 5,25/USD. Qual o resultado econômico bruto da ponta vendida, em reais e com sinal?"
    answer:
      expected_value: -3000
      unit: "BRL"
      tolerance: 0.000001
      explanation: "A ponta vendida tem resultado Q × (K − S_T) = 20.000 × (5,10 − 5,25) = −R$ 3.000."
    feedback:
      correct: "Exato. O vendedor perde com a alta em relação à taxa contratada."
      incorrect: "Compare a taxa da venda contratada com a taxa de mercado final, observando a direção do contrato."
  - id: option-in-the-money
    type: numeric
    learning_objective: "Separar valor de exercício e P&L após o prêmio."
    prompt: "Uma pessoa compra uma call europeia sobre 100 ações, strike R$ 80 e prêmio R$ 4 por ação. A ação termina a R$ 82. Qual o P&L bruto total no vencimento, em reais?"
    answer:
      expected_value: -200
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Valor de exercício = 100 × max(82 − 80,0) = R$ 200. Prêmio pago R$ 400. Resultado −R$ 200, apesar de a opção estar in the money."
    feedback:
      correct: "Correto. O exercício tem valor positivo, mas inferior ao prêmio pago."
      incorrect: "Calcule primeiro o valor de exercício; depois subtraia o prêmio total."
  - id: put-writer
    type: numeric
    learning_objective: "Aplicar a obrigação condicional do lançador de uma put."
    prompt: "Uma mesa vende uma put sobre 200 ações, strike R$ 30 e prêmio R$ 2 por ação. A ação termina a R$ 25. Qual é o P&L bruto do lançador, em reais?"
    answer:
      expected_value: -600
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Prêmio recebido +R$ 400. Acerto da put para o lançador −200 × max(30 − 25,0) = −R$ 1.000. P&L −R$ 600."
    feedback:
      correct: "Exato. O prêmio recebido não limita a obrigação do vendedor ao prêmio."
      incorrect: "O lançador recebe o prêmio, mas assume o pagamento correspondente ao valor de exercício da put."
  - id: interest-swap
    type: numeric
    learning_objective: "Calcular fluxo líquido de um swap de juros."
    prompt: "Em um swap de um período anual, a mesa paga taxa fixa de 11% e recebe a variável apurada de 9%, ambas sobre R$ 250.000 de nocional. Qual o acerto líquido do swap para a mesa, em reais e com sinal?"
    answer:
      expected_value: -5000
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Recebe 250.000 × 0,09 = R$ 22.500 e paga 250.000 × 0,11 = R$ 27.500. Acerto líquido −R$ 5.000."
    feedback:
      correct: "Correto. O nocional é base de cálculo e não um fluxo líquido."
      incorrect: "Calcule as duas pernas sobre o mesmo nocional e subtraia o pagamento fixo do recebimento variável."
  - id: forwards-futures
    type: single-choice
    learning_objective: "Reconhecer a distinção introdutória entre termo e futuro."
    prompt: "Um profissional afirma que termo e futuro podem ter exposição de preço linear semelhante. Eles necessariamente têm os mesmos fluxos de caixa e as mesmas regras operacionais?"
    options:
      - {id: a, label: "Sim; linearidade torna os instrumentos idênticos em todas as dimensões."}
      - {id: b, label: "Não; futuro geralmente implica especificações padronizadas e ajustes/compensação próprios, podendo haver diferentes fluxos intermediários."}
      - {id: c, label: "Não; futuro é sempre uma opção e termo sempre exige entrega física na data de contratação."}
    answer:
      correct_ids: [b]
      explanation: "Os instrumentos podem ter relação econômica parecida em função do preço, mas estrutura de negociação, compensação, acertos e liquidação pode ser distinta."
    feedback:
      correct: "Isso. Perfil econômico e convenções operacionais precisam ser considerados juntos."
      incorrect: "Separe a sensibilidade de preço da forma de contratação e dos fluxos."
  - id: hedge-objective
    type: single-choice
    learning_objective: "Avaliar proteção pela exposição combinada e não pelo P&L isolado."
    prompt: "Uma exportadora está exposta positivamente ao dólar por um recebimento futuro em USD e vende um termo financeiro nesse mesmo montante e data. O dólar sobe e seu termo dá prejuízo. Qual conclusão é adequada?"
    options:
      - {id: a, label: "A perda do termo prova que o hedge falhou."}
      - {id: b, label: "A exportadora não tem mais qualquer risco, inclusive operacional e de crédito."}
      - {id: c, label: "É preciso avaliar a valorização em reais do recebimento e a perda no termo em conjunto, sob as regras e premissas de ambos."}
    answer:
      correct_ids: [c]
      explanation: "A alta do dólar valoriza o recebimento em reais, enquanto prejudica a posição vendida no termo. Se quantidades, referência e datas coincidirem, as variações podem se compensar no modelo; outros riscos permanecem."
    feedback:
      correct: "Perfeito. O objetivo da proteção é gerir exposição, não necessariamente gerar lucro no derivativo."
      incorrect: "Compare o efeito da alta do dólar sobre as duas posições."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: b, 19000, -3000, -200, -600, -5000, b, c. Tolerâncias absolutas de cada resposta numérica."
  - "Aceitar sinal e notação decimal inequívoca em pt-BR ou com ponto; não tratar vazio como zero."
  - "Mostrar feedback e explicação apenas após tentativa explícita por questão, permitir nova tentativa."
  - "Fallback e impressão separam enunciados e gabaritos."
```

## 11. Key Takeaways

- O derivativo é um contrato referenciado a outro preço, taxa, índice ou fator; não significa necessariamente comprar ou vender o ativo hoje.
- Hedge transforma risco de uma exposição existente; especulação assume risco deliberadamente; arbitragem busca capturar inconsistências entre fluxos equivalentes.
- Termos e futuros típicos têm payoffs lineares; opções criam direitos e obrigações com payoff assimétrico; swaps trocam estruturas de fluxos.
- Quantidade nocional, dinheiro inicialmente pago ou recebido, valor de mercado e resultado contratual são medidas diferentes.
- A exposição combinada e a forma de liquidação importam tanto quanto o resultado de cada contrato isolado.

**Próxima aula — Contratos futuros e a termo:** veremos como esses dois instrumentos lineares são negociados, quais fluxos produzem ao longo do tempo e como seus preços se relacionam com o mercado à vista.

## 12. Referências

- BIS, Committee on Payments and Market Infrastructures. [CPMI Glossary — derivative](https://www.bis.org/committees/cpmi/glossary?selection=28). Definição de derivativo e de suas possíveis referências econômicas.
- CME Group. [Futures Contracts Compared to Forwards](https://www.cmegroup.com/education/courses/introduction-to-futures/futures-contracts-compared-to-forwards?hideAddThisExt=y&hideFooter=y&hideHeader=y). Distinções entre infraestrutura, padronização e finalidade econômica de futuros e termos; detalhes operacionais dependem do contrato.
- Options Industry Council (OIC). [Options Basics](https://www.optionseducation.org/optionsoverview/options-basics). Direitos e obrigações de titulares e lançadores, tipos de opção e preço de exercício; exemplos de opções sobre ações.
- Options Industry Council (OIC). [Options Pricing](https://www.optionseducation.org/optionsoverview/options-pricing). Valor intrínseco, valor temporal e fatores relevantes para o prêmio antes do vencimento.
- BIS Data Portal. [Glossary — Swap](https://data.bis.org/help/glossary?item=Swap). Definição de troca de fluxos baseada em nocional.
- BIS Data Portal. [Glossary — Interest rate swaps](https://data.bis.org/help/glossary?item=Interest+rate+swaps). Definição da troca de pagamentos referenciados a taxas de juros na mesma moeda.
- Basel Committee on Banking Supervision, BIS. [Market risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/10/inforce/2023-01-01/published/2020-03-27), MAR10.1–10.10. Relação entre posições, fatores de risco, nocional de derivativos e valor de mercado, utilizada conceitualmente, sem antecipar requisitos regulatórios de capital.

<!-- AUTHOR: Aula 07 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema 1.0. Cenários fictícios e modelos simplificados. Payoffs e resultados no vencimento não constituem precificação pré-vencimento. Não há recomendações de operação nem premissas internas de instituição. Referências consultadas em 28/12/2026. Markdown canônico para revisão; geração e QA visual do HTML posteriores. -->
