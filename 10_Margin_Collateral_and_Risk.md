---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 2
week_title: "Financial Instruments & Derivatives"
lesson_number: 10
lesson_id: "aqf-w02-l10"
title: "Margem, colateral e gestão de risco"
version: "0.1.0"
status: "draft"
guiding_question: "Como uma posição pode estar protegida contra variações de preço e ainda assim não dispor dos recursos necessários para permanecer aberta?"
prerequisites: ["aqf-w01-l03", "aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l07", "aqf-w02-l08", "aqf-w02-l09"]
learning_objectives:
  - "Distinguir exposição, capital aportado, margem requerida, colateral e fluxos de ajuste."
  - "Relacionar alavancagem, P&L, margem inicial, margem de manutenção e chamada de margem."
  - "Calcular o valor elegível de garantias após haircut e reavaliação, reconhecendo o risco de variação das exigências."
  - "Explicar por que um hedge pode reduzir risco de mercado sem eliminar risco de crédito, liquidez e funding."
  - "Identificar os principais controles de risco de uma operação e suas implicações para uma plataforma de negociação."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 25
next_lesson_id: "aqf-w03-l11"
tags: ["margin", "collateral", "leverage", "variation margin", "haircut", "market risk", "liquidity risk"]
---

# Margem, colateral e gestão de risco

## 1. Motivação — Uma posição protegida pode ficar sem dinheiro?

Imagine uma mesa que comprou R$ 1 milhão de um ativo à vista e vendeu um contrato futuro de exposição equivalente. Se ambos os preços subirem 10%, a carteira à vista ganhará aproximadamente R$ 100 mil, enquanto o futuro perderá R$ 100 mil.

Em um modelo de hedge perfeito, o resultado de preço da carteira é zero. Entretanto, o futuro poderá exigir que esses R$ 100 mil sejam pagos em dinheiro como ajuste, antes que o ganho do ativo à vista tenha sido convertido em caixa.

A mesa não necessariamente está perdendo dinheiro no conjunto das posições. Ainda assim, poderá precisar levantar R$ 100 mil naquele dia.

**Uma operação não precisa produzir prejuízo econômico para gerar necessidade de liquidez.** Para entendermos como uma posição permanece aberta, precisamos olhar além do P&L.

Todos os exemplos e parâmetros numéricos desta aula são fictícios. As regras simplificadas dos simuladores não correspondem à metodologia de margem de uma venue específica.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Distinguir exposição, capital aportado, margem requerida, colateral e fluxos de ajuste.
- Relacionar alavancagem, P&L, margem inicial, margem de manutenção e chamada de margem.
- Calcular o valor elegível de garantias após haircut e reavaliação, reconhecendo o risco de variação das exigências.
- Explicar por que um hedge pode reduzir risco de mercado sem eliminar risco de crédito, liquidez e funding.
- Identificar os principais controles de risco de uma operação e suas implicações para uma plataforma de negociação.

**Pré-requisitos principais:** Aulas 03, 04, 05 e 07 a 09.

## 3. Por que existe margem?

Considere dois participantes que negociam um futuro. Nenhum precisa desembolsar imediatamente o valor nocional integral do contrato. Contudo, ambos assumem obrigações cujo valor pode mudar com o mercado. Se um deles perder R$ 10 mil e não tiver como pagar, haverá uma obrigação não cumprida.

A instituição responsável pela compensação, ou a contraparte nos mercados bilaterais, precisa lidar com essa possibilidade. Exigir garantias e atualizar periodicamente a exposição são maneiras de reduzir o risco de perdas causadas pela inadimplência.

**Margem** é uma exigência de cobertura financeira associada ao risco de determinadas operações. **Colateral** (*collateral*) é o dinheiro ou outro ativo elegível apresentado como garantia. Os termos são frequentemente usados de forma próxima, mas distinguir a exigência do recurso que a atende é importante.

Imagine um contrato futuro de exposição de R$ 100 mil, para o qual se exige R$ 10 mil de margem inicial. Um participante deposita R$ 20 mil em dinheiro.

| Grandeza | Valor | O que representa |
|---|---:|---|
| Exposição nocional inicial | R$ 100.000 | Tamanho econômico da posição; base para a sensibilidade de preço neste exemplo linear. |
| Margem inicial requerida | R$ 10.000 | Cobertura mínima para iniciar a operação, segundo a regra adotada. |
| Colateral depositado | R$ 20.000 | Recursos apresentados em garantia. |
| Excedente sobre a exigência inicial | R$ 10.000 | Folga inicial neste modelo; não implica disponibilidade irrestrita para retirada. |

O futuro não é uma compra à vista parcialmente paga com os R$ 20 mil de colateral. Também não correspondem ao máximo que a posição pode perder.

Nos futuros compensados centralmente, a contraparte central (*central counterparty*, CCP) administra o risco de seus participantes e pode utilizar garantias em caso de inadimplência, conforme as regras do mercado. O cliente pode ter relação direta com uma corretora ou membro de compensação, que por sua vez atende às exigências da clearing e pode estabelecer requisitos adicionais. Em derivativos bilaterais, a troca de garantias depende da documentação, das regras aplicáveis e das condições das contrapartes.

### Três conceitos que se relacionam, mas não são a mesma coisa

| Conceito | Pergunta que resolve | Mecanismo |
|---|---|---|
| Margem inicial (*initial margin*, IM) | Que cobertura precisamos para suportar perdas potenciais até controlar ou encerrar uma exposição após uma inadimplência? | Exigência para abrir e sustentar posições, calculada conforme a metodologia aplicável. |
| Margem de manutenção (*maintenance margin*, MM) | Qual é o nível mínimo de recursos que uma conta deve manter sob determinada regra? | Limiar que, se descumprido, pode gerar chamada de margem, restrições ou encerramento. Nem todo mercado usa dois limiares separados. |
| Margem de variação (*variation margin*, VM) / ajuste financeiro de futuros | Qual é a variação de valor que precisa ser coberta ou liquidada agora? | Transferências vinculadas à marcação a mercado; nos futuros, os ajustes realizam financeiramente o P&L ao longo da vida do contrato. |

A margem inicial se relaciona principalmente ao risco de exposição potencial. Os ajustes de futuros ou a margem de variação tratam da exposição corrente; a natureza jurídica e a forma de contabilização diferem entre contratos e mercados. O limiar de manutenção é uma convenção de controle de conta utilizada em algumas estruturas, não uma definição universal de como toda clearing calcula garantias.

> **Intuição** — Uma garantia não elimina a possibilidade de perda. Ela existe porque essa possibilidade continua presente. Em uma situação extrema, a perda pode superar o recurso depositado.

## 4. Alavancagem e chamada de margem

Voltando ao futuro de R$ 100 mil: se a exposição for linear e o preço cair 5% enquanto estivermos comprados, o P&L será de −R$ 5 mil. Com R$ 20 mil de capital inicialmente depositado, isso representa perda de 25% sobre o aporte. Com R$ 10 mil, a mesma perda equivale a 50%.

A alavancagem econômica inicial utilizada nesta comparação é $L_0=N_0/E_0$, em que $N_0$ é o nocional absoluto inicial e $E_0$ é o capital inicialmente dedicado à conta. Essa medida não é a razão entre dívida e patrimônio de uma empresa nem representa necessariamente a alavancagem de toda a carteira de um participante.

Para uma posição linear comprada, de quantidade equivalente $q$ e preço inicial $P_0$, o resultado de preço após um movimento para $P_1$ é $q(P_1-P_0)$. Definindo $d=(P_1-P_0)/P_0$, obtemos, sem custos nem outros fluxos:

$$
\frac{\mathrm{P\&L}}{E_0}=\frac{N_0d}{E_0}=L_0d
$$

Uma maior alavancagem para o mesmo capital amplia tanto ganhos quanto perdas em relação a esse capital. No exemplo comparativo, o nocional é o mesmo; mudar apenas o aporte não muda a perda em reais. O que muda é a capacidade da conta de absorvê-la.

Suponha agora uma corretora fictícia com margem inicial fixa de R$ 10 mil e de manutenção fixa de R$ 7.500 para esse contrato. Quando os recursos líquidos da conta ficam abaixo de R$ 7.500, sua regra exige restauração ao nível de R$ 10 mil. Inicialmente foram depositados R$ 20 mil:

| Momento | Preço do futuro | Ajuste acumulado | Saldo líquido antes de novo aporte | Situação |
|---|---:|---:|---:|---|
| Abertura | R$ 100 | R$ 0 | R$ 20.000 | Acima da margem inicial. |
| Choque de −10% | R$ 90 | −R$ 10.000 | R$ 10.000 | Igual à margem inicial. |
| Choque de −15% | R$ 85 | −R$ 15.000 | R$ 5.000 | Abaixo da manutenção. Reposição exigida de R$ 5.000 para retornar à inicial. |

A *margin call* (chamada de margem) solicita cobertura adicional. No último cenário, faltam R$ 2.500 para alcançar a manutenção, mas a chamada é de R$ 5.000, pois a regra adotada manda retornar à inicial.

Se a regra permitir ou exigir, reduzir a posição também pode reduzir a exigência, mas não elimina as perdas já incorridas. Quando não há recursos suficientes, podem ocorrer bloqueios ou liquidação compulsória — encerramento de posições de modo forçado. Em mercados rápidos, uma ordem de encerramento pode executar por preço pior que o esperado; a perda pode ultrapassar o capital depositado.

