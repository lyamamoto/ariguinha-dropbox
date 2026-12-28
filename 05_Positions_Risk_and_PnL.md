---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 1
week_title: "Market Foundations"
lesson_number: 5
lesson_id: "aqf-w01-l05"
title: "Posições, risco e resultado financeiro"
version: "0.1.0"
status: "draft"
guiding_question: "O que acontece com o resultado e o risco de uma carteira quando seus preços e suas posições mudam?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l02", "aqf-w01-l03", "aqf-w01-l04"]
learning_objectives:
  - "Interpretar posições compradas, vendidas e zeradas, e distinguir posição, exposição e fluxo financeiro."
  - "Calcular P&L realizado e não realizado, incluindo o efeito do preço de marcação e dos custos."
  - "Quantificar a exposição bruta, líquida e a sensibilidade de uma carteira a movimentos de preço."
  - "Distinguir resultado passado de risco futuro e reconciliar posições e P&L a partir de negócios executados."
estimated_minutes:
  guided_study: 45
  independent_reading: 55
  labs_and_exercises: 40
  review_or_mentoring: 25
next_lesson_id: "aqf-w02-l06"
tags: ["posição", "long", "short", "PnL", "mark-to-market", "exposição", "hedge", "risco"]
---

# Posições, risco e resultado financeiro

## 1. Motivação — Ganhar dinheiro é a mesma coisa que ter pouco risco?

Imagine duas carteiras. A primeira tem R$ 100 mil comprados em uma ação e R$ 100 mil vendidos em outra. A segunda não tem nenhuma posição. No início do dia, ambas têm exposição financeira líquida igual a zero.

Ao final do dia, uma pode perder R$ 10 mil; a outra continua sem qualquer efeito da variação dessas ações.

Por quê?

Para entender a diferença, precisamos separar três perguntas que uma mesa de negociação faz o tempo inteiro: **o que temos em carteira, quanto ganhamos ou perdemos e o que podemos ganhar ou perder daqui em diante?**

Nesta aula, usaremos ações fictícias em reais e posições lineares para consolidar essa linguagem. Os princípios serão reaproveitados nas aulas sobre instrumentos financeiros, derivativos e tesouraria.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Interpretar posições compradas, vendidas e zeradas, e distinguir posição, exposição e fluxo financeiro.
- Calcular P&L realizado e não realizado, incluindo o efeito do preço de marcação e dos custos.
- Quantificar a exposição bruta, líquida e a sensibilidade de uma carteira a movimentos de preço.
- Distinguir resultado passado de risco futuro e reconciliar posições e P&L a partir de negócios executados.

**Pré-requisitos:** Aulas 01 a 04.

## 3. Posição — O que você tem, e o que deve?

Uma **posição** é a quantidade líquida de um instrumento que o participante possui ou deve entregar em termos econômicos. Em um registro de negociação, ela resulta dos negócios executados, não das ordens que ainda esperam execução no order book.

Adotaremos uma convenção simples: compras aumentam a posição; vendas a reduzem.

| Posição | Quantidade com sinal | Efeito de uma alta do preço |
|---|---:|---|
| Comprada (*long*) | Positiva | Favorável |
| Vendida (*short*) | Negativa | Desfavorável |
| Zerada (*flat*) | Zero | Nenhum efeito direto sobre aquela posição |

Imagine que você compre 100 ações de uma empresa. Depois compra mais 50 e vende 80. A posição é de +70 ações. Se vender mais 70, fica zerado. Se vender 90 em vez de 70, passa a ter −20 ações, assumindo que a venda a descoberto é permitida e viável.

O saldo muda com as execuções (*fills*). Se enviar uma compra de 100 ações e só 40 executarem, a posição aumenta em 40, não em 100. As 60 restantes podem constituir um risco operacional de execução futura enquanto a ordem estiver ativa.

### Como é possível estar vendido em uma ação?

Na compra convencional, você paga por um ativo, passa a possuí-lo e pode vendê-lo mais tarde. Na venda a descoberto de ações, o mecanismo típico é tomar as ações emprestadas, vendê-las e posteriormente recomprá-las para devolução.

Imagine vender 100 ações emprestadas a R$ 50:

- Se recomprá-las a R$ 45, o ganho bruto será de R$ 500.
- Se recomprá-las a R$ 55, a perda bruta será de R$ 500.

A entrada de R$ 5.000 da venda inicial não é lucro: existe a obrigação de devolver 100 ações. O valor dessa obrigação varia com o mercado.

Na prática, empréstimo de ativos tem condições de disponibilidade, taxas e garantias, e há regras de negociação e liquidação. Também pode haver obrigações relativas a proventos. Vamos estudar margem, carrego e funding na Semana 2; por enquanto, esses efeitos ficam fora do cálculo.

Uma compra de ações sem dívida tem perda de preço limitada ao valor investido, se o preço não puder ficar negativo. Na venda a descoberto, não existe um teto teórico para o preço de recompra; portanto, as perdas brutas de preço podem superar o valor financeiro inicial da venda. O tamanho da perda não depende apenas do lado da posição: depende também da quantidade e do movimento do ativo.

## 4. Do preço da ação ao valor da posição

Considere uma posição de $q$ ações, com sinal, aberta ao preço $P_0$, em R$/ação. O preço usado agora para avaliar a posição é $P$.

Seu valor financeiro com sinal é $V=qP$. Seu resultado devido à variação de preço, enquanto a quantidade se mantém constante, é:

$$
\mathrm{P\&L}=q(P-P_0)
$$

*P&L* (*profit and loss*) é o resultado financeiro: positivo para lucro, negativo para prejuízo. Essa expressão vale para o movimento de preço de uma posição linear, sem taxas, proventos ou outros fluxos.

| Posição inicial a R$ 50 | Mercado a R$ 55 | Mercado a R$ 45 |
|---|---:|---:|
| Long 200 ações | +R$ 1.000 | −R$ 1.000 |
| Short 200 ações | −R$ 1.000 | +R$ 1.000 |

Para o long a R$ 55, o valor atual das ações é R$ 11.000, mas o lucro é somente R$ 1.000: diferença entre o valor atual e os R$ 10.000 pagos originalmente.

Para o short, o valor financeiro com sinal é −R$ 11.000: representa a obrigação econômica correspondente a 200 ações. A venda inicial gerou um fluxo positivo de R$ 10.000, mas o resultado até agora é uma perda de R$ 1.000.

O valor em módulo, $|qP|$, mede o tamanho financeiro corrente dessa exposição linear. Ele não é necessariamente capital próprio investido nem dinheiro disponível.

