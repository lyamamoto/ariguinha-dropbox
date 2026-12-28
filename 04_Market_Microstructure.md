---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 1
week_title: "Market Foundations"
lesson_number: 4
lesson_id: "aqf-w01-l04"
title: "Microestrutura de mercado"
version: "0.1.0"
status: "draft"
guiding_question: "Por que duas ordens para negociar o mesmo ativo podem produzir execuções tão diferentes?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l02", "aqf-w01-l03"]
learning_objectives:
  - "Interpretar o livro de ofertas, as cotações, os negócios e as regras de prioridade."
  - "Distinguir ordens a mercado e limitadas, execução agressiva e passiva, e instruções de validade."
  - "Medir spread, preço médio, custo de execução e profundidade em um exemplo concreto."
  - "Explicar por que a posição na fila, a informação e a latência influenciam a execução."
estimated_minutes:
  guided_study: 45
  independent_reading: 60
  labs_and_exercises: 35
  review_or_mentoring: 25
next_lesson_id: "aqf-w01-l05"
tags: ["microestrutura", "order book", "matching", "liquidez", "spread", "slippage", "market data", "latência"]
---

# Microestrutura de mercado

## 1. Motivação — O preço que aparece na tela é o preço que você paga?

Imagine que uma ação esteja cotada perto de R$ 100. Um investidor envia uma ordem para comprar 100 ações. Outro, no mesmo instante, pretende comprar 10 mil.

Ambos querem o mesmo ativo e estão olhando para o mesmo mercado. No entanto, o primeiro pode conseguir executar integralmente por aproximadamente R$ 100 por ação, enquanto o segundo precisa aceitar preços maiores para completar sua compra — ou acaba sem executar tudo.

Para compreender essa diferença, não basta conhecer o valor econômico da ação. Precisamos entender **como o mercado transforma intenções de compra e venda em negócios**.

Esse é o objeto da microestrutura de mercado: as regras, os mecanismos, os participantes e a informação que determinam a negociação efetiva dos ativos.

Usaremos livros de ofertas e instrumentos fictícios, com valores em reais, para aprender o funcionamento de um mercado eletrônico contínuo. As regras específicas variam entre venues e instrumentos; os exemplos não descrevem recomendações de negociação.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Interpretar o livro de ofertas, as cotações, os negócios e as regras de prioridade.
- Distinguir ordens a mercado e limitadas, execução agressiva e passiva, e instruções de validade.
- Medir spread, preço médio, custo de execução e profundidade em um exemplo concreto.
- Explicar por que a posição na fila, a informação e a latência influenciam a execução.

**Pré-requisitos:** Aulas 01 a 03.

## 3. A anatomia de um livro de ofertas

Na Aula 01, entendemos que uma compra pode consumir ofertas de venda em preços sucessivamente maiores. Agora, vamos olhar para o estado do mercado **antes de qualquer negócio**.

Considere este livro de ofertas centralizado (*central limit order book*, CLOB), em uma venue fictícia:

| Compras (*bids*) | Quantidade (ações) | Vendas (*asks*) | Quantidade (ações) |
|---:|---:|---:|---:|
| R$ 99,90 | 300 | R$ 100,10 | 300 |
| R$ 99,80 | 500 | R$ 100,20 | 400 |
| R$ 99,60 | 700 | R$ 100,40 | 800 |

Cada linha agrega as ordens disponíveis naquele preço. A melhor compra (*best bid*) é a de maior preço, R$ 99,90; a melhor venda (*best ask*) é a de menor preço, R$ 100,10. Juntas, formam o **BBO** (*best bid and offer*).

O **spread** é a diferença entre os dois preços:

- Spread absoluto: R$ 100,10 − R$ 99,90 = R$ 0,20 por ação.
- Preço médio entre as pontas (*mid-price*, ou *mid*): (R$ 99,90 + R$ 100,10)/2 = R$ 100,00.
- Spread relativo: R$ 0,20/R$ 100,00 = 0,20% = 20 bps.

O mid é uma referência de preço, não uma oferta de execução. Neste livro, não há ninguém vendendo a R$ 100,00 nem comprando a R$ 100,00.

A quantidade presente em cada preço é a **profundidade** (*depth*) daquele nível. A primeira linha de cada lado é o *top of book*; as demais compõem níveis adicionais de profundidade.

Duas regras do instrumento também importam: o *tick size* é o menor incremento válido de preço; o *lot size* ou incremento de quantidade determina as quantidades negociáveis conforme as regras daquele mercado. Por exemplo, nosso livro didático usa ticks de R$ 0,10 e ordens em múltiplos de 100 ações — isso não é uma regra universal para ações.

### Quem tem prioridade?

Em um mecanismo de **prioridade preço-tempo**, a compra de maior preço e a venda de menor preço têm precedência. Dentro do mesmo preço, a oferta mais antiga é atendida primeiro (*first in, first out*, FIFO).

Imagine que as 300 ações disponíveis a R$ 100,10 sejam compostas por duas ordens: uma de 200 ações enviada primeiro e outra de 100 ações enviada depois. Uma compra agressiva de 200 ações executaria integralmente a primeira ordem, deixando as 100 ações da segunda disponíveis nesse preço.

O sistema que aplica essas regras e cruza ordens compatíveis é o *matching engine*. Usaremos preço-tempo em toda a aula, mas existem outros mecanismos, como alocação proporcional (*pro rata*).

## 4. Ordens — Preço, quantidade e urgência

Uma ordem precisa indicar, no mínimo, o que se deseja negociar, de que lado (compra ou venda) e em que quantidade. Sua instrução de execução determina como o matching engine deve tratá-la.

| Tipo ou instrução | O que significa |
|---|---|
| A mercado (*market*) | Busca execução imediata nos preços disponíveis; não fixa um preço máximo de compra ou mínimo de venda. |
| Limitada (*limit*) | Fixa o máximo que o comprador aceita pagar ou o mínimo que o vendedor aceita receber. |
| Day ou GTC (*good till cancelled*) | Determina por quanto tempo o saldo não executado pode permanecer ativo, conforme as regras do mercado. |
| IOC (*immediate or cancel*) | Executa imediatamente o que for possível; cancela o saldo. |
| FOK (*fill or kill*) | Executa toda a quantidade imediatamente ou cancela a ordem inteira, sem execução parcial. |

Preço e validade são dimensões diferentes. Uma ordem limitada pode, por exemplo, ter instrução IOC. Existem também ordens condicionais, como *stop*, que disparam uma nova instrução quando uma condição é atingida.

Uma **ordem agressiva** cruza com ofertas do outro lado e consome liquidez imediatamente. Uma **ordem passiva** permanece esperando uma contraparte. Ordem limitada não é sinônimo de passiva: se seu preço já permite cruzar o livro, ela é agressiva na quantidade que executar imediatamente; o saldo pode se tornar passivo.

### Teste o matching engine

Vamos enviar ao livro inicial uma compra limitada de 900 ações a R$ 100,20.

- Executam-se as 300 ações ofertadas a R$ 100,10 (200 da primeira ordem, 100 da segunda).
- Executam-se mais 400 ações a R$ 100,20.
- As 200 ações restantes não podem ser compradas a R$ 100,40, pois o preço excede o limite. Com uma ordem Day, elas passam a figurar como uma nova oferta de compra a R$ 100,20; com IOC são canceladas; com FOK, nenhuma execução ocorre porque as 900 ações não estavam disponíveis dentro do limite.

