---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 3
week_title: "Banking & Treasury"
lesson_number: 14
lesson_id: "aqf-w03-l14"
title: "Mercado de câmbio e pagamentos internacionais"
version: "0.1.0"
status: "draft"
guiding_question: "Como transformar uma obrigação em uma moeda em um pagamento realizado em outra, administrando preço, posição e disponibilidade de recursos?"
prerequisites: ["aqf-w01-l02", "aqf-w01-l03", "aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l06", "aqf-w02-l08", "aqf-w02-l09", "aqf-w03-l11", "aqf-w03-l12", "aqf-w03-l13"]
learning_objectives:
  - "Interpretar cotações cambiais, bid/ask, inversão de pares e taxas cruzadas."
  - "Distinguir câmbio à vista, forward, NDF e FX swap, relacionando cada instrumento à finalidade econômica."
  - "Explicar como uma transferência internacional combina conversão de moeda, contas, mensagens e liquidação."
  - "Decompor o custo efetivo de uma remessa e relacionar o preço contratado ao hedge da instituição."
  - "Distinguir risco cambial, risco de liquidação e necessidade de funding em cada moeda."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 25
next_lesson_id: "aqf-w03-l15"
tags: ["FX", "câmbio", "cross rates", "payments", "correspondent banking", "nostro", "settlement", "funding"]
---

# Mercado de câmbio e pagamentos internacionais

## 1. Motivação — Paguei em reais. Como alguém recebeu em dólares?

Uma empresa brasileira comprou um equipamento de um fornecedor americano por US$ 10.000. Ela tem reais em sua conta bancária, mas a fatura exige dólares. A instituição contratada oferece uma taxa de R$ 5,10 por dólar: em um exemplo sem tarifas adicionais, o cliente desembolsa R$ 51.000.

Algum tempo depois, o fornecedor recebe US$ 10.000. O que aconteceu entre esses dois momentos?

- Alguém precificou a troca de reais por dólares e assumiu a obrigação de entregar a moeda.
- Alguém organizou a disponibilidade dos dólares e a movimentação de saldos entre instituições.
- Alguém verificou se o pagamento realmente chegou ao destino.

Essas funções podem ser desempenhadas pela mesma instituição, mas não são a mesma operação econômica. O câmbio resolve **em qual proporção trocar moedas**; a infraestrutura de pagamentos resolve **como cumprir a obrigação de entrega**; a tesouraria garante **que haja recursos na moeda certa, no lugar certo e no momento certo**.

A aula conecta os três problemas. Todos os valores e instituições dos exemplos são fictícios.

## 2. Objetivos de aprendizagem

- Interpretar cotações cambiais, bid/ask, inversão de pares e taxas cruzadas.
- Distinguir câmbio à vista, forward, NDF e FX swap, relacionando cada instrumento à finalidade econômica.
- Explicar como uma transferência internacional combina conversão de moeda, contas, mensagens e liquidação.
- Decompor o custo efetivo de uma remessa e relacionar o preço contratado ao hedge da instituição.
- Distinguir risco cambial, risco de liquidação e necessidade de funding em cada moeda.

**Pré-requisitos:** moeda e juros, estrutura do sistema financeiro, microestrutura, posições e P&L, mercado à vista, contratos a termo, carrego, balanço, tesouraria e market making.

## 3. O mercado de câmbio: o preço de uma moeda em outra

Moedas cumprem funções semelhantes em economias diferentes, mas não são intercambiáveis na proporção de um para um. O mercado de câmbio (foreign exchange, ou FX) permite trocar poder de compra denominado em uma moeda por poder de compra denominado em outra.

Importadores precisam pagar fornecedores, exportadores recebem recursos do exterior, investidores compram ativos em outras moedas, pessoas enviam dinheiro a familiares e instituições administram seus passivos e posições. Esses fluxos, somados às mudanças de expectativas de juros, inflação, crescimento e risco, pressionam a oferta e a demanda por diferentes moedas.

O mercado global de FX é predominantemente de balcão (OTC): bancos, instituições financeiras, clientes e provedores de liquidez negociam por múltiplos canais, incluindo RFQ e plataformas eletrônicas. Também existem instrumentos de câmbio negociados em bolsas, como contratos futuros. Não há um único livro global em que todas as operações de todas as moedas ocorram.

### Como ler um par de moedas?

Na convenção de mercado, o par USD/BRL tem USD como moeda-base e BRL como moeda de cotação. A taxa de 5,10 significa **5,10 BRL por 1 USD**, não o contrário.

| Par | Exemplo | Significado |
|---|---:|---|
| USD/BRL | 5,10 | Um dólar custa R$ 5,10. |
| EUR/USD | 1,10 | Um euro custa US$ 1,10. |
| EUR/BRL | 5,61 | Um euro custa R$ 5,61. |

Uma posição comprada em USD/BRL representa exposição favorável à valorização do USD frente ao BRL; em uma troca financiada pelas duas moedas, compra-se USD e vende-se BRL. Se o par sobe de 5,00 para 5,20, o dólar se valorizou 4% em reais. Em sentido inverso, o real passou de 0,20 USD para aproximadamente 0,1923 USD: desvalorização de 3,85%. As variações percentuais das taxas recíprocas não são simétricas.

Agora introduza preços executáveis. Suponha um dealer cotando USD/BRL a 4,99 / 5,01.

- No **bid** (4,99), a instituição compra USD e vende BRL. O cliente que vende US$ 1.000 recebe R$ 4.990.
- No **ask** (5,01), a instituição vende USD e compra BRL. O cliente que compra US$ 1.000 paga R$ 5.010.

O mid de 5,00 é uma referência, não garantia de execução. A PTAX, no caso brasileiro, é uma referência divulgada pelo Banco Central com metodologia própria; também não é uma cotação obrigatória disponível para negociar. Expressões usuais como dólar comercial e dólar turismo descrevem contextos de operação, não moedas diferentes. Taxa, volume, prazo, forma de entrega e custos podem variar.

### Inversão e taxas cruzadas

Ao inverter um par, é necessário inverter também os lados. Se um dealer compra USD por 4,99 BRL e vende USD por 5,01 BRL, seu bid de BRL/USD é $1/5{,}01$ USD por BRL e seu ask é $1/4{,}99$. Comprar a moeda de cotação equivale a vender a antiga moeda-base.

Imagine agora que haja liquidez em EUR/USD e USD/BRL, mas nenhuma cotação direta disponível em EUR/BRL. É possível construir um **cross rate** (taxa cruzada) usando o USD como intermediário.

Com cotações EUR/USD de 1,0998 / 1,1002 e USD/BRL de 4,995 / 5,005, em montantes compatíveis e para a mesma data de liquidação:

- Para comprar EUR com BRL, o cliente primeiro compra USD com BRL no ask 5,005 e depois compra EUR com USD no ask 1,1002. Custo: $5{,}005\times1{,}1002=5{,}506501$ BRL/EUR.
- Para vender EUR por BRL, vende EUR no bid 1,0998 USD/EUR e os USD recebidos no bid 4,995 BRL/USD. Receita: $1{,}0998\times4{,}995=5{,}493501$ BRL/EUR.

A unidade USD cancela-se no produto. A taxa intermediária de referência (produto dos mids, 5,50) não é o preço de uma execução. Na prática, a instituição pode usar uma cotação direta ou uma rota sintética, com diferenças de tamanho, prazo, custo e risco de executar uma perna sem completar a outra.

