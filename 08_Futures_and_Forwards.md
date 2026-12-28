---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 2
week_title: "Financial Instruments & Derivatives"
lesson_number: 8
lesson_id: "aqf-w02-l08"
title: "Contratos futuros e a termo"
version: "0.1.0"
status: "draft"
guiding_question: "Se futuros e termos têm exposições econômicas semelhantes, por que seus preços, valores e fluxos de caixa precisam ser tratados de formas diferentes?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l02", "aqf-w01-l03", "aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l06", "aqf-w02-l07"]
learning_objectives:
  - "Interpretar as especificações e distinguir a contratação, marcação e liquidação de termos e futuros."
  - "Diferenciar preço contratado, cotação corrente, nocional e valor de mercado de um termo existente."
  - "Calcular ajustes diários de futuros e explicar por que a trajetória de preços importa para o caixa mesmo com resultado final igual."
  - "Interpretar base, convergência, estrutura a termo e rolagem, relacionando-os ao risco de uma exposição protegida."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 45
  review_or_mentoring: 25
next_lesson_id: "aqf-w02-l09"
tags: ["forward", "futuros", "NDF", "ajuste diário", "base", "convergência", "rolagem"]
---

# Contratos futuros e a termo

## 1. Motivação — Mesmo resultado final, necessidades de caixa diferentes

Imagine que duas pessoas assumam a mesma exposição comprada ao dólar por meio de dois contratos: uma negocia um termo, a outra um futuro. Ambas fixam inicialmente R$ 5,00 por dólar e têm exposição de US$ 10.000.

No vencimento, o dólar está a R$ 5,10. Nas condições simplificadas do exemplo, ambas obtêm um resultado bruto de R$ 1.000.

Mas, durante o período, o dólar futuro chegou a R$ 4,80. A pessoa que tinha o futuro precisou suportar um ajuste financeiro negativo de R$ 2.000 antes de recuperar essa perda. A que tinha o termo, supondo que o contrato não exigisse pagamentos intermediários ou garantias adicionais, ainda não havia desembolsado o acerto.

A exposição econômica pode ser parecida, mas **o momento em que o dinheiro entra ou sai pode mudar toda a operação**.

Nesta aula, vamos aprofundar essa diferença e entender a linguagem de preços, valores e vencimentos. Os cenários numéricos são hipotéticos, exceto as especificações públicas de contrato explicitamente identificadas.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Interpretar as especificações e distinguir a contratação, marcação e liquidação de termos e futuros.
- Diferenciar preço contratado, cotação corrente, nocional e valor de mercado de um termo existente.
- Calcular ajustes diários de futuros e explicar por que a trajetória de preços importa para o caixa mesmo com resultado final igual.
- Interpretar base, convergência, estrutura a termo e rolagem, relacionando-os ao risco de uma exposição protegida.

**Pré-requisitos:** Aulas 01 a 07.

## 3. Contratos parecidos, infraestruturas diferentes

Na Aula 07, vimos que termos (*forwards*) e futuros (*futures*) típicos são compromissos de exposição linear a uma referência. A ponta comprada se beneficia quando o preço final supera o preço acordado; a vendida se beneficia quando ele diminui.

A forma como essa exposição é contratada e administrada, porém, é diferente.

| Dimensão | Termo | Futuro |
|---|---|---|
| Condições do instrumento | Geralmente negociadas bilateralmente | Padronizadas por especificação da bolsa |
| Mercado típico | Balcão (*OTC*) | Bolsa e infraestrutura de compensação central |
| Quantidade e vencimento | Podem ser personalizados | Múltiplos de contratos e vencimentos disponíveis |
| Fluxo devido à variação de preço | Frequentemente acerto no vencimento; garantias e acertos intermediários podem ser previstos | Ajustes financeiros periódicos, tipicamente diários, e garantias |
| Encerramento | Liquidação contratual, negociação de encerramento ou contraposição econômica | Operação inversa no mesmo contrato, ou liquidação no vencimento |
| Liquidação final | Entrega do ativo ou acerto financeiro, segundo os termos | Entrega física/escritural ou financeira, segundo a especificação |

Essas são características usuais, não regras universais. Termos podem ter garantias, cláusulas de liquidação antecipada e até serem compensados centralmente em certas estruturas. A compensação de futuros administra risco entre contrapartes, sem extinguir todo risco financeiro.

### Entrega do ativo versus liquidação por diferença

Suponha uma compra a termo de US$ 10.000 à taxa contratada de R$ 5,10/USD, para uma data futura.

Se for um contrato com entrega de moedas (*deliverable forward*), na liquidação o comprador entrega R$ 51.000 e recebe US$ 10.000. Se o dólar de referência naquela data valer R$ 5,30, os dólares recebidos equivalem a R$ 53.000. A vantagem econômica frente à compra pelo preço de referência é R$ 2.000, antes de custos.

Já um termo sem entrega física das duas moedas (*non-deliverable forward*, NDF) realiza um acerto financeiro segundo uma fórmula e uma moeda de liquidação acordadas. Um NDF hipotético liquidado em BRL pode prever o pagamento ao comprador de:

$$
Q(S_T-K)=10.000(5{,}30-5{,}10)=\text{R\$ }2.000
$$

Em que $Q$ é o nocional em USD, $K$ é a taxa contratada em BRL/USD e $S_T$ é a taxa de referência fixada para a data final (*fixing*). Se $S_T$ estiver abaixo de $K$, o comprador paga a diferença.

O NDF não fornece os US$ 10.000. Se a empresa precisa deles para pagar uma obrigação, ainda terá de adquiri-los. Em contratos reais, a fonte e a data do fixing, a moeda de liquidação, o calendário e a fórmula de conversão são especificações relevantes. Nem todo NDF é liquidado em reais ou usa a fórmula simplificada acima.

## 4. Preço de um novo termo versus valor de um termo existente

Suponha que ontem uma mesa tenha comprado o termo de US$ 10.000 a R$ 5,10/USD. Hoje, um novo termo com a mesma data final e as mesmas condições econômicas pode ser negociado a R$ 5,30/USD.

O contrato antigo não passa a ter preço contratado de R$ 5,30. Continua fixado em R$ 5,10. A mudança de cotação do mercado tornou o compromisso existente mais valioso para a ponta comprada.

Por quê? Pense em duas posições simultâneas, ambas financeiramente liquidadas em reais na mesma data:

- Compra antiga a R$ 5,10.
- Venda nova a R$ 5,30, pelo mesmo nocional de US$ 10.000.

Qualquer que seja o fixing final, o resultado das duas pontas será:

$$
10.000(S_T-5{,}10)+10.000(5{,}30-S_T)=\text{R\$ }2.000
$$

Os termos dependentes de $S_T$ se cancelam. Essa segunda posição ajuda a entender o valor econômico do termo antigo. Os R$ 2.000 são uma diferença travável **na data futura** do modelo, não um resultado que necessariamente entrou em caixa hoje.

Para estimar o valor do contrato antes do vencimento, trazemos essa diferença a valor presente, sob as hipóteses de um novo termo de valor inicial zero e taxa de desconto apropriada à moeda de liquidação.

$$
V_t=Q(F_{t,T}-K)D(t,T)
$$

Aqui, $V_t$ é o valor de mercado da compra em BRL; $F_{t,T}$ é a taxa que um novo termo com mesmo vencimento $T$ contrataria hoje; $D(t,T)$ é o fator de desconto de BRL da data $T$ até hoje. Para a ponta vendida, invertem-se os sinais.

Se faltarem seis meses e a taxa efetiva anual de desconto for 10% no exemplo, a diferença de R$ 2.000 no vencimento vale hoje aproximadamente R$ 1.906,93. O preço de abertura não mudou, o nocional continua sendo US$ 10.000 e o valor atual do contrato é outro número.

A fórmula pressupõe que a operação contraposta usa as mesmas referências de fixing, moeda, quantidade e data, e que os fluxos são descontados de forma consistente, sem ajustes de crédito ou custos. Contrapor contratos economicamente não significa que o contrato original foi juridicamente encerrado.