```aqf-widget
schema_version: "1.0"
id: matching-engine
type: financial-simulator
title: "Envie uma ordem e veja o que o mercado faz"
learning_objective: "Distinguir lado, limite de preço, prioridade e validade em um livro de ofertas."
instruction: "Escolha comprar ou vender, quantidade e instrução. Observe execuções, saldo que entra no livro e saldo cancelado. Cada simulação parte do mesmo livro inicial."
data:
  kind: hypothetical
  tick_BRL: 0.10
  lot_shares: 100
  price_unit: "BRL/ação; internamente, centavos por ação"
  bids:
    - {order_id: B1, cents: 9990, shares: 100, time_rank: 1}
    - {order_id: B2, cents: 9990, shares: 200, time_rank: 2}
    - {order_id: B3, cents: 9980, shares: 500, time_rank: 3}
    - {order_id: B4, cents: 9960, shares: 700, time_rank: 4}
  asks:
    - {order_id: A1, cents: 10010, shares: 200, time_rank: 1}
    - {order_id: A2, cents: 10010, shares: 100, time_rank: 2}
    - {order_id: A3, cents: 10020, shares: 400, time_rank: 3}
    - {order_id: A4, cents: 10040, shares: 800, time_rank: 4}
assumptions:
  - "Mercado contínuo estático durante a entrada da ordem; prioridade preço-tempo e execução ao preço da oferta que já estava no livro."
  - "Sem liquidez oculta, taxas, novos eventos ou proteções de preço adicionais. Neste modelo, ordem a mercado não deixa saldo ativo, e a oferta limitada Day mantém o saldo até seu vencimento ou cancelamento."
  - "Exemplo independente das regras de uma venue específica."
inputs:
  - id: side
    label: "Lado"
    type: select
    unit: "categoria"
    options:
      - {id: buy, label: "Comprar"}
      - {id: sell, label: "Vender"}
    default: buy
  - id: order_type
    label: "Tipo de ordem"
    type: select
    unit: "categoria"
    options:
      - {id: market, label: "A mercado"}
      - {id: limit_day, label: "Limitada · Day"}
      - {id: limit_ioc, label: "Limitada · IOC"}
      - {id: limit_fok, label: "Limitada · FOK"}
    default: limit_day
  - {id: q, label: "Quantidade", type: slider, unit: "ações", min: 100, max: 1800, step: 100, default: 900}
  - {id: limit_price, label: "Preço limite (máximo na compra, mínimo na venda)", type: slider, unit: "BRL/ação", min: 99.60, max: 100.40, step: 0.10, default: 100.20}
model:
  definitions:
    - {symbol: side, unit: "categoria", meaning: "buy ou sell"}
    - {symbol: order_type, unit: "categoria", meaning: "Instrução de preço e validade"}
    - {symbol: q, unit: "ações", meaning: "Quantidade submetida"}
    - {symbol: limit_price, unit: "BRL/ação", meaning: "Limite aplicável a ordens limitadas"}
    - {symbol: limit_cents, unit: "centavos/ação", meaning: "Preço limite normalizado"}
    - {symbol: eligible, unit: "lista", meaning: "Ordens do outro lado elegíveis, ordenadas por preço e tempo"}
    - {symbol: fills, unit: "lista", meaning: "Execuções com order_id, cents e shares"}
    - {symbol: filled, unit: "ações", meaning: "Quantidade executada"}
    - {symbol: resting, unit: "ações", meaning: "Quantidade remanescente inserida no livro"}
    - {symbol: cancelled, unit: "ações", meaning: "Quantidade cancelada/não executada definitivamente no modelo"}
    - {symbol: notional, unit: "BRL", meaning: "Valor financeiro bruto efetivamente negociado; sem sinal de fluxo"}
    - {symbol: average, unit: "BRL/ação", meaning: "Preço médio ponderado da execução ou nulo se filled=0"}
    - {symbol: result_book, unit: "lista de ordens", meaning: "Estado do livro após processar a ordem"}
  expressions:
    - {target: limit_cents, formula: "round(100 * limit_price)"}
    - target: eligible
      algorithm: "Copiar as ordens do lado oposto. Para side=buy, ordenar asks por cents ascendente e time_rank ascendente; para side=sell, ordenar bids por cents descendente e time_rank ascendente. Se order_type=market, manter todas. Senão, manter somente cents<=limit_cents na compra ou cents>=limit_cents na venda."
    - target: fills
      algorithm: "Se order_type=limit_fok e soma de shares de eligible<q, retornar lista vazia sem alterar livro. Caso contrário iniciar remaining=q. Iterar eligible na ordem definida; a cada ordem, executar min(remaining, shares dessa ordem), registrar fill apenas se quantidade positiva, deduzir de remaining; interromper ao chegar a zero ou esgotar eligible."
    - target: filled
      algorithm: "Somar shares de fills; se lista vazia, retornar 0."
    - target: resting
      algorithm: "Para limit_day, q-filled; para os outros tipos, 0."
    - {target: cancelled, formula: "q - filled - resting"}
    - target: notional
      algorithm: "Somar cents*shares de fills (inteiros) e dividir por 100."
    - target: average
      algorithm: "Se filled>0, retornar notional/filled; caso contrário, null (não há preço de execução)."
    - target: result_book
      algorithm: "Partir de cópia profunda do livro inicial. Deduzir quantidades de fills das ordens originais por order_id e remover as zeradas. Se resting>0, inserir ordem OWN com resting ações, preço limit_cents, lado side e time_rank maior do que todas as ordens originais do mesmo lado. Ordenar por preço-tempo. Se FOK falhar, livro deve permanecer idêntico ao inicial."
visualization:
  kind: matching-engine-replay
  layout: "Na largura suficiente, mostrar livro inicial ordenado (bids e asks), painel de execuções e livro resultante na mesma sequência visual; no mobile, empilhar. Dentro de cada nível, detalhar ordens individuais por ordem de prioridade, por exemplo A1 (200), A2 (100). Manter bids verdes e asks em cor distinta de venda segundo Design System, com rótulos; usar destaque neutro e borda para OWN. Lista de fills na ordem temporal de execução, com order_id original, preço, quantidade e valor financeiro. Se nenhuma execução, mostrar motivo: sem preço elegível ou FOK insuficiente. No livro resultante, agregar os níveis mas permitir ver as ordens individuais; indicação de esgotado é explicativa e não representa oferta ativa. Rótulo OWN distingue saldo passivo de execução. Resumo em três barras ou segmentos de uma barra de escala q: executada, ativa no livro, cancelada; quantidades residuais zero não aparecem como segmentos. Se um lado do livro esgotar, exibir 'Sem oferta disponível' naquele lado, e não fabricar melhor preço ou spread."
  design_note: "A escolha de preço não é usada em A mercado; desabilitar o controle de limite e explicar. Ele retoma o último valor quando voltar à ordem limitada."
outputs:
  - {id: executed, variable: filled, label: "Quantidade executada", unit: "ações", decimals: 0}
  - {id: active, variable: resting, label: "Saldo ativo no livro", unit: "ações", decimals: 0}
  - {id: cancelled, variable: cancelled, label: "Saldo cancelado", unit: "ações", decimals: 0}
  - {id: average, variable: average, label: "Preço médio de execução", unit: "BRL/ação", decimals: 4}
  - {id: traded-value, variable: notional, label: "Valor financeiro negociado", unit: "BRL", decimals: 2}
behavior:
  update: "Recalcular deterministicamente a execução sobre o livro inicial sempre que qualquer controle ativo mudar; não acumular operações de simulações anteriores. Controle de limite desativado para market; preservar último valor válido. Mostrar '— (sem execução)' quando average=null, nunca preço zero, NaN ou Infinity. O valor financeiro é o desembolso bruto na compra ou recebimento bruto na venda, explicitamente rotulado. O saldo ativo constitui oferta, não posição executada. Restaurar retorna ao cenário inicial de limit_day."
  reset: true
  invalid_input: "Aceitar apenas lados e tipos previstos, q de 100 a 1800 em passos de 100, limite de 99.60 a 100.40 em ticks de 0.10; normalizar preços em centavos para comparação, sem acumular erro de ponto flutuante."
  persistence: false
experiments:
  - action: "Compare Day, IOC e FOK com compra de 900 ações a R$ 100,20."
    question: "Por que o resultado econômico depende da instrução de validade?"
    expected_insight: "Day executa 700 e deixa 200 no livro; IOC executa 700 e cancela 200; FOK cancela as 900 sem executar."
  - action: "Escolha comprar 100 ações limitadas a R$ 100,00, Day."
    question: "Uma ordem pode melhorar a cotação sem gerar um negócio?"
    expected_insight: "Sim. A nova compra fica entre as melhores pontas originais e torna-se o novo best bid; nenhum negócio foi executado."
  - action: "Escolha vender 400 ações a mercado."
    question: "De que lado do livro saem as ofertas executadas?"
    expected_insight: "Do lado comprador. Executam 100 de B1 e 200 de B2 a R$ 99,90, depois 100 de B3 a R$ 99,80."
fallback:
  description: "Compra limitada Day de 900 a R$ 100,20: A1 200 a R$ 100,10; A2 100 a R$ 100,10; A3 400 a R$ 100,20. Total 700 ações, R$ 70.110,00, média de R$ 100,1571/ação. 200 ficam em nova compra a R$ 100,20; nenhuma cancelada. Melhor venda restante R$ 100,40."
  default_inputs: {side: buy, order_type: limit_day, q: 900, limit_price: 100.20}
  default_outputs: {filled: 700, resting: 200, cancelled: 0, notional: 70110, average: 100.157142857143}
  alternative_text: "A prioridade de preço e tempo escolheu A1, A2 e A3. A ordem não passou do limite e seu saldo ativo não é uma execução."
validation:
  numerical_cases:
    - {name: day_partial, inputs: {side: buy, order_type: limit_day, q: 900, limit_price: 100.20}, expected: {filled: 700, resting: 200, cancelled: 0, notional: 70110, average: 100.157142857143}, tolerance: 0.000001}
    - {name: ioc_partial, inputs: {side: buy, order_type: limit_ioc, q: 900, limit_price: 100.20}, expected: {filled: 700, resting: 0, cancelled: 200, notional: 70110, average: 100.157142857143}, tolerance: 0.000001}
    - {name: fok_rejected, inputs: {side: buy, order_type: limit_fok, q: 900, limit_price: 100.20}, expected: {filled: 0, resting: 0, cancelled: 900, notional: 0}, tolerance: 0.000001}
    - {name: fok_complete, inputs: {side: buy, order_type: limit_fok, q: 700, limit_price: 100.20}, expected: {filled: 700, resting: 0, cancelled: 0, notional: 70110}, tolerance: 0.000001}
    - {name: passive_buy, inputs: {side: buy, order_type: limit_day, q: 100, limit_price: 100.00}, expected: {filled: 0, resting: 100, cancelled: 0, notional: 0}, tolerance: 0.000001}
    - {name: market_sell, inputs: {side: sell, order_type: market, q: 400, limit_price: 100.20}, expected: {filled: 400, resting: 0, cancelled: 0, notional: 39950, average: 99.875}, tolerance: 0.000001}
    - {name: price_time, inputs: {side: buy, order_type: market, q: 200, limit_price: 99.60}, expected: {filled: 200, resting: 0, cancelled: 0, notional: 20020, average: 100.10}, tolerance: 0.000001}
    - {name: exhausted_buy_side, inputs: {side: buy, order_type: market, q: 1800, limit_price: 99.60}, expected: {filled: 1500, resting: 0, cancelled: 300, notional: 150430, average: 100.286666666667}, tolerance: 0.000001}
    - {name: resting_sell, inputs: {side: sell, order_type: limit_day, q: 900, limit_price: 99.80}, expected: {filled: 800, resting: 100, cancelled: 0, notional: 79870, average: 99.8375}, tolerance: 0.000001}
  invariants:
    - "filled+resting+cancelled=q, todas as quantidades inteiras e não negativas; filled<=1500."
    - "Na ordem limitada, cada preço de compra <= limite e cada preço de venda >= limite."
    - "Prioridade correta, sem executar a ordem OWN contra si própria; livro resultante nunca fica cruzado (se ambos os lados existem, best bid < best ask)."
    - "Na FOK sem liquidez suficiente, fills vazio, average=null e livro inicial intacto. Em qualquer cenário sem fill, average=null."
    - "Somente limit_day pode ter resting>0; em market o preço limite não altera resultado."
  interactions:
    - "No default, verificar fills A1=200, A2=100 e A3=400; não consumir A4. OWN=200 a R$ 100,20."
    - "q=200 a mercado na compra: somente A1 executada, A2 continua íntegra; ao esgotar 1500 ações de venda não inventar nova cotação."
    - "Ao mudar side, inverter apenas o lado de consumo e adequar o significado de limite. Em passive_buy, BBO muda mas nenhuma execução é gerada."
    - "Restaurar recupera livros e valores padrão; todos os controles e rótulos funcionam por teclado e mobile."
```

