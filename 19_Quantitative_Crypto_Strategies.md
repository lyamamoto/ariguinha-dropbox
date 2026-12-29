---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 4
week_title: "Digital Assets & Electronic Trading"
lesson_number: 19
lesson_id: "aqf-w04-l19"
title: "Estratégias quantitativas em cripto"
version: "0.1.0"
status: "draft"
guiding_question: "Como transformar uma hipótese sobre o comportamento dos mercados de cripto em uma estratégia que pode ser testada, medida e executada?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l09", "aqf-w02-l10", "aqf-w03-l13", "aqf-w03-l15", "aqf-w04-l16", "aqf-w04-l17", "aqf-w04-l18"]
learning_objectives:
  - "Distinguir hipótese econômica, feature, sinal, regra de posição, execução e resultado de uma estratégia quantitativa."
  - "Identificar fontes de resultado em estratégias direcionais, relativas, de carrego e de provisão de liquidez, bem como seus riscos."
  - "Calcular spreads executáveis e resultado líquido após profundidade, custos e recomposição de inventário."
  - "Construir e interpretar um backtest cronológico com posições, turnover, custos, P&L e drawdown, reconhecendo vieses."
  - "Avaliar uma hipótese de funding fora da amostra, com parâmetros congelados e critérios de robustez e viabilidade operacional."
estimated_minutes:
  guided_study: 55
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 20
next_lesson_id: "aqf-w04-l20"
tags: ["quantitative-trading", "signal", "momentum", "arbitrage", "funding", "backtest", "execution", "overfitting", "risk"]
---

# Estratégias quantitativas em cripto

## 1. Motivação — Encontrar um padrão é o mesmo que encontrar uma estratégia?

Imagine que uma análise histórica mostra que o BTC frequentemente sobe depois de uma sequência de altas. Em outro estudo, contratos perpétuos negociados a um funding elevado pareceram gerar receita para posições vendidas. Um terceiro levantamento revela diferenças de preço entre exchanges.

Os três estudos identificam relações de mercado. Mas quais delas poderiam gerar resultado depois dos custos? O que exatamente seria comprado ou vendido? Seria possível executar nas quantidades estimadas? O padrão sobreviveria a um período diferente daquele usado para descobri-lo?

É nesse ponto que se encontram as competências de um quant: conhecimento de mercado para formular uma hipótese, matemática e estatística para testá-la e engenharia de software para garantir que o teste e a execução representem aquilo que se deseja medir.

Nesta aula usaremos cenários e séries inteiramente sintéticos em USD e BTC, sem cotações reais. O objetivo é estudar metodologia, não recomendar estratégias ou apresentar retornos esperados do mercado.

## 2. Objetivos de aprendizagem

- Distinguir hipótese econômica, feature, sinal, regra de posição, execução e resultado de uma estratégia quantitativa.
- Identificar fontes de resultado em estratégias direcionais, relativas, de carrego e de provisão de liquidez, bem como seus riscos.
- Calcular spreads executáveis e resultado líquido após profundidade, custos e recomposição de inventário.
- Construir e interpretar um backtest cronológico com posições, turnover, custos, P&L e drawdown, reconhecendo vieses.
- Avaliar uma hipótese de funding fora da amostra, com parâmetros congelados e critérios de robustez e viabilidade operacional.

**Pré-requisitos:** formação de preços, microestrutura, P&L, carrego e funding, margem, market making, ciclo de vida de operações, ativos digitais e perpétuos.

## 3. Da hipótese à estratégia

Uma estratégia quantitativa é um processo que transforma informações observáveis em decisões de carteira segundo regras definidas, permitindo avaliar seus efeitos e controlar sua execução. Pode ser tão simples quanto uma função com dois parâmetros ou envolver um modelo estatístico sofisticado. Complexidade não é evidência de qualidade.

| Etapa | Pergunta a responder | Exemplo hipotético |
|---|---|---|
| Hipótese econômica | Por que poderia existir uma oportunidade? | Uma mudança de demanda pode persistir por algum tempo. |
| Dados e features | O que podia ser observado no momento da decisão? | Retorno recente, volume e profundidade; feature é a variável calculada a partir dos dados. |
| Sinal | O que o modelo estima ou indica? | Retorno esperado condicionalmente positivo nas próximas 8h. |
| Posição-alvo | Qual exposição representa a hipótese diante de custos e riscos? | Posição de 0,2 BTC ou caixa, segundo a regra testada. |
| Execução | Como chegar à exposição-alvo? | Calcular a diferença da posição atual e enviar ordens adequadas às condições. |
| Resultado e avaliação | O que efetivamente aconteceu? | Fills, P&L, custos, risco, fluxo de funding e reconciliação. |

<!-- AUTHOR: Diagrama horizontal com as seis etapas acima, retorno da avaliação para a hipótese com rótulo "revisão da pesquisa, sem contaminar teste reservado"; abaixo, destacar linha de tempo: informação conhecida → decisão → ordem/fill → resultado futuro. Feature e sinal não são ordens. Versão mobile vertical; tabela é alternativa acessível. -->

Uma hipótese sobre um ativo subir 10 bps nas próximas horas não significa ganhar 10 bps. Se entrar e sair custa 14 bps da exposição, a expectativa líquida do modelo seria −4 bps, antes de outros efeitos. Se aqueles 10 bps são uma estimativa incerta, há também risco de erro. Uma regra real precisa considerar tanto o sinal quanto o custo e o risco de convertê-lo em posição.

A distinção entre **alpha** (em sentido operacional, a vantagem esperada atribuível à hipótese em relação a uma referência de risco) e resultado de mercado é importante. Uma carteira comprada em BTC durante um período de alta pode obter lucro sem demonstrar capacidade de prever movimentos. A comparação com uma referência — por exemplo o próprio BTC, com exposição e capital comparáveis — ajuda a separar esses efeitos. Alpha estimado não é lucro realizado nem grandeza observada diretamente.

## 4. Famílias de estratégias e fontes de resultado

| Família | Intuição econômica | Exemplos em cripto | O que pode dar errado |
|---|---|---|---|
| Direcional — momentum | Uma tendência recente pode persistir. | Sinal a partir de retornos recentes de BTC. | Reversão, alto turnover, exposição ao próprio mercado. |
| Direcional — reversão à média | Desvios temporários podem se desfazer. | Retorno após um movimento desproporcional à liquidez usual. | O novo preço pode refletir informação permanente. |
| Valor relativo e arbitragem | Relações de preço entre exposições semelhantes ou relacionadas podem ser negociadas. | Spread entre venues; pares ou spreads spot/perp. | Basis persiste, pernas não executam juntas, crédito, restrições de capital. |
| Carry | Manter determinada carteira produz fluxos econômicos esperados. | Funding de perpétuo contra spot (Aula 18). | Funding inverte, basis abre, custos de financiamento ou liquidação. |
| Market making | Prover liquidez e administrar inventário em troca de spread esperado. | Cotar bid e ask para BTC em uma exchange. | Seleção adversa, perdas de inventário, cancelamento tardio, posição residual. |

Uma mesma estratégia pode combinar famílias. Uma mesa que cota dois lados e usa sinais de curto prazo para ajustar seu inventário associa market making a um componente direcional. Uma mesa que compra spot e vende perpétuo pode combinar carrego e valor relativo. Não há garantia de retorno pela simples classificação.

Há pesquisas acadêmicas que documentaram momentum em determinadas amostras de cripto, assim como diferenças persistentes de preço entre exchanges e jurisdições. Isso motiva hipóteses, não demonstra que tais padrões permaneçam negociáveis em qualquer data, mercado ou escala.

### O preço exibido não é o preço que a mesa consegue negociar

Suponha duas venues de BTC/USD, A e B, com mid prices de 50.000 e 50.100 USD/BTC. A diferença de US$ 100 por BTC parece atraente. Mas uma mesa precisa **comprar no ask de A e vender no bid de B**, e ambas as pernas precisam executar.

Considere os seguintes níveis sintéticos, com inventários e recursos previamente disponíveis nas duas venues:

| Profundidade por nível | Ask em A (USD/BTC) | Bid em B (USD/BTC) |
|---:|---:|---:|
| 0,4 BTC | 50.020 | 50.080 |
| 0,4 BTC | 50.050 | 50.030 |
| 0,4 BTC | 50.100 | 49.970 |

Negociar 0,8 BTC nas duas pernas implica consumir os dois primeiros níveis de cada book. Compra por US$ 40.028 e venda por US$ 40.044. O spread bruto executável gera US$ 16, contra US$ 80 calculados com os mids. Se cada lado cobra 5 bps sobre o respectivo valor negociado e a recomposição de inventário custa US$ 20 por BTC, os custos são US$ 40,036 de taxas e US$ 16 de recomposição. Resultado modelado: −US$ 40,036.

