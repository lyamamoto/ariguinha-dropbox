---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 3
week_title: "Banking & Treasury"
lesson_number: 13
lesson_id: "aqf-w03-l13"
title: "Mesas de trading e market making"
version: "0.1.0"
status: "draft"
guiding_question: "Como uma mesa que oferece liquidez transforma negociações em resultado sem assumir inadvertidamente risco direcional excessivo?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l03", "aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l09", "aqf-w02-l10", "aqf-w03-l11", "aqf-w03-l12"]
learning_objectives:
  - "Distinguir negociação por conta própria, facilitação de clientes, execução como agente, hedge e market making."
  - "Construir bid e ask a partir de uma referência de valor, custos, risco e inventário, explicando o papel do spread e do skew."
  - "Decompor o resultado de um negócio em margem de execução, movimento de preço, custo de hedge e demais despesas, reconhecendo seleção adversa."
  - "Comparar hedge imediato com gestão de inventário e internalização de fluxos, compreendendo o trade-off entre custo e risco."
  - "Identificar informações e controles necessários a uma mesa de trading eletrônico."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 25
next_lesson_id: "aqf-w03-l14"
tags: ["trading", "market making", "RFQ", "spread", "inventory", "adverse selection", "markout", "hedging"]
---

# Mesas de trading e market making

## 1. Motivação — Se a mesa compra barato e vende caro, por que ela pode perder dinheiro?

Uma mesa oferece comprar um ativo por R$ 99,80 e vender por R$ 100,20. Um cliente compra 1.000 unidades por R$ 100,20.

Se a referência de mercado naquele instante era R$ 100,00, a mesa vendeu com uma margem bruta de R$ 200 em relação a essa referência.

Mas, antes de recomprar as unidades necessárias para neutralizar a exposição, o mercado sobe para R$ 100,30. A recompra por esse novo preço já custaria R$ 100 a mais do que a receita da venda, mesmo antes das despesas de execução.

A mesa não recebe automaticamente o spread completo anunciado só porque ofereceu preços dos dois lados. É preciso olhar para **quais negócios são executados, como o inventário muda e a que preço a exposição é administrada**.

Esta aula apresenta uma visão econômica de trading e market making. Todos os preços, volumes e políticas aqui utilizados são hipotéticos e não representam estratégias ou parâmetros de uma instituição real.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Distinguir negociação por conta própria, facilitação de clientes, execução como agente, hedge e market making.
- Construir bid e ask a partir de uma referência de valor, custos, risco e inventário, explicando o papel do spread e do skew.
- Decompor o resultado de um negócio em margem de execução, movimento de preço, custo de hedge e demais despesas, reconhecendo seleção adversa.
- Comparar hedge imediato com gestão de inventário e internalização de fluxos, compreendendo o trade-off entre custo e risco.
- Identificar informações e controles necessários a uma mesa de trading eletrônico.

**Pré-requisitos principais:** Aulas 01, 03, 04, 05 e 09 a 12.

## 3. O que faz uma mesa de trading?

Uma **mesa de trading** é uma unidade que negocia instrumentos financeiros e administra as posições decorrentes de sua atividade, dentro de determinado mandato. O motivo econômico de uma ordem é tão importante quanto a ordem em si.

| Atividade | Objetivo e fonte econômica de resultado |
|---|---|
| Execução como agente (*agency*) | Executar em nome do cliente, conforme mandato e condições; receitas podem vir de comissões e serviços. Não é necessariamente a contraparte principal da negociação econômica. |
| Facilitação de clientes como principal (*principal/dealer*) | A instituição é contraparte do cliente, utiliza seus recursos e assume o risco decorrente da negociação. Pode obter margem de preço, mas precisa gerir a exposição e os custos. |
| Market making | Oferecer liquidez negociável de forma recorrente, tipicamente com preços de compra e venda; administrar inventário para sustentar essa atividade. |
| Negociação direcional ou relativa | Assumir exposições com o objetivo de obter resultado de movimentos de preço ou relações entre instrumentos, conforme o mandato. |
| Hedge | Negociar para compensar uma exposição existente ou assumida dentro da política aplicável; a ordem não precisa ser motivada por expectativa direcional de lucro. |

Uma mesa pode exercer mais de uma dessas atividades. Na Aula 12, vimos ainda que mesas podem executar operações para administrar riscos do balanço da própria instituição. O *trading book* e o *banking book* obedecem classificações e políticas específicas; não são separados apenas por qual equipe clicou na ordem.

Um **market maker (formador de mercado)** fornece preços aos quais está disposto a negociar. Um cliente que precisa comprar ou vender encontra uma contraparte sem necessariamente ter de aguardar o aparecimento de outro cliente com a necessidade oposta. O formador pode aceitar temporariamente esse desequilíbrio no próprio inventário.

Em alguns mercados, existem programas formais de formação de mercado. A B3, por exemplo, descreve publicamente parâmetros como quantidade mínima, spread máximo e presença durante a sessão. Nem toda oferta passiva ou serviço de liquidez é uma atividade de formador credenciado; obrigações, incentivos e condições dependem do mercado e do programa.

### Como os preços chegam ao cliente?

| Modelo de interação | Funcionamento |
|---|---|
| Livro central de ofertas (CLOB) | Participantes publicam ordens de compra e venda. Uma ordem que encontra contraparte executa de acordo com as regras do mercado. |
| RFQ (*Request for Quote*) | O cliente solicita cotação para determinado instrumento e tamanho. Um ou mais dealers respondem, e o negócio ocorre caso se cumpram as condições da negociação. |
| Streaming de preços (incluindo RFS, *Request for Stream*, em alguns mercados) | O provedor disponibiliza preços atualizados ao longo do tempo, de acordo com instrumento, tamanho, validade e condições de execução. |

O modelo de interação influencia o tamanho da negociação, a atualização de preços, o risco de cotação desatualizada e a formação da posição do dealer. A mera publicação de uma cotação ou resposta a RFQ não equivale a um negócio executado.

## 4. Da referência de valor à cotação

Na Aula 04, estudamos bid, ask e o preço médio (mid) de um livro de ofertas. Para um dealer, o problema é mais amplo: a partir dos preços que observa no mercado, definir **quanto está disposto a pagar para comprar e quanto exige para vender**.

O preço de referência pode ser o mid de um mercado líquido, um valor estimado por uma curva de juros ou um preço calculado a partir dos instrumentos de hedge. Ele precisa considerar qualidade, atualidade e unidades dos dados. Não é necessariamente um preço executável para qualquer tamanho.

Uma representação simplificada é:

$$
\mathrm{bid}=m_q-h,\qquad \mathrm{ask}=m_q+h
$$

em que $m_q$ é o centro de cotação e $h>0$ é o meio-spread em reais por unidade. O spread completo é $2h$.

Se a referência inicial for R$ 100,00, com meio-spread de R$ 0,20, temos bid de R$ 99,80 e ask de R$ 100,20. O spread completo é de R$ 0,40, ou 40 pontos-base em relação à referência de R$ 100,00 (1 bp = 0,01 ponto percentual).

A formação do spread pode refletir custos de hedge, tarifas, risco de inventário, velocidade de atualização, tamanho do negócio, liquidez, custo de funding, margem comercial e seleção adversa. Quanto maior o spread, maior a margem unitária potencial em relação à referência, mas uma cotação menos competitiva pode receber menos negócios. Não há garantia de que aumentar o spread aumentará o resultado total.

### Inventário e skew

O **inventário** é a posição líquida econômica mantida pela mesa. Uma posição positiva representa exposição comprada; uma posição negativa, exposição vendida.

Se uma mesa já estiver comprada, novas compras aumentam sua exposição. Ela pode, em uma política de controle de inventário, tornar seus bids menos agressivos e seus asks relativamente mais agressivos, deslocando o centro da cotação para baixo. A ideia é dificultar novas compras e favorecer vendas. Na direção oposta, uma mesa vendida pode deslocar as duas cotações para cima para aumentar a atratividade das compras e reduzir o incentivo a novas vendas.

Essa alteração é chamada de *inventory skew*. Não equivale necessariamente a alterar o spread completo. O centro e a largura da cotação são duas decisões diferentes; em uma implementação real, a largura, as quantidades e a assimetria de preços também podem mudar.