```aqf-widget
schema_version: "1.0"
id: long-short-pnl
type: interactive-chart
title: "O mesmo preço, dois resultados opostos"
learning_objective: "Relacionar direção e quantidade da posição ao P&L e à exposição financeira."
instruction: "Alterar lado, tamanho e preço de mercado. Observe a inclinação das linhas, o P&L no preço escolhido e o valor financeiro da posição."
data:
  kind: hypothetical
  entry_price_BRL: 50
  price_domain_BRL: [35, 65]
assumptions:
  - "Ação fictícia, posição inicialmente aberta a R$ 50/ação, quantidade fixa até a marcação escolhida; sem taxas, dividendos, juros ou custo de empréstimo."
  - "O short é uma exposição econômica idealizada, com empréstimo disponível. A faixa de preço é pedagógica, não representa limite para lucro ou perda."
inputs:
  - id: side
    label: "Sua posição"
    type: select
    unit: "categoria"
    options:
      - {id: long, label: "Comprada (long)"}
      - {id: short, label: "Vendida (short)"}
    default: long
  - {id: size, label: "Tamanho da posição", type: slider, unit: "ações", min: 100, max: 1000, step: 100, default: 200}
  - {id: p, label: "Preço atual de marcação", type: slider, unit: "BRL/ação", min: 35, max: 65, step: 1, default: 55}
model:
  definitions:
    - {symbol: side, unit: "categoria", meaning: "Lado selecionado"}
    - {symbol: size, unit: "ações", meaning: "Quantidade em módulo, positiva"}
    - {symbol: p, unit: "BRL/ação", meaning: "Preço corrente escolhido"}
    - {symbol: p0, unit: "BRL/ação", meaning: "Preço inicial fixo"}
    - {symbol: q, unit: "ações", meaning: "Quantidade com sinal"}
    - {symbol: initial_flow, unit: "BRL", meaning: "Fluxo inicial da compra ou venda, com sinal e sem taxas"}
    - {symbol: exposure, unit: "BRL", meaning: "Valor financeiro corrente com sinal"}
    - {symbol: gross_exposure, unit: "BRL", meaning: "Valor financeiro corrente em módulo"}
    - {symbol: pnl, unit: "BRL", meaning: "Resultado de preço acumulado, não realizado"}
    - {symbol: pnl_long, unit: "BRL", meaning: "Resultado para quantidade positiva de mesmo tamanho, no preço selecionado"}
    - {symbol: pnl_short, unit: "BRL", meaning: "Resultado para quantidade negativa de mesmo tamanho, no preço selecionado"}
    - {symbol: shock_one, unit: "BRL", meaning: "Variação adicional de P&L se o preço atual subir R$ 1/ação e a posição permanecer constante"}
    - {symbol: shock_pct, unit: "BRL", meaning: "Variação adicional de P&L se o preço atual subir 1% e a posição permanecer constante"}
    - {symbol: asset_return, unit: "%", meaning: "Retorno percentual do ativo desde o preço inicial; não é retorno sobre capital da posição"}
    - {symbol: x, unit: "BRL/ação", meaning: "Preço de um ponto do gráfico"}
    - {symbol: curve_long, unit: "BRL", meaning: "P&L de uma posição long para cada x"}
    - {symbol: curve_short, unit: "BRL", meaning: "P&L de uma posição short para cada x"}
  expressions:
    - {target: p0, formula: "50"}
    - {target: q, algorithm: "Se side=long, q=size; se side=short, q=-size."}
    - {target: initial_flow, formula: "-q*p0"}
    - {target: exposure, formula: "q*p"}
    - {target: gross_exposure, formula: "abs(exposure)"}
    - {target: pnl, formula: "q*(p-p0)"}
    - {target: pnl_long, formula: "size*(p-p0)"}
    - {target: pnl_short, formula: "-size*(p-p0)"}
    - {target: shock_one, formula: "q*1"}
    - {target: shock_pct, formula: "exposure*0.01"}
    - {target: asset_return, formula: "100*(p/p0-1)"}
    - {target: x, algorithm: "Amostras inteiras de preço de 35 até 65, inclusive."}
    - {target: curve_long, formula: "size*(x-p0)"}
    - {target: curve_short, formula: "-size*(x-p0)"}
visualization:
  kind: cartesian
  x_axis: {label: "Preço de mercado", unit: "BRL/ação", domain: [35, 65], scale: linear}
  y_axis: {label: "P&L de preço", unit: "BRL", domain: [-15000, 15000], scale: linear}
  series:
    - {variable: curve_long, label: "Long", color_token: blue, line: solid}
    - {variable: curve_short, label: "Short", color_token: purple, line: dashed}
  highlights:
    - "Eixo horizontal em P&L zero e linha vertical de referência em R$ 50. Rotular o cruzamento como preço inicial, P&L zero."
    - "Linha vertical no preço p selecionado e dois marcadores com P&L long e short; destaque a série do lado escolhido com espessura adicional e o ponto correspondente com contorno. Se p=50, os marcadores coincidem; use um único ponto com rótulo comum, sem deslocar coordenadas."
    - "Manter a escala fixa ao mudar size, para deixar visível o efeito sobre a inclinação. Usar rótulos diretos e legenda; distinguir séries também por estilo de linha."
  layout: "Desktop: gráfico amplo com controles ao lado ou abaixo e cartões compactos abaixo. Mobile: gráfico, marcadores com valores, controles e resultados empilhados; eixos legíveis, sem rolagem global."
outputs:
  - {id: position, variable: q, label: "Posição com sinal", unit: "ações", decimals: 0}
  - {id: current-pnl, variable: pnl, label: "P&L de preço até agora", unit: "BRL", decimals: 2, emphasis: true}
  - {id: exposure, variable: exposure, label: "Valor financeiro com sinal", unit: "BRL", decimals: 2}
  - {id: absolute-exposure, variable: gross_exposure, label: "Exposição em módulo", unit: "BRL", decimals: 2}
  - {id: entry-flow, variable: initial_flow, label: "Fluxo financeiro inicial", unit: "BRL", decimals: 2}
  - {id: move-one, variable: shock_one, label: "Variação do P&L se preço subir R$ 1", unit: "BRL", decimals: 2}
  - {id: move-percent, variable: shock_pct, label: "Variação do P&L se preço subir mais 1%", unit: "BRL", decimals: 2}
  - {id: underlying-return, variable: asset_return, label: "Retorno do preço do ativo desde a abertura", unit: "%", decimals: 2}
behavior:
  update: "Recalcular tudo a cada mudança válida; não criar nova operação, acumular histórico ou mudar p0. Recalcular séries de acordo com size, marcar p e destacar side. Ao trocar lado, P&L, valor financeiro e sensibilidades invertem sinal, mas a magnitude e o retorno do ativo não mudam. Não arredondar antes de calcular; formatar BRL pt-BR e explicitar sinal positivo/negativo. Zero deve aparecer sem sinal negativo."
  reset: true
  invalid_input: "Aceitar apenas lados definidos, tamanho inteiro no domínio e múltiplo de 100 e preço inteiro de 35 a 65. Valor inválido mostra mensagem próxima ao controle, mantendo último cenário válido; não calcular com valor ausente."
  persistence: false
experiments:
  - action: "Mantenha 200 ações e preço R$ 55. Troque a posição de comprada para vendida."
    question: "O preço do ativo mudou? O que ocorreu com o P&L?"
    expected_insight: "O mesmo movimento beneficia um lado e prejudica o outro; a direção da exposição muda, mas o mercado não."
  - action: "Volte ao long de 200 ações e aumente size para 400, mantendo R$ 55."
    question: "O resultado e a sensibilidade mudaram na mesma proporção?"
    expected_insight: "Os dois dobram. Um movimento de preço igual causa efeito financeiro duas vezes maior."
  - action: "Selecione p=50 e qualquer lado."
    question: "P&L zero significa ausência de risco?"
    expected_insight: "Não. P&L acumulado é zero, mas a inclinação permanece e a posição responde a movimentos futuros."
fallback:
  description: "No cenário inicial, compraram-se 200 ações a R$ 50 e a marcação é R$ 55. Fluxo inicial −R$ 10.000, valor financeiro atual +R$ 11.000 e P&L +R$ 1.000. Um short de mesmo tamanho teria −R$ 1.000 de P&L. Alta adicional de R$ 1 gera +R$ 200 no long; alta adicional de 1% gera +R$ 110. O retorno do ativo foi 10%."
  default_inputs: {side: long, size: 200, p: 55}
  default_outputs: {q: 200, initial_flow: -10000, exposure: 11000, gross_exposure: 11000, pnl: 1000, pnl_long: 1000, pnl_short: -1000, shock_one: 200, shock_pct: 110, asset_return: 10}
  alternative_text: "Duas retas opostas passando pelo ponto preço R$ 50, P&L zero. Long cresce com o preço e short cai. A inclinação aumenta em módulo com o tamanho da posição."
validation:
  numerical_cases:
    - {name: baseline, inputs: {side: long, size: 200, p: 55}, expected: {q: 200, pnl: 1000, exposure: 11000, initial_flow: -10000, shock_one: 200, shock_pct: 110, asset_return: 10}, tolerance: 0.000001}
    - {name: short_same_price, inputs: {side: short, size: 200, p: 55}, expected: {q: -200, pnl: -1000, exposure: -11000, gross_exposure: 11000, initial_flow: 10000, shock_one: -200, shock_pct: -110}, tolerance: 0.000001}
    - {name: short_gain, inputs: {side: short, size: 200, p: 45}, expected: {pnl: 1000, exposure: -9000, shock_pct: -90, asset_return: -10}, tolerance: 0.000001}
    - {name: unchanged_but_exposed, inputs: {side: long, size: 1000, p: 50}, expected: {pnl: 0, exposure: 50000, gross_exposure: 50000, shock_one: 1000, shock_pct: 500}, tolerance: 0.000001}
    - {name: low_edge, inputs: {side: long, size: 1000, p: 35}, expected: {pnl: -15000, exposure: 35000, shock_pct: 350, asset_return: -30}, tolerance: 0.000001}
    - {name: high_edge, inputs: {side: short, size: 1000, p: 65}, expected: {pnl: -15000, exposure: -65000, pnl_long: 15000, pnl_short: -15000, asset_return: 30}, tolerance: 0.000001}
  invariants:
    - "pnl=initial_flow+exposure; pnl_long+pnl_short=0; gross_exposure>=0."
    - "No preço inicial, ambas as séries e pnl valem zero, independentemente de tamanho e lado."
    - "Para preço fixo, dobrar size dobra fluxos, exposição, resultado e sensibilidade; asset_return não muda."
    - "Nenhuma curva ultrapassa os eixos fixos nos domínios disponíveis."
  interactions:
    - "Todos os controles alteram os valores de acordo com o modelo; a mudança de side não inverte o eixo nem altera o cenário de preços."
    - "Em p=50, rótulos coincidentes não se sobrepõem; zero não recebe cor de lucro ou prejuízo."
    - "Restaurar retorna ao long de 200 a R$ 55. Tabela de valores legível e alternativa textual; controles acessíveis por teclado."
```