```aqf-widget
schema_version: '1.0'
id: quant-executable-cross-venue-spread
type: financial-simulator
title: Spread aparente versus spread executável
learning_objective: Calcular o resultado de duas pernas usando profundidade, taxas e recomposição, em vez de diferença
  de mids.
instruction: Altere quantidade, diferença de mids e taxa de execução. Observe os níveis consumidos, a diferença
  de preços médios e o resultado líquido.
data:
  kind: hypothetical
  mid_A: 50000
  depth_each_BTC: 0.4
  ask_A_USD_per_BTC:
  - 50020
  - 50050
  - 50100
  bid_B_offsets_from_mid_USD_per_BTC:
  - -20
  - -70
  - -130
  rebalance_USD_per_BTC: 20
assumptions:
- Dois books fictícios do mesmo BTC/USD, instantâneos e sincronizados. A possui mid=50.000, bid de referência 49.980
  e ask 50.020; B possui mid=50.000+mid_spread, ask de referência mid+20 e bid mid−20. Comprar apenas no ask A,
  vender apenas no bid B. Cada nível consumível tem 0,4 BTC; preencher do melhor preço ao pior, e no máximo 1,2
  BTC em cada lado.
- Inventário de BTC em B e caixa USD em A já disponíveis. Mesma quantidade executada integralmente nas duas pernas
  antes de qualquer variação de preços. Sem juros adicionais, slippage além da profundidade, latência, impostos
  ou risco de contraparte. Taker fee em USD sobre o notional de cada execução e mesma taxa em ambos os lados; custo
  de recomposição fixado em USD 20/BTC para o ciclo, hipótese simplificada e não cotação real.
- Diferença de mid é referência contrafactual, não executável. P&L líquido considerado somente sob essas hipóteses.
  Um cenário positivo não garante oportunidade real.
inputs:
- id: q
  label: Quantidade em cada perna
  type: slider
  unit: BTC
  min: 0.1
  max: 1.2
  step: 0.1
  default: 0.8
- id: mid_spread
  label: Mid B − mid A
  type: slider
  unit: USD/BTC
  min: 0
  max: 300
  step: 25
  default: 100
- id: fee_bps
  label: Taxa em cada execução
  type: slider
  unit: bps
  min: 0
  max: 15
  step: 2.5
  default: 5
model:
  definitions:
  - symbol: q
    unit: BTC
    meaning: Quantidade de cada lado
  - symbol: mid_spread
    unit: USD/BTC
    meaning: Diferença entre os mids
  - symbol: fee_bps
    unit: bps
    meaning: Taxa de cada perna
  - symbol: mid_a
    unit: USD/BTC
    meaning: Mid A
  - symbol: mid_b
    unit: USD/BTC
    meaning: Mid B
  - symbol: a1
    unit: USD/BTC
    meaning: Ask A primeiro nível
  - symbol: a2
    unit: USD/BTC
    meaning: Ask A segundo nível
  - symbol: a3
    unit: USD/BTC
    meaning: Ask A terceiro nível
  - symbol: b1
    unit: USD/BTC
    meaning: Bid B primeiro nível
  - symbol: b2
    unit: USD/BTC
    meaning: Bid B segundo nível
  - symbol: b3
    unit: USD/BTC
    meaning: Bid B terceiro nível
  - symbol: q1
    unit: BTC
    meaning: Quantidade preenchida primeiro nível por lado
  - symbol: q2
    unit: BTC
    meaning: Quantidade preenchida segundo nível por lado
  - symbol: q3
    unit: BTC
    meaning: Quantidade preenchida terceiro nível por lado
  - symbol: buy_value
    unit: USD
    meaning: Valor bruto compra
  - symbol: sell_value
    unit: USD
    meaning: Valor bruto venda
  - symbol: buy_vwap
    unit: USD/BTC
    meaning: Preço médio compra
  - symbol: sell_vwap
    unit: USD/BTC
    meaning: Preço médio venda
  - symbol: mid_gross
    unit: USD
    meaning: Spread avaliado a mid
  - symbol: gross
    unit: USD
    meaning: Resultado bruto executável
  - symbol: execution_drag
    unit: USD
    meaning: Diferença entre spread mid e execução
  - symbol: fee_buy
    unit: USD
    meaning: Taxa sobre a compra
  - symbol: fee_sell
    unit: USD
    meaning: Taxa sobre a venda
  - symbol: fee_total
    unit: USD
    meaning: Taxas totais
  - symbol: rebalance
    unit: USD
    meaning: Recomposição de inventário estipulada
  - symbol: net
    unit: USD
    meaning: Resultado líquido modelado
  expressions:
  - target: mid_a
    formula: '50000'
  - target: mid_b
    formula: mid_a+mid_spread
  - target: a1
    formula: '50020'
  - target: a2
    formula: '50050'
  - target: a3
    formula: '50100'
  - target: b1
    formula: mid_b-20
  - target: b2
    formula: mid_b-70
  - target: b3
    formula: mid_b-130
  - target: q1
    formula: min(q,0.4)
  - target: q2
    formula: min(0.4,max(0,q-0.4))
  - target: q3
    formula: min(0.4,max(0,q-0.8))
  - target: buy_value
    formula: q1*a1+q2*a2+q3*a3
  - target: sell_value
    formula: q1*b1+q2*b2+q3*b3
  - target: buy_vwap
    formula: buy_value/q
  - target: sell_vwap
    formula: sell_value/q
  - target: mid_gross
    formula: q*mid_spread
  - target: gross
    formula: sell_value-buy_value
  - target: execution_drag
    formula: mid_gross-gross
  - target: fee_buy
    formula: buy_value*fee_bps/10000
  - target: fee_sell
    formula: sell_value*fee_bps/10000
  - target: fee_total
    formula: fee_buy+fee_sell
  - target: rebalance
    formula: 20*q
  - target: net
    formula: gross-fee_total-rebalance
visualization:
  kind: cross-venue-order-books-and-pnl
  layout: 'Duas tabelas de livros lado a lado (mobile empilhar), A asks e B bids, melhores primeiro, três linhas
    com preço USD/BTC, capacidade 0,4 BTC, quantidade consumida q1/q2/q3 e restante. Barras de profundidade por
    linha em escala 0..0,4 BTC, preenchido versus não utilizado, rótulos textuais inclusive zero. Mostrar preço
    médio buy/sell e notional de cada perna. Waterfall em USD eixo fixo −400..400: mid_gross inicial, −execution_drag,
    subtotal gross, −fee_total, −rebalance, subtotal net. Nunca somar bruto duas vezes; sinais e números explícitos.
    Cartões mid spread, P&L bruto executável e líquido modelado. Indicar que gross pode ser negativo mesmo se mid>0
    e que profundidade é um snapshot hipotético; não mostrar CTA de operação. Mostrar compra e venda afetam inventário
    de forma oposta em locais distintos.'
outputs:
- id: buy-vwap
  variable: buy_vwap
  label: Preço médio compra A
  unit: USD/BTC
  decimals: 4
- id: sell-vwap
  variable: sell_vwap
  label: Preço médio venda B
  unit: USD/BTC
  decimals: 4
- id: buy-value
  variable: buy_value
  label: Compra bruta
  unit: USD
  decimals: 2
- id: sell-value
  variable: sell_value
  label: Venda bruta
  unit: USD
  decimals: 2
- id: mid-gross
  variable: mid_gross
  label: Resultado aos mids (contrafactual)
  unit: USD
  decimals: 2
- id: gross
  variable: gross
  label: Resultado bruto executável
  unit: USD
  decimals: 2
- id: execution-drag
  variable: execution_drag
  label: Diferença mid versus execução
  unit: USD
  decimals: 2
- id: fee-total
  variable: fee_total
  label: Taxas execução
  unit: USD
  decimals: 3
- id: rebalance
  variable: rebalance
  label: Recomposição estipulada
  unit: USD
  decimals: 2
- id: net
  variable: net
  label: Resultado líquido modelado
  unit: USD
  decimals: 3
behavior:
  update: A cada alteração recalcular preenchimentos e valores brutos, médias e custos. Níveis de B mudam com mid_spread;
    quantidade altera apenas o consumo, não o book inicial. Não acumular transações. Fatia nos níveis deve somar
    q; preço médio ponderado. Exibir taxa e net com três decimais para não ocultar o cenário próximo de zero; não
    arredondar intermediários. Reset 0,8/100/5.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão 0,8 BTC, spread 100, taxa 5 bps.
  question: Por que US$ 80 de vantagem exibida se tornam resultado negativo?
  expected_insight: Consumo do book reduz resultado a US$ 16, taxas USD 40,036 e recomposição USD 16; net −40,036.
- action: Mantenha spread 100, reduza taxa a zero e q a 0,4.
  question: Por que o preço médio muda?
  expected_insight: Usa apenas o primeiro nível. Compra 50.020 e vende 50.080; gross 24, recomposição 8, net +16
    sob hipóteses.
- action: Use spread 150, q 0,8 e taxa 5.
  question: Um spread maior necessariamente produz resultado líquido positivo?
  expected_insight: 'Ainda não: gross 56, taxas 40,056 e recomposição 16; net −0,056.'
- action: Experimente q 1,2, spread 300 e taxa 5.
  question: E se o tamanho ou a taxa aumentar?
  expected_insight: Net +119,83 no cenário; a terceira camada piora os preços médios. Não se pode extrapolar esse
    ganho linearmente para quantidades maiores que a profundidade.
fallback:
  description: Padrão compra/venda 0,8 BTC; dois níveis de 0,4 em cada book. Compra USD 40.028, venda USD 40.044;
    médias 50.035 e 50.055 USD/BTC. Aos mids, USD 80; bruto USD 16; penalidade de execução USD 64; fees 40,036;
    recomposição 16; líquido −40,036 USD.
  default_inputs:
    q: 0.8
    mid_spread: 100
    fee_bps: 5
  default_outputs:
    q1: 0.4
    q2: 0.4
    q3: 0
    buy_value: 40028
    sell_value: 40044
    buy_vwap: 50035
    sell_vwap: 50055
    mid_gross: 80
    gross: 16
    execution_drag: 64
    fee_buy: 20.014
    fee_sell: 20.022
    fee_total: 40.036
    rebalance: 16
    net: -40.036
  alternative_text: A vantagem aos mids de USD 80 cai para 16 após profundidade e vira perda de USD 40,036 após
    custos.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      q: 0.8
      mid_spread: 100
      fee_bps: 5
    expected:
      q1: 0.4
      q2: 0.4
      q3: 0
      gross: 16
      fee_total: 40.036
      net: -40.036
    tolerance: 1.0e-06
  - name: small_wide_zero_fee
    inputs:
      q: 0.1
      mid_spread: 300
      fee_bps: 0
    expected:
      buy_value: 5002
      sell_value: 5028
      gross: 26
      net: 24
    tolerance: 1.0e-06
  - name: max_size_no_spread_max_fee
    inputs:
      q: 1.2
      mid_spread: 0
      fee_bps: 15
    expected:
      q1: 0.4
      q2: 0.4
      q3: 0.4
      buy_value: 60068
      sell_value: 59912
      gross: -156
      fee_total: 179.97
      net: -359.97
    tolerance: 1.0e-06
  - name: max_size_wide
    inputs:
      q: 1.2
      mid_spread: 300
      fee_bps: 5
    expected:
      mid_gross: 360
      gross: 204
      fee_total: 60.17
      net: 119.83
    tolerance: 1.0e-06
  - name: first_level_only
    inputs:
      q: 0.4
      mid_spread: 100
      fee_bps: 0
    expected:
      buy_vwap: 50020
      sell_vwap: 50080
      gross: 24
      net: 16
    tolerance: 1.0e-06
  - name: near_zero
    inputs:
      q: 0.8
      mid_spread: 150
      fee_bps: 5
    expected:
      gross: 56
      fee_total: 40.056
      net: -0.056
    tolerance: 1.0e-06
  - name: zero_mid_spread
    inputs:
      q: 0.4
      mid_spread: 0
      fee_bps: 5
    expected:
      mid_gross: 0
      gross: -16
      fee_total: 20
      net: -44
    tolerance: 1.0e-06
  invariants:
  - q1+q2+q3=q; cada q_i entre 0 e 0,4; níveis melhores esgotados antes dos piores.
  - mid_gross−execution_drag=gross; execution_drag>=0; net=gross−fee_total−rebalance. Fee>=0, recomposição>0; preços
    médios dentro dos níveis consumidos. Para mesma q, maior mid_spread aumenta gross e net no domínio; para mesma
    q e spread, fee maior não melhora net. Todos os pontos do waterfall em −400..400.
  interactions:
  - Testar q exatamente 0,4; 0,8; 1,2 e valores intermediários, spread zero e máximo; conferir ambos books e resultado
    perto de zero.
  - Taxas alteram resultado líquido, não níveis consumidos. Reset, teclado, leitura sem hover.
```