```aqf-widget
schema_version: "1.0"
id: inventory-skew-and-quotes
type: financial-simulator
title: "Como o inventário modifica bid e ask?"
learning_objective: "Distinguir deslocamento do centro por inventário, largura do spread e capacidade de cotar cada lado dentro de um limite."
instruction: "Mude a posição líquida, o meio-spread e a intensidade do skew. Compare os preços de compra e venda da mesa e a quantidade máxima que cada lado poderia negociar neste modelo."
data:
  kind: hypothetical
  reference_BRL_per_unit: 100
  inventory_limit_units: 1000
  max_quote_size_units: 250
assumptions:
  - "Ativo linear fictício com referência m=R$ 100 por unidade; q positivo significa comprado pela mesa. Limite de posição simétrico de ±1.000 unidades e lote máximo de cotação de 250 unidades em cada lado."
  - "Regra ilustrativa linear: skew em bps = intensidade máxima vezes q/1.000. Quando q positivo, subtrair skew da referência ao calcular centro; quando negativo, adicionar. Meio-spread constante em bps da referência m. Não é o modelo teórico de Avellaneda–Stoikov nem uma estratégia otimizada."
  - "Quantidade disponível por lado limita uma eventual execução individual naquele lado, com inventário já reconciliado, sem outras ordens pendentes e sem simultaneidade. Não modelar probabilidade de fill, livro externo, risco de basis, tick discreto, tarifas ou exigências formais de market maker. Quando tamanho zero, não publicar aquele lado: preço calculado é apenas indicativo da fórmula."
  - "Mid é referência analítica, não livro executável. Bid/ask podem estar ambos de um mesmo lado da referência; não concluir daí que uma ordem seria passiva ou agressiva em um mercado real."
inputs:
  - {id: inventory, label: "Inventário líquido da mesa", type: slider, unit: "unidades", min: -1000, max: 1000, step: 125, default: 500}
  - {id: half_spread_bps, label: "Meio-spread em relação à referência", type: slider, unit: "bps", min: 5, max: 40, step: 5, default: 20}
  - {id: max_skew_bps, label: "Intensidade de skew no limite de posição", type: slider, unit: "bps", min: 0, max: 30, step: 5, default: 20}
model:
  definitions:
    - {symbol: inventory, unit: "unidades", meaning: "Posição líquida inicial da mesa"}
    - {symbol: half_spread_bps, unit: "bps", meaning: "Meio-spread relativo a referência m"}
    - {symbol: max_skew_bps, unit: "bps", meaning: "Magnitude do deslocamento no limite absoluto de inventário"}
    - {symbol: mid, unit: "BRL/unidade", meaning: "Referência fixa de valor do ativo"}
    - {symbol: limit, unit: "unidades", meaning: "Limite absoluto de posição"}
    - {symbol: max_size, unit: "unidades", meaning: "Tamanho máximo de cada cotação"}
    - {symbol: skew_bps, unit: "bps", meaning: "Deslocamento com sinal a ser subtraído do mid"}
    - {symbol: skew_abs, unit: "BRL/unidade", meaning: "Deslocamento em reais com sinal a ser subtraído"}
    - {symbol: quote_center, unit: "BRL/unidade", meaning: "Centro de cotação ajustado pela posição"}
    - {symbol: half_spread, unit: "BRL/unidade", meaning: "Meio-spread em reais"}
    - {symbol: bid, unit: "BRL/unidade", meaning: "Preço indicativo de compra pela mesa"}
    - {symbol: ask, unit: "BRL/unidade", meaning: "Preço indicativo de venda pela mesa"}
    - {symbol: quoted_spread, unit: "BRL/unidade", meaning: "Largura completa entre as cotações indicativas"}
    - {symbol: full_spread_bps, unit: "bps", meaning: "Spread completo relativo ao mid fixo"}
    - {symbol: bid_size, unit: "unidades", meaning: "Máximo que a mesa pode comprar em uma execução individual"}
    - {symbol: ask_size, unit: "unidades", meaning: "Máximo que a mesa pode vender em uma execução individual"}
    - {symbol: after_buy, unit: "unidades", meaning: "Posição se executar apenas a compra de bid_size"}
    - {symbol: after_sell, unit: "unidades", meaning: "Posição se executar apenas a venda de ask_size"}
  expressions:
    - {target: mid, formula: "100"}
    - {target: limit, formula: "1000"}
    - {target: max_size, formula: "250"}
    - {target: skew_bps, formula: "max_skew_bps*inventory/limit"}
    - {target: skew_abs, formula: "mid*skew_bps/10000"}
    - {target: quote_center, formula: "mid-skew_abs"}
    - {target: half_spread, formula: "mid*half_spread_bps/10000"}
    - {target: bid, formula: "quote_center-half_spread"}
    - {target: ask, formula: "quote_center+half_spread"}
    - {target: quoted_spread, formula: "2*half_spread"}
    - {target: full_spread_bps, formula: "10000*quoted_spread/mid"}
    - {target: bid_size, formula: "min(max_size,max(0,limit-inventory))"}
    - {target: ask_size, formula: "min(max_size,max(0,limit+inventory))"}
    - {target: after_buy, formula: "inventory+bid_size"}
    - {target: after_sell, formula: "inventory-ask_size"}
visualization:
  kind: quote-skew
  layout: "Gráfico horizontal de preços com domínio fixo [99.2,100.8] BRL/unidade. Linha vertical em mid=100, marcadores distintos para centro de cotação quote_center, bid e ask; faixa neutra entre bid e ask dimensionada pelo spread completo. Em uma segunda linha comparativa abaixo, bid e ask sem skew (100−half_spread,100+half_spread) e centro em mid, mesma escala. Evitar sobreposição de rótulos por faixas/níveis separados e valores em tabela; precisão de quatro casas para calcular e exibir preços, com zero final opcionalmente retirado. Quando side size zero, marcador daquele preço indicativo é vazado/cinza e rotulado 'lado suspenso — sem cotação executável'; não sugerir mercado a duas pontas ativo se só uma está habilitada. Abaixo, régua horizontal de inventário de −1.000 a +1.000 unidades marcando posição atual e dois possíveis estados alternativos after_buy e after_sell, rotulados com respectivas quantidades e direção; os dois estados são hipóteses mutuamente alternativas, não fills simultâneos. Cartões bid/ask de tamanho, centro e spread completo. Mostrar texto de intenção 'comprado: desloca para baixo', 'vendido: desloca para cima' apenas quando skew não zero; se zero indicar ausência de deslocamento. Desktop dois painéis empilhados ou lado a lado com tabelas; mobile manter comparação na mesma escala e não depender de hover."
outputs:
  - {id: center, variable: quote_center, label: "Centro de cotação", unit: "BRL/unidade", decimals: 4}
  - {id: shift, variable: skew_bps, label: "Skew subtraído da referência", unit: "bps", decimals: 2}
  - {id: bid, variable: bid, label: "Bid calculado (compra pela mesa)", unit: "BRL/unidade", decimals: 4}
  - {id: bid_size, variable: bid_size, label: "Quantidade disponível de compra", unit: "unidades", decimals: 0}
  - {id: ask, variable: ask, label: "Ask calculado (venda pela mesa)", unit: "BRL/unidade", decimals: 4}
  - {id: ask_size, variable: ask_size, label: "Quantidade disponível de venda", unit: "unidades", decimals: 0}
  - {id: full_spread, variable: full_spread_bps, label: "Spread indicativo completo", unit: "bps", decimals: 2}
  - {id: after_buy, variable: after_buy, label: "Inventário se executar a compra cotada", unit: "unidades", decimals: 0}
  - {id: after_sell, variable: after_sell, label: "Inventário se executar a venda cotada", unit: "unidades", decimals: 0}
behavior:
  update: "Recalcular preços e tamanhos em um único estado; manter a referência fixa; preços calculados não são enviados a mercado. Se um lado não tem capacidade, substituir a indicação de cotação por estado suspenso com preço apenas indicativo, mantendo spread matemático identificado como indicativo. Não modificar inventory ao mover controles. Conservar precisão completa e arredondar somente ao exibir; escalas fixas. Ajuste de skew não altera largura quando meio-spread constante. Ajuste de quantidade não pressupõe fill."
  reset: true
  invalid_input: "Rejeitar valores não finitos ou fora de domínio/passo; preservar último estado válido e indicar erro."
  persistence: false
experiments:
  - action: "Mantenha meio-spread 20 bps e intensidade 20 bps; compare posição +500, 0 e −500."
    question: "O spread completo muda? O que acontece com o centro?"
    expected_insight: "Centro 99,90, 100,00 e 100,10 respectivamente; largura sempre 40 bps. O deslocamento altera a competitividade relativa de comprar e vender, não a largura."
  - action: "Aumente posição para +1.000 com os parâmetros padrão restantes."
    question: "Quanto a mesa pode comprar? Quanto pode vender?"
    expected_insight: "Bid size zero (lado suspenso), ask size 250; se vender tudo desse lado, posição passa a +750. A fórmula ainda calcula preços indicativos."
  - action: "Com +500 de inventário, reduza intensidade de skew a zero e altere meio-spread."
    question: "É possível alargar a cotação sem deslocar seu centro?"
    expected_insight: "Sim. Centro 100,00; bid e ask se afastam/ aproximam simetricamente com o meio-spread."
fallback:
  description: "Com inventário comprado de 500 unidades, referência R$ 100, meio-spread 20 bps e intensidade máxima 20 bps, skew subtraído=10 bps (R$ 0,10), centro R$ 99,90, bid R$ 99,70 e ask R$ 100,10. Spread 40 bps (R$ 0,40). Quantidade máxima de cada lado 250; se somente comprar, posição +750; se somente vender, +250."
  default_inputs: {inventory: 500, half_spread_bps: 20, max_skew_bps: 20}
  default_outputs: {mid: 100, limit: 1000, max_size: 250, skew_bps: 10, skew_abs: 0.1, quote_center: 99.9, half_spread: 0.2, bid: 99.7, ask: 100.1, quoted_spread: 0.4, full_spread_bps: 40, bid_size: 250, ask_size: 250, after_buy: 750, after_sell: 250}
  alternative_text: "A cotação com posição comprada se desloca para baixo sem reduzir seu spread completo. A régua de posição mostra que comprar aumenta o inventário e vender diminui; no limite absoluto, o lado que agravaria a exposição é suspenso."
validation:
  numerical_cases:
    - {name: baseline, inputs: {inventory: 500, half_spread_bps: 20, max_skew_bps: 20}, expected: {skew_bps: 10, quote_center: 99.9, bid: 99.7, ask: 100.1, full_spread_bps: 40, bid_size: 250, ask_size: 250, after_buy: 750, after_sell: 250}, tolerance: 0.000001}
    - {name: flat, inputs: {inventory: 0, half_spread_bps: 20, max_skew_bps: 20}, expected: {skew_bps: 0, quote_center: 100, bid: 99.8, ask: 100.2, bid_size: 250, ask_size: 250, after_buy: 250, after_sell: -250}, tolerance: 0.000001}
    - {name: short, inputs: {inventory: -500, half_spread_bps: 20, max_skew_bps: 20}, expected: {skew_bps: -10, quote_center: 100.1, bid: 99.9, ask: 100.3, full_spread_bps: 40, after_buy: -250, after_sell: -750}, tolerance: 0.000001}
    - {name: long_limit, inputs: {inventory: 1000, half_spread_bps: 20, max_skew_bps: 20}, expected: {quote_center: 99.8, bid: 99.6, ask: 100, bid_size: 0, ask_size: 250, after_buy: 1000, after_sell: 750}, tolerance: 0.000001}
    - {name: short_limit, inputs: {inventory: -1000, half_spread_bps: 40, max_skew_bps: 30}, expected: {quote_center: 100.3, bid: 99.9, ask: 100.7, full_spread_bps: 80, bid_size: 250, ask_size: 0, after_buy: -750, after_sell: -1000}, tolerance: 0.000001}
    - {name: narrow_both_below_reference, inputs: {inventory: 750, half_spread_bps: 5, max_skew_bps: 30}, expected: {skew_bps: 22.5, quote_center: 99.775, bid: 99.725, ask: 99.825, full_spread_bps: 10, after_buy: 1000, after_sell: 500}, tolerance: 0.000001}
    - {name: partial_bid_capacity, inputs: {inventory: 875, half_spread_bps: 20, max_skew_bps: 20}, expected: {skew_bps: 17.5, quote_center: 99.825, bid: 99.625, ask: 100.025, bid_size: 125, ask_size: 250, after_buy: 1000, after_sell: 625}, tolerance: 0.000001}
    - {name: skew_disabled, inputs: {inventory: 500, half_spread_bps: 40, max_skew_bps: 0}, expected: {skew_bps: 0, quote_center: 100, bid: 99.6, ask: 100.4, full_spread_bps: 80}, tolerance: 0.000001}
  invariants:
    - "bid<ask; (bid+ask)/2=quote_center; ask-bid=quoted_spread; full_spread_bps=2*half_spread_bps."
    - "Skew tem sinal de inventory quando intensidade positiva; centro se desloca em sentido contrário. Preços, inclusive comparação sem skew, cabem no eixo."
    - "Tamanhos entre zero e 250; after_buy e after_sell pertencem a [−1000,1000]. Tamanho zero suspende lado; não supõe execução."
  interactions:
    - "Mover inventário positivo/neutro/negativo e alternar intensidade zero; testar extremos de posição e suspensão de um lado."
    - "Alterar meio-spread não muda centro nem quantidades. Alterar intensidade não muda spread nem capacidade."
    - "Restaurar retorna +500/20/20; valores acessíveis sem hover e estado de disponibilidade além de cor."
```