Uma execução parcial (*partial fill*) não encerra necessariamente a ordem. Até receber a confirmação de cancelamento, por exemplo, o participante não deve assumir que o saldo deixou de poder ser executado.

O exemplo representa negociação contínua. Em um **leilão** (*call auction*), como pode ocorrer na abertura ou no fechamento de um pregão, as ordens são acumuladas e o sistema determina um preço de cruzamento conforme as regras do mercado, frequentemente com base no volume executável. Não se deve aplicar automaticamente a lógica contínua a um leilão.

## 5. Liquidez — Quanto é possível negociar e a que custo?

Um mercado líquido permite realizar uma negociação com relativa rapidez e com pouco deslocamento de preço. Para compreender essa característica, observe quatro dimensões:

| Dimensão | Pergunta |
|---|---|
| Spread (*tightness*) | Qual é a distância entre os melhores preços de compra e venda? |
| Profundidade (*depth*) | Quanto posso negociar nos preços disponíveis? |
| Imediatismo (*immediacy*) | Com que rapidez consigo executar a quantidade desejada? |
| Resiliência (*resiliency*) | Depois de uma perturbação temporária, o mercado consegue recompor sua liquidez e suas cotações? |

Um spread estreito pode coexistir com pouca profundidade. Um ativo pode ter grande volume negociado ao longo do dia e, neste instante, apresentar pouca liquidez disponível perto do preço atual.

