---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 1
week_title: "Market Foundations"
lesson_number: 2
lesson_id: "aqf-w01-l02"
title: "Moeda, juros e valor do dinheiro no tempo"
version: "0.1.0"
status: "draft"
guiding_question: "Quanto vale hoje um valor que só será recebido no futuro?"
prerequisites: ["aqf-w01-l01"]
learning_objectives:
  - "Explicar as funções da moeda e a relação entre juros e custo de oportunidade."
  - "Distinguir juros simples e compostos e converter taxas entre períodos e convenções."
  - "Calcular valores futuros e presentes e interpretar o preço de fluxos financeiros."
  - "Distinguir crescimento nominal de ganho real de poder de compra."
estimated_minutes:
  guided_study: 40
  independent_reading: 60
  labs_and_exercises: 30
  review_or_mentoring: 30
next_lesson_id: "aqf-w01-l03"
tags: ["moeda", "juros", "capitalização", "desconto", "inflação", "valor presente"]
---

# Moeda, juros e valor do dinheiro no tempo

## 1. Motivação — R$ 10 mil hoje ou R$ 12 mil depois?

Uma empresa vendeu um equipamento e recebeu duas propostas de pagamento:

- R$ 10 mil imediatamente.
- R$ 12 mil daqui a dois anos.

A segunda proposta envolve receber R$ 2 mil a mais. Mas a primeira permite que a empresa utilize o dinheiro durante os próximos dois anos.

Qual proposta tem maior valor econômico?

Na aula anterior, entendemos que escolher uma alternativa significa abrir mão de outra. Agora, vamos descobrir como essa ideia se transforma em **uma das ferramentas mais importantes de todo o mercado financeiro: trazer valores de diferentes datas para uma mesma referência temporal**.

Os valores, taxas, contratos e cenários numéricos desta aula são hipotéticos. Salvo indicação contrária, não há impostos, tarifas, aportes ou retiradas intermediárias nos exemplos.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Explicar as funções da moeda e a relação entre juros e custo de oportunidade.
- Distinguir juros simples e compostos e converter taxas entre períodos e convenções.
- Calcular valores futuros e presentes e interpretar o preço de fluxos financeiros.
- Distinguir crescimento nominal de ganho real de poder de compra.

**Pré-requisito:** Aula 01 — Fundamentos econômicos e formação de preços.

## 3. Por que existe dinheiro?

Imagine um engenheiro que deseja comprar pão. Em uma economia sem moeda, ele teria de encontrar um padeiro que, além de ter pão para vender, estivesse interessado em receber exatamente o serviço que o engenheiro oferece.

Com dinheiro, os dois problemas se separam. O engenheiro recebe por seu trabalho e utiliza esse dinheiro para comprar pão; o padeiro pode usar o que recebeu para comprar farinha, contratar alguém ou pagar uma dívida.

A moeda desempenha quatro funções econômicas intimamente relacionadas:

| Função | O que permite | Exemplo |
|---|---|---|
| Meio de troca | Comprar e vender sem escambo direto | Pagar R$ 20 por um almoço. |
| Unidade de conta | Medir e comparar valores | Comparar dois produtos de R$ 80 e R$ 100. |
| Reserva de valor | Transportar poder de compra ao longo do tempo | Guardar dinheiro para uma compra futura. |
| Padrão de pagamento diferido | Expressar obrigações a serem liquidadas no futuro | Contratar uma dívida de R$ 10 mil. |

O real é uma **moeda fiduciária**: seu uso não depende de ser conversível em uma quantidade fixa de ouro. A aceitação da moeda, as instituições que a sustentam e a possibilidade de utilizá-la para cumprir obrigações são centrais para seu funcionamento.

Dinheiro também não precisa existir na forma de cédulas. O saldo em conta corrente de um banco é um direito do depositante perante a instituição financeira e pode ser utilizado para pagamentos. Na Aula 03, vamos entender melhor de onde vêm esses saldos e que papel os bancos desempenham.

Uma moeda desempenhar a função de reserva de valor não significa que seu poder de compra seja constante. Ter R$ 100 hoje e continuar com R$ 100 daqui a um ano são situações iguais em quantidade nominal de dinheiro, mas não necessariamente em quantidade de bens que podemos adquirir.

## 4. Juros — O preço do dinheiro ao longo do tempo

### O que está sendo negociado?

Imagine uma pessoa que empreste R$ 10 mil a uma empresa, com a condição de receber R$ 11 mil um ano depois.

A empresa obtém a possibilidade de usar R$ 10 mil agora, em vez de esperar até acumular esse dinheiro. Quem empresta abre mão de utilizar os recursos durante um ano e recebe R$ 1 mil em troca. Os R$ 10 mil iniciais são o **principal**; os R$ 1 mil são os **juros**; a relação entre juros e principal determina a taxa neste período: 10% ao ano.

O mercado de juros coordena, entre outras coisas, a transferência de recursos entre quem dispõe de dinheiro e quem precisa dele. O custo de oportunidade é parte central dessa relação: quem empresta renuncia a outras possibilidades de usar ou remunerar o capital. A taxa também depende das condições do empréstimo, do prazo e da probabilidade de receber o pagamento.

As taxas não são iguais em todas as operações. No Brasil, a Selic é uma referência básica que influencia o custo de financiamento e a remuneração de diversas aplicações. Isso não significa que todas as dívidas ou aplicações sejam remuneradas pela mesma taxa que a Selic.

### Juros simples versus juros compostos

Suponha que os R$ 10 mil sejam emprestados por três anos à taxa de 10% ao ano, com pagamento de todo o saldo ao final.

Em **juros simples**, os juros são calculados sempre sobre o principal inicial. Em **juros compostos**, cada período começa com o saldo acumulado do período anterior — os juros incorporados ao saldo também produzem juros.