```aqf-widget
schema_version: '1.0'
id: executable-fx-cross
type: financial-simulator
title: Como comprar ou vender EUR usando USD como intermediário?
learning_objective: Calcular bid e ask sintéticos, inverter lados corretamente e reconciliar fluxos nas três moedas.
instruction: Altere a referência USD/BRL, o meio-spread desta perna e o lado do cliente. Siga a rota e compare referência,
  preço executável e cotação inversa.
data:
  kind: hypothetical
  eur_usd_bid: 1.0998
  eur_usd_ask: 1.1002
  eur_quantity: 10000
  eur_usd_reference: 1.1
assumptions:
- Taxas em unidades de moeda de cotação por uma unidade da moeda-base. EUR/USD fixo em 1,0998 / 1,1002 USD/EUR.
  USD/BRL calculado simetricamente ao redor da referência usd_mid, com meio-spread em bps dessa referência.
- Lado buy-eur = cliente compra EUR com BRL; sell-eur = vende EUR por BRL. Bid e ask são do ponto de vista do dealer.
  Quantidade fixa EUR 10.000; as duas pernas estão disponíveis integralmente na mesma data-valor.
- Não há tarifas, arredondamento de lotes, risco temporal, impacto, funding ou tributos. A taxa cruzada é uma rota
  hipotética executável sob estas premissas, não uma oferta direta, não uma garantia de execução real.
- O produto dos mids serve como referência sem spread (não necessariamente o mid aritmético da cotação cruzada).
  Cálculo nos dois lados mesmo quando só um é selecionado.
inputs:
- id: usd_mid
  label: Referência USD/BRL
  type: slider
  unit: BRL/USD
  min: 4.5
  max: 6.0
  step: 0.1
  default: 5.0
- id: usd_half_bps
  label: Meio-spread USD/BRL
  type: slider
  unit: bps da referência
  min: 0
  max: 20
  step: 5
  default: 10
- id: side
  label: Operação desejada pelo cliente
  type: select
  unit: lado
  options:
  - id: buy-eur
    label: Comprar EUR com BRL
  - id: sell-eur
    label: Vender EUR por BRL
  default: buy-eur
model:
  definitions:
  - symbol: usd_mid
    unit: BRL/USD
    meaning: Referência USD/BRL
  - symbol: usd_half_bps
    unit: bps
    meaning: Meio-spread relativo da perna USD/BRL
  - symbol: side
    unit: lado
    meaning: Direção do cliente
  - symbol: eur_bid
    unit: USD/EUR
    meaning: Bid fixo EUR/USD
  - symbol: eur_ask
    unit: USD/EUR
    meaning: Ask fixo EUR/USD
  - symbol: eur_qty
    unit: EUR
    meaning: Quantidade absoluta de EUR
  - symbol: usd_half_abs
    unit: BRL/USD
    meaning: Meio-spread unitário
  - symbol: usd_bid
    unit: BRL/USD
    meaning: Bid USD/BRL
  - symbol: usd_ask
    unit: BRL/USD
    meaning: Ask USD/BRL
  - symbol: cross_ref
    unit: BRL/EUR
    meaning: Produto das referências
  - symbol: cross_bid
    unit: BRL/EUR
    meaning: Bid sintético EUR/BRL
  - symbol: cross_ask
    unit: BRL/EUR
    meaning: Ask sintético EUR/BRL
  - symbol: inv_bid
    unit: EUR/BRL
    meaning: Bid de BRL/EUR (moeda-base BRL, cotação em EUR)
  - symbol: inv_ask
    unit: EUR/BRL
    meaning: Ask de BRL/EUR (moeda-base BRL, cotação em EUR)
  - symbol: cross_spread
    unit: BRL/EUR
    meaning: Ask menos bid sintéticos
  - symbol: selected_rate
    unit: BRL/EUR
    meaning: Taxa usada na rota selecionada
  - symbol: usd_amount
    unit: USD
    meaning: Magnitude do fluxo intermediário (entra e sai integralmente)
  - symbol: brl_amount
    unit: BRL
    meaning: Magnitude do desembolso ou receita do cliente
  - symbol: ref_amount
    unit: BRL
    meaning: Contravalor do EUR pela referência sem spread
  - symbol: spread_cost
    unit: BRL
    meaning: Custo relativo à referência, positivo para ambos os lados
  - symbol: brl_client_flow
    unit: BRL
    meaning: Fluxo líquido de BRL do cliente (positivo recebido)
  - symbol: eur_client_flow
    unit: EUR
    meaning: Fluxo líquido de EUR do cliente (positivo recebido)
  expressions:
  - target: eur_bid
    formula: '1.0998'
  - target: eur_ask
    formula: '1.1002'
  - target: eur_qty
    formula: '10000'
  - target: usd_half_abs
    formula: usd_mid*usd_half_bps/10000
  - target: usd_bid
    formula: usd_mid-usd_half_abs
  - target: usd_ask
    formula: usd_mid+usd_half_abs
  - target: cross_ref
    formula: 1.10*usd_mid
  - target: cross_bid
    formula: eur_bid*usd_bid
  - target: cross_ask
    formula: eur_ask*usd_ask
  - target: inv_bid
    formula: 1/cross_ask
  - target: inv_ask
    formula: 1/cross_bid
  - target: cross_spread
    formula: cross_ask-cross_bid
  - target: selected_rate
    formula: cross_ask if side == 'buy-eur' else cross_bid
  - target: usd_amount
    formula: eur_qty*(eur_ask if side == 'buy-eur' else eur_bid)
  - target: brl_amount
    formula: eur_qty*selected_rate
  - target: ref_amount
    formula: eur_qty*cross_ref
  - target: spread_cost
    formula: brl_amount-ref_amount if side == 'buy-eur' else ref_amount-brl_amount
  - target: brl_client_flow
    formula: -brl_amount if side == 'buy-eur' else brl_amount
  - target: eur_client_flow
    formula: eur_qty if side == 'buy-eur' else -eur_qty
visualization:
  kind: fx-conversion-route
  layout: 'Painel de cotações em tabela com linhas EUR/USD (USD por EUR), USD/BRL (BRL por USD), EUR/BRL sintético
    (BRL por EUR), BRL/EUR inverso (EUR por BRL); colunas bid, ask, unidade; marcar nas três primeiras linhas o
    lado efetivamente usado na rota (inverso apenas informativo). Exibir bid/ask com 6 casas; cross_ref separado
    e rotulado produto dos mids, sem insinuar preço executável. Abaixo, diagrama de três cartões de moedas, BRL
    → USD → EUR para buy-eur; EUR → USD → BRL para sell-eur. Setas ou rótulos entre cartões indicam compra no ask
    ou venda no bid e taxa utilizada, com entrada/saída em moeda explícita. USD intermediário tem entrada=saída
    no modelo, sem saldo USD residual. No cenário padrão BUY: R$ 55.065,01 → US$ 11.002 → € 10.000. SELL: € 10.000
    → US$ 10.998 → R$ 54.935,01. Desktop tabela e diagrama em painéis; no mobile rota vertical ou adaptada sem cortar
    valores. Não misturar eixos ou comprimentos proporcionais de moedas diferentes; são fluxos, não um Sankey quantitativo.
    Cartões de custo relativo à referência e valor líquido cliente com sinal e moeda. Exibir lado selecionado em
    texto e destacar com cor secundária, não depender só da cor.'
outputs:
- id: cross-ref
  variable: cross_ref
  label: Referência sintética
  unit: BRL/EUR
  decimals: 6
- id: cross-bid
  variable: cross_bid
  label: Bid sintético EUR/BRL
  unit: BRL/EUR
  decimals: 6
- id: cross-ask
  variable: cross_ask
  label: Ask sintético EUR/BRL
  unit: BRL/EUR
  decimals: 6
- id: inv-bid
  variable: inv_bid
  label: Bid inverso BRL/EUR
  unit: EUR/BRL
  decimals: 6
- id: inv-ask
  variable: inv_ask
  label: Ask inverso BRL/EUR
  unit: EUR/BRL
  decimals: 6
- id: cross-spread
  variable: cross_spread
  label: Spread cruzado completo
  unit: BRL/EUR
  decimals: 6
- id: selected-rate
  variable: selected_rate
  label: Taxa usada na operação
  unit: BRL/EUR
  decimals: 6
- id: usd-amount
  variable: usd_amount
  label: USD intermediário (magnitude)
  unit: USD
  decimals: 2
- id: brl-client-flow
  variable: brl_client_flow
  label: Fluxo final do cliente em BRL
  unit: BRL
  decimals: 2
- id: eur-client-flow
  variable: eur_client_flow
  label: Fluxo final do cliente em EUR
  unit: EUR
  decimals: 2
- id: ref-amount
  variable: ref_amount
  label: Contravalor em BRL pela referência
  unit: BRL
  decimals: 2
- id: spread-cost
  variable: spread_cost
  label: Custo relativo à referência
  unit: BRL
  decimals: 2
behavior:
  update: Recalcular ambos lados, inversão e fluxos em um único estado ao mudar qualquer controle. side muda somente
    rota/fluxos/resultados dependentes da direção. usd_mid e usd_half_bps não mudam EUR/USD nem quantidade intermediária
    para um lado fixo. Não arredondar intermediários; exibição local pt-BR. Não chamar bid de taxa de compra do
    cliente; rotular perspectiva. Nenhuma ordem real é enviada.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Use 5,00 e 10 bps. Alterne comprar e vender EUR.
  question: Qual é a diferença entre os dois fluxos de BRL?
  expected_insight: 'Na compra gasta R$ 55.065,01, na venda recebe R$ 54.935,01: diferença R$ 130,00, o spread cruzado
    multiplicado por EUR 10.000.'
- action: Zere o meio-spread USD/BRL, mantendo a referência em 5,00.
  question: O spread cruzado desaparece?
  expected_insight: Não, permanece 0,002 BRL/EUR (R$ 20 para a quantidade); a perna EUR/USD ainda tem spread.
- action: Aumente USD/BRL de 5,00 para 6,00.
  question: O que muda na rota de EUR 10.000?
  expected_insight: Os contravalores BRL aumentam para ambos os sentidos; o montante em USD intermediário não muda.
    Os preços do par inverso caem.
fallback:
  description: 'Padrão: referência 5,00 BRL/USD; meio-spread 10 bps = 0,005. USD/BRL 4,995 / 5,005; EUR/USD 1,0998
    / 1,1002. Sintético EUR/BRL 5,493501 / 5,506501; inverso BRL/EUR aproximadamente 0,181604 / 0,182033 EUR/BRL.
    Para comprar EUR 10.000, pagar R$ 55.065,01, comprar US$ 11.002 e trocar integralmente por EUR 10.000. Referência
    R$ 55.000; custo relativo R$ 65,01.'
  default_inputs:
    usd_mid: 5
    usd_half_bps: 10
    side: buy-eur
  default_outputs:
    usd_bid: 4.995
    usd_ask: 5.005
    cross_ref: 5.5
    cross_bid: 5.493501
    cross_ask: 5.506501
    cross_spread: 0.013
    selected_rate: 5.506501
    usd_amount: 11002
    brl_amount: 55065.01
    ref_amount: 55000
    spread_cost: 65.01
    brl_client_flow: -55065.01
    eur_client_flow: 10000
  alternative_text: A rota de compra utiliza asks e a rota de venda utiliza bids. Comparar as cotações cruzadas
    e seu par inverso com lados trocados; nenhum USD permanece entre as pernas.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      usd_mid: 5
      usd_half_bps: 10
      side: buy-eur
    expected:
      usd_bid: 4.995
      usd_ask: 5.005
      cross_bid: 5.493501
      cross_ask: 5.506501
      usd_amount: 11002
      brl_client_flow: -55065.01
      spread_cost: 65.01
    tolerance: 1.0e-06
  - name: sell
    inputs:
      usd_mid: 5
      usd_half_bps: 10
      side: sell-eur
    expected:
      selected_rate: 5.493501
      usd_amount: 10998
      brl_client_flow: 54935.01
      eur_client_flow: -10000
      spread_cost: 64.99
    tolerance: 1.0e-06
  - name: usd_zero_spread
    inputs:
      usd_mid: 5
      usd_half_bps: 0
      side: buy-eur
    expected:
      usd_bid: 5
      usd_ask: 5
      cross_bid: 5.499
      cross_ask: 5.501
      cross_spread: 0.002
      spread_cost: 10
    tolerance: 1.0e-06
  - name: bottom_range
    inputs:
      usd_mid: 4.5
      usd_half_bps: 20
      side: sell-eur
    expected:
      usd_bid: 4.491
      usd_ask: 4.509
      cross_bid: 4.9392018
      cross_ask: 4.9608018
      brl_amount: 49392.018
      spread_cost: 107.982
    tolerance: 1.0e-06
  - name: top_range
    inputs:
      usd_mid: 6
      usd_half_bps: 20
      side: buy-eur
    expected:
      usd_bid: 5.988
      usd_ask: 6.012
      cross_bid: 6.5856024
      cross_ask: 6.6144024
      brl_amount: 66144.024
      spread_cost: 144.024
    tolerance: 1.0e-06
  - name: inversion
    inputs:
      usd_mid: 5
      usd_half_bps: 0
      side: sell-eur
    expected:
      inv_bid: 0.18178512997636792
      inv_ask: 0.18185124568103292
      brl_amount: 54990
    tolerance: 1.0e-06
  invariants:
  - Todos os preços positivos. usd_bid<=usd_ask, cross_bid<cross_ask, inv_bid<inv_ask. inv_bid*cross_ask=1; inv_ask*cross_bid=1.
  - cross_bid<=cross_ref<=cross_ask; spread_cost>=0. BRL amount=EUR qty*selected_rate e também USD amount*usd_ask
    (buy) ou USD amount*usd_bid (sell).
  - 'Os fluxos assinados em BRL e EUR têm sinais opostos; entrada intermediária USD igual à saída. Mesmo estado
    de mids/spreads: brl_amount de buy menos o de sell = eur_qty*cross_spread.'
  interactions:
  - Alternar direção preserva cotação e muda setas, lado executado, valor e sinais.
  - Testar meio-spread zero, limites de mid, inversão e os dois sentidos.
  - Restaurar volta a 5,00/10/buy-eur; rotulagem de unidade e lado legível sem hover.
```