### O custo que não aparece na corretagem

Compare dois livros hipotéticos para um mesmo ativo, ambos com mid de R$ 100. Um deles oferece preços próximos ao mid e boa quantidade; o outro tem spread maior e pouca quantidade na primeira oferta.

Para comparar a qualidade de execução de uma compra, consideramos o **preço médio ponderado** das execuções — cada fill contribui proporcionalmente à sua quantidade.

Se $p_k$ é o preço em BRL por ação do fill $k$ e $q_k$ sua quantidade, o preço médio $\bar p$ é:

$$
\bar p = \frac{\sum_k p_kq_k}{\sum_k q_k}
$$

Podemos medir o custo implícito da compra em relação ao mid observado antes do envio da ordem, chamado aqui de referência de chegada:

$$
C_{\mathrm{bps}}=10.000\frac{\bar p-mid}{mid}
$$

Para uma venda, invertemos o sinal do numerador: receber menos do que o mid representa custo positivo. Trata-se de uma medida baseada em uma referência definida; não é tarifa cobrada pela venue.

```aqf-widget
schema_version: "1.0"
id: execution-cost
type: financial-simulator
title: "Mesmo mid-price, custos de execução diferentes"
learning_objective: "Separar o custo de cruzar o spread do custo de consumir níveis adicionais do livro."
instruction: "Ajuste a quantidade de uma compra imediata e compare dois livros do mesmo ativo. Observe o preço médio e a parcela de custo causada pela profundidade."
data:
  kind: hypothetical
  mid_cents: 10000
  venue_a:
    best_bid_cents: 9999
    asks:
      - {cents: 10001, shares: 300}
      - {cents: 10003, shares: 400}
      - {cents: 10005, shares: 800}
  venue_b:
    best_bid_cents: 9995
    asks:
      - {cents: 10005, shares: 100}
      - {cents: 10015, shares: 200}
      - {cents: 10035, shares: 1200}
assumptions:
  - "Compra imediata, livros de venda estáticos, sem taxas nem concorrência ou latência. Ambas as venues oferecem 1.500 ações no total e têm o mesmo mid inicial."
  - "As diferenças medem custo implícito em relação ao mid; não projetam impacto posterior nem incluem despesas explícitas."
inputs:
  - {id: q, label: "Quantidade comprada", type: slider, unit: "ações", min: 100, max: 1500, step: 100, default: 600}
model:
  definitions:
    - {symbol: q, unit: "ações", meaning: "Quantidade em cada cenário independente"}
    - {symbol: mid, unit: "BRL/ação", meaning: "Mid comum fixo"}
    - {symbol: a1, unit: "ações", meaning: "Fill no primeiro ask de A"}
    - {symbol: a2, unit: "ações", meaning: "Fill no segundo ask de A"}
    - {symbol: a3, unit: "ações", meaning: "Fill no terceiro ask de A"}
    - {symbol: b1, unit: "ações", meaning: "Fill no primeiro ask de B"}
    - {symbol: b2, unit: "ações", meaning: "Fill no segundo ask de B"}
    - {symbol: b3, unit: "ações", meaning: "Fill no terceiro ask de B"}
    - {symbol: gross_a, unit: "BRL", meaning: "Valor financeiro executado em A"}
    - {symbol: gross_b, unit: "BRL", meaning: "Valor financeiro executado em B"}
    - {symbol: avg_a, unit: "BRL/ação", meaning: "Preço médio em A"}
    - {symbol: avg_b, unit: "BRL/ação", meaning: "Preço médio em B"}
    - {symbol: cost_a, unit: "BRL", meaning: "Custo de A em relação a comprar q ações no mid"}
    - {symbol: cost_b, unit: "BRL", meaning: "Custo de B em relação a comprar q ações no mid"}
    - {symbol: bps_a, unit: "bps", meaning: "Custo relativo em A"}
    - {symbol: bps_b, unit: "bps", meaning: "Custo relativo em B"}
    - {symbol: cross_a, unit: "BRL", meaning: "Custo de A se todas as ações fossem compradas no primeiro ask, em relação ao mid"}
    - {symbol: cross_b, unit: "BRL", meaning: "Custo de B se todas as ações fossem compradas no primeiro ask, em relação ao mid"}
    - {symbol: depth_a, unit: "BRL", meaning: "Custo adicional de consumir níveis em A"}
    - {symbol: depth_b, unit: "BRL", meaning: "Custo adicional de consumir níveis em B"}
    - {symbol: spread_a, unit: "bps", meaning: "Spread cotado inicial de A"}
    - {symbol: spread_b, unit: "bps", meaning: "Spread cotado inicial de B"}
  expressions:
    - {target: mid, formula: "100"}
    - {target: a1, formula: "min(q,300)"}
    - {target: a2, formula: "min(max(q-300,0),400)"}
    - {target: a3, formula: "max(q-700,0)"}
    - {target: b1, formula: "min(q,100)"}
    - {target: b2, formula: "min(max(q-100,0),200)"}
    - {target: b3, formula: "max(q-300,0)"}
    - {target: gross_a, formula: "(10001*a1 + 10003*a2 + 10005*a3)/100"}
    - {target: gross_b, formula: "(10005*b1 + 10015*b2 + 10035*b3)/100"}
    - {target: avg_a, formula: "gross_a/q"}
    - {target: avg_b, formula: "gross_b/q"}
    - {target: cost_a, formula: "(a1 + 3*a2 + 5*a3)/100"}
    - {target: cost_b, formula: "(5*b1 + 15*b2 + 35*b3)/100"}
    - {target: bps_a, formula: "10000*cost_a/(q*mid)"}
    - {target: bps_b, formula: "10000*cost_b/(q*mid)"}
    - {target: cross_a, formula: "q/100"}
    - {target: cross_b, formula: "5*q/100"}
    - {target: depth_a, formula: "cost_a-cross_a"}
    - {target: depth_b, formula: "cost_b-cross_b"}
    - {target: spread_a, formula: "2"}
    - {target: spread_b, formula: "10"}
visualization:
  kind: execution-comparison
  layout: "Dois cartões comparáveis A e B, colocados lado a lado em desktop e empilhados no mobile. Em ambos, mostre melhor bid, melhor ask, mid fixo e spread em bps; tabela ou barras por nível de ask com quantidade inicial e quantidade consumida pelo pedido q, escala comum de quantidade 0-1200 ações. Cores/rótulos separam consumido e disponível. Mostrar preço médio em R$/ação (4 casas), valor financeiro e custo relativo. Abaixo, duas barras empilhadas com eixo comum fixo 0-500 BRL: parcela de cruzar meia largura do spread (cross) e parcela adicional por profundidade (depth); rótulo com total. Se parcela zero, não representar como segmento positivo. Não desenhar uma comparação de spread como se fosse profundidade. Incluir descrição textual e tabela auxiliar quando necessário."
outputs:
  - {id: spread-a, variable: spread_a, label: "Spread cotado · A", unit: "bps", decimals: 2}
  - {id: spread-b, variable: spread_b, label: "Spread cotado · B", unit: "bps", decimals: 2}
  - {id: average-a, variable: avg_a, label: "Preço médio · A", unit: "BRL/ação", decimals: 4}
  - {id: average-b, variable: avg_b, label: "Preço médio · B", unit: "BRL/ação", decimals: 4}
  - {id: cost-a, variable: cost_a, label: "Custo em relação ao mid · A", unit: "BRL", decimals: 2}
  - {id: cost-b, variable: cost_b, label: "Custo em relação ao mid · B", unit: "BRL", decimals: 2}
  - {id: bps-a, variable: bps_a, label: "Custo relativo · A", unit: "bps", decimals: 2}
  - {id: bps-b, variable: bps_b, label: "Custo relativo · B", unit: "bps", decimals: 2}
behavior:
  update: "Recalcular ambos os livros a partir de seus estados iniciais a cada alteração de q; atualizar quantidades consumidas/remanescentes, médias, gross_a/gross_b e decomposição do custo. Exibir R$ e bps com bases explícitas; preservar mid e spread originais. Não mostrar custo implícito como uma taxa da bolsa nem oferecer recomendação de rota."
  reset: true
  invalid_input: "q inteiro de 100 a 1500 em passos de 100; nenhuma extrapolação sem liquidez."
  persistence: false
experiments:
  - action: "Reduza a compra para 100 ações."
    question: "Quanto do custo decorre de consumir níveis além do melhor ask?"
    expected_insight: "Nada nos dois livros; toda a quantidade cabe no primeiro nível. Os custos são R$ 1 em A e R$ 5 em B."
  - action: "Aumente a quantidade para 1.500 ações."
    question: "Ter o mesmo mid e a mesma quantidade total de ações disponíveis garante custos iguais?"
    expected_insight: "Não. A distribuição das ofertas por preço é muito diferente; o custo de A é R$ 55 e o de B é R$ 455."
fallback:
  description: "Com 600 ações, A executa 300 a R$ 100,01 e 300 a R$ 100,03, média R$ 100,0200, total R$ 60.012 e custo R$ 12 (2 bps). B executa 100 a R$ 100,05, 200 a R$ 100,15 e 300 a R$ 100,35, média R$ 100,2333, total R$ 60.140 e custo R$ 140 (23,33 bps). Em A o custo de cruzar o spread é R$ 6 e a parcela adicional R$ 6; em B são R$ 30 e R$ 110."
  default_inputs: {q: 600}
  default_outputs: {avg_a: 100.02, avg_b: 100.233333333333, gross_a: 60012, gross_b: 60140, cost_a: 12, cost_b: 140, bps_a: 2, bps_b: 23.333333333333, cross_a: 6, cross_b: 30, depth_a: 6, depth_b: 110, spread_a: 2, spread_b: 10}
  alternative_text: "O mesmo mid de R$ 100 gera custos distintos, porque a melhor oferta e a distribuição das quantidades por preço diferem."
validation:
  numerical_cases:
    - {name: baseline, inputs: {q: 600}, expected: {avg_a: 100.02, avg_b: 100.233333333333, gross_a: 60012, gross_b: 60140, cost_a: 12, cost_b: 140, bps_a: 2, bps_b: 23.333333333333, cross_a: 6, cross_b: 30, depth_a: 6, depth_b: 110}, tolerance: 0.000001}
    - {name: one_level, inputs: {q: 100}, expected: {avg_a: 100.01, avg_b: 100.05, cost_a: 1, cost_b: 5, depth_a: 0, depth_b: 0, bps_a: 1, bps_b: 5}, tolerance: 0.000001}
    - {name: first_level_a, inputs: {q: 300}, expected: {a1: 300, a2: 0, a3: 0, b1: 100, b2: 200, b3: 0, cost_a: 3, cost_b: 35, depth_a: 0, depth_b: 20}, tolerance: 0.000001}
    - {name: two_levels_a, inputs: {q: 700}, expected: {a1: 300, a2: 400, a3: 0, b1: 100, b2: 200, b3: 400, cost_a: 15, cost_b: 175, depth_a: 8, depth_b: 140}, tolerance: 0.000001}
    - {name: max_volume, inputs: {q: 1500}, expected: {avg_a: 100.036666666667, avg_b: 100.303333333333, cost_a: 55, cost_b: 455, bps_a: 3.666666666667, bps_b: 30.333333333333, cross_a: 15, cross_b: 75, depth_a: 40, depth_b: 380}, tolerance: 0.000001}
  invariants:
    - "a1+a2+a3=b1+b2+b3=q; cada fill limitado pela oferta de seu nível."
    - "cost=gross-q*mid=cross+depth e depth>=0 em ambos os mercados."
    - "avg_a<=avg_b em todos os cenários; a média de compra não diminui com q em um livro estático ordenado."
    - "O spread cotado inicial permanece fixo: 2 bps em A e 10 bps em B; custo em bps não é o spread cotado."
  interactions:
    - "q=100: barras de custo adicional por profundidade com valor zero real. q=1500: não restam ações nos livros de venda mostrados."
    - "As barras têm escala comum, sem recalibrar um mercado isoladamente; rótulos de preços, quantidades e unidades são legíveis."
    - "Restaurar retorna a 600 ações e valores de referência."
```