### Qual preço usar para avaliar uma posição?

A avaliação de uma posição a partir de preços de mercado é chamada de **marcação a mercado** (*mark-to-market*, MTM). Não é necessário vender o ativo para atualizar seu valor econômico. O preço de marcação, porém, deve seguir uma metodologia consistente: pode ser um preço de fechamento, uma referência definida para o instrumento ou, em análises intradiárias, uma cotação adequada.

O que aconteceria se o melhor bid fosse R$ 49,90 e o melhor ask fosse R$ 50,10?

| Referência para 100 ações compradas a R$ 50 | Valor | P&L de preço |
|---|---:|---:|
| Marcação pelo mid, R$ 50 | R$ 5.000 | R$ 0 |
| Venda imediata no bid, se houver quantidade disponível | R$ 4.990 | −R$ 10 |

Para uma posição vendida de 100 ações aberta a R$ 50, recomprar imediatamente no ask também implicaria perda de R$ 10.

A segunda referência responde a outra pergunta: quanto seria possível obter ao encerrar a posição agora, dadas as ofertas disponíveis no book? Para posições maiores, é preciso considerar profundidade e custo de execução, como estudamos na Aula 04. O mid não garante execução; tampouco o último preço negociado garante que exista liquidez nele.

> **Intuição** — A marcação responde a quanto a posição vale segundo uma referência. A execução determina por quanto ela efetivamente troca de mãos. Confundir essas duas perguntas produz ilusões de resultado.

## 5. P&L realizado e não realizado

O P&L de preço **não realizado** (*unrealized P&L*) é o ganho ou a perda da quantidade ainda aberta, avaliada em relação ao seu preço de abertura atribuído. O **realizado** (*realized P&L*) corresponde à parcela encerrada por negócios que reduzem a posição, segundo uma convenção de apropriação.

Imagine uma mesa que começa sem ações e executa os seguintes negócios, em ordem:

| Negócio | Alteração da posição | Quantidade após o negócio | Fluxo financeiro bruto |
|---|---:|---:|---:|
| Compra de 100 a R$ 100 | +100 | +100 | −R$ 10.000 |
| Compra de 100 a R$ 110 | +100 | +200 | −R$ 11.000 |
| Venda de 100 a R$ 120 | −100 | +100 | +R$ 12.000 |

O custo médio de abertura das 200 ações é R$ 105/ação, calculado pelo valor financeiro bruto das compras dividido pela quantidade. Usaremos custo médio ponderado móvel e custos de transação separados, como convenção didática de acompanhamento de trading; existem métodos alternativos, como FIFO, e regras contábeis ou tributárias específicas que não estamos modelando.

Ao vender 100 a R$ 120, a mesa realiza $100(120-105)=\text{R\$ }1.500$. O saldo fica com 100 ações e custo médio de R$ 105. Se o preço atual de marcação for R$ 115:

- **P&L realizado:** +R$ 1.500.
- **P&L não realizado:** $100(115-105)=\text{R\$ }1.000$.
- **P&L total desde o início da sequência:** +R$ 2.500.

O fluxo financeiro líquido dos três negócios é −R$ 9.000, embora exista lucro. Por quê? A mesa ainda tem 100 ações avaliadas em R$ 11.500. A variação de riqueza da sequência, considerando os negócios e o estoque remanescente, é −R$ 9.000 + R$ 11.500 = +R$ 2.500.

Se a mesa já tivesse 100 ações compradas a R$ 105 e não executasse negócios, seu resultado mudaria da mesma maneira se a marcação passasse de R$ 105 para R$ 115. O ganho ainda não realizado não é fictício; é econômico, mas pode se reverter e não equivale a dinheiro recebido.

### E se a venda for maior do que o estoque?

Vender 250 ações a R$ 120, a partir da posição de +200, encerra as 200 ações compradas e abre uma posição vendida de 50 ações. A parte que encerra gera P&L realizado de R$ 3.000; o novo short tem preço de abertura de R$ 120, não R$ 105.

Quando se atravessa o zero, o sistema de posições deve separar a parcela de fechamento da parcela de abertura. Ao zerar exatamente, não há custo médio de posição aberta; ele deve ser tratado como não aplicável.