> **Quant Perspective —** Uma cotação precisa carregar, além dos números, moeda-base, moeda de cotação, lado, volume disponível, data de liquidação e timestamp. Inverter o preço sem trocar bid e ask, ou combinar cotações com datas incompatíveis, pode gerar uma oportunidade de arbitragem que só existe no software.

## 4. Negociar moeda hoje, entregar agora ou mais tarde

Contratar o preço e transferir os saldos são acontecimentos distintos. A data em que comprador e vendedor concordam com o negócio é a *trade date*; a data em que a troca deve ser cumprida é a *value date* (data-valor ou data de liquidação).

No FX spot negociam-se duas moedas para entrega segundo a convenção à vista do par. O fato de a operação ser spot não significa necessariamente liquidação imediata. Há operações com liquidação no mesmo dia e convenções de um ou dois dias úteis, conforme o par, produto e calendários. Feriados e horários de corte em ambos os sistemas podem alterar a disponibilidade.

Os principais instrumentos atendem a necessidades diferentes:

| Instrumento | Fluxos econômicos | Exemplo de finalidade |
|---|---|---|
| FX spot / à vista | Troca de principal em duas moedas na data de liquidação contratada. | Comprar USD para pagar uma importação próxima. |
| Deliverable forward | Troca de principal em duas moedas em uma data futura, a uma taxa fixada hoje. | Garantir preço em BRL para uma fatura futura em USD. |
| NDF (*non-deliverable forward*) | Liquidação financeira da diferença em moeda convencionada, sem troca integral dos dois principais. | Proteger o valor econômico de uma obrigação cambial. |
| FX swap | Duas trocas opostas das moedas, em datas distintas e a taxas pactuadas juntas. | Obter uma moeda temporariamente e reverter a troca no vencimento. |

O forward é uma compra ou venda futura de moeda. Como vimos na Aula 09, as taxas de juros das duas moedas influenciam seu preço. Se $S$ é a cotação do par USD/BRL, em unidades de BRL por USD, e $r_{BRL}$ e $r_{USD}$ são taxas simples para o mesmo horizonte $T$ em anos, sob hipóteses idealizadas de financiamento e aplicação sem fricções:

$$F=S\frac{1+r_{BRL}T}{1+r_{USD}T}$$

Por exemplo, com $S=5{,}00$, juros de 12% a.a. em BRL e 4% a.a. em USD e horizonte de um ano, o forward teórico é aproximadamente 5,3846 BRL/USD. Os 0,3846 de diferença entre forward e spot são *forward points*, aqui expressos diretamente em BRL/USD. Não são uma previsão de que a taxa à vista será 5,3846 no vencimento. Em mercado, curvas, bases de juros, crédito, disponibilidade de balanço e custos de execução podem alterar a relação.

**Exemplo resolvido — O hedge não é a própria entrega.** Uma importadora deve US$ 10.000 em uma data futura. Ela contrata um NDF comprado em USD com taxa 5,20 e liquidação hipotética em BRL de $10.000(S_T-5{,}20)$. Se a referência de vencimento $S_T$ for 5,50, recebe R$ 3.000. Se comprar os dólares exatamente a 5,50, paga R$ 55.000 na conversão à vista e fica com custo líquido de R$ 52.000. O hedge compensou a variação de preço, mas os US$ 10.000 tiveram de ser adquiridos e enviados separadamente. Contratos reais têm regras próprias de fixing e liquidação; custos e descasamentos de referência foram ignorados.

Por sua vez, em um FX swap uma tesouraria pode entregar R$ 50.000 e receber US$ 10.000 na primeira data (5,00 BRL/USD); na segunda, devolver US$ 10.000 e receber, por hipótese, R$ 50.300 (5,03). Ela obteve dólares durante o intervalo, em troca da disponibilidade temporária de reais. As duas taxas foram contratadas juntas. O diferencial em BRL não é isoladamente lucro: há o custo de oportunidade e o financiamento das moedas ao longo do intervalo. Não confundir esse instrumento com um cross-currency swap de fluxos de juros, nem com produtos locais chamados de swap cambial que podem ter liquidação apenas financeira.

## 5. Como um pagamento atravessa fronteiras?

Imagine dois bancos. O Banco A mantém contas de clientes em reais no Brasil. O Banco B mantém contas em dólares nos Estados Unidos. Para pagar um fornecedor do Banco B, o Banco A precisa de uma forma de entregar dólares a B ou a uma instituição que possa liquidar com B.

Um mecanismo tradicional é a **rede de bancos correspondentes**. Um banco pode manter uma conta em moeda estrangeira em outra instituição que lhe dá acesso a serviços de pagamento naquela moeda. Na perspectiva do Banco A, seu saldo em USD mantido num correspondente C é uma conta *nostro* (nossa conta com vocês); na perspectiva de C, a mesma relação é uma conta *vostro* (conta de vocês conosco). Para A, esse saldo é um ativo; para C, um passivo perante A, conforme o exemplo simplificado de depósito.

### A jornada de uma remessa

Suponha que A mantenha US$ 20.000 depositados no correspondente C, que B tenha acesso ao sistema doméstico em USD e que a rota permita o pagamento sem intermediários adicionais.

| Etapa | O que ocorre no exemplo | Quem atua |
|---|---|---|
| 1. Iniciação e cotação | Cliente informa destinatário, moeda e valor; aceita R$ 51.000 por US$ 10.000. | Cliente e banco A |
| 2. Débito e obrigação | A debita a conta em BRL do cliente e assume a entrega em USD. | Banco A |
| 3. Instrução | A envia instrução autenticada para C, com dados do beneficiário e montante. | A e C |
| 4. Liquidação interbancária | C debita US$ 10.000 da conta de A e transfere o valor para B pelo arranjo aplicável. | C, B e infraestrutura doméstica |
| 5. Crédito | B credita US$ 10.000 ao fornecedor, após os controles aplicáveis. | Banco B |
| 6. Confirmação e reconciliação | As instituições confrontam instruções, confirmações, extratos e registros internos. | A, C e B |

O saldo nostro de A cai de US$ 20.000 para US$ 10.000. O saldo em USD do fornecedor aumenta em US$ 10.000. O dinheiro não precisou cruzar fisicamente a fronteira do Brasil para os Estados Unidos: saldos e obrigações foram atualizados em diferentes livros contábeis.

**Mensageria não é liquidação.** A rede Swift, por exemplo, permite que instituições troquem instruções financeiras padronizadas e seguras. O envio de uma mensagem não cria dólares, não é um débito no saldo nostro e não comprova, por si, o crédito do beneficiário. As transferências de recursos ocorrem nos sistemas e contas das instituições envolvidas.

Se A não mantiver uma conta adequada diretamente, pode depender de outros correspondentes. A conversão pode ocorrer em distintos pontos da cadeia. Conforme a rota, também pode haver controles de identificação de clientes, prevenção a ilícitos, validação de beneficiário, horários de corte, sistemas de pagamento distintos e custos de intermediários. Pagamentos internacionais não exigem necessariamente conversão: uma transferência USD para USD entre países é possível; e uma conversão BRL para USD pode ser concluída sem um pagamento a terceiro no exterior.

> **Intuição —** A cotação é uma promessa econômica com preço e quantidade. O pagamento é o cumprimento da promessa. A contabilidade e a reconciliação mostram se ela foi efetivamente cumprida.