| Fim do período | Juros simples | Juros compostos |
|---|---:|---:|
| Início | R$ 10.000 | R$ 10.000 |
| Ano 1 | R$ 11.000 | R$ 11.000 |
| Ano 2 | R$ 12.000 | R$ 12.100 |
| Ano 3 | R$ 13.000 | R$ 13.310 |

Se $PV$ (*present value*, valor presente) é o principal, $i$ é a taxa por período em forma decimal e $n$ é o número de períodos, o montante futuro $FV$ (*future value*, valor futuro) será:

- Juros simples: $FV = PV(1+in)$.
- Juros compostos: $FV = PV(1+i)^n$.

No primeiro caso, o crescimento do saldo é linear. No segundo, para taxa positiva, cada período adiciona juros sobre uma base progressivamente maior.

```aqf-widget
schema_version: "1.0"
id: compound-interest
type: interactive-chart
title: "A diferença que o tempo faz"
learning_objective: "Visualizar como a capitalização de juros altera a trajetória do saldo."
instruction: "Comece com R$ 10 mil e varie a taxa anual e o prazo. Compare o saldo final nos dois regimes de juros."
data:
  kind: hypothetical
  principal_BRL: 10000
assumptions:
  - "Taxa constante; juros simples sobre o principal ou juros compostos incorporados ao saldo uma vez ao ano."
  - "Nenhuma entrada ou saída de dinheiro antes do vencimento."
inputs:
  - {id: rate, label: "Taxa de juros anual", type: slider, unit: "% a.a.", min: 0, max: 20, step: 1, default: 10}
  - {id: n, label: "Prazo", type: slider, unit: "anos", min: 1, max: 10, step: 1, default: 3}
model:
  definitions:
    - {symbol: rate, unit: "% a.a.", meaning: "Taxa anual digitada"}
    - {symbol: i, unit: "decimal/ano", meaning: "Taxa anual em forma decimal"}
    - {symbol: n, unit: "anos", meaning: "Prazo em anos inteiros"}
    - {symbol: t, unit: "anos", meaning: "Ano no gráfico"}
    - {symbol: P, unit: "BRL", meaning: "Principal fixo"}
    - {symbol: simple_t, unit: "BRL", meaning: "Saldo simples no ano t"}
    - {symbol: compound_t, unit: "BRL", meaning: "Saldo composto no ano t"}
    - {symbol: simple, unit: "BRL", meaning: "Saldo simples no vencimento"}
    - {symbol: compound, unit: "BRL", meaning: "Saldo composto no vencimento"}
    - {symbol: delta, unit: "BRL", meaning: "Diferença entre os dois montantes"}
  expressions:
    - {target: P, formula: "10000"}
    - {target: i, formula: "rate / 100"}
    - {target: simple_t, formula: "P * (1 + i * t)"}
    - {target: compound_t, formula: "P * (1 + i)^t"}
    - {target: simple, formula: "P * (1 + i * n)"}
    - {target: compound, formula: "P * (1 + i)^n"}
    - {target: delta, formula: "compound - simple"}
visualization:
  kind: cartesian
  x_axis: {label: "Tempo", unit: "anos", scale: linear, domain: [0, 10]}
  y_axis: {label: "Saldo acumulado", unit: "BRL", scale: linear, domain: [0, 65000]}
  series:
    - {variable: simple_t, label: "Juros simples", color_token: blue, line: dashed}
    - {variable: compound_t, label: "Juros compostos", color_token: green, line: solid}
  sampling: "Gerar pontos em t=0,1,...,n; unir apenas esses pontos. Não desenhar valores após o vencimento. Rótulos no ponto inicial e nos montantes finais. As linhas indicam evolução entre pontos, não crédito diário de juros."
  layout: "Para maximizar legibilidade, ajustar o eixo x de 0 a n anos e o eixo y de 0 até teto de compound arredondado para o próximo múltiplo de 5000 BRL, nunca menor que 15000. Os domínios declarados são os limites globais possíveis; o domínio visível se ajusta ao prazo, usa uma única escala para as duas séries e é sempre rotulado. Diferenciar estilos e, se as curvas coincidirem, mostrar rótulo único de coincidência."
  highlights:
    - {x: n, y: simple, label: "Saldo simples", color_token: blue}
    - {x: n, y: compound, label: "Saldo composto", color_token: green}
outputs:
  - {id: simple, variable: simple, label: "Saldo com juros simples", unit: "BRL", decimals: 2}
  - {id: compound, variable: compound, label: "Saldo com juros compostos", unit: "BRL", decimals: 2}
  - {id: difference, variable: delta, label: "Diferença devido à capitalização", unit: "BRL", decimals: 2}
behavior:
  update: "Recalcular gráfico e métricas em toda alteração; recalibrar os eixos claramente; valores formatados em R$; nenhum arredondamento durante o cálculo."
  reset: true
  invalid_input: "Restringir rate a 0–20 e n a 1–10, ambos inteiros; não calcular fora desse domínio."
  persistence: false
experiments:
  - action: "Aumente o prazo de 3 para 10 anos, mantendo a taxa de 10%."
    question: "Por que a diferença entre os saldos aumenta?"
    expected_insight: "Os juros compostos são calculados sobre juros anteriores, enquanto o principal dos juros simples é sempre o mesmo."
  - action: "Ajuste o prazo para um ano."
    question: "Os dois regimes ainda produzem resultados diferentes?"
    expected_insight: "Não. No primeiro período a base de cálculo é igual."
fallback:
  description: "Principal R$ 10.000, taxa 10% a.a., prazo 3 anos. Ano 0: ambos R$ 10.000; ano 1: ambos R$ 11.000; ano 2: R$ 12.000 simples e R$ 12.100 compostos; ano 3: R$ 13.000 simples e R$ 13.310 compostos."
  default_inputs: {rate: 10, n: 3}
  default_outputs: {simple: 13000, compound: 13310, delta: 310}
  alternative_text: "As curvas coincidem no início e no ano 1. Após isso, à taxa positiva, o saldo composto fica acima do simples: diferença de R$ 310 no ano 3."
validation:
  numerical_cases:
    - {name: baseline, inputs: {rate: 10, n: 3}, expected: {simple: 13000, compound: 13310, delta: 310}, tolerance: 0.000001}
    - {name: zero_rate, inputs: {rate: 0, n: 10}, expected: {simple: 10000, compound: 10000, delta: 0}, tolerance: 0.000001}
    - {name: one_period, inputs: {rate: 10, n: 1}, expected: {simple: 11000, compound: 11000, delta: 0}, tolerance: 0.000001}
    - {name: five_years, inputs: {rate: 5, n: 5}, expected: {simple: 12500, compound: 12762.815625, delta: 262.815625}, tolerance: 0.000001}
    - {name: upper_domain, inputs: {rate: 20, n: 10}, expected: {simple: 30000, compound: 61917.364224, delta: 31917.364224}, tolerance: 0.000001}
  invariants:
    - "Ambas as séries começam em P. Para rate >= 0 e n >= 1, compound >= simple."
    - "As séries coincidem no ano 1 e em todos os anos quando rate=0."
    - "Nenhum valor excede R$ 65000. O último ponto de cada série coincide com a respectiva métrica."
  interactions:
    - "Cada controle atualiza os pontos, os eixos e as métricas; os rótulos dos montantes coincidentes não se sobrepõem."
    - "Restaurar retorna a 10%, 3 anos e resultados do fallback."
    - "Sem divisões por zero, NaN, Infinity ou controles que não funcionam."
```