```aqf-widget
schema_version: "1.0"
id: position-pnl-ledger
type: financial-simulator
title: "Da execução ao P&L: construa o extrato da posição"
learning_objective: "Reconstruir a posição, o custo médio, os fluxos financeiros e a decomposição de P&L, inclusive em fechamento parcial, zeragem e inversão."
instruction: "As duas compras iniciais são fixas. Altere quantidade e preço da venda e a marcação final. Compare o fluxo de caixa com o valor do estoque ou obrigação, e observe o que acontece ao ultrapassar 200 ações vendidas."
data:
  kind: hypothetical
  initial_inventory: 0
  initial_pnl_BRL: 0
  first_buy: {shares: 100, price_BRL: 100}
  second_buy: {shares: 100, price_BRL: 110}
assumptions:
  - "Ações fictícias, posição inicial zero, convenção de custo médio ponderado móvel. Todas as quantidades submetidas no simulador são negócios integralmente executados pelos preços fornecidos."
  - "Fluxo financeiro do negócio é reconhecido na simulação no momento da execução, sem calendário de liquidação, aportes ou saques; não representa saldo bancário disponível. Custos, proventos, impostos e remuneração de empréstimo excluídos; short acima de 200 pressupõe empréstimo disponível."
inputs:
  - {id: sell_qty, label: "Quantidade vendida no terceiro negócio", type: slider, unit: "ações", min: 0, max: 300, step: 50, default: 100}
  - {id: sell_price, label: "Preço da venda", type: slider, unit: "BRL/ação", min: 90, max: 130, step: 5, default: 120}
  - {id: mark, label: "Preço atual de marcação", type: slider, unit: "BRL/ação", min: 80, max: 140, step: 5, default: 115}
model:
  definitions:
    - {symbol: sell_qty, unit: "ações", meaning: "Quantidade da terceira execução (zero significa ausência de venda)"}
    - {symbol: sell_price, unit: "BRL/ação", meaning: "Preço da venda, irrelevante se sell_qty=0"}
    - {symbol: mark, unit: "BRL/ação", meaning: "Preço de avaliação final"}
    - {symbol: bought, unit: "ações", meaning: "Quantidade total comprada inicialmente"}
    - {symbol: purchase_value, unit: "BRL", meaning: "Valor financeiro bruto das duas compras, em módulo"}
    - {symbol: avg_before, unit: "BRL/ação", meaning: "Preço médio do long antes de vender"}
    - {symbol: closed, unit: "ações", meaning: "Parcela vendida que fecha o long"}
    - {symbol: opened_short, unit: "ações", meaning: "Parcela da venda que abre novo short"}
    - {symbol: q, unit: "ações", meaning: "Posição aberta final, com sinal"}
    - {symbol: avg_open, unit: "BRL/ação", meaning: "Preço médio atribuído à posição aberta final; null se zerada"}
    - {symbol: sale_flow, unit: "BRL", meaning: "Fluxo financeiro positivo da venda"}
    - {symbol: trade_flow, unit: "BRL", meaning: "Fluxo líquido acumulado dos três negócios"}
    - {symbol: marked_value, unit: "BRL", meaning: "Valor financeiro da posição aberta final com sinal"}
    - {symbol: realized, unit: "BRL", meaning: "P&L bruto realizado na redução ou fechamento do long"}
    - {symbol: unrealized, unit: "BRL", meaning: "P&L bruto da posição que ainda está aberta"}
    - {symbol: total, unit: "BRL", meaning: "P&L bruto total acumulado desde a posição inicial zero"}
    - {symbol: check_total, unit: "BRL", meaning: "P&L calculado independentemente por fluxos mais valor da posição"}
    - {symbol: ledger, unit: "lista", meaning: "Estado após cada execução; registros de quantidade, preço médio, fluxo e P&L realizado acumulado"}
  expressions:
    - {target: bought, formula: "100+100"}
    - {target: purchase_value, formula: "100*100 + 100*110"}
    - {target: avg_before, formula: "purchase_value/bought"}
    - {target: closed, formula: "min(sell_qty,bought)"}
    - {target: opened_short, formula: "max(sell_qty-bought,0)"}
    - {target: q, formula: "bought-sell_qty"}
    - {target: avg_open, algorithm: "Se q>0, avg_before; se q<0, sell_price; se q=0, null."}
    - {target: sale_flow, formula: "sell_qty*sell_price"}
    - {target: trade_flow, formula: "-purchase_value+sale_flow"}
    - {target: marked_value, formula: "q*mark"}
    - {target: realized, formula: "closed*(sell_price-avg_before)"}
    - {target: unrealized, algorithm: "Se q=0, zero; caso contrário q*(mark-avg_open). Nunca subtrair null."}
    - {target: total, formula: "realized+unrealized"}
    - {target: check_total, formula: "trade_flow+marked_value"}
    - target: ledger
      algorithm: "Criar linha 1: compra de 100 a 100, posição +100, preço médio 100, fluxo do negócio -10000, fluxo acumulado -10000, realizado acumulado 0. Linha 2: compra de 100 a 110, posição +200, preço médio 105, fluxo do negócio -11000, acumulado -21000, realizado acumulado 0. Se sell_qty>0, criar linha 3: venda de sell_qty a sell_price, posição q, preço médio avg_open, fluxo do negócio sale_flow, acumulado trade_flow, realizado acumulado realized. Se sell_qty=0, não criar registro de execução; indicar ausência de venda em linha informativa separada. Acrescentar linha de avaliação sem negócio, com preço mark, quantidade q, preço médio avg_open, fluxo do evento 0, fluxo acumulado trade_flow, realizado acumulado realized. Valores finais de unrealized e total são exibidos nessa avaliação."
visualization:
  kind: position-ledger
  layout: "No desktop, mostrar controles no topo ou lateral e tabela compacta de evolução: evento | fluxo do evento | posição após | preço médio | P&L realizado acumulado, com fluxo acumulado acessível na mesma tabela ou em detalhes expandidos. Abaixo, painel de posição final identificado como long, short ou flat, explicita quantas ações foram fechadas e quantas abriram novo short. Representar a sequência de posições (+100, +200, q) em gráfico de barras ou degraus discretos com baseline zero e eixo de -100 a +200 ações. Não interpolar posições entre execuções; a marcação final não muda quantidade. Mobile: cartões de evento em sequência com os mesmos valores, mantendo ordem temporal, ou tabela com rolagem apenas local."
  reconciliation: "Exibir lado a lado duas contas em BRL: P&L realizado + P&L não realizado = P&L total; fluxo líquido dos negócios + valor financeiro da posição = mesmo total. Use sinais explícitos e destaque ambos os totais; não desenhe fluxo negativo como prejuízo. Barras divergentes opcionais com baseline zero: realizado e não realizado, cada um com seu sinal e rótulo numérico; se usar escala, domínio de -5500 a +7000 BRL para os componentes e -21000 a +28000 BRL para fluxos/valor se estes forem comparados em painel separado. Não somar módulos. Diferenciar cores de lado (long/short) de cor de lucro/perda."
  accessible_text: "Uma descrição atualizada anuncia posição, custo médio ou não aplicável, realizado, não realizado, total e identidade com fluxo e valor de posição. A tabela é a alternativa à figura."
outputs:
  - {id: closed, variable: closed, label: "Ações da posição comprada encerradas", unit: "ações", decimals: 0}
  - {id: opened, variable: opened_short, label: "Ações vendidas que abrem short", unit: "ações", decimals: 0}
  - {id: final-position, variable: q, label: "Posição final", unit: "ações", decimals: 0}
  - {id: avg-open, variable: avg_open, label: "Preço médio da posição aberta", unit: "BRL/ação", decimals: 2}
  - {id: realized, variable: realized, label: "P&L realizado acumulado", unit: "BRL", decimals: 2}
  - {id: unrealized, variable: unrealized, label: "P&L não realizado", unit: "BRL", decimals: 2}
  - {id: total, variable: total, label: "P&L total desde o início", unit: "BRL", decimals: 2, emphasis: true}
  - {id: trade-flow, variable: trade_flow, label: "Fluxo líquido dos negócios", unit: "BRL", decimals: 2}
  - {id: marked-value, variable: marked_value, label: "Valor da posição a mercado", unit: "BRL", decimals: 2}
  - {id: check-pnl, variable: check_total, label: "Resultado reconciliado", unit: "BRL", decimals: 2}
behavior:
  update: "Cada entrada define nova sequência independente, sempre iniciando sem posição e com as mesmas duas compras. Mudar mark altera apenas avaliação, marked_value, unrealized, total e check_total, não o histórico nem realized. Desativar sell_price se sell_qty=0, manter seu valor selecionado para reativação posterior. Com q=0 exibir posição flat, preço médio '— (sem posição aberta)', P&L não realizado zero. Com q<0, rotular valor marcado negativo como obrigação econômica. Nunca apresentar o fluxo líquido como saldo disponível ou P&L. Valores inteiros e preço em reais; cálculos sem arredondamento intermediário, formatação pt-BR."
  reset: true
  invalid_input: "Respeitar mínimos, máximos e steps, sem truncar silenciosamente. Entradas inválidas mostram mensagem localizada e preservam o último cenário válido. Não substituir preço médio ausente por zero nem produzir NaN ou Infinity."
  persistence: false
experiments:
  - action: "Com 100 vendidas a R$ 120, mova mark de R$ 115 para R$ 100."
    question: "Qual parcela muda e quanto a mesa ganhou desde o início?"
    expected_insight: "Realizado permanece +R$ 1.500. Não realizado passa a −R$ 500, total +R$ 1.000."
  - action: "Venda exatamente 200 ações a R$ 120. Altere mark livremente."
    question: "O resultado ainda depende do preço de marcação?"
    expected_insight: "Não. Posição zerada, todo o resultado de R$ 3.000 foi realizado, sem preço médio aberto."
  - action: "Venda 250 a R$ 120, com mark R$ 115."
    question: "Por que o lucro não realizado passa a ser positivo numa queda em relação a R$ 120?"
    expected_insight: "200 ações fecham o long e 50 abrem short a R$ 120. Um preço de R$ 115 favorece o novo short: +R$ 250 não realizado e +R$ 3.000 realizado."
  - action: "Defina sell_qty=0 e mark=R$ 100."
    question: "Houve venda ou algum resultado realizado?"
    expected_insight: "Não; posição +200, custo médio R$ 105 e P&L −R$ 1.000 exclusivamente não realizado. Fluxo de compra −R$ 21.000 não é a perda."
fallback:
  description: "Compras de 100 a R$ 100 e 100 a R$ 110, seguidas de venda de 100 a R$ 120, com marcação R$ 115. Posição final +100, custo médio R$ 105. Realizado +R$ 1.500 e não realizado +R$ 1.000 = +R$ 2.500. A conta independente é −R$ 9.000 de fluxo líquido + R$ 11.500 de valor de posição = +R$ 2.500."
  default_inputs: {sell_qty: 100, sell_price: 120, mark: 115}
  default_outputs: {bought: 200, purchase_value: 21000, avg_before: 105, closed: 100, opened_short: 0, q: 100, avg_open: 105, sale_flow: 12000, realized: 1500, unrealized: 1000, total: 2500, trade_flow: -9000, marked_value: 11500, check_total: 2500}
  alternative_text: "Negócios produzem posição e fluxos; P&L realizado e não realizado somam o mesmo resultado que fluxo líquido mais valor marcado, neste modelo iniciado sem estoque."
validation:
  numerical_cases:
    - {name: baseline, inputs: {sell_qty: 100, sell_price: 120, mark: 115}, expected: {closed: 100, opened_short: 0, q: 100, avg_open: 105, realized: 1500, unrealized: 1000, total: 2500, trade_flow: -9000, marked_value: 11500, check_total: 2500}, tolerance: 0.000001}
    - {name: revaluation, inputs: {sell_qty: 100, sell_price: 120, mark: 100}, expected: {realized: 1500, unrealized: -500, total: 1000, trade_flow: -9000, marked_value: 10000}, tolerance: 0.000001}
    - {name: flat, inputs: {sell_qty: 200, sell_price: 120, mark: 80}, expected: {closed: 200, opened_short: 0, q: 0, avg_open: null, realized: 3000, unrealized: 0, total: 3000, trade_flow: 3000, marked_value: 0}, tolerance: 0.000001}
    - {name: flipped_short, inputs: {sell_qty: 250, sell_price: 120, mark: 115}, expected: {closed: 200, opened_short: 50, q: -50, avg_open: 120, realized: 3000, unrealized: 250, total: 3250, trade_flow: 9000, marked_value: -5750, check_total: 3250}, tolerance: 0.000001}
    - {name: no_sale, inputs: {sell_qty: 0, sell_price: 90, mark: 100}, expected: {closed: 0, opened_short: 0, q: 200, avg_open: 105, sale_flow: 0, realized: 0, unrealized: -1000, total: -1000, trade_flow: -21000, marked_value: 20000}, tolerance: 0.000001}
    - {name: loss_realized_high_mark, inputs: {sell_qty: 150, sell_price: 90, mark: 140}, expected: {closed: 150, q: 50, avg_open: 105, realized: -2250, unrealized: 1750, total: -500, trade_flow: -7500, marked_value: 7000}, tolerance: 0.000001}
    - {name: max_short_loss, inputs: {sell_qty: 300, sell_price: 90, mark: 140}, expected: {q: -100, avg_open: 90, realized: -3000, unrealized: -5000, total: -8000, trade_flow: 6000, marked_value: -14000}, tolerance: 0.000001}
    - {name: max_short_gain, inputs: {sell_qty: 300, sell_price: 130, mark: 80}, expected: {q: -100, avg_open: 130, realized: 5000, unrealized: 5000, total: 10000, trade_flow: 18000, marked_value: -8000}, tolerance: 0.000001}
  invariants:
    - "closed+opened_short=sell_qty; q=bought-sell_qty; q<0 implica opened_short=abs(q)."
    - "total=realized+unrealized=trade_flow+marked_value em todo cenário; posição zerada implica unrealized=0, marked_value=0 e avg_open=null."
    - "Se sell_qty=0, nenhuma venda registrada, realized=0, sale_flow=0; modificar sell_price não altera resultados financeiros."
    - "Uma alteração de mark não altera posição, preço médio, fluxos ou realizado; altera total em q vezes a variação de mark."
    - "Se q<0, o novo preço médio é sell_price; se q>0, é 105."
  interactions:
    - "Validar especialmente sell_qty=0, 200 e 250; não adicionar negócio fictício de quantidade zero, não permitir divisão por zero e não carregar custo médio do long para o short."
    - "Se mark muda com posição flat, métricas de resultado não mudam; preço médio continua não aplicável."
    - "O extrato e as duas contas de reconciliação usam exatamente os mesmos dados e sinais. Restaurar retorna ao cenário parcial padrão."
```

