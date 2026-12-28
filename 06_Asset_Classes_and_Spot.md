---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 2
week_title: "Financial Instruments & Derivatives"
lesson_number: 6
lesson_id: "aqf-w02-l06"
title: "Classes de ativos e mercado à vista"
version: "0.1.0"
status: "draft"
guiding_question: "O que exatamente estamos comprando quando negociamos uma ação, um título de dívida, uma moeda ou uma commodity?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l02", "aqf-w01-l03", "aqf-w01-l04", "aqf-w01-l05"]
learning_objectives:
  - "Distinguir as principais classes de ativos pelo direito econômico adquirido, pelos fluxos e pelos fatores de risco."
  - "Calcular o retorno total de uma ação e compreender a relação entre preço, cupom e taxa de mercado de um título de renda fixa."
  - "Interpretar cotações de câmbio e distinguir o retorno de um ativo em moeda estrangeira do retorno na moeda de referência da carteira."
  - "Explicar o que caracteriza uma negociação à vista e distinguir o ativo de sua forma de negociação ou veículo de exposição."
estimated_minutes:
  guided_study: 45
  independent_reading: 60
  labs_and_exercises: 35
  review_or_mentoring: 25
next_lesson_id: "aqf-w02-l07"
tags: ["classes de ativos", "ações", "renda fixa", "bonds", "câmbio", "commodities", "spot", "ETF"]
---

# Classes de ativos e mercado à vista

## 1. Motivação — O mesmo dinheiro, quatro coisas diferentes

Imagine uma pessoa com R$ 10 mil que pode comprar ações de uma empresa, adquirir um título de dívida, comprar dólares ou comprar ouro.

Em todos os casos ela troca dinheiro por algum ativo. Mas o que passa a possuir é muito diferente: uma parcela de uma empresa, um direito a pagamentos futuros, uma moeda estrangeira ou determinado bem.

Consequentemente, os preços desses ativos não se comportam da mesma forma. Uma alta de juros, por exemplo, pode alterar o valor de um título, a avaliação de uma empresa e a relação entre duas moedas por mecanismos distintos.

Nesta aula, vamos aprender a olhar primeiro para **o direito econômico adquirido e os fluxos associados ao instrumento**, antes de olhar para o ticker ou para o gráfico de preço. Todos os valores e cenários numéricos são hipotéticos.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Distinguir as principais classes de ativos pelo direito econômico adquirido, pelos fluxos e pelos fatores de risco.
- Calcular o retorno total de uma ação e compreender a relação entre preço, cupom e taxa de mercado de um título de renda fixa.
- Interpretar cotações de câmbio e distinguir o retorno de um ativo em moeda estrangeira do retorno na moeda de referência da carteira.
- Explicar o que caracteriza uma negociação à vista e distinguir o ativo de sua forma de negociação ou veículo de exposição.

**Pré-requisitos:** Aulas 01 a 05.

## 3. O mapa dos ativos

Uma **classe de ativos** (*asset class*) reúne instrumentos ou bens com características econômicas semelhantes. A classificação costuma partir da origem do valor e da natureza da exposição, não necessariamente da infraestrutura usada na negociação.

| Classe | O que se adquire | De onde pode vir o resultado | Fatores de risco típicos |
|---|---|---|---|
| Ações (*equities*) | Participação no capital de uma empresa | Valorização e distribuições | Desempenho da empresa, expectativas, juros e liquidez |
| Renda fixa (*fixed income*) | Direito a pagamentos segundo condições de uma dívida | Juros e variação do preço do título | Juros, crédito, inflação e liquidez |
| Moedas (*FX*) | Moeda em espécie ou direito a saldo denominado nela | Mudança da taxa de câmbio na moeda de referência; eventual remuneração do saldo | Política monetária, fluxos e risco do emissor do saldo |
| Commodities | Bem físico padronizado ou direito sobre ele | Variação do preço do bem, líquida dos custos associados | Oferta física, demanda, estoques, transporte e qualidade |
| Imóveis e ativos reais | Propriedade do bem ou participação econômica nele | Aluguel, outras receitas e valorização | Ocupação, custos, juros e liquidez |
| Ativos digitais | Token ou direito associado, conforme suas características | Valorização e, em certos casos, fluxos específicos | Mercado, tecnologia, custódia, mecanismo do token e contraparte |

A taxonomia não é universal nem totalmente disjunta. Um token pode representar um título de dívida, um fundo pode conter várias classes e uma ação negociada em outro país também pode gerar exposição cambial. O importante é identificar as fontes de exposição.

Vamos detalhar ações, renda fixa, moedas e commodities. Os ativos digitais serão explorados na Semana 4.

## 4. Ações — Ser sócio é diferente de ser credor

Quando você compra uma ação, adquire uma participação no capital da companhia, com direitos econômicos e eventualmente políticos definidos pelo tipo de ação e pelas regras societárias. Não adquire um direito a receber um valor fixo em uma data predeterminada.

O acionista participa do valor residual da empresa: depois que as obrigações são consideradas, o valor econômico restante pertence aos sócios. Isso ajuda a entender por que notícias sobre receita, custos, crescimento ou endividamento conseguem alterar fortemente o preço da ação. O mercado está reavaliando o valor da participação.

A empresa pode distribuir parte dos recursos aos acionistas na forma de **dividendos**, mas não há um pagamento fixo universal. Uma empresa que retém lucros para expandir suas operações também pode gerar valor para o acionista se esses recursos produzirem resultados futuros.

### Retorno de preço versus retorno total

Suponha que alguém compre 200 ações a R$ 50. O investimento inicial é R$ 10.000. Durante o período de manutenção, recebe um dividendo de R$ 2 por ação, e o preço final é R$ 49.

- Resultado de preço: $200(49-50)=-\text{R\$ }200$.
- Dividendo recebido: $200\times2=\text{R\$ }400$.
- Resultado total bruto: +R$ 200, ou +2% sobre o investimento inicial.

O preço caiu 2%, mas o patrimônio formado pelas ações e pelo dinheiro recebido aumentou 2%.

Se $P_0$ é o preço inicial, $P_1$ o preço final e $D$ os dividendos em dinheiro por ação recebidos no período, o retorno total simples para a quantidade fixa de ações, sem reinvestimento nem custos, é:

$$
R_{\text{total}}=\frac{P_1-P_0+D}{P_0}
$$

Após um ativo começar a negociar sem direito a determinado dividendo (data *ex-dividendo*), seu preço tende, tudo o mais constante, a refletir a saída desse valor econômico da companhia. Exemplo: R$ 50 antes de um dividendo de R$ 2 e R$ 48 depois deixariam o acionista elegível com valor combinado de R$ 50 por ação, contando o direito ao dividendo. Outros fatores de mercado também podem mover o preço.

Um dividendo não cria riqueza automaticamente no instante da distribuição. Tampouco toda queda de preço corresponde a perda econômica para quem tinha o direito ao pagamento.