## 5. Uma taxa só faz sentido quando conhecemos sua convenção

### Comparar taxas em períodos diferentes

Imagine duas taxas: 1% ao mês e 12% ao ano. Elas parecem equivalentes, mas não são necessariamente.

Com juros compostos mensais, 1% ao mês significa multiplicar o saldo por 1,01 a cada mês. Ao fim de 12 meses, o fator acumulado é $1{,}01^{12}$. Logo, a taxa anual efetiva é:

$$
i_{a}=(1+0{,}01)^{12}-1\approx 12{,}68\%
$$

Para fazer o caminho contrário, se a taxa efetiva anual for 12%, a taxa mensal equivalente será:

$$
i_{m}=(1+0{,}12)^{1/12}-1\approx 0{,}9489\%
$$

Taxas equivalentes produzem o mesmo fator de crescimento ao longo de um mesmo intervalo. Multiplicar ou dividir a taxa pelo número de períodos funciona para uma convenção proporcional, não para encontrar taxas efetivas equivalentes em juros compostos.

| Como a taxa é expressa | Taxa efetiva ao ano |
|---|---:|
| 1% efetivo ao mês | 12,6825% |
| 12% efetivo ao ano | 12% |
| 12% nominal ao ano, com capitalização mensal de 1% | 12,6825% |

Aqui, "nominal" significa **taxa anual declarada proporcionalmente**, distinta da efetiva anual em função da capitalização. Mais adiante, usaremos "nominal" em outro contexto: distinguir uma taxa monetária de uma taxa corrigida pela inflação. É importante reconhecer qual sentido está em uso.

### O calendário também faz parte da taxa

Em sistemas financeiros, uma taxa anual precisa ser combinada com a maneira como o contrato conta o tempo. Por exemplo, sob juros compostos:

- Se a convenção é um ano de 365 dias corridos, 30 dias correspondem a $30/365$ de um ano.
- Se a convenção é um ano de 252 dias úteis, 21 dias úteis correspondem a $21/252$ de um ano.

Com uma taxa efetiva anual de 12%, os fatores seriam $(1{,}12)^{30/365}$ e $(1{,}12)^{21/252}$, respectivamente. São duas convenções ilustrativas; a correta depende do instrumento.

Outra linguagem recorrente de mercado é o **basis point** (*bp*, ponto-base). Um bp equivale a 0,01 ponto percentual. Quando uma taxa sobe de 10% para 10,25%, ela sobe 25 bps, não 25%.

> **Quant Perspective** — Uma API que envia uma taxa de 0,12 pode estar usando a escala decimal (12%) enquanto outra envia 12. O sistema precisa conhecer unidade, período, regime de capitalização e calendário, não apenas o número recebido. Essa diferença pode alterar substancialmente a precificação.

## 6. Valor presente — Quanto vale uma promessa de pagamento?

### Capitalizar e descontar são movimentos inversos

Voltemos à proposta de receber R$ 10 mil hoje ou R$ 12 mil em dois anos. Suponha que a empresa tenha uma alternativa comparável que renda 10% efetivos ao ano e que os pagamentos prometidos sejam certos.

Podemos levar os R$ 10 mil para o futuro usando a taxa de 10%:

$$
FV=10.000\times 1{,}10^2=12.100
$$

Sob essas hipóteses, receber R$ 10 mil hoje equivale a receber R$ 12.100 em dois anos. O pagamento de R$ 12 mil daqui a dois anos ficaria R$ 100 abaixo da alternativa naquela data.

Mas o mercado costuma fazer o caminho inverso: dado um pagamento futuro, quanto ele vale hoje? Basta inverter a capitalização.

$$
PV=\frac{FV}{(1+i)^n}
$$

Para os R$ 12 mil prometidos, descontados a 10% por dois anos, o valor presente é R$ 9.917,36. Este é o valor que, capitalizado à taxa de referência, geraria R$ 12 mil no prazo.

O **desconto** coloca valores de datas distintas na mesma unidade de comparação: reais de hoje, na perspectiva da taxa de referência utilizada.