O volume disponível no primeiro nível e o spread líquido marginal importam. Aumentar o tamanho de uma operação pode degradar seus preços médios a ponto de destruir uma vantagem observada em uma quantidade menor. Isso é uma dimensão da **capacidade** de uma estratégia.

Mesmo quando o spread líquido teórico é positivo, o saldo de BTC e de USD muda de ambiente. Com o spot global equilibrado, a mesa pode ficar sem BTC no local de venda e sem caixa no local de compra. Os custos de restaurar esses recursos, o tempo de transferência, o risco de execução entre pernas e a disponibilidade dos ativos fazem parte da economia do negócio. O simulador assume execução simultânea e integral e cobra uma recomposição estipulada; não garante arbitragem real.

## 5. Como um backtest deve representar o tempo, a posição e os custos?

Um **backtest** reproduz as decisões de uma estratégia sobre observações históricas. Ele deve respeitar a informação que existia em cada instante, as transações necessárias para alterar a posição e a valorização da carteira. Não é suficiente multiplicar o retorno de uma série pelo sinal calculado a partir da própria série.

### Um modelo mínimo, com sinal de momentum

Considere uma série didática de preços observados em intervalos de 8h. No instante $t$, o retorno passado disponível é $m_t=10.000(S_t/S_{t-1}-1)$ em bps. Se esse retorno atingir um limiar $h$, a posição-alvo após a decisão será +0,2 BTC; caso contrário, zero. Esta é uma hipótese de persistência, não um parâmetro de trading recomendado.

O sinal é calculado com o último preço observado, e o simulador assume que logo após a decisão há uma execução hipotética ao mesmo preço de referência mais um custo proporcional explícito. Um sistema real precisa validar essa hipótese com quotes ou fills posteriores à decisão.

Para o intervalo seguinte, o resultado de preço em USD é $q_t(S_{t+1}-S_t)$. O ajuste ao alvo custa $k|q_t-q_{t-1}|S_t$, com $k$ sendo a taxa proporcional de execução. O custo é zero se o alvo não mudar. O fechamento obrigatório na última observação também gera custo.

**Exemplo resolvido.** Preço anterior 49.500, preço atual 50.000 e próximo preço 50.500 USD/BTC. Com limiar 50 bps, o retorno passado é aproximadamente +101,01 bps e a regra abre 0,2 BTC. A compra de US$ 10.000 com custo de 10 bps custa US$ 10 adicionais. O intervalo seguinte produz US$ 100 de P&L de preço. Patrimônio ao fim do intervalo antes de novo ajuste: +US$ 90 em relação ao inicial. Se o sinal seguinte mantiver a posição, não há nova compra nem nova taxa de abertura.