O termo **slippage** costuma designar a diferença entre o preço efetivamente executado e um preço de referência, que precisa ser especificado. Se a referência for o melhor ask no instante de chegada, no exemplo de compra o slippage corresponde à parcela adicional de profundidade por ação. Se for o mid, inclui também cruzar o spread. Em mercados reais, mudanças das cotações enquanto a ordem é processada também podem contribuir.

O consumo de ofertas durante uma ordem é uma manifestação imediata do impacto de execução. Ele não demonstra que o preço permanecerá naquele nível após o negócio. Novas ofertas podem aparecer, e ordens podem ser canceladas; medir impacto ao longo do tempo requer observar a evolução do mercado.

## 6. Agredir ou esperar? O valor da prioridade

Uma compra agressiva aceita o preço de quem já está vendendo. Uma compra passiva pode oferecer um preço menor e esperar. A primeira prioriza imediatismo; a segunda, controle de preço, aceitando risco de não execução.

Suponha que o melhor bid seja R$ 99,90 e o melhor ask, R$ 100,10. Você insere uma compra limitada de 200 ações a R$ 99,90. Antes de sua entrada, outras 400 ações já estavam aguardando no mesmo preço.

Mesmo que o preço de compra esteja entre as melhores cotações, a ordem ainda depende de sua posição na fila. Em FIFO, agressões de venda precisam primeiro consumir as ofertas anteriores, salvo cancelamentos ou outras alterações de prioridade.