```aqf-widget
schema_version: "1.0"
id: forward-price-vs-value
type: financial-simulator
title: "O preço do termo mudou. Quanto vale o contrato antigo?"
learning_objective: "Distinguir taxa contratada, nova taxa de mercado, diferença financeira futura e valor presente da posição existente."
instruction: "Mude a taxa de um novo termo para a mesma data, o prazo restante e o lado da posição antiga. Observe como a contraposição trava uma diferença futura e por que seu valor hoje depende do desconto."
data:
  kind: hypothetical
  notional_USD: 10000
  contracted_K_BRL_per_USD: 5.1
  discount_rate_effective_annual_pct: 10
assumptions:
  - "Termo de câmbio linear com acerto único em reais de Q*(S_T-K) para compra, sem fluxos intermediários. Contrato antigo de US$ 10.000 a R$ 5,10/USD, aberto sem prêmio ou transferência inicial de valor no modelo."
  - "F é a cotação de um novo termo comparável com mesmo vencimento, fixing, quantidade e moeda de acerto. Supõe-se que seja possível contratar a ponta contrária a F sem valor inicial ou custos, e descontar o fluxo certo à taxa efetiva BRL de 10% a.a."
  - "Prazo em frações convencionais de ano, meses/12, não calendário real. F e prazo são cenários independentes; não construímos uma curva de formação de preços. Em prazo zero, F representa o fixing final."
  - "Sem risco de crédito, custos de transação, colateral, alterações contratuais ou financiamento adicional. O valor estimado não é oferta de encerramento e não representa transferência imediata de caixa."
inputs:
  - id: side
    label: "Lado do contrato antigo"
    unit: "categoria"
    type: select
    options:
      - {id: long, label: "Compra a termo"}
      - {id: short, label: "Venda a termo"}
    default: long
  - {id: f, label: "Taxa atual do termo comparável", type: slider, unit: "BRL/USD", min: 4.8, max: 5.4, step: 0.05, default: 5.3}
  - {id: months, label: "Prazo restante", type: slider, unit: "meses", min: 0, max: 12, step: 3, default: 6}
model:
  definitions:
    - {symbol: side, unit: "categoria", meaning: "Lado do contrato existente"}
    - {symbol: f, unit: "BRL/USD", meaning: "Preço do novo termo para mesma data ou fixing se prazo zero"}
    - {symbol: months, unit: "meses", meaning: "Prazo restante, convenção meses/12"}
    - {symbol: q, unit: "USD", meaning: "Nocional da moeda base, em módulo"}
    - {symbol: signed_q, unit: "USD", meaning: "Nocional com sinal para resultado de preço"}
    - {symbol: k, unit: "BRL/USD", meaning: "Taxa do contrato existente"}
    - {symbol: rate, unit: "taxa decimal a.a.", meaning: "Taxa de desconto efetiva anual de BRL"}
    - {symbol: notional_at_k, unit: "BRL", meaning: "Nocional convertido pela taxa contratada; não pagamento do termo financeiro"}
    - {symbol: difference, unit: "BRL/USD", meaning: "Diferença de taxa F-K, sem correção pelo lado"}
    - {symbol: discount_factor, unit: "dimensionless", meaning: "Fator que traz acerto futuro em BRL ao valor presente"}
    - {symbol: future_locked, unit: "BRL", meaning: "Acerto total na data final de contrato antigo mais novo de lado oposto, se contratado"}
    - {symbol: present, unit: "BRL", meaning: "Valor presente do contrato antigo sob as premissas"}
    - {symbol: s, unit: "BRL/USD", meaning: "Fixing hipotético usado para verificar o cancelamento dos fluxos"}
    - {symbol: curve_old, unit: "BRL", meaning: "Payoff do contrato antigo em cada s"}
    - {symbol: curve_new, unit: "BRL", meaning: "Payoff do novo contrato de lado oposto em cada s"}
    - {symbol: curve_sum, unit: "BRL", meaning: "Soma dos payoffs em cada s"}
  expressions:
    - {target: q, formula: "10000"}
    - {target: signed_q, algorithm: "Se side=long, q; se side=short, -q."}
    - {target: k, formula: "5.1"}
    - {target: rate, formula: "0.1"}
    - {target: notional_at_k, formula: "q*k"}
    - {target: difference, formula: "f-k"}
    - {target: discount_factor, formula: "(1+rate)^(-months/12)"}
    - {target: future_locked, formula: "signed_q*difference"}
    - {target: present, formula: "future_locked*discount_factor"}
    - {target: s, algorithm: "Hipóteses de fixing de 4,60 a 5,60 em incrementos de 0,05; gerar por inteiros de 460 a 560 em passos de 5, divididos por 100."}
    - {target: curve_old, formula: "signed_q*(s-k)"}
    - {target: curve_new, formula: "-signed_q*(s-f)"}
    - {target: curve_sum, formula: "curve_old+curve_new"}
visualization:
  kind: forward-valuation
  layout: "Painel de entrada com K fixo R$ 5,10/USD, F variável, quantidade fixa US$ 10.000 e prazo. Um gráfico cartesiano mostra payoffs dos dois contratos e sua soma na data final; não mostrar o valor presente na mesma série de payoffs. Sob o gráfico, conta 'diferença futura em BRL × fator de desconto = valor hoje em BRL', com valores assinados. Quando months=0, o gráfico de contraposição deve ser ocultado e substituído por uma explicação concisa: não há novo termo a contratar no instante do vencimento, a referência f agora é o fixing e o fluxo de liquidação do contrato antigo é signed_q*(f-k), igual a present. Mostrar claramente quando f=K e todas as métricas de diferença são zero. Mobile empilha controles, gráfico, métricas e cálculo."
  chart:
    x_axis: {label: "Possíveis fixings na data final", unit: "BRL/USD", domain: [4.6, 5.6], scale: linear}
    y_axis: {label: "Acertos financeiros na data final", unit: "BRL", domain: [-8000, 8000], scale: linear}
    series:
      - {variable: curve_old, label: "Contrato antigo", color_token: blue, line: solid}
      - {variable: curve_new, label: "Novo contrato de lado oposto (hipotético)", color_token: purple, line: dashed}
      - {variable: curve_sum, label: "Soma futura travada", color_token: green, line: solid}
    highlights:
      - "Linha horizontal zero e referências verticais em K e F; se coincidentes, rótulo compartilhado. Rotular linha horizontal da soma em BRL; usar legenda persistente e traços distintos."
      - "Em prazo zero, gráfico apenas se aplica a cenários anteriores ao vencimento e não deve ser apresentado como nova contratação possível. As métricas finais mantêm-se visíveis."
outputs:
  - {id: notional, variable: q, label: "Nocional da moeda base", unit: "USD", decimals: 2}
  - {id: contract-reference, variable: notional_at_k, label: "Nocional ao preço contratado", unit: "BRL", decimals: 2}
  - {id: price-diff, variable: difference, label: "Diferença de taxa F − K (ou fixing − K)", unit: "BRL/USD", decimals: 2}
  - {id: locked, variable: future_locked, label: "Diferença travável na data final (ou acerto se prazo zero)", unit: "BRL", decimals: 2}
  - {id: discount, variable: discount_factor, label: "Fator de desconto BRL", unit: "dimensionless", decimals: 6}
  - {id: present, variable: present, label: "Valor do contrato existente hoje", unit: "BRL", decimals: 2, emphasis: true}
behavior:
  update: "Recalcular cenários independentemente. K, q e rate permanecem fixos. Trocar lado inverte signed_q, payoffs e valores monetários de resultado, mas não muda preços, notional_at_k ou discount_factor. Prazo muda apenas discount_factor e present enquanto positivo; em prazo zero o rótulo do controle f passa a 'Fixing final' e a visualização segue a regra específica de vencimento. Não acumular P&L; não tratar present como caixa disponível nem descontar nocional em substituição ao valor da diferença. Para evitar imprecisão binária nas diferenças, interpretar preços em centavos para a multiplicação do nocional; arredondar somente na apresentação do PV."
  reset: true
  invalid_input: "side long/short; f entre 4,80 e 5,40 em passos de 0,05, validar em centavos; months de 0 a 12 em passos de 3. Entrada inválida ou vazia indica erro e mantém cenário válido anterior."
  persistence: false
experiments:
  - action: "Mantenha F=5,30, lado comprado, e altere prazo de 6 meses para 12 meses."
    question: "A diferença futura muda? E seu valor hoje?"
    expected_insight: "Diferença continua R$ 2.000; seu valor presente cai de aproximadamente R$ 1.906,93 para R$ 1.818,18."
  - action: "Selecione F=5,10 e prazo de 6 meses."
    question: "O que ocorre com o valor de um contrato antigo cotado nas mesmas condições de um novo?"
    expected_insight: "O novo lado oposto elimina todos os fluxos líquidos. Valor zero, apesar de existir exposição no contrato antigo isolado."
  - action: "Escolha lado vendido, F=5,30."
    question: "A alta do preço a termo beneficia os dois lados?"
    expected_insight: "Não. A ponta vendida tem diferença futura de −R$ 2.000, valor presente negativo."
  - action: "Defina prazo zero e fixing 5,30, lado comprado."
    question: "Por que o valor é exatamente R$ 2.000?"
    expected_insight: "O fixing final foi observado e o fator de desconto é 1; a diferença é o próprio acerto de liquidação no modelo."
fallback:
  description: "Compra antiga de US$ 10.000 a 5,10 BRL/USD. Novo termo para mesma data a 5,30; uma venda nova travaria R$ 2.000 de diferença na data final. Com seis meses restantes e desconto efetivo 10% a.a., D=0,953462589 e valor presente +R$ 1.906,93. Nocional ao preço contratado R$ 51.000, que não é o valor do derivativo."
  default_inputs: {side: long, f: 5.3, months: 6}
  default_outputs: {q: 10000, signed_q: 10000, notional_at_k: 51000, difference: 0.2, discount_factor: 0.9534625892455922, future_locked: 2000, present: 1906.9251784911844}
  alternative_text: "Duas retas de payoff opostas cancelam a dependência do fixing; sua soma é R$ 2.000. O valor presente dessa diferença, nas hipóteses, é menor em módulo para prazo positivo."
validation:
  numerical_cases:
    - {name: baseline, inputs: {side: long, f: 5.3, months: 6}, expected: {notional_at_k: 51000, difference: 0.2, discount_factor: 0.9534625892455922, future_locked: 2000, present: 1906.9251784911844}, tolerance: 0.000001}
    - {name: longer_term, inputs: {side: long, f: 5.3, months: 12}, expected: {future_locked: 2000, discount_factor: 0.9090909090909091, present: 1818.181818181818}, tolerance: 0.000001}
    - {name: identical_quotes, inputs: {side: long, f: 5.1, months: 6}, expected: {difference: 0, future_locked: 0, present: 0}, tolerance: 0.000001}
    - {name: opposite_side, inputs: {side: short, f: 5.3, months: 6}, expected: {signed_q: -10000, difference: 0.2, future_locked: -2000, present: -1906.9251784911844}, tolerance: 0.000001}
    - {name: final_fixing, inputs: {side: long, f: 5.3, months: 0}, expected: {discount_factor: 1, future_locked: 2000, present: 2000}, tolerance: 0.000001}
    - {name: negative_low, inputs: {side: long, f: 4.8, months: 3}, expected: {difference: -0.3, future_locked: -3000, present: -2929.3622690289317}, tolerance: 0.000001}
    - {name: short_low_at_maturity, inputs: {side: short, f: 4.8, months: 0}, expected: {future_locked: 3000, present: 3000}, tolerance: 0.000001}
  invariants:
    - "Para prazo positivo, curve_old+curve_new=future_locked em todo s, sem dependência do fixing. F-K com sinal do lado determina valor."
    - "present=future_locked*discount_factor; 0<discount_factor<=1; em prazo zero present=future_locked."
    - "notional_at_k=51000 em todo cenário; não confundir com diferença financeira nem valor de mercado."
    - "Todas as curvas de payoff cabem no domínio fixo; zero de valor quando f=k para ambos os lados."
  interactions:
    - "Alternar prazo zero e positivo; rótulo de fixing e mensagem de liquidação substituem gráfico de contraposição quando zero, sem esconder métricas."
    - "Alterar side inverte valores de resultado e inclinação das duas curvas, não taxa nem quantidade em módulo."
    - "Restaurar retorna à compra, F=5,30 e seis meses; controles funcionam por teclado e métricas não dependem de hover."
```

