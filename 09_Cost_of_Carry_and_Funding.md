---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 2
week_title: "Financial Instruments & Derivatives"
lesson_number: 9
lesson_id: "aqf-w02-l09"
title: "Carrego e custo de funding"
version: "0.1.0"
status: "draft"
guiding_question: "Quanto custa manter uma exposição ao longo do tempo e como esse custo conecta os preços à vista e a termo?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l02", "aqf-w01-l05", "aqf-w02-l06", "aqf-w02-l07", "aqf-w02-l08"]
learning_objectives:
  - "Distinguir custo de funding, custo de oportunidade, receitas de manutenção e custo líquido de carrego."
  - "Construir um preço a termo teórico a partir do preço à vista e dos fluxos econômicos associados à manutenção do ativo."
  - "Avaliar cash-and-carry e reverse cash-and-carry usando preços executáveis, taxas de financiamento e custos, reconhecendo limites à arbitragem."
  - "Explicar a paridade coberta de juros, interpretar o diferencial a termo de câmbio e distinguir funding de pagamentos contratuais de funding rate."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 45
  review_or_mentoring: 25
next_lesson_id: "aqf-w02-l10"
tags: ["carrego", "funding", "cash-and-carry", "arbitragem", "forward pricing", "FX", "CIP"]
---

# Carrego e custo de funding

## 1. Motivação — O preço não mudou. Então não ganhei nem perdi?

Uma mesa compra um ativo por R$ 100 mil. Depois de um ano, vende o mesmo ativo pelos mesmos R$ 100 mil.

O resultado de preço foi zero. Mas, se a compra tivesse sido financiada a 12% ao ano, o empréstimo exigiria R$ 112 mil ao final do período. Ignorando outros fluxos, a operação teria produzido uma perda de R$ 12 mil.

Agora imagine que o ativo tenha distribuído R$ 15 mil durante esse ano. O resultado econômico poderia ser positivo mesmo sem valorização.

**Manter uma posição tem um custo ou benefício econômico que não aparece simplesmente na variação do preço.** Essa ideia é central para entender a formação de preços a termo, a arbitragem e a gestão de uma mesa de trading. Os valores e taxas utilizados nesta aula são fictícios.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Distinguir custo de funding, custo de oportunidade, receitas de manutenção e custo líquido de carrego.
- Construir um preço a termo teórico a partir do preço à vista e dos fluxos econômicos associados à manutenção do ativo.
- Avaliar cash-and-carry e reverse cash-and-carry usando preços executáveis, taxas de financiamento e custos, reconhecendo limites à arbitragem.
- Explicar a paridade coberta de juros, interpretar o diferencial a termo de câmbio e distinguir funding de pagamentos contratuais de funding rate.

**Pré-requisitos principais:** Aulas 01, 02 e 05 a 08.

## 3. Funding — Qual é o custo de conseguir os recursos?

*Funding* é a obtenção de recursos para sustentar ativos, pagamentos e demais necessidades financeiras. Um empréstimo é uma forma de funding; uma instituição também pode utilizar depósitos, recursos captados pela emissão de dívida ou outras fontes de liquidez, conforme sua atividade e estrutura.

Quando uma mesa compra um ativo, os recursos precisam vir de algum lugar. Se forem captados de terceiros, existe um custo financeiro associado às condições da captação. Se forem próprios, existe um custo de oportunidade: o capital empregado deixa de poder ser usado em outra atividade.

Imagine uma compra de R$ 100 mil financiada com R$ 70 mil emprestados e R$ 30 mil próprios. Suponha prazo de um ano, custo do empréstimo de 12% ao ano e uma alternativa de remuneração para os recursos próprios de 10% ao ano:

| Componente | Custo numérico |
|---|---:|
| Juros pagos sobre os R$ 70 mil emprestados | R$ 8.400 |
| Remuneração alternativa abdicada sobre R$ 30 mil próprios | R$ 3.000 |
| Custo econômico combinado frente à alternativa indicada | R$ 11.400 |

O desembolso de juros é R$ 8.400; os outros R$ 3.000 não são um pagamento de juros em dinheiro. Representam o custo de oportunidade escolhido como referência. Um relatório deve deixar claro qual medida utiliza. Não se deve descontar duas vezes o mesmo custo de capital.

O custo do funding depende de moeda, prazo, garantias, risco de crédito, forma de captação e condições de mercado. Uma taxa de referência, como a taxa básica de juros, não é necessariamente a taxa pela qual a mesa consegue financiar uma operação adicional. Em uma instituição, a tesouraria pode atribuir uma taxa interna de funding às áreas que utilizam seus recursos; voltaremos a essa estrutura na Semana 3.

Se $B$ é o valor financiado em reais, $r$ é uma taxa anual efetiva em decimal e $T$ é o prazo em anos na convenção adotada, o custo de juros de uma operação sem amortizações nem pagamentos intermediários é:

$$
\mathrm{Juros}=B[(1+r)^T-1]
$$

Em meio ano, por exemplo, 12% ao ano efetivos correspondem a aproximadamente 5,83% no período, não necessariamente 6%. Em operações com juros simples, convenções de dias úteis, dias corridos ou taxas flutuantes, a apuração deve seguir as regras efetivas do financiamento, como vimos na Aula 02.

### Funding garantido e empréstimo de ativos

Uma forma importante de financiar carteiras de títulos é o *repo* (*repurchase agreement*). Uma parte vende um título e se compromete a recomprá-lo depois por condições definidas. Economicamente, a estrutura permite captar caixa utilizando o título como garantia, com custo associado à diferença de preço. A disponibilidade e as condições dependem da contraparte, do ativo e do contrato.

Já uma venda a descoberto de ações normalmente depende de obter as ações emprestadas, remunerar o empréstimo e cumprir as obrigações de devolução e compensação de proventos aplicáveis. O caixa recebido com a venda pode estar sujeito a restrições; não é automaticamente funding livre.

Distinguir essas operações é essencial: **obter dinheiro para comprar um ativo e obter o próprio ativo para vendê-lo são necessidades diferentes**.

## 4. Carrego — O que acontece durante a manutenção da posição?

O custo de funding é uma parte do **custo de carrego** (*cost of carry*), isto é, o saldo econômico dos custos e benefícios associados a manter a exposição durante um período.

| Componente | Exemplo |
|---|---|
| Funding ou custo de oportunidade do capital | Juros de financiamento de uma compra |
| Custos específicos do ativo | Estoque, seguro, custódia, empréstimo de ações em uma posição vendida |
| Benefícios ou receitas | Dividendos, cupons, juros recebidos sobre saldos |
| Outros fluxos contratuais de manutenção | Pagamentos associados às condições de instrumentos específicos |

A composição muda com o que está sendo mantido. Uma commodity armazenada pode gerar custos logísticos. Uma ação pode pagar dividendos. Uma moeda pode ser aplicada a uma taxa de juros, mas simplesmente mantê-la em espécie não produz automaticamente essa remuneração.

Adotaremos uma convenção explícita: o **custo líquido de carrego** é positivo quando os custos superam os benefícios. O resultado de carrego de uma posição comprada, isolada da mudança de preço, tem sinal oposto a esse custo, nas hipóteses em que os mesmos fluxos são considerados.

### A formação de um preço a termo

Na aula anterior usamos um exemplo de compra financiada para entender por que o preço a termo de um ativo pode não coincidir com o spot.

Generalizemos essa ideia. Considere um ativo negociado por $S_0$ reais por unidade. A compra é integralmente financiada pela taxa efetiva $r$, até o vencimento em $T$ anos. Suponha também que sua manutenção gera custos conhecidos $C_T$ e distribuições conhecidas $I_T$, em reais por unidade, expressos todos em valores da data final.

O custo futuro líquido de comprar hoje e manter até $T$ é:

$$
F^*=S_0(1+r)^T+C_T-I_T
$$

Esse é o preço a termo teórico de não arbitragem nas condições do modelo: negociar a compra futura pelo preço $F^*$ equivale economicamente à estratégia de financiar, comprar e manter o ativo até aquela data.

Se houver cupons ou dividendos pagos antes de $T$, ou despesas pagas durante a manutenção, seus valores precisam ser trazidos à mesma data usando as taxas pertinentes. Isso evita misturar pagamentos de momentos diferentes, exatamente como estudamos em valor presente e futuro.

Considere $S_0=\text{R\$ }100$, financiamento de 12% efetivos por um ano, custo de manutenção de R$ 2 pago no vencimento e renda de R$ 4 recebida no vencimento. O preço teórico é R$ 112 + R$ 2 − R$ 4 = R$ 110. O custo líquido de carrego é R$ 10 por unidade.