```aqf-widget
schema_version: "1.0"
id: queue-position
type: financial-simulator
title: "Seu lugar na fila importa"
learning_objective: "Entender por que estar no melhor preço não garante execução passiva."
instruction: "Você colocou uma compra de 200 ações atrás de 400 ações a R$ 99,90. Ajuste quantas ações anteriores são canceladas antes de uma venda agressiva e quanto dessa venda alcança o seu nível."
data:
  kind: hypothetical
  bid_price_BRL_per_share: 99.90
  ahead_initial_shares: 400
  own_initial_shares: 200
assumptions:
  - "Prioridade FIFO. Em um primeiro momento, cancelamentos ocorrem exclusivamente em ordens anteriores à sua; depois, a venda agressiva atinge esse preço."
  - "Não há novas ordens com prioridade à frente, mudanças de preço, liquidez oculta ou execução fora do nível dentro da fila mostrada. Volume excedente pode afetar outras ofertas não modeladas."
inputs:
  - {id: cancel_ahead, label: "Cancelamento de ordens à sua frente", type: slider, unit: "ações", min: 0, max: 400, step: 100, default: 100}
  - {id: sell_volume, label: "Volume da venda agressiva que alcança este nível", type: slider, unit: "ações", min: 0, max: 1000, step: 100, default: 400}
model:
  definitions:
    - {symbol: cancel_ahead, unit: "ações", meaning: "Cancelamentos anteriores à venda"}
    - {symbol: sell_volume, unit: "ações", meaning: "Volume agressor disponível para consumir o nível"}
    - {symbol: ahead_after_cancel, unit: "ações", meaning: "Fila à frente após cancelamentos"}
    - {symbol: filled_ahead, unit: "ações", meaning: "Quantidade de ordens anteriores consumida pela venda"}
    - {symbol: ahead_remaining, unit: "ações", meaning: "Fila que ainda possui prioridade sobre a sua ordem"}
    - {symbol: own_filled, unit: "ações", meaning: "Quantidade executada da sua ordem"}
    - {symbol: own_remaining, unit: "ações", meaning: "Saldo ativo da sua ordem"}
    - {symbol: excess, unit: "ações", meaning: "Venda agressiva não absorvida pela fila mostrada"}
    - {symbol: own_notional, unit: "BRL", meaning: "Valor financeiro efetivamente comprado"}
  expressions:
    - {target: ahead_after_cancel, formula: "400-cancel_ahead"}
    - {target: filled_ahead, formula: "min(ahead_after_cancel,sell_volume)"}
    - {target: ahead_remaining, formula: "ahead_after_cancel-filled_ahead"}
    - {target: own_filled, formula: "min(200,max(sell_volume-filled_ahead,0))"}
    - {target: own_remaining, formula: "200-own_filled"}
    - {target: excess, formula: "max(sell_volume-filled_ahead-own_filled,0)"}
    - {target: own_notional, formula: "9990*own_filled/100"}
visualization:
  kind: queue-replay
  layout: "Três estados horizontais em sequência (empilhar em mobile), cada qual usa a mesma escala fixa de 0–600 ações para a fila apresentada. Estado 1: 'Ao entrar no livro', bloco de 400 ações anteriores à esquerda, bloco OWN de 200 à direita. Estado 2: 'Após cancelamentos anteriores', bloco à frente com ahead_after_cancel e OWN de 200; mostrar cancel_ahead retiradas, com rótulo de cancelamento, sem confundi-las com execuções. Estado 3: 'Após a venda agressiva', faixa executada com filled_ahead e own_filled destacados por cor/padrão e faixa restante com ahead_remaining e own_remaining. Representar o volume excedente fora da fila, rotulado 'além do trecho modelado', nunca como execução própria. Usar números e legenda (ordens à frente, minha ordem, executadas, canceladas). Se fila à frente ou ordem própria forem zero, não desenhar segmento falso."
outputs:
  - {id: queue-ahead, variable: ahead_remaining, label: "Ações ainda à frente", unit: "ações", decimals: 0}
  - {id: own-fill, variable: own_filled, label: "Minha ordem executada", unit: "ações", decimals: 0}
  - {id: own-rest, variable: own_remaining, label: "Minha ordem ainda ativa", unit: "ações", decimals: 0}
  - {id: own-cost, variable: own_notional, label: "Valor financeiro já comprado", unit: "BRL", decimals: 2}
behavior:
  update: "Recalcular os três estados a partir da mesma fila inicial; atualize os rótulos a cada controle. Exibir estado não executada, parcialmente executada ou totalmente executada de acordo com own_filled. Cancelamentos anteriores não geram negócios. Se excess>0, indicar que o restante do volume não pertence à fila modelada. own_notional não inclui saldo ativo."
  reset: true
  invalid_input: "Aceitar cancel_ahead de 0 a 400 e sell_volume de 0 a 1000, ambos em passos de 100."
  persistence: false
experiments:
  - action: "Retire os cancelamentos (0) e mantenha venda de 400 ações."
    question: "Por que sua ordem não executa, apesar do negócio ocorrer exatamente no preço que você ofertou?"
    expected_insight: "As 400 ações consumiram a fila que tinha prioridade. Sua ordem é a próxima, mas ainda não executou."
  - action: "Cancele as 400 ações à frente, sem venda agressiva."
    question: "Sua fila melhorou. Você já comprou alguma ação?"
    expected_insight: "Não. Agora você está à frente da fila, porém ainda precisa de contraparte."
fallback:
  description: "Fila inicial: 400 ações anteriores e 200 próprias. Cancelam 100 ações anteriores; sobram 300 à frente. Uma venda agressiva de 400 consome 300 anteriores e 100 próprias. Resultado: nenhuma ação à frente, 100 executadas, 100 próprias ainda ativas e R$ 9.990 comprados."
  default_inputs: {cancel_ahead: 100, sell_volume: 400}
  default_outputs: {ahead_after_cancel: 300, filled_ahead: 300, ahead_remaining: 0, own_filled: 100, own_remaining: 100, excess: 0, own_notional: 9990}
  alternative_text: "Uma negociação a R$ 99,90 pode executar ordens mais antigas antes da sua. Cancelamentos à frente alteram a prioridade disponível, mas não equivalem a negócios."
validation:
  numerical_cases:
    - {name: baseline, inputs: {cancel_ahead: 100, sell_volume: 400}, expected: {ahead_after_cancel: 300, filled_ahead: 300, ahead_remaining: 0, own_filled: 100, own_remaining: 100, excess: 0, own_notional: 9990}, tolerance: 0.000001}
    - {name: only_ahead, inputs: {cancel_ahead: 0, sell_volume: 400}, expected: {ahead_remaining: 0, own_filled: 0, own_remaining: 200, own_notional: 0}, tolerance: 0.000001}
    - {name: cancel_without_trade, inputs: {cancel_ahead: 400, sell_volume: 0}, expected: {ahead_remaining: 0, own_filled: 0, own_remaining: 200, own_notional: 0}, tolerance: 0.000001}
    - {name: queue_remains, inputs: {cancel_ahead: 0, sell_volume: 100}, expected: {ahead_remaining: 300, own_filled: 0, own_remaining: 200}, tolerance: 0.000001}
    - {name: excess, inputs: {cancel_ahead: 400, sell_volume: 1000}, expected: {ahead_remaining: 0, own_filled: 200, own_remaining: 0, excess: 800, own_notional: 19980}, tolerance: 0.000001}
  invariants:
    - "cancel_ahead+filled_ahead+ahead_remaining=400; own_filled+own_remaining=200."
    - "filled_ahead+own_filled+excess=sell_volume; quantidades não negativas."
    - "Se ahead_remaining>0, own_filled=0; se sell_volume=0, own_filled=0 para qualquer cancelamento."
    - "own_notional=99.90*own_filled; nenhuma compra própria acima de 200 ações."
  interactions:
    - "Mexer nos cancelamentos muda o estado intermediário; mexer na venda muda apenas o estado final."
    - "Quando a ordem própria é totalmente executada, não representar saldo ativo; cancelamentos não aparecem na lista de trades."
    - "Restaurar retorna ao caso de execução parcial de 100 ações."
```