```aqf-widget
schema_version: "1.0"
id: margin-call-leverage
type: financial-simulator
title: "Quanto movimento de preço sua margem suporta?"
learning_objective: "Relacionar aporte, alavancagem, resultado de preço e reposição de margem, sem confundir chamada com limite máximo de perda."
instruction: "Mantenha a exposição inicial fixa. Ajuste o aporte e o movimento do preço para observar a folga da conta e a condição de chamada de margem."
data:
  kind: hypothetical
  price_entry_BRL: 100
  equivalent_quantity: 1000
  initial_margin_BRL: 10000
  maintenance_margin_BRL: 7500
assumptions:
  - "Posição futura linear comprada, nocional inicial fixo de R$ 100 mil; quantidade equivalente de 1.000 unidades. Colateral exclusivamente em BRL, sem taxas, funding, rendimentos ou outras posições."
  - "Um único choque desde a abertura, com reconhecimento integral do ajuste acumulado. Exigências fixas de IM R$ 10.000 e MM R$ 7.500, independentemente do preço. A corretora fictícia pede reposição até IM se o saldo ficar estritamente abaixo de MM."
  - "O saldo calculado é teórico antes de aporte, restrição ou encerramento. Mesmo um cenário além do limiar ou com saldo negativo deve ser exibido como estresse, não como trajetória permitida de negociação nem preço garantido de liquidação."
inputs:
  - {id: deposit, label: "Capital depositado na abertura", type: slider, unit: "BRL", min: 10000, max: 50000, step: 5000, default: 20000}
  - {id: shock_pct, label: "Movimento de preço desde a abertura", type: slider, unit: "%", min: -20, max: 20, step: 0.5, default: -15}
model:
  definitions:
    - {symbol: deposit, unit: "BRL", meaning: "Capital inicialmente dedicado à conta"}
    - {symbol: shock_pct, unit: "%", meaning: "Variação percentual sobre o preço inicial"}
    - {symbol: p0, unit: "BRL/unidade", meaning: "Preço inicial"}
    - {symbol: q, unit: "unidades", meaning: "Quantidade equivalente da exposição"}
    - {symbol: n0, unit: "BRL", meaning: "Nocional absoluto inicial"}
    - {symbol: im, unit: "BRL", meaning: "Margem inicial fixa neste modelo"}
    - {symbol: mm, unit: "BRL", meaning: "Margem de manutenção fixa neste modelo"}
    - {symbol: p1, unit: "BRL/unidade", meaning: "Preço após o choque"}
    - {symbol: leverage, unit: "x", meaning: "N0 dividido pelo aporte inicial"}
    - {symbol: pnl, unit: "BRL", meaning: "Ajuste acumulado desde a abertura"}
    - {symbol: roi, unit: "%", meaning: "P&L dividido pelo aporte inicial em percentual, não anualizado"}
    - {symbol: equity, unit: "BRL", meaning: "Saldo líquido teórico da conta após o ajuste e antes de intervenções"}
    - {symbol: buffer_mm, unit: "BRL", meaning: "Distância com sinal até o nível de manutenção"}
    - {symbol: deficit_mm, unit: "BRL", meaning: "Quanto falta para atingir MM, se houver insuficiência"}
    - {symbol: called, unit: "boolean", meaning: "Verdadeiro se equity estritamente abaixo de MM"}
    - {symbol: topup, unit: "BRL", meaning: "Reposição exigida pela regra fictícia, zero sem chamada"}
    - {symbol: boundary_price, unit: "BRL/unidade", meaning: "Preço que deixaria equity exatamente igual à MM sem outras mudanças"}
    - {symbol: boundary_shock, unit: "%", meaning: "Variação a partir da abertura correspondente ao limiar de manutenção"}
  expressions:
    - {target: p0, formula: "100"}
    - {target: q, formula: "1000"}
    - {target: n0, formula: "p0*q"}
    - {target: im, formula: "10000"}
    - {target: mm, formula: "7500"}
    - {target: p1, formula: "p0*(1+shock_pct/100)"}
    - {target: leverage, formula: "n0/deposit"}
    - {target: pnl, formula: "n0*shock_pct/100"}
    - {target: roi, formula: "100*pnl/deposit"}
    - {target: equity, formula: "deposit+pnl"}
    - {target: buffer_mm, formula: "equity-mm"}
    - {target: deficit_mm, formula: "max(0,-buffer_mm)"}
    - {target: called, formula: "equity<mm"}
    - {target: topup, formula: "im-equity if called else 0"}
    - {target: boundary_price, formula: "p0+(mm-deposit)/q"}
    - {target: boundary_shock, formula: "100*(mm-deposit)/n0"}
visualization:
  kind: margin-equity-profile
  layout: "Gráfico principal: eixo X fixo de −45% a +20% de variação do futuro desde a abertura; eixo Y fixo de −R$ 35.000 a R$ 75.000 de saldo teórico. Linha azul E(x)=deposit+n0*x/100, somente cenário contrafactual sem intervenção. Duas linhas horizontais rotuladas IM em R$ 10 mil e MM em R$ 7,5 mil, estilos distinguíveis. Sombrear região abaixo de MM com cor neutra de alerta e rótulo 'abaixo da manutenção'. Marcar limiar de MM (boundary_shock,mm) com linha vertical tracejada; marcador destacado na posição (shock_pct,equity). Eixo X mais amplo que slider para mostrar todos os limiares possíveis (−42,5% a −2,5%). Não incentivar extrapolação do controle. Ao lado ou abaixo, uma reconciliação 'aporte + ajuste = saldo' e cartões alavancagem, P&L, retorno sobre aporte, folga até MM e reposição. Estado textual: se called, 'Chamada no modelo: recompor até a margem inicial'; se equity==mm, 'Exatamente na manutenção; sem chamada nesta regra'; caso contrário 'Acima da manutenção'. Se equity<0, acrescentar alerta de déficit além do capital original, e nunca arredondar saldo negativo a zero. Exibir preço de limiar e deixar explícito que não é previsão de preço de liquidação. Versão mobile empilha componentes, permite leitura de todos os valores."
outputs:
  - {id: exposure, variable: n0, label: "Nocional inicial", unit: "BRL", decimals: 0}
  - {id: leverage, variable: leverage, label: "Alavancagem inicial", unit: "x", decimals: 2}
  - {id: p1, variable: p1, label: "Preço após choque", unit: "BRL/unidade", decimals: 2}
  - {id: pnl, variable: pnl, label: "Ajuste acumulado", unit: "BRL", decimals: 2}
  - {id: roi, variable: roi, label: "P&L sobre aporte", unit: "%", decimals: 2}
  - {id: equity, variable: equity, label: "Saldo teórico pré-intervenção", unit: "BRL", decimals: 2}
  - {id: buffer_mm, variable: buffer_mm, label: "Folga (+) / insuficiência (−) até MM", unit: "BRL", decimals: 2}
  - {id: topup, variable: topup, label: "Reposição até IM se chamada", unit: "BRL", decimals: 2}
  - {id: boundary_price, variable: boundary_price, label: "Preço no limiar de MM", unit: "BRL/unidade", decimals: 2}
  - {id: boundary_shock, variable: boundary_shock, label: "Choque no limiar de MM", unit: "%", decimals: 2}
behavior:
  update: "Recalcular todo o estado com valores não arredondados em cada input. Avaliar chamada pelo saldo bruto; não deduzir nova margem do P&L nem adicionar topup ao saldo teórico. A fórmula condicional é uma operação de seleção: called ? im-equity : 0. O gráfico sempre mostra a mesma conta, sem simular aportes, liquidações ou reversões automáticas. Resultados e mensagem de estado derivados exclusivamente do modelo, com cores e texto independentes do hover. IM, MM e valores monetários sempre visíveis."
  reset: true
  invalid_input: "Não aceitar valor não numérico, fora do domínio ou passo definido; conservar último conjunto válido e mostrar explicação. Nenhuma posição nova quando deposit<IM (fora do domínio útil)."
  persistence: false
experiments:
  - action: "Com aporte de R$ 20 mil, mova o choque de −15% para −12,5% e depois para −13%."
    question: "Qual é a diferença entre estar no limiar e ficar abaixo dele?"
    expected_insight: "Em −12,5%, saldo R$ 7.500, sem chamada. Em −13%, saldo R$ 7.000, a regra pede R$ 3.000 para restaurar IM, não apenas R$ 500 para MM."
  - action: "Fixe choque −5% e compare aporte de R$ 10 mil com R$ 20 mil."
    question: "O resultado absoluto muda?"
    expected_insight: "P&L de −R$ 5 mil nos dois cenários; retorno sobre aporte respectivamente −50% e −25%, e saldos R$ 5 mil e R$ 15 mil."
  - action: "Ajuste aporte R$ 10 mil e choque −20%."
    question: "O capital original é o máximo que pode ser perdido?"
    expected_insight: "Não. P&L −R$ 20 mil e saldo teórico −R$ 10 mil mostram que uma obrigação pode exceder o colateral, se o movimento ocorrer antes de um encerramento efetivo."
fallback:
  description: "No estado padrão, compra futura equivalente a 1.000 unidades a R$ 100, aporte R$ 20.000, IM R$ 10.000, MM R$ 7.500 e choque −15%. P&L −R$ 15.000, saldo R$ 5.000, alavancagem inicial 5x e retorno −75%. Falta R$ 2.500 para MM, mas chamada é de R$ 5.000 para retornar a IM. Preço-limiar R$ 87,50 (−12,5%); estritamente abaixo há chamada neste modelo."
  default_inputs: {deposit: 20000, shock_pct: -15}
  default_outputs: {n0: 100000, p1: 85, leverage: 5, pnl: -15000, roi: -75, equity: 5000, buffer_mm: -2500, deficit_mm: 2500, called: true, topup: 5000, boundary_price: 87.5, boundary_shock: -12.5}
  alternative_text: "A linha de saldo cresce com o preço, cruzando a margem de manutenção em −12,5% no estado padrão. Aporte menor aproxima o limiar e eleva a alavancagem."
validation:
  numerical_cases:
    - {name: baseline, inputs: {deposit: 20000, shock_pct: -15}, expected: {p1: 85, leverage: 5, pnl: -15000, roi: -75, equity: 5000, buffer_mm: -2500, deficit_mm: 2500, called: true, topup: 5000, boundary_price: 87.5, boundary_shock: -12.5}, tolerance: 0.000001}
    - {name: exactly_maintenance, inputs: {deposit: 20000, shock_pct: -12.5}, expected: {pnl: -12500, equity: 7500, buffer_mm: 0, deficit_mm: 0, called: false, topup: 0}, tolerance: 0.000001}
    - {name: just_below, inputs: {deposit: 20000, shock_pct: -13}, expected: {pnl: -13000, equity: 7000, buffer_mm: -500, deficit_mm: 500, called: true, topup: 3000}, tolerance: 0.000001}
    - {name: just_above, inputs: {deposit: 20000, shock_pct: -12}, expected: {pnl: -12000, equity: 8000, buffer_mm: 500, deficit_mm: 0, called: false, topup: 0}, tolerance: 0.000001}
    - {name: gap_beyond_deposit, inputs: {deposit: 10000, shock_pct: -20}, expected: {leverage: 10, pnl: -20000, roi: -200, equity: -10000, buffer_mm: -17500, called: true, topup: 20000, boundary_price: 97.5, boundary_shock: -2.5}, tolerance: 0.000001}
    - {name: high_buffer, inputs: {deposit: 50000, shock_pct: -20}, expected: {leverage: 2, pnl: -20000, roi: -40, equity: 30000, called: false, topup: 0, boundary_price: 57.5, boundary_shock: -42.5}, tolerance: 0.000001}
    - {name: gain, inputs: {deposit: 10000, shock_pct: 20}, expected: {p1: 120, pnl: 20000, roi: 200, equity: 30000, buffer_mm: 22500, called: false, topup: 0}, tolerance: 0.000001}
  invariants:
    - "pnl depende apenas de nocional e choque, não de aporte; equity=deposit+pnl; roi=100*pnl/deposit."
    - "called equivale a shock_pct<boundary_shock; igualdade não aciona chamada. Se called, equity+topup=im e topup>deficit_mm; caso contrário topup=0."
    - "Todos os limiares de manutenção e os marcadores de estado cabem no gráfico; não representar uma perda limitada ao colateral."
  interactions:
    - "Mover aporte desloca a linha verticalmente sem mudar a inclinação; P&L permanece fixo, limiar e alavancagem mudam."
    - "Conferir justo acima, exatamente e abaixo da manutenção; a chamada descontínua deve respeitar a regra, sem arredondamento indevido."
    - "Restaurar volta para R$ 20.000 e −15%. Todos os valores e estados acessíveis via teclado e alternativa tabular."
```