```aqf-widget
schema_version: "1.0"
id: equity-total-return
type: financial-simulator
title: "Queda de preço, ganho de patrimônio?"
learning_objective: "Distinguir retorno de preço, dividendos e retorno total, reconciliando posição e fluxo financeiro."
instruction: "Altere o preço final e o dividendo recebido. Observe quanto ficou em ações, quanto foi recebido em dinheiro e se o patrimônio total aumentou ou diminuiu."
data:
  kind: hypothetical
  shares: 200
  start_price_BRL: 50
assumptions:
  - "Posição comprada fixa de 200 ações adquiridas a R$ 50. O participante tem direito ao dividendo informado, que foi pago e permanece em caixa no final do período."
  - "Não há reinvestimento, custos, impostos, novas operações ou outros proventos. Preço final e dividendo são entradas independentes de cenário; o modelo não prevê a reação do preço à distribuição."
inputs:
  - {id: final_price, label: "Preço final da ação", type: slider, unit: "BRL/ação", min: 40, max: 60, step: 0.5, default: 49}
  - {id: dividend, label: "Dividendo recebido por ação", type: slider, unit: "BRL/ação", min: 0, max: 4, step: 0.5, default: 2}
model:
  definitions:
    - {symbol: final_price, unit: "BRL/ação", meaning: "Preço final observado"}
    - {symbol: dividend, unit: "BRL/ação", meaning: "Distribuição em dinheiro por ação no período"}
    - {symbol: q, unit: "ações", meaning: "Quantidade fixa"}
    - {symbol: p0, unit: "BRL/ação", meaning: "Preço inicial fixo"}
    - {symbol: initial, unit: "BRL", meaning: "Valor inicialmente investido"}
    - {symbol: stock_value, unit: "BRL", meaning: "Valor das ações ainda em carteira"}
    - {symbol: dividend_cash, unit: "BRL", meaning: "Dividendos recebidos e mantidos em caixa"}
    - {symbol: final_wealth, unit: "BRL", meaning: "Valor combinado de ações e dividendos"}
    - {symbol: price_pnl, unit: "BRL", meaning: "Resultado exclusivamente por mudança de preço"}
    - {symbol: total_pnl, unit: "BRL", meaning: "Resultado total bruto"}
    - {symbol: price_return, unit: "%", meaning: "Retorno percentual de preço"}
    - {symbol: dividend_return, unit: "%", meaning: "Contribuição percentual do dividendo sobre preço inicial"}
    - {symbol: total_return, unit: "%", meaning: "Retorno percentual total frente ao valor inicialmente investido"}
  expressions:
    - {target: q, formula: "200"}
    - {target: p0, formula: "50"}
    - {target: initial, formula: "q*p0"}
    - {target: stock_value, formula: "q*final_price"}
    - {target: dividend_cash, formula: "q*dividend"}
    - {target: final_wealth, formula: "stock_value+dividend_cash"}
    - {target: price_pnl, formula: "stock_value-initial"}
    - {target: total_pnl, formula: "price_pnl+dividend_cash"}
    - {target: price_return, formula: "100*price_pnl/initial"}
    - {target: dividend_return, formula: "100*dividend_cash/initial"}
    - {target: total_return, formula: "100*total_pnl/initial"}
visualization:
  kind: wealth-reconciliation
  layout: "Duas barras de patrimônio com eixo comum de zero a R$ 14.000. Inicial: R$ 10.000 em ações. Final: segmento stock_value em ações mais segmento dividend_cash em dinheiro; rotular cada parcela e o total. Linha tracejada horizontal no valor inicial. Se dividend_cash=0, não representar segmento com área positiva. Mostrar abaixo três barras divergentes ou três métricas alinhadas para price_pnl, dividend_cash e total_pnl, com rótulos e sinais explícitos; se barras, eixo comum de -2000 a +2800 BRL, baseline zero, total identificado como soma e não novo fluxo. Incluir retornos de preço e total em % ao lado dos valores. Desktop lado a lado quando couber; mobile empilhar sem esconder números. Valor patrimonial e variação de patrimônio não devem ser traçados na mesma escala como se fossem grandezas idênticas."
  alternative: "Tabela compacta com valor inicial, ações finais, dividendos em dinheiro, patrimônio final, variação de preço e resultado total."
outputs:
  - {id: initial, variable: initial, label: "Valor inicial", unit: "BRL", decimals: 2}
  - {id: stocks, variable: stock_value, label: "Ações ao preço final", unit: "BRL", decimals: 2}
  - {id: cash, variable: dividend_cash, label: "Dividendos em caixa", unit: "BRL", decimals: 2}
  - {id: wealth, variable: final_wealth, label: "Patrimônio final", unit: "BRL", decimals: 2}
  - {id: price-pnl, variable: price_pnl, label: "Resultado de preço", unit: "BRL", decimals: 2}
  - {id: total-pnl, variable: total_pnl, label: "Resultado total", unit: "BRL", decimals: 2, emphasis: true}
  - {id: price-return, variable: price_return, label: "Retorno de preço", unit: "%", decimals: 2}
  - {id: dividend-return, variable: dividend_return, label: "Contribuição dos dividendos", unit: "%", decimals: 2}
  - {id: total-return, variable: total_return, label: "Retorno total", unit: "%", decimals: 2, emphasis: true}
behavior:
  update: "Atualizar a partir dos valores válidos sempre sobre as mesmas 200 ações e preço inicial. Não acumular dividendos ao arrastar slider. Não ajustar automaticamente final_price quando dividend mudar. Explicitar que os controles representam cenários independentes, não previsão. Valores financeiros em pt-BR; sinais em resultados, não no valor de estoque. Zero sem cor de ganho ou perda."
  reset: true
  invalid_input: "Respeitar domínios e incrementos de R$ 0,50; rejeitar vazio, valores fora do domínio ou passos inválidos, preservando último cenário válido."
  persistence: false
experiments:
  - action: "Defina preço final R$ 48 e dividendo R$ 2."
    question: "Qual o efeito líquido se a única mudança econômica for a transferência de R$ 2 por ação para o caixa do acionista?"
    expected_insight: "Perda de preço de R$ 400 mais dividendo de R$ 400, resultado zero nesse cenário."
  - action: "Mantenha preço final R$ 49 e reduza dividendo a zero."
    question: "Por que o retorno total deixa de ser positivo?"
    expected_insight: "Sem distribuição, todo o resultado decorre do preço: −R$ 200, ou −2%."
  - action: "Defina preço final R$ 55 e dividendo R$ 1."
    question: "Quanto do retorno veio de cada fonte?"
    expected_insight: "R$ 1.000 de valorização e R$ 200 de dividendo; retorno de preço 10%, contribuição do dividendo 2%, total 12%."
fallback:
  description: "Inicial R$ 10.000. Preço final R$ 49: ações R$ 9.800. Dividendos de R$ 2 por ação totalizam R$ 400 em caixa. Patrimônio final R$ 10.200; resultado de preço −R$ 200, total +R$ 200, retorno de preço −2% e total +2%."
  default_inputs: {final_price: 49, dividend: 2}
  default_outputs: {initial: 10000, stock_value: 9800, dividend_cash: 400, final_wealth: 10200, price_pnl: -200, total_pnl: 200, price_return: -2, dividend_return: 4, total_return: 2}
  alternative_text: "Ações e caixa são parcelas do patrimônio final. Mesmo que o preço caia, o dividendo recebido pode compensar ou superar a perda de preço."
validation:
  numerical_cases:
    - {name: baseline, inputs: {final_price: 49, dividend: 2}, expected: {stock_value: 9800, dividend_cash: 400, final_wealth: 10200, price_pnl: -200, total_pnl: 200, price_return: -2, total_return: 2}, tolerance: 0.000001}
    - {name: ex_div_unchanged_wealth, inputs: {final_price: 48, dividend: 2}, expected: {stock_value: 9600, dividend_cash: 400, final_wealth: 10000, price_pnl: -400, total_pnl: 0, price_return: -4, dividend_return: 4, total_return: 0}, tolerance: 0.000001}
    - {name: no_cash, inputs: {final_price: 49, dividend: 0}, expected: {final_wealth: 9800, total_pnl: -200, total_return: -2, dividend_return: 0}, tolerance: 0.000001}
    - {name: both_positive, inputs: {final_price: 55, dividend: 1}, expected: {price_pnl: 1000, dividend_cash: 200, total_pnl: 1200, price_return: 10, dividend_return: 2, total_return: 12}, tolerance: 0.000001}
    - {name: min_price_zero_dividend, inputs: {final_price: 40, dividend: 0}, expected: {final_wealth: 8000, total_pnl: -2000, total_return: -20}, tolerance: 0.000001}
    - {name: max_both, inputs: {final_price: 60, dividend: 4}, expected: {final_wealth: 12800, total_pnl: 2800, total_return: 28}, tolerance: 0.000001}
  invariants:
    - "final_wealth=initial+total_pnl=stock_value+dividend_cash; total_return=price_return+dividend_return."
    - "dividend=0 implica total_return=price_return; se final_price+dividend=p0, total_pnl=0."
    - "Alterar dividend não altera stock_value ou price_pnl. Alterar final_price não altera dividend_cash."
  interactions:
    - "Testar dividend=0 e total_pnl=0: não desenhar segmentos falsos e não chamar retorno zero de perda."
    - "As barras de patrimônio têm escala idêntica, sem cortar o zero. Métricas e a descrição refletem os mesmos controles."
    - "Restaurar retorna a R$ 49 e R$ 2; controles e valores acessíveis por teclado."
```