Em mercados que adotam nomenclatura **maker/taker**, quem disponibiliza uma oferta passiva fornece liquidez (*maker*), e quem negocia contra essa oferta consome liquidez (*taker*). Algumas venues cobram tarifas diferentes para esses papéis; outras não. Um formador de mercado (*market maker*) é uma função econômica mais ampla e não se confunde com o papel maker de um único negócio.

O incentivo de oferecer liquidez é buscar negociar a preços favoráveis, mas existe um risco: se uma notícia torna o ativo mais valioso, outros participantes podem aceitar sua antiga oferta de venda antes que você a atualize. Essa é uma manifestação de **seleção adversa**: a execução pode ocorrer com frequência justamente quando a cotação se torna menos favorável a quem a publicou.

Também há risco de acumular ativos enquanto se espera negociar o outro lado. O spread disponível, portanto, não é lucro garantido. Esses temas serão aprofundados na aula de mesas de trading e market making.

## 7. O que um sistema eletrônico realmente enxerga?

O livro observado por uma estratégia não é necessariamente uma cópia perfeita do estado presente do matching engine. As informações precisam ser publicadas pela venue, transmitidas e processadas.

| Informação | O que permite observar |
|---|---|
| Melhor cotação (*top of book*, frequentemente L1) | Melhores preços e quantidades disponíveis; medidas básicas de spread. |
| Profundidade agregada (*market by price*, MBP; frequentemente L2) | Quantidade por nível de preço, dentro da profundidade fornecida. |
| Dados por ordem (*market by order*, MBO; frequentemente L3) | Ordens individuais publicadas e informação mais detalhada de prioridade; disponibilidade depende da venue. |
| Negócios (*trades*) | Preços e quantidades efetivamente negociados; o lado agressor pode vir no feed ou precisar ser inferido. |

Os nomes L1/L2/L3 não têm exatamente a mesma definição em todos os mercados. A documentação da fonte determina quais dados são de fato conhecidos, a profundidade disponível e a semântica das mensagens.

Uma atualização do livro pode representar inclusão, alteração ou cancelamento de uma oferta, ou efeito de uma execução. Por exemplo, uma redução de 200 ações no melhor bid não implica necessariamente que 200 ações foram vendidas: ordens podem ter sido canceladas.

### Informação, tempo e execução

Um algoritmo normalmente observa dados de mercado, toma uma decisão, envia uma ordem e recebe suas confirmações. Entre essas etapas, o mercado pode mudar. A **latência** é o intervalo de tempo envolvido na transmissão e no processamento desses eventos.

A cotação usada para calcular uma decisão às 10h pode deixar de existir antes de a ordem alcançar a venue. Uma ordem agressiva pode atingir outro nível; uma passiva pode perder a posição que esperava conquistar na fila.

> **Quant Perspective** — Um sistema precisa distinguir *event time* (instante do evento na fonte), instante de recebimento local e instante de execução. Ao reconstruir um livro, frequentemente carrega um estado inicial (*snapshot*) e aplica atualizações incrementais segundo as regras do feed. Uma lacuna de sequência, se a fonte usa numeração, ou uma atualização fora de ordem pode tornar o estado local incorreto; a recuperação depende do protocolo. Guardar apenas o último preço não permite reconstruir a dinâmica de ofertas e execuções.