Uma mesa também precisa contabilizar corretagem, taxas de negociação, receitas ou pagamentos de proventos e custos de financiamento, quando aplicáveis. Se o exemplo inicial totalizasse R$ 20 em custos de negociação, seu P&L líquido desses custos seria R$ 2.480 em vez de R$ 2.500. A convenção escolhida define se esses custos são incorporados aos preços de abertura/fechamento ou apresentados separadamente; não podem ser contabilizados duas vezes.

## 6. Exposição — Quanto o próximo movimento pode afetar o resultado?

O **risco de mercado** decorre da possibilidade de perdas em razão de mudanças nos preços e em outros fatores de mercado. Para a posição em ações apresentada até aqui, a variação de P&L diante de uma mudança de preço é simples: $\Delta\mathrm{P\&L}=q\Delta P$, se a quantidade não mudar.

Se uma mesa está comprada em 1.000 ações a uma marcação de R$ 100:

- Sua exposição financeira corrente é R$ 100.000.
- Um movimento de −R$ 1 por ação gera −R$ 1.000 de P&L adicional.
- Um movimento de −1% no preço gera −R$ 1.000 de P&L adicional.

A mesma queda de 1% pode representar R$ 10 ou R$ 10 milhões de perda, dependendo da exposição. Por isso, saber que uma ação "caiu 1%" não é suficiente para saber o que aconteceu com uma mesa.

A exposição financeira (por vezes chamada de valor nocional, conforme o instrumento) não equivale ao capital próprio ou à margem depositada. Um ativo financiado ou uma obrigação de compra/venda pode gerar exposição sem que todo o valor correspondente tenha sido pago inicialmente. Voltaremos a essa diferença ao estudar margem e derivativos.

### Exposição líquida e bruta

Quando há vários instrumentos, todos os valores precisam ser expressos na mesma moeda e no mesmo instante de referência antes de serem somados. Para as posições simples em ações desta aula:

$$
V_{\text{líquida}}=\sum_i q_iP_i,\qquad
V_{\text{bruta}}=\sum_i |q_iP_i|
$$

Em que $q_i$ é a quantidade com sinal e $P_i$ é o preço de marcação de cada ação $i$.

Considere uma carteira hipotética com +1.000 ações A e −1.000 ações B, ambas inicialmente cotadas a R$ 100. A exposição líquida é zero; a bruta é R$ 200.000.

O objetivo de compensar parte do risco de uma posição com outra é chamado de **hedge**. Um exemplo seria reduzir o efeito de um movimento comum a duas ações, tomando posições com sinais opostos. Mas a compensação depende de como os instrumentos reagem ao mercado; não basta cancelar seus valores financeiros.

| Cenário | P&L de A | P&L de B | P&L da carteira |
|---|---:|---:|---:|
| A e B caem 5% | −R$ 5.000 | +R$ 5.000 | R$ 0 |
| A sobe 5%, B sobe 2% | +R$ 5.000 | −R$ 2.000 | +R$ 3.000 |
| A cai 5%, B sobe 5% | −R$ 5.000 | −R$ 5.000 | −R$ 10.000 |

As duas pernas só se compensam perfeitamente, nesse exemplo de valores iguais, para variações percentuais iguais. A exposição líquida a um choque percentual comum pode ser zero, enquanto o risco relativo entre os ativos permanece.