```aqf-widget
schema_version: '1.0'
id: quant-momentum-chronological-backtest
type: financial-simulator
title: Backtest cronológico versus backtest contaminado
learning_objective: Reconciliar posições, custos, caixa e P&L em um backtest e diagnosticar uso indevido de informação
  futura.
instruction: 'Altere o limiar de momentum e o custo por transação. Compare dois backtests sobre os mesmos preços:
  um causal e outro propositalmente contaminado.'
data:
  kind: hypothetical
  prices_USD_per_BTC:
  - 49500
  - 50000
  - 50500
  - 51000
  - 50300
  - 49900
  - 50400
  - 51200
  - 51800
  - 51000
  - 50500
  - 50900
  - 51600
  - 51400
  first_price_role: P[-1]=49500, somente aquecimento; P[0]=50000 até P[12]=51400 são 13 marcas cronológicas espaçadas
    de 8h
  initial_cash_USD: 20000
  position_if_long_BTC: 0.2
  interval_hours: 8
assumptions:
- Série sintética fixa, não amostra de mercado. P[−1] disponível antes da primeira decisão em P[0]; aplicar a regra
  nas 12 transições t=0..11, encerrar obrigatoriamente em t=12. Preço de referência observado antes de cada ordem,
  execução hipotética imediatamente posterior ao mesmo preço com cobrança proporcional; sem latência, profundidade
  adicional, restrições de tamanho, juros no caixa, empréstimo ou funding. Sem alavancagem, long de 0,2 BTC ou caixa;
  capital inicial USD 20.000 para cada backtest separado.
- Regra causal usa retorno de P[t−1] a P[t] em bps, limiar inclusivo. Regra contaminada usa retorno de P[t] a P[t+1],
  conhecido apenas no futuro, com mesma regra e custos; deve ser rotulada como inválida para pesquisa em todos os
  lugares, jamais como alternativa implementável.
- Ajustar posição ao alvo por delta; taxa proporcional sobre notional absoluto negociado inclusive saída final.
  Se alvo não mudar, nenhuma transação. Marcar patrimônio inicial, em cada fechamento de intervalo antes do próximo
  ajuste e após fechamento final; drawdown amostrado nesses pontos, não captura perdas dentro do intervalo ou logo
  após cada ajuste. PNL total desconta todos os custos. Não anualizar retornos ou Sharpe; universo fixo fictício.
inputs:
- id: threshold_bps
  label: Limiar inclusivo de momentum
  type: slider
  unit: bps
  min: 0
  max: 200
  step: 25
  default: 50
- id: cost_bps
  label: Custo proporcional por execução
  type: slider
  unit: bps
  min: 0
  max: 30
  step: 5
  default: 10
model:
  definitions:
  - symbol: threshold_bps
    unit: bps
    meaning: Limiar do sinal
  - symbol: cost_bps
    unit: bps
    meaning: Custos por fill de alteração de posição
  - symbol: prices
    unit: USD/BTC[]
    meaning: P indexado de −1 a 12
  - symbol: initial_cash
    unit: USD
    meaning: Capital de cada carteira
  - symbol: size
    unit: BTC
    meaning: Exposição long fixa
  - symbol: valid
    unit: registro
    meaning: Resultado do algoritmo causal, incluindo ledger e séries
  - symbol: invalid
    unit: registro
    meaning: Resultado idêntico em mecânica mas com informação futura, inválido
  - symbol: valid_net
    unit: USD
    meaning: PNL líquido causal
  - symbol: valid_gross
    unit: USD
    meaning: PNL de preço causal
  - symbol: valid_cost
    unit: USD
    meaning: Custos causal
  - symbol: valid_turnover
    unit: USD
    meaning: Notional transacionado causal
  - symbol: valid_orders
    unit: ordens
    meaning: Número de mudanças executadas incluindo saída causal
  - symbol: valid_held
    unit: intervalos
    meaning: Número de intervalos com posição causal
  - symbol: valid_dd
    unit: USD
    meaning: Máxima queda amostrada em USD causal
  - symbol: valid_dd_pct
    unit: '%'
    meaning: Máxima queda amostrada percentual causal
  - symbol: invalid_net
    unit: USD
    meaning: PNL líquido contaminado
  - symbol: invalid_gross
    unit: USD
    meaning: PNL de preço contaminado
  - symbol: invalid_cost
    unit: USD
    meaning: Custos contaminado
  - symbol: invalid_turnover
    unit: USD
    meaning: Notional transacionado contaminado
  - symbol: invalid_orders
    unit: ordens
    meaning: Número de mudanças executadas contaminado
  - symbol: invalid_held
    unit: intervalos
    meaning: Intervalos long contaminado
  - symbol: invalid_dd
    unit: USD
    meaning: Máxima queda amostrada USD contaminado
  - symbol: invalid_dd_pct
    unit: '%'
    meaning: Máxima queda amostrada percentual contaminado
  expressions:
  - target: prices
    formula: 'Array literal de data.prices_USD_per_BTC: elemento de índice 0 é P[−1], elemento de índice t+1 é P[t];
      preservar a ordem.'
  - target: initial_cash
    formula: '20000'
  - target: size
    formula: '0.2'
  - target: valid
    formula: Executar ALGORITMO definido abaixo com mode=causal; cada linha usa m=10000*(P[t]/P[t−1]−1).
  - target: invalid
    formula: Executar o MESMO ALGORITMO com mode=contaminado; única alteração m=10000*(P[t+1]/P[t]−1).
  - target: valid_net
    formula: valid.net
  - target: valid_gross
    formula: valid.gross
  - target: valid_cost
    formula: valid.cost
  - target: valid_turnover
    formula: valid.turnover
  - target: valid_orders
    formula: valid.orders
  - target: valid_held
    formula: valid.held
  - target: valid_dd
    formula: valid.dd
  - target: valid_dd_pct
    formula: valid.dd_pct
  - target: invalid_net
    formula: invalid.net
  - target: invalid_gross
    formula: invalid.gross
  - target: invalid_cost
    formula: invalid.cost
  - target: invalid_turnover
    formula: invalid.turnover
  - target: invalid_orders
    formula: invalid.orders
  - target: invalid_held
    formula: invalid.held
  - target: invalid_dd
    formula: invalid.dd
  - target: invalid_dd_pct
    formula: invalid.dd_pct
visualization:
  kind: time-aligned-backtest-comparison
  layout: Gráfico de preço sintético P[0..12] (eixo 49.000..53.000 USD/BTC; aquecimento P[−1] em tabela, não como
    período negociado). Abaixo, duas faixas de posição alinhadas ao tempo t=0..11 com intervalo de 8h, long=0,2
    ou cash=0, rotular causal vs INVÁLIDO/usa futuro; representar degrau mantido em [t,t+1). Gráfico equity em USD,
    eixo fixo 19.800..20.900, pontos inicial t=0 pré-ajuste, t=1..12 antes de ajuste seguinte e ponto adicional
    t=12 pós-fechamento rotulado "final"; eixo de categorias claramente distinguido, duas linhas, contaminado tracejado
    com aviso persistente. Linha de referência USD 20.000. Não representar P[−1] como trade nem duplicar custos.
    Tabela comparativa mostra gross, custos, net, turnover USD, nº mudanças incluindo saída, intervalos long, max
    drawdown USD e %. Tabela expansível de todas as 12 decisões + linha final com t, P[t−1], P[t], P[t+1] (rotular
    futuro), sinal causal e contaminado, posição anterior/alvo, delta, volume, custo, caixa após ajuste e equity
    fim de intervalo para ambos. No mobile empilhar painéis, tabela acessível com rolagem localizada; valores/rótulos
    não dependem de hover. Se lucro zero ou nenhum trade, mostrar zero, sem dividir por nº de trades.
outputs:
- id: valid-gross
  variable: valid_gross
  label: P&L preço — causal
  unit: USD
  decimals: 2
- id: valid-cost
  variable: valid_cost
  label: Custo — causal
  unit: USD
  decimals: 2
- id: valid-net
  variable: valid_net
  label: P&L líquido — causal
  unit: USD
  decimals: 2
- id: valid-turnover
  variable: valid_turnover
  label: Turnover — causal
  unit: USD
  decimals: 2
- id: valid-orders
  variable: valid_orders
  label: Mudanças executadas — causal
  unit: ordens
  decimals: 0
- id: valid-held
  variable: valid_held
  label: Tempo long — causal
  unit: intervalos de 8h
  decimals: 0
- id: valid-dd
  variable: valid_dd
  label: Drawdown máx. amostrado — causal
  unit: USD
  decimals: 2
- id: valid-dd-pct
  variable: valid_dd_pct
  label: Drawdown máx. amostrado — causal
  unit: '%'
  decimals: 4
- id: invalid-gross
  variable: invalid_gross
  label: P&L preço — inválido
  unit: USD
  decimals: 2
- id: invalid-cost
  variable: invalid_cost
  label: Custo — inválido
  unit: USD
  decimals: 2
- id: invalid-net
  variable: invalid_net
  label: P&L líquido — inválido
  unit: USD
  decimals: 2
- id: invalid-turnover
  variable: invalid_turnover
  label: Turnover — inválido
  unit: USD
  decimals: 2
- id: invalid-orders
  variable: invalid_orders
  label: Mudanças executadas — inválido
  unit: ordens
  decimals: 0
- id: invalid-held
  variable: invalid_held
  label: Tempo long — inválido
  unit: intervalos de 8h
  decimals: 0
- id: invalid-dd
  variable: invalid_dd
  label: Drawdown máx. amostrado — inválido
  unit: USD
  decimals: 2
- id: invalid-dd-pct
  variable: invalid_dd_pct
  label: Drawdown máx. amostrado — inválido
  unit: '%'
  decimals: 4
behavior:
  update: 'ALGORITMO (determinístico, executar duas vezes com estado isolado; mode dado acima). Inicializar cash=initial_cash,
    pos=0, gross=0, cost=0, turnover=0, orders=0, held=0, equity=[initial_cash], rows=[] e positions=[].

    Para t=0..11, nesta ordem: calcular m conforme mode. target=size se m>=threshold_bps, senão 0. delta=target−pos;
    v=abs(delta)*P[t]; fee=v*cost_bps/10000; cash=cash−delta*P[t]−fee; turnover+=v; cost+=fee; orders+=1 somente
    se delta!=0. Salvar posição anterior, alvo, delta, preço, fee e cash na linha. pos=target; posições[t]=pos;
    held+=1 se pos>0. gross+=pos*(P[t+1]−P[t]); e=cash+pos*P[t+1]; anexar e à equity e linha. No fechamento t=12
    sem sinal novo, v=pos*P[12], fee=v*cost_bps/10000, cash+=v−fee; turnover+=v; cost+=fee; orders+=1 se pos!=0;
    pos=0; anexar cash à equity e salvar linha de fechamento (nenhuma nova variação de preço). net=cash−initial_cash.
    dd=max(equity[0..j])−equity[j] maximizado para j=0..13; dd_pct=max(100*(peak_j−equity[j])/peak_j), peak_j=max(equity[0..j]);
    os picos sempre positivos. Retornar gross,cost,net,turnover,orders,held,dd,dd_pct,equity,positions,rows,cash,pos.

    A cada mudança de controle, recomputar ambas as carteiras completas desde t=0; não selecionar parâmetro com
    base nessa série. Rótulo INVÁLIDO persistente. Precisão integral; reset 50/10. Nunca enviar ordem real.'
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão 50 bps, custo 10 bps. Observe t=0 e t=1.
  question: O sinal long consecutivo gera duas compras?
  expected_insight: Não. Entrada no t=0, alvo inalterado em t=1; custo de abertura USD 10 no t=0 e zero no t=1.
    Causal gross 280, custo 60,80, net 219,20.
- action: Reduza o custo a zero mantendo limiar 50.
  question: O uso de dados futuros fica aceitável sem custos?
  expected_insight: Não. A versão inválida conhece a direção futura, gross 800, causal gross 280. Aumentar realismo
    de custos não corrige vazamento.
- action: Suba custo a 30 bps e limiar a 100.
  question: O que muda nos resultados e trades?
  expected_insight: Causal gross 280, custo 183,24, net 96,76; número de ordens 6, 6 intervalos long, turnover 61.080.
    Custos não transformam sinais já definidos.
- action: Use limiar 200 e custo 30.
  question: É possível não operar e ter drawdown zero?
  expected_insight: Sim, ambos modelos ficam em caixa e terminam com USD 20.000; não prova qualidade de estratégia.
fallback:
  description: 'Padrão 50 bps e custo 10 bps. Causal: gross USD 280, custo 60,80, net 219,20, turnover 60.800, 6
    mudanças, 8 intervalos long, max drawdown amostrado USD 170,20 (0,8380166%). Contaminado (inválido): gross 800,
    custo 60,96, net 739,04, turnover 60.960, 6 mudanças, 7 intervalos long, drawdown USD 10,36 (0,0505201%). Ambas
    fecham sem posição. Exemplo t=0 retorno passado 101,0101 bps, causal compra 0,2 BTC por 10.000, taxa 10; caixa
    9.990, equity P[1]=50.500 é 20.090.'
  default_inputs:
    threshold_bps: 50
    cost_bps: 10
  default_outputs:
    valid_gross: 280
    valid_cost: 60.8
    valid_net: 219.2
    valid_turnover: 60800
    valid_orders: 6
    valid_held: 8
    valid_dd: 170.2
    valid_dd_pct: 0.8380166086816945
    invalid_gross: 800
    invalid_cost: 60.96
    invalid_net: 739.04
    invalid_turnover: 60960
    invalid_orders: 6
    invalid_held: 7
    invalid_dd: 10.36
    invalid_dd_pct: 0.05052005943536404
  alternative_text: O teste causal termina com USD 20.219,20 e o teste inválido com USD 20.739,04. O segundo resultado
    depende de informação futura e não seria executável.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      threshold_bps: 50
      cost_bps: 10
    expected:
      valid_net: 219.2
      valid_gross: 280
      valid_cost: 60.8
      valid_turnover: 60800
      valid_dd: 170.2
      invalid_net: 739.04
      invalid_cost: 60.96
      invalid_dd: 10.36
    tolerance: 1.0e-06
  - name: zero_cost_zero_threshold
    inputs:
      threshold_bps: 0
      cost_bps: 0
    expected:
      valid_net: 280
      valid_cost: 0
      valid_dd: 160
      invalid_net: 800
      invalid_cost: 0
      invalid_dd: 0
    tolerance: 1.0e-06
  - name: no_trades
    inputs:
      threshold_bps: 200
      cost_bps: 30
    expected:
      valid_net: 0
      valid_orders: 0
      valid_dd: 0
      invalid_net: 0
      invalid_orders: 0
      invalid_dd: 0
    tolerance: 1.0e-06
  - name: threshold_100_free
    inputs:
      threshold_bps: 100
      cost_bps: 0
    expected:
      valid_net: 280
      valid_held: 6
      valid_turnover: 61080
      valid_dd: 200
      invalid_net: 620
      invalid_held: 5
    tolerance: 1.0e-06
  - name: threshold_100_cost_max
    inputs:
      threshold_bps: 100
      cost_bps: 30
    expected:
      valid_net: 96.76
      valid_cost: 183.24
      valid_dd: 292.4
      invalid_net: 437.18
      invalid_cost: 182.82
      invalid_dd: 31.08
    tolerance: 1.0e-06
  - name: zero_threshold_max_cost
    inputs:
      threshold_bps: 0
      cost_bps: 30
    expected:
      valid_net: 97.6
      valid_cost: 182.4
      valid_dd: 190.6
      invalid_net: 617.12
      invalid_cost: 182.88
    tolerance: 1.0e-06
  - name: one_interval
    inputs:
      threshold_bps: 150
      cost_bps: 5
    expected:
      valid_net: 109.7
      valid_held: 1
      valid_orders: 2
      valid_turnover: 20600
      invalid_net: 149.84
      invalid_held: 1
      invalid_orders: 2
    tolerance: 1.0e-06
  invariants:
  - Causal depende somente de P[t−1] e P[t] para target; modo contaminado deve usar P[t+1] apenas para diagnóstico
    de viés. Ambos mesmos custos, nunca adotar modo contaminado como solução. Em cada ajuste target é 0 ou 0,2 BTC,
    sem caixa negativo no domínio; posição final zero.
  - Cada carteira net=gross−cost=cash_final−20000; cost=turnover*cost_bps/10000; ordens contam deltas não nulos,
    incluindo fechamento final; nenhum custo de abertura se target mantido. Série equity tem 14 pontos (inicial,
    12 finais de intervalo, pós-fechamento), dentro de 19.800..20.900. Quedas máximas calculadas independentemente
    em USD e %, não dividir máximo em USD por pico arbitrário.
  - Para limiar fixo, custo altera net, cash e equity, não sinais, posições, gross ou turnover. Resultados de uma
    série sintética não são performance fora da amostra.
  interactions:
  - Confirmar o primeiro e o último instante, ausência de cobrança em posição mantida, contagem de ordens e encerramento;
    testar 0, 50, 100, 200 bps e custos extremos.
  - Verificar rótulo de informação futura inválida em gráfico, tabela e cartões; restauração e explicação de drawdown
    amostrado.
```