Já se a receita fosse R$ 16 e o custo continuasse em R$ 2, o preço teórico seria R$ 98: abaixo do spot, apesar de existirem juros positivos. O ativo mantido gera um benefício econômico maior do que seus custos.

```aqf-widget
schema_version: "1.0"
id: carry-fair-forward
type: financial-simulator
title: "Do preço à vista ao preço a termo"
learning_objective: "Decompor o custo de carrego de uma posição comprada e calcular o preço a termo teórico com fluxos conhecidos."
instruction: "Altere prazo, custo de funding, custo de manutenção e renda do ativo. Observe qual parcela eleva ou reduz o preço a termo e em que situação ele fica abaixo do spot."
data:
  kind: hypothetical
  spot_BRL_per_unit: 100
  quantity: 1
assumptions:
  - "Ativo fictício de R$ 100 por unidade, adquirido hoje e integralmente financiado à taxa efetiva anual informada, sem amortizações antes do vencimento."
  - "Custos de manutenção e receitas são parametrizados em % simples por ano do preço inicial, proporcionais a meses/12 e inteiramente pagos ou recebidos na data final. São fluxos determinísticos do modelo, não taxas efetivas de juros nem previsões de dividendos."
  - "Mesmo ativo e data da entrega, sem bid/ask, tarifas adicionais, impostos, inadimplência, restrições de compra, venda ou financiamento. Não se calcula preço de mercado de um derivativo com ajustes intermediários."
inputs:
  - {id: funding_pct, label: "Taxa efetiva de funding", unit: "% a.a.", type: slider, min: 0, max: 20, step: 2, default: 12}
  - {id: months, label: "Prazo de manutenção", unit: "meses", type: slider, min: 3, max: 12, step: 3, default: 6}
  - {id: holding_pct, label: "Custo de manutenção sobre o spot inicial", unit: "% a.a. simples", type: slider, min: 0, max: 8, step: 2, default: 2}
  - {id: income_pct, label: "Receita do ativo sobre o spot inicial", unit: "% a.a. simples", type: slider, min: 0, max: 12, step: 2, default: 4}
model:
  definitions:
    - {symbol: funding_pct, unit: "% a.a.", meaning: "Taxa efetiva de captação"}
    - {symbol: months, unit: "meses", meaning: "Prazo em convenção meses/12"}
    - {symbol: holding_pct, unit: "% a.a. simples", meaning: "Custo de manutenção proporcional ao prazo sobre S0"}
    - {symbol: income_pct, unit: "% a.a. simples", meaning: "Receita determinística proporcional ao prazo sobre S0"}
    - {symbol: s0, unit: "BRL/unidade", meaning: "Preço à vista fixo"}
    - {symbol: t, unit: "anos", meaning: "Fração do ano"}
    - {symbol: r, unit: "taxa decimal a.a.", meaning: "Funding em decimal"}
    - {symbol: repayment, unit: "BRL/unidade", meaning: "Principal mais juros de financiamento a pagar no vencimento"}
    - {symbol: finance, unit: "BRL/unidade", meaning: "Juros de funding acumulados no prazo"}
    - {symbol: maintenance, unit: "BRL/unidade", meaning: "Despesas de manutenção a pagar no vencimento"}
    - {symbol: income, unit: "BRL/unidade", meaning: "Receitas do ativo a receber no vencimento"}
    - {symbol: net_carry_cost, unit: "BRL/unidade", meaning: "Custos menos receitas no vencimento"}
    - {symbol: fair, unit: "BRL/unidade", meaning: "Preço a termo teórico no modelo"}
    - {symbol: basis_pct, unit: "%", meaning: "Diferença F*-S0 como percentual do spot no período, não anualizada"}
  expressions:
    - {target: s0, formula: "100"}
    - {target: t, formula: "months/12"}
    - {target: r, formula: "funding_pct/100"}
    - {target: repayment, formula: "s0*(1+r)^t"}
    - {target: finance, formula: "repayment-s0"}
    - {target: maintenance, formula: "s0*holding_pct/100*t"}
    - {target: income, formula: "s0*income_pct/100*t"}
    - {target: net_carry_cost, formula: "finance+maintenance-income"}
    - {target: fair, formula: "s0+net_carry_cost"}
    - {target: basis_pct, formula: "100*(fair-s0)/s0"}
visualization:
  kind: carry-waterfall
  layout: "Gráfico waterfall em BRL/unidade com cinco colunas: S0 (barra de 0 a s0), juros de funding (delta +finance), manutenção (delta +maintenance), receita (delta −income) e F* teórico (barra de 0 a fair). Mostrar conectores nos níveis s0, repayment, repayment+maintenance e fair, linha de referência em s0. Barra negativa flutua para baixo a partir do nível anterior; nenhuma parcela zero tem área fictícia. Eixo fixo 0 a 140 BRL/unidade e valores rotulados em cada parcela. Abaixo, conta 'spot + funding + manutenção − receitas = preço a termo'. Mostrar custo líquido e base percentual no período em métricas separadas, com sinal positivo/negativo. Se fair<s0, indicar 'benefícios acima dos custos neste modelo' em vez de implicar previsão de queda. Desktop controles próximos do gráfico; mobile empilha, mantém todos os rótulos e oferece tabela equivalente."
outputs:
  - {id: spot, variable: s0, label: "Preço à vista", unit: "BRL/unidade", decimals: 2}
  - {id: finance, variable: finance, label: "Juros de funding no prazo", unit: "BRL/unidade", decimals: 2}
  - {id: maintenance, variable: maintenance, label: "Custo de manutenção", unit: "BRL/unidade", decimals: 2}
  - {id: income, variable: income, label: "Receita do ativo no prazo", unit: "BRL/unidade", decimals: 2}
  - {id: carry, variable: net_carry_cost, label: "Custo líquido de carrego", unit: "BRL/unidade", decimals: 2}
  - {id: fair, variable: fair, label: "Preço a termo teórico", unit: "BRL/unidade", decimals: 2, emphasis: true}
  - {id: term-base, variable: basis_pct, label: "Diferença a termo no período, não anualizada", unit: "%", decimals: 2}
behavior:
  update: "Recalcular os valores da data final para cada mudança válida, sempre sobre spot de R$ 100. O funding usa capitalização efetiva; holding_pct e income_pct são taxas de fluxos simples proporcionais ao prazo, conforme legendas. Não acumular receitas por movimentos de controles ou arredondar antes da conta. A barra de receita é diminuição do custo, não perda do ativo. Normalizar apenas resíduos numéricos abaixo de 1e-9 de BRL para exibir zero sem sinal negativo."
  reset: true
  invalid_input: "Respeitar domínios e passos dos quatro sliders. Entrada inválida indica erro próximo ao controle e mantém cenário anterior válido; não substituir nulo por zero."
  persistence: false
experiments:
  - action: "Escolha 12 meses, funding de 12%, custo de manutenção zero e receita zero."
    question: "Qual é o custo de ter o ativo disponível daqui a um ano?"
    expected_insight: "R$ 112 por unidade, ou R$ 12 de custo de funding sobre os R$ 100 iniciais."
  - action: "Escolha 12 meses, funding de 10%, manutenção 2% e receita 12%."
    question: "Por que o termo teórico fica igual ao spot, embora existam juros?"
    expected_insight: "Os R$ 10 de juros e R$ 2 de manutenção somam exatamente os R$ 12 de receitas."
  - action: "Defina funding=0%, manutenção=0%, receita=12% e prazo=12 meses."
    question: "Uma cotação a termo inferior ao spot é incompatível com ausência de arbitragem?"
    expected_insight: "Não. O direito à renda durante a posse vale R$ 12 no vencimento neste modelo; manter o ativo custa liquidamente R$ 88."
fallback:
  description: "Spot R$ 100, 6 meses, funding efetivo 12% a.a. → R$ 5,830052 de juros. Manutenção simples de 2% a.a. → R$ 1; renda simples de 4% a.a. → R$ 2. F* = 100 + 5,830052 + 1 − 2 = R$ 104,83. Custo líquido R$ 4,83 por unidade, diferença de 4,83% no período."
  default_inputs: {funding_pct: 12, months: 6, holding_pct: 2, income_pct: 4}
  default_outputs: {s0: 100, t: 0.5, r: 0.12, repayment: 105.83005244258363, finance: 5.83005244258363, maintenance: 1, income: 2, net_carry_cost: 4.83005244258363, fair: 104.83005244258363, basis_pct: 4.83005244258363}
  alternative_text: "Partindo de R$ 100, o preço a termo soma juros e manutenção e subtrai receitas, todos avaliados na mesma data final."
validation:
  numerical_cases:
    - {name: baseline, inputs: {funding_pct: 12, months: 6, holding_pct: 2, income_pct: 4}, expected: {finance: 5.83005244258363, maintenance: 1, income: 2, net_carry_cost: 4.83005244258363, fair: 104.83005244258363, basis_pct: 4.83005244258363}, tolerance: 0.000001}
    - {name: no_other_flows, inputs: {funding_pct: 12, months: 12, holding_pct: 0, income_pct: 0}, expected: {finance: 12, fair: 112, net_carry_cost: 12}, tolerance: 0.000001}
    - {name: negative_carry_cost, inputs: {funding_pct: 0, months: 12, holding_pct: 0, income_pct: 12}, expected: {finance: 0, maintenance: 0, income: 12, net_carry_cost: -12, fair: 88, basis_pct: -12}, tolerance: 0.000001}
    - {name: highest_cost, inputs: {funding_pct: 20, months: 12, holding_pct: 8, income_pct: 0}, expected: {finance: 20, maintenance: 8, income: 0, fair: 128, net_carry_cost: 28}, tolerance: 0.000001}
    - {name: offset, inputs: {funding_pct: 10, months: 12, holding_pct: 2, income_pct: 12}, expected: {finance: 10, maintenance: 2, income: 12, fair: 100, net_carry_cost: 0}, tolerance: 0.000001}
    - {name: quarter_year_income, inputs: {funding_pct: 0, months: 3, holding_pct: 2, income_pct: 4}, expected: {finance: 0, maintenance: 0.5, income: 1, fair: 99.5, net_carry_cost: -0.5}, tolerance: 0.000001}
  invariants:
    - "fair=repayment+maintenance-income=s0+net_carry_cost; basis_pct=100*net_carry_cost/s0."
    - "Elevar funding ou holding_pct, mantendo os demais, aumenta fair; elevar income_pct reduz fair. Se todos os percentuais forem zero, fair=s0."
    - "Todas as etapas da ponte ficam no domínio vertical; fair permanece positivo no domínio. Fundamentos do financiamento e dos fluxos não mudam silenciosamente."
  interactions:
    - "Testar parcelas zero, custo líquido negativo e compensação exata; manter rótulos e sinais corretos."
    - "Alterar prazo atualiza todos os componentes segundo suas convenções, sem fixar indevidamente uma taxa de 6% para meio ano."
    - "Restaurar retorna a funding 12%, seis meses, manutenção 2%, renda 4%. Tabela acessível independentemente do gráfico."
```