O exemplo separa a dimensão da posição da quantidade de recursos colocados à sua disposição. No mundo real, a exigência não precisa permanecer fixa. Uma mudança no portfólio, na volatilidade ou nas regras de risco pode elevar a margem requerida mesmo sem alteração do saldo da conta.

## 5. Colateral — Nem todo ativo vale o mesmo como garantia

Se uma instituição exigir R$ 40 mil de cobertura, o participante não necessariamente precisa imobilizar R$ 40 mil em dinheiro. Dependendo do mercado, certos títulos ou outros ativos podem ser elegíveis. A entidade que recebe a garantia precisa considerar quanto conseguiria recuperar se tivesse de utilizá-la em um momento adverso.

Por isso, uma garantia com valor de mercado de R$ 40 mil pode ser reconhecida por menos de R$ 40 mil. A redução aplicada ao valor de mercado para fins de cobertura chama-se *haircut* (deságio de garantia). Para um ativo de valor de mercado $V$ e haircut $h$ definido em decimal:

$$
C_{\mathrm{elegível}}=V(1-h)
$$

Neste modelo simples, o desconto é de avaliação, não uma perda contábil automática nem uma taxa paga à contraparte. O título continua valendo seu preço de mercado; sua capacidade de cobrir uma obrigação é que foi reduzida pela regra. Isso não impede que variações posteriores do preço do título gerem perdas econômicas de fato.

Por exemplo, R$ 50 mil de um título aceito com haircut de 20% cobrem R$ 40 mil. Se o título cair 10%, passa a valer R$ 45 mil e, mantendo-se o haircut, a cobertura cai a R$ 36 mil. Faltam R$ 4 mil de garantia elegível para a mesma exigência.

Uma entidade que aceita garantias também avalia liquidez, risco de crédito, volatilidade, moeda e concentração. Se o ativo dado em garantia tende a perder valor justamente quando a obrigação aumenta, a cobertura é menos confiável. Por isso, nem todo ativo é elegível e nem todo o valor aceito individualmente precisa ser reconhecido para uma carteira concentrada.