```aqf-widget
schema_version: "1.0"
id: present-value
type: financial-simulator
title: "O mesmo pagamento em datas diferentes"
learning_objective: "Entender o desconto de fluxos futuros e a relação inversa entre valor presente e taxa."
instruction: "A proposta A paga R$ 10 mil hoje; a proposta B paga R$ 12 mil no vencimento. Altere o prazo da B e a taxa de referência para comparar as duas em reais de hoje."
data:
  kind: hypothetical
  payment_now_BRL: 10000
  payment_future_BRL: 12000
assumptions:
  - "Pagamentos certos, mesma moeda, mesma base de comparação econômica e taxa efetiva anual constante."
  - "A taxa de referência representa a remuneração de uma alternativa comparável; não há custos, impostos ou restrições."
inputs:
  - {id: rate, label: "Taxa de referência", type: slider, unit: "% a.a.", min: 0, max: 20, step: 0.5, default: 10}
  - {id: n, label: "Prazo da proposta B", type: slider, unit: "anos", min: 1, max: 5, step: 1, default: 2}
model:
  definitions:
    - {symbol: rate, unit: "% a.a.", meaning: "Taxa expressa em percentagem"}
    - {symbol: i, unit: "decimal/ano", meaning: "Taxa de desconto em decimal"}
    - {symbol: n, unit: "anos", meaning: "Prazo da proposta B"}
    - {symbol: A, unit: "BRL", meaning: "Proposta imediata"}
    - {symbol: B, unit: "BRL", meaning: "Pagamento futuro da proposta B"}
    - {symbol: factor, unit: "dimensionless", meaning: "Fator de desconto"}
    - {symbol: pv, unit: "BRL de hoje", meaning: "Valor presente da proposta B"}
    - {symbol: delta, unit: "BRL de hoje", meaning: "Diferença B menos A em valor presente"}
    - {symbol: break_even, unit: "% a.a.", meaning: "Taxa efetiva anual que torna A e B equivalentes"}
  expressions:
    - {target: A, formula: "10000"}
    - {target: B, formula: "12000"}
    - {target: i, formula: "rate / 100"}
    - {target: factor, formula: "1 / (1 + i)^n"}
    - {target: pv, formula: "B * factor"}
    - {target: delta, formula: "pv - A"}
    - {target: break_even, formula: "100 * ((B/A)^(1/n) - 1)"}
visualization:
  kind: timeline-comparison
  layout: "Em cima, uma linha do tempo com hoje (t=0) à esquerda e anos 1 a n até o vencimento à direita. A proposta A recebe R$ 10 mil em t=0. A proposta B recebe R$ 12 mil em t=n; seta de desconto aponta do fluxo futuro para t=0, rotulada '÷ (1 + taxa)^prazo'. Rótulos mostram a taxa e o prazo atuais. Embaixo, comparar duas barras lado a lado ou horizontais em escala comum 0–12000, ambas rotuladas 'valor em reais de hoje': A=10000 fixo e B=pv dinâmico. Em mobile empilhar, preservando os dois momentos e as barras. Não usar escala visual distinta nem confundir o pagamento futuro (sempre R$ 12 mil) com pv."
  labels: ["Hoje", "Vencimento", "Valor presente", "Proposta A", "Proposta B"]
outputs:
  - {id: present-value, variable: pv, label: "Valor presente de B", unit: "BRL de hoje", decimals: 2}
  - {id: difference, variable: delta, label: "Diferença B − A em reais de hoje", unit: "BRL de hoje", decimals: 2}
  - {id: equality-rate, variable: break_even, label: "Taxa de equivalência das propostas", unit: "% a.a.", decimals: 2}
behavior:
  update: "Alterar taxa recalcula desconto, pv, diferença e barras; alterar prazo recalcula também a posição/legenda temporal, os ticks da linha e a taxa de equivalência. Indicar 'B vale mais', 'A vale mais' ou 'Equivalentes' sob as hipóteses, segundo delta arredondado somente para a indicação em centavos (abs(delta)<0,005 equivale na exibição); não apresentar recomendação de investimento. Indicar sinais monetários explicitamente."
  reset: true
  invalid_input: "Aceitar somente taxa entre 0 e 20 em passos de 0,5 e prazo inteiro de 1 a 5."
  persistence: false
experiments:
  - action: "Reduza a taxa de 10% para 5% e mantenha dois anos."
    question: "Por que a proposta futura passa a valer mais em reais de hoje?"
    expected_insight: "Quanto menor a remuneração sacrificada ao esperar, menor o desconto aplicado ao pagamento futuro."
  - action: "Aumente o prazo, mantendo o pagamento de R$ 12 mil."
    question: "O que ocorre com o valor presente se a taxa for positiva?"
    expected_insight: "O valor diminui; demora maior exige descontar por mais períodos."
fallback:
  description: "A paga R$ 10.000 hoje; B paga R$ 12.000 em dois anos. À taxa de 10% a.a., PV(B)=R$ 9.917,36, diferença de −R$ 82,64 em relação a A. Taxa de equivalência ≈9,54% a.a."
  default_inputs: {rate: 10, n: 2}
  default_outputs: {pv: 9917.355371900826, delta: -82.644628099174, break_even: 9.544511501033}
  alternative_text: "A linha do tempo traz B de dois anos para hoje. Os dois valores atuais são comparados na mesma escala: A supera B sob as premissas do modelo."
validation:
  numerical_cases:
    - {name: baseline, inputs: {rate: 10, n: 2}, expected: {pv: 9917.355371900826, delta: -82.644628099174, break_even: 9.544511501033}, tolerance: 0.000001}
    - {name: lower_rate, inputs: {rate: 5, n: 2}, expected: {pv: 10884.353741496598, delta: 884.353741496598, break_even: 9.544511501033}, tolerance: 0.000001}
    - {name: zero_rate, inputs: {rate: 0, n: 2}, expected: {pv: 12000, delta: 2000}, tolerance: 0.000001}
    - {name: upper_domain, inputs: {rate: 20, n: 5}, expected: {pv: 4822.530864197532, delta: -5177.469135802468}, tolerance: 0.000001}
    - {name: equivalence, inputs: {rate: 20, n: 1}, expected: {pv: 10000, delta: 0, break_even: 20}, tolerance: 0.000001}
  invariants:
    - "pv*(1+i)^n = B; A e B permanecem fixos."
    - "pv decresce com a taxa e, para taxa positiva, com o prazo. Se rate=0, pv=B em qualquer prazo."
    - "12000 / (1 + break_even/100)^n = 10000, independente da taxa selecionada."
  interactions:
    - "Alterar os controles atualiza valores, barras e linha do tempo; a taxa de equivalência só depende de n."
    - "Mostrar equivalência para rate=20 e n=1; restaurar retorna à comparação original."
    - "Controles acessíveis por teclado e unidades visíveis."
```