Essa formulação simples usa fluxos conhecidos, sintetizando o raciocínio que sustenta modelos de *fair value* (preço teórico) de derivativos. Para ativos físicos, existe também o benefício econômico de ter o produto disponível imediatamente, por exemplo, para evitar interromper uma fábrica; é frequentemente chamado de *convenience yield*. Esse benefício não é necessariamente um fluxo financeiro certo e negociável. Não deve ser inserido como se fosse um dividendo contratado sem justificar suas hipóteses.

O modelo é especialmente transparente para termos com acertos na data final. Para futuros com ajustes intermediários, vimos que a diferença entre fluxos e financiamento pode importar; sob taxas determinísticas e condições ideais compatíveis, costuma-se aproximar a relação por esse mesmo raciocínio.

## 5. Cash-and-carry — Quando o preço negociado diverge do custo de carrego

Imagine um ativo à vista de R$ 100, sem renda nem despesas de manutenção. A taxa de financiamento é 10% efetivos por um ano. O termo teórico para essa data é R$ 110, mas alguém oferece comprar a termo por R$ 113.

Uma estrutura de **cash-and-carry** consiste em financiar a compra à vista, manter o ativo e assumir a ponta vendida a termo. No modelo ideal, os fluxos são:

| Operação | Hoje | Daqui a um ano |
|---|---:|---:|
| Captação | +R$ 100 | −R$ 110 |
| Compra à vista | −R$ 100 | Entrega do ativo mantido |
| Venda a termo | R$ 0 | +R$ 113 pela entrega |
| Fluxo financeiro líquido | R$ 0 | +R$ 3 |

Se todas as etapas puderem ser cumpridas nas condições dadas, o ganho é independente da variação do spot no vencimento. Se o derivativo for liquidado financeiramente pelo mesmo preço pelo qual se vende o ativo, a combinação dos dois fluxos de venda produz o mesmo R$ 113.

Se um termo estiver abaixo do custo econômico de replicar a operação inversa, pode-se analisar um **reverse cash-and-carry**: vender o ativo tomado emprestado, aplicar o caixa e comprar a termo para devolução futura. No cenário ideal simétrico de taxa de aplicação também 10%, sem custo de empréstimo do ativo, termo a R$ 107 e spot R$ 100, a estrutura recebe R$ 110 da aplicação, utiliza R$ 107 para recomprar e devolve o ativo; sobra R$ 3 no final.

### Por que a arbitragem real não usa o mid?

A Aula 04 mostrou que uma compra agressiva consome o ask e uma venda agressiva consome o bid. Além disso, geralmente uma mesa não obtém a mesma taxa ao financiar uma compra e quando aplica recursos. A venda a descoberto exige acesso ao ativo, pode ter custo, e os recursos da venda talvez não possam ser integralmente aplicados.

Vamos incorporar essas condições ao raciocínio. Para um termo de prazo de um ano e ativo sem renda:

- Cash-and-carry: comprar spot no ask, financiar pelo custo disponível, vender termo no bid e deduzir despesas.
- Reverse cash-and-carry: vender spot no bid, aplicar recursos pela taxa disponível, comprar termo no ask e deduzir empréstimo do ativo e despesas.

A diferença que parecia atraente olhando apenas para os preços médios pode desaparecer. Em vez de uma única linha de preço teórico, surge uma faixa de cotações em que nenhuma das duas estruturas calculadas gera resultado positivo.