Neste laboratório, o backtest válido é comparado, de forma deliberadamente inválida, com uma versão que calcula o sinal usando o retorno do intervalo futuro. A versão contaminada também paga taxas, mas tem uma vantagem artificial: usa o resultado que deveria tentar prever. A diferença mostra por que **um backtest pode estar matematicamente correto e economicamente impossível**. Nenhum dos resultados é evidência empírica, pois a série foi criada para ensino.

### Principais vieses e limitações

- **Look-ahead bias (antecipação):** usar funding final, preço de fechamento futuro, dado revisado ou informação publicada depois da decisão. Um timestamp de mercado não é necessariamente o horário em que a informação chegou ao sistema.
- **Survivorship bias (sobrevivência):** testar apenas exchanges e tokens que continuam operando hoje pode deixar de fora falhas, delistings e perdas relevantes.
- **Data snooping e overfitting:** experimentar muitas regras e apresentar apenas a que melhor funcionou por acaso. O problema aumenta com o número de tentativas e a flexibilidade da seleção.
- **Simulação de execução otimista:** considerar mid como preço executável, ignorar profundidade, filas, fills parciais, latência ou ordens rejeitadas. Dados de candles não revelam toda a trajetória dentro do intervalo.
- **Mudança de regime:** liquidez, concentração de participantes, custos, fórmulas de funding e comportamento do mercado podem mudar.

### Quais métricas realmente interessam?

Uma avaliação precisa conciliar retorno, risco e recursos necessários — e comparar com uma referência apropriada.

| Métrica | Interpretação |
|---|---|
| P&L bruto e líquido | Quanto veio das posições/fluxos e quanto restou após os custos modelados. |
| Equity e drawdown | Evolução do patrimônio e queda acumulada em relação a um pico anterior. |
| Turnover | Volume transacionado; normalizado pelo capital de referência quando se calcula uma razão. É determinante dos custos. |
| Exposição e utilização de capital | Notional, duração da exposição, margens, caixa e capital comprometido em diferentes ambientes. |
| Sharpe ratio | Retorno excedente médio por unidade de volatilidade do retorno; deve explicitar período, referência livre de risco e método de anualização. |
| Robustez e capacidade | Como o resultado muda por período, mercado, parâmetro, tamanho, restrições e custos. |

Para uma trajetória de patrimônio positivo $E_t$, o drawdown percentual em $t$ é $1-E_t/\max_{u\le t}E_u$. O máximo drawdown é o maior desses valores na janela observada; não é limite para perdas futuras. No widget, calculamos também USD de queda em relação ao pico, separadamente do percentual (os máximos podem ocorrer em instantes distintos). Sharpe estimado de uma série curta ou muito autocorrelacionada pode ser enganoso. A extrapolação por raiz do tempo exige hipóteses sobre a dinâmica dos retornos; por isso não anualizaremos métricas dessas séries sintéticas curtas.

## 6. Laboratório aplicado — Pesquisa de funding fora da amostra

Voltando à Aula 18: uma posição long spot/short perp recebe funding quando a taxa é positiva na convenção adotada. Mas seu resultado inclui também o movimento do basis e os custos de montar, manter e fechar a carteira.

Considere a pergunta: **uma estimativa elevada do próximo funding ajudaria a distinguir intervalos economicamente favoráveis para essa carteira, depois dos custos?** É uma hipótese empírica, não uma conclusão.

### Definir o alvo e a regra antes de olhar o resultado

Em cada janela de 8h, suponha que se observe, antes de uma decisão, uma estimativa do funding do próximo evento. Os mercados spot e perp podem ser negociados imediatamente depois dessa observação. Se a estimativa atingir um limiar $h$ em bps, o exercício simula a entrada de long spot e short perp de 0,2 BTC cada; encerra ambas logo após o evento. Se não atingir, não há operação naquele intervalo. Os intervalos não se sobrepõem e não carregam posições entre si.

A variável usada como feature é a **estimativa** observada antes da entrada. O alvo financeiro para a operação, conhecido apenas depois, é o resultado líquido daquela carteira. Um modelo de previsão de funding poderia também ter como alvo estatístico a taxa realizada, mas acertar essa taxa por si só não garante bom P&L. O alvo da pesquisa deve corresponder à hipótese econômica.

No exercício, o notional de cobrança em todos os eventos é US$ 10.000. A taxa realizada de +6 bps implica +US$ 6 de funding para o short perp. Se o basis (perp menos spot) abre 15 USD/BTC enquanto a carteira está montada, o P&L conjunto de preço é −US$ 3 (0,2 × −15). Se os custos estipulados são US$ 5, o resultado líquido é −US$ 2, mesmo com funding positivo. O basis final e funding realizado não entram no sinal anterior ao evento.

### Separação cronológica, calibração e teste

O primeiro período é usado para comparar limiares candidatos definidos previamente. Escolhemos no exercício aquele com o maior P&L líquido no treino, entre um conjunto finito e uma alternativa que permite não operar. Depois congelamos esse limiar e aplicamos a mesma regra ao período seguinte. Não podemos alterar a decisão retroativamente ao descobrir o resultado do teste.

<!-- AUTHOR: Diagrama de linha do tempo com treino e teste contíguos. Dentro do treino, comparar candidatos; no limite, marcar "congelar parâmetro"; no teste, aplicar somente o parâmetro selecionado sem volta ao treino. Em um mini esquema separado de walk-forward, mostrar três janelas de treino expansivas ou móveis e seus blocos de teste não sobrepostos, cada treino termina antes do respectivo teste. Não sugerir que janela futura informa a anterior. -->

Em uma pesquisa maior, é possível usar janelas de treino e validação anteriores para escolher um modelo, preservando um teste final. Em *walk-forward*, cada reavaliação/calibração ocorre apenas com o passado disponível naquele momento e o modelo é aplicado ao bloco futuro correspondente. Se os alvos de exemplo se estendem por vários períodos, também é preciso impedir que dados rotulados com resultados futuros ultrapassem o corte de treino. Separação aleatória comum pode ser inadequada para séries temporais.