```aqf-widget
schema_version: "1.0"
id: gross-net-exposure
type: scenario-analysis
title: "Exposição líquida zero não significa risco zero"
learning_objective: "Demonstrar a diferença entre cancelar exposição financeira líquida e eliminar risco de mercado em posições distintas."
instruction: "Altere a quantidade vendida da ação B e os movimentos percentuais de A e B. Compare as exposições antes do choque, a contribuição de cada ação e o resultado de um movimento comum ou divergente."
data:
  kind: hypothetical
  price_A_BRL: 100
  price_B_BRL: 100
  qty_A: 1000
assumptions:
  - "Duas ações distintas e fictícias, preços de referência inicialmente iguais a R$ 100; long A fixo em 1.000 ações. Short B com empréstimo disponível, tamanho variável."
  - "Choques simultâneos em relação aos preços iniciais, sem rebalanceamento, custos, proventos ou fluxos cambiais. Cenários são alternativas independentes, não uma série histórica nem estimativas de probabilidade."
  - "Exposições exibidas são anteriores aos choques. P&L é a variação de valor a partir dessa referência, não resultado desde a abertura histórica das posições."
inputs:
  - {id: short_B, label: "Quantidade vendida de B", type: slider, unit: "ações (módulo)", min: 0, max: 1500, step: 100, default: 1000}
  - {id: r_A, label: "Movimento de preço de A", type: slider, unit: "%", min: -10, max: 10, step: 1, default: 5}
  - {id: r_B, label: "Movimento de preço de B", type: slider, unit: "%", min: -10, max: 10, step: 1, default: 2}
model:
  definitions:
    - {symbol: short_B, unit: "ações", meaning: "Tamanho do short de B em módulo"}
    - {symbol: r_A, unit: "%", meaning: "Choque percentual de A, não taxa decimal"}
    - {symbol: r_B, unit: "%", meaning: "Choque percentual de B, não taxa decimal"}
    - {symbol: q_A, unit: "ações", meaning: "Quantidade com sinal de A"}
    - {symbol: q_B, unit: "ações", meaning: "Quantidade com sinal de B"}
    - {symbol: p_A, unit: "BRL/ação", meaning: "Preço inicial de A"}
    - {symbol: p_B, unit: "BRL/ação", meaning: "Preço inicial de B"}
    - {symbol: exp_A, unit: "BRL", meaning: "Exposição inicial de A"}
    - {symbol: exp_B, unit: "BRL", meaning: "Exposição inicial de B"}
    - {symbol: net, unit: "BRL", meaning: "Exposição líquida anterior ao choque"}
    - {symbol: gross, unit: "BRL", meaning: "Exposição bruta anterior ao choque"}
    - {symbol: post_A, unit: "BRL/ação", meaning: "Preço de A após choque"}
    - {symbol: post_B, unit: "BRL/ação", meaning: "Preço de B após choque"}
    - {symbol: pnl_A, unit: "BRL", meaning: "P&L do choque da posição comprada A"}
    - {symbol: pnl_B, unit: "BRL", meaning: "P&L do choque da posição vendida B"}
    - {symbol: total, unit: "BRL", meaning: "P&L agregado do choque"}
    - {symbol: common_one, unit: "BRL", meaning: "P&L de um cenário alternativo em que ambos sobem exatamente 1% em relação ao preço inicial"}
  expressions:
    - {target: q_A, formula: "1000"}
    - {target: q_B, formula: "-short_B"}
    - {target: p_A, formula: "100"}
    - {target: p_B, formula: "100"}
    - {target: exp_A, formula: "q_A*p_A"}
    - {target: exp_B, formula: "q_B*p_B"}
    - {target: net, formula: "exp_A+exp_B"}
    - {target: gross, formula: "abs(exp_A)+abs(exp_B)"}
    - {target: post_A, formula: "p_A*(1+r_A/100)"}
    - {target: post_B, formula: "p_B*(1+r_B/100)"}
    - {target: pnl_A, formula: "exp_A*r_A/100"}
    - {target: pnl_B, formula: "exp_B*r_B/100"}
    - {target: total, formula: "pnl_A+pnl_B"}
    - {target: common_one, formula: "net*0.01"}
visualization:
  kind: exposure-scenario
  layout: "Dois painéis comparáveis lado a lado no desktop e empilhados no mobile. Painel anterior ao choque: barras divergentes exp_A e exp_B em BRL com baseline zero e escala fixa de -150000 a +150000, rótulos long A e short B. Mostrar quantidades e preços iniciais; métricas separadas de exposição líquida e bruta, sem misturar módulo e sinal. Painel após choque: tabela com preço anterior, variação percentual e preço final de cada ação; gráfico de barras divergentes para pnl_A, pnl_B e total em escala comum fixa de -25000 a +25000 BRL com baseline zero. Destacar barra do total como agregado, não terceira posição. Valores positivos e negativos com sinais; zero como zero, sem altura fictícia. Cores de exposição não indicam lucro/perda. Rótulo para common_one distingue cenário alternativo de +1% em ambos do choque selecionado."
  interpretation: "Se net=0, indicar 'Compensação exata para choques percentuais iguais, dadas estas posições' e não 'sem risco'. Se total=0, rotular 'P&L zero neste cenário'; a exposição bruta permanece visível."
outputs:
  - {id: exposure-a, variable: exp_A, label: "Exposição inicial A", unit: "BRL", decimals: 2}
  - {id: exposure-b, variable: exp_B, label: "Exposição inicial B", unit: "BRL", decimals: 2}
  - {id: net, variable: net, label: "Exposição líquida inicial", unit: "BRL", decimals: 2, emphasis: true}
  - {id: gross, variable: gross, label: "Exposição bruta inicial", unit: "BRL", decimals: 2}
  - {id: price-a, variable: post_A, label: "Preço A após choque", unit: "BRL/ação", decimals: 2}
  - {id: price-b, variable: post_B, label: "Preço B após choque", unit: "BRL/ação", decimals: 2}
  - {id: pnl-a, variable: pnl_A, label: "P&L do choque A", unit: "BRL", decimals: 2}
  - {id: pnl-b, variable: pnl_B, label: "P&L do choque B", unit: "BRL", decimals: 2}
  - {id: total, variable: total, label: "P&L total do cenário", unit: "BRL", decimals: 2, emphasis: true}
  - {id: common-one, variable: common_one, label: "P&L alternativo: alta conjunta de 1%", unit: "BRL", decimals: 2}
behavior:
  update: "Recalcular a partir dos preços iniciais fixos e dos controles válidos a cada mudança. r_A, r_B não alteram exp_A, exp_B, net, gross nem common_one; esses valores são anteriores aos choques. Mudar short_B altera exposição B, bruta, líquida, P&L B e total, mas nunca a posição A. short_B=0 equivale a posição B flat. Não adicionar choques sucessivamente nem usar retorno do ativo como retorno sobre capital da carteira. Casas decimais somente na apresentação."
  reset: true
  invalid_input: "short_B deve ser múltiplo de 100 entre 0 e 1500; retornos percentuais inteiros no intervalo -10 a 10. Mostrar erro para entrada inválida e preservar último estado válido. Não confundir porcentagem digitada com número decimal."
  persistence: false
experiments:
  - action: "Com 1.000 ações B vendidas, coloque r_A=-5 e r_B=-5."
    question: "Por que o P&L fica zero embora ambas as posições tenham variado?"
    expected_insight: "−R$ 5.000 em A e +R$ 5.000 em B se cancelam. A exposição líquida ao choque percentual comum é zero."
  - action: "Mantendo a quantidade de B, coloque r_A=-5 e r_B=5."
    question: "O que mudou na exposição líquida inicial? E no P&L?"
    expected_insight: "A exposição líquida continua zero, mas as duas pernas perdem R$ 5.000 cada, total −R$ 10.000. A exposição bruta mostra que existem posições materiais."
  - action: "Defina B=500 ações e r_A=r_B=-5."
    question: "A proteção contra o movimento comum é completa?"
    expected_insight: "Não. Exposição líquida +R$ 50.000; perda de R$ 2.500 no choque. Exposição bruta R$ 150.000."
  - action: "Defina B=0 e altere apenas r_B."
    question: "O retorno de B influencia a carteira?"
    expected_insight: "Não há posição B. O resultado depende apenas de A, embora o preço de B possa continuar sendo exibido."
fallback:
  description: "A long de 1.000 a R$ 100 e B short de 1.000 a R$ 100. Exposição líquida inicial R$ 0 e bruta R$ 200.000. Com A subindo 5% e B subindo 2%, A vale R$ 105 e B R$ 102. P&L do choque em A +R$ 5.000, em B −R$ 2.000, carteira +R$ 3.000. Alta conjunta de 1% seria compensada exatamente. Com A caindo 5% e B subindo 5%, carteira perderia R$ 10.000, apesar de exposição líquida zero."
  default_inputs: {short_B: 1000, r_A: 5, r_B: 2}
  default_outputs: {q_A: 1000, q_B: -1000, exp_A: 100000, exp_B: -100000, net: 0, gross: 200000, post_A: 105, post_B: 102, pnl_A: 5000, pnl_B: -2000, total: 3000, common_one: 0}
  alternative_text: "A exposição bruta é soma de magnitudes. A líquida é soma com sinais. Choques de preço diferentes geram P&L mesmo quando o valor financeiro líquido inicial é zero."
validation:
  numerical_cases:
    - {name: baseline, inputs: {short_B: 1000, r_A: 5, r_B: 2}, expected: {exp_A: 100000, exp_B: -100000, net: 0, gross: 200000, post_A: 105, post_B: 102, pnl_A: 5000, pnl_B: -2000, total: 3000, common_one: 0}, tolerance: 0.000001}
    - {name: parallel_down, inputs: {short_B: 1000, r_A: -5, r_B: -5}, expected: {net: 0, gross: 200000, pnl_A: -5000, pnl_B: 5000, total: 0}, tolerance: 0.000001}
    - {name: divergence, inputs: {short_B: 1000, r_A: -5, r_B: 5}, expected: {net: 0, gross: 200000, pnl_A: -5000, pnl_B: -5000, total: -10000}, tolerance: 0.000001}
    - {name: partial_hedge, inputs: {short_B: 500, r_A: -5, r_B: -5}, expected: {q_B: -500, net: 50000, gross: 150000, pnl_A: -5000, pnl_B: 2500, total: -2500, common_one: 500}, tolerance: 0.000001}
    - {name: no_short, inputs: {short_B: 0, r_A: 3, r_B: 10}, expected: {q_B: 0, exp_B: 0, net: 100000, gross: 100000, pnl_A: 3000, pnl_B: 0, total: 3000, common_one: 1000}, tolerance: 0.000001}
    - {name: max_divergent_loss, inputs: {short_B: 1500, r_A: -10, r_B: 10}, expected: {net: -50000, gross: 250000, post_A: 90, post_B: 110, pnl_A: -10000, pnl_B: -15000, total: -25000, common_one: -500}, tolerance: 0.000001}
    - {name: max_divergent_gain, inputs: {short_B: 1500, r_A: 10, r_B: -10}, expected: {net: -50000, gross: 250000, pnl_A: 10000, pnl_B: 15000, total: 25000}, tolerance: 0.000001}
    - {name: net_short_common_up, inputs: {short_B: 1500, r_A: 4, r_B: 4}, expected: {net: -50000, gross: 250000, total: -2000, common_one: -500}, tolerance: 0.000001}
  invariants:
    - "gross>=abs(net); total=pnl_A+pnl_B=q_A*(post_A-p_A)+q_B*(post_B-p_B)."
    - "Se r_A=r_B=r, total=net*r/100; se também net=0, total=0 em todo choque comum do domínio."
    - "short_B=0 implica exp_B=0 e pnl_B=0 para qualquer r_B. Zero choque em ambas implica total=0."
    - "Exposições iniciais e common_one são independentes dos choques selecionados. Nenhum total ultrapassa os limites fixos de -25000 a 25000 BRL."
  interactions:
    - "Alterar cada controle separadamente; não recalcular net com post_A ou post_B. Os valores são pré-choque."
    - "Mostrar resultados e sinais das pernas e do total; evitar confundir queda de preço com P&L negativo de short."
    - "Restaurar retorna a B=1000, A=+5% e B=+2%. Permitir leitura dos valores sem depender de cor ou hover."
```