## 5. Renda fixa — Emprestar recursos e negociar os direitos de receber

Títulos de dívida representam obrigações do emissor. Quando uma empresa ou um governo emite um título, recebe recursos e se compromete a efetuar pagamentos conforme as condições contratadas. Quem compra esse título é credor, não sócio.

No caso de uma mesma companhia, os credores geralmente têm precedência sobre acionistas na distribuição de ativos em uma liquidação, conforme as classes e prioridades aplicáveis. Seu ganho, porém, não cresce automaticamente quando a empresa se torna muito mais lucrativa.

Existem diferentes instrumentos e convenções de remuneração:

| Estrutura | O que define os pagamentos | Exemplo ilustrativo |
|---|---|---|
| Prefixada | Taxa ou valores nominais contratados | Valor certo prometido no vencimento ou cupons fixos |
| Pós-fixada | Evolução de um indicador definido no contrato | Remuneração vinculada a uma taxa de juros de referência |
| Indexada à inflação | Índice de preços, eventualmente com taxa real contratada | Valor corrigido pela inflação mais remuneração real |

No Brasil, títulos públicos, debêntures e CDBs são exemplos de instrumentos de dívida com estruturas, emissores e condições distintas. Não têm todos a mesma liquidez, garantias ou risco de crédito.

### Cupom não é a taxa de mercado

Considere um título prefixado que promete pagar R$ 100 ao final de cada ano, por cinco anos, e devolver R$ 1.000 de principal no último ano. R$ 1.000 é o valor de face; R$ 100 é o cupom anual, correspondente a 10% do valor de face. No quinto ano, o fluxo total prometido é de R$ 1.100.

Se o título é adquirido a R$ 1.000, seus fluxos contratados correspondem a uma taxa interna de retorno de 10% ao ano, assumindo todos os pagamentos nos prazos previstos.

Imagine que, logo depois da compra, títulos comparáveis passem a oferecer uma taxa de 12% ao ano. Por que alguém pagaria os mesmos R$ 1.000 por um título antigo cujo cupom é de 10%? Seu preço precisa cair para que os fluxos fixos representem uma remuneração compatível com a nova taxa.

Aplicando valor presente, aprendido na Aula 02:

$$
P(y)=\sum_{t=1}^{n}\frac{C}{(1+y)^t}+\frac{F}{(1+y)^n}
$$

Aqui, $C$ é o cupom anual em reais, $F$ é o valor de face em reais, $n$ é o número de anos inteiros restantes e $y$ é a taxa anual efetiva em decimal utilizada para descontar todos os fluxos (simplificação de uma taxa única).

Para $C=100$, $F=1000$, $n=5$ e $y=12\%$, o preço é R$ 927,90 por título. Seus pagamentos prometidos não mudaram: mudou o preço que o mercado atribui a eles hoje.

A taxa interna de retorno implícita nesses fluxos e no preço é o *yield to maturity* (YTM, rendimento até o vencimento). Não confundir YTM com a taxa de cupom, nem tratá-lo como rentabilidade garantida: os pagamentos podem não ocorrer como previsto, e os cupons recebidos ao longo do prazo podem ser reinvestidos a taxas diferentes. O retorno de quem vende antes do vencimento depende também do preço de saída.