```aqf-widget
schema_version: "1.0"
id: executable-carry-band
type: scenario-analysis
title: "Da arbitragem no papel à arbitragem executável"
learning_objective: "Calcular os resultados líquidos modelados das duas estruturas de carrego usando bid/ask e custos assimétricos, identificando seus limites de equilíbrio."
instruction: "Mude a cotação média do termo, a taxa para financiar a compra à vista e a cobrança do empréstimo do ativo. Veja os preços realmente usados para montar cada estrutura e a faixa em que nenhuma delas tem resultado positivo."
data:
  kind: hypothetical
  spot_bid_BRL_per_unit: 99.9
  spot_ask_BRL_per_unit: 100.1
  quantity_units: 1000
  maturity_years: 1
  forward_half_spread_BRL_per_unit: 0.1
  invest_rate_effective_annual_pct: 10
  additional_cost_at_maturity_BRL_per_unit_each_route: 0.2
assumptions:
  - "Ativo fictício sem renda ou outras despesas de manutenção. Prazo de um ano exato, Q=1.000 unidades. Toda a quantidade executável nos bid/ask apresentados nas duas pernas; termo sem prêmio inicial, entregue ou liquidado pela referência compatível com o ativo e datas."
  - "Cash-and-carry: compra no ask, captação integral a funding_pct efetivo anual, venda do termo no bid. Reverse: venda a descoberto no bid, aplicação integral dos recursos a 10% efetivos por um ano, compra do termo no ask e devolução do ativo, com empréstimo disponível a custo fixo borrow_fee pago no vencimento."
  - "Forward bid/ask são f_mid ± R$ 0,10 por unidade. Custo adicional por estrutura de R$ 0,20/unidade na data final, além dos spreads e do custo do empréstimo do ativo. Sem fundos bloqueados, margens, impostos, outros custos, descasamentos de qualidade, fluxos intermediários, risco de crédito ou execução incerta. Resultados em BRL na data final, não descontados."
  - "A faixa é de equilíbrio das duas estruturas modeladas, condicionada às hipóteses. Resultado positivo é candidato econômico dentro do cenário, não garantia de oportunidade real."
inputs:
  - {id: f_mid, label: "Cotação média do termo de 1 ano", unit: "BRL/unidade", type: slider, min: 105, max: 119, step: 0.1, default: 113}
  - {id: funding_pct, label: "Taxa de captação para comprar spot", unit: "% a.a. efetivos", type: slider, min: 10, max: 16, step: 1, default: 12}
  - {id: borrow_fee, label: "Custo do empréstimo do ativo (na data final)", unit: "BRL/unidade", type: slider, min: 0, max: 3, step: 0.5, default: 1}
model:
  definitions:
    - {symbol: f_mid, unit: "BRL/unidade", meaning: "Mid do termo"}
    - {symbol: funding_pct, unit: "% a.a.", meaning: "Taxa de captação para compra"}
    - {symbol: borrow_fee, unit: "BRL/unidade", meaning: "Custo do empréstimo de ativo no reverse, pago na data final"}
    - {symbol: q, unit: "unidades", meaning: "Quantidade comum de execução"}
    - {symbol: s_bid, unit: "BRL/unidade", meaning: "Preço de venda efetivo spot"}
    - {symbol: s_ask, unit: "BRL/unidade", meaning: "Preço de compra efetivo spot"}
    - {symbol: half_spread, unit: "BRL/unidade", meaning: "Metade da diferença bid/ask do termo"}
    - {symbol: f_bid, unit: "BRL/unidade", meaning: "Preço de venda efetiva do termo"}
    - {symbol: f_ask, unit: "BRL/unidade", meaning: "Preço de compra efetiva do termo"}
    - {symbol: loan_repayment, unit: "BRL/unidade", meaning: "Valor da captação spot a devolver em um ano"}
    - {symbol: investment_value, unit: "BRL/unidade", meaning: "Saldo final da aplicação do caixa da venda spot"}
    - {symbol: cost, unit: "BRL/unidade", meaning: "Custo adicional de execução/estrutura em cada rota, pago no vencimento"}
    - {symbol: upper_bid, unit: "BRL/unidade", meaning: "Bid a termo mínimo para resultado não negativo da cash-and-carry"}
    - {symbol: lower_ask, unit: "BRL/unidade", meaning: "Ask a termo máximo para resultado não negativo da reverse cash-and-carry"}
    - {symbol: mid_low, unit: "BRL/unidade", meaning: "Limite inferior para mid do termo sem resultado estritamente positivo na reverse"}
    - {symbol: mid_high, unit: "BRL/unidade", meaning: "Limite superior para mid do termo sem resultado estritamente positivo na cash-and-carry"}
    - {symbol: cash_pnl_unit, unit: "BRL/unidade", meaning: "Resultado final unitário cash-and-carry"}
    - {symbol: reverse_pnl_unit, unit: "BRL/unidade", meaning: "Resultado final unitário reverse cash-and-carry"}
    - {symbol: cash_pnl, unit: "BRL", meaning: "Resultado final total cash-and-carry"}
    - {symbol: reverse_pnl, unit: "BRL", meaning: "Resultado final total reverse cash-and-carry"}
  expressions:
    - {target: q, formula: "1000"}
    - {target: s_bid, formula: "99.9"}
    - {target: s_ask, formula: "100.1"}
    - {target: half_spread, formula: "0.1"}
    - {target: f_bid, formula: "f_mid-half_spread"}
    - {target: f_ask, formula: "f_mid+half_spread"}
    - {target: loan_repayment, formula: "s_ask*(1+funding_pct/100)"}
    - {target: investment_value, formula: "s_bid*1.10"}
    - {target: cost, formula: "0.2"}
    - {target: upper_bid, formula: "loan_repayment+cost"}
    - {target: lower_ask, formula: "investment_value-borrow_fee-cost"}
    - {target: mid_low, formula: "lower_ask-half_spread"}
    - {target: mid_high, formula: "upper_bid+half_spread"}
    - {target: cash_pnl_unit, formula: "f_bid-upper_bid"}
    - {target: reverse_pnl_unit, formula: "lower_ask-f_ask"}
    - {target: cash_pnl, formula: "q*cash_pnl_unit"}
    - {target: reverse_pnl, formula: "q*reverse_pnl_unit"}
visualization:
  kind: executable-band
  layout: "Criar régua horizontal de mid a termo de R$ 105 a R$ 119 por unidade (não eixo de bid/ask). Marcar faixa de mid [mid_low,mid_high] sombreada e rotulada 'nenhum dos dois resultados é positivo neste modelo'; à esquerda, região de resultado positivo da reverse; à direita, cash-and-carry. Limites são inclusivos para ausência de ganho; ponto indicador do f_mid sempre no eixo. Rótulos de limites com 3 casas e mid com 2, acima/abaixo da régua para evitar colisões. Abaixo, exibir f_bid e f_ask efetivos e custos, em dois cartões comparáveis com quantidade fixa 1.000. Cash-and-carry: venda do termo f_bid − reembolso da captação loan_repayment − cost = cash_pnl_unit. Reverse: saldo aplicado investment_value − compra do termo f_ask − borrow_fee − cost = reverse_pnl_unit. Exibir upper_bid e lower_ask como limiares EXECUTÁVEIS distintos da faixa de mid, com unidade e rótulo. Resultados unitários com 3 casas e totais com 2; exibir valores intermediários suficientes para conferir as contas, sem arredondar à origem. Se usar gráfico de P&L das duas rotas, eixo divergente comum fixo -13000 a +10000 BRL, total de 1.000 unidades. Cor e texto identificam resultado positivo, negativo e zero. Não rotular a região como garantia de mercado correto."
  qualification: "Se cash_pnl>0, rotular 'candidato cash-and-carry sob as premissas' e se reverse_pnl>0, 'candidato reverse sob as premissas'. Próximo de zero (módulo inferior a 1e-7 BRL), mostrar 'equilíbrio'. Se ambas não positivas, indicar ausência de ganho positivo nas duas estruturas testadas, não ausência universal de arbitragem. Sempre deixar custos e disponibilidade de empréstimo do ativo explícitos. Mobile: faixa acima dos dois cartões empilhados com limites numéricos próximos."
outputs:
  - {id: forward-bid, variable: f_bid, label: "Bid a termo executável", unit: "BRL/unidade", decimals: 2}
  - {id: forward-ask, variable: f_ask, label: "Ask a termo executável", unit: "BRL/unidade", decimals: 2}
  - {id: upper-bid, variable: upper_bid, label: "Bid de equilíbrio — cash-and-carry", unit: "BRL/unidade", decimals: 3}
  - {id: lower-ask, variable: lower_ask, label: "Ask de equilíbrio — reverse", unit: "BRL/unidade", decimals: 3}
  - {id: band-low, variable: mid_low, label: "Limite inferior da faixa de mid", unit: "BRL/unidade", decimals: 3}
  - {id: band-high, variable: mid_high, label: "Limite superior da faixa de mid", unit: "BRL/unidade", decimals: 3}
  - {id: cash-unit, variable: cash_pnl_unit, label: "Resultado unitário — cash-and-carry", unit: "BRL/unidade", decimals: 3}
  - {id: cash-total, variable: cash_pnl, label: "Resultado de 1.000 unidades — cash-and-carry", unit: "BRL", decimals: 2, emphasis: true}
  - {id: reverse-unit, variable: reverse_pnl_unit, label: "Resultado unitário — reverse", unit: "BRL/unidade", decimals: 3}
  - {id: reverse-total, variable: reverse_pnl, label: "Resultado de 1.000 unidades — reverse", unit: "BRL", decimals: 2, emphasis: true}
behavior:
  update: "Recalcular dois cenários econômicos alternativos e independentes, não operações sucessivas nem executadas juntas. Aumentar funding_pct altera loan_repayment, upper_bid, mid_high e cash_pnl; não altera a taxa de aplicação da reverse. Aumentar borrow_fee altera lower_ask, mid_low e reverse_pnl, não a cash-and-carry. f_mid desloca ambas as cotações executáveis, não a faixa. Os limites usam half_spread na conversão de bid/ask para mid; não descontar o spread novamente. Tratar preços em centavos e taxas com precisão suficiente (ou inteiros em unidades de milésimo de BRL no resultado), sem arredondar centavos unitários antes de multiplicar por 1000. Usar sinais e formatação pt-BR."
  reset: true
  invalid_input: "f_mid de 105 a 119 em passos de 0,10 BRL, funding_pct inteiro de 10 a 16, borrow_fee de 0 a 3 em passos de 0,50. Validar preço por unidade monetária discreta, rejeitar entrada vazia ou incompatível e preservar último cenário válido."
  persistence: false
experiments:
  - action: "No cenário inicial, mude funding de 12% para 14%, mantendo mid=113."
    question: "A diferença de preços continua suficiente para a cash-and-carry?"
    expected_insight: "Não. Resultado de +R$ 588 passa a −R$ 1.414; o custo marginal de financiamento muda a avaliação."
  - action: "Restaure funding 12%, mantenha fee=1 e diminua f_mid para 108."
    question: "Qual estrutura passa a ter resultado positivo?"
    expected_insight: "A reverse usa ask do termo 108,10; limite de equilíbrio 108,69. Resultado +R$ 590 para 1.000 unidades."
  - action: "No mesmo mid=108, aumente fee de R$ 1 para R$ 3."
    question: "Por que uma diferença de preços favorável deixa de produzir ganho?"
    expected_insight: "O custo adicional de obter o ativo reduz o resultado da reverse em R$ 2.000, tornando-o negativo (−R$ 1.410)."
  - action: "Escolha mid=110, funding=12% e fee=1."
    question: "Por que não há resultado positivo nas duas estruturas?"
    expected_insight: "A cotação está dentro da faixa [108,590;112,412] do mid. Spreads e custos assimétricos tornam ambas não lucrativas nesse cenário."
fallback:
  description: "Spot bid/ask R$ 99,90/100,10; termo mid R$ 113, bid R$ 112,90, ask R$ 113,10. Funding 12% sobre ask gera reembolso R$ 112,112; custo R$ 0,20 → bid de equilíbrio R$ 112,312. Resultado cash-and-carry +R$ 0,588/unidade = +R$ 588. Reverse: saldo de aplicação R$ 109,89, fee R$ 1, custo R$ 0,20, limiar ask R$ 108,690; resultado −R$ 4,410/unidade = −R$ 4.410. Faixa de mid de R$ 108,590 a R$ 112,412. Candidato cash-and-carry somente nas hipóteses."
  default_inputs: {f_mid: 113, funding_pct: 12, borrow_fee: 1}
  default_outputs: {f_bid: 112.9, f_ask: 113.1, loan_repayment: 112.112, investment_value: 109.89, upper_bid: 112.312, lower_ask: 108.69, mid_low: 108.59, mid_high: 112.412, cash_pnl_unit: 0.588, cash_pnl: 588, reverse_pnl_unit: -4.41, reverse_pnl: -4410}
  alternative_text: "As taxas de captação e aplicação, bid/ask e empréstimo do ativo definem limites diferentes. O mid do termo determina qual rota, se alguma, apresenta resultado positivo no cálculo."
validation:
  numerical_cases:
    - {name: baseline, inputs: {f_mid: 113, funding_pct: 12, borrow_fee: 1}, expected: {f_bid: 112.9, f_ask: 113.1, upper_bid: 112.312, lower_ask: 108.69, mid_low: 108.59, mid_high: 112.412, cash_pnl_unit: 0.588, cash_pnl: 588, reverse_pnl: -4410}, tolerance: 0.000001}
    - {name: costlier_funding, inputs: {f_mid: 113, funding_pct: 14, borrow_fee: 1}, expected: {upper_bid: 114.314, mid_high: 114.414, cash_pnl: -1414, reverse_pnl: -4410}, tolerance: 0.000001}
    - {name: reverse_candidate, inputs: {f_mid: 108, funding_pct: 12, borrow_fee: 1}, expected: {f_bid: 107.9, f_ask: 108.1, cash_pnl: -4412, reverse_pnl: 590}, tolerance: 0.000001}
    - {name: borrowing_fee_blocks, inputs: {f_mid: 108, funding_pct: 12, borrow_fee: 3}, expected: {lower_ask: 106.69, mid_low: 106.59, cash_pnl: -4412, reverse_pnl: -1410}, tolerance: 0.000001}
    - {name: inside_band, inputs: {f_mid: 110, funding_pct: 12, borrow_fee: 1}, expected: {cash_pnl: -2412, reverse_pnl: -1410}, tolerance: 0.000001}
    - {name: edge_scale, inputs: {f_mid: 119, funding_pct: 16, borrow_fee: 0}, expected: {upper_bid: 116.316, lower_ask: 109.69, mid_low: 109.59, mid_high: 116.416, cash_pnl: 2584, reverse_pnl: -9410}, tolerance: 0.000001}
    - {name: narrow_margin_negative, inputs: {f_mid: 109.6, funding_pct: 10, borrow_fee: 0}, expected: {upper_bid: 110.31, lower_ask: 109.69, mid_low: 109.59, mid_high: 110.41, cash_pnl: -810, reverse_pnl: -10}, tolerance: 0.000001}
  invariants:
    - "cash_pnl=q*(f_mid-mid_high); reverse_pnl=q*(mid_low-f_mid); mid_low<=mid_high para todo domínio."
    - "As duas rotas não podem apresentar ganho estritamente positivo simultaneamente nas hipóteses. Dentro da faixa inclusiva, ambas não positivas."
    - "Alterar funding_pct não muda reverse_pnl; alterar borrow_fee não muda cash_pnl; f_mid não muda limites da faixa."
    - "Precisão unitária preservada na escala de 1000 unidades; preços, faixa e P&Ls cabem nos domínios indicados."
  interactions:
    - "Verificar casos à esquerda, dentro e à direita da faixa e custo de empréstimo que elimina candidato; mostrar bid e ask corretos para cada lado."
    - "Não esconder P&L negativo; rotular faixa como resultado das estruturas sob premissas e nunca chamar candidato de lucro garantido."
    - "Restaurar retorna ao cenário inicial; régua e cartões legíveis, inclusive os limites próximos, acessíveis sem depender de cor ou hover."
```