### E quando existe mais de um pagamento?

Um contrato financeiro pode gerar vários **fluxos de caixa** (*cash flows*): entradas ou saídas de dinheiro em datas específicas.

Considere um título hipotético que paga R$ 500 ao fim do primeiro ano e R$ 10.500 ao fim do segundo. Com taxa de desconto constante de 10% a.a., cada pagamento deve ser trazido separadamente para hoje.

| Data do pagamento | Valor a receber | Valor presente |
|---|---:|---:|
| Ano 1 | R$ 500 | R$ 454,55 |
| Ano 2 | R$ 10.500 | R$ 8.677,69 |
| **Total** | **R$ 11.000** | **R$ 9.132,23** |

O total usa os valores sem arredondamento intermediário; por isso os centavos podem diferir da soma das parcelas exibidas.

Em geral, para um conjunto de fluxos $CF_t$ em datas $t$ e uma taxa de desconto constante por período $i$:

$$
PV=\sum_{t=1}^{n}\frac{CF_t}{(1+i)^t}
$$

Se fosse necessário pagar um preço inicial $P$ para adquirir esses fluxos, o **valor presente líquido** (VPL, ou *net present value*, NPV) do comprador seria $PV-P$. Um VPL positivo significa que os fluxos, avaliados sob a taxa adotada, valem mais do que o preço pago; um VPL negativo significa o contrário. Não é uma garantia de resultado realizado.

### Uma consequência importante para o mercado

Se um título promete um pagamento fixo de R$ 1.100 daqui a um ano, quanto vale hoje? Com uma taxa comparável de 10% a.a., seu valor-modelo é R$ 1.000. Se a taxa de referência sobe para 12% a.a., o mesmo pagamento passa a valer R$ 982,14.

Nada mudou no valor que o título promete pagar. Mudou a remuneração que se pode obter em alternativas comparáveis. Por isso, **quando a taxa de desconto sobe, o preço-modelo de fluxos futuros positivos e fixos cai**, mantidas as demais condições.

No mercado, títulos e contratos podem ter remuneração prefixada (taxa estabelecida no início) ou pós-fixada (remuneração dependente de um indicador observado no tempo). No Brasil, a Selic e a taxa DI são exemplos de referências frequentemente usadas. A taxa DI, apurada pela B3 a partir de operações de curtíssimo prazo entre instituições financeiras, costuma ser divulgada em base anual de 252 dias úteis. Um fluxo pós-fixado pode mudar quando as taxas de referência mudam, portanto o raciocínio do exemplo de pagamento fixo não pode ser transplantado automaticamente.

O modelo com uma única taxa é uma primeira aproximação. Aprenderemos posteriormente a lidar com prazos, funding, características contratuais e riscos diferentes. Por enquanto, a ideia central é que preços financeiros incorporam **o tempo dos pagamentos e a remuneração alternativa do capital**.

## 7. Inflação e juros reais — Mais dinheiro significa mais poder de compra?

Imagine que uma cesta de produtos custe R$ 100 hoje. Com R$ 1.000, você consegue comprar dez cestas.

Depois de um ano, seu saldo aumentou 10%, para R$ 1.100. Mas, nesse mesmo período, a cesta encareceu 6% e passou a custar R$ 106. Agora seu saldo compra aproximadamente 10,38 cestas, não onze.

A **inflação** mede a variação do nível de preços de uma cesta representativa de bens e serviços. O IPCA, calculado pelo IBGE, é uma referência brasileira de inflação ao consumidor. Uma queda no nível geral de preços é chamada de deflação. A cesta pessoal de cada pessoa pode sofrer uma variação diferente da média medida pelo índice.

Uma taxa **nominal**, neste contexto, mede o crescimento em dinheiro. A taxa **real** mede a variação do poder de compra após considerar a inflação do mesmo período.

Se $i$ é a taxa nominal efetiva em decimal e $\pi$ é a inflação em decimal, a relação exata é:

$$
1+r=\frac{1+i}{1+\pi}
\qquad\Longrightarrow\qquad
r=\frac{1+i}{1+\pi}-1
$$

No nosso exemplo, $r=1{,}10/1{,}06-1\approx 3{,}77\%$. Subtrair inflação da taxa nominal (10% − 6% = 4%) é uma aproximação, útil quando taxas são pequenas, mas não é o cálculo exato.