```aqf-widget
schema_version: "1.0"
id: fixed-coupon-yield
type: interactive-chart
title: "Renda fixa: pagamentos fixos, preço variável"
learning_objective: "Compreender a relação inversa entre taxa e preço de títulos com fluxos fixos e comparar a sensibilidade de dois prazos."
instruction: "Mude a taxa de mercado. Compare o preço de dois títulos de mesmo valor de face e cupom, mas com vencimentos diferentes. Os fluxos permanecem exatamente os mesmos."
data:
  kind: hypothetical
  face_BRL: 1000
  annual_coupon_BRL: 100
  coupon_percent: 10
  maturities_years: [2, 5]
  initial_yield_percent: 10
  initial_price_BRL: 1000
assumptions:
  - "Títulos fictícios do mesmo risco de crédito, cupons anuais de R$ 100, devolução de principal R$ 1.000 no vencimento. Avaliação logo após a emissão ou em data de cupom com 2 e 5 anos inteiros restantes; não há juros acumulados no instante de avaliação."
  - "Taxa efetiva anual única aplicada a todos os fluxos de ambos os títulos, com choque instantâneo em relação a 10% a.a.; sem passagem de tempo, cupom adicional recebido, inadimplência, custos ou impostos. Não é uma modelagem de curva de juros real."
inputs:
  - {id: yield_pct, label: "Taxa de mercado (YTM no modelo)", type: slider, unit: "% a.a. efetivos", min: 6, max: 14, step: 0.5, default: 12}
model:
  definitions:
    - {symbol: yield_pct, unit: "% a.a.", meaning: "Taxa de desconto digitada em percentual"}
    - {symbol: y, unit: "taxa decimal a.a.", meaning: "Taxa de desconto em forma decimal"}
    - {symbol: face, unit: "BRL/título", meaning: "Principal prometido no vencimento"}
    - {symbol: coupon, unit: "BRL/título/ano", meaning: "Cupom em dinheiro a cada ano"}
    - {symbol: p0, unit: "BRL/título", meaning: "Preço de referência a 10% a.a."}
    - {symbol: p2, unit: "BRL/título", meaning: "Preço com 2 anos restantes"}
    - {symbol: p5, unit: "BRL/título", meaning: "Preço com 5 anos restantes"}
    - {symbol: pnl2, unit: "BRL/título", meaning: "Variação de valor de um título de 2 anos comprado ao preço de referência"}
    - {symbol: pnl5, unit: "BRL/título", meaning: "Variação de valor de um título de 5 anos comprado ao preço de referência"}
    - {symbol: change2, unit: "%", meaning: "Variação percentual do preço de 2 anos"}
    - {symbol: change5, unit: "%", meaning: "Variação percentual do preço de 5 anos"}
    - {symbol: x, unit: "% a.a.", meaning: "Taxa de cada ponto do gráfico"}
    - {symbol: curve2, unit: "BRL/título", meaning: "Preço do título de 2 anos em cada x"}
    - {symbol: curve5, unit: "BRL/título", meaning: "Preço do título de 5 anos em cada x"}
  expressions:
    - {target: y, formula: "yield_pct/100"}
    - {target: face, formula: "1000"}
    - {target: coupon, formula: "100"}
    - {target: p0, formula: "1000"}
    - {target: p2, formula: "100/(1+y)+1100/(1+y)^2"}
    - {target: p5, formula: "100/(1+y)+100/(1+y)^2+100/(1+y)^3+100/(1+y)^4+1100/(1+y)^5"}
    - {target: pnl2, formula: "p2-p0"}
    - {target: pnl5, formula: "p5-p0"}
    - {target: change2, formula: "100*pnl2/p0"}
    - {target: change5, formula: "100*pnl5/p0"}
    - {target: x, algorithm: "Amostras de 6 a 14% a.a. em incrementos de 0,1 ponto percentual inclusive. Gerar pela sequência de inteiros 60..140 divididos por 10."}
    - {target: curve2, algorithm: "Para cada x, calcular a mesma expressão de p2 substituindo y por x/100."}
    - {target: curve5, algorithm: "Para cada x, calcular a mesma expressão de p5 substituindo y por x/100."}
visualization:
  kind: cartesian
  x_axis: {label: "Taxa de mercado", unit: "% a.a. efetivos", domain: [6, 14], scale: linear}
  y_axis: {label: "Preço por título", unit: "BRL/título", domain: [850, 1200], scale: linear}
  series:
    - {variable: curve2, label: "Vencimento em 2 anos", color_token: blue, line: solid}
    - {variable: curve5, label: "Vencimento em 5 anos", color_token: purple, line: dashed}
  highlights:
    - "Linhas tracejadas de referência em 10% a.a. e R$ 1.000; rotular 'cupom = yield → preço ao par'. Linha vertical no yield_pct e marcadores com p2 e p5. Quando os pontos coincidirem em 10%, usar marcador e rótulo compartilhados, sem deslocar valores."
    - "Eixo Y é zoom de 850 a 1200 para dar legibilidade às mudanças de preço; indicar escala truncada, sem usar barras com base truncada."
  layout: "Sobre o gráfico ou logo acima do controle, representar os fluxos fixos compactamente em duas linhas de tempo com o mesmo eixo anos 1..5: vencimento de 2 anos recebe R$ 100 no ano 1 e R$ 1.100 no 2; vencimento em 5 recebe R$ 100 nos anos 1 a 4 e R$ 1.100 no 5. Destacar que fluxos não mudam com a taxa. Não usar altura de barras sem escala comum; preferir pontos rotulados na linha do tempo. Abaixo do gráfico, dois cartões comparáveis com preço, P&L por título e variação percentual. No mobile, linhas de tempo ou tabela acessível e gráfico com rótulos legíveis."
outputs:
  - {id: price-2, variable: p2, label: "Preço — 2 anos", unit: "BRL/título", decimals: 2, emphasis: true}
  - {id: price-5, variable: p5, label: "Preço — 5 anos", unit: "BRL/título", decimals: 2, emphasis: true}
  - {id: pnl-2, variable: pnl2, label: "Variação de valor — 2 anos", unit: "BRL/título", decimals: 2}
  - {id: pnl-5, variable: pnl5, label: "Variação de valor — 5 anos", unit: "BRL/título", decimals: 2}
  - {id: change-2, variable: change2, label: "Variação percentual — 2 anos", unit: "%", decimals: 2}
  - {id: change-5, variable: change5, label: "Variação percentual — 5 anos", unit: "%", decimals: 2}
behavior:
  update: "Calcular preços diretamente dos fluxos com precisão integral a cada taxa válida. Curvas representam os mesmos fluxos; marcador acompanha a taxa selecionada. Usar exibição pt-BR com duas casas, e normalizar apenas zeros numéricos residuais em 10% a.a. (módulo inferior a 1e-9 BRL) para evitar '-0,00'. Alterar a taxa não deve mudar cupom, calendário, valor de face nem preço de referência inicial. Não acumular P&L entre cenários."
  reset: true
  invalid_input: "Aceitar taxas de 6 a 14 inclusivas e passos de 0,5 ponto percentual. Entrada ausente ou inválida mantém cenário válido anterior e sinaliza erro. A taxa digitada é percentual; dividir por 100 exatamente uma vez."
  persistence: false
experiments:
  - action: "Volte a taxa para 10%."
    question: "Quanto valem os dois títulos quando cupom e yield têm a mesma taxa?"
    expected_insight: "R$ 1.000 cada, preço ao par, apesar dos calendários de fluxos diferentes."
  - action: "Aumente a taxa para 12%."
    question: "Qual título tem maior perda de preço no exemplo?"
    expected_insight: "O de 5 anos: queda de R$ 72,10, versus R$ 33,80 no de 2 anos. Fluxos mais distantes sofrem mais com a mudança de desconto neste par específico de títulos."
  - action: "Reduza a taxa para 8%."
    question: "A obrigação do emissor mudou?"
    expected_insight: "Não. O valor presente aumenta porque os mesmos fluxos passaram a ser descontados a taxa menor."
fallback:
  description: "Fluxos: título de 2 anos paga R$ 100 e R$ 1.100; de 5 anos paga quatro cupons de R$ 100 e R$ 1.100 no vencimento. Ambos valem R$ 1.000 a 10% a.a. Se taxa sobe para 12%, o preço de 2 anos passa a R$ 966,20 e o de 5 anos a R$ 927,90, perdas de R$ 33,80 (−3,38%) e R$ 72,10 (−7,21%) por título. Fluxos nominais prometidos não mudam."
  default_inputs: {yield_pct: 12}
  default_outputs: {p2: 966.198979591837, p5: 927.9044759531, pnl2: -33.801020408163, pnl5: -72.0955240469, change2: -3.3801020408163, change5: -7.20955240469}
  alternative_text: "Duas curvas decrescentes passam por R$ 1.000 à taxa de 10%. A curva de 5 anos tem maior mudança de preço em relação a esse ponto nos cenários disponíveis, dadas as características fixas dos títulos."
validation:
  numerical_cases:
    - {name: baseline, inputs: {yield_pct: 12}, expected: {p2: 966.198979591837, p5: 927.9044759531, pnl2: -33.801020408163, pnl5: -72.0955240469}, tolerance: 0.000001}
    - {name: par, inputs: {yield_pct: 10}, expected: {p2: 1000, p5: 1000, pnl2: 0, pnl5: 0, change2: 0, change5: 0}, tolerance: 0.000001}
    - {name: yield_down, inputs: {yield_pct: 8}, expected: {p2: 1035.665294924554, p5: 1079.854200741561, pnl2: 35.665294924554, pnl5: 79.854200741561}, tolerance: 0.000001}
    - {name: min_yield, inputs: {yield_pct: 6}, expected: {p2: 1073.335706657173, p5: 1168.494551422628}, tolerance: 0.000001}
    - {name: max_yield, inputs: {yield_pct: 14}, expected: {p2: 934.133579562942, p5: 862.676761245661}, tolerance: 0.000001}
    - {name: half_step, inputs: {yield_pct: 10.5}, expected: {p2: 991.380192870744, p5: 981.285708882665}, tolerance: 0.000001}
  invariants:
    - "Preços sempre positivos e estritamente decrescentes no domínio de taxas de cada curva; ambos 1000 quando yield_pct=10."
    - "Para taxas abaixo de 10%, p5>p2>1000; acima de 10%, p5<p2<1000, neste modelo."
    - "Valor de face, cupons e vencimentos invariantes; p2 e p5 dentro do domínio fixo do gráfico em todas as taxas."
    - "pnlN=pN-1000 e changeN=100*pnlN/1000 para N=2,5. Nada é arredondado antes da exibição."
  interactions:
    - "Validar os pontos das curvas e marcadores no preço ao par e nos extremos; não alterar fluxos quando a taxa muda."
    - "Em 10%, pontos coincidentes devem ser claros e P&L zero. O eixo ampliado não é ocultado."
    - "Restaurar retorna a 12%; tabela com valores e premissas disponível sem depender do gráfico ou hover."
```

> **Key Takeaway** — Renda fixa refere-se às condições de remuneração estabelecidas no instrumento, não à ausência de variações de preço ou de risco de perda. Em títulos de fluxos prefixados, alterações na taxa de desconto afetam a marcação mesmo que os pagamentos prometidos permaneçam iguais.

## 6. Moedas — O preço de uma moeda em outra moeda

Um preço cambial não é o valor de uma moeda isoladamente, mas uma relação entre duas moedas. O mercado de câmbio (*foreign exchange*, FX) permite trocar poder de compra de uma moeda por outra.

Na convenção usual de pares, **USD/BRL = 5,00** significa R$ 5,00 por US$ 1. USD é a moeda base e BRL é a moeda de cotação.

Se a cotação sobe de 5,00 para 5,50, o dólar se valoriza 10% frente ao real. Na cotação inversa, BRL/USD passa de 0,20 para aproximadamente 0,1818; o real se desvaloriza aproximadamente 9,09% frente ao dólar. Percentuais de variação não são simétricos ao inverter uma cotação.