<!-- AUTHOR: Representação visual da jornada: converter a tabela acima em uma faixa de três camadas (não adicionar dados). Camada clientes: pagador → beneficiário, rótulo obrigação USD 10 mil. Camada instituições: A → C → B, setas distintas para mensagem/instrução e movimento de saldo USD; seta pagador → A marcada débito BRL 51 mil, B → beneficiário crédito USD 10 mil. Em C, mostrar conta nostro de A 20 mil → 10 mil. Arestas com rótulos além de cor, fluxo de dinheiro separado de mensagens; nunca desenhar BRL movendo pelo trilho USD. Se não houver visual, a tabela acima é fallback completo. -->

## 6. O preço de uma remessa: taxa, tarifas e valor entregue

Para o cliente, pode ser mais útil perguntar **quanto desembolso para que o destinatário receba o valor desejado?** do que perguntar apenas qual é a taxa anunciada.

Suponha uma remessa internacional com dois componentes: conversão de moeda e serviço de envio. A taxa de referência para USD/BRL é 5,00; a instituição aplica um acréscimo de 1% sobre essa referência e oferece 5,05. Além disso, cobra R$ 20 pelo serviço. Um intermediário deduz US$ 10 do valor enviado, sob uma hipótese simplificada de custo conhecido.

Se o destinatário precisa receber exatamente US$ 1.000, o pagador deve enviar US$ 1.010 antes da dedução. Seu desembolso é:

$$1.010\times5{,}05+20=\text{R\$ }5.120{,}50.$$

Dividindo pelo valor líquido recebido, o custo efetivo do pagamento é 5,1205 BRL por USD entregue. A diferença de R$ 120,50 em relação à referência sem custos (R$ 5.000) se divide em:

| Componente | Valor |
|---|---:|
| Conversão do valor líquido pelo mid | R$ 5.000,00 |
| Moeda adicional para cobrir dedução (US$ 10 × 5,00) | R$ 50,00 |
| Acréscimo cambial (US$ 1.010 × 0,05) | R$ 50,50 |
| Tarifa explícita | R$ 20,00 |
| **Desembolso total** | **R$ 5.120,50** |

Não é receita líquida de R$ 120,50 para a instituição de origem. Partes podem remunerar terceiros, cobrir despesas, riscos ou custos de aquisição da moeda. Tratamos aqui apenas do custo do cliente, comparado a uma referência definida.

A dedução pode depender da rota e da alocação de tarifas entre pagador e beneficiário. Quando ela não é conhecida antecipadamente, o valor líquido pode não ser garantido. Em operações reais, há ainda custos e tributos aplicáveis ao caso. O Banco Central divulga o conceito de Valor Efetivo Total (VET) para comparação de operações de câmbio; nossa razão desembolso/valor líquido recebido é uma métrica didática do pagamento ponta a ponta, não um cálculo normativo de VET.

```aqf-widget
schema_version: '1.0'
id: all-in-remittance-cost
type: financial-simulator
title: Quanto custa entregar um valor líquido em USD?
learning_objective: Separar acréscimo cambial, dedução de intermediário e tarifa do custo total por USD efetivamente
  entregue.
instruction: Defina quanto o destinatário deve receber em USD, o acréscimo cambial e a dedução no caminho. Observe
  quanto é necessário enviar, quanto o pagador desembolsa e o custo efetivo.
data:
  kind: hypothetical
  reference_BRL_per_USD: 5
  local_fixed_fee_BRL: 20
assumptions:
- Remessa BRL → USD, cliente compra USD. Referência fixa 5,00 BRL/USD. Acréscimo cambial em bps da referência, não
  spread de duas pontas. Tarifa local fixa R$ 20, paga além da conversão.
- Dedução externa em USD conhecida e fixa para o cenário, subtraída do valor enviado na moeda de destino. O modelo
  gross-up aumenta o enviado para que o destinatário receba exatamente net_usd. Sem outras deduções, tributos ou
  custos, nem arredondamento em etapas.
- Métrica didática = desembolso BRL dividido por USD líquido entregue; não é VET regulatório, cotação real nem receita
  líquida de um provedor.
inputs:
- id: net_usd
  label: Valor líquido a entregar
  type: slider
  unit: USD
  min: 100
  max: 2000
  step: 100
  default: 1000
- id: markup_bps
  label: Acréscimo sobre a referência
  type: slider
  unit: bps
  min: 0
  max: 200
  step: 25
  default: 100
- id: deduction_usd
  label: Dedução no caminho
  type: slider
  unit: USD
  min: 0
  max: 20
  step: 5
  default: 10
model:
  definitions:
  - symbol: net_usd
    unit: USD
    meaning: Meta do crédito líquido ao beneficiário
  - symbol: markup_bps
    unit: bps
    meaning: Acréscimo percentual sobre mid
  - symbol: deduction_usd
    unit: USD
    meaning: Custo deduzido externamente
  - symbol: mid
    unit: BRL/USD
    meaning: Referência sem custos
  - symbol: local_fee
    unit: BRL
    meaning: Tarifa fixa paga à parte
  - symbol: client_rate
    unit: BRL/USD
    meaning: Preço de compra de USD pelo cliente
  - symbol: gross_usd
    unit: USD
    meaning: Quantidade enviada antes da dedução
  - symbol: received_usd
    unit: USD
    meaning: Quantidade líquida recebida
  - symbol: base_cost
    unit: BRL
    meaning: Contravalor líquido à referência
  - symbol: deduction_cost
    unit: BRL
    meaning: USD adicional valorizado à referência
  - symbol: markup_cost
    unit: BRL
    meaning: Acréscimo cambial sobre todo USD adquirido
  - symbol: conversion_cost
    unit: BRL
    meaning: Custo da conversão de gross_usd à taxa do cliente
  - symbol: total_brl
    unit: BRL
    meaning: Desembolso total
  - symbol: extra_cost
    unit: BRL
    meaning: Desembolso que excede o caso de referência sem custos
  - symbol: effective_rate
    unit: BRL/USD entregue
    meaning: Desembolso por USD líquido
  - symbol: effective_premium_pct
    unit: '%'
    meaning: Acréscimo percentual efetivo sobre referência
  expressions:
  - target: mid
    formula: '5'
  - target: local_fee
    formula: '20'
  - target: client_rate
    formula: mid*(1+markup_bps/10000)
  - target: gross_usd
    formula: net_usd+deduction_usd
  - target: received_usd
    formula: gross_usd-deduction_usd
  - target: base_cost
    formula: net_usd*mid
  - target: deduction_cost
    formula: deduction_usd*mid
  - target: markup_cost
    formula: gross_usd*(client_rate-mid)
  - target: conversion_cost
    formula: gross_usd*client_rate
  - target: total_brl
    formula: conversion_cost+local_fee
  - target: extra_cost
    formula: total_brl-base_cost
  - target: effective_rate
    formula: total_brl/received_usd
  - target: effective_premium_pct
    formula: 100*(effective_rate/mid-1)
visualization:
  kind: payment-cost-breakdown
  layout: 'Painel de fluxo em USD: valor bruto gross_usd → dedução deduction_usd → valor líquido received_usd, com
    moeda e rótulos, não desenhar BRL como se fosse USD. Bloco à esquerda ou acima com taxa de referência e taxa
    oferecida, destaque nível de BRL total e custo por USD entregue. Gráfico de barras horizontais, eixo BRL fixo
    de 0 a 350, de três componentes acima do custo de referência: deduction_cost, markup_cost, local_fee. Exibir
    valores nas barras, soma extra_cost em cartão, coluna separada ou linha textual para base_cost. Não representar
    base_cost no mesmo eixo restrito. Tabela de reconciliação com base_cost + deduction_cost + markup_cost + local_fee
    = total_brl. Para componentes zero, barra sem extensão com rótulo 0. Custo efetivo e prêmio percentual em cartões;
    taxa oferecida não confundir com efetiva. Layout empilhável, valores acessíveis sem hover.'
outputs:
- id: client-rate
  variable: client_rate
  label: Taxa de compra do cliente
  unit: BRL/USD
  decimals: 4
- id: gross-usd
  variable: gross_usd
  label: USD bruto a enviar
  unit: USD
  decimals: 2
- id: received-usd
  variable: received_usd
  label: USD líquido entregue
  unit: USD
  decimals: 2
- id: base-cost
  variable: base_cost
  label: Contravalor sem custos
  unit: BRL
  decimals: 2
- id: deduction-cost
  variable: deduction_cost
  label: Custo da dedução ao mid
  unit: BRL
  decimals: 2
- id: markup-cost
  variable: markup_cost
  label: Acréscimo cambial
  unit: BRL
  decimals: 2
- id: local-fee
  variable: local_fee
  label: Tarifa local
  unit: BRL
  decimals: 2
- id: total-brl
  variable: total_brl
  label: Desembolso total
  unit: BRL
  decimals: 2
- id: extra-cost
  variable: extra_cost
  label: Custo adicional
  unit: BRL
  decimals: 2
- id: effective-rate
  variable: effective_rate
  label: Custo efetivo por USD entregue
  unit: BRL/USD entregue
  decimals: 4
- id: effective-premium-pct
  variable: effective_premium_pct
  label: Acréscimo efetivo sobre referência
  unit: '%'
  decimals: 2
behavior:
  update: 'Recalcular gross-up, componentes e total em cada alteração. Dedução não diminui net_usd: aumentar gross_usd
    na mesma quantidade. A taxa do cliente não depende da meta ou da dedução sob esta hipótese. Não somar o custo
    de conversão à decomposição que já o inclui. Valores calculados sem arredondamento intermediário; exibir moeda
    e duas casas para valores, quatro para taxa. Sem cotação online.'
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Com 100 bps e dedução USD 10, compare meta 1000 e 100.
  question: Por que o custo efetivo muda apesar da mesma taxa de 5,05?
  expected_insight: 'US$ 100: envia US$ 110, paga R$ 575,50 (5,7550 BRL/USD líquido); custos fixos/dedução têm maior
    peso proporcional.'
- action: Zere o acréscimo e a dedução, mantendo US$ 1.000 líquidos.
  question: O custo efetivo é igual à referência?
  expected_insight: Não. Paga R$ 5.020 e efetivo 5,0200; a tarifa local permanece.
- action: Aumente a dedução de USD 10 para USD 20 na configuração padrão.
  question: Quem arca com essa diferença sob a hipótese de gross-up?
  expected_insight: O pagador compra 10 USD a mais a 5,05, ou R$ 50,50 adicionais, para manter o crédito líquido
    inalterado.
fallback:
  description: 'Padrão: net_usd=1.000, 100 bps (1%), dedução USD 10. Envio USD 1.010; crédito USD 1.000; taxa 5,05.
    R$ 5.000 de referência + R$ 50 de dedução valorizada ao mid + R$ 50,50 de acréscimo sobre o bruto + R$ 20 de
    tarifa = R$ 5.120,50. Custo efetivo 5,1205 BRL/USD entregue; 2,41% acima da referência.'
  default_inputs:
    net_usd: 1000
    markup_bps: 100
    deduction_usd: 10
  default_outputs:
    client_rate: 5.05
    gross_usd: 1010
    received_usd: 1000
    base_cost: 5000
    deduction_cost: 50
    markup_cost: 50.5
    conversion_cost: 5100.5
    local_fee: 20
    total_brl: 5120.5
    extra_cost: 120.5
    effective_rate: 5.1205
    effective_premium_pct: 2.41
  alternative_text: O preço oferecido é 5,05 e o custo efetivo após despesas é 5,1205 BRL por USD entregue. A soma
    dos três custos adicionais é R$ 120,50.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      net_usd: 1000
      markup_bps: 100
      deduction_usd: 10
    expected:
      gross_usd: 1010
      received_usd: 1000
      markup_cost: 50.5
      deduction_cost: 50
      total_brl: 5120.5
      effective_rate: 5.1205
      effective_premium_pct: 2.41
    tolerance: 1.0e-06
  - name: small_payment
    inputs:
      net_usd: 100
      markup_bps: 100
      deduction_usd: 10
    expected:
      gross_usd: 110
      markup_cost: 5.5
      total_brl: 575.5
      effective_rate: 5.755
      effective_premium_pct: 15.1
    tolerance: 1.0e-06
  - name: no_markup_no_deduction
    inputs:
      net_usd: 1000
      markup_bps: 0
      deduction_usd: 0
    expected:
      client_rate: 5
      extra_cost: 20
      total_brl: 5020
      effective_rate: 5.02
      effective_premium_pct: 0.4
    tolerance: 1.0e-06
  - name: max
    inputs:
      net_usd: 2000
      markup_bps: 200
      deduction_usd: 20
    expected:
      client_rate: 5.1
      gross_usd: 2020
      base_cost: 10000
      deduction_cost: 100
      markup_cost: 202
      total_brl: 10322
      extra_cost: 322
      effective_rate: 5.161
    tolerance: 1.0e-06
  - name: minimum
    inputs:
      net_usd: 100
      markup_bps: 0
      deduction_usd: 0
    expected:
      total_brl: 520
      effective_rate: 5.2
      effective_premium_pct: 4
    tolerance: 1.0e-06
  - name: more_deduction
    inputs:
      net_usd: 1000
      markup_bps: 100
      deduction_usd: 20
    expected:
      gross_usd: 1020
      received_usd: 1000
      total_brl: 5171
      extra_cost: 171
      effective_rate: 5.171
    tolerance: 1.0e-06
  invariants:
  - received_usd=net_usd>0; gross_usd=net_usd+deduction_usd. total_brl=base_cost+deduction_cost+markup_cost+local_fee.
  - extra_cost=deduction_cost+markup_cost+local_fee, >=20 e <=322; todos componentes cabem no eixo. effective_rate>=client_rate>=mid
    e não há divisão por zero.
  - Com meta e markup fixos, cada USD a mais de dedução aumenta total_brl em client_rate. Dado markup e dedução
    constantes, efetivo diminui ao aumentar meta por diluição de custos fixos.
  interactions:
  - Alterar cada controle independentemente; verificar bruto, líquido e total.
  - Testar markup zero, dedução zero e extremos de tamanho; barras zero legíveis, reset restaura 1000/100/10.
```