Assim, diferenças de software e infraestrutura podem ter consequências econômicas, mesmo entre estratégias com a mesma hipótese de preço. Voltaremos à arquitetura de execução na Aula 20.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "O mid-price é o preço pelo qual posso negociar." | O mid é uma referência; a execução depende das ofertas e quantidades disponíveis. |
| "Uma ordem limitada é sempre passiva." | Se o limite cruza preços do lado oposto, a ordem pode executar agressivamente. |
| "O menor spread garante a execução mais barata." | Compare também profundidade, tamanho da ordem, condições e custos. |
| "Se houve negócio naquele preço, minha ordem foi executada." | Outras ofertas podem ter prioridade na mesma fila de preço. |
| "Toda diminuição de quantidade no livro é um negócio." | Pode ser execução, cancelamento ou outra atualização. Confirme a semântica do feed. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Responda pensando nas regras do mercado e no que realmente foi executado, não apenas no preço mostrado."
questions:
  - id: bbo-spread
    type: numeric
    learning_objective: "Calcular spread cotado em pontos-base."
    prompt: "O melhor bid é R$ 49,95 e o melhor ask é R$ 50,05. Qual é o spread relativo em bps, usando o mid como referência?"
    answer:
      expected_value: 20
      unit: "bps"
      tolerance: 0.000001
      explanation: "Mid = R$ 50,00. Spread = R$ 0,10. Assim, 10000 × (0,10/50) = 20 bps."
    feedback:
      correct: "Correto. O denominador é o preço de referência, não o valor absoluto do spread."
      incorrect: "Calcule primeiro o mid; divida a diferença entre as pontas por ele e multiplique por 10.000."
  - id: marketable-limit
    type: single-choice
    learning_objective: "Reconhecer uma ordem limitada agressiva."
    prompt: "A melhor venda é R$ 100,10 e tem 300 ações. Você envia uma compra limitada de 100 ações a R$ 100,20. No livro estático e pelas regras desta aula, o que ocorre?"
    options:
      - {id: a, label: "A ordem sempre permanece passiva porque é limitada."}
      - {id: b, label: "A ordem compra 100 ações a R$ 100,10, consumindo liquidez."}
      - {id: c, label: "A ordem compra necessariamente pelo seu limite de R$ 100,20."}
    answer:
      correct_ids: [b]
      explanation: "A oferta existente tem preço inferior ao máximo que a ordem aceita pagar. A ordem cruza o livro e executa ao preço da oferta passiva; o limite não é o preço obrigatório de execução."
    feedback:
      correct: "Exato. Limite descreve a restrição de preço, não o papel maker/taker."
      incorrect: "Compare o máximo aceito para comprar com o menor preço de venda disponível."
  - id: fok
    type: single-choice
    learning_objective: "Distinguir IOC de FOK e saldo ativo."
    prompt: "Uma compra limitada FOK solicita 500 ações, mas apenas 300 estão disponíveis dentro do limite. Qual é o resultado sob o modelo da aula?"
    options:
      - {id: a, label: "As 500 são canceladas; não há execução."}
      - {id: b, label: "Executam-se 300 e cancelam-se 200."}
      - {id: c, label: "Executam-se 300 e 200 ficam passivas."}
    answer:
      correct_ids: [a]
      explanation: "FOK exige execução total imediata. A alternativa B corresponderia a IOC; C poderia corresponder à limitada Day."
    feedback:
      correct: "Correto. FOK não permite parcial nesse cenário."
      incorrect: "Lembre-se da diferença entre executar tudo ou nada e executar o volume disponível."
  - id: average-execution
    type: numeric
    learning_objective: "Calcular preço médio ponderado de execução."
    prompt: "Uma compra imediata encontra 200 ações a R$ 50,00 e mais 300 ações a R$ 50,10. Se comprar as 500 ações, qual será o preço médio, em R$/ação?"
    answer:
      expected_value: 50.06
      unit: "BRL/ação"
      tolerance: 0.0001
      explanation: "(200 × 50,00 + 300 × 50,10)/500 = R$ 50,06. O preço médio pondera a quantidade de cada fill."
    feedback:
      correct: "Correto. O preço médio não é a média aritmética simples dos dois níveis."
      incorrect: "Some o valor financeiro das execuções e divida pelo total de 500 ações."
  - id: implicit-cost
    type: numeric
    learning_objective: "Medir custo de uma venda em relação ao mid inicial."
    prompt: "O mid na chegada de uma ordem de venda é R$ 100. Ela executa a preço médio de R$ 99,95. Qual é o custo de execução em bps, positivo quando vender abaixo do mid?"
    answer:
      expected_value: 5
      unit: "bps"
      tolerance: 0.000001
      explanation: "Na venda, o custo é 10000 × (mid − preço médio)/mid = 10000 × 0,05/100 = 5 bps."
    feedback:
      correct: "Isso. Receber menos do que a referência é um custo positivo."
      incorrect: "Inverta o sinal usado na compra: quem vende prefere receber mais."
  - id: queue
    type: numeric
    learning_objective: "Calcular execução própria com prioridade FIFO."
    prompt: "Há 500 ações à frente da sua compra de 300 ações no mesmo preço. Antes de uma venda agressiva de 600 ações atingir esse nível, cancelam-se 100 ações à sua frente. Quantas ações da sua ordem executam?"
    answer:
      expected_value: 200
      unit: "ações"
      tolerance: 0.000001
      explanation: "Sobram 400 ações anteriores após o cancelamento. A venda consome essas 400 e executa 200 da sua ordem; permanecem 100 próprias."
    feedback:
      correct: "Correto. Sua execução depende do que permanece à frente."
      incorrect: "Primeiro subtraia os cancelamentos anteriores. Depois veja quanto do volume agressor sobra para você."
  - id: market-data
    type: single-choice
    learning_objective: "Distinguir eventos de livro de negócios executados."
    prompt: "Um feed agregado informa que o melhor bid passou de 800 para 500 ações, no mesmo preço. É possível concluir, apenas por essa atualização, que houve uma venda de 300 ações?"
    options:
      - {id: a, label: "Sim, qualquer queda no book decorre de uma transação."}
      - {id: b, label: "Não; pode ter havido cancelamentos ou outros eventos, além de execuções."}
      - {id: c, label: "Sim, porque todo bid é um negócio já realizado."}
    answer:
      correct_ids: [b]
      explanation: "Dados agregados descrevem quantidade disponível; sua variação não identifica, por si só, os eventos que a produziram. Trades e atualizações de livro têm semânticas diferentes."
    feedback:
      correct: "Correto. Não confunda intenção disponível com transação observada."
      incorrect: "Uma oferta pode ser retirada sem que exista uma contraparte executada."
  - id: adverse-selection
    type: single-choice
    learning_objective: "Relacionar informação nova e risco de prover liquidez."
    prompt: "Uma notícia torna um ativo significativamente mais valioso. Um market maker ainda mantém uma oferta de venda baseada na informação anterior; outro participante compra essa oferta. Qual risco está ilustrado?"
    options:
      - {id: a, label: "A garantia de lucro pelo spread."}
      - {id: b, label: "A impossibilidade de uma oferta passiva executar."}
      - {id: c, label: "Seleção adversa: a oferta antiga pode executar em condições desfavoráveis após uma informação nova."}
    answer:
      correct_ids: [c]
      explanation: "Uma oferta passiva pode ser consumida quando outra contraparte já incorporou informação relevante. Isso ajuda a explicar o risco econômico da liquidez e da atualização tardia."
    feedback:
      correct: "Exato. Disponibilizar liquidez envolve risco e não assegura lucro."
      incorrect: "Considere por que a contraparte ficou disposta a comprar antes de a oferta ser atualizada."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: 20 bps, b, a, R$ 50,06/ação, 5 bps, 200 ações, b, c; tolerâncias numéricas conforme answer."
  - "Aceitar vírgula ou ponto decimal inequívoco; campo vazio não equivale a zero."
  - "Exibir feedback e justificativa após tentativa de cada questão, permitir nova tentativa; não revelar resposta antecipadamente."
  - "Fallback e impressão separam perguntas e gabarito."
```

## 10. Key Takeaways

- O livro de ofertas mostra intenções negociáveis, não negócios já realizados. BBO, mid, spread e profundidade respondem a perguntas diferentes.
- A execução é determinada pelas regras de matching, restrição de preço, quantidade e validade da ordem.
- O custo de negociar depende do spread, da distribuição de liquidez e da referência utilizada para medir a execução.
- Uma oferta passiva depende da sua posição na fila e da chegada de contrapartes; capturar o spread não garante lucro.
- A informação observada e o estado efetivo da venue podem divergir no tempo. Entender a semântica dos dados e os estados das ordens é essencial para trading eletrônico.

**Próxima aula — Posições, risco e resultado financeiro:** vamos entender como as execuções se transformam em posições, exposições ao mercado e resultados financeiros.

## 11. Referências

- Harris, Larry. *Trading and Exchanges: Market Microstructure for Practitioners*. Oxford University Press, 2002. [Obra e sumário](https://academic.oup.com/book/52292). Referência clássica para ordens, estruturas de mercado, liquidez, spreads e participantes.
- Investor.gov (SEC). [Understanding Order Types](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-14). Ordens a mercado, limitadas, validade, IOC e FOK; exemplos regulados nos EUA, sujeitos às regras das respectivas venues.
- CME Group. [How CME Group Ag Markets Operate, seção Matching Trades for Execution](https://www.cmegroup.com/education/articles-and-reports/overview-what-makes-ags-markets-work). Exemplos de algoritmos FIFO e pro rata que ilustram por que regras de prioridade variam.
- CME Group. [Market by Order (MBO)](https://www.cmegroup.com/articles/faqs/market-by-order-mbo.html). Diferenças entre feeds de ordens e de preços agregados.
- B3. [Manual de Procedimentos Operacionais de Negociação, seção de leilão](https://www.b3.com.br/data/files/EE/96/1D/42/1A877910AE23A679AC094EA8/MPO%20de%20Negociacao%20da%20B3.pdf). Referência pública de exemplo de regras de leilão; os simuladores não implementam as regras específicas desse mercado.
- Borio, Claudio. *Market liquidity and stress: selected issues and policy implications*. BIS Quarterly Review, novembro de 2000. [Publicação](https://www.bis.org/publ/r_qt0011e.pdf). Dimensões da liquidez, distinção entre liquidez de mercado e disponibilidade de recursos.
- Coinbase Exchange. [WebSocket Channels, Level2 Channel](https://docs.cdp.coinbase.com/exchange/websocket-feed/channels). Exemplo público de snapshot, atualizações do livro e timestamps; usado para ilustrar semântica de feeds, não como especificação de integração desta aula.

<!-- AUTHOR: Aula 04 v0.1.0, fonte canônica. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema 1.0. Números e venues hipotéticos. Referências consultadas em 28/12/2026. Tempo estimado inclui leitura complementar e discussão; não é tempo obrigatório de leitura do HTML. Componentes especificados para implementação posterior, sem código dependente de rede. -->