A aplicação prática desse raciocínio exige confirmar que as duas pontas têm quantidade, ativo, unidade, moeda e data compatíveis. É preciso saber se há empréstimo de títulos disponível, se a captação é garantida pelo prazo e se o caixa e as garantias podem ser usados como supomos. Mesmo que o resultado esperado esteja travado no vencimento, ajustes intermediários e chamadas de margem podem exigir recursos antes da venda do ativo ou do recebimento final.

Uma estrutura pode consumir capacidade de balanço de uma instituição e não ser economicamente viável pelo retorno oferecido. A precificação real precisa refletir as restrições, não somente uma taxa indicativa e o spread visto na tela.

## 6. Funding em duas moedas — A lógica do preço a termo de câmbio

No mercado de câmbio, o spot indica quantas unidades de uma moeda pagam por uma unidade de outra. As duas moedas podem ter taxas de juros diferentes. A formação do preço a termo deve considerar **ambos os carrego monetários**.

Imagine USD/BRL a R$ 5,00 por dólar. As taxas efetivas para um ano são 12% em BRL e 4% em USD. Uma empresa deseja ter US$ 10.000 daqui a um ano, com preço em reais travado hoje.

Há duas formas econômicas de obter esse valor em dólares na data final:

1. Comprar US$ 10.000 a termo, para pagamento e recebimento ao final do ano.
2. Comprar hoje o valor presente de US$ 10.000, aplicar esses dólares à taxa de 4% e financiar em reais a compra.

Na segunda alternativa, compram-se hoje $10.000/1{,}04$ = US$ 9.615,38 (valor exibido arredondado). A compra custa R$ 48.076,92. Financiando esse valor por um ano a 12%, teremos aproximadamente R$ 53.846,15 a pagar e US$ 10.000 na aplicação ao final do período.

Para que a primeira alternativa corresponda à segunda, o preço a termo de referência será R$ 53.846,15 por US$ 10.000, ou aproximadamente R$ 5,384615/USD.

A **paridade coberta de juros** (*covered interest parity*, CIP) expressa essa equivalência ideal. Para uma cotação $S_0$ em BRL/USD, com taxas efetivas anuais $r_{BRL}$ e $r_{USD}$ em decimal, e prazo $T$ em anos:

$$
F^*=S_0\frac{(1+r_{BRL})^T}{(1+r_{USD})^T}
$$

O diferencial a termo (*forward points* em sentido geral) é $F^*-S_0$, aqui medido em BRL por USD. Os mercados podem cotá-lo em unidades de pontos próprias. A diferença percentual no período é $F^*/S_0-1$.

Se as duas taxas forem iguais, o termo teórico coincide com o spot no modelo. Se a taxa em reais for maior, o dólar a termo fica acima do dólar à vista; na situação inversa, abaixo. Isso resulta da diferença entre as remunerações das duas moedas, não implica previsão de que o spot vá subir ou cair naquela proporção.