A exposição bruta é uma medida de escala, não uma estimativa de perda máxima nem uma medida completa do risco. Dois ativos podem ter sensibilidades diferentes a juros, notícias ou outros fatores. Mesmo que historicamente se movam juntos, essa relação pode mudar. A análise de cenários (*stress testing*, quando se exploram choques adversos) explicita quais movimentos de preços estão sendo testados; não diz, por si só, quão prováveis são.

> **Key Takeaway** — P&L mede o que aconteceu segundo um período e uma metodologia. Risco mede o que ainda pode acontecer. Uma posição com P&L zero hoje pode perder muito amanhã.

### Nem todo risco é risco de preço

Uma posição pode apresentar outras fontes de perda além de oscilações de mercado: dificuldade de negociar a quantidade necessária (liquidez), incapacidade de uma contraparte honrar uma obrigação (crédito), erros de sistemas ou processos (operacional), e dificuldade de conseguir recursos para compromissos financeiros (liquidez de funding).

Esses riscos interagem. Um ativo pode ter uma marcação aparentemente estável, mas não ter compradores suficientes quando for necessário vendê-lo. Uma contraparte pode deixar de honrar uma operação precisamente quando a posição ganhou valor. O acompanhamento de posições e cenários é uma peça da gestão de risco, não a única.

## 7. Aplicação — Como uma mesa acompanha o resultado do dia?

Uma mesa precisa responder em tempo real: quantas ações tem, quanto ganhou no dia e qual o efeito de uma variação adicional de preço.

Imagine o seguinte dia, sem taxas ou proventos:

- Posição na abertura: +100 ações, marcadas a R$ 100 no fechamento anterior.
- Durante o dia: compra adicional de 50 ações a R$ 102.
- Última marcação: R$ 106.

O P&L do dia inclui dois componentes. As 100 ações carregadas ganham $100(106-100)=\text{R\$ }600$. As 50 adquiridas hoje ganham $50(106-102)=\text{R\$ }200$. Total: +R$ 800.

Também podemos reconciliar pelo valor de mercado: começamos com R$ 10.000 em posição, pagamos R$ 5.100 durante o dia e terminamos com R$ 15.900 em ações. R$ 15.900 − R$ 10.000 − R$ 5.100 = +R$ 800.

Não importa aqui se a posição já existente foi aberta meses antes a R$ 70 ou R$ 110. O resultado **do dia** usa a marcação inicial do dia como referência. Já o resultado acumulado desde a abertura usa a convenção de custo da posição. São perguntas diferentes.

Para uma auditoria intradiária simples de um instrumento:

$$
\mathrm{P\&L}_{\text{dia}}=q_0(P_t-P_{\text{ref}})+\sum_j \Delta q_j(P_t-P_j)-C
$$

- $q_0$ é a posição no início do período; $P_{\text{ref}}$ é seu preço de referência inicial.
- $\Delta q_j$ é a quantidade com sinal de cada negócio do dia (compra positiva, venda negativa) e $P_j$ é seu preço de execução.
- $P_t$ é a marcação atual e $C$ são os custos de transação do período, em reais, tratados separadamente. Outros fluxos econômicos, se houver, precisam entrar na reconciliação.

Essa identidade evita confundir o valor bruto negociado com o resultado. Uma venda ao preço de marcação, supondo mark constante, não gera ganho adicional de preço naquele instante: reduz o estoque e realiza a parcela correspondente a partir do custo atribuído. O P&L total não dá um salto apenas por mudar sua classificação de realizado ou não realizado. Custos ou diferença entre preço de execução e mark, por outro lado, afetam o total.

> **Quant Perspective** — Um sistema de posições precisa combinar o registro de execuções (instrumento, lado, quantidade, preço, identificador e instante) com preços de marcação e custos. Um fill duplicado pode dobrar uma exposição indevidamente; um fill ausente pode fazer uma posição parecer zerada; uma cotação desatualizada pode distorcer o P&L. O resultado deve ser reconciliável a partir dos eventos, com tratamento de correções, identificação inequívoca de negócios, moeda e referência temporal.