O skew é um exemplo de controle econômico, não uma garantia de reversão do inventário. O mercado pode não aceitar as novas cotações, ou aceitar justamente aquelas que pioram a exposição. O tamanho cotado e os limites também devem considerar ordens já pendentes, cuja reserva de capacidade vimos na Aula 10.

## 5. De onde vem o resultado de uma negociação?

Se o market maker compra 1.000 unidades a R$ 99,80 e vende as mesmas 1.000 unidades a R$ 100,20, enquanto a referência de mercado não muda, obtém R$ 400 de resultado bruto dos dois negócios. Essa é a realização do spread completo nessa hipótese particular. Frequentemente, porém, a mesa recebe apenas uma ponta antes que o mercado se mova.

Voltemos ao exemplo da abertura. A mesa vende 1.000 unidades ao cliente a R$ 100,20, formando posição vendida. A referência inicial é R$ 100,00; no instante em que deseja fazer o hedge, é R$ 100,30. Supomos que consiga recomprar as 1.000 unidades a R$ 100,35, pagando R$ 0,05 por unidade acima da nova referência, e que incorra em R$ 10 de tarifas totais.

| Componente de resultado | Cálculo | P&L |
|---|---|---:|
| Margem inicial de execução | 1.000 × (100,20 − 100,00) | +R$ 200 |
| Movimento de mercado entre execução e hedge | −1.000 × (100,30 − 100,00) | −R$ 300 |
| Custo do hedge em relação à nova referência | −1.000 × (100,35 − 100,30) | −R$ 50 |
| Tarifas explícitas | | −R$ 10 |
| **Resultado líquido** | 200 − 300 − 50 − 10 | **−R$ 160** |

Podemos reconciliar o resultado de forma independente: a mesa recebeu R$ 100.200 na venda inicial, gastou R$ 100.350 na recompra e pagou R$ 10 em tarifas. Terminou sem posição, com perda de R$ 160.

O hedge neutralizou o risco direcional **a partir da sua execução**. Ele não apagou o resultado produzido pelo movimento de preço anterior. Na prática, o hedge pode ser realizado com um instrumento diferente do negócio original; nesse caso, é necessário considerar a relação entre as exposições, diferenças de base, multiplicadores de contrato, moedas e liquidez.

### Seleção adversa e markout

Nem todos os negócios executados são uma amostra aleatória das cotações oferecidas. Um participante pode decidir comprar de uma mesa justamente quando a sua oferta de venda está relativamente barata frente a informações, preços externos ou condições de mercado que a mesa ainda não incorporou.

Essa assimetria é uma forma de **seleção adversa**. Mesmo que não haja informação privada, uma cotação desatualizada pode ser mais suscetível a execuções nos momentos em que seu preço é desfavorável à mesa. O risco de exposição após as execuções não é necessariamente simétrico.

Uma métrica prática é medir o *markout*, ou resultado marcado a uma referência de mercado posterior. Definimos explicitamente a convenção do ponto de vista da mesa:

$$
\mathrm{Markout}(\tau)=d\,(m_{t+\tau}-p_{\mathrm{exec}})
$$

em que $d$ é a quantidade com sinal (positiva na compra da mesa e negativa na venda), $p_{\mathrm{exec}}$ é o preço negociado e $m_{t+\tau}$ a referência escolhida após um intervalo $\tau$. A medida está em reais nesta definição; pode ser normalizada por unidade ou nocional. Há outras convenções para markout e spread efetivo/realizado; a direção, referência, horizonte e unidade devem ser documentados.

No exemplo anterior, $d=-1.000$ e $m_{t+\tau}=100{,}30$. O markout é −R$ 100 naquele horizonte, antes do custo do hedge e das tarifas. Um markout negativo isolado pode refletir acaso ou mudança de mercado; uma distribuição persistentemente desfavorável, analisada por instrumento, tamanho, horário, lado e horizonte, é um sinal para investigar seleção adversa e qualidade da cotação. Não prova, isoladamente, que alguém possui informação privada.