```aqf-widget
schema_version: "1.0"
id: fx-covered-interest-parity
type: financial-simulator
title: "Como nasce a taxa a termo do dólar?"
learning_objective: "Reproduzir a compra a termo de determinada quantidade de USD por meio de financiamento BRL e aplicação USD, demonstrando a paridade coberta de juros."
instruction: "Altere as taxas de BRL e USD e o prazo. Compare o preço a termo teórico com o spot e acompanhe como o mesmo recebimento de dólares gera diferentes pagamentos de reais."
data:
  kind: hypothetical
  spot_BRL_per_USD: 5
  target_USD_at_maturity: 10000
assumptions:
  - "USD/BRL = 5,00 BRL por USD; alvo é receber exatamente US$ 10.000 na data final. Contrato a termo com entrega das duas moedas, sem fluxos iniciais nem intermediários."
  - "Taxas anuais efetivas e determinísticas, captação BRL e aplicação USD disponíveis nos prazos modelados; taxa de tomar e aplicar na mesma moeda é única sob a paridade ideal. Prazo meses/12, não convenção de calendário de um produto real."
  - "Sem bid/ask, custos, impostos, diferenças de datas de liquidação, colateral, limites de balanço, inadimplência ou restrições de acesso a moedas. Não há previsão de spot."
inputs:
  - {id: r_brl_pct, label: "Taxa em BRL", unit: "% a.a. efetivos", type: slider, min: 0, max: 16, step: 2, default: 12}
  - {id: r_usd_pct, label: "Taxa em USD", unit: "% a.a. efetivos", type: slider, min: 0, max: 12, step: 2, default: 4}
  - {id: months, label: "Prazo do termo", unit: "meses", type: slider, min: 3, max: 12, step: 3, default: 12}
model:
  definitions:
    - {symbol: r_brl_pct, unit: "% a.a.", meaning: "Taxa efetiva em BRL"}
    - {symbol: r_usd_pct, unit: "% a.a.", meaning: "Taxa efetiva em USD"}
    - {symbol: months, unit: "meses", meaning: "Prazo em meses/12"}
    - {symbol: s0, unit: "BRL/USD", meaning: "Spot da moeda base USD em BRL"}
    - {symbol: qT, unit: "USD", meaning: "Quantidade desejada em USD no vencimento"}
    - {symbol: t, unit: "anos", meaning: "Prazo em anos fracionários"}
    - {symbol: g_brl, unit: "dimensionless", meaning: "Fator de capitalização de BRL no prazo"}
    - {symbol: g_usd, unit: "dimensionless", meaning: "Fator de capitalização de USD no prazo"}
    - {symbol: usd_now, unit: "USD", meaning: "Quantidade comprada hoje para aplicar até o prazo"}
    - {symbol: brl_loan, unit: "BRL", meaning: "Montante captado hoje para comprar USD"}
    - {symbol: brl_repayment, unit: "BRL", meaning: "Dívida BRL no vencimento"}
    - {symbol: usd_terminal, unit: "USD", meaning: "Resultado da aplicação USD no vencimento"}
    - {symbol: forward, unit: "BRL/USD", meaning: "Taxa a termo teórica pela paridade"}
    - {symbol: terminal_forward_payment, unit: "BRL", meaning: "Valor em BRL pago pela compra a termo de qT"}
    - {symbol: points, unit: "BRL/USD", meaning: "Diferença forward-spot em BRL por USD; não convenção específica de ticks"}
    - {symbol: period_premium, unit: "%", meaning: "Diferença percentual em relação ao spot para o prazo escolhido, sem anualizar"}
  expressions:
    - {target: s0, formula: "5"}
    - {target: qT, formula: "10000"}
    - {target: t, formula: "months/12"}
    - {target: g_brl, formula: "(1+r_brl_pct/100)^t"}
    - {target: g_usd, formula: "(1+r_usd_pct/100)^t"}
    - {target: usd_now, formula: "qT/g_usd"}
    - {target: brl_loan, formula: "usd_now*s0"}
    - {target: brl_repayment, formula: "brl_loan*g_brl"}
    - {target: usd_terminal, formula: "usd_now*g_usd"}
    - {target: forward, formula: "s0*g_brl/g_usd"}
    - {target: terminal_forward_payment, formula: "qT*forward"}
    - {target: points, formula: "forward-s0"}
    - {target: period_premium, formula: "100*(forward/s0-1)"}
visualization:
  kind: covered-parity-diagram
  layout: "Duas alternativas em linhas horizontais alinhadas com colunas Hoje e Vencimento (desktop); mobile empilhar mantendo datas. Linha 'Compra a termo': hoje contratar sem troca de moedas; no vencimento, entregar terminal_forward_payment BRL e receber qT USD. Linha 'Replicação via funding': hoje captar brl_loan BRL, convertê-los ao spot em usd_now USD e aplicar; no vencimento, aplicação retorna usd_terminal USD e empréstimo exige brl_repayment BRL. Setas rotuladas pela moeda e direção de cada fluxo; não desenhar como se USD e BRL fossem somáveis. Visualmente alinhar os dois valores finais em USD e os dois pagamentos em BRL iguais, com rótulo da igualdade de cada moeda. Abaixo, painel da taxa teórica: spot e forward lado a lado em BRL/USD com pontos de cotação assinados; se usar régua, eixo comum de 4,40 a 5,90 BRL/USD, duas marcas rotuladas e referência spot fixa. Quando coincidem, usar marca compartilhada, sem deslocamento artificial. Mostrar prêmio/desconto a termo percentual no período; não chamar de previsão de valor futuro do spot. Tabela de equivalência e conta alternativa F*=S*g_brl/g_usd em texto sem depender de setas."
outputs:
  - {id: g-brl, variable: g_brl, label: "Fator de capitalização BRL", unit: "dimensionless", decimals: 6}
  - {id: g-usd, variable: g_usd, label: "Fator de capitalização USD", unit: "dimensionless", decimals: 6}
  - {id: usd-now, variable: usd_now, label: "USD comprados e aplicados hoje", unit: "USD", decimals: 2}
  - {id: brl-now, variable: brl_loan, label: "BRL captados hoje", unit: "BRL", decimals: 2}
  - {id: usd-terminal, variable: usd_terminal, label: "USD disponíveis no vencimento", unit: "USD", decimals: 2}
  - {id: brl-terminal, variable: brl_repayment, label: "BRL a pagar no vencimento pela replicação", unit: "BRL", decimals: 2}
  - {id: forward-payment, variable: terminal_forward_payment, label: "BRL a pagar pela compra a termo", unit: "BRL", decimals: 2}
  - {id: forward, variable: forward, label: "Termo teórico USD/BRL", unit: "BRL/USD", decimals: 6, emphasis: true}
  - {id: points, variable: points, label: "Diferença a termo (F* − spot)", unit: "BRL/USD", decimals: 6}
  - {id: period-premium, variable: period_premium, label: "Diferença percentual no prazo", unit: "%", decimals: 4}
behavior:
  update: "Recalcular as duas rotas alternativas para o mesmo alvo de USD no vencimento, sem executar trades ou acumular caixa. Alterar taxa BRL não muda a quantidade USD comprada hoje nem o alvo; altera o reembolso de BRL e F. Alterar taxa USD muda o valor presente do alvo em dólares e os BRL iniciais necessários, além de F. Para taxas iguais, exibir forward=spot e pontos zero; normalizar só resíduos numéricos na exibição. Números em pt-BR com unidades explícitas, cálculo interno completo sem arredondar USD iniciais antes de converter."
  reset: true
  invalid_input: "r_brl_pct de 0 a 16 passo 2, r_usd_pct de 0 a 12 passo 2; months de 3 a 12 passo 3. Rejeitar entradas ausentes, inválidas ou fora do domínio, manter último cenário válido. Percentuais divididos por 100 uma vez."
  persistence: false
experiments:
  - action: "Configure ambas as taxas em 10% e prazo de um ano."
    question: "Qual é a taxa a termo se os fatores de remuneração são iguais?"
    expected_insight: "5,00 BRL/USD. Os fatores se cancelam; o custo futuro em BRL é R$ 50.000 para receber US$ 10.000."
  - action: "Configure BRL=0%, USD=8% e 12 meses."
    question: "O dólar a termo pode custar menos que R$ 5,00?"
    expected_insight: "Sim, cerca de R$ 4,629630/USD. A remuneração USD permite comprar menos dólares hoje para chegar ao mesmo alvo, sem juros de captação BRL."
  - action: "Restaure taxas BRL=12%, USD=4%; reduza o prazo para seis meses."
    question: "O diferencial permanece igual ao de um ano?"
    expected_insight: "Não. F* cai para aproximadamente R$ 5,188745/USD; diferencial de juros se acumula por menos tempo."
fallback:
  description: "USD/BRL spot 5,00; BRL 12% e USD 4% a.a. (1 ano). G_BRL=1,12; G_USD=1,04. Para receber US$ 10.000 ao final, comprar e aplicar US$ 9.615,384615 hoje, financiando R$ 48.076,923077. Ao final, aplicação retorna US$ 10.000 e empréstimo exige R$ 53.846,153846. Termo equivalente F*=5,384615 BRL/USD; pontos +0,384615 BRL/USD, diferença percentual no prazo +7,6923%."
  default_inputs: {r_brl_pct: 12, r_usd_pct: 4, months: 12}
  default_outputs: {g_brl: 1.12, g_usd: 1.04, usd_now: 9615.384615384615, brl_loan: 48076.92307692308, brl_repayment: 53846.15384615385, usd_terminal: 10000, forward: 5.384615384615385, terminal_forward_payment: 53846.15384615385, points: 0.384615384615385, period_premium: 7.6923076923077}
  alternative_text: "As duas rotas entregam exatamente US$ 10.000 e implicam o mesmo pagamento final de reais nas premissas. O preço teórico é a razão ajustada pelos fatores de juros das duas moedas."
validation:
  numerical_cases:
    - {name: baseline, inputs: {r_brl_pct: 12, r_usd_pct: 4, months: 12}, expected: {g_brl: 1.12, g_usd: 1.04, usd_now: 9615.384615384615, brl_loan: 48076.92307692308, brl_repayment: 53846.15384615385, usd_terminal: 10000, forward: 5.384615384615385, terminal_forward_payment: 53846.15384615385, points: 0.384615384615385, period_premium: 7.6923076923077}, tolerance: 0.000001}
    - {name: equal_rates, inputs: {r_brl_pct: 10, r_usd_pct: 10, months: 12}, expected: {forward: 5, points: 0, period_premium: 0, brl_repayment: 50000, usd_terminal: 10000}, tolerance: 0.000001}
    - {name: usd_yield_exceeds_brl, inputs: {r_brl_pct: 0, r_usd_pct: 8, months: 12}, expected: {forward: 4.62962962962963, points: -0.37037037037037, period_premium: -7.4074074074074, brl_repayment: 46296.29629629629}, tolerance: 0.000001}
    - {name: high_brl_zero_usd, inputs: {r_brl_pct: 16, r_usd_pct: 0, months: 12}, expected: {usd_now: 10000, brl_loan: 50000, forward: 5.8, points: 0.8, period_premium: 16, brl_repayment: 58000}, tolerance: 0.000001}
    - {name: half_year, inputs: {r_brl_pct: 12, r_usd_pct: 4, months: 6}, expected: {g_brl: 1.0583005244258363, g_usd: 1.019803902718557, usd_now: 9805.806756909202, brl_repayment: 51887.452166277086, forward: 5.188745216627709, points: 0.188745216627709, period_premium: 3.77490433255416}, tolerance: 0.000001}
    - {name: zero_rates, inputs: {r_brl_pct: 0, r_usd_pct: 0, months: 3}, expected: {usd_now: 10000, brl_loan: 50000, g_brl: 1, g_usd: 1, forward: 5, period_premium: 0, brl_repayment: 50000}, tolerance: 0.000001}
  invariants:
    - "usd_terminal=qT e brl_repayment=terminal_forward_payment após cálculo em precisão integral (tolerância 1e-6)."
    - "forward=s0*g_brl/g_usd; pontos e prêmio percentual têm o mesmo sinal de r_brl_pct-r_usd_pct para prazo positivo."
    - "Se as taxas coincidem, forward=s0 para qualquer prazo; forward sempre positivo e dentro do domínio da régua."
    - "USD adquiridos hoje nunca são somados a valores em BRL; r_brl_pct não altera usd_now; qT fixo."
  interactions:
    - "Alternar taxas iguais, dominância BRL e dominância USD; conferir sinais e rótulos das duas moedas."
    - "Ajustar prazo e checar equivalência dos fluxos sem arredondar intermediários. Rótulos da régua coincidente devem continuar legíveis."
    - "Restaurar retorna a BRL 12%, USD 4%, 12 meses; controles acessíveis por teclado e tabela disponível."
```