```aqf-widget
schema_version: "1.0"
id: real-interest
type: financial-simulator
title: "O que acontece com seu poder de compra?"
learning_objective: "Distinguir crescimento monetário nominal e ganho real."
instruction: "Ajuste o rendimento nominal e a inflação ao longo de um ano. Compare quantas cestas R$ 1.000 compram hoje e quantas o saldo final compra no futuro."
data:
  kind: hypothetical
  initial_balance_BRL: 1000
  initial_basket_BRL: 100
assumptions:
  - "A cesta não muda de qualidade ou composição e seu preço cresce exatamente à taxa de inflação selecionada."
  - "Rendimento nominal e inflação são taxas efetivas observadas no mesmo período de um ano."
inputs:
  - {id: rate, label: "Rendimento nominal", type: slider, unit: "% no ano", min: 0, max: 20, step: 1, default: 10}
  - {id: inflation, label: "Inflação", type: slider, unit: "% no ano", min: 0, max: 20, step: 1, default: 6}
model:
  definitions:
    - {symbol: rate, unit: "%", meaning: "Taxa nominal em percentagem"}
    - {symbol: inflation, unit: "%", meaning: "Inflação em percentagem"}
    - {symbol: i, unit: "decimal", meaning: "Taxa nominal transformada"}
    - {symbol: pi, unit: "decimal", meaning: "Inflação transformada"}
    - {symbol: balance, unit: "BRL", meaning: "Saldo nominal após um ano"}
    - {symbol: basket_price, unit: "BRL/cesta", meaning: "Preço da cesta após um ano"}
    - {symbol: baskets0, unit: "cestas", meaning: "Quantidade de cestas que o saldo inicial compra"}
    - {symbol: baskets1, unit: "cestas", meaning: "Quantidade equivalente de cestas que o saldo final compra"}
    - {symbol: real_rate, unit: "%", meaning: "Rendimento real exato em percentagem"}
    - {symbol: real_balance, unit: "BRL de hoje (ajustado por inflação)", meaning: "Saldo final expresso no poder de compra inicial"}
  expressions:
    - {target: i, formula: "rate / 100"}
    - {target: pi, formula: "inflation / 100"}
    - {target: balance, formula: "1000 * (1 + i)"}
    - {target: basket_price, formula: "100 * (1 + pi)"}
    - {target: baskets0, formula: "1000 / 100"}
    - {target: baskets1, formula: "balance / basket_price"}
    - {target: real_rate, formula: "100 * ((1 + i) / (1 + pi) - 1)"}
    - {target: real_balance, formula: "balance / (1 + pi)"}
visualization:
  kind: scenario-comparison
  layout: "Dois quadros 'Hoje' e 'Daqui a um ano'. Em cada quadro, mostrar o saldo, preço da cesta e a quantidade equivalente comprável. Usar fileiras de até 12 símbolos simples de cesta, com preenchimento parcial do último para frações; manter escala visual idêntica, disposição fixa de 12 unidades e rótulo numérico com duas casas. As 10 cestas iniciais não mudam. Indicar que as frações representam poder de compra equivalente, não compras necessariamente fracionadas. Em telas pequenas empilhar. Ao lado/abaixo mostrar nominal versus inflação versus rendimento real, com sinal no resultado real."
outputs:
  - {id: final-balance, variable: balance, label: "Saldo nominal no fim do ano", unit: "BRL", decimals: 2}
  - {id: final-basket-price, variable: basket_price, label: "Preço futuro da cesta", unit: "BRL/cesta", decimals: 2}
  - {id: baskets, variable: baskets1, label: "Poder de compra futuro", unit: "cestas equivalentes", decimals: 2}
  - {id: real, variable: real_rate, label: "Rendimento real", unit: "% no ano", decimals: 2}
  - {id: real-balance, variable: real_balance, label: "Saldo final em poder de compra de hoje", unit: "BRL de hoje", decimals: 2}
behavior:
  update: "Ao mudar rate, atualizar saldo futuro; ao mudar inflation, atualizar preço futuro. Ambos recalculam cestas, saldo real e taxa real. Semáforo textual: ganhou, manteve ou perdeu poder de compra segundo o sinal de rate-inflation; cor nunca é único indicador."
  reset: true
  invalid_input: "Restringir ambas as entradas a inteiros de 0 a 20."
  persistence: false
experiments:
  - action: "Ajuste a inflação para 10% e mantenha o rendimento em 10%."
    question: "O saldo nominal cresceu. E o poder de compra?"
    expected_insight: "Permanece igual: exatamente 10 cestas."
  - action: "Ajuste o rendimento para 5% e mantenha a inflação em 10%."
    question: "É possível ganhar juros e, ainda assim, perder poder de compra?"
    expected_insight: "Sim. O saldo aumenta para R$ 1.050, mas a cesta passa a R$ 110. O saldo equivale a 9,55 cestas."
fallback:
  description: "Hoje: saldo R$ 1.000, cesta R$ 100, 10 cestas. Após um ano a 10% nominal e inflação de 6%: saldo R$ 1.100, cesta R$ 106, 10,38 cestas equivalentes, poder de compra de R$ 1.037,74 de hoje e rendimento real de +3,77%."
  default_inputs: {rate: 10, inflation: 6}
  default_outputs: {balance: 1100, basket_price: 106, baskets0: 10, baskets1: 10.377358490566, real_rate: 3.773584905660, real_balance: 1037.735849056604}
  alternative_text: "O saldo aumentou 10%, mas a quantidade de cestas que pode comprar aumentou cerca de 3,77%."
validation:
  numerical_cases:
    - {name: baseline, inputs: {rate: 10, inflation: 6}, expected: {balance: 1100, basket_price: 106, baskets1: 10.377358490566, real_rate: 3.773584905660, real_balance: 1037.735849056604}, tolerance: 0.000001}
    - {name: purchasing_power_loss, inputs: {rate: 5, inflation: 10}, expected: {balance: 1050, basket_price: 110, baskets1: 9.545454545455, real_rate: -4.545454545455, real_balance: 954.545454545455}, tolerance: 0.000001}
    - {name: equality, inputs: {rate: 6, inflation: 6}, expected: {balance: 1060, basket_price: 106, baskets1: 10, real_rate: 0, real_balance: 1000}, tolerance: 0.000001}
    - {name: zero, inputs: {rate: 0, inflation: 0}, expected: {balance: 1000, basket_price: 100, baskets1: 10, real_rate: 0, real_balance: 1000}, tolerance: 0.000001}
    - {name: upper_yield, inputs: {rate: 20, inflation: 0}, expected: {balance: 1200, basket_price: 100, baskets1: 12, real_rate: 20, real_balance: 1200}, tolerance: 0.000001}
    - {name: upper_inflation, inputs: {rate: 0, inflation: 20}, expected: {balance: 1000, basket_price: 120, baskets1: 8.333333333333, real_rate: -16.666666666667, real_balance: 833.333333333333}, tolerance: 0.000001}
  invariants:
    - "baskets1 = balance/basket_price = real_balance/100; baskets0 = 10."
    - "real_rate é positivo se rate>inflation, negativo se rate<inflation e zero se rate=inflation."
    - "Quantidade equivalente de cestas está entre 8,333333 e 12 em todo o domínio."
  interactions:
    - "O slider de rendimento não modifica o preço futuro da cesta. O slider de inflação não modifica o saldo nominal futuro."
    - "Ambos modificam cestas e resultados reais; a fileira de hoje é fixa; restaurar regressa a 10% e 6%."
    - "Exibir frações de cesta com precisão visual suficiente, rótulos, sinais e texto acessível."
```