Em uma compra à vista (*spot*) de US$ 2.000 a uma taxa efetiva de R$ 5,00 por dólar, o comprador fica com US$ 2.000 a receber e R$ 10.000 a entregar na liquidação. O vendedor tem a relação oposta. A unidade de quantidade é USD e a de preço é BRL/USD.

Em um mercado com bid de R$ 4,99 e ask de R$ 5,01 por dólar, comprar US$ 2.000 de forma agressiva no ask requer R$ 10.020; vender a mesma quantidade no bid entrega US$ 2.000 e recebe R$ 9.980, assumindo liquidez suficiente e sem taxas. Nas aulas sobre câmbio e pagamentos, veremos como essas trocas se inserem na infraestrutura financeira.

### A moeda do ativo e a moeda da carteira podem ser diferentes

Imagine 100 ações de uma empresa estrangeira compradas a US$ 100, com o dólar a R$ 5. São US$ 10.000 de ações, equivalentes a R$ 50.000.

Depois, o preço sobe 10%, para US$ 110, enquanto o dólar cai 10%, para R$ 4,50.

O valor agora é:

$$
100\times110\times4{,}50=\text{R\$ }49.500
$$

O ganho de 10% em dólares se transforma em perda de 1% em reais. Se $r_a$ é o retorno decimal do ativo em USD e $r_c$ é a variação decimal da cotação BRL por USD, o retorno na moeda brasileira é:

$$
1+r_{BRL}=(1+r_a)(1+r_c)
$$

Essa relação, além de converter o preço de um ativo, revela duas fontes de exposição que um sistema de P&L precisa considerar simultaneamente. A soma simples dos dois percentuais é apenas uma aproximação, não a conversão exata.