### De onde vem a cotação do novo termo?

Uma cotação a termo não é necessariamente a previsão do mercado sobre o preço à vista na data final. Há uma relação econômica entre comprar o ativo hoje e comprar no futuro.

Considere um bem de R$ 100 que pode ser mantido sem custos, não gera fluxos intermediários e pode ser comprado hoje com financiamento de 10% ao ano. Adquirir hoje e manter por um ano implica pagar R$ 110 pelo financiamento ao final do período, recebendo o bem agora. Uma compra a termo para recebê-lo ao final do ano a R$ 110, nas condições ideais, tem o mesmo custo econômico para disponibilizá-lo naquela data.

Se houver um preço a termo de R$ 115, comprar e manter o bem financiado, combinado com vendê-lo a termo por R$ 115, travaria uma diferença de R$ 5 ao final, se todos os fluxos, operações e condições forem efetivamente realizáveis. Essa lógica de ausência de arbitragem condiciona a relação entre preços. Custos, benefícios de possuir o ativo, juros em outras moedas, risco e disponibilidade de negociação tornam o problema mais rico. A Aula 09 trata especificamente do carrego e funding.

## 5. Futuros — Da especificação ao ajuste diário

Um futuro padronizado negocia uma quantidade, referência e vencimento definidos. O participante escolhe o contrato de vencimento desejado e negocia sua quantidade, não inventa o tamanho de cada unidade.

### Cotação, multiplicador e tick

Para calcular P&L, é necessário conhecer a relação entre a unidade de preço e o tamanho do contrato. Um exemplo público no mercado brasileiro é o futuro míni de dólar comercial (WDO) da B3. Nas especificações públicas consultadas em 28/12/2026:

| Característica | Especificação |
|---|---|
| Código-base | WDO |
| Tamanho de um contrato | US$ 10.000 |
| Cotação | BRL por US$ 1.000 |
| Variação mínima (*tick size*) | R$ 0,50 por US$ 1.000 |

Uma cotação de 5.100 significa R$ 5.100 por US$ 1.000, ou R$ 5,10/USD. Uma diferença de 1,0 ponto de cotação equivale a R$ 10 por contrato, porque cada contrato representa dez blocos de US$ 1.000. Um tick de 0,5 ponto equivale a R$ 5 por contrato.

Imagine uma compra de dois contratos a 5.100,0 e um encerramento a 5.112,5. O resultado bruto de preço é $2\times10\times(5112{,}5-5100)=\text{R\$ }250$ (25 ticks de R$ 5 por contrato). Essa conta não depende do depósito de margem. Se houver ajustes em dias intermediários, é a soma dos resultados de preço acumulados, sem taxas.

O código de negociação completo identifica também o vencimento conforme a convenção da bolsa. O ticker-base, sozinho, não especifica toda a operação. As regras de ajuste e liquidação de cada mercado devem ser verificadas nas respectivas especificações.

### Como os ajustes funcionam?

Considere agora um contrato hipotético com tamanho de US$ 10.000 e cotação normalizada em reais por dólar, não em reais por mil dólares. Um participante compra um contrato a R$ 5,00/USD e o mantém até o vencimento pedagógico de três dias de ajuste.

O futuro não espera o vencimento para apurar toda a variação. No modelo de ajuste diário, o resultado de cada dia é transferido financeiramente, e a posição que continua aberta passa a ter a última referência de ajuste como base para o próximo cálculo.

| Momento | Preço de ajuste ou referência inicial | Acerto do dia | Acerto acumulado |
|---|---:|---:|---:|
| Abertura | R$ 5,00 | — | R$ 0 |
| Dia 1 | R$ 4,80 | −R$ 2.000 | −R$ 2.000 |
| Dia 2 | R$ 4,90 | +R$ 1.000 | −R$ 1.000 |
| Vencimento | R$ 5,10 | +R$ 2.000 | +R$ 1.000 |

Para quantidade assinada constante de $N$ contratos, multiplicador $M$ unidades da referência por contrato, e preços de ajuste $A_t$ e $A_{t-1}$ em moeda por unidade:

$$
\mathrm{Ajuste}_t=NM(A_t-A_{t-1})
$$

Na primeira data, usamos o preço de abertura como referência para a posição iniciada no período. Em um mercado real, o preço de ajuste é estabelecido pela metodologia do contrato; não necessariamente o último preço negociado. Se houver novas compras e vendas durante o dia, é necessário considerar seus preços de execução e a posição carregada, não apenas aplicar a fórmula de posição constante.

Na soma dos três ajustes, os preços intermediários cancelam. O resultado acumulado é $10.000(5{,}10-5{,}00)=\text{R\$ }1.000$. Mas os valores foram pagos e recebidos em momentos diferentes.