```aqf-widget
schema_version: "1.0"
id: collateral-haircut-stress
type: financial-simulator
title: "Quanto vale sua garantia depois de um choque?"
learning_objective: "Calcular cobertura reconhecida a partir dos valores de mercado, haircuts e choque de preço, separando valor econômico do ativo e valor de garantia."
instruction: "Combine caixa e títulos. Varie a desvalorização e o haircut do título. Observe se a carteira de garantias ainda cobre a exigência de R$ 40 mil."
data:
  kind: hypothetical
  requirement_BRL: 40000
  cash_haircut_pct: 0
assumptions:
  - "Caixa em BRL reconhecido integralmente e título fictício elegível em BRL, com haircut único aplicado sobre seu valor de mercado. Não há efeitos cambiais, remuneração, outros custos, limites de concentração ou regras de elegibilidade adicionais."
  - "A exigência é fixa em R$ 40.000 de garantia elegível. O choque afeta somente o preço do título; o haircut selecionado se aplica aos dois instantes, permitindo comparar a sensibilidade a preço e ao parâmetro de avaliação separadamente."
  - "A insuficiência é expressa em caixa adicional necessário se fosse reposta apenas por caixa elegível. Não simular venda, execução de garantias ou margem de variação."
inputs:
  - {id: cash, label: "Caixa elegível depositado", type: slider, unit: "BRL", min: 0, max: 20000, step: 5000, default: 5000}
  - {id: bond_value, label: "Valor de mercado inicial do título", type: slider, unit: "BRL", min: 10000, max: 60000, step: 5000, default: 40000}
  - {id: haircut_pct, label: "Haircut do título", type: slider, unit: "%", min: 0, max: 30, step: 5, default: 10}
  - {id: shock_pct, label: "Choque no preço do título", type: slider, unit: "%", min: -20, max: 0, step: 5, default: -10}
model:
  definitions:
    - {symbol: cash, unit: "BRL", meaning: "Caixa reconhecido sem haircut"}
    - {symbol: bond_value, unit: "BRL", meaning: "Valor de mercado do título antes do choque"}
    - {symbol: haircut_pct, unit: "%", meaning: "Desconto sobre valor de mercado para elegibilidade"}
    - {symbol: shock_pct, unit: "%", meaning: "Desvalorização do título relativamente ao estado inicial"}
    - {symbol: req, unit: "BRL", meaning: "Exigência de garantia elegível fixa"}
    - {symbol: h, unit: "decimal", meaning: "Haircut em fração"}
    - {symbol: bond_after, unit: "BRL", meaning: "Valor de mercado do título após choque"}
    - {symbol: bond_pnl, unit: "BRL", meaning: "Variação de valor econômico do título"}
    - {symbol: gross_before, unit: "BRL", meaning: "Valor de mercado total inicial de caixa e título"}
    - {symbol: gross_after, unit: "BRL", meaning: "Valor de mercado total após choque"}
    - {symbol: discount_before, unit: "BRL", meaning: "Desconto de avaliação inicial"}
    - {symbol: discount_after, unit: "BRL", meaning: "Desconto de avaliação após choque"}
    - {symbol: bond_eligible_before, unit: "BRL", meaning: "Parte reconhecida do título inicialmente"}
    - {symbol: bond_eligible_after, unit: "BRL", meaning: "Parte reconhecida do título após choque"}
    - {symbol: eligible_before, unit: "BRL", meaning: "Garantia total reconhecida inicialmente"}
    - {symbol: eligible_after, unit: "BRL", meaning: "Garantia total reconhecida após choque"}
    - {symbol: buffer, unit: "BRL", meaning: "Cobertura após choque menos requisito, com sinal"}
    - {symbol: gap, unit: "BRL", meaning: "Insuficiência de garantia em BRL elegível"}
    - {symbol: coverage_pct, unit: "%", meaning: "Garantia total elegível após choque dividida pela exigência"}
  expressions:
    - {target: req, formula: "40000"}
    - {target: h, formula: "haircut_pct/100"}
    - {target: bond_after, formula: "bond_value*(1+shock_pct/100)"}
    - {target: bond_pnl, formula: "bond_after-bond_value"}
    - {target: gross_before, formula: "cash+bond_value"}
    - {target: gross_after, formula: "cash+bond_after"}
    - {target: discount_before, formula: "bond_value*h"}
    - {target: discount_after, formula: "bond_after*h"}
    - {target: bond_eligible_before, formula: "bond_value-discount_before"}
    - {target: bond_eligible_after, formula: "bond_after-discount_after"}
    - {target: eligible_before, formula: "cash+bond_eligible_before"}
    - {target: eligible_after, formula: "cash+bond_eligible_after"}
    - {target: buffer, formula: "eligible_after-req"}
    - {target: gap, formula: "max(0,-buffer)"}
    - {target: coverage_pct, formula: "100*eligible_after/req"}
visualization:
  kind: collateral-comparison
  layout: "Comparar dois estados lado a lado, antes e depois do choque, em gráfico de barras empilhadas com eixo comum fixo 0 a R$ 80.000. Em cada barra, caixa elegível como base, parcela elegível do título acima e parcela de haircut no topo com hachura/cinza. Limite entre parte reconhecida e parte descontada demarcado com valor elegível; topo rotulado valor de mercado total. Linha horizontal na exigência de R$ 40.000, que se compara exclusivamente à altura elegível, não ao topo bruto. Rotular as parcelas em BRL inclusive quando zero por meio de tabela ou legenda correspondente. Exibir cobertura percentual após choque e excedente ou déficit em BRL, e mostrar também o estado antes do choque: suficiente se eligible_before>=req, insuficiente caso contrário. Rótulo no eixo: 'valor (BRL)'; diferenciar mudança de preço do título (bond_pnl) e haircut de avaliação (discount_after). Estado insuficiente/adequado em texto, não apenas cor. No mobile manter barras comparáveis em mesma escala; tabela com caixa, bruto, desconto, elegível e requisito para ambos os instantes."
outputs:
  - {id: gross_before, variable: gross_before, label: "Valor de mercado inicial total", unit: "BRL", decimals: 2}
  - {id: eligible_before, variable: eligible_before, label: "Garantia elegível inicial", unit: "BRL", decimals: 2}
  - {id: bond_after, variable: bond_after, label: "Valor de mercado do título após choque", unit: "BRL", decimals: 2}
  - {id: bond_pnl, variable: bond_pnl, label: "Variação do valor do título", unit: "BRL", decimals: 2}
  - {id: discount_after, variable: discount_after, label: "Haircut em reais após choque (não é P&L)", unit: "BRL", decimals: 2}
  - {id: gross_after, variable: gross_after, label: "Valor de mercado total após choque", unit: "BRL", decimals: 2}
  - {id: eligible_after, variable: eligible_after, label: "Garantia elegível após choque", unit: "BRL", decimals: 2}
  - {id: coverage, variable: coverage_pct, label: "Cobertura da exigência", unit: "%", decimals: 2}
  - {id: buffer, variable: buffer, label: "Excedente (+) / insuficiência (−)", unit: "BRL", decimals: 2}
  - {id: gap, variable: gap, label: "Caixa adicional para recompor cobertura", unit: "BRL", decimals: 2}
behavior:
  update: "Atualizar os dois estados com o haircut selecionado e aplicar choque somente ao estado posterior. Recalcular todas as grandezas com precisão integral; considerar cobertura suficiente na igualdade. Barras devem mostrar exatamente caixa+parcela elegível+haircut=valor de mercado, sem tratar haircut como perda. A linha de exigência é fixa."
  reset: true
  invalid_input: "Rejeitar números fora do domínio, não finitos ou fora do passo; conservar último estado válido e mostrar mensagem."
  persistence: false
experiments:
  - action: "Use o estado padrão e retire o choque (0%)."
    question: "Como uma garantia inicialmente suficiente se torna insuficiente?"
    expected_insight: "Com choque zero, elegível R$ 41.000. Após −10% de preço, cai a R$ 37.400, embora bruto R$ 41.000 ainda supere a exigência de R$ 40.000."
  - action: "Mantenha caixa R$ 5 mil, título R$ 40 mil e choque zero; compare haircut de 0% e 20%."
    question: "O preço do título mudou? A cobertura mudou?"
    expected_insight: "Valor de mercado total continua R$ 45.000; elegível cai de R$ 45.000 para R$ 37.000 pela regra de avaliação, sem perda de preço."
  - action: "Use caixa zero, título R$ 50 mil, haircut 20% e choque zero; depois choque −10%."
    question: "É suficiente estar exatamente no requisito inicial?"
    expected_insight: "Antes R$ 40.000 de cobertura; depois R$ 36.000. A igualdade inicial não oferece folga para queda do título."
fallback:
  description: "Caixa R$ 5 mil, título de R$ 40 mil, haircut 10%, queda de preço de 10%. Antes: bruto R$ 45 mil, desconto R$ 4 mil, elegível R$ 41 mil. Depois: título R$ 36 mil (perda de preço R$ 4 mil), bruto total R$ 41 mil, desconto R$ 3,6 mil, elegível R$ 37,4 mil. Apesar do bruto superior a R$ 40 mil, são necessários R$ 2,6 mil de colateral elegível adicional. Cobertura 93,5%."
  default_inputs: {cash: 5000, bond_value: 40000, haircut_pct: 10, shock_pct: -10}
  default_outputs: {req: 40000, bond_after: 36000, bond_pnl: -4000, gross_before: 45000, gross_after: 41000, discount_before: 4000, discount_after: 3600, bond_eligible_before: 36000, bond_eligible_after: 32400, eligible_before: 41000, eligible_after: 37400, buffer: -2600, gap: 2600, coverage_pct: 93.5}
  alternative_text: "A altura total das barras mostra o valor de mercado dos ativos; apenas a parte sem hachura é reconhecida como garantia. Após queda do título, a parte reconhecida fica abaixo da exigência."
validation:
  numerical_cases:
    - {name: baseline, inputs: {cash: 5000, bond_value: 40000, haircut_pct: 10, shock_pct: -10}, expected: {bond_after: 36000, bond_pnl: -4000, gross_after: 41000, discount_after: 3600, eligible_before: 41000, eligible_after: 37400, buffer: -2600, gap: 2600, coverage_pct: 93.5}, tolerance: 0.000001}
    - {name: no_shock, inputs: {cash: 5000, bond_value: 40000, haircut_pct: 10, shock_pct: 0}, expected: {gross_before: 45000, gross_after: 45000, eligible_before: 41000, eligible_after: 41000, bond_pnl: 0, buffer: 1000, gap: 0}, tolerance: 0.000001}
    - {name: haircut_without_loss, inputs: {cash: 5000, bond_value: 40000, haircut_pct: 20, shock_pct: 0}, expected: {gross_after: 45000, discount_after: 8000, bond_pnl: 0, eligible_after: 37000, buffer: -3000, gap: 3000}, tolerance: 0.000001}
    - {name: equality, inputs: {cash: 0, bond_value: 50000, haircut_pct: 20, shock_pct: 0}, expected: {eligible_before: 40000, eligible_after: 40000, buffer: 0, gap: 0, coverage_pct: 100}, tolerance: 0.000001}
    - {name: equality_then_shock, inputs: {cash: 0, bond_value: 50000, haircut_pct: 20, shock_pct: -10}, expected: {eligible_before: 40000, eligible_after: 36000, gross_after: 45000, gap: 4000, coverage_pct: 90}, tolerance: 0.000001}
    - {name: highest_coverage, inputs: {cash: 20000, bond_value: 60000, haircut_pct: 0, shock_pct: 0}, expected: {gross_after: 80000, discount_after: 0, eligible_after: 80000, buffer: 40000, gap: 0, coverage_pct: 200}, tolerance: 0.000001}
    - {name: lowest_coverage, inputs: {cash: 0, bond_value: 10000, haircut_pct: 30, shock_pct: -20}, expected: {bond_after: 8000, discount_after: 2400, eligible_before: 7000, eligible_after: 5600, buffer: -34400, gap: 34400, coverage_pct: 14}, tolerance: 0.000001}
  invariants:
    - "gross_before=eligible_before+discount_before; gross_after=eligible_after+discount_after."
    - "eligible_after<=eligible_before e eligible_after<=gross_after; haircut maior reduz a cobertura, mas não altera bond_pnl."
    - "gap=max(0,req-eligible_after); com choque zero os dois estados coincidem. Todos os valores das barras estão entre R$ 0 e R$ 80 mil."
  interactions:
    - "Alterar haircut não muda topo bruto nem P&L do título; alterar choque muda apenas estado posterior."
    - "Cobertura exatamente igual ao requisito é estado suficiente, sem folga. Exibir corretamente os casos sem caixa, sem haircut e sem choque."
    - "Restaurar retorna aos quatro defaults; as partes das barras e texto permanecem legíveis sem hover."
```