```aqf-widget
schema_version: "1.0"
id: execution-edge-markout-hedge
type: financial-simulator
title: "Spread positivo, negócio negativo?"
learning_objective: "Decompor a margem de um negócio, o markout posterior, a execução do hedge e as tarifas, conciliando P&L e fluxos."
instruction: "Selecione compra ou venda pela mesa, meio-spread, movimento de mercado e custo de hedge. Compare a margem no instante do negócio com o resultado após zerar a posição."
data:
  kind: hypothetical
  mid_initial_BRL: 100
  trade_quantity_units: 1000
  explicit_total_fees_BRL: 10
assumptions:
  - "Mesa inicialmente sem posição. Executa uma negociação com cliente de 1.000 unidades: compra no bid ou vende no ask, simétricos em torno de uma referência inicial de R$ 100. Não há skew neste widget. Um hedge de mesma quantidade e instrumento encerra integralmente a posição em instante posterior."
  - "Movimento da referência é expresso em bps de R$ 100; custo de execução do hedge também em bps da referência inicial, por unidade, sempre desfavorável ao lado do hedge. Referências são mids hipotéticos e preços efetivos de hedge são construídos por essa regra; não são cotações reais."
  - "Tarifas totais de R$ 10 pelos dois negócios, não contidas no custo relativo do hedge. Não há funding, empréstimo de ativo, outros custos, atraso adicional, parcial, slippage dependente do tamanho ou risco de liquidação. O markout corresponde ao instante de referência anterior à execução do hedge e não inclui sua despesa nem taxas."
inputs:
  - id: side
    label: "Lado da negociação com cliente (visão da mesa)"
    type: select
    unit: "lado"
    options:
      - {id: buy, label: "Mesa compra / cliente vende"}
      - {id: sell, label: "Mesa vende / cliente compra"}
    default: sell
  - {id: half_spread_bps, label: "Meio-spread capturado sobre a referência", type: slider, unit: "bps", min: 5, max: 30, step: 5, default: 20}
  - {id: mid_move_bps, label: "Movimento da referência até o hedge", type: slider, unit: "bps da referência inicial", min: -60, max: 60, step: 10, default: 30}
  - {id: hedge_cost_bps, label: "Custo unitário de execução do hedge", type: slider, unit: "bps da referência inicial", min: 0, max: 15, step: 5, default: 5}
model:
  definitions:
    - {symbol: side, unit: "lado", meaning: "buy ou sell do ponto de vista da mesa"}
    - {symbol: half_spread_bps, unit: "bps", meaning: "Distância do preço executado em relação ao mid inicial"}
    - {symbol: mid_move_bps, unit: "bps", meaning: "Movimento de referência com sinal"}
    - {symbol: hedge_cost_bps, unit: "bps", meaning: "Custo adverso por unidade no hedge"}
    - {symbol: m0, unit: "BRL/unidade", meaning: "Referência inicial"}
    - {symbol: q, unit: "unidades", meaning: "Magnitude da quantidade negociada"}
    - {symbol: s, unit: "sinal", meaning: "+1 para compra do ativo pela mesa, −1 para venda pela mesa"}
    - {symbol: signed_qty, unit: "unidades", meaning: "Posição originada pelo negócio de cliente"}
    - {symbol: half_spread, unit: "BRL/unidade", meaning: "Meio-spread em reais por unidade"}
    - {symbol: transaction_price, unit: "BRL/unidade", meaning: "Preço negociado com cliente"}
    - {symbol: m1, unit: "BRL/unidade", meaning: "Referência posterior imediatamente antes do hedge"}
    - {symbol: unit_hedge_cost, unit: "BRL/unidade", meaning: "Desvio adverso do preço de hedge do mid posterior"}
    - {symbol: hedge_price, unit: "BRL/unidade", meaning: "Preço efetivo hipotético do negócio de hedge"}
    - {symbol: gross_edge, unit: "BRL", meaning: "Resultado marcado ao mid inicial"}
    - {symbol: market_move, unit: "BRL", meaning: "Movimento de valor da posição entre os dois mids"}
    - {symbol: markout, unit: "BRL", meaning: "Resultado do negócio original marcado ao mid posterior"}
    - {symbol: hedge_cost, unit: "BRL", meaning: "Magnitude do custo de hedge relativo ao mid posterior"}
    - {symbol: fees, unit: "BRL", meaning: "Tarifas explícitas em magnitude"}
    - {symbol: pnl, unit: "BRL", meaning: "Resultado líquido de todos os componentes até posição final zerada"}
    - {symbol: client_cashflow, unit: "BRL", meaning: "Fluxo de principal da mesa no negócio com cliente"}
    - {symbol: hedge_cashflow, unit: "BRL", meaning: "Fluxo de principal no hedge"}
  expressions:
    - {target: m0, formula: "100"}
    - {target: q, formula: "1000"}
    - {target: s, formula: "1 if side == 'buy' else -1"}
    - {target: signed_qty, formula: "s*q"}
    - {target: half_spread, formula: "m0*half_spread_bps/10000"}
    - {target: transaction_price, formula: "m0-s*half_spread"}
    - {target: m1, formula: "m0*(1+mid_move_bps/10000)"}
    - {target: unit_hedge_cost, formula: "m0*hedge_cost_bps/10000"}
    - {target: hedge_price, formula: "m1-s*unit_hedge_cost"}
    - {target: gross_edge, formula: "q*half_spread"}
    - {target: market_move, formula: "signed_qty*(m1-m0)"}
    - {target: markout, formula: "gross_edge+market_move"}
    - {target: hedge_cost, formula: "q*unit_hedge_cost"}
    - {target: fees, formula: "10"}
    - {target: pnl, formula: "markout-hedge_cost-fees"}
    - {target: client_cashflow, formula: "-signed_qty*transaction_price"}
    - {target: hedge_cashflow, formula: "signed_qty*hedge_price"}
visualization:
  kind: market-making-trade-attribution
  layout: "Painel superior formato linha temporal em dois instantes: t0, referência m0 e preço efetivo transaction_price com lado da mesa e posição criada signed_qty; t1, referência m1 e hedge_price com lado contrário e posição final zero. Representar quatro marcadores em eixo de preço comum fixo 99,20 a 100,80 BRL/unidade; linha de referência m0 constante. Os dois instantes são snapshots, não caminho contínuo conhecido. Setas ou faixas distinguem edge inicial, movimento de mid e custo de hedge. Painel inferior waterfall de P&L em BRL, eixo fixo −800 a 1000: gross_edge (subtotal desde 0), market_move (delta com sinal), markout (subtotal desde 0), −hedge_cost, −fees, pnl (subtotal desde 0). Conectores e rótulos com sinais; subtotais não voltam a ser adicionados. Quando custo zero não inventar área; quando markout ou P&L negativo rotular distintamente. Mostrar reconciliação independente client_cashflow+hedge_cashflow−fees (sinais), e cartões P&L inicial, markout e P&L líquido. Alterar lado troca rótulos e direção do negócio, não a convenção de sinais. Não classificar uma execução individual como evidência de informação privilegiada. Mobile empilha e preserva tabela, unidades e valores legíveis."
outputs:
  - {id: execution_price, variable: transaction_price, label: "Preço do negócio com cliente", unit: "BRL/unidade", decimals: 4}
  - {id: signed_qty, variable: signed_qty, label: "Posição originada pela mesa", unit: "unidades", decimals: 0}
  - {id: mid_after, variable: m1, label: "Referência após movimento", unit: "BRL/unidade", decimals: 4}
  - {id: hedge_price, variable: hedge_price, label: "Preço efetivo do hedge", unit: "BRL/unidade", decimals: 4}
  - {id: edge, variable: gross_edge, label: "Margem inicial frente ao mid", unit: "BRL", decimals: 2}
  - {id: move, variable: market_move, label: "Resultado de movimento antes do hedge", unit: "BRL", decimals: 2}
  - {id: markout, variable: markout, label: "Markout da mesa no instante posterior", unit: "BRL", decimals: 2}
  - {id: hedge_cost, variable: hedge_cost, label: "Custo da execução de hedge (magnitude)", unit: "BRL", decimals: 2}
  - {id: fees, variable: fees, label: "Tarifas explícitas (magnitude)", unit: "BRL", decimals: 2}
  - {id: pnl, variable: pnl, label: "P&L líquido com posição zerada", unit: "BRL", decimals: 2}
behavior:
  update: "side usa IDs buy/sell; expressão condicional s=1 se buy, senão −1. Recalcular preços, posição, fluxo, markout e P&L simultaneamente. Hedge é sempre no lado contrário da execução original. Mid e volumes não se confundem com fluxo de principal; tarifas subtraídas uma vez, custo de hedge já embutido em hedge_price. Verificar reconciliação com fluxos em precisão integral. Sinal negativo não é censurado; considerar quase zero apenas para formatação dentro de 1e−8 BRL. Não extrapolar do caso isolado."
  reset: true
  invalid_input: "Aceitar apenas IDs buy e sell e números finitos com domínio/passo; preservar estado anterior e indicar invalidade."
  persistence: false
experiments:
  - action: "Use venda pela mesa, meio-spread 20 bps, movimento +30 bps e custo de hedge 5 bps."
    question: "Qual parcela tornou o markout negativo e por que o resultado final é ainda menor?"
    expected_insight: "Margem 200, movimento −300, markout −100. Custo de hedge 50 e tarifas 10 levam P&L a −160 reais."
  - action: "Mantenha os parâmetros e troque para compra pela mesa."
    question: "O mesmo movimento afeta igualmente os dois lados?"
    expected_insight: "Compra origina exposição positiva; movimento passa a +300, markout +500 e P&L +440 reais. A margem inicial é a mesma."
  - action: "Volte à venda e use movimento zero. Compare hedge cost zero e 15 bps."
    question: "Mesmo com preço de referência constante, quanto resta da margem?"
    expected_insight: "P&L 190 reais sem custo relativo de hedge; 40 reais com custo de 150 reais, em ambos os casos após tarifas de 10 reais."
fallback:
  description: "Mesa vende 1.000 a R$ 100,20 (m0=100,00, meio-spread 20 bps). Mid posterior sobe a R$ 100,30 (30 bps); hedge compra a R$ 100,35 (custo 5 bps). Margem inicial +200; movimento −300; markout −100; custo de hedge −50; tarifas −10; P&L −160 reais. Fluxos: recebe 100.200, paga 100.350 e tarifas 10."
  default_inputs: {side: sell, half_spread_bps: 20, mid_move_bps: 30, hedge_cost_bps: 5}
  default_outputs: {m0: 100, q: 1000, s: -1, signed_qty: -1000, half_spread: 0.2, transaction_price: 100.2, m1: 100.3, unit_hedge_cost: 0.05, hedge_price: 100.35, gross_edge: 200, market_move: -300, markout: -100, hedge_cost: 50, fees: 10, pnl: -160, client_cashflow: 100200, hedge_cashflow: -100350}
  alternative_text: "A venda ao cliente cria exposição negativa. A alta de preço supera a margem inicial; recomprar acima da nova referência custa mais e o resultado fica negativo após as despesas."
validation:
  numerical_cases:
    - {name: baseline, inputs: {side: sell, half_spread_bps: 20, mid_move_bps: 30, hedge_cost_bps: 5}, expected: {signed_qty: -1000, transaction_price: 100.2, m1: 100.3, hedge_price: 100.35, gross_edge: 200, market_move: -300, markout: -100, hedge_cost: 50, pnl: -160, client_cashflow: 100200, hedge_cashflow: -100350}, tolerance: 0.000001}
    - {name: opposite_side, inputs: {side: buy, half_spread_bps: 20, mid_move_bps: 30, hedge_cost_bps: 5}, expected: {signed_qty: 1000, transaction_price: 99.8, hedge_price: 100.25, market_move: 300, markout: 500, pnl: 440, client_cashflow: -99800, hedge_cashflow: 100250}, tolerance: 0.000001}
    - {name: no_move_no_hedge_cost, inputs: {side: sell, half_spread_bps: 20, mid_move_bps: 0, hedge_cost_bps: 0}, expected: {m1: 100, hedge_price: 100, markout: 200, pnl: 190}, tolerance: 0.000001}
    - {name: no_move_costlier_hedge, inputs: {side: sell, half_spread_bps: 20, mid_move_bps: 0, hedge_cost_bps: 15}, expected: {m1: 100, hedge_price: 100.15, markout: 200, hedge_cost: 150, pnl: 40}, tolerance: 0.000001}
    - {name: exactly_zero_markout, inputs: {side: buy, half_spread_bps: 20, mid_move_bps: -20, hedge_cost_bps: 0}, expected: {transaction_price: 99.8, m1: 99.8, gross_edge: 200, market_move: -200, markout: 0, pnl: -10}, tolerance: 0.000001}
    - {name: worst_in_domain, inputs: {side: sell, half_spread_bps: 5, mid_move_bps: 60, hedge_cost_bps: 15}, expected: {transaction_price: 100.05, m1: 100.6, hedge_price: 100.75, gross_edge: 50, market_move: -600, markout: -550, hedge_cost: 150, pnl: -710}, tolerance: 0.000001}
    - {name: best_in_domain, inputs: {side: buy, half_spread_bps: 30, mid_move_bps: 60, hedge_cost_bps: 0}, expected: {transaction_price: 99.7, m1: 100.6, hedge_price: 100.6, gross_edge: 300, market_move: 600, markout: 900, pnl: 890}, tolerance: 0.000001}
  invariants:
    - "markout=signed_qty*(m1-transaction_price)=gross_edge+market_move; pnl=markout-hedge_cost-fees=client_cashflow+hedge_cashflow-fees."
    - "gross_edge>0 e hedge_cost>=0 independentemente de lado; m1 só depende do movimento; posição final zero."
    - "Todos os níveis cumulativos de resultado cabem em [−800,1000], preços em [99.2,100.8]."
  interactions:
    - "Trocar lado com mesmo movimento inverte resultado de movimento e lado de hedge, nunca sinais de custos."
    - "Testar markout zero com P&L negativo, hedge sem custo relativo (mantendo tarifas) e movimento zero."
    - "Reset retorna venda, 20, +30 e 5. Informação e alternância acessíveis sem hover."
```

Em uma mesa eletrônica, markouts em diferentes horizontes podem ajudar a diagnosticar se a cotação está lenta em relação ao mercado, se determinados tamanhos são difíceis de proteger ou se a estratégia de preços está deixando de refletir custos. O valor de referência precisa estar corretamente sincronizado com a execução, sob pena de medir atraso de dados em vez de resultado econômico.

## 6. Hedge imediato ou internalização de fluxo?

Uma maneira de reduzir o risco direcional é negociar externamente logo após cada negócio com cliente, de modo a compensar a posição. Isso pode reduzir a exposição ao próximo movimento de mercado, mas gera custos: a mesa pode ter de agredir um book, pagar tarifas e lidar com a profundidade disponível.

Outra possibilidade é manter temporariamente parte do inventário, esperando que futuros fluxos de clientes em direções opostas reduzam naturalmente a exposição. Chamamos essa compensação de **internalização de fluxo** neste contexto.

Por exemplo, uma mesa compra 300 unidades de um cliente e, mais tarde, vende 300 unidades a outro. Se a primeira posição permaneceu aberta até a segunda transação, as quantidades se compensam. Isso pode evitar duas operações externas de hedge. Mas, entre os negócios, a mesa ficou comprada. Se o mercado caiu nesse intervalo, poderá ter perdido mais com o inventário do que economizou em execução.

A política de inventário precisa equilibrar esses efeitos. Pode envolver metas de posição, limites, horizontes de hedge, liquidez disponível e tipos de instrumento. A instituição também precisa controlar exposição enquanto ordens de hedge ainda estão pendentes.

### Um caso de seis negócios