```aqf-widget
schema_version: "1.0"
id: futures-daily-settlement
type: scenario-analysis
title: "Mesmo vencimento, caminhos de caixa diferentes"
learning_objective: "Reconciliar ajustes diários, resultado acumulado e acerto de um termo equivalente no vencimento, distinguindo trajetória de preços de resultado final."
instruction: "Troque a trajetória intermediária, o preço final, lado e número de contratos. Compare os acertos e o maior déficit acumulado até o vencimento, sem confundi-lo com margem exigida."
data:
  kind: hypothetical
  multiplier_USD_per_contract: 10000
  opening_rate_BRL_per_USD: 5
  trajectories:
    early_loss_for_long: {day1: 4.8, day2: 4.9}
    early_gain_for_long: {day1: 5.2, day2: 5.1}
assumptions:
  - "Futuro hipotético cotado em BRL/USD, multiplicador de US$ 10.000 por contrato, posição iniciada a 5,00 e mantida constante até o vencimento. Não é uma reprodução do calendário ou cálculo de ajuste específico do WDO."
  - "Três acertos financeiros, nos dias 1, 2 e final. Comparação com termo de mesma quantidade e taxa inicial, acerto único pela mesma referência final. Não há pagamentos, colateral ou encerramentos intermediários no termo do modelo."
  - "Margem inicial e garantias não são modeladas; isso não implica que futuros reais sejam dispensados delas. Sem captação, remuneração de saldos, taxas, impostos, liquidação antecipada ou inadimplência. Saldos de ajustes acumulados são um registro incremental iniciado em zero, não saldo bancário, capital ou margem. Valor do dinheiro no tempo ignorado nesta comparação nominal."
inputs:
  - id: path
    label: "Trajetória antes do vencimento"
    type: select
    unit: "categoria"
    options:
      - {id: early_loss_for_long, label: "Queda inicial — 4,80 e 4,90"}
      - {id: early_gain_for_long, label: "Alta inicial — 5,20 e 5,10"}
    default: early_loss_for_long
  - id: side
    label: "Lado da posição"
    type: select
    unit: "categoria"
    options:
      - {id: long, label: "Comprada"}
      - {id: short, label: "Vendida"}
    default: long
  - {id: contracts, label: "Número de contratos", type: slider, unit: "contratos", min: 1, max: 5, step: 1, default: 1}
  - {id: final_rate, label: "Preço no vencimento (comum às trajetórias)", type: slider, unit: "BRL/USD", min: 4.7, max: 5.3, step: 0.05, default: 5.1}
model:
  definitions:
    - {symbol: path, unit: "categoria", meaning: "Trajetória intermediária dos preços"}
    - {symbol: side, unit: "categoria", meaning: "Direção da posição"}
    - {symbol: contracts, unit: "contratos", meaning: "Número em módulo"}
    - {symbol: final_rate, unit: "BRL/USD", meaning: "Ajuste/fixing final compartilhado"}
    - {symbol: a0, unit: "BRL/USD", meaning: "Preço de abertura"}
    - {symbol: a1, unit: "BRL/USD", meaning: "Preço de ajuste do dia 1"}
    - {symbol: a2, unit: "BRL/USD", meaning: "Preço de ajuste do dia 2"}
    - {symbol: a3, unit: "BRL/USD", meaning: "Preço de ajuste final"}
    - {symbol: n, unit: "contratos", meaning: "Quantidade de contratos com sinal"}
    - {symbol: m, unit: "USD/contrato", meaning: "Multiplicador"}
    - {symbol: signed_q, unit: "USD", meaning: "Quantidade nocional base com sinal"}
    - {symbol: adj1, unit: "BRL", meaning: "Ajuste financeiro do primeiro dia"}
    - {symbol: adj2, unit: "BRL", meaning: "Ajuste financeiro do segundo dia"}
    - {symbol: adj3, unit: "BRL", meaning: "Ajuste financeiro final"}
    - {symbol: cum1, unit: "BRL", meaning: "Soma de ajustes até dia 1"}
    - {symbol: cum2, unit: "BRL", meaning: "Soma de ajustes até dia 2"}
    - {symbol: cum3, unit: "BRL", meaning: "Soma de ajustes até vencimento"}
    - {symbol: forward_final, unit: "BRL", meaning: "Acerto único do termo na data final"}
    - {symbol: deficit, unit: "BRL", meaning: "Maior déficit acumulado de acertos do futuro no período, como módulo não negativo"}
    - {symbol: pre_final_deficit, unit: "BRL", meaning: "Maior déficit acumulado antes do vencimento, como módulo não negativo"}
  expressions:
    - {target: a0, formula: "5"}
    - {target: a1, algorithm: "Se path=early_loss_for_long, 4.80; caso contrário 5.20."}
    - {target: a2, algorithm: "Se path=early_loss_for_long, 4.90; caso contrário 5.10."}
    - {target: a3, formula: "final_rate"}
    - {target: n, algorithm: "Se side=long, contracts; caso contrário -contracts."}
    - {target: m, formula: "10000"}
    - {target: signed_q, formula: "n*m"}
    - {target: adj1, formula: "signed_q*(a1-a0)"}
    - {target: adj2, formula: "signed_q*(a2-a1)"}
    - {target: adj3, formula: "signed_q*(a3-a2)"}
    - {target: cum1, formula: "adj1"}
    - {target: cum2, formula: "adj1+adj2"}
    - {target: cum3, formula: "adj1+adj2+adj3"}
    - {target: forward_final, formula: "signed_q*(a3-a0)"}
    - {target: deficit, formula: "max(0,-cum1,-cum2,-cum3)"}
    - {target: pre_final_deficit, formula: "max(0,-cum1,-cum2)"}
visualization:
  kind: daily-settlement
  layout: "Gráfico superior de preços com quatro pontos discretos (Abertura, D1, D2, Vencimento), eixo Y em BRL/USD fixo 4,70 a 5,30, linhas retas (não suavizadas), rótulos dos quatro preços. Abaixo, tabela de acertos: momento, preço, ajuste do dia, ajuste acumulado e acerto acumulado do termo; na abertura use '— (sem ajuste)' na coluna do evento e 0 nos acumulados. Termo tem zero nos períodos intermediários e forward_final no vencimento. Representar ajustes do futuro por barras divergentes com eixo fixo -25000 a +25000 BRL e baseline zero, três eventos reais (não desenhar barra artificial de abertura). Gráfico adicional ou painel alinhado com os acumulados do futuro [0,cum1,cum2,cum3] e do termo [0,0,0,forward_final], como sequências discretas/degraus (movimentação muda apenas nos eventos); eixo comum fixo -15000 a +15000 BRL. Identificar ponto de maior déficit antes do vencimento se negativo; se zero, escrever 'sem déficit acumulado antes do vencimento' sem afirmar que não há margem. Exibir igualdade entre cum3 e forward_final no término e separar pre_final_deficit de deficit."
  layout_responsive: "Desktop preços e ajustes em duas regiões claramente distintas de unidade; controles próximos e tabela abaixo; mobile empilhar, mantendo rótulos dos dias e sinais. Duas séries acumuladas devem diferir por cor e traço, com legenda persistente."
outputs:
  - {id: quantity, variable: signed_q, label: "Exposição contratada com sinal", unit: "USD", decimals: 0}
  - {id: day1, variable: adj1, label: "Ajuste — dia 1", unit: "BRL", decimals: 2}
  - {id: day2, variable: adj2, label: "Ajuste — dia 2", unit: "BRL", decimals: 2}
  - {id: final, variable: adj3, label: "Ajuste — vencimento", unit: "BRL", decimals: 2}
  - {id: futures-total, variable: cum3, label: "Soma dos ajustes do futuro", unit: "BRL", decimals: 2, emphasis: true}
  - {id: forward-total, variable: forward_final, label: "Acerto do termo no vencimento", unit: "BRL", decimals: 2, emphasis: true}
  - {id: pre-final-deficit, variable: pre_final_deficit, label: "Maior déficit acumulado antes do vencimento", unit: "BRL", decimals: 2}
  - {id: deficit, variable: deficit, label: "Maior déficit acumulado até o vencimento", unit: "BRL", decimals: 2}
behavior:
  update: "Recalcular a trajetória inteira a partir da abertura em 5,00, sem carregar resultados de cenário anterior. Ler preços em centavos para obter diferenças exatas; formatação BRL e sinais somente depois do cálculo. Ao trocar path, a3 e preço inicial continuam idênticos; acertos intermediários e déficit podem mudar, mas cum3 e forward_final não. Ao trocar side, inverter todos os fluxos de preço; déficit é recalculado a partir dos novos acumulados e não apenas invertido. Não calcular nem denominar déficit como margem, necessidade total de financiamento ou chamada de margem. Se a posição já encerra com perda, deficit pode ser maior que pre_final_deficit."
  reset: true
  invalid_input: "Aceitar somente os IDs enumerados de path e side, 1 a 5 contratos inteiros e taxa final 4,70 a 5,30 em centavos múltiplos de 5. Invalidar campos vazios ou fora do domínio sem produzir NaN/Infinity; preservar último cenário válido."
  persistence: false
experiments:
  - action: "Mantenha compra de um contrato e final 5,10. Troque da queda inicial para a alta inicial."
    question: "O lucro final mudou? Quanto variou o maior déficit intermediário?"
    expected_insight: "Resultado final de R$ 1.000 nas duas trajetórias; na queda inicial o maior déficit antes do vencimento é R$ 2.000. Na alta inicial é zero nas hipóteses."
  - action: "Na queda inicial, escolha preço final 5,00."
    question: "Um resultado final zero significa que nunca houve perda financeira intermediária?"
    expected_insight: "Não. O futuro paga R$ 2.000 no primeiro ajuste, recupera R$ 1.000 em cada ajuste seguinte e termina zerado."
  - action: "Escolha venda e trajetória de alta inicial, final 5,10."
    question: "Quem é prejudicado pela alta intermediária?"
    expected_insight: "A posição vendida sofre −R$ 2.000 no dia 1; o resultado final é −R$ 1.000. A distribuição no tempo é outra."
fallback:
  description: "Compra de um contrato de US$ 10.000, abertura 5,00, ajustes 4,80, 4,90, 5,10. Acertos −R$ 2.000, +R$ 1.000 e +R$ 2.000; acumulados −R$ 2.000, −R$ 1.000 e +R$ 1.000. Termo: zero de acerto intermediário e +R$ 1.000 final. Maior déficit antes do vencimento R$ 2.000. Com trajetória alternativa 5,20, 5,10, 5,10, acertos +R$ 2.000, −R$ 1.000 e R$ 0; acumulado final igual e déficit zero."
  default_inputs: {path: early_loss_for_long, side: long, contracts: 1, final_rate: 5.1}
  default_outputs: {a0: 5, a1: 4.8, a2: 4.9, a3: 5.1, signed_q: 10000, adj1: -2000, adj2: 1000, adj3: 2000, cum1: -2000, cum2: -1000, cum3: 1000, forward_final: 1000, deficit: 2000, pre_final_deficit: 2000}
  alternative_text: "O termo tem um acerto final, enquanto o futuro gera acertos nos dias intermediários. As contas nominais terminam iguais para a mesma posição e preço final; o maior déficit de caixa incremental pode ser diferente."
validation:
  numerical_cases:
    - {name: baseline, inputs: {path: early_loss_for_long, side: long, contracts: 1, final_rate: 5.1}, expected: {adj1: -2000, adj2: 1000, adj3: 2000, cum1: -2000, cum2: -1000, cum3: 1000, forward_final: 1000, deficit: 2000, pre_final_deficit: 2000}, tolerance: 0.000001}
    - {name: alternate_path, inputs: {path: early_gain_for_long, side: long, contracts: 1, final_rate: 5.1}, expected: {adj1: 2000, adj2: -1000, adj3: 0, cum3: 1000, forward_final: 1000, deficit: 0, pre_final_deficit: 0}, tolerance: 0.000001}
    - {name: equal_initial_final, inputs: {path: early_loss_for_long, side: long, contracts: 1, final_rate: 5}, expected: {adj1: -2000, adj2: 1000, adj3: 1000, cum3: 0, forward_final: 0, pre_final_deficit: 2000}, tolerance: 0.000001}
    - {name: short_up_path, inputs: {path: early_gain_for_long, side: short, contracts: 1, final_rate: 5.1}, expected: {signed_q: -10000, adj1: -2000, adj2: 1000, adj3: 0, cum3: -1000, forward_final: -1000, deficit: 2000}, tolerance: 0.000001}
    - {name: max_size_end_loss, inputs: {path: early_gain_for_long, side: long, contracts: 5, final_rate: 4.7}, expected: {adj1: 10000, adj2: -5000, adj3: -20000, cum3: -15000, forward_final: -15000, pre_final_deficit: 0, deficit: 15000}, tolerance: 0.000001}
    - {name: max_size_end_gain, inputs: {path: early_loss_for_long, side: long, contracts: 5, final_rate: 5.3}, expected: {adj1: -10000, adj2: 5000, adj3: 20000, cum3: 15000, forward_final: 15000, pre_final_deficit: 10000, deficit: 10000}, tolerance: 0.000001}
    - {name: fractional_step, inputs: {path: early_gain_for_long, side: short, contracts: 2, final_rate: 5.05}, expected: {adj1: -4000, adj2: 2000, adj3: 1000, cum3: -1000, forward_final: -1000, deficit: 4000}, tolerance: 0.000001}
  invariants:
    - "cum3=adj1+adj2+adj3=forward_final=signed_q*(a3-a0), independente de path."
    - "pre_final_deficit=max(0,-cum1,-cum2); deficit=max(pre_final_deficit,-cum3,0). Não são medidas de margem."
    - "Ao trocar lado, acertos e acumulados invertem sinal e deficit é recalculado; dobrar contratos dobra acertos e déficit."
    - "Acertos individuais e acumulados cabem nos domínios fixos dos gráficos. O termo não tem acerto intermediário neste modelo."
  interactions:
    - "Mudar caminho preserva valor final; conferir três acertos de cada trajetória e acumulados corretos, sem ajuste fictício na abertura."
    - "Testar posição vendida e preços finais iguais a abertura e a último ajuste. Acerto de zero é permitido."
    - "Reset retorna à queda inicial, compra de um contrato, final 5,10. Tabela permanece acessível e legendas não dependem exclusivamente de cores."
```