```aqf-widget
schema_version: '1.0'
id: quant-funding-train-test
type: financial-simulator
title: 'Funding: escolher no treino, avaliar no teste'
learning_objective: Construir seleção cronológica de um limiar por resultado líquido, congelá-lo para avaliação
  fora da amostra e identificar fragilidade.
instruction: Altere o custo de cada ciclo e examine um limiar manual. Observe o parâmetro selecionado exclusivamente
  no treino e seu resultado congelado no teste.
data:
  kind: hypothetical
  quantity_BTC: 0.2
  notional_at_each_funding_USD: 10000
  event_interval_hours: 8
  candidates_bps:
  - 0
  - 2
  - 4
  - 6
  - 8
  - 10
  - 12
  - 14
  training:
  - interval: 1
    estimated_bps: 0
    realized_bps: 0
    basis_change_USD_per_BTC: 10
  - interval: 2
    estimated_bps: 2
    realized_bps: 1
    basis_change_USD_per_BTC: 15
  - interval: 3
    estimated_bps: 4
    realized_bps: 3
    basis_change_USD_per_BTC: 25
  - interval: 4
    estimated_bps: 6
    realized_bps: 7
    basis_change_USD_per_BTC: -10
  - interval: 5
    estimated_bps: 8
    realized_bps: 9
    basis_change_USD_per_BTC: -5
  - interval: 6
    estimated_bps: 10
    realized_bps: 11
    basis_change_USD_per_BTC: -10
  - interval: 7
    estimated_bps: 12
    realized_bps: 12
    basis_change_USD_per_BTC: 20
  - interval: 8
    estimated_bps: 4
    realized_bps: 2
    basis_change_USD_per_BTC: 20
  - interval: 9
    estimated_bps: 6
    realized_bps: 6
    basis_change_USD_per_BTC: -5
  - interval: 10
    estimated_bps: 8
    realized_bps: 7
    basis_change_USD_per_BTC: -15
  - interval: 11
    estimated_bps: 10
    realized_bps: 10
    basis_change_USD_per_BTC: 10
  - interval: 12
    estimated_bps: 12
    realized_bps: 11
    basis_change_USD_per_BTC: 0
  test:
  - interval: 13
    estimated_bps: 0
    realized_bps: 1
    basis_change_USD_per_BTC: -5
  - interval: 14
    estimated_bps: 2
    realized_bps: 2
    basis_change_USD_per_BTC: -5
  - interval: 15
    estimated_bps: 4
    realized_bps: 4
    basis_change_USD_per_BTC: -10
  - interval: 16
    estimated_bps: 6
    realized_bps: 3
    basis_change_USD_per_BTC: 10
  - interval: 17
    estimated_bps: 8
    realized_bps: 2
    basis_change_USD_per_BTC: 25
  - interval: 18
    estimated_bps: 10
    realized_bps: 0
    basis_change_USD_per_BTC: 40
  - interval: 19
    estimated_bps: 12
    realized_bps: -3
    basis_change_USD_per_BTC: 50
  - interval: 20
    estimated_bps: 4
    realized_bps: 5
    basis_change_USD_per_BTC: -15
  - interval: 21
    estimated_bps: 6
    realized_bps: 4
    basis_change_USD_per_BTC: 5
  - interval: 22
    estimated_bps: 8
    realized_bps: 1
    basis_change_USD_per_BTC: 30
  - interval: 23
    estimated_bps: 10
    realized_bps: -1
    basis_change_USD_per_BTC: 35
  - interval: 24
    estimated_bps: 12
    realized_bps: -4
    basis_change_USD_per_BTC: 45
assumptions:
- 24 intervalos consecutivos sintéticos de 8h, 12 treino (1..12), 12 teste futuro (13..24), sem sobreposição. Os
  dados de cada intervalo contêm uma estimativa de funding observada antes da entrada (estimated_bps), o funding
  final realizado (realized_bps) e a mudança de basis entre entrada e saída (perp−spot, USD/BTC), ambos conhecidos
  somente após a decisão. Regimes distintos criados propositalmente; não evidência empírica.
- Regra abre uma carteira long 0,2 BTC spot / short perp linear 0,2 BTC por apenas um intervalo se estimated_bps>=limiar,
  fecha ambas pernas logo após o evento e fica flat entre ciclos, sem sobreposição; intervalos adjacentes abstraem
  o tempo mínimo de fechamento/reabertura. Supor fills integrais e simultâneos por perna, funding mark 50.000 USD/BTC
  (notional 10.000), recursos e margens sempre disponíveis, sem liquidação; realizar P&L de basis mesmo se ambos
  preços mudarem juntos. Não modelar trajetória, contraparte ou alavancagem.
- Custo por ciclo fixo em USD quando opera, representa hipótese agregada de taxas, slippage e financiamento de entrada/manutenção/saída;
  não deduzir novamente. Quando não atua, zero. Não usar taxa estimada como recebimento; fluxo do short usa taxa
  realizada. Não calcular retorno sobre capital porque margem e patrimônio necessários não estão modelados.
- 'Candidatos fixos 0, 2, 4, 6, 8, 10, 12, 14 bps por 8h, com 14 representando nenhuma operação no conjunto (máximo
  estimado 12). Critério: maior soma líquida no treino; em empate exato escolher maior limiar (regra pré-definida,
  menos oportunidades dentro do conjunto). Congelar esse parâmetro e avaliar na janela teste. Limiar manual permite
  visualização de sensibilidade; olhar os resultados testados para escolher limiar é contaminação do teste, não
  avaliação independente. Custo é cenário hipotético, não hiperparâmetro otimizado; mudar custo após examinar teste
  igualmente deixa de preservar holdout.'
inputs:
- id: manual_threshold
  label: Limiar manual (sensibilidade, não seleção OOS)
  type: slider
  unit: bps/8h
  min: 0
  max: 14
  step: 2
  default: 6
- id: cycle_cost
  label: Custo agregado por ciclo operado
  type: slider
  unit: USD/ciclo
  min: 0
  max: 15
  step: 1
  default: 5
model:
  definitions:
  - symbol: manual_threshold
    unit: bps/8h
    meaning: Candidato exibido manualmente
  - symbol: cycle_cost
    unit: USD/ciclo
    meaning: Custo total estipulado por trade completo
  - symbol: candidates
    unit: bps/8h[]
    meaning: Lista fixa de limiares candidatos
  - symbol: training
    unit: registros
    meaning: Dados sintéticos treino
  - symbol: test
    unit: registros
    meaning: Dados sintéticos teste
  - symbol: quantity
    unit: BTC
    meaning: Quantidade absoluta por perna
  - symbol: funding_notional
    unit: USD
    meaning: Notional comum dos eventos
  - symbol: train_stats
    unit: registros
    meaning: Resultado/número de ciclos por candidato no treino
  - symbol: test_stats
    unit: registros
    meaning: Resultado/número de ciclos por candidato no teste, somente sensibilidade
  - symbol: chosen
    unit: bps/8h
    meaning: Limiar selecionado estritamente pelo treino
  - symbol: train_selected
    unit: USD
    meaning: P&L líquido treino do escolhido
  - symbol: test_selected
    unit: USD
    meaning: P&L líquido teste do escolhido congelado
  - symbol: train_trades
    unit: ciclos
    meaning: Operações treino do escolhido
  - symbol: test_trades
    unit: ciclos
    meaning: Operações teste do escolhido
  - symbol: manual_train
    unit: USD
    meaning: P&L treino limiar manual
  - symbol: manual_test
    unit: USD
    meaning: P&L teste limiar manual (exploração)
  - symbol: manual_train_trades
    unit: ciclos
    meaning: Operações treino do manual
  - symbol: manual_test_trades
    unit: ciclos
    meaning: Operações teste do manual
  expressions:
  - target: candidates
    formula: data.candidates_bps (literal)
  - target: training
    formula: data.training (literal)
  - target: test
    formula: data.test (literal)
  - target: quantity
    formula: '0.2'
  - target: funding_notional
    formula: '10000'
  - target: train_stats
    formula: Para cada h em candidates calcular STATS(training,h,cycle_cost) conforme ALGORITMO em behavior.update;
      armazenar associado a h.
  - target: chosen
    formula: Selecionar maior P&L líquido em train_stats; em empate, maior h. NÃO ler test_stats ou manual_threshold
      nesta escolha.
  - target: test_stats
    formula: APÓS chosen determinado, para h em candidates calcular STATS(test,h,cycle_cost); armazenar associado
      a h. Resultados além de chosen são apenas análise de sensibilidade retrospectiva.
  - target: train_selected
    formula: train_stats[chosen].net
  - target: test_selected
    formula: test_stats[chosen].net
  - target: train_trades
    formula: train_stats[chosen].count
  - target: test_trades
    formula: test_stats[chosen].count
  - target: manual_train
    formula: train_stats[manual_threshold].net
  - target: manual_test
    formula: test_stats[manual_threshold].net
  - target: manual_train_trades
    formula: train_stats[manual_threshold].count
  - target: manual_test_trades
    formula: test_stats[manual_threshold].count
visualization:
  kind: funding-chronological-holdout
  layout: 'Linha de tempo 1..24, separar treino 1..12 e teste 13..24 com divisória rotulada; sobre os intervalos,
    gráfico de estimado e realizado em bps/8h, eixo fixo −5..15, estimado observado antes e realizado depois (dois
    marcadores/séries com legenda), destacar linha do limiar escolhido pelo treino e posição elegível por estimated_bps,
    não por realizado. Segundo painel: gráfico de barras agrupadas P&L líquido versus candidato, eixo fixo −220..90
    USD e zero marcado, 8 candidatos igualmente espaçados 0..14 bps. Treino e teste rotulados, teste de candidatos
    não escolhidos explicitamente "sensibilidade retrospectiva, não seleção"; marcador único chosen determinado
    pelo treino; destaque separado do limiar manual. Se coincidirem apresentar os dois rótulos legíveis. Card principal
    "Selecionado no treino" com chosen e train_selected; "Aplicado sem recalibrar" com test_selected e counts. Card
    secundário "Exploração manual" com manual_train/test e counts; mudar manual não pode alterar principal. Tabela
    expansível 24 linhas com estimado, realizado, variação de basis, indicador de trade pelo chosen, funding, P&L
    basis, custo e líquido naquela regra (0 se não opera), separação de períodos e totais reconciliados. Sem taxa
    de retorno ou Sharpe. Mostrar alternativa 14 = sem trades neste conjunto. Mobile empilhar, sem depender de hover.'
outputs:
- id: chosen
  variable: chosen
  label: Limiar selecionado no treino
  unit: bps/8h
  decimals: 0
- id: train-selected
  variable: train_selected
  label: P&L treino — selecionado
  unit: USD
  decimals: 2
- id: test-selected
  variable: test_selected
  label: P&L teste — congelado
  unit: USD
  decimals: 2
- id: train-trades
  variable: train_trades
  label: Ciclos treino — selecionado
  unit: ciclos
  decimals: 0
- id: test-trades
  variable: test_trades
  label: Ciclos teste — congelado
  unit: ciclos
  decimals: 0
- id: manual-train
  variable: manual_train
  label: P&L treino — manual
  unit: USD
  decimals: 2
- id: manual-test
  variable: manual_test
  label: P&L teste — sensibilidade manual
  unit: USD
  decimals: 2
- id: manual-train-trades
  variable: manual_train_trades
  label: Ciclos treino — manual
  unit: ciclos
  decimals: 0
- id: manual-test-trades
  variable: manual_test_trades
  label: Ciclos teste — manual
  unit: ciclos
  decimals: 0
behavior:
  update: 'ALGORITMO STATS(D,h,c): iniciar net=0,count=0,rows=[]; para cada linha j de D em ordem cronológica, trade
    = estimated_bps[j]>=h. Se trade: fund=funding_notional*realized_bps[j]/10000; basis=−quantity*basis_change_USD_per_BTC[j];
    fee=c; pnl=fund+basis−fee; count+=1. Senão fund=basis=fee=pnl=0. Somar net+=pnl; guardar linha com trade e todos
    componentes. Retornar net,count,rows. Calcular para cada h treino, escolher exclusivamente por net maior e desempate
    h maior, depois computar teste e apresentar chosen fixo. Se manual muda, nenhuma alteração em chosen ou seus
    resultados; apenas destacar linha e valores manuais. Se cost muda, reiniciar toda hipótese e recalibrar no treino,
    nunca maximizar resultado de teste; rotular "novo cenário de custos, não validação independente se escolhido
    após examinar teste". Reset 6/5. Todas as 24 linhas fixas e sem aleatoriedade; não misturar j de períodos. Sem
    execução real; exibir sinais negativos e zero. Não usar valores arredondados para seleção.'
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão custo USD 5, limiar manual 6.
  question: O melhor limiar do treino se mantém lucrativo no teste?
  expected_insight: Escolhido 6 bps, treino +36 em 8 ciclos, teste congelado −86 em 8 ciclos. Regime mudou.
- action: Altere manual para 14 sem mudar custo.
  question: Isso melhora a validação do parâmetro escolhido?
  expected_insight: Não. Manual não opera em nenhum período, mas chosen permanece 6 e teste congelado −86. Escolher
    14 após ver teste seria nova seleção.
- action: Reduza custo a zero.
  question: O resultado fora da amostra muda de sinal?
  expected_insight: Chosen 6, treino +76 e teste congelado −46; nesse exemplo a falha não se deve apenas a custos.
- action: Aumente custo a USD 10.
  question: Por que o treino pode optar por não operar?
  expected_insight: Melhor net treino zero, desempate para limiar 14; teste congelado sem operações, zero. É um
    resultado do modelo e corpus, não recomendação.
fallback:
  description: Custo USD 5, manual 6 bps. Treino 12 oportunidades, chosen 6, 8 ciclos, P&L líquido +36 USD. Teste
    seguinte, mesma regra, 8 ciclos, −86 USD. Manual coincide com escolhido. Estimado é informação de entrada; realizados
    e basis final só para P&L. Candidatos alternativos teste apenas sensibilidade.
  default_inputs:
    manual_threshold: 6
    cycle_cost: 5
  default_outputs:
    chosen: 6
    train_selected: 36
    test_selected: -86
    train_trades: 8
    test_trades: 8
    manual_train: 36
    manual_test: -86
    manual_train_trades: 8
    manual_test_trades: 8
  alternative_text: O limiar escolhido no treino produz lucro de USD 36 no conjunto inicial e perda de USD 86 no
    teste, sem alterar o parâmetro. O exemplo demonstra degradação fora da amostra e não estima performance real.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      manual_threshold: 6
      cycle_cost: 5
    expected:
      chosen: 6
      train_selected: 36
      test_selected: -86
      train_trades: 8
      test_trades: 8
      manual_train: 36
      manual_test: -86
    tolerance: 1.0e-06
  - name: zero_cost
    inputs:
      manual_threshold: 0
      cycle_cost: 0
    expected:
      chosen: 6
      train_selected: 76
      test_selected: -46
      manual_train: 68
      manual_test: -27
      manual_train_trades: 12
      manual_test_trades: 12
    tolerance: 1.0e-06
  - name: manual_no_trade
    inputs:
      manual_threshold: 14
      cycle_cost: 5
    expected:
      chosen: 6
      train_selected: 36
      test_selected: -86
      manual_train: 0
      manual_test: 0
      manual_train_trades: 0
      manual_test_trades: 0
    tolerance: 1.0e-06
  - name: tie_select_no_trade
    inputs:
      manual_threshold: 8
      cycle_cost: 10
    expected:
      chosen: 14
      train_selected: 0
      test_selected: 0
      train_trades: 0
      test_trades: 0
      manual_train: 0
      manual_test: -110
      manual_train_trades: 6
      manual_test_trades: 6
    tolerance: 1.0e-06
  - name: max_cost
    inputs:
      manual_threshold: 12
      cycle_cost: 15
    expected:
      chosen: 14
      train_selected: 0
      test_selected: 0
      manual_train: -11
      manual_test: -56
      manual_train_trades: 2
      manual_test_trades: 2
    tolerance: 1.0e-06
  - name: manual_four
    inputs:
      manual_threshold: 4
      cycle_cost: 0
    expected:
      chosen: 6
      train_selected: 76
      test_selected: -46
      manual_train: 72
      manual_test: -32
      manual_train_trades: 10
      manual_test_trades: 10
    tolerance: 1.0e-06
  - name: all_intervals_cost_max
    inputs:
      manual_threshold: 0
      cycle_cost: 15
    expected:
      chosen: 14
      train_selected: 0
      test_selected: 0
      manual_train: -112
      manual_test: -207
      manual_train_trades: 12
      manual_test_trades: 12
    tolerance: 1.0e-06
  invariants:
  - Treino 1..12 antes do teste 13..24. Trade depende apenas de estimated_bps e limiar; nunca de realized_bps ou
    basis_change do futuro. Sem trade, fluxo líquido/custos zero; com trade, líquido=realized_bps*1 USD/bp−0,2*basis_change−cycle_cost.
  - chosen pertence a candidates, maximiza soma líquida treino com desempate maior limiar; escolher 14 garante treino/teste
    sem operações neste conjunto, razão de treino escolhido nunca negativo (por construção, não por garantia de
    mercado). Teste aplicado com mesmo chosen, e manual não altera chosen. Alterar dados teste não muda chosen.
  - P&L para cada candidato decresce linearmente com custo dado o número de ciclos; contagem independente do custo
    fixado h. Máximos/mínimos cabem nos eixos especificados. Nenhuma anualização ou promessa de lucro.
  interactions:
  - Alterar manual para diferentes candidatos e conferir que escolhido permanece; testar custo 0,5,10,15 e desempate,
    verificar linha de tempo e tabela.
  - Mostrar explicitamente teste de sensibilidade retrospectiva e destacar que não se pode usar teste para escolher
    candidato; fallback e reset.
```