A paridade é uma referência teórica, não uma promessa de que todos conseguem captar e aplicar às mesmas taxas. O custo de obter cada moeda, a demanda por hedge, o crédito e a capacidade de balanço influenciam as cotações efetivas. Desvios em relação à paridade de juros de referência podem aparecer como um ajuste de taxa chamado *cross-currency basis* em mercados de câmbio e juros. Esse conceito não é simplesmente a diferença de preço $F-S$ que chamamos de base na aula anterior; as medidas e convenções são diferentes.

É possível inferir uma taxa de juros implícita a partir de um spot, termo e outra taxa conhecidos, dadas as premissas de paridade. Para um analista de mercado, isso é útil para comparar o custo econômico de acessar uma moeda por diferentes estruturas, sem confundir preço teórico com uma taxa efetivamente contratável.

## 7. Aplicação — O resultado bruto da base não é o resultado líquido do carrego

Voltemos ao exemplo da Aula 08: compra de 100 unidades à vista a R$ 100 e venda futura equivalente a R$ 103, com convergência à mesma referência final. Se não houver descasamento de quantidade, referência ou data, o resultado bruto de preço no vencimento depende da base inicial: $100(103-100)=\text{R\$ }300$.

Suponha agora que manter a posição spot implique juros de financiamento acumulados de R$ 250 e despesas adicionais de R$ 80, sem renda do ativo. O resultado da estratégia passa a ser R$ 300 − R$ 250 − R$ 80 = **−R$ 30**, antes dos demais custos eventualmente aplicáveis.

A base pode ser positiva, a proteção pode neutralizar a variação do preço final e, ainda assim, o resultado líquido ser negativo. A mesa tem de monitorar o carrego que efetivamente paga, não apenas o diferencial nominal entre spot e futuro.

> **Quant Perspective** — Um acompanhamento de P&L de estratégias combinadas deve separar a variação dos preços das pernas, os juros apropriados ao funding efetivamente utilizado, os proventos e demais fluxos específicos, e as taxas de execução. O prazo das fontes de financiamento pode não coincidir com o do contrato; mudanças na taxa ou na disponibilidade de funding afetam a viabilidade. Registrar moeda, notional ou saldo efetivamente financiado, taxa, base de dias, instante de apropriação e valores já liquidados é indispensável para reconciliar esses componentes sem dupla contabilização.

### Funding versus funding rate em perpétuos

Em mercados de contratos perpétuos, o termo *funding rate* designa normalmente uma taxa usada para calcular pagamentos periódicos entre as pontas comprada e vendida, conforme as regras do produto, buscando contribuir para a aproximação entre o preço do perpétuo e sua referência.