No termo simples sem acerto intermediário, o valor econômico pode variar antes do vencimento, mas o fluxo de liquidação da diferença ainda não ocorreu. Em futuros, o acerto de ganhos e perdas acontece ao longo do tempo, diminuindo a acumulação de resultados não liquidados entre as partes.

Dois contratos com payoff final nominal igual podem ter custos de financiamento e de reinvestimento diferentes, além de diferentes exigências de garantias. Por isso, a igualdade nominal de resultado no exemplo não prova equivalência completa de preço justo ou valor presente entre termo e futuro em todos os mercados, especialmente se os juros variarem e se relacionarem aos movimentos do ativo.

## 6. Base, convergência e estrutura a termo

### O que acontece com a diferença entre spot e futuro?

Em uma data qualquer, o preço à vista de um ativo pode ser R$ 100 e a cotação para o próximo vencimento ser R$ 103.

Nesta aula definiremos a **base** (*basis*) como $b_t=F_t-S_t$, em reais por unidade, com $F_t$ sendo a cotação de um futuro específico e $S_t$ o preço à vista em uma referência comparável, ambos no mesmo instante. Há mercados que definem a base com sinal contrário. O essencial é declarar a convenção.

No vencimento, a convergência ocorre em relação à referência e às condições contratuais pertinentes: para um contrato liquidado pela mesma referência à vista no instante final, a cotação final do futuro corresponde a essa referência no modelo. Não se deve supor igualdade com qualquer preço local, último trade ou outra janela de fixing.

Antes do vencimento, a diferença pode aumentar, diminuir ou mudar de sinal, e isso afeta posições combinadas.

Imagine comprar 100 unidades do ativo à vista por R$ 100 e vender exposição futura equivalente a 100 unidades por R$ 103. Se as duas pontas forem avaliadas depois com spot R$ 110 e futuro R$ 112, o resultado de preço é:

- Long spot: $100(110-100)=+\text{R\$ }1.000$.
- Short futuro: $100(103-112)=-\text{R\$ }900$.
- Resultado combinado: +R$ 100.

A base caiu de R$ 3 para R$ 2 por unidade. A variação de resultado da combinação é $Q(b_0-b_t)$, em que $Q$ é a quantidade comum positiva. Mesmo sem exposição à mudança igual dos dois preços, ainda há exposição ao movimento relativo entre eles.