### A exigência também pode mudar

Não basta acompanhar ativos em garantia: é preciso acompanhar o lado das exigências. Uma carteira com R$ 15 mil de garantias elegíveis e exigência de R$ 12 mil tem folga de R$ 3 mil. Se a nova margem requerida passar a R$ 20 mil por aumento do risco estimado, haverá insuficiência de R$ 5 mil mesmo que nenhum preço tenha sofrido nova variação.

Em mercados reais, modelos consideram o risco de encerramento da carteira em condições adversas. Por exemplo, a B3 descreve publicamente seu CORE (*Close-Out Risk Evaluation*) como uma metodologia que considera conjuntamente posições, garantias, liquidez e fluxos de caixa. Os percentuais e valores fixos desta aula isolam mecanismos; não reproduzem esse modelo.

O valor de mercado total, a parcela elegível, a margem requerida e o dinheiro disponível para pagar obrigações são informações diferentes. Uma conta pode ter cobertura adequada em títulos, mas precisar de caixa para liquidar um ajuste.

## 6. Hedge perfeito, problema de liquidez real

Na Aula 08, vimos que contratos futuros liquidam financeiramente a variação de preço por meio de ajustes. Na Aula 09, vimos que comprar e financiar um ativo enquanto vendemos seu futuro cria uma combinação de exposições. Agora vamos combinar essas ideias olhando para o dinheiro que precisa estar disponível em cada data.

Imagine uma carteira de 1.000 unidades de um ativo à vista, inteiramente paga, e uma posição vendida em futuro de quantidade equivalente. Ambos os preços partem de R$ 100. Para isolar o efeito financeiro, supomos que se movem juntos, sem diferença de base, taxas ou custos. As posições permanecem constantes, o ativo não é vendido e a margem inicial já foi atendida separadamente.

A mesa tem R$ 10 mil de caixa livre para ajustes. No primeiro dia, ambos os preços sobem a R$ 120. No segundo dia, recuam a R$ 110.

| Momento | Preço spot e futuro | P&L acumulado spot | P&L acumulado futuro | Ajuste do dia (futuro vendido) | Saldo de caixa livre teórico sem novos recursos |
|---|---:|---:|---:|---:|---:|
| Dia 0 | R$ 100 | R$ 0 | R$ 0 | R$ 0 | R$ 10.000 |
| Dia 1 | R$ 120 | +R$ 20.000 | −R$ 20.000 | −R$ 20.000 | −R$ 10.000 |
| Dia 2 | R$ 110 | +R$ 10.000 | −R$ 10.000 | +R$ 10.000 | R$ 0 |

O P&L agregado permanece zero. Mas no dia 1, a mesa não tem caixa suficiente para pagar o ajuste: faltam R$ 10 mil. O aumento de valor da carteira à vista não colocou automaticamente R$ 20 mil na conta bancária.

Se a mesa levantar R$ 10 mil no dia 1, conseguirá cobrir a obrigação teórica e, no dia 2, poderá ter R$ 10 mil de caixa antes de reembolsar a captação, ignorando seus custos. Se não conseguir levantar os recursos no momento necessário, não podemos assumir que as posições continuarão abertas até o dia 2. A sequência de saldos negativos da tabela é apenas um diagnóstico de insuficiência sem intervenção, e não uma conta efetivamente autorizada a ficar no negativo.

O fato de a insuficiência deixar de existir no cenário sem novos recursos após a reversão não ajuda a cumprir a obrigação que já venceu.