Considere um fluxo hipotético de seis negociações com clientes, inicialmente sem inventário. A cada negócio, o cliente aceita o bid ou ask a R$ 0,20 da referência vigente. Para isolar o mecanismo, todo esse fluxo ocorre em todas as políticas comparadas.

| Evento | Referência (R$/unidade) | Quantidade com sinal para a mesa |
|---:|---:|---:|
| 1 | 100,00 | +300 |
| 2 | 100,20 | +300 |
| 3 | 99,00 | −400 |
| 4 | 99,35 | +200 |
| 5 | 99,60 | −500 |
| 6 | 99,30 | +200 |

Volume bruto de clientes de 1.900 unidades; compras menos vendas deixam +100 unidades se não houver hedge. Cada execução tem margem inicial de R$ 0,20 por unidade em relação à referência naquele instante. A margem bruta total, portanto, é R$ 380.

Com um hedge externo de cada negócio, supondo custo de R$ 0,10 por unidade e execução simultânea sem movimento entre o negócio e o hedge, o custo externo seria R$ 190 e o resultado R$ 190. Entre os eventos, a mesa permaneceria zerada.

Com uma política de hedge do excesso de inventário acima de 300 unidades em valor absoluto, e zeragem completa ao final, o volume externo cai para 500 unidades. Só que os movimentos do mercado entre os eventos também geram resultado: nesta trajetória, −R$ 220. A política economiza R$ 140 de execução e perde R$ 220 no inventário. O resultado líquido dos componentes simulados fica em R$ 110.

O mesmo fluxo de clientes, com os mesmos preços de execução relativos, pode produzir resultados diferentes dependendo do inventário carregado entre as negociações.