Esse é um exemplo de como conhecimento de mercado, matemática e desenvolvimento de software se encontram: o cálculo é simples; garantir que a informação que entra nele represente corretamente a realidade é parte central do problema.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "Vendi R$ 50 mil; ganhei R$ 50 mil." | A venda gera um fluxo financeiro. O resultado depende do custo da posição fechada ou da obrigação criada. |
| "O preço de tela garante quanto posso receber ao zerar." | A marcação tem uma referência; a saída efetiva depende das ofertas, quantidade, spread e custos. |
| "P&L realizado é saldo disponível." | É uma classificação de resultado; recebimento, liquidação, garantias e caixa livre são conceitos distintos. |
| "Exposição líquida zero significa que não existe risco." | Posições diferentes podem variar de maneiras diferentes. Avalie as exposições individuais e cenários. |
| "Estou com lucro, então minha posição é segura." | Resultado passado e exposição futura são coisas diferentes. |
| "Fiz uma ordem de compra, portanto já tenho a posição." | A posição negociada muda com os negócios executados; ordens pendentes podem representar exposição potencial adicional. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Use a convenção de compras positivas e vendas negativas, custo médio móvel quando indicado e valores em reais. Desconsidere taxas, proventos e juros, exceto quando explicitados."
questions:
  - id: position-after-fills
    type: numeric
    learning_objective: "Atualizar posição apenas por execuções, com sinais corretos."
    prompt: "Você começa comprado em 150 ações. Envia uma ordem de venda de 200 ações, da qual 100 executam; depois, executa uma compra de 25 ações. Qual é sua posição negociada com sinal?"
    answer:
      expected_value: 75
      unit: "ações"
      tolerance: 0.000001
      explanation: "150 − 100 + 25 = +75 ações. A parte da ordem de venda que não executou não altera a posição atual."
    feedback:
      correct: "Exato. Use as execuções, não as quantidades originalmente solicitadas."
      incorrect: "Some as compras executadas e subtraia apenas as vendas executadas."
  - id: short-result
    type: numeric
    learning_objective: "Calcular P&L de uma posição vendida."
    prompt: "Uma posição short de 300 ações foi aberta a R$ 40 e agora é marcada a R$ 43. Qual é seu P&L bruto de preço, com sinal, em reais?"
    answer:
      expected_value: -900
      unit: "BRL"
      tolerance: 0.000001
      explanation: "q = −300. P&L = −300 × (43 − 40) = −R$ 900. A alta torna a obrigação de recompra mais cara."
    feedback:
      correct: "Correto. A posição vendida perde quando o preço sobe."
      incorrect: "Aplique a quantidade negativa a uma variação positiva de preço."
  - id: cash-versus-result
    type: single-choice
    learning_objective: "Distinguir fluxo financeiro de resultado em uma venda a descoberto."
    prompt: "Uma mesa vende 100 ações emprestadas a R$ 50 e mantém a posição short, marcada pelo mesmo preço logo depois. Qual descrição está correta, sem custos?"
    options:
      - {id: a, label: "Lucro de R$ 5.000, porque esse é o valor financeiro da venda."}
      - {id: b, label: "Fluxo financeiro de +R$ 5.000, obrigação marcada em −R$ 5.000 e P&L de preço zero."}
      - {id: c, label: "Não existe exposição, porque a mesa não possui ações."}
    answer:
      correct_ids: [b]
      explanation: "O ingresso financeiro tem como contrapartida uma obrigação de devolver ações. A soma do fluxo com o valor marcado é zero antes de qualquer movimento."
    feedback:
      correct: "Isso. O recebimento financeiro não extingue a obrigação de devolver as ações."
      incorrect: "Considere o valor da obrigação econômica além do fluxo inicial."
  - id: realized-and-open
    type: numeric
    learning_objective: "Calcular P&L total após fechamento parcial com custos."
    prompt: "Você comprou 100 ações a R$ 80 e 100 a R$ 90. Vendeu 50 a R$ 95, e o restante é marcado a R$ 82. Considerando custo médio móvel e R$ 20 de taxas acumuladas separadamente, qual é o P&L total líquido de taxas?"
    answer:
      expected_value: 30
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Custo médio = R$ 85. Realizado = 50 × (95 − 85) = +R$ 500. Não realizado = 150 × (82 − 85) = −R$ 450. Total bruto +R$ 50; menos R$ 20 = +R$ 30. Também: fluxo bruto −R$ 12.250 + estoque R$ 12.300 − R$ 20 = R$ 30."
    feedback:
      correct: "Exato. A parte realizada positiva é quase anulada pela perda da posição aberta e pelos custos."
      incorrect: "Separe as 50 ações vendidas das 150 que permanecem abertas; desconte as taxas uma única vez."
  - id: crossing-zero
    type: single-choice
    learning_objective: "Reconhecer a separação entre fechar posição e abrir uma nova de lado oposto."
    prompt: "Uma mesa está comprada em 100 ações a custo médio de R$ 30. Vende 140 a R$ 35. Qual é o estado imediatamente após essa execução, marcada a R$ 35?"
    options:
      - {id: a, label: "Posição −40, preço médio de abertura R$ 30 e P&L realizado +R$ 700."}
      - {id: b, label: "Posição zero; as 40 ações restantes não podem fazer parte da execução."}
      - {id: c, label: "Posição −40, preço médio de abertura R$ 35, P&L realizado +R$ 500, não realizado zero."}
    answer:
      correct_ids: [c]
      explanation: "100 ações encerraram a compra com ganho de R$ 5 por ação. As outras 40 abrem short ao preço efetivo da venda, sob a hipótese de que ele é viável. Na marcação a R$ 35 o novo short ainda não tem resultado de preço."
    feedback:
      correct: "Perfeito. A quantidade que ultrapassa o zero tem uma nova referência de abertura."
      incorrect: "Divida a execução em fechamento das 100 ações e abertura das outras 40 em sentido contrário."
  - id: net-zero-risk
    type: numeric
    learning_objective: "Relacionar exposições com choque divergente de preços."
    prompt: "Uma carteira está long R$ 80.000 em A e short R$ 80.000 em B, a preços iniciais. A cai 4% e B sobe 2%. Sem mudar as posições, qual é o P&L total desse choque, em reais?"
    answer:
      expected_value: -4800
      unit: "BRL"
      tolerance: 0.000001
      explanation: "A: 80.000 × (−0,04) = −R$ 3.200. B: −80.000 × 0,02 = −R$ 1.600. Total −R$ 4.800, embora a exposição líquida inicial seja zero."
    feedback:
      correct: "Correto. A queda prejudica a compra e a alta prejudica a venda."
      incorrect: "Calcule a contribuição de cada posição com seu sinal; não use a exposição líquida para choques diferentes."
  - id: pnl-day
    type: numeric
    learning_objective: "Calcular resultado do dia a partir de posição inicial e negócios posteriores."
    prompt: "Ontem a mesa terminou comprada em 200 ações, marcadas a R$ 50. Hoje vende 80 a R$ 53; a marcação final de hoje é R$ 52. Qual é o P&L bruto do dia em reais?"
    answer:
      expected_value: 480
      unit: "BRL"
      tolerance: 0.000001
      explanation: "200 × (52 − 50) + (−80) × (52 − 53) = 400 + 80 = R$ 480. Equivalentemente: 120 × 52 + 80 × 53 − 200 × 50 = R$ 480."
    feedback:
      correct: "Exato. A venda a um preço superior à marcação final melhora o resultado do dia."
      incorrect: "Use a marcação de ontem para a posição carregada e o preço da venda para a contribuição da operação atual."
  - id: mark-versus-exit
    type: single-choice
    learning_objective: "Distinguir risco de liquidez, referência de marcação e resultado de saída."
    prompt: "Uma posição long grande tem P&L não realizado de R$ 10.000 marcado pelo mid. O book tem pouca profundidade no bid. Qual conclusão é correta?"
    options:
      - {id: a, label: "O P&L de saída pode ser menor que R$ 10.000; a marcação não garante execução integral pelo mid."}
      - {id: b, label: "P&L positivo assegura que a saída será lucrativa por exatamente R$ 10.000."}
      - {id: c, label: "Como usar o mid é uma convenção, o P&L não realizado não tem significado econômico."}
    answer:
      correct_ids: [a]
      explanation: "A posição tem um valor de referência, mas zerá-la pode exigir consumir ofertas piores que o mid. A dimensão econômica do ganho não garante o dinheiro efetivamente obtido."
    feedback:
      correct: "Correto. A liquidez e os preços disponíveis importam na realização do resultado."
      incorrect: "Volte ao conceito de profundidade do book e compare uma avaliação de posição com uma venda efetiva."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito determinístico: 75, -900, b, 30, c, -4800, 480, a. Usar tolerâncias absolutas das respostas numéricas."
  - "Aceitar sinal negativo, vírgula ou ponto decimal inequívoco; não tratar campo vazio como zero. Rótulos de unidade fora dos campos."
  - "Exibir justificativa e feedback depois de cada tentativa; permitir nova tentativa. Não indicar resposta antes da confirmação."
  - "Fallback e impressão incluem problemas e gabarito separados, sem expor solução ao lado do enunciado na primeira leitura."
```

## 10. Key Takeaways

- Posição é quantidade com sinal; exposição é o valor econômico associado; fluxo financeiro é dinheiro negociado a receber ou pagar.
- Long se beneficia de alta do preço e short de queda. O P&L de posições lineares depende do sinal, da quantidade e da mudança do preço.
- A marcação a mercado atualiza o valor de uma posição, sem garantir sua realização naquele preço. Realizado e não realizado devem reconciliar com os fluxos e valores da posição.
- Exposição bruta e líquida informam aspectos diferentes da carteira. Exposição líquida zero não elimina movimentos relativos, risco de liquidez ou outras fontes de risco.
- P&L tem período e convenção de medida; risco diz respeito a movimentos futuros. Dados corretos de execução e marcação são indispensáveis para acompanhar ambos.

Com esta aula, concluímos a Semana 1 — fundamentos de mercado. Você já tem a linguagem necessária para estudar os instrumentos com que uma mesa opera.

**Próxima aula — Classes de ativos e mercado à vista:** vamos explorar as características econômicas e os fluxos de diferentes ativos financeiros.

## 11. Referências

- Investor.gov (SEC). [Stock Purchases and Sales: Long and Short](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/stock-purchases-and-sales-long-and). Referência introdutória para as exposições comprada e vendida e sua mecânica.
- Investor.gov (SEC). [Investor Bulletin: An Introduction to Short Sales](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-51). Riscos econômicos de venda a descoberto e obrigações associadas ao empréstimo, ilustrados no mercado de ações dos EUA.
- B3 Educação. [Empréstimo de Ativos](https://edu.b3.com.br/w/emprestimo-ativos). Exemplo público brasileiro da mecânica de empréstimo e devolução de ativos; não é descrição exaustiva de regras operacionais.
- Interactive Brokers. [Profit and Loss](https://www.ibkrguides.com/traderworkstation/profit-and-loss.htm). Exemplo de convenções de acompanhamento de posição, valor de mercado, P&L diário, realizado e não realizado em plataforma de negociação; a aula trata custos separadamente.
- Interactive Brokers. [Realized & Unrealized Performance Summary in Base](https://www.ibkrguides.com/reportingreference/reportguide/realizedunrealizedperformancesummary_realizedsummary.htm). Referência para a distinção entre marcação de posição aberta, resultado de encerramento e métodos de atribuição de custo (FIFO, custo médio e outros).
- Basel Committee on Banking Supervision, BIS. [Market risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/10/inforce/2023-01-01/published/2020-03-27), MAR10.1–10.4 e MAR10.9–10.10. Definições de risco de mercado e fatores de risco; aqui utilizadas conceitualmente, sem antecipar requisitos regulatórios de capital.

<!-- AUTHOR: Aula 05 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema 1.0. Todos os preços, ativos e cenários são hipotéticos. Convenção interna da aula é custo médio móvel, com taxas separadas quando explicitadas, sem calendário de liquidação nem fluxos adicionais; não é metodologia tributária. Referências consultadas em 28/12/2026. Tempo estimado inclui estudo complementar e mentoria, não leitura contínua do HTML. Fences prescrevem componentes para implementação posterior, sem rede. -->