No conjunto sintético, os intervalos de teste foram construídos para ter uma relação diferente entre funding estimado e resultado econômico. Isso ilustra que uma regra pode maximizá-lo no treino e falhar após a mudança de regime. Não é demonstração de que funding seja ou não previsível no mercado real.

O gráfico de sensibilidade do teste é apenas um instrumento pedagógico para observar fragilidade. **Examinar o teste para trocar o limiar já é usar esse período para seleção.** Uma nova avaliação independente seria necessária. O botão de referência de teste congelado deve permanecer determinado apenas pelo treino. Mesmo um teste favorável não elimina risco de seleção, simulação incompleta e incerteza estatística.

## 7. Do modelo de pesquisa à realidade de uma mesa

Antes de converter uma hipótese em software de execução, é necessário especificar e testar o que a estratégia exige do mercado e o que a mesa consegue oferecer.

| Dimensão | Perguntas concretas |
|---|---|
| Dados | Histórico de instrumentos, eventos de funding, timestamps de origem e recepção, dados faltantes, precisão, normalização de unidades e histórico de mudanças de regras. |
| Economia | A hipótese continua coerente com spread executável, fees, financiamento, empréstimo, funding real, custo de movimentar inventário e uso de capital? |
| Robustez | Desempenho em regimes distintos, estabilidade em parâmetros vizinhos, testes temporais, quantidade de tentativas, sensibilidade a custos e capacidade. |
| Execução | O sinal gera alvo ou ordem? Qual a posição confirmada? Como tratar fills parciais, ordens pendentes, dados obsoletos, latência e reconciliação? |
| Risco | Limites por instrumento e venue, margem, concentração, inventário, perdas, exposição residual, divergências de posição e condições de interrupção segura. |

Uma etapa de *paper trading* avalia o comportamento de sinais e ordens simuladas com dados contemporâneos sem realizar negócios. Um modo *shadow* também pode executar os cálculos e registrar decisões sem enviar ordens. Nenhum dos dois demonstra integralmente qualidade de fills, impacto ou comportamento da contraparte; essas limitações devem permanecer explícitas. Monitoramento compara sinal estimado, posição-alvo, posição real, preço de referência, preços executados e P&L reconciliado.

O essencial é manter uma separação auditável: **pesquisa calcula uma decisão; execução gerencia ordens e fills; risco e contabilidade verificam as consequências**. Não se trata de apenas colocar um notebook em produção. A próxima aula tratará da arquitetura dos sistemas que sustentam esse processo.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Um sinal de retorno esperado positivo é um lucro. | Depende de posição, custos, erro de previsão e capacidade de execução. |
| Diferença de mids é arbitragem garantida. | Usar bid/ask e profundidade das pernas, custos, inventário, risco e sincronismo. |
| Um novo sinal comprado significa sempre comprar novamente. | Ordens alteram a posição até o alvo, considerando posições e ordens pendentes. |
| Um modelo sofisticado ou Sharpe alto prova robustez. | Avaliar qualidade de dados, risco, seleção de modelos, validação temporal e custos. |
| Funding alto é suficiente para decidir entrada. | A economia inclui basis, funding realizado, custos e restrições; o estimado é incerto. |
| Ajustar no teste e publicar esse mesmo resultado é fora da amostra. | O período consultado para seleção torna-se parte da pesquisa; reservar nova amostra independente. |

## 9. Knowledge Check