```aqf-widget
schema_version: "1.0"
id: market-making-internalization-lab
type: financial-simulator
title: "Quanto custa manter inventário entre negócios?"
learning_objective: "Comparar duas políticas de hedge sobre o mesmo caminho de preços e fluxo de clientes, reconciliando volume externo, P&L de inventário, margem de execução e resultado final."
instruction: "Varie o limiar de inventário após ajuste, o custo externo de hedge e o multiplicador de movimentos de preço. Compare o cenário escolhido com hedge imediato de cada negócio, sempre com posição final zerada."
data:
  kind: hypothetical
  reference_BRL: 100
  client_half_spread_BRL_per_unit: 0.20
  events:
    - {id: 1, signed_client_qty: 300, mid_deviation_BRL: 0}
    - {id: 2, signed_client_qty: 300, mid_deviation_BRL: 0.20}
    - {id: 3, signed_client_qty: -400, mid_deviation_BRL: -1.00}
    - {id: 4, signed_client_qty: 200, mid_deviation_BRL: -0.65}
    - {id: 5, signed_client_qty: -500, mid_deviation_BRL: -0.40}
    - {id: 6, signed_client_qty: 200, mid_deviation_BRL: -0.70}
assumptions:
  - "Inventário inicial zero em ativo linear, preços de referência hipotéticos nos seis eventos. Preço evento i = R$ 100 + multiplicador vezes desvio fixo indicado na tabela de dados. Multiplicador zero mantém preço constante; negativo espelha desvios, não inverte a ordem temporal. Mesmo fluxo de clientes em todas as políticas: compra pela mesa tem sinal positivo, venda pela mesa negativo; toda execução ocorre a R$ 0,20 por unidade favoráveis à mesa em relação ao mid vigente."
  - "A política escolhida opera assim: após cada negócio de cliente, compra/vende externamente somente o excedente necessário para trazer inventário ao intervalo [−T,+T]. Este T é limiar pós-hedge, não limite de risco pré-negociação; inventário pode superar T entre o negócio e o ajuste. No evento final adicional, liquida todo inventário remanescente ao mesmo mid do evento 6. A política comparativa fixa T=0 (hedge imediato de cada negócio)."
  - "Toda execução externa ocorre no mesmo instante do negócio de cliente ou da zeragem final, ao mid mais custo adverso por unidade de 100 × hedge_cost_bps/10.000. Custos expressos em bps da referência inicial, e não de mids variáveis. Negócios integralmente executados sem atraso, impacto não linear, margem, funding, taxas explícitas ou outras despesas. Não interpretar trajetória de preços como previsão."
  - "Preço e volume de clientes são exógenos e iguais nas duas políticas, mesmo quando inventário muda. Não modelamos preenchimento de ofertas, otimização da política, limite real de exposição, retorno esperado ou probabilidade de perdas. Resultado é líquido apenas dos custos de execução modelados; análise ex post de trajetória didática."
inputs:
  - {id: threshold, label: "Limiar de inventário após hedge", type: slider, unit: "unidades", min: 0, max: 600, step: 100, default: 300}
  - {id: hedge_cost_bps, label: "Custo unitário externo em relação à referência inicial", type: slider, unit: "bps", min: 0, max: 20, step: 5, default: 10}
  - {id: path_multiplier, label: "Multiplicador do caminho de preços (0 = estável)", type: slider, unit: "x, sinal inverte desvios", min: -2, max: 2, step: 0.5, default: 1}
model:
  definitions:
    - {symbol: threshold, unit: "unidades", meaning: "Limiar T da política escolhida"}
    - {symbol: hedge_cost_bps, unit: "bps", meaning: "Custo adverso por unidade de hedge sobre R$ 100"}
    - {symbol: path_multiplier, unit: "x", meaning: "Multiplicador linear dos desvios de preço"}
    - {symbol: unit_cost, unit: "BRL/unidade", meaning: "Custo unitário externo fixo no cenário"}
    - {symbol: mid, unit: "BRL/unidade por evento", meaning: "Preço de referência de cada evento"}
    - {symbol: client_qty, unit: "unidades por evento", meaning: "Quantidade do negócio de cliente com sinal para a mesa"}
    - {symbol: q_before, unit: "unidades por evento", meaning: "Inventário antes do negócio de cliente"}
    - {symbol: q_pre_hedge, unit: "unidades por evento", meaning: "Inventário depois do negócio de cliente mas antes do hedge"}
    - {symbol: hedge_qty, unit: "unidades por evento", meaning: "Operação externa assinada; positivo compra e negativo venda da mesa"}
    - {symbol: q_after, unit: "unidades por evento", meaning: "Inventário após hedge do evento"}
    - {symbol: client_price, unit: "BRL/unidade por evento", meaning: "Preço do negócio com cliente; não aplicável na zeragem final"}
    - {symbol: hedge_price, unit: "BRL/unidade por evento", meaning: "Preço externo incluindo desvio adverso; não aplicável se hedge_qty=0"}
    - {symbol: inventory_pnl_event, unit: "BRL por evento", meaning: "Resultado da posição anterior devido à variação de mid desde o evento precedente"}
    - {symbol: edge_event, unit: "BRL por evento", meaning: "Margem de execução em relação ao mid vigente"}
    - {symbol: cost_event, unit: "BRL por evento", meaning: "Custo externo do hedge, magnitude positiva"}
    - {symbol: cumulative_pnl, unit: "BRL por evento", meaning: "Resultado acumulado econômico marcado ao mid corrente"}
    - {symbol: cumulative_hedge_volume, unit: "unidades por evento", meaning: "Volume externo acumulado em magnitude"}
    - {symbol: chosen_run, unit: "registro", meaning: "Resultado e tabela da política selecionada"}
    - {symbol: immediate_run, unit: "registro", meaning: "Resultado e tabela calculada com T=0"}
    - {symbol: gross_client_volume, unit: "unidades", meaning: "Volume de clientes em magnitude, soma de valores absolutos"}
    - {symbol: gross_edge, unit: "BRL", meaning: "Soma das margens de execução dos negócios de clientes"}
    - {symbol: net_client_qty, unit: "unidades", meaning: "Soma algébrica do fluxo de clientes"}
    - {symbol: hedge_volume, unit: "unidades", meaning: "Volume bruto externo, incluindo zeragem final"}
    - {symbol: hedge_expense, unit: "BRL", meaning: "Custo externo total em magnitude"}
    - {symbol: inventory_pnl, unit: "BRL", meaning: "Soma do resultado de carregamento da posição entre eventos"}
    - {symbol: final_hedge_qty, unit: "unidades", meaning: "Ordem adicional de zeragem assinada após evento 6"}
    - {symbol: final_inventory, unit: "unidades", meaning: "Inventário depois da zeragem final"}
    - {symbol: peak_inventory, unit: "unidades", meaning: "Maior posição absoluta mantida entre eventos, após ajustes"}
    - {symbol: peak_pre_hedge, unit: "unidades", meaning: "Maior posição absoluta imediatamente após execução de cliente, antes de ajustar"}
    - {symbol: final_pnl, unit: "BRL", meaning: "Resultado final da política escolhida após zeragem"}
    - {symbol: immediate_volume, unit: "unidades", meaning: "Volume externo da política T=0"}
    - {symbol: immediate_cost, unit: "BRL", meaning: "Custo externo da política T=0"}
    - {symbol: immediate_pnl, unit: "BRL", meaning: "Resultado final da política T=0"}
    - {symbol: cost_savings, unit: "BRL", meaning: "Custo externo imediato menos custo da política selecionada"}
    - {symbol: difference, unit: "BRL", meaning: "Resultado escolhido menos resultado do hedge imediato"}
  expressions:
    - {target: unit_cost, formula: "100*hedge_cost_bps/10000"}
    - {target: gross_client_volume, formula: "sum(abs(e.signed_client_qty) for e in data.events)"}
    - {target: gross_edge, formula: "gross_client_volume*0.20"}
    - {target: net_client_qty, formula: "sum(e.signed_client_qty for e in data.events)"}
    - target: chosen_run
      formula: |
        Implementar função run(T) determinística, reutilizada para a política imediata.
        Inicializar q=0, prev_mid=100, cash=0, total_edge=0, total_move=0,
        total_cost=0, total_vol=0, peak=0, peak_pre=0, rows=[].
        Para cada evento e, na ordem 1..6:
          mid = 100 + path_multiplier*e.mid_deviation_BRL
          d = e.signed_client_qty
          q_before = q
          inventory_pnl_event = q_before*(mid-prev_mid)
          client_price = mid - sign(d)*0.20
          edge_event = abs(d)*0.20
          q_pre_hedge = q_before+d
          target_q = min(T,max(-T,q_pre_hedge))
          hedge_qty = target_q-q_pre_hedge
          hedge_price = mid + sign(hedge_qty)*unit_cost se hedge_qty != 0; senão não aplicável
          cost_event = abs(hedge_qty)*unit_cost
          cash = cash-d*client_price
          Se hedge_qty != 0: cash = cash-hedge_qty*hedge_price
          q = target_q
          total_edge += edge_event; total_move += inventory_pnl_event
          total_cost += cost_event; total_vol += abs(hedge_qty)
          peak = max(peak,abs(q)); peak_pre = max(peak_pre,abs(q_pre_hedge))
          cumulative_pnl = total_edge+total_move-total_cost
          assert cash+q*mid coincide com cumulative_pnl em tolerância 1e-7 BRL
          registrar row do evento (mid, d, q_before, q_pre_hedge, hedge_qty,
            q_after=q, client_price, hedge_price, inventory_pnl_event, edge_event,
            cost_event, cumulative_pnl, cumulative_hedge_volume=total_vol)
          prev_mid=mid
        Evento 7 (zeragem obrigatória), ao mesmo mid de evento 6:
          final_hedge_qty = -q
          hedge_price = prev_mid + sign(final_hedge_qty)*unit_cost se não zero
          cost_event = abs(final_hedge_qty)*unit_cost
          Se final_hedge_qty !=0: cash -= final_hedge_qty*hedge_price
          total_cost += cost_event; total_vol += abs(final_hedge_qty)
          q_before=q; q_pre_hedge=q; q=0
          cumulative_pnl=total_edge+total_move-total_cost
          assert cash coincide com cumulative_pnl em tolerância 1e-7 BRL
          registrar row final com mid=prev_mid, client_qty=0, client_price não aplicável,
            hedge_qty=final_hedge_qty, q_after=0, inventory_pnl_event=0,
            edge_event=0, cost_event, cumulative_pnl, cumulative_hedge_volume=total_vol.
        Retornar {rows, total_edge,total_move,total_cost,total_vol,peak,peak_pre,
          final_hedge_qty,final_inventory:q,final_pnl:cumulative_pnl}.
        sign(x) vale +1, −1 ou 0 conforme sinal; não multiplicar preço não aplicável
        por zero. chosen_run=run(threshold). Usar precisão integral.
    - {target: immediate_run, formula: "run(0), com os mesmos dados, custo e path_multiplier"}
    - {target: hedge_volume, formula: "chosen_run.total_vol"}
    - {target: hedge_expense, formula: "chosen_run.total_cost"}
    - {target: inventory_pnl, formula: "chosen_run.total_move"}
    - {target: final_hedge_qty, formula: "chosen_run.final_hedge_qty"}
    - {target: final_inventory, formula: "chosen_run.final_inventory"}
    - {target: peak_inventory, formula: "chosen_run.peak"}
    - {target: peak_pre_hedge, formula: "chosen_run.peak_pre"}
    - {target: final_pnl, formula: "chosen_run.final_pnl"}
    - {target: immediate_volume, formula: "immediate_run.total_vol"}
    - {target: immediate_cost, formula: "immediate_run.total_cost"}
    - {target: immediate_pnl, formula: "immediate_run.final_pnl"}
    - {target: cost_savings, formula: "immediate_cost-hedge_expense"}
    - {target: difference, formula: "final_pnl-immediate_pnl"}
visualization:
  kind: internalization-comparison
  layout: "Comparações em dois painéis alinhados por eventos categóricos (Inicial, 1..6, Zeragem) e mini série de mid em cabeçalho ou tabela para informar caminho. Painel 1: inventário escolhido após cada ajuste como degraus [0,row.q_after], inventário antes do hedge como marcadores vazados nas posições row.q_pre_hedge, baseline imediato após ajuste sempre zero, bandas/linhas de ±threshold identificadas como 'limiar pós-hedge', não garantia de máximo intranegócio. Eixo fixo de −1.100 a +1.100 unidades. Indicar zeragem adicional, mesmo que quantidade zero. Painel 2: P&L econômico acumulado das duas políticas [0,row.cumulative_pnl], eixo fixo de −1.300 a +1.700 BRL; linha zero, marcadores em cada evento, cores/estilos e rótulos textuais distintos. Se as curvas coincidirem, rotular ambas sem encobrir. Não desenhar ticks intermediários fictícios. Cartões comparativos lado a lado: margem bruta igual (380), volume de hedge escolhido vs imediato, custos, resultado de inventário (imediato zero), P&L final e diferença escolhida−imediato. Mostrar peak_inventory após ajustes e peak_pre_hedge em campos distintos. Tabela acessível, para ambas as políticas (pode usar abas), uma linha por evento com mid, lado/quantidade de cliente, preço do cliente, inventário antes, inventário antes de hedge, hedge assinado, preço externo quando aplicável, inventário após e três componentes de resultado por evento, P&L e volume acumulados. Na zeragem final, não inventar cliente; se hedge zero, preço externo não se aplica. Mobile empilha; valores e estados legíveis sem hover."
outputs:
  - {id: gross_client_volume, variable: gross_client_volume, label: "Volume bruto de clientes (ambas políticas)", unit: "unidades", decimals: 0}
  - {id: gross_edge, variable: gross_edge, label: "Margem bruta de execução (ambas)", unit: "BRL", decimals: 2}
  - {id: hedge_volume, variable: hedge_volume, label: "Volume externo política selecionada", unit: "unidades", decimals: 0}
  - {id: immediate_volume, variable: immediate_volume, label: "Volume externo hedge imediato", unit: "unidades", decimals: 0}
  - {id: hedge_expense, variable: hedge_expense, label: "Custo externo política selecionada", unit: "BRL", decimals: 2}
  - {id: immediate_cost, variable: immediate_cost, label: "Custo externo hedge imediato", unit: "BRL", decimals: 2}
  - {id: inventory_pnl, variable: inventory_pnl, label: "Resultado de preço do inventário entre eventos", unit: "BRL", decimals: 2}
  - {id: peak_inventory, variable: peak_inventory, label: "Pico de inventário absoluto após ajustes", unit: "unidades", decimals: 0}
  - {id: peak_pre, variable: peak_pre_hedge, label: "Pico imediatamente antes de hedge", unit: "unidades", decimals: 0}
  - {id: final_hedge, variable: final_hedge_qty, label: "Ordem externa adicional na zeragem", unit: "unidades", decimals: 0}
  - {id: final_pnl, variable: final_pnl, label: "Resultado final política selecionada", unit: "BRL", decimals: 2}
  - {id: immediate_pnl, variable: immediate_pnl, label: "Resultado final hedge imediato", unit: "BRL", decimals: 2}
  - {id: difference, variable: difference, label: "Diferença selecionada menos imediata", unit: "BRL", decimals: 2}
behavior:
  update: "Reexecutar ambas simulações desde q=0 e cash=0 em qualquer alteração; dados de eventos imutáveis. O hedge de cada evento é no máximo a quantidade necessária para devolver inventário ao intervalo e é instantâneo sob hipótese, não um hedge retroativo ao movimento anterior. Executar sempre zeragem adicional (pode ser zero); custo de fechamento incluído. Calcular P&L de inventário com posição anterior vezes movimento de mid antes de novo fill; não aplicar movimento anterior ao negócio recém-criado. Não somar receita bruta de principal mais P&L. Mark-to-market acumulado reconcilia com cash+q*mid em cada evento e cash no final. Explicitar que T não impede exposição momentânea pré-hedge. T=0 produz duas curvas coincidentes. Multiplicador não muda volumes; custo não altera caminho nem fills. Mostrar estados assinados e arredondamento apenas na exibição."
  reset: true
  invalid_input: "Rejeitar entrada fora de domínio ou passo, não finita; manter estado válido. Nunca criar rows com preços NaN ou zero fictício para preço não aplicável."
  persistence: false
experiments:
  - action: "Use T=300, custo=10 bps e multiplicador 1; compare T=0."
    question: "A economia de hedge superou o resultado de preço do inventário?"
    expected_insight: "Com T=300, volume externo 500 e custo R$ 50 vs 1.900 e R$ 190; economiza R$ 140, mas carrego de preço do inventário −R$ 220; resultado R$ 110 vs R$ 190."
  - action: "Mantenha T=300 e custo 10; mude o multiplicador para zero e para −1."
    question: "Mudou o fluxo de clientes ou o risco assumido entre eventos?"
    expected_insight: "Volumes iguais. Preço constante: P&L de inventário zero, P&L final R$ 330. Trajetória espelhada: +R$ 220 de inventário e resultado R$ 550. A diferença entre políticas é dependente do caminho."
  - action: "Use T=600, custo 10 bps, multiplicador 1."
    question: "Minimizar hedge externo garante maximizar resultado?"
    expected_insight: "Somente 100 unidades de hedge na zeragem; custo R$ 10; inventário perde R$ 460; resultado −R$ 90 apesar de margem bruta R$ 380. Não há conclusão universal sobre política ótima."
fallback:
  description: "Estado padrão T=300, custo 10 bps (R$ 0,10/unidade), caminho original. Margem de execução 380 para ambas. Política selecionada: hedge externo de −300 no evento 2, +100 no evento 5 e +100 na zeragem; 500 unidades em magnitude e custo 50. P&L de inventário −220. P&L líquido modelado 110; pico após hedge 300 e pré-hedge 600. Política de hedge imediato: 1.900 unidades externas, custo 190, P&L de inventário zero, resultado 190. Diferença −80. Ambas terminam zeradas."
  default_inputs: {threshold: 300, hedge_cost_bps: 10, path_multiplier: 1}
  default_outputs: {unit_cost: 0.1, gross_client_volume: 1900, gross_edge: 380, net_client_qty: 100, hedge_volume: 500, hedge_expense: 50, inventory_pnl: -220, final_hedge_qty: 100, final_inventory: 0, peak_inventory: 300, peak_pre_hedge: 600, final_pnl: 110, immediate_volume: 1900, immediate_cost: 190, immediate_pnl: 190, cost_savings: 140, difference: -80}
  default_rows:
    columns: [evento, mid, q_cliente, q_pre_hedge, hedge, q_apos, pnl_inventario_evento, pnl_acumulado_escolhido, pnl_acumulado_imediato]
    rows:
      - [1, 100.00, 300, 300, 0, 300, 0, 60, 30]
      - [2, 100.20, 300, 600, -300, 300, 60, 150, 60]
      - [3, 99.00, -400, -100, 0, -100, -360, -130, 100]
      - [4, 99.35, 200, 100, 0, 100, -35, -125, 120]
      - [5, 99.60, -500, -400, 100, -300, 25, -10, 170]
      - [6, 99.30, 200, -100, 0, -100, 90, 120, 190]
      - [7, 99.30, 0, -100, 100, 0, 0, 110, 190]
  alternative_text: "Hedge imediato zera posição a cada negócio. Política de limiar acumula inventário e reduz custos externos, mas sofre com o movimento negativo entre eventos 2 e 3. Depois de zerar ambas, resultado escolhido de 110 reais versus 190 do imediato."
validation:
  numerical_cases:
    - {name: baseline, inputs: {threshold: 300, hedge_cost_bps: 10, path_multiplier: 1}, expected: {gross_edge: 380, hedge_volume: 500, hedge_expense: 50, inventory_pnl: -220, peak_inventory: 300, peak_pre_hedge: 600, final_hedge_qty: 100, final_inventory: 0, final_pnl: 110, immediate_volume: 1900, immediate_cost: 190, immediate_pnl: 190, cost_savings: 140, difference: -80}, tolerance: 0.000001}
    - {name: immediate_is_comparator, inputs: {threshold: 0, hedge_cost_bps: 10, path_multiplier: 1}, expected: {hedge_volume: 1900, hedge_expense: 190, inventory_pnl: 0, peak_inventory: 0, peak_pre_hedge: 500, final_hedge_qty: 0, final_pnl: 190, immediate_pnl: 190, difference: 0}, tolerance: 0.000001}
    - {name: internalize_until_end, inputs: {threshold: 600, hedge_cost_bps: 10, path_multiplier: 1}, expected: {hedge_volume: 100, hedge_expense: 10, inventory_pnl: -460, peak_inventory: 600, peak_pre_hedge: 600, final_hedge_qty: -100, final_pnl: -90, cost_savings: 180, difference: -280}, tolerance: 0.000001}
    - {name: mirrored_path, inputs: {threshold: 300, hedge_cost_bps: 10, path_multiplier: -1}, expected: {hedge_volume: 500, hedge_expense: 50, inventory_pnl: 220, final_pnl: 550, immediate_pnl: 190, difference: 360}, tolerance: 0.000001}
    - {name: flat_market, inputs: {threshold: 300, hedge_cost_bps: 10, path_multiplier: 0}, expected: {hedge_volume: 500, inventory_pnl: 0, final_pnl: 330, immediate_pnl: 190, difference: 140}, tolerance: 0.000001}
    - {name: stress_negative, inputs: {threshold: 600, hedge_cost_bps: 20, path_multiplier: 2}, expected: {hedge_volume: 100, hedge_expense: 20, inventory_pnl: -920, final_pnl: -560, immediate_pnl: 0, difference: -560}, tolerance: 0.000001}
    - {name: stress_positive, inputs: {threshold: 600, hedge_cost_bps: 0, path_multiplier: -2}, expected: {hedge_volume: 100, hedge_expense: 0, inventory_pnl: 920, final_pnl: 1300, immediate_pnl: 380, difference: 920}, tolerance: 0.000001}
    - {name: no_movement_no_cost, inputs: {threshold: 100, hedge_cost_bps: 0, path_multiplier: 0}, expected: {hedge_volume: 1100, hedge_expense: 0, inventory_pnl: 0, peak_inventory: 100, peak_pre_hedge: 400, final_hedge_qty: -100, final_pnl: 380, immediate_pnl: 380, difference: 0}, tolerance: 0.000001}
  invariants:
    - "Depois de cada hedge, abs(q_after)<=T; q_after=q_before+client_qty+hedge_qty; último q_after=0; soma assinada de hedges=−net_client_qty."
    - "Gross client volume=1900, gross edge=380 e net client qty=100 em todos os estados. Volume externo ≥100 e ≤1900, incluindo zeragem."
    - "final_pnl=gross_edge+inventory_pnl−hedge_expense; P&L acumulado=cash+q*mid em cada linha; immediate_pnl=gross_edge−immediate_cost; difference=inventory_pnl+cost_savings."
    - "Custo e caminho não alteram inventário nem volume de hedge; multiplicador zero produz inventory_pnl=0; T=0 produz equivalência exata."
    - "Todos os estados representados cabem nas escalas fixas de inventário e P&L; o fluxo de clientes é idêntico nas duas políticas."
  interactions:
    - "Validar tabela do padrão evento por evento, em particular o movimento −360 no evento 3 sobre a posição anterior de 300, hedge buy +100 no evento 5 e zeragem de +100 no evento 7."
    - "Testar T=0, custo zero, caminho zero e caminho espelhado; se comparações iguais, curvas e mensagens continuam acessíveis."
    - "Restaurar retorna 300/10/1; entradas atualizam ambas trajetórias e tabelas sem acumular negócios entre estados."
```