```aqf-widget
schema_version: "1.0"
id: foreign-asset-return
type: scenario-analysis
title: "O ativo subiu em dólares. E em reais?"
learning_objective: "Converter a marcação de uma posição estrangeira para BRL e decompor exatamente o efeito do ativo e do câmbio."
instruction: "Mova o preço da ação em USD e a cotação USD/BRL. Compare as duas moedas de avaliação e identifique quando ganho em USD se torna perda em BRL."
data:
  kind: hypothetical
  shares: 100
  initial_asset_price_USD: 100
  initial_fx_BRL_per_USD: 5
assumptions:
  - "Posição de 100 ações estrangeiras, compradas à vista e mantidas, preço inicial de US$ 100 por ação, câmbio inicial 5 BRL/USD. Não há hedge cambial, outros fluxos, dividendos, custos ou impostos."
  - "Preços e taxa cambial são referências de marcação, sem bid/ask nem slippage. Conversão para BRL é avaliação econômica, não uma operação de câmbio efetivamente realizada."
  - "A decomposição em BRL segue uma ordem declarada: primeiro mudar o preço do ativo ao câmbio inicial; depois mudar o câmbio sobre o valor já atualizado do ativo. Outras ordens podem atribuir a interação de forma diferente, mas o total não muda."
inputs:
  - {id: asset_move, label: "Variação do preço da ação em USD", type: slider, unit: "%", min: -10, max: 10, step: 1, default: 10}
  - {id: fx, label: "Cotação final USD/BRL (reais por dólar)", type: slider, unit: "BRL/USD", min: 4.5, max: 5.5, step: 0.05, default: 4.5}
model:
  definitions:
    - {symbol: asset_move, unit: "%", meaning: "Retorno do preço em USD digitado em percentual"}
    - {symbol: fx, unit: "BRL/USD", meaning: "Preço final de um dólar em reais"}
    - {symbol: q, unit: "ações", meaning: "Quantidade fixa"}
    - {symbol: p0, unit: "USD/ação", meaning: "Preço inicial da ação"}
    - {symbol: fx0, unit: "BRL/USD", meaning: "Câmbio inicial"}
    - {symbol: p1, unit: "USD/ação", meaning: "Preço final da ação"}
    - {symbol: usd0, unit: "USD", meaning: "Valor inicial em dólares"}
    - {symbol: usd1, unit: "USD", meaning: "Valor final em dólares"}
    - {symbol: brl0, unit: "BRL", meaning: "Valor inicial em reais"}
    - {symbol: brl_intermediate, unit: "BRL", meaning: "Valor final em USD convertido ao câmbio inicial para decomposição"}
    - {symbol: brl1, unit: "BRL", meaning: "Valor final em reais"}
    - {symbol: usd_pnl, unit: "USD", meaning: "Resultado de preço medido em USD"}
    - {symbol: asset_effect, unit: "BRL", meaning: "Variação do valor em USD convertida ao câmbio inicial"}
    - {symbol: fx_effect, unit: "BRL", meaning: "Efeito da variação cambial aplicado ao valor final em dólares"}
    - {symbol: total_pnl, unit: "BRL", meaning: "Resultado total marcado em BRL"}
    - {symbol: fx_move, unit: "%", meaning: "Variação da cotação BRL por USD"}
    - {symbol: brl_return, unit: "%", meaning: "Retorno do ativo na moeda de referência BRL"}
  expressions:
    - {target: q, formula: "100"}
    - {target: p0, formula: "100"}
    - {target: fx0, formula: "5"}
    - {target: p1, formula: "100*(1+asset_move/100)"}
    - {target: usd0, formula: "q*p0"}
    - {target: usd1, formula: "q*p1"}
    - {target: brl0, formula: "usd0*fx0"}
    - {target: brl_intermediate, formula: "usd1*fx0"}
    - {target: brl1, formula: "usd1*fx"}
    - {target: usd_pnl, formula: "usd1-usd0"}
    - {target: asset_effect, formula: "usd_pnl*fx0"}
    - {target: fx_effect, formula: "usd1*(fx-fx0)"}
    - {target: total_pnl, formula: "brl1-brl0"}
    - {target: fx_move, formula: "100*(fx/fx0-1)"}
    - {target: brl_return, formula: "100*total_pnl/brl0"}
visualization:
  kind: currency-valuation
  layout: "Painel superior mostra dois cartões lado a lado: em USD (usd0 → usd1, usd_pnl e asset_move) e em BRL (brl0 → brl1, total_pnl e brl_return); cotação fx rotulada BRL/USD com variação fx_move, sem confundir unidade monetária. Abaixo, gráfico de ponte (waterfall) exclusivamente em BRL: barra inicial brl0 a partir de zero; segmento de mudança do ativo do nível brl0 ao nível brl_intermediate; segmento cambial de brl_intermediate até brl1; barra final brl1 desde zero. Eixo fixo de 0 a 65000 BRL. Conectores mostram os níveis de início e fim de cada contribuição; se delta negativo, barra flutua entre o valor mais baixo e o mais alto, rótulo com sinal negativo, sem inverter a ordem. Se contribuição zero, mostrar traço/rótulo zero no mesmo nível. Tabela com identidade brl0+asset_effect+fx_effect=brl1. Valores das curvas não misturam USD e BRL num eixo. Mobile: cartões empilhados, gráfico responsivo ou alternativa com fluxos numerados e valores claros."
  details: "Exibir a ordem da decomposição no próprio painel: efeito do ativo ao câmbio inicial; efeito do câmbio sobre o valor final em USD. Mostrar relação multiplicativa dos retornos (1+asset_move/100)*(1+fx_move/100)-1, convertendo o resultado para %."
outputs:
  - {id: end-asset-price, variable: p1, label: "Preço final da ação", unit: "USD/ação", decimals: 2}
  - {id: end-usd, variable: usd1, label: "Valor final em USD", unit: "USD", decimals: 2}
  - {id: pnl-usd, variable: usd_pnl, label: "P&L em USD", unit: "USD", decimals: 2}
  - {id: asset-return, variable: asset_move, label: "Retorno em USD", unit: "%", decimals: 2}
  - {id: fx-move, variable: fx_move, label: "Variação USD/BRL", unit: "%", decimals: 2}
  - {id: end-brl, variable: brl1, label: "Valor final em BRL", unit: "BRL", decimals: 2}
  - {id: asset-contribution, variable: asset_effect, label: "Efeito do ativo ao câmbio inicial", unit: "BRL", decimals: 2}
  - {id: fx-contribution, variable: fx_effect, label: "Efeito cambial sobre o valor atualizado", unit: "BRL", decimals: 2}
  - {id: total, variable: total_pnl, label: "P&L em BRL", unit: "BRL", decimals: 2, emphasis: true}
  - {id: return, variable: brl_return, label: "Retorno em BRL", unit: "%", decimals: 2, emphasis: true}
behavior:
  update: "Reavaliar a mesma posição inicial em cada cenário, sem executar câmbio ou realizar operações. Atualizar simultaneamente cartões, ponte, percentuais e tabela. Formatar USD com US$ e BRL com R$; deixar explícito que o ganho em USD e em BRL são avaliações da mesma posição, e não dois lucros somáveis. Calcular com precisão integral; se necessário, normalizar valores residuais próximos de zero somente na exibição."
  reset: true
  invalid_input: "asset_move inteiro entre -10 e 10; fx varia de 4,50 a 5,50 em incrementos de 0,05 BRL/USD. Validar passo em centavos para evitar erro binário; rejeitar vazio, taxa não positiva ou fora do domínio, sem substituir dados por zero."
  persistence: false
experiments:
  - action: "Mantenha a ação em +10% e o dólar a R$ 4,50."
    question: "Por que a soma de +10% e -10% não dá retorno zero?"
    expected_insight: "Os fatores multiplicam: 1,10 × 0,90 = 0,99. A posição vale R$ 49.500, retorno −1%."
  - action: "Coloque a variação da ação em 0% e o dólar a R$ 5,50."
    question: "É possível ganhar em reais sem ganhar em dólares?"
    expected_insight: "Sim. Valor em USD permanece 10.000; em BRL passa a 55.000, retorno de 10% exclusivamente cambial."
  - action: "Coloque o câmbio a R$ 5,00 e a ação em −5%."
    question: "O retorno em reais coincide com o de dólares neste caso?"
    expected_insight: "Sim, −5%. Efeito cambial zero; mudança do preço gera perda de R$ 2.500."
  - action: "Mude a ação para −10% e o dólar para R$ 5,50."
    question: "O dólar mais caro compensou totalmente a queda do ativo?"
    expected_insight: "Não. 0,90 × 1,10 = 0,99: ainda há perda de R$ 500."
fallback:
  description: "100 ações passam de US$ 100 para US$ 110; câmbio de R$ 5 para R$ 4,50 por dólar. Valor USD sobe de 10.000 a 11.000, mas BRL cai de 50.000 para 49.500. Efeito ativo +R$ 5.000 e efeito câmbio −R$ 5.500; resultado total −R$ 500. Retornos USD +10%, câmbio −10%, BRL −1%."
  default_inputs: {asset_move: 10, fx: 4.5}
  default_outputs: {p1: 110, usd0: 10000, usd1: 11000, usd_pnl: 1000, brl0: 50000, brl_intermediate: 55000, brl1: 49500, asset_effect: 5000, fx_effect: -5500, total_pnl: -500, fx_move: -10, brl_return: -1}
  alternative_text: "Valor em dólares aumenta, mas cada dólar compra menos reais. Uma ponte soma a mudança de valor do ativo ao câmbio inicial e depois a mudança da taxa sobre o valor final em USD, chegando exatamente à marcação final em BRL."
validation:
  numerical_cases:
    - {name: baseline, inputs: {asset_move: 10, fx: 4.5}, expected: {p1: 110, usd1: 11000, usd_pnl: 1000, brl1: 49500, asset_effect: 5000, fx_effect: -5500, total_pnl: -500, fx_move: -10, brl_return: -1}, tolerance: 0.000001}
    - {name: only_fx, inputs: {asset_move: 0, fx: 5.5}, expected: {usd1: 10000, usd_pnl: 0, brl1: 55000, asset_effect: 0, fx_effect: 5000, total_pnl: 5000, brl_return: 10}, tolerance: 0.000001}
    - {name: only_asset, inputs: {asset_move: -5, fx: 5}, expected: {usd1: 9500, brl1: 47500, asset_effect: -2500, fx_effect: 0, total_pnl: -2500, brl_return: -5}, tolerance: 0.000001}
    - {name: offset_reverse, inputs: {asset_move: -10, fx: 5.5}, expected: {usd1: 9000, brl1: 49500, asset_effect: -5000, fx_effect: 4500, total_pnl: -500, brl_return: -1}, tolerance: 0.000001}
    - {name: max_both, inputs: {asset_move: 10, fx: 5.5}, expected: {usd1: 11000, brl1: 60500, fx_effect: 5500, total_pnl: 10500, brl_return: 21}, tolerance: 0.000001}
    - {name: min_both, inputs: {asset_move: -10, fx: 4.5}, expected: {usd1: 9000, brl1: 40500, fx_effect: -4500, total_pnl: -9500, brl_return: -19}, tolerance: 0.000001}
    - {name: non_round_fx, inputs: {asset_move: 3, fx: 5.05}, expected: {usd1: 10300, brl1: 52015, asset_effect: 1500, fx_effect: 515, total_pnl: 2015, fx_move: 1, brl_return: 4.03}, tolerance: 0.000001}
    - {name: unchanged, inputs: {asset_move: 0, fx: 5}, expected: {usd_pnl: 0, total_pnl: 0, asset_effect: 0, fx_effect: 0, brl_return: 0}, tolerance: 0.000001}
  invariants:
    - "brl1=brl0+asset_effect+fx_effect; total_pnl=asset_effect+fx_effect; brl_return=100*((1+asset_move/100)*(1+fx_move/100)-1)."
    - "asset_move=0 implica asset_effect=0; fx=fx0 implica fx_effect=0 e brl_return=asset_move."
    - "Mudar apenas fx não altera p1, usd1 nem usd_pnl. Mudar apenas asset_move não altera fx_move."
    - "Valores inicial, intermediário e final estão no domínio da ponte; contribuições podem ser negativas sem gerar patrimônio negativo no domínio."
  interactions:
    - "Validar os rótulos USD e BRL e o sentido reais por dólar. Aumento de fx beneficia a posição comprada em USD, tudo o mais constante."
    - "Contribuições negativas começam e terminam nos níveis corretos, zero é apenas traço ou rótulo. Tabela reconcilia com todos os valores."
    - "Restaurar retorna a +10% e 4,50 BRL/USD. Controles acessíveis por teclado e valores legíveis no mobile."
```

## 7. Commodities, ativos reais e digitais

Uma commodity é um bem padronizável que pode ser negociado em mercados mais amplos: petróleo, ouro, milho e café, por exemplo. O valor deriva da utilidade econômica, da oferta e demanda, da disponibilidade física e de outros fatores específicos.

Imagine comprar 100 sacas de café. É necessário especificar: que tipo e qualidade de café, de que quantidade por saca, em qual local e em quais condições de entrega? Dois preços não são necessariamente comparáveis só porque ambos se referem a café.

Diferentemente de uma ação ou de um título de dívida, uma commodity física não promete cupons ou distribuições financeiras por si mesma. Sua manutenção pode gerar custos de armazenamento, transporte, seguro ou perdas físicas. Esses elementos serão úteis quando estudarmos o custo de carrego.

Um imóvel acrescenta outra dimensão: pode gerar receitas de aluguel, além da variação de seu valor. O investimento direto no imóvel envolve administração, manutenção e uma estrutura de negociação muito diferente daquela de uma ação. A participação em um fundo imobiliário é um direito sobre um veículo financeiro, não equivale a possuir diretamente um imóvel determinado.

No caso dos ativos digitais, o instrumento pode representar um token nativo de uma rede, um direito contra um emissor ou a representação digital de outro ativo. Por exemplo, uma quantidade de BTC negociada à vista não é uma participação societária em uma empresa, e uma stablecoin pode ter estrutura de emissão, lastro e resgate distinta. A natureza do direito e o modo de custódia precisam ser compreendidos; não basta chamá-los todos de cripto.