O mesmo acréscimo percentual sobre a taxa pode ter impactos muito diferentes em remessas pequenas e grandes. Uma tarifa fixa de R$ 20 pesa muito mais sobre US$ 100 do que sobre US$ 2.000. Por isso, comparar só a taxa de câmbio ou só a tarifa não basta.

## 7. A perspectiva da tesouraria: hedge, liquidez e risco de liquidação

Voltemos à fatura de US$ 10.000, agora sem tarifas de remessa. A instituição vende USD ao cliente a 5,10 e compra simultaneamente US$ 10.000 no mercado a 5,08, para entregar ao cliente. Sua margem bruta travada, considerando o principal dos dois negócios, é R$ 200.

Essa compra neutraliza a exposição cambial do principal do novo negócio se as obrigações são firmes, de mesmo montante e adequadamente casadas. Mas e se a instrução do cliente precisar ser liquidada hoje e o hedge só disponibilizar os dólares daqui a dois dias?

Em uma versão simplificada, o banco tem US$ 2.000 disponíveis na conta nostro. Para pagar os US$ 10.000 hoje, falta US$ 8.000. Mesmo com o preço de compra futura já fixado, precisa tomar esses dólares emprestados, usar outra reserva acessível ou aguardar a chegada dos recursos (se o compromisso com o cliente permitir).

Se uma linha de crédito em USD estiver disponível, pode tomar US$ 8.000 por dois dias e pagar o principal assim que receber os US$ 10.000 do hedge. Com juros simples de 9% a.a. e base ACT/360 (dias corridos considerados sobre base 360):

$$\text{Juros em USD}=8.000\times0{,}09\times\frac{2}{360}=4.$$

Valorizados hipoteticamente à taxa de 5,08, são R$ 20,32 de custo incremental e restam R$ 179,68 de resultado econômico modelado. O saldo nostro volta a US$ 2.000 após recebimento e amortização do principal. Os juros são uma obrigação separada, não debitada no saldo exibido neste momento.