Em situações reais, o hedge pode ser parcial, acontecer em mercados correlacionados ou usar contratos de tamanhos diferentes. A questão econômica permanece: quanto risco o inventário representa, em quais condições o hedge pode ser executado e qual economia de custo justifica (ou não) manter a exposição, segundo os limites da mesa.

## 7. Como uma mesa mede sua operação no dia a dia?

Uma atividade de market making conecta decisões comerciais, risco de mercado, execução e infraestrutura. Algumas informações ajudam a distinguir essas dimensões.

| Dimensão | Exemplos de informações |
|---|---|
| Atividade comercial | Volume executado, clientes ou instrumentos atendidos, RFQs recebidos/respondidos, conversão de cotações em negócios (*hit ratio*, definido com denominador explícito). |
| Qualidade de cotação | Distância à referência, spread ofertado, tamanho, atualização e validade; markouts por lado, tamanho e horizonte. |
| Risco | Inventário por instrumento e exposições agregadas por fator, limites, utilização de margem, saldo de colateral e hedge pendente. |
| Resultado econômico | Margem de execução em relação à referência, resultado de inventário e hedge, despesas explícitas, custos de funding e carrego. |
| Execução e operação | Latência, ordens rejeitadas, fills parciais, custo de execução do hedge frente ao benchmark, divergências de posição e indisponibilidade de conexões. |

Uma mesa pode apresentar grande volume, margens positivas no momento da negociação e, mesmo assim, produzir resultado ruim. Métricas precisam ser analisadas em conjunto, com os custos e riscos que correspondem ao mandato do negócio. Um volume elevado de cotações não é volume executado; uma taxa de conversão sem definição de denominador pode ser enganosa.

### Perspectiva quant: o preço precisa refletir um estado consistente

Em uma plataforma eletrônica, um fluxo simplificado de decisões pode ser representado assim:

1. **Market data:** receber preços, quantidades e referências de mercado, com timestamps e verificação de validade.
2. **Pricing:** calcular valor de referência, custos, spread, skew e tamanho para o produto e as condições do cliente.
3. **Controles pré-negociação:** verificar exposição, margem, limites, posição confirmada e ordens pendentes; decidir se a cotação pode ser disponibilizada.
4. **Execução:** processar aceite e confirmação de negócio, ou fills do livro; não assumir execução apenas porque a ordem foi enviada.
5. **Inventário e hedge:** atualizar exposição conforme os negócios e executar ou ajustar os hedges previstos.
6. **Reconciliação e monitoramento:** registrar P&L, custos, markouts, estados de ordens, posições e divergências.

Imagine, por exemplo, que a mesa esteja no limite comprado, mas seu motor de cotação ainda acredite que ela está zerada porque dois fills não foram processados. Uma cotação aparentemente correta pelo modelo de preços pode ser incorreta para a posição real. Dados atrasados, ordens pendentes, reconexões e mensagens duplicadas afetam uma decisão de mercado, não apenas a qualidade de um software.

Essa relação explica por que uma função quant em trading exige três conhecimentos ao mesmo tempo: entender os mecanismos de negociação, construir modelos quantitativos úteis e desenvolver sistemas capazes de representar corretamente o estado da operação.