```aqf-quiz
schema_version: '1.0'
id: lesson-knowledge-check
title: Teste sua compreensão
intro: Use somente as premissas explícitas de cada cenário. Dados, estratégias e resultados são hipotéticos.
questions:
- id: signal-vs-position
  type: single-choice
  learning_objective: Distinguir sinal de ordem e alvo.
  prompt: Uma regra define posição-alvo de +0,2 BTC e a carteira já está +0,2 BTC sem ordens pendentes. Qual é a
    alteração necessária?
  options:
  - id: a
    label: Comprar novamente 0,2 BTC sempre que o sinal permanece positivo.
  - id: b
    label: Nenhuma alteração, pois a exposição atual já coincide com o alvo.
  - id: c
    label: Vender sempre 0,2 BTC para zerar a posição.
  answer:
    correct_ids:
    - b
    explanation: O sinal informa o alvo; a ordem necessária depende da diferença entre exposição-alvo e atual.
  feedback:
    correct: Correto. O sinal informa o alvo; a ordem necessária depende da diferença entre exposição-alvo e atual.
    incorrect: Não confunda uma decisão de manter exposição com uma nova entrada.
- id: executable-spread
  type: numeric
  learning_objective: Calcular spread líquido executável.
  prompt: A mesa pode comprar 0,2 BTC a 50.020 USD/BTC e vender 0,2 BTC a 50.100 USD/BTC. Suponha execução integral
    e simultânea, custo total USD 12 nas duas pernas e recomposição USD 5. Qual o P&L líquido assinado em USD?
  answer:
    expected_value: -1
    unit: USD
    tolerance: 1.0e-06
    explanation: Gross=0,2×(50.100−50.020)=16; net=16−12−5=−1.
  feedback:
    correct: Correto. Gross=0,2×(50.100−50.020)=16; net=16−12−5=−1.
    incorrect: Use preços executados, quantidade e deduza os dois custos.
- id: market-making
  type: single-choice
  learning_objective: Identificar fonte e risco da estratégia.
  prompt: Qual é a combinação econômica mais associada ao market making?
  options:
  - id: a
    label: Obter spread esperado ao prover liquidez, sujeito a seleção adversa, inventário e execução.
  - id: b
    label: Receber necessariamente todo spread exibido sem posição residual.
  - id: c
    label: Prever obrigatoriamente o retorno de BTC para o próximo ano.
  answer:
    correct_ids:
    - a
    explanation: A provisão de liquidez busca spread mas pode ser onerada por negociações informadas e inventário.
  feedback:
    correct: Correto. A provisão de liquidez busca spread mas pode ser onerada por negociações informadas e inventário.
    incorrect: Compare a fonte de resultado com o risco assumido ao disponibilizar preços.
- id: backtest-cost
  type: numeric
  learning_objective: Calcular P&L de posição com custos de alteração.
  prompt: A carteira compra 0,2 BTC a 50.000 USD/BTC e mantém a posição durante um segundo intervalo, sem nova compra.
    Fecha a 51.000. Custo por execução 10 bps do valor transacionado. Qual resultado líquido em USD?
  answer:
    expected_value: 179.8
    unit: USD
    tolerance: 1.0e-06
    explanation: P&L de preço=200, taxa entrada 10 e saída 10,20; líquido 179,80. Não há custo de uma compra nova
      no intervalo mantido.
  feedback:
    correct: Correto. P&L de preço=200, taxa entrada 10 e saída 10,20; líquido 179,80. Não há custo de uma compra
      nova no intervalo mantido.
    incorrect: Custos incidem sobre a mudança de posição, inclusive fechamento.
- id: drawdown
  type: numeric
  learning_objective: Calcular máximo drawdown percentual amostrado.
  prompt: A trajetória de patrimônio em USD é 10.000, 10.500, 9.450, 10.200. Qual máximo drawdown percentual? Responda
    em %.
  answer:
    expected_value: 10
    unit: '%'
    tolerance: 1.0e-06
    explanation: Pico anterior 10.500; queda até 9.450 = 1.050/10.500 = 10%.
  feedback:
    correct: Correto. Pico anterior 10.500; queda até 9.450 = 1.050/10.500 = 10%.
    incorrect: Use o maior patrimônio anterior à observação, não apenas o inicial.
- id: funding-label-leakage
  type: single-choice
  learning_objective: Reconhecer informação futura no sinal.
  prompt: Uma decisão às 08h usa como feature o funding final que será liquidado às 16h, mas esse valor só é conhecido
    às 16h. Qual o problema?
  options:
  - id: a
    label: Apenas custo baixo demais, podendo corrigir elevando as taxas.
  - id: b
    label: Não existe problema porque todos os eventos estão datados.
  - id: c
    label: 'Look-ahead bias: a feature utiliza dado indisponível às 08h.'
  answer:
    correct_ids:
    - c
    explanation: Um backtest temporalmente correto só usa na decisão informações publicadas ou observadas até aquele
      instante.
  feedback:
    correct: Correto. Um backtest temporalmente correto só usa na decisão informações publicadas ou observadas até
      aquele instante.
    incorrect: Compare o timestamp em que o dado existe com o momento da decisão.
- id: funding-net
  type: numeric
  learning_objective: Decompor carry no ciclo.
  prompt: Carteira long spot/short perp de 0,2 BTC recebe funding realizado de +8 bps sobre USD 10.000. Basis perp
    menos spot abre 20 USD/BTC durante o ciclo; custo total USD 5. Qual P&L líquido em USD?
  answer:
    expected_value: -1
    unit: USD
    tolerance: 1.0e-06
    explanation: Funding=8; basis=−0,2×20=−4; net=8−4−5=−1.
  feedback:
    correct: Correto. Funding=8; basis=−0,2×20=−4; net=8−4−5=−1.
    incorrect: Funding positivo é apenas uma contribuição; abertura do basis prejudica short perp contra long spot.
- id: holdout
  type: single-choice
  learning_objective: Distinguir validação temporal de otimização ex post.
  prompt: Escolhe-se h=6 no treino, mas no teste h=10 teria resultado superior. Qual interpretação é correta?
  options:
  - id: a
    label: O teste congelado continua sendo o de h=6. Escolher h=10 a partir desse período exige nova avaliação
      independente.
  - id: b
    label: Substituir h=6 por h=10 e publicar o resultado do mesmo teste como não visto.
  - id: c
    label: A regra garante lucro futuro se pelo menos um candidato foi positivo.
  answer:
    correct_ids:
    - a
    explanation: Consultar o teste para escolher parâmetro o transforma em parte da pesquisa; o resultado não permanece
      independente.
  feedback:
    correct: Correto. Consultar o teste para escolher parâmetro o transforma em parte da pesquisa; o resultado não
      permanece independente.
    incorrect: Qual informação existia quando o limiar foi congelado?
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
- Gabarito b, −1, a, 179,80, 10, c, −1, a. Tolerâncias absolutas conforme respostas numéricas.
- Aceitar sinal e vírgula ou ponto decimal inequívoco, entrada vazia não é zero.
- Exibir explicação após tentativa explícita; retry e alternativa impressa/não JS com gabarito separado.
```

## 10. Key Takeaways

- O encadeamento hipótese → feature → sinal → posição → execução → avaliação precisa ser verificável.
- Estratégias diferem pela fonte esperada de resultado e pelos riscos, não pela sofisticação do algoritmo.
- Um spread deve ser medido a preços executáveis e no tamanho pretendido, incluindo custos e recomposição de inventário.
- Backtest exige cronologia correta, posição e caixa reconciliáveis, custos sobre transações e métricas proporcionais ao risco.
- A avaliação fora da amostra deve preservar parâmetros e informações disponíveis em cada instante; um teste favorável não garante robustez.
- O modelo só faz sentido operacionalmente se dados, liquidez, gestão de risco e sistemas sustentarem a hipótese.

**Próxima aula — Arquitetura de execução eletrônica:** como conectar market data, estratégia, gestão de ordens, execução, risco e pós-trade em sistemas confiáveis.

## 11. Referências

- Liu, Y.; Tsyvinski, A. (2021). [Risks and Returns of Cryptocurrency](https://www.nber.org/papers/w24877), Review of Financial Studies, 34(6), 2689–2727. Estudo de hipóteses de retorno e momentum em amostra histórica de cripto; o link aponta à versão de trabalho e à publicação.
- Makarov, I.; Schoar, A. (2020). [Trading and Arbitrage in Cryptocurrency Markets](https://doi.org/10.1016/j.jfineco.2019.07.001), Journal of Financial Economics, 135(2), 293–319. Segmentação entre mercados e limites à convergência de preços.
- Bailey, D. H.; Borwein, J.; López de Prado, M.; Zhu, Q. J. (2017). [The Probability of Backtest Overfitting](https://doi.org/10.21314/jcf.2016.322), Journal of Computational Finance. Risco de ajustar estratégias a resultados passados e fragilidade de seleção.
- Lo, A. W. (2002). [The Statistics of Sharpe Ratios](https://rpc.cfainstitute.org/research/financial-analysts-journal/2002/the-statistics-of-sharpe-ratios), Financial Analysts Journal, 58(4). Estimação e limitações de anualização sob diferentes estruturas de dependência dos retornos.
- Ackerer, D.; Hugonnier, J.; Jermann, U. (2026). [Perpetual Futures Pricing](https://doi.org/10.1111/mafi.70018), Mathematical Finance, 36(3), 481–499. Economia de preços e funding de contratos perpétuos, conforme Aula 18.

<!-- AUTHOR: Aula 19 v0.1.0. Design System v1.1.0, Lesson Specification e Lesson Template v2.0.0, schema técnico 1.0. Fontes verificadas em 28/12/2026. Mercados, séries, negócios, custos e resultados dos três simuladores são inteiramente sintéticos, sem qualquer política, instituição ou dados privados. Não interpretar resultados como recomendação, evidência estatística ou performance real. HTML e QA de interação posteriores. -->