Não confunda este ajuste pela inflação com o desconto a valor presente da seção anterior. Lá usamos a remuneração alternativa do capital para comparar fluxos em datas diferentes; aqui usamos a variação dos preços para comparar poder de compra.

Quando tomamos uma decisão hoje, a inflação futura ainda não é necessariamente conhecida. Podemos estimar o rendimento real usando a inflação esperada; posteriormente, o rendimento real observado dependerá da inflação que de fato ocorreu.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "Uma taxa de 1% ao mês equivale sempre a 12% ao ano." | Sob capitalização mensal composta, a taxa anual efetiva é aproximadamente 12,68%. |
| "Dinheiro próprio não tem custo porque não pago juros a ninguém." | Existe custo de oportunidade associado à melhor alternativa comparável de remuneração do capital. |
| "Receber R$ 12 mil é sempre melhor do que receber R$ 10 mil." | Datas, condições de pagamento e taxa de referência importam; compare valores na mesma data. |
| "A alta da taxa de juros aumenta o valor de todo título." | Para pagamentos positivos fixos, maior taxa de desconto reduz seu valor presente, mantendo as demais condições. |
| "Um rendimento de 8% e uma inflação de 10% significam que não houve perda porque o saldo aumentou." | O saldo monetário cresceu, mas seu poder de compra caiu. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Use a calculadora se necessário. O importante é reconhecer qual taxa, fluxo ou unidade está sendo comparada."
questions:
  - id: money-function
    type: single-choice
    learning_objective: "Identificar funções econômicas da moeda."
    prompt: "Uma empresa expressa todos os seus contratos, custos e receitas em reais, mesmo quando não haverá pagamento imediato. Qual função da moeda permite especialmente comparar esses valores?"
    options:
      - {id: a, label: "Unidade de conta."}
      - {id: b, label: "Reserva de valor perfeita."}
      - {id: c, label: "Meio de troca física exclusivamente em cédulas."}
    answer:
      correct_ids: [a]
      explanation: "A unidade de conta oferece uma unidade comum para medir e comparar valores, independentemente da data do pagamento. Ela não garante poder de compra constante."
    feedback:
      correct: "Correto. O real funciona como referência de medição."
      incorrect: "Pense em como preços e obrigações diferentes são expressos numa unidade comum."
  - id: compound-balance
    type: numeric
    learning_objective: "Calcular montante com juros compostos."
    prompt: "Um principal de R$ 5.000 é capitalizado a 10% a.a. por dois anos. Qual é o montante final em reais?"
    answer:
      expected_value: 6050
      unit: "BRL"
      tolerance: 0.01
      explanation: "R$ 5.000 × 1,10² = R$ 6.050. O segundo período remunera também os R$ 500 de juros do primeiro."
    feedback:
      correct: "Correto. Os juros do segundo ano incidem sobre R$ 5.500."
      incorrect: "Calcule o saldo do primeiro período e aplique 10% sobre esse novo saldo."
  - id: annualized-rate
    type: numeric
    learning_objective: "Converter taxa efetiva mensal em taxa anual composta."
    prompt: "Uma taxa efetiva de 2% ao mês, capitalizada mensalmente durante 12 meses, corresponde a qual taxa efetiva anual? Responda em %, com duas casas decimais."
    answer:
      expected_value: 26.824179456254
      unit: "% a.a."
      tolerance: 0.005
      explanation: "100 × (1,02¹² − 1) ≈ 26,82%. Os 24% obtidos por multiplicação são uma taxa proporcional, não a anual efetiva."
    feedback:
      correct: "Exato. A equivalência exige acumular fatores."
      incorrect: "Use a potência de 12 períodos com taxa de 2% em forma decimal."
  - id: basis-points
    type: numeric
    learning_objective: "Interpretar pontos-base."
    prompt: "Uma taxa passa de 11,75% a.a. para 12,25% a.a. Qual foi a variação, em bps?"
    answer:
      expected_value: 50
      unit: "bps"
      tolerance: 0.000001
      explanation: "A diferença é de 0,50 ponto percentual. Como um bp é 0,01 ponto percentual, a variação é de +50 bps."
    feedback:
      correct: "Isso. Pontos-base expressam diferenças absolutas entre taxas."
      incorrect: "Subtraia as duas taxas em pontos percentuais e multiplique o resultado por 100."
  - id: present-price
    type: numeric
    learning_objective: "Descontar um pagamento futuro."
    prompt: "Um pagamento certo de R$ 11.000 acontece daqui a um ano. Use uma taxa de desconto efetiva de 10% a.a. Qual é seu valor presente em reais?"
    answer:
      expected_value: 10000
      unit: "BRL"
      tolerance: 0.01
      explanation: "PV = R$ 11.000 ÷ 1,10 = R$ 10.000. Capitalizando esse valor por um ano à taxa de referência, obtemos o pagamento prometido."
    feedback:
      correct: "Correto. O desconto é o inverso da capitalização."
      incorrect: "O pagamento já está no futuro; divida-o pelo fator de capitalização de um ano."
  - id: flows-and-rates
    type: single-choice
    learning_objective: "Interpretar a relação entre taxa de desconto e preço de fluxos fixos."
    prompt: "Um título promete pagamentos fixos e positivos nos próximos três anos. A taxa de desconto exigida pelo mercado aumenta, sem mudança nos fluxos ou nas demais condições. O que ocorre com seu valor presente?"
    options:
      - {id: a, label: "Aumenta, pois seu pagamento também aumenta automaticamente."}
      - {id: b, label: "Diminui, porque cada pagamento futuro sofre um desconto maior."}
      - {id: c, label: "Não muda, pois todos os pagamentos permanecem iguais."}
    answer:
      correct_ids: [b]
      explanation: "Cada termo CF_t/(1+i)^t fica menor com uma taxa positiva maior, se o fluxo é fixo, positivo, futuro e as demais condições permanecem constantes."
    feedback:
      correct: "Exato. O valor econômico atual pode mudar sem alteração do fluxo prometido."
      incorrect: "O fluxo permanece fixo; observe o que acontece com o denominador da fórmula."
  - id: real-gain
    type: numeric
    learning_objective: "Calcular crescimento real do poder de compra."
    prompt: "Um saldo cresce nominalmente 8% em um ano, enquanto a inflação observada é 12%. Qual foi o rendimento real exato em %, com duas casas decimais?"
    answer:
      expected_value: -3.571428571429
      unit: "% no ano"
      tolerance: 0.005
      explanation: "100 × (1,08/1,12 − 1) ≈ −3,57%. O saldo cresceu em dinheiro, mas perdeu poder de compra."
    feedback:
      correct: "Correto. O sinal negativo é fundamental."
      incorrect: "Divida o fator de crescimento nominal pelo fator de inflação e subtraia 1. Não use apenas a diferença entre percentuais."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: a, 6050 BRL (±0,01), 26,824179456254% (±0,005 ponto percentual), 50 bps (tolerância 0,000001), 10000 BRL (±0,01), b e −3,571428571429% (±0,005 ponto percentual), respectivamente."
  - "Aceitar valores arredondados para duas casas nas questões de taxa, incluindo 26,82 e −3,57; interpretar vírgula ou ponto decimal inequívoco; campo vazio não é zero."
  - "Não exibir solução antes da primeira tentativa de cada pergunta; disponibilizar feedback e explicação; permitir novas tentativas."
  - "Separar perguntas e gabarito no fallback e na impressão."