```aqf-widget
schema_version: '1.0'
id: fx-hedge-funding-gap
type: financial-simulator
title: 'Hedge feito: há dólares disponíveis para pagar hoje?'
learning_objective: Distinguir exposição cambial contratada de caixa disponível, estimar o principal a financiar
  e o custo incremental de um descasamento de datas.
instruction: Altere o saldo USD da conta nostro, os dias de espera pela liquidação do hedge e a taxa de financiamento.
  Compare disponibilidade, dívida e resultado.
data:
  kind: hypothetical
  payment_usd: 10000
  customer_fx: 5.1
  hedge_fx: 5.08
  day_count_basis: 360
  customer_payment_day: 0
assumptions:
- Banco vende USD 10.000 ao cliente por 5,10 BRL/USD e compra o mesmo USD 10.000 no mercado por 5,08 no momento
  da contratação. Recebe BRL 51.000 do cliente no dia 0. Paga BRL 50.800 do hedge na data-valor d. Saldo BRL assumido
  suficiente; sem juros BRL. Obrigação de USD do cliente precisa ser paga no dia 0. Recebimento do hedge certo no
  cenário.
- Se d=0, a liquidação do hedge credita USD antes do pagamento ao beneficiário no mesmo dia. Se d>0, o hedge só
  credita USD no dia d; utilizar saldo nostro disponível e tomar emprestado apenas o déficit de principal no dia
  0, de linha de USD assumida suficiente, sem tarifas, colateral ou atrasos. Repagar principal depois que o hedge
  creditar no dia d.
- Financiamento simples anual, base ACT/360; d dias corridos hipotéticos, não calendário real de feriados. Juros
  acumulados reconhecidos como obrigação separada de USD, ainda não debitada da conta no horizonte mostrado. Valorização
  dos juros a 5,08 BRL/USD, constante apenas para cálculo econômico; não pressupor troca efetiva de juros nessa
  taxa.
- 'Não computar custo de oportunidade ou funding do saldo USD existente, riscos e despesas adicionais, juros BRL,
  tributação ou benchmarks reais. Não afirmar que toda exposição do balanço é zerada: somente principal incremental
  de compra e venda contratado e casado. Resultado econômico parcial, antes de outras despesas e eventual variação
  da taxa de valorização dos juros.'
inputs:
- id: initial_usd
  label: Saldo nostro USD disponível no início
  type: slider
  unit: USD
  min: 0
  max: 10000
  step: 1000
  default: 2000
- id: delay_days
  label: Recebimento do hedge após o prazo do pagamento
  type: slider
  unit: dias
  min: 0
  max: 3
  step: 1
  default: 2
- id: annual_rate_pct
  label: Taxa simples anual da linha USD
  type: slider
  unit: '% a.a.'
  min: 0
  max: 12
  step: 3
  default: 9
model:
  definitions:
  - symbol: initial_usd
    unit: USD
    meaning: Saldo inicial já disponível em conta
  - symbol: delay_days
    unit: dias
    meaning: d, dia de crédito do hedge; 0 significa crédito antes do pagamento
  - symbol: annual_rate_pct
    unit: '% a.a.'
    meaning: Taxa hipotética anual da linha USD
  - symbol: payment_usd
    unit: USD
    meaning: Valor a pagar e principal do hedge
  - symbol: customer_fx
    unit: BRL/USD
    meaning: Venda ao cliente
  - symbol: hedge_fx
    unit: BRL/USD
    meaning: Compra externa fixada
  - symbol: customer_brl
    unit: BRL
    meaning: Recebimento em BRL dia 0
  - symbol: hedge_brl
    unit: BRL
    meaning: Desembolso BRL data-valor d
  - symbol: gross_margin
    unit: BRL
    meaning: Margem de preço contratada no principal
  - symbol: hedge_before_payment
    unit: USD
    meaning: USD do hedge disponível antes do pagamento
  - symbol: cash_before_draw
    unit: USD
    meaning: Caixa inicial + eventual hedge dia 0
  - symbol: funding_gap
    unit: USD
    meaning: Déficit de principal antes do pagamento
  - symbol: draw_usd
    unit: USD
    meaning: Principal da linha efetivamente tomado
  - symbol: cash_after_draw
    unit: USD
    meaning: Saldo disponível imediatamente antes de pagar
  - symbol: cash_after_payment
    unit: USD
    meaning: Saldo após pagar USD 10 mil
  - symbol: late_hedge_credit
    unit: USD
    meaning: Crédito do hedge depois do pagamento, se d>0
  - symbol: cash_before_repay
    unit: USD
    meaning: Saldo após crédito tardio, antes de amortização
  - symbol: repaid_principal
    unit: USD
    meaning: Principal repago no final
  - symbol: ending_cash
    unit: USD
    meaning: Saldo nostro final antes de quitar juros
  - symbol: debt_after_payment
    unit: USD
    meaning: Dívida de principal logo após pagamento
  - symbol: ending_principal_debt
    unit: USD
    meaning: Dívida de principal após amortização
  - symbol: interest_usd
    unit: USD
    meaning: Juros acumulados da linha, ainda não desembolsados
  - symbol: interest_brl
    unit: BRL
    meaning: Despesa incremental de juros valorizada à taxa 5,08
  - symbol: net_modeled_pnl
    unit: BRL
    meaning: Margem contratada menos despesa de juros
  expressions:
  - target: payment_usd
    formula: '10000'
  - target: customer_fx
    formula: '5.10'
  - target: hedge_fx
    formula: '5.08'
  - target: customer_brl
    formula: payment_usd*customer_fx
  - target: hedge_brl
    formula: payment_usd*hedge_fx
  - target: gross_margin
    formula: customer_brl-hedge_brl
  - target: hedge_before_payment
    formula: payment_usd if delay_days == 0 else 0
  - target: cash_before_draw
    formula: initial_usd+hedge_before_payment
  - target: funding_gap
    formula: max(0,payment_usd-cash_before_draw)
  - target: draw_usd
    formula: funding_gap
  - target: cash_after_draw
    formula: cash_before_draw+draw_usd
  - target: cash_after_payment
    formula: cash_after_draw-payment_usd
  - target: late_hedge_credit
    formula: payment_usd-hedge_before_payment
  - target: cash_before_repay
    formula: cash_after_payment+late_hedge_credit
  - target: repaid_principal
    formula: draw_usd
  - target: ending_cash
    formula: cash_before_repay-repaid_principal
  - target: debt_after_payment
    formula: draw_usd
  - target: ending_principal_debt
    formula: draw_usd-repaid_principal
  - target: interest_usd
    formula: draw_usd*(annual_rate_pct/100)*delay_days/360
  - target: interest_brl
    formula: interest_usd*hedge_fx
  - target: net_modeled_pnl
    formula: gross_margin-interest_brl
visualization:
  kind: cash-and-funding-timeline
  layout: 'Dois painéis sincronizados. Painel de tempo com eventos ordenados por categoria, não eixo contínuo: saldo
    initial_usd (início dia 0), crédito antecipado hedge_before_payment (dia 0 se d=0, senão 0 e status ainda não
    recebido), captação draw_usd, pagamento USD 10.000, crédito late_hedge_credit (dia d se d>0), amortização repaid_principal
    (dia d). Quando d=0, agrupar eventos do mesmo dia, manter ordem crédito antes de pagamento, rotular crédito
    tardio e captação/amortização como não necessários; não representar segundo crédito. Mostrar gráficos degrau
    ou barras de estados categóricos, eixo USD fixo 0..20000: saldo [initial_usd,cash_before_draw,cash_after_draw,cash_after_payment,cash_before_repay,ending_cash];
    dívida de principal [0,0,draw_usd,debt_after_payment,debt_after_payment,ending_principal_debt]. Duas séries
    rotuladas e distintas, linha de necessidade de pagamento em USD 10.000 apenas como referência, não como dívida.
    Para eventos sem ação mostrar zero evento, sem sugerir fluxo inexistente. Tabela acessível com evento, dia,
    fluxo USD assinado, saldo e dívida após evento. BRL em tabela separada: +customer_brl no dia 0, -hedge_brl no
    dia d. Painel de economia: margem gross_margin positiva R$ 200, juros interest_usd em USD, equivalência interest_brl
    em BRL; barra empilhada/tabela gross_margin = net_modeled_pnl + interest_brl com eixo BRL 0..200 (se juros zero,
    rotular); informar ending_cash antes de juros e ending_principal_debt zero. O gráfico não exibe saldo BRL nem
    inclui obrigação de juros na série de dívida de principal. Mobile empilhar, manter legíveis rótulos longos.'
outputs:
- id: gross-margin
  variable: gross_margin
  label: Margem de preço contratada
  unit: BRL
  decimals: 2
- id: customer-brl
  variable: customer_brl
  label: BRL recebidos do cliente
  unit: BRL
  decimals: 2
- id: hedge-brl
  variable: hedge_brl
  label: BRL a pagar no hedge
  unit: BRL
  decimals: 2
- id: cash-before-draw
  variable: cash_before_draw
  label: USD disponível antes de financiar
  unit: USD
  decimals: 2
- id: funding-gap
  variable: funding_gap
  label: Déficit para pagar hoje
  unit: USD
  decimals: 2
- id: draw-usd
  variable: draw_usd
  label: Principal USD tomado
  unit: USD
  decimals: 2
- id: cash-after-payment
  variable: cash_after_payment
  label: Saldo USD após pagamento
  unit: USD
  decimals: 2
- id: ending-cash
  variable: ending_cash
  label: Saldo USD final (antes dos juros)
  unit: USD
  decimals: 2
- id: ending-principal-debt
  variable: ending_principal_debt
  label: Dívida de principal final
  unit: USD
  decimals: 2
- id: interest-usd
  variable: interest_usd
  label: Juros acumulados a pagar
  unit: USD
  decimals: 4
- id: interest-brl
  variable: interest_brl
  label: Custo incremental equivalente
  unit: BRL
  decimals: 2
- id: net-modeled-pnl
  variable: net_modeled_pnl
  label: Resultado econômico modelado
  unit: BRL
  decimals: 2
behavior:
  update: Recalcular a linha temporal a partir do saldo inicial a cada mudança. Captação cobre somente funding_gap,
    sem saldo negativo. Para delay_days=0, contabilizar um único crédito do hedge antes do pagamento; marcar operações
    de crédito tardio e linha como sem necessidade. Para delay_days>0, crédito tardio antes da amortização no dia
    d; dias de juros iguais a d. Juros não diminuem ending_cash nem entram no saldo de dívida de principal; apresentar
    obrigação separada. Custo em BRL é avaliação hipotética, não transação adicional. Informar que o modelo não
    mede custo do saldo próprio. Sem arredondamento intermediário.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Use saldo USD 2.000, 2 dias, 9% a.a.
  question: Se o hedge é casado no principal, por que financiar USD 8.000?
  expected_insight: Os USD do hedge ainda não estão na conta. Captação USD 8.000, juros USD 4, custo valorizado
    R$ 20,32; margem 200 menos juros = R$ 179,68.
- action: Zere os dias sem mudar o saldo nem a taxa da linha.
  question: A posição contratada mudou? E a necessidade de empréstimo?
  expected_insight: Os negócios são iguais; crédito do hedge antecede o pagamento, não há captação. Margem modelada
    R$ 200.
- action: Com 3 dias e taxa 12%, aumente o saldo inicial de 0 para 10.000.
  question: Menor custo incremental de linha prova que pré-financiar é grátis?
  expected_insight: Não. A necessidade da linha vai de USD 10.000 a zero; custo de oportunidade e financiamento
    do estoque próprio foram omitidos.
fallback:
  description: 'Padrão: início USD 2.000; pagamento dia 0; recebimento do hedge dia 2; linha 9% a.a. No dia 0, capta
    USD 8.000, saldo 10.000, paga 10.000, saldo zero e dívida 8.000. Dia 2, credita USD 10.000, amortiza 8.000,
    saldo 2.000 e dívida de principal zero. Juros de USD 4 contabilizados à parte. BRL +51.000 dia 0 e -50.800 dia
    2: margem de preço R$ 200; juros valorizados R$ 20,32; resultado R$ 179,68.'
  default_inputs:
    initial_usd: 2000
    delay_days: 2
    annual_rate_pct: 9
  default_outputs:
    payment_usd: 10000
    customer_brl: 51000
    hedge_brl: 50800
    gross_margin: 200
    hedge_before_payment: 0
    cash_before_draw: 2000
    funding_gap: 8000
    draw_usd: 8000
    cash_after_draw: 10000
    cash_after_payment: 0
    late_hedge_credit: 10000
    cash_before_repay: 10000
    repaid_principal: 8000
    ending_cash: 2000
    debt_after_payment: 8000
    ending_principal_debt: 0
    interest_usd: 4
    interest_brl: 20.32
    net_modeled_pnl: 179.68
  default_rows:
    columns:
    - evento
    - dia
    - fluxo_USD
    - saldo_USD
    - divida_principal_USD
    rows:
    - - Inicial
      - 0
      - 0
      - 2000
      - 0
    - - Crédito antecipado (não recebido)
      - 0
      - 0
      - 2000
      - 0
    - - Captação
      - 0
      - 8000
      - 10000
      - 8000
    - - Pagamento
      - 0
      - -10000
      - 0
      - 8000
    - - Crédito do hedge
      - 2
      - 10000
      - 10000
      - 8000
    - - Amortização
      - 2
      - -8000
      - 2000
      - 0
  alternative_text: Preço de venda e compra já está travado; apesar disso, um déficit temporário de USD 8.000 exige
    funding. Após o hedge e amortização o saldo inicial é restabelecido, havendo juros a pagar de USD 4 separados
    do principal.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      initial_usd: 2000
      delay_days: 2
      annual_rate_pct: 9
    expected:
      gross_margin: 200
      funding_gap: 8000
      draw_usd: 8000
      cash_after_payment: 0
      ending_cash: 2000
      ending_principal_debt: 0
      interest_usd: 4
      interest_brl: 20.32
      net_modeled_pnl: 179.68
    tolerance: 1.0e-06
  - name: same_day
    inputs:
      initial_usd: 2000
      delay_days: 0
      annual_rate_pct: 9
    expected:
      hedge_before_payment: 10000
      late_hedge_credit: 0
      cash_before_draw: 12000
      draw_usd: 0
      cash_after_payment: 2000
      ending_cash: 2000
      interest_usd: 0
      net_modeled_pnl: 200
    tolerance: 1.0e-06
  - name: max_funding
    inputs:
      initial_usd: 0
      delay_days: 3
      annual_rate_pct: 12
    expected:
      draw_usd: 10000
      interest_usd: 10
      interest_brl: 50.8
      net_modeled_pnl: 149.2
      ending_cash: 0
    tolerance: 1.0e-06
  - name: full_prefund
    inputs:
      initial_usd: 10000
      delay_days: 3
      annual_rate_pct: 12
    expected:
      draw_usd: 0
      cash_after_payment: 0
      cash_before_repay: 10000
      ending_cash: 10000
      interest_usd: 0
      net_modeled_pnl: 200
    tolerance: 1.0e-06
  - name: free_line
    inputs:
      initial_usd: 0
      delay_days: 3
      annual_rate_pct: 0
    expected:
      draw_usd: 10000
      debt_after_payment: 10000
      interest_usd: 0
      net_modeled_pnl: 200
    tolerance: 1.0e-06
  - name: small_gap
    inputs:
      initial_usd: 9000
      delay_days: 1
      annual_rate_pct: 6
    expected:
      draw_usd: 1000
      interest_usd: 0.16666666666666666
      interest_brl: 0.8466666666666667
      net_modeled_pnl: 199.15333333333334
    tolerance: 1.0e-06
  - name: zero_cash_same_day
    inputs:
      initial_usd: 0
      delay_days: 0
      annual_rate_pct: 12
    expected:
      cash_before_draw: 10000
      draw_usd: 0
      cash_after_payment: 0
      ending_cash: 0
      interest_usd: 0
    tolerance: 1.0e-06
  invariants:
  - hedge_before_payment+late_hedge_credit=payment_usd; nunca duplicar hedge. Saldos USD e principal de dívida não
    negativos em todos eventos, captação<=10000, saldo<=20000. Fluxo USD líquido do período excluindo juros = 0.
  - draw_usd=repaid_principal, ending_principal_debt=0, ending_cash=initial_usd antes de pagar juros. Juros são
    devidos à parte.
  - gross_margin=200 em todos os cenários; interest_usd>=0; interest_brl<=50.8; net_modeled_pnl=gross_margin-interest_brl
    entre 149.2 e 200. Com d=0 ou saldo inicial=10000, não há empréstimo; taxa zero não elimina déficit.
  - A mudança de taxa da linha altera juros e resultado, não necessidade de principal. O saldo inicial e o atraso
    não alteram preços contratados de FX.
  interactions:
  - 'Mover dias de 0 para 1 e de volta: garantir deslocamento de um único crédito sem duplicá-lo.'
  - Testar taxa zero com déficit e saldo inicial total com atraso; não confundir ausência de juros e ausência de
    dívida.
  - Restaurar 2000/2/9; valores dos estados e horários acessíveis em tabela.
```