```aqf-widget
schema_version: "1.0"
id: futures-basis-convergence
type: interactive-chart
title: "Base — quando spot e futuro não se movem juntos"
learning_objective: "Medir o risco de base de uma posição long spot e short futuro e distinguir convergência contratual de resultado líquido de custos."
instruction: "Partindo de spot R$ 100 e futuro R$ 103, altere o spot observado e a diferença futuro − spot. Compare os resultados das duas pernas. Selecione o vencimento para observar a convergência ideal."
data:
  kind: hypothetical
  q_units: 100
  initial_spot_BRL_per_unit: 100
  initial_future_BRL_per_unit: 103
assumptions:
  - "Posição de 100 unidades compradas à vista a R$ 100 e 100 unidades equivalentes vendidas no futuro a R$ 103; não há novos negócios ao alterar o cenário. O ativo e o contrato se referem à mesma unidade e preço de liquidação."
  - "Base definida nesta aula como futuro menos spot. Antes do vencimento, spot e base são entradas independentes; no vencimento ideal, futuro se liquida pelo mesmo spot de referência (base zero, por construção). Não é previsão de trajetória nem garante convergência com qualquer preço de outra venue, instante ou local."
  - "Somente resultados brutos de preço desde a abertura, usando a soma dos ajustes de futuro equivalentes às variações de preço. Carrego, receita do ativo, financiamento, margem, custos e impostos excluídos. O resultado não é lucro de arbitragem líquido nem uma recomendação."
inputs:
  - id: stage
    label: "Momento da avaliação"
    unit: "categoria"
    type: select
    options:
      - {id: before, label: "Antes do vencimento"}
      - {id: maturity, label: "No vencimento (mesma referência)"}
    default: before
  - {id: spot, label: "Preço spot observado", type: slider, unit: "BRL/unidade", min: 80, max: 120, step: 5, default: 110}
  - {id: basis_input, label: "Base antes do vencimento (futuro − spot)", type: slider, unit: "BRL/unidade", min: -6, max: 6, step: 1, default: 2}
model:
  definitions:
    - {symbol: stage, unit: "categoria", meaning: "Avaliação anterior ou no vencimento"}
    - {symbol: spot, unit: "BRL/unidade", meaning: "Preço spot observado"}
    - {symbol: basis_input, unit: "BRL/unidade", meaning: "Base escolhida quando stage=before"}
    - {symbol: q, unit: "unidades", meaning: "Quantidade equivalente de ambas as pontas"}
    - {symbol: s0, unit: "BRL/unidade", meaning: "Preço inicial do spot"}
    - {symbol: f0, unit: "BRL/unidade", meaning: "Preço inicial do futuro vendido"}
    - {symbol: b0, unit: "BRL/unidade", meaning: "Base de entrada"}
    - {symbol: basis, unit: "BRL/unidade", meaning: "Base do cenário atual efetivamente aplicada"}
    - {symbol: future, unit: "BRL/unidade", meaning: "Preço futuro no cenário observado"}
    - {symbol: delta_basis, unit: "BRL/unidade", meaning: "Mudança da base desde a entrada, b-b0"}
    - {symbol: pnl_spot, unit: "BRL", meaning: "Resultado bruto de preço da compra spot"}
    - {symbol: pnl_future, unit: "BRL", meaning: "Resultado bruto de preço da venda de futuro"}
    - {symbol: pnl_total, unit: "BRL", meaning: "Resultado bruto combinado de preço"}
    - {symbol: x, unit: "BRL/unidade", meaning: "Base hipotética em cada ponto da curva de resultado"}
    - {symbol: basis_curve, unit: "BRL", meaning: "Resultado combinado como função da base"}
  expressions:
    - {target: q, formula: "100"}
    - {target: s0, formula: "100"}
    - {target: f0, formula: "103"}
    - {target: b0, formula: "f0-s0"}
    - {target: basis, algorithm: "Se stage=maturity, 0; se stage=before, basis_input."}
    - {target: future, formula: "spot+basis"}
    - {target: delta_basis, formula: "basis-b0"}
    - {target: pnl_spot, formula: "q*(spot-s0)"}
    - {target: pnl_future, formula: "q*(f0-future)"}
    - {target: pnl_total, formula: "pnl_spot+pnl_future"}
    - {target: x, algorithm: "Todos os valores inteiros de -6 a +6 inclusive."}
    - {target: basis_curve, formula: "q*(b0-x)"}
visualization:
  kind: basis-comparison
  layout: "Painel superior de preços: comparativo visual por pontos ligados ou duas colunas de entrada (S0=100, F0=103) e cenário (spot, future), mesma escala explícita de 70 a 130 BRL/unidade. Rotular separações verticais ou horizontais com b0 e basis, incluindo sinal e unidade; se zero usar marcador compartilhado, sem espaçamento falso. Não interpretar entrada e cenário como série cronológica contínua ou prever preços entre datas. Três métricas alinhadas com pnl_spot, pnl_future e pnl_total, sinais claros; barras divergentes opcionais em eixo fixo -3000 a +3000 BRL. Gráfico cartesiano secundário: resultado combinado como função da base, independente de spot no modelo; x domínio [-6,6], unidade BRL/unidade, y domínio [-350,950], unidade BRL, linha basis_curve, marcador na basis efetiva, referências de zero na base de entrada b0=3 e convergência b=0. Antes do vencimento mostrar a curva como cenários; em maturity marcar somente o estado de base zero possível no instante final, com a curva de sensibilidade anterior tracejada e identificada como comparação, não cenários de base no vencimento. Mobile empilha painéis e mantém valores acessíveis."
  interpretation: "Rotular base positiva quando future>spot, negativa quando future<spot; isso descreve a diferença entre um futuro e o spot. Evitar confundir com formato de toda a curva de vencimentos."
outputs:
  - {id: spot, variable: spot, label: "Spot observado", unit: "BRL/unidade", decimals: 2}
  - {id: future, variable: future, label: "Futuro observado", unit: "BRL/unidade", decimals: 2}
  - {id: initial-basis, variable: b0, label: "Base de entrada", unit: "BRL/unidade", decimals: 2}
  - {id: current-basis, variable: basis, label: "Base atual (futuro − spot)", unit: "BRL/unidade", decimals: 2}
  - {id: delta-basis, variable: delta_basis, label: "Variação da base", unit: "BRL/unidade", decimals: 2}
  - {id: spot-pnl, variable: pnl_spot, label: "Resultado long spot", unit: "BRL", decimals: 2}
  - {id: future-pnl, variable: pnl_future, label: "Resultado short futuro", unit: "BRL", decimals: 2}
  - {id: total, variable: pnl_total, label: "Resultado combinado de preço", unit: "BRL", decimals: 2, emphasis: true}
behavior:
  update: "Cada controle representa um novo cenário sobre as duas operações originais. Antes do vencimento, preparar basis=basis_input; no vencimento, desativar controle basis_input, preservar seu último valor para retorno ao estágio anterior e aplicar basis=0; future=spot. Mostrar explicação da convergência na mesma referência. Alterar spot com base fixa muda as contribuições opostas sem alterar pnl_total. Alterar stage não cria operação de fechamento nem funding. Mostrar valores brutos, nunca 'arbitragem sem risco' a partir do resultado positivo de convergência."
  reset: true
  invalid_input: "stage before/maturity; spot de 80 a 120 em passos de 5; basis_input inteiro de -6 a 6. Erro mantém o último cenário válido; controle desativado no vencimento não pode sobrescrever basis efetiva."
  persistence: false
experiments:
  - action: "Antes do vencimento mantenha base=2 e alterne spot entre R$ 80 e R$ 120."
    question: "Por que os resultados individuais mudam muito, mas o combinado fica igual?"
    expected_insight: "As posições têm quantidades e sinais opostos; mudanças comuns de preço se cancelam. Resultado combinado R$ 100 porque b0-b=1."
  - action: "Mantenha spot R$ 110 e aumente a base de 2 para 5."
    question: "O que acontece com o resultado apesar de o spot não se mover?"
    expected_insight: "O futuro sobe de R$ 112 para R$ 115 e a ponta vendida perde mais. Resultado combinado passa de +R$ 100 para −R$ 200."
  - action: "Escolha 'No vencimento' e alterne o spot."
    question: "Por que o resultado combinado de preço permanece R$ 300?"
    expected_insight: "A mesma referência de liquidação implica base zero no cenário ideal. A diferença de entrada de R$ 3 multiplicada por 100 unidades permanece, mas custos e carrego não foram descontados."
fallback:
  description: "Compra de 100 unidades spot a R$ 100 e venda futura a R$ 103. Antes do vencimento, spot R$ 110 e base +R$ 2; futuro R$ 112. P&L spot +R$ 1.000, futuro −R$ 900, combinado +R$ 100, equivalente a 100 × (3−2). No vencimento ideal, base efetiva zero e resultado bruto combinado +R$ 300 para qualquer spot desse domínio, sem carrego e custos."
  default_inputs: {stage: before, spot: 110, basis_input: 2}
  default_outputs: {b0: 3, basis: 2, future: 112, delta_basis: -1, pnl_spot: 1000, pnl_future: -900, pnl_total: 100}
  alternative_text: "A base muda de R$ 3 para R$ 2; a posição comprada no spot e vendida no futuro ganha R$ 100. Alterar os preços juntos não muda o total com base fixa; no vencimento ideal a base zero fixa o resultado bruto."
validation:
  numerical_cases:
    - {name: baseline, inputs: {stage: before, spot: 110, basis_input: 2}, expected: {b0: 3, basis: 2, future: 112, delta_basis: -1, pnl_spot: 1000, pnl_future: -900, pnl_total: 100}, tolerance: 0.000001}
    - {name: same_basis_low_spot, inputs: {stage: before, spot: 80, basis_input: 2}, expected: {future: 82, pnl_spot: -2000, pnl_future: 2100, pnl_total: 100}, tolerance: 0.000001}
    - {name: wider_basis, inputs: {stage: before, spot: 110, basis_input: 5}, expected: {future: 115, delta_basis: 2, pnl_future: -1200, pnl_total: -200}, tolerance: 0.000001}
    - {name: unchanged_basis, inputs: {stage: before, spot: 120, basis_input: 3}, expected: {future: 123, delta_basis: 0, pnl_spot: 2000, pnl_future: -2000, pnl_total: 0}, tolerance: 0.000001}
    - {name: negative_basis, inputs: {stage: before, spot: 80, basis_input: -6}, expected: {future: 74, delta_basis: -9, pnl_spot: -2000, pnl_future: 2900, pnl_total: 900}, tolerance: 0.000001}
    - {name: maximum_basis, inputs: {stage: before, spot: 120, basis_input: 6}, expected: {future: 126, delta_basis: 3, pnl_spot: 2000, pnl_future: -2300, pnl_total: -300}, tolerance: 0.000001}
    - {name: maturity_ignores_input_basis, inputs: {stage: maturity, spot: 110, basis_input: 6}, expected: {basis: 0, future: 110, pnl_spot: 1000, pnl_future: -700, pnl_total: 300}, tolerance: 0.000001}
    - {name: maturity_lower_spot, inputs: {stage: maturity, spot: 80, basis_input: -6}, expected: {basis: 0, future: 80, pnl_spot: -2000, pnl_future: 2300, pnl_total: 300}, tolerance: 0.000001}
  invariants:
    - "future=spot+basis; pnl_total=pnl_spot+pnl_future=q*(b0-basis)."
    - "Com base fixa, resultado combinado independe de spot; aumento da base de R$ 1 reduz pnl_total em R$ 100."
    - "stage=maturity implica basis=0 e pnl_total=300 independentemente de basis_input e spot. Ao retornar a before, recuperar basis_input válido previamente selecionado."
    - "Preços, contribuições de P&L e curva de resultado respeitam seus domínios de visualização. Base pode ser negativa, mesmo com preços positivos."
  interactions:
    - "Testar base negativa, zero e positiva, e alternar stage. Controle de base desativado no vencimento; o marcador usa zero real."
    - "Se spot muda mas base efetiva não, marcador no gráfico de resultado por base permanece fixo."
    - "Reset retorna ao momento antes do vencimento, spot 110 e base 2. Exibir sinais e unidades, sem depender de hover."
```