```

## 10. Key Takeaways

- A moeda permite trocar, medir e armazenar valor, além de expressar pagamentos futuros; seu poder de compra pode mudar.
- Juros remuneram a disponibilização de dinheiro ao longo do tempo. Capital próprio também possui custo de oportunidade.
- Uma taxa exige unidade, período, regime de capitalização e convenção de calendário. Taxas comparáveis são taxas equivalentes.
- Capitalizar leva dinheiro ao futuro; descontar traz dinheiro ao presente. Fluxos na mesma data podem ser somados e comparados.
- A taxa real mede a evolução do poder de compra, e não apenas a evolução do saldo nominal.

**Próxima aula — Estrutura do sistema financeiro:** vamos entender quais instituições conectam quem possui recursos e quem precisa deles, e como se organizam os mercados em que esses fluxos são negociados e liquidados.

## 11. Referências

- OpenStax. *Principles of Economics 3e*. [27.1 — Defining Money by Its Functions](https://openstax.org/books/principles-economics-3e/pages/27-1-defining-money-by-its-functions). Funções da moeda e moeda fiduciária.
- OpenStax. *Principles of Finance*. [Capítulo 7 — Summary](https://openstax.org/books/principles-finance/pages/7-summary), [8.4 — Stated versus Effective Rates (2ª ed.)](https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates) e [9.1 — Timing of Cash Flows](https://openstax.org/books/principles-finance/pages/9-1-timing-of-cash-flows). Capitalização, desconto, taxas efetivas e múltiplos fluxos.
- Banco Central do Brasil. [Taxa Selic](https://www.bcb.gov.br/controleinflacao/taxaselic/1000?modalAberto=administracao-da-taxa-selic). Papel da taxa básica de juros na economia brasileira. Nenhuma cotação observada é usada nos exemplos.
- B3. [Depósito Interfinanceiro](https://www.b3.com.br/pt_br/produtos-e-servicos/registro/renda-fixa-e-valores-mobiliarios/deposito-interfinanceiro.htm) e [Taxa DI](https://borainvestir.b3.com.br/glossario/taxa-di/). Origem da taxa DI, unidade anualizada e referência para a renda fixa.
- IBGE. [Inflação](https://www.ibge.gov.br/explica/inflacao.php). Inflação, IPCA e relação com poder de compra.

<!-- AUTHOR: Aula 02, versão 0.1.0, fonte canônica para revisão. Referências consultadas para os conceitos (28/12/2026); os cenários não usam dados dessas fontes. Schema 1.0, Lesson Specification v2.0.0, Design System v1.1.0. As durações incluem leitura complementar, experimentação e reflexão, não representam tempo de leitura contínua do HTML. A matemática é integrada aos mecanismos de mercado. Os componentes são especificados, não implementados. -->