### Índice, fundo e classe de ativo não são a mesma coisa

Um índice é uma medida construída para representar o comportamento de um conjunto de ativos segundo regras definidas. Ele próprio não é uma carteira que o investidor adquire diretamente.

Um ETF (*exchange-traded fund*) é um fundo cujas cotas são negociadas em bolsa. Pode buscar acompanhar um índice de ações, deter títulos de dívida ou seguir outra estratégia. Quem compra a cota adquire participação no fundo, não diretamente cada ativo de sua carteira. O preço de negociação pode divergir do valor patrimonial por cota.

O veículo pode mudar as regras de negociação, custos, custódia e fluxos, embora a fonte de exposição econômica esteja em seus investimentos. Antes de modelar seu risco, identifique o que ele contém.

## 8. Mercado à vista — O negócio de adquirir ou entregar o ativo

No mercado à vista (*spot* ou *cash market*), a operação compra ou vende o ativo, com entrega e pagamento segundo o prazo convencional daquele mercado. Negociar à vista não significa necessariamente liquidar no mesmo segundo ou dia: a execução fixa as obrigações, e a liquidação pode ocorrer posteriormente.

| Exemplo de negociação à vista | O comprador entrega | O comprador recebe |
|---|---|---|
| Compra de 100 ações a R$ 40 | R$ 4.000 | 100 ações |
| Compra de 10 títulos a R$ 950 | R$ 9.500 | 10 títulos, direitos aos fluxos correspondentes |
| Compra de US$ 2.000 a R$ 5 | R$ 10.000 | US$ 2.000 |
| Compra de 5 gramas de ouro físico a R$ 400/g | R$ 2.000 | 5 gramas nas condições acordadas |

Valores brutos hipotéticos, sem taxas ou ajustes; o título do exemplo é avaliado em condição em que o preço informado inclui o valor a pagar por unidade. A entrega pode ser a transferência de um saldo escriturado em conta ou custódia, não necessariamente de um objeto físico em mãos.

Em câmbio, a definição estatística do BIS para operações spot considera a troca das duas moedas com entrega em até dois dias úteis; outros mercados e instrumentos usam suas próprias convenções. Na Aula 03, aprendemos a distinguir execução, compensação e liquidação. Aqui, a distinção central é o objeto negociado: no spot, a aquisição ou alienação do ativo em si, não um contrato separado cujo valor dependa dele.

Imagine um consumidor industrial que precisa de 100 unidades de um insumo. Pode comprá-las no mercado à vista, para recebimento conforme a convenção vigente, ou negociar um contrato para adquirir o insumo em uma data futura por condições acordadas hoje. A segunda estrutura é diferente, mesmo que o objeto de referência seja o mesmo. Vamos estudar os contratos derivados a partir da próxima aula.

> **Quant Perspective** — Um cadastro de instrumentos precisa definir qual direito está sendo negociado, moeda de cotação, unidade de quantidade, convenção de preço e liquidação, identificadores e regras relevantes para fluxos. Uma ação de R$ 100, um título de R$ 100 e um par cambial cotado a R$ 100 por unidade podem ter o mesmo número de tela e exigir cálculos econômicos muito diferentes. Dados de mercado sem semântica de instrumento não são suficientes para calcular posições, fluxos e P&L.

## 9. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "Toda distribuição é ganho adicional ao preço anterior." | Compare o valor final do ativo mais os fluxos recebidos com o valor inicial; considere a condição ex-dividendo. |
| "Renda fixa tem preço fixo." | A remuneração segue regras contratuais; preços de mercado podem mudar com juros, crédito e liquidez. |
| "Se a ação subiu em dólares, ganhei em reais." | O resultado na moeda da carteira depende também da cotação cambial. |
| "ETF é uma classe de risco." | Identifique o fundo como veículo e o que ele efetivamente detém ou replica. |
| "À vista significa liquidação instantânea." | A liquidação segue a convenção do mercado. |
| "Qualquer unidade de uma commodity é indistinguível." | Qualidade, padronização, local e condições de entrega afetam o instrumento e seu preço. |