Este é um exemplo de **descasamento temporal de liquidez**, não de posição cambial necessariamente aberta no principal. A instituição pode gerir a exposição a preços e, ainda assim, enfrentar falta de recursos em uma moeda. O custo de financiar o saldo próprio de US$ 2.000 foi omitido; também não há garantia de disponibilidade real da linha ou pontualidade do hedge. A margem bruta não é uma previsão de rentabilidade.

### O risco de entregar uma moeda sem receber a outra

O próprio negócio de câmbio pode ter dois pagamentos em sistemas diferentes. Suponha que A compre US$ 10.000 por R$ 50.800. A envia os reais, de forma irrevogável, mas ainda não recebe os dólares. Se a contraparte falhar, A poderá perder o principal entregue, além de ficar sem os dólares de que necessitava. Esse é o risco de liquidação cambial sobre o principal, frequentemente chamado de risco Herstatt.

Um arranjo *payment versus payment* (PvP) condiciona a liquidação final de cada perna à liquidação final da outra. Se uma não puder ocorrer, a outra também não se torna final naquele arranjo. A proteção depende do mecanismo e da elegibilidade das moedas e participantes. Por exemplo, CLSSettlement é uma infraestrutura de PvP para pares elegíveis; isso não significa que toda operação envolvendo qualquer moeda esteja coberta.

| Pergunta | O risco correspondente | Exemplo |
|---|---|---|
| A taxa pode mudar antes de eu estabelecer a compra? | Risco de mercado (FX) | Vender USD ao cliente antes de comprar no mercado. |
| Haverá dólares disponíveis nesta conta até o horário de pagamento? | Risco de liquidez/funding | Hedge contratado, mas disponibilização posterior ao pagamento. |
| Posso entregar BRL de forma final e não receber USD? | Risco de liquidação do principal | As pernas não são simultâneas nem condicionadas por PvP. |
| Se o hedge falhar, quanto custará repor o negócio? | Risco de reposição/crédito | Comprar novamente USD a uma taxa pior. |
| O destinatário receberá corretamente, sem duplicidade? | Risco operacional | Erro de dados, envio duplicado ou reconciliação incompleta. |

PvP aborda o risco de perder o principal na troca cambial; não garante disponibilidade de fundos antes da hora, nem elimina custos de reposição caso o negócio deixe de liquidar. Netting (compensação de obrigações antes da liquidação) também pode reduzir montantes a pagar, desde que juridicamente e operacionalmente aplicável. Um hedge com liquidação financeira, como um NDF, não entrega automaticamente o principal em USD.

> **Quant Perspective —** Em um sistema de pagamentos, tratar “preço contratado”, “hedge executado”, “saldo disponível”, “instrução aceita” e “beneficiário creditado” como um único estado booleano é um erro de modelagem. Preços e posições pertencem à camada de trading; saldo, obrigações por moeda e data-valor pertencem à tesouraria; instruções, identificadores únicos e confirmações pertencem ao fluxo de pagamentos. As camadas devem se reconciliar. Uma retransmissão após timeout precisa distinguir mensagem não confirmada de pagamento efetivamente falho, para não disparar um segundo pagamento. A próxima aula detalhará o ciclo de vida das operações.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Uma cotação USD/BRL de 5 é 5 USD por real. | É 5 BRL por USD. Inverter exige tomar o recíproco e trocar bid e ask. |
| Posso converter em duas moedas usando os mids e executar a taxa cruzada. | Use lados executáveis, tamanho e data-valor compatíveis; mids são referências. |
| Forward caro em relação ao spot significa expectativa certa de alta. | O preço a termo reflete principalmente relações de financiamento e condições de mercado, não uma previsão garantida. |
| Se tenho USD via derivativo, tenho caixa em USD hoje. | O instrumento pode ter fluxo futuro ou financeiro em outra moeda; confira entrega e calendário. |
| Uma mensagem de pagamento enviada significa que o valor foi creditado. | Mensageria, liquidação e crédito ao destinatário são estados distintos. |
| Hedge elimina qualquer risco. | Preço, crédito, liquidez, execução e liquidação são dimensões diferentes. |

## 9. Knowledge Check