### Diferentes vencimentos: uma curva, não um único futuro

Em um mesmo instante, pode haver cotações para vários vencimentos da mesma referência. É a **estrutura a termo** (*term structure*). Por exemplo, considerando o mesmo ativo e condições comparáveis:

| Referência | Cotação |
|---|---:|
| Spot | R$ 100 |
| Futuro de 1 mês | R$ 101 |
| Futuro de 3 meses | R$ 103 |
| Futuro de 6 meses | R$ 105 |

Uma curva ascendente de futuros é usualmente descrita como *contango*; uma curva descendente, de *backwardation*. Os termos também são utilizados, em determinados mercados, para descrever futuro acima ou abaixo do spot. É importante especificar o vencimento e quais preços estão sendo comparados.

A curva é uma fotografia dos preços negociáveis para datas diferentes **hoje**, não uma trajetória prevista do spot ao longo do tempo. Um contrato com cotação de R$ 105 daqui a seis meses não promete que o spot chegará a R$ 105 naquela data.

### Rolagem: manter uma exposição além de um vencimento

Perto do vencimento, uma mesa pode desejar manter a exposição sem ir até a liquidação final. A rolagem (*roll*) consiste em fechar a posição no vencimento atual e abrir outra no vencimento escolhido.

Imagine uma posição comprada em 100 unidades equivalentes de futuro, aberta a R$ 100. Ela é encerrada no vencimento próximo a R$ 103. Abre-se simultaneamente uma nova compra no vencimento seguinte, a R$ 106.

O contrato encerrado gerou R$ 300 de resultado bruto acumulado. A nova posição tem sua própria referência de entrada, R$ 106. A diferença de R$ 3 entre as cotações é um *calendar spread*, não um pagamento automático de R$ 300 ao abrir o novo futuro. Pode afetar os resultados da estratégia ao longo dos próximos períodos de manutenção e rolagem, dependendo de como os preços evoluem. O custo econômico de sustentar a exposição e o papel da inclinação da curva serão discutidos com carrego.

Em uma ordem de rolagem, executar apenas a ponta de fechamento ou apenas a ponta de abertura pode deixar, temporariamente, uma exposição diferente da desejada. Algumas venues oferecem negociação de spreads de calendário para combinar as duas pontas. A execução, o resultado e o risco devem ser avaliados por quantidade e vencimento corretos.

> **Quant Perspective** — Um sistema precisa tratar cada vencimento como instrumento distinto, converter preço e quantidade conforme o multiplicador, registrar execuções, obter a referência de ajuste e reconhecer os fluxos financeiros efetivos. Somar o ajuste diário já liquidado com a variação acumulada desde a abertura como se ambos fossem ganhos diferentes duplicaria o P&L. Fechar um vencimento não fecha automaticamente o outro.

## 7. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "O valor nocional é o preço pago pelo futuro." | Nocional é escala econômica. Preço, depósito de margem, ajustes e valor de mercado são distintos. |
| "Se o termo tem valor positivo, já recebi esse lucro." | O valor pode ser uma avaliação do direito econômico remanescente sem acerto imediato. |
| "Mesmo payoff final implica mesmos fluxos e preço justo idêntico." | Ajustes intermediários, taxas e garantias afetam o caixa e podem influenciar o preço justo. |
| "O preço futuro expressa a previsão do spot no vencimento." | A estrutura a termo reflete preços negociáveis e fatores de carrego, não apenas expectativas. |
| "Base zero significa que qualquer risco desapareceu." | A convergência depende da referência e das condições contratadas; custos, liquidez e outros riscos podem permanecer. |
| "A diferença de preços na rolagem já é um prejuízo ou ganho realizado." | O contrato encerrado tem seu resultado; o novo tem outra referência de entrada. O spread não é, por si só, acerto de resultado. |