A qualidade econômica da operação também depende de conduta: cotações, validade, uso de informações de clientes, tratamento de ordens e relações de agência ou principal precisam seguir os contratos, os controles e as regras aplicáveis. Fornecer liquidez é diferente de manipular artificialmente preços ou utilizar indevidamente informação confidencial de clientes.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| O spread da tela é uma receita garantida de cada negócio. | Uma execução de uma ponta captura uma margem relativa à referência; o resultado depende das exposições e custos subsequentes. |
| O mid é preço disponível para qualquer quantidade. | Mid é referência; a execução depende do livro, do protocolo e dos tamanhos disponíveis. |
| Skew é simplesmente aumentar o spread. | Skew desloca ou torna assimétricas as cotações; o spread completo pode permanecer constante no modelo. |
| Um markout negativo prova que o cliente sabia mais. | É uma observação de resultado relativo; investigar seleção adversa exige contexto e distribuição de resultados. |
| Enviar hedge elimina imediatamente o risco da mesa. | A exposição só muda com a execução efetiva, segundo instrumento e quantidade; movimentos, custos e basis continuam relevantes. |
| A política com menor volume externo sempre gera maior resultado. | Menos hedge pode economizar execução, mas aumenta o período de exposição; compare P&L e risco em cenários diversos. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Todos os cenários são hipotéticos. Observe que sinais de posição e resultado representam sempre o ponto de vista da mesa."
questions:
  - id: dealer-vs-agency
    type: single-choice
    learning_objective: "Distinguir atuação como principal da execução como agente."
    prompt: "Um cliente compra um ativo diretamente de um banco, que vende em nome próprio, passa a suportar a exposição decorrente e decide como administrar o hedge. Qual conceito melhor descreve a relação econômica informada?"
    options:
      - {id: a, label: "Execução puramente como agente, sem modificar a exposição do banco."}
      - {id: b, label: "Facilitação como principal: o banco é contraparte do cliente e assume a exposição."}
      - {id: c, label: "Uma ordem de hedge necessariamente executada pelo próprio cliente no mercado externo."}
    answer:
      correct_ids: [b]
      explanation: "O banco negocia em nome próprio como contraparte do cliente. O negócio e a administração de exposição subsequente são decisões distintas. Executar um mandato como agente não pressupõe a mesma relação de contraparte principal."
    feedback:
      correct: "Correto. Identifique quem assume a obrigação econômica e o risco."
      incorrect: "Observe que o banco vende em nome próprio, não apenas transmite uma ordem do cliente."
  - id: full-spread-bps
    type: numeric
    learning_objective: "Calcular spread completo normalizado pela referência."
    prompt: "Uma mesa oferece bid de R$ 49,90 e ask de R$ 50,10, com referência de R$ 50,00. Qual o spread completo em bps dessa referência?"
    answer:
      expected_value: 40
      unit: "bps"
      tolerance: 0.000001
      explanation: "Diferença de preços R$ 0,20. Relativamente à referência: 0,20/50=0,004, ou 40 bps. O meio-spread é 20 bps."
    feedback:
      correct: "Exato. Compare a largura completa, não apenas uma das metades."
      incorrect: "Subtraia bid do ask, divida pela referência e multiplique por 10.000."
  - id: skew-direction
    type: single-choice
    learning_objective: "Interpretar a direção da mudança de cotação para inventário comprado."
    prompt: "Uma mesa já está comprada e deseja reduzir incentivo a novas compras e aumentar atratividade das vendas. Em uma regra de skew simétrico em torno de um novo centro, mantendo meio-spread fixo e referência externa constante, qual alteração faz sentido?"
    options:
      - {id: a, label: "Deslocar ambos os preços para baixo: tornar bid menos agressivo e ask relativamente mais atrativo."}
      - {id: b, label: "Deslocar ambos os preços para cima, tornando a compra mais atrativa."}
      - {id: c, label: "Obrigatoriamente aumentar spread, sem alterar centro."}
    answer:
      correct_ids: [a]
      explanation: "A posição comprada pode motivar preços de compra menores e preços de venda menores. A largura pode permanecer igual; não se garante que o mercado execute as vendas."
    feedback:
      correct: "Isso. O deslocamento favorece economicamente a direção que reduz o inventário, dentro das hipóteses."
      incorrect: "Pense na perspectiva da mesa: ela deseja vender o estoque, não ampliá-lo."
  - id: dealer-hedge-pnl
    type: numeric
    learning_objective: "Reconciliar preço de cliente e de hedge com P&L e tarifas."
    prompt: "A mesa compra 2.000 unidades do cliente a R$ 49,95, referência inicial R$ 50,00. A referência posterior cai a R$ 49,80; a mesa vende todo o estoque por R$ 49,78. Tarifas totais R$ 12, sem outros custos. Qual o P&L líquido, em reais, com sinal?"
    answer:
      expected_value: -352
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Resultado inicial +100; movimento −400; custo de execução do hedge −40; tarifas −12. Total −352. Alternativamente, 2.000×(49,78−49,95)−12=−352."
    feedback:
      correct: "Correto. A variação negativa anterior à venda e o custo de hedge superam a margem inicial."
      incorrect: "Use a posição comprada e os preços realmente executados; desconte a tarifa só uma vez."
  - id: markout-sign
    type: numeric
    learning_objective: "Calcular markout posterior do ponto de vista da mesa."
    prompt: "A mesa vende 500 unidades a R$ 100,10. Cinco segundos depois, a referência escolhida é R$ 100,25. Calcule o markout em reais com sinal, usando a quantidade assinada da mesa e sem custos adicionais."
    answer:
      expected_value: -75
      unit: "BRL"
      tolerance: 0.000001
      explanation: "A mesa vende, então d=−500. Markout=d×(100,25−100,10)=−R$ 75. A marcação posterior não é necessariamente o preço executável de hedge."
    feedback:
      correct: "Exato. A alta posterior é adversa à exposição vendida."
      incorrect: "Aplique sinal negativo à quantidade, porque a mesa vendeu o ativo."
  - id: internalization-tradeoff
    type: numeric
    learning_objective: "Medir efeito da política de internalização versus hedge imediato."
    prompt: "Para os mesmos negócios, duas políticas geram margem bruta de R$ 900. Hedge imediato custa R$ 350 e não carrega inventário entre eventos; política de limiar custa R$ 100 e sofre P&L de inventário de −R$ 310. Ambas zeram posição final e não têm outros custos. Qual o resultado da política de limiar menos o resultado da imediata, em reais com sinal?"
    answer:
      expected_value: -60
      unit: "BRL"
      tolerance: 0.000001
      explanation: "Imediata: 900−350=550. Limiar: 900−100−310=490. Diferença=490−550=−60, ou economia de custo 250 menos perda de inventário 310."
    feedback:
      correct: "Isso. O menor custo não compensou a exposição do caminho."
      incorrect: "Compare a economia de execução ao resultado do inventário, mantendo a mesma margem."
  - id: adverse-selection-evidence
    type: single-choice
    learning_objective: "Interpretar markouts e reconhecer limitações de evidência."
    prompt: "Uma mesa observa markouts negativos recorrentes em determinada faixa de tamanho, logo após fills, apesar de cotar com margem positiva inicial. Qual conclusão é adequada?"
    options:
      - {id: a, label: "Está provado que os clientes usam informação privilegiada."}
      - {id: b, label: "O spread deveria ser considerado lucro realizado em caixa, independentemente dos markouts."}
      - {id: c, label: "Há um sinal econômico a investigar: seleção adversa, qualidade da referência, latência, condições de mercado e custo de proteção podem explicar o padrão."}
    answer:
      correct_ids: [c]
      explanation: "Markout captura valor relativo em horizonte específico. Sua distribuição pode ajudar a identificar seleção adversa ou cotações desatualizadas, mas não isola causas por si só. Verificar dados, tamanho, direção, benchmarks e contexto."
    feedback:
      correct: "Correto. Use a métrica para investigar mecanismo, não para atribuir causalidade automaticamente."
      incorrect: "O observado indica exposição a movimentos posteriores, sem identificar sua causa isoladamente."
  - id: risk-state-pending
    type: single-choice
    learning_objective: "Reconhecer necessidade de manter estado consistente de posições e ordens."
    prompt: "O sistema envia uma venda que, caso executada integralmente, zerará a posição comprada. Enquanto a venda está pendente, pode assumir posição zerada para fins de risco e publicar novas compras sem verificar a capacidade?"
    options:
      - {id: a, label: "Sim; o envio garante a execução imediata."}
      - {id: b, label: "Não; posição confirmada e projeção de fills pendentes são estados distintos e precisam ser considerados em limites e capacidade."}
      - {id: c, label: "Sim; o resultado inicial de spread garante que não haverá risco de inventário."}
    answer:
      correct_ids: [b]
      explanation: "Uma ordem pode ser rejeitada, não executar ou executar parcialmente. O risco atual deriva dos negócios confirmados, enquanto cenários potenciais incluem pendências. Controle deve evitar utilizar duas vezes a mesma capacidade."
    feedback:
      correct: "Isso. A execução confirmada, e não o envio, altera a posição efetiva."
      incorrect: "Distinga ordem enviada, ordem ativa, fill e posição confirmada."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: b, 40, a, -352, -75, -60, c, b. Tolerância absoluta conforme as respostas numéricas."
  - "Aceitar sinal, vírgula ou ponto decimal inequívoco, unidade visível; campo vazio não representa zero."
  - "Justificativa somente após tentativa explícita por questão; permitir retry; não expor gabarito antes da tentativa."
  - "Fallback e impressão mantêm enunciados e gabarito em locais separados."
```

## 10. Key Takeaways

- Mesas negociam por diferentes motivos: facilitação, formação de mercado, exposição direcional, arbitragem e hedge. Agente e principal representam relações econômicas diferentes.
- O spread compensa, entre outros fatores, custos e risco de oferecer liquidez. O preço de referência, a largura e o ajuste de inventário são decisões distintas.
- A margem capturada no instante do negócio não é automaticamente o resultado líquido. O movimento de preços, a execução do hedge e as demais despesas precisam ser reconciliados.
- Seleção adversa e inventário explicam parte da economia de market making; markouts ajudam a investigar essas exposições, sem estabelecer causalidade por si.
- Hedge imediato reduz a exposição entre negócios sob certas hipóteses; internalizar fluxos pode economizar execução à custa de manter inventário. A escolha envolve risco, capacidade e custos.
- Trading eletrônico requer estado consistente de preços, negócios, posições, ordens, garantias e limites; essas informações determinam a validade econômica da decisão.

**Próxima aula — Mercado de câmbio e pagamentos internacionais:** estudaremos a troca entre moedas, os mercados de câmbio, a liquidação de obrigações e a relação entre conversão de moeda, funding e pagamentos.

## 11. Referências

- BIS (2014). [The economics of market-making](https://www.bis.org/publications/economics-market-making). Discussão sobre riscos e custos do inventário, spread, funding, liquidez e ajuste de cotações.
- B3. [Formador de mercado](https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/formador-de-mercado/). Exemplo público de obrigações e parâmetros de programas formais de formação de mercado, sem uso de valores reais nos widgets.
- Avellaneda, M.; Stoikov, S. (2008). [High-frequency trading in a limit order book](https://math.nyu.edu/~avellane/HighFrequencyTrading.pdf), *Quantitative Finance*, 8(3), 217–224. Referência acadêmica para a distinção entre valor de reserva, risco de inventário e formação de cotações. A regra linear do primeiro widget é apenas didática, não reprodução da estratégia do artigo.
- Glosten, L. R.; Milgrom, P. R. (1985). [Bid, ask and transaction prices in a specialist market with heterogeneously informed traders](https://business.columbia.edu/faculty/research/bid-ask-and-transaction-prices-specialist-market-heterogeneously-informed-traders), *Journal of Financial Economics*, 14(1), 71–100. Referência sobre assimetria informacional e formação do spread.
- BIS (2025). [The FX trade execution landscape through the prism of the 2025 BIS Triennial Survey](https://www.bis.org/publications/qr-202512/fx-trade-execution-landscape-through-prism-2025-bis-triennial-survey). Exemplos públicos de RFQ, livros eletrônicos, negociação com dealers e internalização de fluxo.
- Global Foreign Exchange Committee. [FX Global Code](https://www.globalfxc.org/uploads/fx_global.pdf). Referência de princípios de boa prática no mercado de câmbio, incluindo papéis, execução e informação confidencial. Não se assume que todas as suas regras se apliquem universalmente a outros mercados.

<!-- AUTHOR: Aula 13 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema técnico 1.0. Todos os dados e regras são hipotéticos e não fazem referência a negócios internos. Skew linear e spread simplificado, markout assinado na perspectiva da mesa, hedge hipotético instantâneo ou com intervalo modelado, fluxo fixo para comparação de políticas ex post; sem estimativa de performance esperada, otimização, custos completos nem garantia de execução. Referências consultadas em 28/12/2026. Markdown canônico para revisão; geração e QA visual do HTML pelo agente implementador. -->