## 10. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Use os direitos econômicos, fluxos e convenções de moeda estudados. Os enunciados são fictícios; desconsidere custos e impostos, salvo se indicados."
questions:
  - id: debt-versus-equity
    type: single-choice
    learning_objective: "Distinguir direito de credor e participação societária."
    prompt: "Uma empresa emite ações e títulos de dívida prefixados. Anos depois, seus lucros triplicam e todas as obrigações são honradas conforme o contrato original. Qual afirmação está correta?"
    options:
      - {id: a, label: "O cupom do título necessariamente triplica."}
      - {id: b, label: "A melhora pode elevar o valor das ações, mas os fluxos prefixados prometidos aos credores não mudam automaticamente."}
      - {id: c, label: "Os titulares da dívida têm sempre o mesmo direito residual dos acionistas."}
    answer:
      correct_ids: [b]
      explanation: "Ação representa participação societária; título de dívida pressupõe pagamentos contratados. A melhora da empresa pode afetar o preço do título por redução do risco de crédito, mas não altera automaticamente o cupom prefixado."
    feedback:
      correct: "Exato. Valor de mercado e condição contratual de pagamento são conceitos distintos."
      incorrect: "Compare direito residual do sócio com a obrigação contratual perante o credor."
  - id: total-equity-return
    type: numeric
    learning_objective: "Calcular retorno total com distribuição sem reinvestimento."
    prompt: "Uma ação é comprada a R$ 80, paga R$ 4 de dividendos em dinheiro e acaba cotada a R$ 78. Qual foi o retorno total percentual no período, sem reinvestimento?"
    answer:
      expected_value: 2.5
      unit: "%"
      tolerance: 0.000001
      explanation: "(78 − 80 + 4)/80 = 2/80 = 2,5%. A perda de preço de R$ 2 por ação é superada pelo dividendo de R$ 4."
    feedback:
      correct: "Correto. Avalie preço mais dinheiro recebido."
      incorrect: "Some a variação de preço e o provento antes de dividir pelo preço de compra."
  - id: bond-reprice
    type: numeric
    learning_objective: "Aplicar valor presente à marcação de título com pagamento de principal e cupom."
    prompt: "Um título de face R$ 1.000 promete cupom de R$ 80 e devolução integral do principal daqui a exatamente um ano. Se a taxa de desconto anual efetiva é de 10%, qual é seu valor presente em reais? Informe até centavos."
    answer:
      expected_value: 981.818181818182
      unit: "BRL"
      tolerance: 0.005
      explanation: "O fluxo prometido é 1.080 em um ano. Dividindo por 1,10, P = R$ 981,82. O preço está abaixo do valor de face, porque a taxa de mercado excede a taxa de cupom."
    feedback:
      correct: "Isso. Desconte o principal e o cupom da data em que são recebidos."
      incorrect: "Some o pagamento do principal ao cupom e traga os dois a valor presente à taxa de mercado."
  - id: bond-sensitivity
    type: single-choice
    learning_objective: "Interpretar a marcação de títulos prefixados diante de alteração da taxa."
    prompt: "Dois títulos de R$ 1.000 de face, com cupom anual de R$ 100 e vencimentos em 2 e 5 anos, estão ao par a uma taxa de 10% a.a. A taxa de desconto comum sobe para 12%, sem mudança dos fluxos nem passagem de tempo. O que ocorre?"
    options:
      - {id: a, label: "Os preços sobem porque o cupom fica mais valioso quando os juros sobem."}
      - {id: b, label: "Os preços permanecem em R$ 1.000, pois os títulos são prefixados."}
      - {id: c, label: "Ambos os preços caem; nas condições dadas, o título de 5 anos perde mais por título."}
    answer:
      correct_ids: [c]
      explanation: "Uma taxa de desconto superior reduz o valor presente de todos os fluxos positivos. Para esse par com mesmo cupom e face, o título mais longo é mais sensível no cenário."
    feedback:
      correct: "Exato. Os cupons e o principal permanecem contratualmente iguais; muda a marcação."
      incorrect: "Use a taxa nova no denominador do valor presente, considerando os calendários dos fluxos."
  - id: quote-direction
    type: numeric
    learning_objective: "Converter corretamente a quantidade base em valor na moeda de cotação."
    prompt: "Uma mesa compra à vista US$ 3.000 pela cotação efetiva USD/BRL de 5,20. Qual valor bruto em reais ficará a pagar na liquidação?"
    answer:
      expected_value: 15600
      unit: "BRL"
      tolerance: 0.000001
      explanation: "São R$ 5,20 por US$ 1. Multiplique 3.000 USD por 5,20 BRL/USD = R$ 15.600."
    feedback:
      correct: "Correto. Unidades de dólar se cancelam; o resultado é em reais."
      incorrect: "A cotação expressa reais por dólar, portanto multiplique pela quantidade em USD."
  - id: cross-currency-return
    type: numeric
    learning_objective: "Calcular rentabilidade na moeda de referência com variação cambial."
    prompt: "Uma ação estrangeira sobe 8% em USD; no mesmo período, o dólar cai 5% em relação ao real. Qual é o retorno percentual exato em BRL, sem dividendos ou custos?"
    answer:
      expected_value: 2.6
      unit: "%"
      tolerance: 0.000001
      explanation: "1,08 × 0,95 − 1 = 0,026 = 2,6%. Somar 8% − 5% daria 3%, apenas uma aproximação."
    feedback:
      correct: "Isso. Multiplique fatores de variação, não some percentuais como se fossem exatos."
      incorrect: "Converta cada retorno em fator (1+r) e multiplique os fatores."
  - id: vehicle-versus-asset
    type: single-choice
    learning_objective: "Distinguir veículo financeiro da natureza dos ativos e suas exposições."
    prompt: "Dois ETFs negociam na mesma bolsa: um detém ações brasileiras e o outro títulos de dívida prefixados. Qual descrição é mais adequada?"
    options:
      - {id: a, label: "Os dois ETFs têm a mesma classe de exposição e reagem da mesma forma aos juros."}
      - {id: b, label: "O mecanismo de negociação pode ser similar, mas o conteúdo econômico das carteiras é distinto."}
      - {id: c, label: "Ao comprar uma cota, o investidor passa a possuir diretamente cada instrumento da carteira em seu próprio nome."}
    answer:
      correct_ids: [b]
      explanation: "ETF é um veículo de investimento. Seus ativos e regras determinam as exposições e fluxos oferecidos ao cotista."
    feedback:
      correct: "Correto. Diferencie o instrumento negociado da exposição econômica que ele proporciona."
      incorrect: "Considere os direitos associados à cota e o tipo de ativo que cada fundo mantém."
  - id: spot-settlement
    type: single-choice
    learning_objective: "Reconhecer a diferença entre natureza à vista e prazo de liquidação."
    prompt: "Um participante compra ações no mercado à vista hoje. A regra daquele mercado prevê transferência das ações e pagamento em data de liquidação posterior. Isso altera a classificação da operação?"
    options:
      - {id: a, label: "Não. A compra continua à vista; a liquidação segue o ciclo convencional do mercado."}
      - {id: b, label: "Sim. Qualquer liquidação posterior à execução transforma a operação em contrato futuro."}
      - {id: c, label: "Não existe compra até a liquidação; a execução não cria nenhuma obrigação."}
    answer:
      correct_ids: [a]
      explanation: "O negócio à vista estabelece obrigações de entrega e pagamento do ativo conforme o prazo de liquidação convencional. Isso difere de negociar um contrato derivado vinculado a um ativo de referência."
    feedback:
      correct: "Exatamente. Execução e liquidação são momentos diferentes do mesmo negócio."
      incorrect: "Não confunda o prazo operacional de transferência de um ativo com a natureza econômica do contrato."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: b, 2,5%, R$ 981,82 (tolerância absoluta de R$ 0,005 para aceitar arredondamento), c, R$ 15.600, 2,6%, b, a."
  - "Resultados percentuais informados em pontos percentuais (2,5, não 0,025); rótulo % fora do campo. Aceitar vírgula ou ponto decimal inequívoco; campo vazio não equivale a zero."
  - "Exibir feedback e explicação após tentativa individual, permitir nova tentativa e não revelar respostas previamente."
  - "Sem JS ou impressão: fornecer perguntas e gabarito em locais separados."
```

## 11. Key Takeaways

- Classifique o instrumento pelo direito econômico, fluxos e exposição, não apenas por seu ticker ou veículo de negociação.
- Ações representam participação econômica residual; títulos de dívida representam direitos contratuais. Retorno total considera os fluxos além da variação de preço.
- Em títulos de fluxos prefixados, preço e taxa de desconto se movem em sentidos opostos, dadas as premissas de avaliação. Renda fixa não significa preço fixo.
- A exposição em moeda estrangeira exige identificar corretamente a cotação e o retorno na moeda de referência da carteira.
- Spot é a negociação do ativo em si com entrega e pagamento segundo as convenções de liquidação. A natureza de contratos derivados será estudada na sequência.

**Próxima aula — Introdução aos derivativos:** vamos distinguir o ativo de referência do contrato que deriva seu valor dele e entender por que alguém desejaria negociar a exposição em vez do ativo.

## 12. Referências

- Investor.gov (SEC). [Stocks — FAQs](https://www.investor.gov/introduction-investing/investing-basics/investment-products/stocks). Participação societária, valorização, dividendos e direitos de diferentes tipos de ação.
- Investor.gov (SEC). [Ex-Dividend Dates: When Are You Entitled to Stock and Cash Dividends](https://www.investor.gov/introduction-investing/investing-basics/glossary/ex-dividend-dates-when-are-you-entitled-stock-and). Referência para a distinção entre negociação com e sem direito ao provento; regras de calendário variam por mercado.
- Investor.gov (SEC). [Bonds — FAQs](https://www.investor.gov/introduction-investing/investing-basics/investment-products/bonds-or-fixed-income-products/bonds) e [Corporate Bonds](https://www.investor.gov/introduction-investing/investing-basics/investment-products/bonds-or-fixed-income-products). Direitos dos credores, cupons, vencimento, riscos e comparação com ações.
- Tesouro Direto. [Rentabilidade dos títulos do Tesouro Direto](https://www.tesourodireto.com.br/b/rentabilidade-dos-titulos-do-tesouro-direto). Exemplos brasileiros de estruturas prefixadas, pós-fixadas e indexadas à inflação.
- FINRA/NASD. [Notice to Members 05-21, material sobre preço e yield de títulos](https://www.finra.org/sites/default/files/NoticeDocument/p013616.pdf#page=12), março de 2005, pp. 12–13. Referência para distinção entre preço, taxa de cupom, yield e risco de juros; usada apenas conceitualmente.
- BIS Data Portal. [Glossary — Spot](https://data.bis.org/help/glossary?item=Spot). Definição estatística de operação spot de câmbio e prazo de entrega das moedas.
- CME Group. [Corn & Soybean: Trading Worldwide](https://www.cmegroup.com/education/whitepapers/corn-soybean-trading-worldwide). Exemplo da influência de qualidade, oferta e demanda local e transporte no mercado físico.
- Investor.gov (SEC). [Exchange-Traded Fund (ETF)](https://www.investor.gov/introduction-investing/investing-basics/glossary/exchange-traded-fund-etf). Característica de veículo coletivo, participação do cotista e negociação em bolsa; não generaliza todas as estruturas de produtos listados.

<!-- AUTHOR: Aula 06 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema 1.0. Exemplos originais e hipotéticos; sem dados ao vivo nem retornos recomendados. Escopo: direitos, fluxos, avaliação à vista, sem antecipar precificação de derivativos, curvas completas ou regras específicas de liquidação. Referências consultadas em 28/12/2026. Fonte Markdown canônica para revisão; geração do HTML posterior pelo agente implementador. -->