## 8. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Use os contratos hipotéticos e as convenções explicitadas em cada enunciado; ignore custos, juros sobre saldos e impostos, exceto quando indicados."
questions:
  - id: ndf-delivery
    type: single-choice
    learning_objective: "Distinguir acerto financeiro de entrega do ativo subjacente."
    prompt: "Uma empresa compra um NDF de US$ 20.000 a 5,00 BRL/USD, com liquidação exclusivamente financeira em BRL. O fixing final é 5,20. Qual afirmação está correta sob a fórmula Q(S_T−K)?"
    options:
      - {id: a, label: "Ela recebe US$ 20.000 e paga R$ 100.000 no NDF."}
      - {id: b, label: "Ela recebe R$ 4.000 de acerto; se precisar dos dólares, ainda terá de comprá-los."}
      - {id: c, label: "O NDF gera um pagamento de R$ 104.000 pela contraparte."}
    answer:
      correct_ids: [b]
      explanation: "20.000 × (5,20 − 5,00) = R$ 4.000. A liquidação por diferença não transfere o nocional em moeda estrangeira."
    feedback:
      correct: "Exato. Exposição cambial e aquisição da moeda são operações distintas."
      incorrect: "Não multiplique a quantidade pela taxa inteira: no acerto por diferença usa-se a variação em relação à taxa contratada."
  - id: forward-price-vs-value
    type: numeric
    learning_objective: "Avaliar um termo existente usando novo preço compatível e fator de desconto."
    prompt: "Um termo comprado sobre 10.000 unidades tem preço contratado R$ 8/unidade. Hoje, um novo termo perfeitamente comparável é cotado a R$ 8,30/unidade; o fator de desconto até o vencimento é 0,95. Qual o valor atual da posição antiga, em reais e com sinal?"
    answer:
      expected_value: 2850
      unit: "BRL"
      tolerance: 0.000001
      explanation: "O ganho travável na data final é 10.000 × (8,30 − 8,00) = R$ 3.000. A valor presente: 3.000 × 0,95 = +R$ 2.850."
    feedback:
      correct: "Correto. O contrato antigo conserva K; use a cotação nova e desconte a diferença futura."
      incorrect: "Não calcule o nocional. Calcule a diferença entre o novo preço contratável e K, vezes quantidade e fator de desconto."
  - id: multiplier-and-tick
    type: numeric
    learning_objective: "Converter unidade de cotação para P&L com multiplicador de contrato."
    prompt: "Um futuro de dólar tem tamanho US$ 10.000 e cotação em BRL por US$ 1.000. Três contratos comprados a 5.200,0 são encerrados a 5.207,5. Qual o resultado bruto de preço acumulado, em reais?"
    answer:
      expected_value: 225
      unit: "BRL"
      tolerance: 0.000001
      explanation: "O tamanho é dez blocos de US$ 1.000 por contrato. 3 × 10 × (5.207,5 − 5.200,0) = R$ 225."
    feedback:
      correct: "Exato. A diferença de 7,5 pontos vale R$ 75 por contrato."
      incorrect: "Observe que a cotação é por mil dólares, não por um dólar. Determine o número de blocos por contrato."
  - id: futures-adjustment
    type: numeric
    learning_objective: "Calcular ajuste diário de uma posição vendida."
    prompt: "Uma posição vendida de 4 contratos, cada um com multiplicador de 100 unidades, é carregada de um dia para o outro. O ajuste anterior foi R$ 50 por unidade e o de hoje R$ 52,50. Qual é o ajuste financeiro de hoje, em reais e com sinal?"
    answer:
      expected_value: -1000
      unit: "BRL"
      tolerance: 0.000001
      explanation: "N = −4. Ajuste = −4 × 100 × (52,50−50,00) = −R$ 1.000."
    feedback:
      correct: "Correto. A alta do preço prejudica a posição vendida."
      incorrect: "Aplique a quantidade assinada e o multiplicador à diferença entre preços de ajuste."
  - id: path-risk
    type: single-choice
    learning_objective: "Distinguir resultado final e fluxo financeiro acumulado ao longo da trajetória."
    prompt: "Dois futuros comprados, de mesma escala e abertura, acabam exatamente no preço inicial, mas um deles passa por uma forte queda intermediária. Qual conclusão vale no modelo de ajustes diários?"
    options:
      - {id: a, label: "Ambos podem terminar com resultado nominal zero, mas a queda intermediária pode exigir acertos negativos antes da recuperação."}
      - {id: b, label: "Se terminam no preço inicial, nenhum deles terá pagamentos ou recebimentos em datas intermediárias."}
      - {id: c, label: "O contrato que caiu antes deve sempre terminar com uma perda nominal maior."}
    answer:
      correct_ids: [a]
      explanation: "A soma dos ajustes de posição constante depende da diferença entre preço final e inicial, mas os ajustes individuais dependem da trajetória. Pode haver necessidade intermediária de recursos."
    feedback:
      correct: "Isso. Fluxos no tempo têm relevância econômica e operacional."
      incorrect: "Considere os pagamentos diários, não apenas o último preço."
  - id: basis-risk
    type: numeric
    learning_objective: "Calcular resultado combinado de spot e futuro pela mudança da base."
    prompt: "Uma mesa comprou 200 unidades à vista a R$ 90 e vendeu exposição futura equivalente a 200 unidades a R$ 94. Fecha ambas as pontas quando spot está a R$ 95 e futuro a R$ 101. Defina base como futuro menos spot. Qual resultado bruto combinado em reais?"
    answer:
      expected_value: -400
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Spot: +200 × (95 − 90) = +R$ 1.000. Futuro: 200 × (94 − 101) = −R$ 1.400. Total −R$ 400, ou 200 × (4 − 6)."
    feedback:
      correct: "Exato. A base aumentou, prejudicando a combinação long spot/short futuro."
      incorrect: "Calcule as duas pernas com seus sinais ou use quantidade vezes base de entrada menos base de saída."
  - id: curve-interpretation
    type: single-choice
    learning_objective: "Interpretar estrutura a termo sem tratá-la como previsão certa."
    prompt: "Em um dado momento, os futuros com diferentes vencimentos são cotados cada vez mais caros quanto mais distantes estão. O que essa informação permite afirmar?"
    options:
      - {id: a, label: "O preço spot certamente seguirá exatamente essa trajetória."}
      - {id: b, label: "A curva ascendente representa preços de vencimentos diferentes no presente; fatores de carrego podem contribuir para sua forma."}
      - {id: c, label: "Todas as posições compradas já têm lucro igual à diferença entre o futuro mais longo e o mais curto."}
    answer:
      correct_ids: [b]
      explanation: "Estrutura a termo compara preços simultâneos de vencimentos distintos. Não é uma série temporal do preço spot nem uma conta de P&L realizada."
    feedback:
      correct: "Correto. Compare os preços e suas respectivas datas, e não os trate como previsão garantida."
      incorrect: "Pense se estamos observando datas futuras no mercado hoje ou preços spot que ainda não ocorreram."
  - id: roll
    type: single-choice
    learning_objective: "Distinguir P&L do contrato encerrado e nova referência de entrada."
    prompt: "Uma posição comprada em um futuro foi iniciada a 100 e encerrada a 104. A mesa rolou para o contrato seguinte, comprando a 107. Qual descrição está correta?"
    options:
      - {id: a, label: "O P&L acumulado do contrato antigo é 1 por unidade, porque 107−104 deve ser subtraído imediatamente de 104−100."}
      - {id: b, label: "A nova posição conserva 100 como referência para o seu próximo ajuste."}
      - {id: c, label: "O contrato antigo obteve P&L bruto de 4 por unidade; a compra nova tem preço de entrada 107, com seus próprios ajustes."}
    answer:
      correct_ids: [c]
      explanation: "O encerramento termina a exposição antiga. A nova operação começa em outro contrato; o spread entre vencimentos é relevante para a estratégia de rolagem, mas não equivale a uma perda realizada automática no instante da abertura."
    feedback:
      correct: "Isso. Faça o controle de posição e preços por vencimento."
      incorrect: "Separe o resultado da posição encerrada da referência do novo contrato."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: b, 2850, 225, -1000, a, -400, b, c. Usar tolerância absoluta indicada nas respostas numéricas."
  - "Aceitar sinal negativo e decimal inequívoco em pt-BR ou com ponto; campo vazio não é zero. Exibir unidades junto aos campos."
  - "Feedback e justificativa apenas após tentativa explícita; permitir nova tentativa; não revelar resposta previamente."
  - "Fallback e impressão mantêm perguntas e gabarito separados."
```

## 9. Key Takeaways

- Termos e futuros podem criar exposição linear semelhante, com diferentes condições de negociação, compensação, garantias e fluxos de caixa.
- O preço contratado de um termo não é sua cotação de reposição nem o seu valor de mercado. O valor do contrato existente considera a diferença econômica e a data do fluxo.
- O resultado acumulado de posição futura constante é a soma dos ajustes. Sua trajetória interessa ao caixa, mesmo que a diferença entre preços inicial e final seja a mesma.
- Base é uma diferença de preços definidos e comparáveis; convergência depende da referência contratual. Estrutura a termo é uma fotografia de preços para diferentes datas.
- Rolagem envolve encerrar uma posição e abrir outra, com controle de preço, quantidade e vencimento. O nocional não é o dinheiro pago nem a perda máxima.

**Próxima aula — Carrego e custo de funding:** vamos formalizar por que adquirir e manter uma exposição tem custo ou benefício econômico e como isso conecta spot, termos e futuros.

## 10. Referências

- B3. [Futuro Míni de Taxa de Câmbio de Reais por Dólar Comercial](https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/moedas/futuro-mini-de-taxa-de-cambio-de-reais-por-dolar-comercial.htm?bamp-skip-redirect=1). Fonte pública das características de WDO (tamanho, cotação e variação mínima; consulta em 28/12/2026).
- CME Group. [Futures Contracts Compared to Forwards](https://www.cmegroup.com/education/courses/introduction-to-futures/futures-contracts-compared-to-forwards?hideAddThisExt=y&hideFooter=y&hideHeader=y). Estrutura econômica e operacional de termos e futuros, entendidas como características típicas.
- BIS Data Portal. [Glossary — Non-deliverable forwards](https://data.bis.org/help/glossary?item=Non-deliverable+forwards). Definição de NDF por liquidação financeira sem entrega das duas moedas.
- CFA Institute. [Pricing and Valuation of Forward Commitments](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/pricing-and-valuation-of-forward-commitments). Relações entre preço, valor, fluxos equivalentes e ausência de arbitragem em contratos a termo, futuros e swaps; leitura introdutória.
- CME Group. [Mark-to-Market](https://www.cmegroup.com/education/courses/introduction-to-futures/mark-to-market). Preços de ajuste e mecanismo de liquidação periódica de resultados de futuros.
- CME Group. [Learn about Grain Convergence](https://www.cmegroup.com/education/courses/introduction-to-agriculture/grains-oilseeds/learn-about-grain-convergence). Exemplo de convergência condicionada à referência e às características do ativo físico; convenção de base da aula explicitamente definida.
- CME Group. [Rolling an Equity Position Using Spreads](https://www.cmegroup.com/education/courses/understanding-futures-spreads/rolling-an-equity-position-using-spreads). Encerramento e reabertura em diferentes vencimentos; uso de spreads de calendário.

<!-- AUTHOR: Aula 08 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema 1.0. Preços e trajetórias hipotéticos; somente as características declaradas de WDO foram consultadas em fonte pública em 28/12/2026. Os modelos não reproduzem contratos reais nem usam dados ao vivo. Convenção b=F−S; cenários brutos antes de custos e carrego. Fonte Markdown canônica para revisão; implementação e QA visual HTML posteriores. -->