```aqf-widget
schema_version: "1.0"
id: hedged-portfolio-liquidity
type: financial-simulator
title: "P&L neutro, caixa sob pressão"
learning_objective: "Calcular fluxos de ajuste ao longo do tempo e reconhecer o pico de necessidade de funding mesmo com hedge perfeito de preço."
instruction: "Varie o choque do primeiro dia, a reversão do segundo dia e o caixa livre inicial. Compare os ganhos e perdas da carteira com o calendário de pagamentos do futuro."
data:
  kind: hypothetical
  price_entry_BRL: 100
  spot_units: 1000
  short_futures_equivalent_units: 1000
  time_labels: ["Dia 0", "Dia 1", "Dia 2"]
assumptions:
  - "Carteira comprada à vista de 1.000 unidades, integralmente paga, e futuro vendido de exposição linear equivalente. Ambos os preços começam em R$ 100 e percorrem exatamente a mesma trajetória. Sem variação de base, taxas, funding, receitas ou custos."
  - "Ajustes do futuro pagos/recebidos diariamente em BRL; margem inicial já financiada em separado e constante. Caixa inicial livre exclusivamente para pagar ajustes. Não há monetização do ganho spot, uso de garantia para pagar ajustes, novos recursos ou redução da posição no cálculo de saldo-base."
  - "No segundo dia o preço retorna uma fração definida do movimento inicial; 100% de reversão volta ao preço inicial e 0% mantém o preço do dia 1. Saldo negativo significa pagamento não coberto pelo caixa inicial e fluxos prévios; é diagnóstico contrafactual, não dívida automaticamente autorizada."
  - "O pico de insuficiência calculado representa o mínimo de recursos adicionais em BRL para cumprir os ajustes nas datas modeladas, sem outras saídas, sem custos e com aporte disponível no instante necessário. Não prevê o risco intradiário nem significa acesso efetivo a financiamento."
inputs:
  - {id: shock_pct, label: "Choque do primeiro dia", type: slider, unit: "%", min: -30, max: 30, step: 5, default: 20}
  - {id: reversal_pct, label: "Reversão do choque no segundo dia", type: slider, unit: "% do movimento do dia 1", min: 0, max: 100, step: 25, default: 50}
  - {id: cash0, label: "Caixa livre inicial para ajustes", type: slider, unit: "BRL", min: 0, max: 30000, step: 5000, default: 10000}
model:
  definitions:
    - {symbol: shock_pct, unit: "%", meaning: "Variação de preço do dia 0 ao dia 1"}
    - {symbol: reversal_pct, unit: "% do movimento", meaning: "Parcela do movimento inicial devolvida do dia 1 ao dia 2"}
    - {symbol: cash0, unit: "BRL", meaning: "Saldo inicial efetivamente livre para ajustes"}
    - {symbol: p0, unit: "BRL/unidade", meaning: "Preço inicial comum"}
    - {symbol: q, unit: "unidades", meaning: "Quantidade equivalente comprada à vista e vendida em futuro"}
    - {symbol: n0, unit: "BRL", meaning: "Valor nocional inicial de cada perna"}
    - {symbol: delta1, unit: "BRL/unidade", meaning: "Movimento de preço desde abertura no dia 1"}
    - {symbol: delta2, unit: "BRL/unidade", meaning: "Movimento de preço desde abertura no dia 2"}
    - {symbol: p1, unit: "BRL/unidade", meaning: "Preço comum no dia 1"}
    - {symbol: p2, unit: "BRL/unidade", meaning: "Preço comum no dia 2"}
    - {symbol: spot1, unit: "BRL", meaning: "P&L de marcação a mercado do ativo spot no dia 1"}
    - {symbol: spot2, unit: "BRL", meaning: "P&L de marcação a mercado do ativo spot no dia 2"}
    - {symbol: fut1, unit: "BRL", meaning: "P&L acumulado do futuro vendido no dia 1"}
    - {symbol: fut2, unit: "BRL", meaning: "P&L acumulado do futuro vendido no dia 2"}
    - {symbol: net1, unit: "BRL", meaning: "P&L acumulado total no dia 1"}
    - {symbol: net2, unit: "BRL", meaning: "P&L acumulado total no dia 2"}
    - {symbol: vm1, unit: "BRL", meaning: "Ajuste financeiro do dia 1: positivo recebimento, negativo pagamento"}
    - {symbol: vm2, unit: "BRL", meaning: "Ajuste financeiro do dia 2: positivo recebimento, negativo pagamento"}
    - {symbol: cash1, unit: "BRL", meaning: "Caixa livre teórico no dia 1 sem novos recursos"}
    - {symbol: cash2, unit: "BRL", meaning: "Caixa livre teórico no dia 2 sem novos recursos"}
    - {symbol: gap1, unit: "BRL", meaning: "Insuficiência acumulada no dia 1 no cenário sem funding adicional"}
    - {symbol: gap2, unit: "BRL", meaning: "Insuficiência acumulada no dia 2 no cenário sem funding adicional"}
    - {symbol: peak_gap, unit: "BRL", meaning: "Maior insuficiência acumulada de caixa durante os dois dias"}
  expressions:
    - {target: p0, formula: "100"}
    - {target: q, formula: "1000"}
    - {target: n0, formula: "q*p0"}
    - {target: delta1, formula: "p0*shock_pct/100"}
    - {target: delta2, formula: "delta1*(1-reversal_pct/100)"}
    - {target: p1, formula: "p0+delta1"}
    - {target: p2, formula: "p0+delta2"}
    - {target: spot1, formula: "q*delta1"}
    - {target: spot2, formula: "q*delta2"}
    - {target: fut1, formula: "-q*delta1"}
    - {target: fut2, formula: "-q*delta2"}
    - {target: net1, formula: "spot1+fut1"}
    - {target: net2, formula: "spot2+fut2"}
    - {target: vm1, formula: "fut1"}
    - {target: vm2, formula: "fut2-fut1"}
    - {target: cash1, formula: "cash0+vm1"}
    - {target: cash2, formula: "cash1+vm2"}
    - {target: gap1, formula: "max(0,-cash1)"}
    - {target: gap2, formula: "max(0,-cash2)"}
    - {target: peak_gap, formula: "max(gap1,gap2)"}
visualization:
  kind: pnl-and-cash-timeline
  layout: "Dois painéis sincronizados com mesmo eixo categórico Dia 0, Dia 1, Dia 2. Painel superior: P&L acumulado, três séries [0,spot1,spot2] azul, [0,fut1,fut2] laranja, [0,net1,net2] traço escuro espesso com marcadores e rótulo explícito 'P&L total'; eixo Y comum −R$ 30.000 a +R$ 30.000. Painel inferior: barras de caixa livre teórico [cash0,cash1,cash2] em escala −R$ 30.000 a +R$ 60.000, linha zero claramente marcada; barras negativas em cor semântica de insuficiência com rótulos 'não coberto' (não saldo autorizado). Não sobrepor as séries de caixa e P&L, pois são conceitos distintos. Indicar com rótulos o ajuste do dia 1 (vm1, recebimento ou pagamento) e do dia 2 (vm2), nunca usar valor acumulado fut2 como ajuste do segundo dia. Destacar peak_gap em cartão como 'Pico de recursos adicionais necessários' e net2 como 'P&L agregado ao fim do dia 2'. Mostrar tabela dos três dias com preço, P&L spot acumulado, P&L futuro acumulado, P&L líquido, ajuste do dia, saldo-base de caixa e insuficiência; dia 0 P&L/ajuste/gap=0. Se algum gap>0, texto: 'Sem recursos adicionais na data, a continuidade da trajetória não está assegurada.' Linhas/graus de cor distinguíveis por legenda/rótulo. Desktop dois painéis empilhados com eixos alinhados, mobile empilha controles e painéis e tabela legível; oferecer valores sem depender de hover."
outputs:
  - {id: p1, variable: p1, label: "Preço dia 1", unit: "BRL/unidade", decimals: 2}
  - {id: p2, variable: p2, label: "Preço dia 2", unit: "BRL/unidade", decimals: 2}
  - {id: vm1, variable: vm1, label: "Ajuste do futuro — dia 1", unit: "BRL", decimals: 2}
  - {id: vm2, variable: vm2, label: "Ajuste do futuro — dia 2", unit: "BRL", decimals: 2}
  - {id: cash1, variable: cash1, label: "Saldo-base de caixa — dia 1", unit: "BRL", decimals: 2}
  - {id: cash2, variable: cash2, label: "Saldo-base de caixa — dia 2", unit: "BRL", decimals: 2}
  - {id: peak_gap, variable: peak_gap, label: "Pico de recursos adicionais necessários", unit: "BRL", decimals: 2}
  - {id: net2, variable: net2, label: "P&L total acumulado — dia 2", unit: "BRL", decimals: 2}
behavior:
  update: "Recalcular modelo integralmente e atualizar gráficos, tabela, métricas e avisos a cada input. Não inserir automaticamente empréstimo ou reduzir posição quando cash fica negativo. Saldo-base e gap permanecem calculados sem funding adicional; peak_gap é máximo das insuficiências, não sua soma. Diferenciar valores zero de ausentes, não formatar zero com sinal negativo. Mostrar mensagem de suficiência apenas dentro das hipóteses do modelo. Usar escala fixa em ambos os painéis e precisão monetária somente para exibição."
  reset: true
  invalid_input: "Rejeitar dados inválidos ou fora de domínio/passo; preservar último conjunto válido com diagnóstico."
  persistence: false
experiments:
  - action: "Use caixa de R$ 10 mil, choque +20% e reversão de 100%."
    question: "Se a carteira e o saldo-base de caixa retornam às condições iniciais no segundo dia, por que ainda houve risco?"
    expected_insight: "P&L de ambas as pernas volta a zero e cash2 a R$ 10 mil; no dia 1, ajuste de −R$ 20 mil exige R$ 10 mil adicionais. O pico não desaparece por causa da reversão posterior."
  - action: "Com choque +20% e reversão 50%, eleve caixa inicial de R$ 10 mil para R$ 20 mil."
    question: "Qual grandeza muda: a proteção a preço ou a capacidade de honrar o ajuste?"
    expected_insight: "P&L e ajustes das pernas não mudam; o pico de insuficiência passa de R$ 10 mil a zero. O saldo-base no dia 1 é exatamente zero."
  - action: "Troque o choque para −20%, mantendo caixa R$ 10 mil e reversão 50%."
    question: "Por que a direção do movimento importa para o caixa quando o hedge é neutro?"
    expected_insight: "O futuro vendido recebe R$ 20 mil no dia 1 e paga R$ 10 mil no dia 2. A perda spot não exige pagamento adicional neste modelo. Caixa-base R$ 30 mil e R$ 20 mil, sem insuficiência."
fallback:
  description: "Abertura spot e futuro R$ 100; 1.000 unidades spot e 1.000 vendidas em futuro; caixa livre R$ 10 mil. Dia 1, preço R$ 120: spot +R$ 20 mil, futuro −R$ 20 mil, P&L total zero, ajuste −R$ 20 mil, caixa-base −R$ 10 mil. Dia 2, preço R$ 110: spot +R$ 10 mil, futuro −R$ 10 mil acumulados, P&L total zero, ajuste do dia +R$ 10 mil, caixa-base R$ 0. Mesmo assim houve insuficiência de R$ 10 mil no dia 1; sem funding/alternativa não se garante a continuidade."
  default_inputs: {shock_pct: 20, reversal_pct: 50, cash0: 10000}
  default_outputs: {p0: 100, n0: 100000, delta1: 20, delta2: 10, p1: 120, p2: 110, spot1: 20000, spot2: 10000, fut1: -20000, fut2: -10000, net1: 0, net2: 0, vm1: -20000, vm2: 10000, cash1: -10000, cash2: 0, gap1: 10000, gap2: 0, peak_gap: 10000}
  alternative_text: "As linhas de P&L spot e futuro são simétricas em torno de zero. A série de caixa cai abaixo de zero no dia 1 e retorna a zero no dia 2 no estado padrão; o pico de insuficiência é R$ 10 mil."
validation:
  numerical_cases:
    - {name: baseline, inputs: {shock_pct: 20, reversal_pct: 50, cash0: 10000}, expected: {p1: 120, p2: 110, spot1: 20000, spot2: 10000, fut1: -20000, fut2: -10000, net1: 0, net2: 0, vm1: -20000, vm2: 10000, cash1: -10000, cash2: 0, gap1: 10000, gap2: 0, peak_gap: 10000}, tolerance: 0.000001}
    - {name: full_reversal, inputs: {shock_pct: 20, reversal_pct: 100, cash0: 10000}, expected: {p2: 100, spot2: 0, fut2: 0, net2: 0, vm1: -20000, vm2: 20000, cash1: -10000, cash2: 10000, peak_gap: 10000}, tolerance: 0.000001}
    - {name: exactly_enough_buffer, inputs: {shock_pct: 20, reversal_pct: 50, cash0: 20000}, expected: {vm1: -20000, vm2: 10000, cash1: 0, cash2: 10000, gap1: 0, peak_gap: 0}, tolerance: 0.000001}
    - {name: falling_price, inputs: {shock_pct: -20, reversal_pct: 50, cash0: 10000}, expected: {p1: 80, p2: 90, spot1: -20000, fut1: 20000, vm1: 20000, vm2: -10000, cash1: 30000, cash2: 20000, peak_gap: 0}, tolerance: 0.000001}
    - {name: no_reversal_persistent_gap, inputs: {shock_pct: 30, reversal_pct: 0, cash0: 0}, expected: {p1: 130, p2: 130, vm1: -30000, vm2: 0, cash1: -30000, cash2: -30000, gap1: 30000, gap2: 30000, peak_gap: 30000, net2: 0}, tolerance: 0.000001}
    - {name: no_move, inputs: {shock_pct: 0, reversal_pct: 75, cash0: 0}, expected: {p1: 100, p2: 100, vm1: 0, vm2: 0, net1: 0, net2: 0, cash1: 0, cash2: 0, peak_gap: 0}, tolerance: 0.000001}
    - {name: highest_cash, inputs: {shock_pct: -30, reversal_pct: 0, cash0: 30000}, expected: {p1: 70, p2: 70, vm1: 30000, vm2: 0, cash1: 60000, cash2: 60000, peak_gap: 0, net2: 0}, tolerance: 0.000001}
  invariants:
    - "net1=net2=0; vm1+vm2=fut2; cash2=cash0+fut2; P&L e ajustes independem de caixa inicial."
    - "peak_gap=max(0,-cash1,-cash2), nunca soma de gaps; elevar caixa inicial nunca eleva a insuficiência."
    - "Reversão completa traz preço de volta a p0 e saldo-base de volta a cash0, não remove insuficiência anterior."
    - "P&Ls e caixa-base ficam nas escalas indicadas; não simular continuidade real garantida em caso de gap."
  interactions:
    - "Mover choque para negativo inverte os sinais das pernas e dos ajustes; reversão 0 mantém preço e produz vm2=0; reversão 100 retorna ao estado de preço inicial."
    - "Alterar caixa não muda painéis/valores de P&L nem ajuste; altera apenas caixa, gaps e mensagem de cobertura."
    - "Restaurar retorna +20%, 50%, R$ 10 mil. Gráficos e tabela compartilham estado, rótulos monetários e avisos."
```