Esse pagamento não é necessariamente a taxa pela qual a mesa capta recursos financeiros. Uma estratégia pode ter simultaneamente custo de financiamento da perna spot, pagamentos ou recebimentos de funding do perpétuo e custos de execução. Somar todos os componentes com seus sinais e periodizações corretos é indispensável. O mecanismo específico dos perpétuos será explorado na Aula 18.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "Se compro com dinheiro próprio, meu funding é economicamente gratuito." | Não existe desembolso de juros de empréstimo, mas há uma alternativa de uso/remuneração do capital. |
| "Carrego é sempre custo positivo." | Receitas e benefícios podem superar os custos, dada a convenção e os fluxos considerados. |
| "O nocional deve ser sempre multiplicado pela taxa de funding." | Use o saldo efetivamente financiado, sua moeda e seu prazo; exposição não é necessariamente dívida. |
| "Futuro acima do spot é lucro garantido ao vender futuro e comprar spot." | Avalie carrego, bid/ask, custos, acesso à captação, garantias e compatibilidade das duas pernas. |
| "O termo de câmbio depende apenas do juro brasileiro." | Use as remunerações das duas moedas para o prazo em questão. |
| "Funding rate de perpétuo é o custo de uma captação." | É um mecanismo de pagamentos do contrato. O financiamento da posição ou do caixa pode ser outro fluxo. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Considere os valores hipotéticos, taxas e convenções indicados em cada problema. Salvo indicação em contrário, ignore impostos, taxas adicionais e risco de crédito."
questions:
  - id: funded-balance
    type: numeric
    learning_objective: "Diferenciar tamanho da exposição e montante financiado."
    prompt: "Uma mesa compra R$ 150.000 de um ativo, usando R$ 100.000 captados de terceiros por um ano a 12% efetivos e R$ 50.000 de capital próprio. Qual é o desembolso de juros do empréstimo, em reais, no período?"
    answer:
      expected_value: 12000
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Somente R$ 100.000 foram emprestados. Juros = 100.000 × 0,12 = R$ 12.000. Um eventual custo de oportunidade do capital próprio é uma medida adicional, não juros desse empréstimo."
    feedback:
      correct: "Exato. O saldo financiado, não o valor total da posição, define os juros desta captação."
      incorrect: "Identifique quanto foi efetivamente tomado emprestado."
  - id: fair-carry
    type: numeric
    learning_objective: "Formar preço a termo usando financiamento e outros fluxos no mesmo instante."
    prompt: "Spot de R$ 200 por unidade, financiamento integral a 10% efetivos por um ano, custo de manutenção R$ 3 e renda de R$ 8, ambos na data final. Qual é o preço a termo teórico em reais por unidade?"
    answer:
      expected_value: 215
      unit: "BRL/unidade"
      tolerance: 0.000001
      explanation: "F*=200 × 1,10 + 3 − 8 = R$ 215. Custo líquido de carrego R$ 15 por unidade."
    feedback:
      correct: "Correto. A renda do ativo reduz o custo econômico de mantê-lo."
      incorrect: "Some o financiamento e as despesas, mas desconte a renda recebida."
  - id: conversion-of-rate
    type: numeric
    learning_objective: "Reconhecer a conversão de taxa anual efetiva para período fracionário."
    prompt: "Um saldo de R$ 10.000 é financiado durante seis meses (meio ano) a 21% ao ano efetivos. Qual é o custo de juros em reais, sem pagamentos intermediários?"
    answer:
      expected_value: 1000
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Fator de meio ano = 1,21^(1/2) = 1,10. Juros = 10.000 × 0,10 = R$ 1.000, e não R$ 1.050 obtidos por dividir a taxa por dois."
    feedback:
      correct: "Exatamente. A conversão depende da convenção efetiva, não da divisão simples."
      incorrect: "Use a raiz quadrada do fator anual de capitalização para seis meses."
  - id: executable-opportunity
    type: numeric
    learning_objective: "Calcular o resultado executável da cash-and-carry."
    prompt: "Spot ask R$ 100,50; termo bid de um ano R$ 113,00; financiamento integral a 12% efetivos ao ano, sem renda do ativo. Custo adicional R$ 0,30 por unidade na data final. Qual o resultado líquido modelado da cash-and-carry de 500 unidades, em reais?"
    answer:
      expected_value: 70
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Reembolso unitário = 100,50 × 1,12 = R$ 112,56. Resultado = 500 × (113,00 − 112,56 − 0,30) = R$ 70."
    feedback:
      correct: "Isso. Use compra no ask e venda no bid, mais as despesas."
      incorrect: "Calcule a dívida final pelo ask realmente pago, subtraia os custos e compare com o bid executável do termo."
  - id: borrowing-constraint
    type: single-choice
    learning_objective: "Reconhecer condições necessárias para a estrutura reversa."
    prompt: "Uma cotação de termo sugere resultado positivo em uma reverse cash-and-carry. Porém o ativo não pode ser tomado emprestado nas quantidades e no prazo necessários. Pode-se contabilizar o resultado teórico como ganho realizável?"
    options:
      - {id: a, label: "Sim; conhecer o preço de tela é suficiente para obter a diferença."}
      - {id: b, label: "Não; a estrutura exige viabilidade da venda à vista e da devolução, além dos custos e fluxos previstos."}
      - {id: c, label: "Sim; comprar o termo sem vender o spot é uma operação economicamente equivalente."}
    answer:
      correct_ids: [b]
      explanation: "A compra do termo isolado assume risco direcional e não replica o fluxo da estrutura. Sem viabilidade de vender o ativo e assegurar a devolução, a diferença de preços não demonstra arbitragem executável."
    feedback:
      correct: "Correto. A execução, o empréstimo e o financiamento são partes da estrutura econômica."
      incorrect: "Verifique se todas as pernas do modelo são realizáveis."
  - id: covered-parity
    type: numeric
    learning_objective: "Aplicar a paridade coberta na direção correta da cotação."
    prompt: "USD/BRL spot a 5,00 BRL/USD, juros de 10% efetivos em BRL e 0% em USD, prazo de um ano. Qual a taxa a termo teórica em BRL/USD segundo a paridade coberta?"
    answer:
      expected_value: 5.5
      unit: "BRL/USD"
      tolerance: 0.000001
      explanation: "F*=5,00 × 1,10/1,00 = 5,50 BRL/USD. O fator da moeda de cotação está no numerador e o da moeda base no denominador."
    feedback:
      correct: "Exato. Considere ambas as moedas segundo suas próprias taxas."
      incorrect: "Identifique moeda de cotação BRL e moeda base USD; use a razão dos fatores de capitalização."
  - id: covered-parity-inverse
    type: single-choice
    learning_objective: "Interpretar diferencial a termo negativo e formação de preço."
    prompt: "Em uma cotação BRL/USD, a taxa de juros efetiva de USD supera a de BRL, com mesmas condições e prazo positivo. Qual conclusão decorre do modelo de paridade coberta?"
    options:
      - {id: a, label: "O termo teórico ficará abaixo do spot; isso não implica previsão obrigatória de queda do dólar."}
      - {id: b, label: "O termo teórico ficará acima do spot porque os juros de USD aumentaram."}
      - {id: c, label: "A taxa de USD não interfere pois a cotação está expressa em BRL."}
    answer:
      correct_ids: [a]
      explanation: "O denominador do fator USD supera o fator BRL. A taxa a termo é inferior ao spot nas premissas, por equivalência de captação e aplicação, não por uma previsão necessária do preço futuro."
    feedback:
      correct: "Correto. O diferencial segue o financiamento e a remuneração relativos das moedas."
      incorrect: "Observe a razão dos fatores na fórmula de paridade."
  - id: carry-and-basis
    type: numeric
    learning_objective: "Reconciliar resultado de base e custos de manutenção."
    prompt: "Uma estratégia long spot e short futuro gera R$ 2.400 de resultado bruto de preço no encerramento. Pagou R$ 1.800 de juros de funding e R$ 700 de outras despesas, e recebeu R$ 200 de receitas do ativo. Qual o resultado líquido dos componentes informados em reais?"
    answer:
      expected_value: 100
      unit: "BRL"
      tolerance: 0.000001
      explanation: "2.400 − 1.800 − 700 + 200 = R$ 100. A realização bruta da base não é o resultado depois de carrego."
    feedback:
      correct: "Correto. Reconcilie o ganho bruto de preço com cada fluxo econômico."
      incorrect: "Subtraia os custos e some as receitas uma única vez."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: 12000, 215, 1000, 70, b, 5.5, a, 100. Tolerância absoluta conforme as respostas numéricas."
  - "Aceitar vírgula ou ponto decimal inequívoco, sinal quando aplicável; campo vazio não é zero. Unidade visível junto ao campo."
  - "Mostrar justificativa após tentativa explícita de cada questão; permitir nova tentativa e não revelar respostas antecipadamente."
  - "Fallback e impressão mantêm enunciados e gabarito em locais separados."
```

## 10. Key Takeaways

- Funding é a obtenção de recursos; seu custo depende do dinheiro financiado, moeda, taxa, prazo e demais condições. Capital próprio tem custo de oportunidade, que não é necessariamente desembolso financeiro.
- O carrego líquido combina custos e benefícios da manutenção. Preços spot e a termo relacionam-se pela equivalência econômica de adquirir e manter a exposição.
- Cash-and-carry e reverse cash-and-carry comparam estruturas de fluxos. Bid/ask, disponibilidade de empréstimo, taxas de captação e aplicação e custos criam limites à arbitragem.
- A paridade coberta de juros relaciona o termo cambial aos fatores de remuneração das duas moedas. A estrutura teórica não prevê o spot nem elimina restrições do mercado real.
- O resultado de uma posição deve separar variação de preço, carrego, funding e outros fluxos contratuais. Garantias e ajustes intermediários também condicionam a sua viabilidade.

**Próxima aula — Margem, colateral e gestão de risco:** vamos entender como garantir obrigações financeiras e por que uma exposição economicamente protegida ainda pode consumir liquidez.

## 11. Referências

- CFA Institute. [Pricing and Valuation of Forward Commitments](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/pricing-and-valuation-of-forward-commitments). Lei do preço único, precificação por ausência de arbitragem, financiamento e custos/benefícios de carrego.
- CME Group. [Calculating Fair Value](https://www.cmegroup.com/trading/equity-index/fairvalue.html). Exemplo de formação do valor teórico de futuros de índices a partir de juros, prazo e dividendos; as convenções do exemplo da CME diferem da capitalização efetiva usada nesta aula.
- International Capital Market Association (ICMA). [What is a repo?](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/). Natureza econômica de financiamento garantido e estrutura de venda e recompra de títulos.
- B3 Educação. [Empréstimo de Ativos](https://edu.b3.com.br/w/emprestimo-ativos). Exemplo público brasileiro de empréstimo de ativos para, entre outras finalidades, venda a descoberto; condições e custos efetivos variam.
- Borio, C.; McCauley, R.; McGuire, P.; Sushko, V. [Covered interest parity lost: understanding the cross-currency basis](https://www.bis.org/publications/qr-201609/covered-interest-parity-lost-understanding-cross-currency-basis). BIS Quarterly Review, setembro de 2016. Paridade coberta de juros, limites de arbitragem, demanda de hedge e custo de balanço.

<!-- AUTHOR: Aula 09 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema 1.0. Todos os exemplos são hipotéticos; não usam dados de mercado atuais nem representam recomendação de estratégia. Modelos de contratos com acerto na data final e taxas explicitadas; custo de funding de margem e detalhes dos perpétuos ficam para as aulas correspondentes. Referências consultadas em 28/12/2026. Markdown canônico para revisão; geração e QA visual HTML pelo agente implementador. -->