```aqf-quiz
schema_version: '1.0'
id: lesson-knowledge-check
title: Teste sua compreensão
intro: Considere os valores hipotéticos. Leia as unidades, observe a perspectiva do cliente ou da instituição e
  ignore custos não informados.
questions:
- id: invert-fx-quote
  type: single-choice
  learning_objective: Inverter par com bid/ask.
  prompt: USD/BRL está cotado 4,90 / 5,00. Qual é a cotação executável correspondente de BRL/USD (em USD por BRL)?
  options:
  - id: a
    label: Bid 1/4,90; ask 1/5,00.
  - id: b
    label: Bid 1/5,00; ask 1/4,90.
  - id: c
    label: Bid 4,90; ask 5,00.
  answer:
    correct_ids:
    - b
    explanation: 'A inversão troca os lados: bid inverso é 1/ask original (0,20); ask inverso é 1/bid original (≈0,204082).'
  feedback:
    correct: 'Correto. A inversão troca os lados: bid inverso é 1/ask original (0,20); ask inverso é 1/bid original
      (≈0,204082).'
    incorrect: Inverta as duas taxas e lembre que comprar BRL equivale a vender USD.
- id: cross-rate-sell
  type: numeric
  learning_objective: Calcular preço cruzado com lados executáveis.
  prompt: EUR/USD é 1,08 / 1,09; USD/BRL é 5,00 / 5,02. Um cliente vende EUR 500 por BRL via USD. Quanto recebe
    em BRL?
  answer:
    expected_value: 2700
    unit: BRL
    tolerance: 1.0e-06
    explanation: Vende EUR no bid 1,08, recebendo USD 540; vende USD no bid 5,00, recebendo R$ 2.700.
  feedback:
    correct: Correto. Vende EUR no bid 1,08, recebendo USD 540; vende USD no bid 5,00, recebendo R$ 2.700.
    incorrect: Siga as duas vendas pelo bid; a quantidade inicial é em EUR.
- id: ndf-delivery
  type: single-choice
  learning_objective: Distinguir proteção de preço de entrega de principal.
  prompt: Uma empresa comprou USD via NDF para proteger uma importação. Na data de vencimento o NDF liquida apenas
    um ajuste em BRL. Para pagar o fornecedor em USD, o que falta?
  options:
  - id: a
    label: 'Nada: o NDF transfere automaticamente o principal em USD.'
  - id: b
    label: A diferença deve necessariamente ser paga pelo fornecedor.
  - id: c
    label: Organizar a disponibilidade, conversão se necessária e entrega dos USD ao fornecedor.
  answer:
    correct_ids:
    - c
    explanation: O NDF pode compensar variações da taxa, mas a entrega do principal em USD não faz parte do contrato
      financeiro descrito.
  feedback:
    correct: Correto. O NDF pode compensar variações da taxa, mas a entrega do principal em USD não faz parte do
      contrato financeiro descrito.
    incorrect: Diferencie fluxo do derivativo da obrigação de pagar a fatura.
- id: fx-swap-use
  type: single-choice
  learning_objective: Identificar finalidade de um FX swap.
  prompt: Uma tesouraria quer receber USD hoje, entregar BRL hoje e reverter as trocas em 30 dias a taxas definidas
    conjuntamente. Qual instrumento descreve diretamente esses dois fluxos?
  options:
  - id: a
    label: FX swap.
  - id: b
    label: NDF com uma única liquidação por diferença.
  - id: c
    label: Compra spot isolada.
  answer:
    correct_ids:
    - a
    explanation: FX swap combina trocas de principal opostas em duas datas; uma necessidade temporária de moeda
      pode ser atendida dessa forma.
  feedback:
    correct: Correto. FX swap combina trocas de principal opostas em duas datas; uma necessidade temporária de moeda
      pode ser atendida dessa forma.
    incorrect: Procure o instrumento com duas pernas opostas em datas diferentes.
- id: all-in-remittance
  type: numeric
  learning_objective: Decompor o custo de remessa com gross-up.
  prompt: O destinatário precisa receber USD 200. A taxa efetiva oferecida para conversão é 5,10 BRL/USD, a dedução
    intermediária é USD 5, e a tarifa local paga à parte é R$ 8. Qual o desembolso total em BRL?
  answer:
    expected_value: 1053.5
    unit: BRL
    tolerance: 1.0e-06
    explanation: Comprar USD 205; converter a 5,10 = R$ 1.045,50; adicionar R$ 8 = R$ 1.053,50.
  feedback:
    correct: Correto. Comprar USD 205; converter a 5,10 = R$ 1.045,50; adicionar R$ 8 = R$ 1.053,50.
    incorrect: Some a dedução em USD ao montante bruto antes de multiplicar pela taxa; adicione a tarifa em BRL
      no final.
- id: swift-role
  type: single-choice
  learning_objective: Distinguir mensageria, saldo e crédito.
  prompt: A instituição de origem recebeu confirmação de envio de uma mensagem Swift. Qual conclusão é sustentada
    por essa informação isolada?
  options:
  - id: a
    label: O beneficiário recebeu o dinheiro e pode utilizá-lo.
  - id: b
    label: Uma instrução foi enviada; ainda é necessário verificar o estado do processamento, liquidação e crédito.
  - id: c
    label: O saldo nostro foi liquidado de forma final em todos os sistemas envolvidos.
  answer:
    correct_ids:
    - b
    explanation: Envio de mensagem não comprova, por si só, débito de conta, liquidação interbancária ou crédito
      ao destinatário.
  feedback:
    correct: Correto. Envio de mensagem não comprova, por si só, débito de conta, liquidação interbancária ou crédito
      ao destinatário.
    incorrect: Identifique qual evento a confirmação descreve, sem extrapolar para estados posteriores.
- id: funding-interest
  type: numeric
  learning_objective: Calcular custo incremental de atraso de liquidação.
  prompt: O hedge de um pagamento USD 12.000 já está fechado, mas os USD chegam 3 dias depois do pagamento. Saldo
    disponível USD 3.000; financia-se apenas o déficit a 8% a.a. simples ACT/360. Qual o custo dos juros em USD?
  answer:
    expected_value: 6
    unit: USD
    tolerance: 1.0e-06
    explanation: Déficit USD 9.000; juros = 9.000 × 0,08 × 3/360 = USD 6.
  feedback:
    correct: Correto. Déficit USD 9.000; juros = 9.000 × 0,08 × 3/360 = USD 6.
    incorrect: O empréstimo cobre o déficit, não o notional integral; use o prazo em dias com base 360.
- id: pvp-risk
  type: single-choice
  learning_objective: Distinguir risco de liquidação de mercado e de funding.
  prompt: Duas instituições liquidam um negócio de câmbio por um mecanismo PvP elegível. Qual é a proteção específica
    desse mecanismo?
  options:
  - id: a
    label: Eliminar qualquer custo de funding e garantir crédito ao destinatário final.
  - id: b
    label: Garantir que toda compra de USD tenha lucro.
  - id: c
    label: Condicionar a liquidação final de uma moeda à liquidação final da outra.
  answer:
    correct_ids:
    - c
    explanation: PvP evita a entrega final isolada de uma perna no arranjo. Não garante disponibilidade de caixa
      antecipada nem elimina riscos de reposição ou outras etapas do pagamento.
  feedback:
    correct: Correto. PvP evita a entrega final isolada de uma perna no arranjo. Não garante disponibilidade de
      caixa antecipada nem elimina riscos de reposição ou outras etapas do pagamento.
    incorrect: Identifique o risco associado às duas pernas da troca, não à rentabilidade ou a outras etapas.
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
- 'Gabarito: b, 2700, c, a, 1053.5, b, 6, c. Tolerância absoluta conforme resposta numérica.'
- Aceitar separador decimal inequívoco ponto ou vírgula e exibir unidade; entrada vazia não é zero. Testar respostas
  erradas e tentativas independentes.
- Resposta e justificativa disponíveis somente após tentativa explícita; permitir retry por questão. Fallback e
  impressão mantêm gabarito separado.
```

## 10. Key Takeaways

- FX é preço relativo entre duas moedas; moeda-base, direção e lado determinam os fluxos.
- Inversão e taxas cruzadas são relações entre preços executáveis, não apenas entre valores de referência.
- Câmbio à vista, forward, NDF e FX swap têm compromissos e fluxos distintos. Fixar preço não é o mesmo que ter a moeda disponível.
- Pagamentos internacionais envolvem contas, instruções, liquidação e crédito. Uma rede de mensagens não substitui os sistemas que movimentam recursos.
- Custo cambial e custo do pagamento são relacionados, mas não idênticos: tarifa fixa, custos de rota e valor efetivamente entregue importam.
- A tesouraria precisa administrar caixa por moeda, localização e data-valor além de posição de mercado. Hedge cambial não elimina risco de liquidação nem a necessidade de funding.

**Próxima aula — Ciclo de vida de uma operação financeira:** acompanharemos uma operação desde a intenção e precificação até execução, registro, liquidação e reconciliação, conectando os estados apresentados nesta aula.

## 11. Referências

- Banco Central do Brasil. [O que é taxa de câmbio?](https://www.bcb.gov.br/meubc/faqs/p/o-que-e-taxa-de-cambio), [taxa de compra e taxa de venda](https://www.bcb.gov.br/meubc/faqs/p/o-que-e-taxa-de-compra-e-taxa-de-venda) e [taxas divulgadas pelo Banco Central](https://www.bcb.gov.br/meubc/faqs/p/o-que-significam-as-taxas-divulgadas-pelo-banco-central). Convenções de preço, perspectiva da instituição e natureza referencial da PTAX.
- Banco Central do Brasil. [Perguntas e respostas sobre câmbio](https://www.bcb.gov.br/meubc/faqs/s/cambio). Distinção de contextos de operação e custos; leitura do conceito de VET, sem reproduzir uma calculadora regulatória.
- BIS. [Triennial Central Bank Survey — turnover of OTC foreign exchange instruments, April 2025](https://data.bis.org/topics/DER/tables-and-dashboards/BIS%2CDER_D11_1%2C1.0?time_period=2025). Classificação dos instrumentos e participantes do mercado.
- BIS Data Portal. [Glossário: FX swaps](https://data.bis.org/help/glossary?item=FX+swaps) e [Non-deliverable forwards](https://data.bis.org/help/glossary?item=Non-deliverable+forwards). Fluxos contratuais dos instrumentos. BIS (2008), [The basic mechanics of FX swaps and cross-currency basis swaps](https://www.bis.org/publications/basic-mechanics-fx-swaps-and-cross-currency-basis-swaps), para relação entre FX swaps e funding.
- BIS/CPMI. [Correspondent banking data](https://www.bis.org/committees/cpmi/payment) e BIS (2020), [Payments without borders](https://www.bis.org/publications/payments-without-borders). Cadeias de correspondentes, conversão, contas e sistemas de pagamento.
- Swift. [What is Swift?](https://www.swift.com/about-us/who-we-are/what-swift). Papel da rede de comunicação interbancária; a efetiva movimentação dos recursos cabe às instituições e aos sistemas de pagamento.
- BIS (2022). [FX settlement risk: an unsettled issue](https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue). Risco de liquidação cambial, netting e PvP.

<!-- AUTHOR: Design System 1.1.0, Lesson Specification 2.0.0, Lesson Template 2.0.0, schema 1.0. Referências verificadas em 28/12/2026. Cenários totalmente hipotéticos, sem informação institucional interna, sem tarifas/tributos atuais e sem recomendação de produto. Fórmulas e premissas valem exclusivamente no modelo definido. Markdown canônico para revisão; geração e QA visual do HTML permanecem com o implementador. -->