O caso demonstra uma dimensão importante do risco de funding: não é suficiente que uma carteira seja economicamente equilibrada. É preciso que os seus fluxos possam ser pagos no calendário e na moeda exigidos. Em uma carteira real, diferenças de base, liquidez e preços de marcação também impedem que o hedge seja exatamente perfeito.

## 7. Como gerenciar essas exposições na prática?

As situações anteriores permitem separar alguns tipos de risco que convivem em uma operação financeira.

| Risco | O que pode dar errado? | Exemplo |
|---|---|---|
| Mercado | Preços ou taxas mudam adversamente. | Uma posição comprada perde valor. |
| Crédito ou contraparte | Uma obrigação não é cumprida. | A contraparte não paga um derivativo que está positivo para a mesa. |
| Liquidez de mercado | Não é possível executar ou encerrar rapidamente, na quantidade e preço esperados. | Uma posição precisa ser liquidada em um livro de ofertas com pouca profundidade. |
| Liquidez de funding | Faltam recursos utilizáveis na data, conta ou moeda necessária. | Um futuro vendido exige pagamento antes de a mesa transformar o ganho spot em caixa. |
| Operacional | Um processo, sistema ou controle falha. | A posição calculada diverge da executada, ou a garantia enviada não é reconhecida a tempo. |

Na Aula 05, aprendemos a medir exposição e P&L. Aqui ampliamos a perspectiva: duas carteiras com risco direcional semelhante podem precisar de quantidades muito diferentes de capital livre e garantias.

### A margem é de uma posição ou de uma carteira?

Considere duas posições de risco de preço idêntico e em direções opostas. Se elas se compensam de maneira confiável e pertencem ao mesmo conjunto elegível para compensação de risco, uma metodologia de margem de portfólio pode reconhecer a redução da exposição potencial. Somar a exigência isolada de cada perna pode superestimar a margem requerida nesse caso.

Por outro lado, uma mesa pode manter um futuro comprado em uma venue e um futuro vendido em outra. Ainda que suas exposições econômicas se anulem, cada venue pode exigir suas próprias garantias e ajustes. Um recebimento em uma conta não liquida automaticamente um pagamento em outra.

O mesmo raciocínio distingue *isolated margin* (garantia dedicada a uma posição ou conjunto delimitado de posições) de *cross margin* (compartilhamento do saldo elegível entre posições dentro de um escopo definido), terminologia encontrada, por exemplo, em plataformas de derivativos. O compartilhamento pode aproveitar compensações e folgas, mas também permite que perdas de uma posição consumam recursos que suportam outras. A existência do compartilhamento não implica que o cálculo da margem seja uma compensação perfeita de todos os riscos. Os detalhes da organização das contas variam. A distinção está presente, por exemplo, na documentação pública de plataformas de negociação; as regras de uma plataforma específica não são universais.

### Perspectiva de trading eletrônico

Uma plataforma de execução precisa considerar a capacidade de manter e aumentar uma posição, e não apenas se uma ordem está sintaticamente correta. Em uma mesma conta, duas ordens simultâneas podem consumir a mesma folga de margem caso o sistema consulte um saldo e não reserve capacidade de maneira coordenada.

Por exemplo: uma conta possui R$ 8 mil de capacidade adicional, e duas novas ordens poderiam consumir R$ 6 mil cada, se executadas. Analisadas separadamente contra o mesmo snapshot, ambas parecem aceitáveis. Se executarem integralmente e suas demandas forem aditivas, requerem R$ 12 mil — R$ 4 mil acima da folga. A reserva para ordens pendentes ou mecanismos equivalentes de controle e reconciliação ajudam a impedir esse erro.

Em termos gerais, o processo de controle acompanha:

- Antes da negociação: posições atuais, ordens pendentes, incrementos potenciais de exposição, capacidade de margem, limites e concentração; checagem conservadora considerando execuções concomitantes.
- Durante a posição: marcação a mercado, P&L, garantias elegíveis, margem requerida, saldos por conta e moeda, e cenários de estresse. Medidas como perda potencial em cenários ou VaR (*Value at Risk*) — um quantil de perda do modelo em dado horizonte — ajudam a mensurar risco, mas não são por si só o valor máximo de perda, a margem da venue nem dinheiro disponível.
- Quando surge insuficiência: identificar quais recursos estão disponíveis, em qual prazo, calcular necessidade de cobertura e aplicar as políticas de redução de exposição e tratamento de obrigações. A simulação precisa distinguir o resultado estimado do resultado efetivo de uma ação.

As exigências da própria venue (e, quando aplicável, do intermediário responsável pela conta) continuam sendo a referência externa; uma estimativa local não substitui essa autoridade. Atualizações, reconciliação e controles de dados são indispensáveis para uma visão utilizável da carteira.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Margem é o valor pago para comprar o ativo. | Em um futuro, a exigência de margem cobre risco; a exposição econômica decorre do contrato. |
| Perder mais que a margem é impossível. | Uma variação de preço e um encerramento desfavorável podem gerar obrigações superiores às garantias. |
| Ajuste de margem e chamada de margem são sempre o mesmo fluxo. | Um ajuste resulta da alteração de valor; uma chamada pode exigir cobertura adicional por alteração de exposição, garantia, saldo ou requisito. Não contabilizar o mesmo fluxo duas vezes. |
| R$ 50 mil em títulos equivalem a R$ 50 mil de caixa livre. | Elegibilidade, haircut, moeda, restrições e prazos podem impedir essa equivalência. |
| Se o P&L líquido é zero, não há risco de funding. | Ganhos e pagamentos ocorrem em estruturas e momentos distintos. |
| Calcular margem é multiplicar sempre o nocional por um percentual fixo. | A simplificação é útil para ensinar; metodologias reais dependem de instrumento, portfólio, regras e condições de mercado. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Use as hipóteses explícitas de cada questão e os valores fictícios. Ignore custos e fluxos não informados."
questions:
  - id: leverage-vs-margin
    type: numeric
    learning_objective: "Calcular resultado percentual relativamente ao capital dedicado à conta."
    prompt: "Uma posição comprada em futuro linear tem nocional inicial de R$ 200.000 e capital inicial dedicado de R$ 25.000. O preço cai 3%. Qual o P&L como percentual do capital inicial? Informe o valor em %, com sinal."
    answer:
      expected_value: -24
      unit: "%"
      tolerance: 0.000001
      explanation: "A alavancagem inicial é 200.000/25.000=8x. A perda de preço é R$ 6.000; −6.000/25.000=−24%. O P&L percentual não é o movimento de preço isolado."
    feedback:
      correct: "Isso. O nocional determina o P&L em reais; o aporte determina sua magnitude relativa."
      incorrect: "Calcule primeiro a perda sobre o nocional, depois divida pelo capital dedicado."
  - id: margin-call-target
    type: numeric
    learning_objective: "Distinguir reposição até margem inicial e insuficiência até manutenção."
    prompt: "Uma corretora fictícia exige IM de R$ 18.000 e MM de R$ 12.000. Sua regra exige restaurar a IM quando o saldo cai estritamente abaixo da MM. Após ajustes, o saldo é R$ 10.500. Qual o valor da chamada, em BRL, mantendo a posição?"
    answer:
      expected_value: 7500
      unit: "BRL"
      tolerance: 0.000001
      explanation: "O saldo está abaixo da manutenção, então a regra exige reposição até R$ 18.000: 18.000−10.500=R$ 7.500. Apenas R$ 1.500 restaurariam o nível mínimo de manutenção, mas não cumpririam a chamada definida."
    feedback:
      correct: "Exato. O nível que aciona a chamada não é necessariamente o seu alvo de recomposição."
      incorrect: "Observe a diferença entre o limiar de disparo e o valor a ser restaurado."
  - id: collateral-coverage
    type: numeric
    learning_objective: "Calcular cobertura elegível após desvalorização."
    prompt: "A conta tem colateral de R$ 8.000 em caixa e R$ 60.000 em título com haircut de 15%. O título perde 10% de seu valor, e o haircut permanece fixo. Qual a cobertura total elegível após a queda, em BRL? Caixa reconhecido integralmente."
    answer:
      expected_value: 53900
      unit: "BRL"
      tolerance: 0.000001
      explanation: "O título vale 60.000×0,90=R$ 54.000. O valor elegível é 54.000×0,85=R$ 45.900. Somando caixa de R$ 8.000, a cobertura é R$ 53.900."
    feedback:
      correct: "Correto. Aplique o haircut sobre o valor de mercado após o choque."
      incorrect: "Atualize primeiro o preço de mercado e depois calcule a parte reconhecida como garantia."
  - id: margin-requirement-change
    type: single-choice
    learning_objective: "Reconhecer a possibilidade de insuficiência de margem sem novo P&L."
    prompt: "A margem requerida passa de R$ 20.000 a R$ 30.000. O colateral elegível permanece R$ 25.000 e o valor da posição não mudou. O que ocorreu?"
    options:
      - {id: a, label: "O valor da posição necessariamente caiu R$ 10.000."}
      - {id: b, label: "Surgiu insuficiência de R$ 5.000 de garantia elegível, mesmo sem nova perda de preço."}
      - {id: c, label: "A variação do requisito foi um ganho de R$ 10.000 para a conta."}
    answer:
      correct_ids: [b]
      explanation: "A exigência aumentou independentemente do valor da posição. A nova cobertura é insuficiente em 30.000−25.000=R$ 5.000. A mudança de requisito não é automaticamente P&L."
    feedback:
      correct: "Isso. Monitore requisito e colateral, não só a marcação a mercado da posição."
      incorrect: "Compare o requisito atualizado com o valor elegível disponível."
  - id: hedged-cash-peak
    type: numeric
    learning_objective: "Calcular necessidade de caixa sob hedge perfeito de preço."
    prompt: "Uma mesa compra à vista 2.000 unidades totalmente pagas a R$ 50 e vende futuros lineares de quantidade equivalente a R$ 50. No dia 1 os dois preços sobem a R$ 58; no dia 2 retornam a R$ 50. O caixa inicial livre é R$ 6.000. O futuro paga/recebe ajustes diários, o spot não é vendido e IM já está financiada separadamente. Qual o pico de insuficiência de caixa, em BRL?"
    answer:
      expected_value: 10000
      unit: "BRL"
      tolerance: 0.000001
      explanation: "No dia 1, o futuro vendido perde 2.000×8=R$ 16.000; o caixa de R$ 6.000 deixa déficit de R$ 10.000. No dia 2, o ajuste +R$ 16.000 permitiria retorno ao saldo inicial se a carteira pudesse continuar aberta. P&L líquido zero não elimina a falta anterior."
    feedback:
      correct: "Exato. O máximo de necessidade ocorre antes da reversão de preço."
      incorrect: "Calcule os ajustes por dia e procure o menor saldo de caixa sem funding adicional, não apenas o resultado final."
  - id: segregated-accounts
    type: single-choice
    learning_objective: "Distinguir compensação econômica de disponibilidade operacional de recursos."
    prompt: "Uma carteira possui posições equivalentes e opostas em duas venues sem compensação conjunta nem transferência instantânea de recursos. O que podemos concluir?"
    options:
      - {id: a, label: "A neutralização de exposição garante margem requerida zero em ambas."}
      - {id: b, label: "As duas posições têm necessariamente o mesmo requisito de margem e o caixa é fungível a qualquer instante."}
      - {id: c, label: "O risco direcional pode estar reduzido, mas garantias e ajustes ainda precisam ser administrados separadamente."}
    answer:
      correct_ids: [c]
      explanation: "A compensação econômica de movimentos de preço não cria compensação automática de obrigações ou recursos entre contas. Regras, horários e moedas distintas podem gerar necessidades adicionais."
    feedback:
      correct: "Correto. O perímetro econômico da carteira e o perímetro operacional de margem podem ser diferentes."
      incorrect: "Observe onde cada posição é mantida e onde cada exigência precisa ser atendida."
  - id: liquidation-loss-bound
    type: single-choice
    learning_objective: "Reconhecer que margem e liquidação não garantem limite de perda."
    prompt: "Uma posição possui margem depositada de R$ 15.000. Em um movimento brusco com baixa liquidez, o P&L ao preço de encerramento é −R$ 22.000. O que faz sentido concluir, ignorando regras específicas de absorção de perdas?"
    options:
      - {id: a, label: "A perda precisa ser limitada a R$ 15.000, pois havia mecanismo de liquidação."}
      - {id: b, label: "A perda pode exceder o colateral depositado; o déficit de R$ 7.000 precisa ser tratado conforme as regras e obrigações."}
      - {id: c, label: "Somente existe perda de R$ 7.000, pois margem e P&L devem ser somados como se fossem ambos receitas."}
    answer:
      correct_ids: [b]
      explanation: "Uma liquidação não garante execução no preço-limiar. O P&L é −R$ 22.000, os recursos iniciais são R$ 15.000 e o saldo teórico é −R$ 7.000. A obrigação remanescente depende do contrato e das regras aplicáveis."
    feedback:
      correct: "Isso. Diferencie perda total, capital disponível e déficit."
      incorrect: "Não confunda a quantidade depositada com o limite da perda nem o preço de disparo com preço de execução."
  - id: concurrent-orders
    type: numeric
    learning_objective: "Calcular insuficiência potencial de margem com ordens pendentes concorrentes."
    prompt: "Uma conta tem R$ 12.000 de folga de margem. Há duas ordens ainda não executadas que podem aumentar a exigência em R$ 8.000 e R$ 7.000, respectivamente, caso ambas executem integralmente. Admita incrementos aditivos e nenhum outro fluxo. Qual a insuficiência de margem potencial se ambas executarem, em BRL?"
    answer:
      expected_value: 3000
      unit: "BRL"
      tolerance: 0.000001
      explanation: "O consumo conjunto potencial é 8.000+7.000=R$ 15.000, superando a folga de R$ 12.000 em R$ 3.000. Analisar cada ordem isoladamente contra a mesma folga não é suficiente."
    feedback:
      correct: "Exato. Inclua as ordens pendentes no consumo potencial de capacidade."
      incorrect: "Some as exigências incrementais do cenário em que as duas ordens executam."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: -24, 7500, 53900, b, 10000, c, b, 3000. Tolerância absoluta conforme respostas numéricas."
  - "Aceitar sinal e vírgula/ponto decimal inequívoco com unidade visível; campo vazio não é zero. Respostas numéricas são valores na unidade solicitada, sem conversão automática entre percentual e fração."
  - "Dar feedback e justificativa após tentativa explícita de cada questão; aceitar nova tentativa e não revelar respostas antecipadamente."
  - "Fallback e impressão mantêm enunciados e gabarito em locais separados."
```

## 10. Key Takeaways

- Nocional mede tamanho da exposição; margem é exigência de cobertura; colateral é o recurso elegível oferecido. São grandezas diferentes, e nenhuma limita automaticamente a perda.
- A alavancagem amplia a sensibilidade do resultado em relação ao capital dedicado. Margem de manutenção pode disparar uma chamada de reposição, e a regra de encerramento não garante o preço final de execução.
- Garantias são avaliadas segundo regras de elegibilidade, haircut e risco. Tanto seu valor elegível quanto o requisito de margem podem mudar.
- Hedge reduz determinadas exposições de mercado; não elimina a necessidade de honrar obrigações financeiras por conta, moeda e data.
- Gestão de risco envolve preços, posições, garantias, ordens pendentes, funding e capacidade operacional de cumprir obrigações, de forma integrada.

**Próxima aula — Balanço patrimonial de uma instituição financeira:** iniciaremos a Semana 3, conectando ativos, passivos, patrimônio, financiamento e liquidez no nível da instituição.

## 11. Referências

- CME Group. [Margin: Know What's Needed](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed). Diferença entre margem de futuros e financiamento de compra de ativos; margem inicial, manutenção, mudanças de exigência e possíveis consequências de insuficiência.
- CME Group. [Performance Bonds/Margins FAQ](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins/faq-performance-bonds-margins.html). Exemplo de regra de recomposição da conta após quebra do nível de manutenção, e efeito da variação de preços sobre o saldo.
- CPSS-IOSCO (2012). [Principles for Financial Market Infrastructures](https://www.bis.org/publications/principles-financial-market-infrastructures), princípios 5 (Collateral) e 6 (Margin). Diretrizes para elegibilidade, haircuts, concentração, cobertura de exposição e marcação a mercado em infraestruturas financeiras; não constituem uma tabela de requisitos de uma venue.
- B3. [CORE — Close-Out Risk Evaluation](https://b3.com.br/pt_br/produtos-e-servicos/compensacao-e-liquidacao/clearing/administracao-de-riscos/modelo-de-risco/core/). Exemplo de modelo brasileiro que considera conjuntamente posições, garantias e fluxos de caixa no encerramento de um portfólio.
- Bybit. [Differences Between the Margin Modes Under the Unified Trading Account](https://www.bybit.com/en/help-center/article/Differences-Between-the-Margin-Modes-Under-the-Unified-Trading-Account). Documentação pública, utilizada apenas para ilustrar a distinção terminológica entre isolated, cross e portfolio margin, não para parametrizar os simuladores.
- BCBS-CPMI-IOSCO (2022). [Review of margining practices](https://www.bis.org/publications/review-margining-practices). Estudo sobre práticas de margem, mudanças em exigências e prontidão de liquidez de participantes em situações de estresse.

<!-- AUTHOR: Aula 10 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema técnico 1.0. Exemplos, contas, cotações, percentuais e regras de margem fictícios, com premissas explícitas; não representam regras de um produto ou venue real. A conta de IM/MM usa um modelo fixo de duas exigências e calcula apenas choque contrafactual antes de ação; o último exemplo abstrai diferenças de base e demais gastos, não promete continuidade nem liquidação em preço-limiar. Fontes consultadas em 28/12/2026. Markdown canônico para revisão; HTML e QA visual pelo agente implementador. -->
