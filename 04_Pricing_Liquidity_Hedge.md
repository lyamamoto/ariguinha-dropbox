# **ARQ Education — Etapa 4/10**

Progresso do programa

**40%**

1. A natureza do dinheiro e do saldo digital

2. Stablecoins: emissão, lastro e resgate

3. On-ramp e off-ramp: o papel da Avenia

4. Precificação, liquidez, inventário e hedge

5. Cartões: authorization, clearing e settlement

6. Tesouraria, custódia e liquidação internacional

7. Arquitetura societária e jurisdições

8. Regulação brasileira: pagamentos, cripto e câmbio

9. Regulação internacional, tributação e arbitragem regulatória

10. Arquitetura consolidada, riscos e due diligence

# **Precificação, liquidez, inventário e hedge**

**Objetivo:** entender como uma operação de on-ramp funciona sob a perspectiva de uma mesa de trading, como o preço chega ao cliente final, onde está a margem financeira e como cada participante gerencia sua exposição cambial.

Esta etapa é particularmente próxima da arquitetura de uma mesa de electronic trading: pricer, RFQ, liquidity aggregation, execution engine, position management e hedge engine.

Os modelos apresentados são hipóteses de funcionamento econômico. As estratégias proprietárias de execução e hedge do ARQ e da Avenia não são públicas.

## **1. De onde vem o preço do dólar digital?**

Imagine que o dólar comercial esteja sendo negociado a R$ 5,00.

Isso não significa necessariamente que um USDC custe R$ 5,00 no mercado brasileiro.

Existem três mercados distintos.

Mercado cambial tradicional

**USD/BRL**

**5,0000**

Mercado internacional de stablecoins

**USDC/USD**

**1,0002**

Prêmio local de liquidez e settlement

**Basis brasileiro**

**12 bps**

Preço teórico de referência

**USDC/BRL**

**5,0070**

Uma forma simplificada de modelar esse preço é:

\[ P_{USDC/BRL}=P_{USD/BRL}\times P_{USDC/USD}\times(1+b) \]

Onde \(b\) representa o basis local.

Na prática, o preço executável também depende da profundidade do mercado, do tamanho da ordem e dos custos de movimentação dos ativos.

## **2. O que é o basis brasileiro de stablecoins?**

O basis é a diferença entre o preço observado de uma stablecoin no mercado brasileiro e seu preço sintético, derivado dos mercados internacionais.

### **Simulador de basis**

USD/BRL

**5.0000**

USDC/USD

**1.0002**

Basis local

**12 bps**

Preço sintético

**R$ 5.0010**

Preço local teórico

**R$ 5.0070**

Diferença por milhão de USDC

R$ 6.001

Por que esse basis existe?

| Fator                                   | Impacto                                                                  |
| --------------------------------------- | ------------------------------------------------------------------------ |
| Demanda brasileira por dólares digitais | Pressão compradora                                                       |
| Liquidez disponível em BRL              | Capacidade de absorver fluxo                                             |
| Horário bancário                        | Restrições de rebalanceamento                                            |
| Custos regulatórios e tributários       | Fricção na arbitragem                                                    |
| Custo de capital                        | Remuneração do inventário                                                |
| Settlement risk                         | Prêmio de contraparte                                                    |
| Finais de semana                        | Mercado cripto aberto e mercado cambial tradicional parcialmente fechado |

O basis pode ser positivo ou negativo. Sua existência não representa necessariamente uma oportunidade de arbitragem livre de risco.

## **3. Como a Avenia forma seu bid/ask?**

Imagine um pricer que estime o fair value de USDC/BRL em R$ 5,00.

A Avenia precisa oferecer dois preços.

Bid

**4,9900**

Avenia compra USDC

Mid

**5,0000**

Fair value

Ask

**5,0100**

Avenia vende USDC

On-ramp do cliente

**Executa no ask**

Off-ramp do cliente

**Executa no bid**

O spread remunera, potencialmente, o risco de mercado, a infraestrutura de pagamentos, o custo de capital, o risco de contraparte, o custo de hedge e a margem comercial.

Um modelo de precificação institucional poderia ser:

\[ Ask=FairValue+HalfSpread+Skew \]

\[ Bid=FairValue-HalfSpread+Skew \]

O **skew** permite ajustar as cotações conforme o inventário, sem necessariamente aumentar a largura do spread.

## **4. Como o preço chega ao cliente do ARQ?**

Podem existir duas camadas independentes de pricing.

Fair value de mercado

**R$ 5,0000**

Spread wholesale: 15 bps

**Avenia → ARQ**

**R$ 5,0075**

Markup retail: 10 bps

**ARQ → Cliente**

**R$ 5,0125**

### **Simulador de receita por operação**

Modelo hipotético de on-ramp · Mid de R$ 5,00

Volume financeiro

**R$ 1.000.000,00**

Spread da Avenia

**15 bps**

Markup do ARQ

**10 bps**

Custo de hedge da Avenia

**5 bps**

Preço wholesale

**R$ 5.00750**

Preço retail

**R$ 5.01251**

Stablecoins entregues

**199.500,95**

Receita bruta da Avenia

## **R$ 1.496,26**

Receita bruta do ARQ

## **R$ 999,00**

Custo de hedge

## **R$ 498,75**

Margem da Avenia após hedge

## **R$ 997,50**

Antes de custos operacionais, tributários, de capital e de settlement. Não representa as condições comerciais reais das empresas.

O ARQ não precisa necessariamente assumir risco direcional de câmbio para ganhar dinheiro. Pode simplesmente comprar liquidez wholesale e revendê-la com markup.

## **5. De onde vem a liquidez?**

Uma mesa institucional pode acessar diversas fontes de liquidez simultaneamente.

**Exchanges locais**

USDC/BRL e USDT/BRL

**Mesas OTC**

RFQ bilateral institucional

**Exchanges globais**

USDC/USD e USDT/USD

**Mercado cambial**

Spot, futuros e NDFs

**Emissores**

Mint e redeem

**Fluxo de clientes**

Internalização

**Liquidity Aggregator**

Normalização de preço, tamanho, custos e risco

**Pricing Engine**

Fair value + spread + inventory skew

**RFQ / API**

Cotação executável para o ARQ

A melhor cotação nominal não é necessariamente a melhor execução.

| Provedor hipotético | Ask    | Custo adicional | All-in |
| ------------------- | ------ | --------------- | ------ |
| LP A                | 5,0010 | 8 bps           | 5,0050 |
| LP B                | 5,0020 | 2 bps           | 5,0030 |
| LP C                | 5,0030 | 1 bp            | 5,0035 |

Nesse exemplo, o LP B possui o melhor preço efetivo, embora o LP A apresente o melhor ask nominal.

Uma execução institucional também precisa considerar profundidade, disponibilidade de saldo, limites de crédito, latência e prazo de liquidação.

## **6. Inventory skew: como o pricer controla o fluxo**

Imagine que a Avenia esteja recebendo muitos on-ramps e poucos off-ramps.

Seu inventário de USDC começa a diminuir, enquanto seu estoque de BRL aumenta.

Ela pode deslocar simultaneamente o bid e o ask para cima, incentivando clientes a vender USDC e desincentivando novas compras.

### **Simulador de inventory skew**

Inventário-alvo de USDC: 50% do valor da carteira

Inventário atual em USDC

**30%**

0%

Alvo

100%

USDC: 30%

BRL: 70%

Sensibilidade do skew (bps por ponto percentual)

**1.0**

Half-spread

**20 bps**

Bid

## **5.0000**

Skew

## **+20.0 bps**

Ask

## **5.0200**

Estoque de USDC abaixo do alvo: aumentar o bid incentiva off-ramps; aumentar o ask desincentiva on-ramps.

Essa é uma forma de **hedge passivo através da precificação**: utilizar o próprio fluxo dos clientes para corrigir o desequilíbrio econômico.

O algoritmo real pode ser muito mais sofisticado, incorporando volatilidade, toxicidade do fluxo, limites de posição e probabilidade de execução.

## **7. Como funciona a internalização do spread?**

Imagine dois clientes realizando operações simultâneas de 100 mil USDC em direções opostas.

**Cliente A**

On-ramp no ask

## **R$ 501.000**

Recebe 100.000 USDC

**Cliente B**

Off-ramp no bid

## **R$ 499.000**

Entrega 100.000 USDC

**Mesa de trading**

Internalização dos fluxos opostos

Variação líquida de USDC

**0**

Receita bruta de spread

**R$ 2.000**

A mesa capturou o bid/ask spread completo sem precisar negociar o volume correspondente em uma exchange externa.

Quanto maior a proporção de fluxo bilateral internalizável, maior pode ser a eficiência econômica da operação.

Entretanto, ainda existem custos de pagamentos, settlement, capital e compliance.

## **8. Hedge: como neutralizar o risco cambial?**

Suponha que a Avenia tenha o seguinte inventário próprio, sem passivos compensatórios.

| Ativo | Quantidade   | Valor em BRL  |
| ----- | ------------ | ------------- |
| BRL   | R$ 5 milhões | R$ 5 milhões  |
| USDC  | 1 milhão     | R$ 5 milhões  |
| Total |              | R$ 10 milhões |

A mesa possui exposição comprada de aproximadamente US$ 1 milhão.

Se o dólar cair de R$ 5,00 para R$ 4,90, ela perde R$ 100 mil na marcação a mercado do inventário em USDC, assumindo paridade constante.

Para neutralizar esse risco, pode vender dólar futuro, contratar um NDF ou utilizar outro instrumento de hedge adequado.

Posição spot

**+US$ 1 mi**

Long USDC

Posição derivativa

**−US$ 1 mi**

Short USD/BRL

Delta cambial líquido aproximado

**US$ 0**

### **Simulador de hedge cambial**

USD/BRL inicial: 5,00 · USDC/USD inicial: 1,00

Inventário próprio de USDC

**1.000.000**

Hedge ratio

**100%**

USD/BRL final

**4.90**

USDC/USD final

**0.992**

P&L do inventário

-R$ 139.200,00

P&L do hedge

R$ 100.000,00

P&L líquido

**-R$ 39.200,00**

Hedge linear simplificado, desconsiderando carrego, basis do derivativo, margem, custos e descasamento de vencimentos.

Experimente manter o hedge em 100% e reduzir o USDC/USD para 0,98.

Você perceberá que o hedge cambial neutraliza a exposição ao USD/BRL, mas não neutraliza necessariamente o risco de depeg da stablecoin.

## **9. Hedge não é rebalanceamento**

Esta é provavelmente a distinção mais importante desta etapa.

Imagine que a Avenia tenha vendido quase todo seu estoque de USDC.

Ela pode ajustar sua exposição cambial utilizando derivativos, mas isso não significa que terá stablecoins disponíveis para atender o próximo cliente.

**Hedge**

Resolve exposição econômica

Futuros

NDFs

Derivativos

Objetivo: reduzir a sensibilidade do P&L às oscilações de preço.

**Rebalanceamento**

Resolve disponibilidade de ativos

Compra spot

Mint e redeem

Transferências financeiras

Objetivo: recompor os saldos necessários para liquidar operações.

Uma mesa pode estar perfeitamente hedgeada e, simultaneamente, sofrer uma crise de liquidez.

Por isso, uma infraestrutura institucional precisa de pelo menos dois mecanismos distintos:

| Componente      | Responsabilidade                           |
| --------------- | ------------------------------------------ |
| Hedge engine    | Gerenciamento do risco de mercado          |
| Treasury engine | Gerenciamento da disponibilidade de ativos |

## **10. Quais instrumentos podem ser utilizados?**

| Instrumento                          | Hedge USD/BRL         | Repõe USDC        |
| ------------------------------------ | --------------------- | ----------------- |
| Futuro de dólar B3                   | Sim                   | Não               |
| NDF USD/BRL                          | Sim                   | Não               |
| Compra spot USDC/BRL                 | Sim, altera exposição | Sim               |
| Compra spot USD/BRL + mint           | Sim, altera exposição | Sim               |
| Swap USDT/USDC                       | Não diretamente       | Sim               |
| Internalização de off-ramp           | Sim, altera exposição | Sim               |
| Empréstimo de USDC                   | Depende da estrutura  | Sim               |
| Transferência entre wallets próprias | Não                   | Apenas no destino |

Cada instrumento possui custos, requisitos de capital, riscos de contraparte e implicações regulatórias diferentes.

Não está confirmado quais desses instrumentos a Avenia ou o ARQ efetivamente utilizam.

## **11. O problema dos finais de semana**

Stablecoins são negociadas continuamente, mas nem todos os mercados utilizados para hedge possuem a mesma disponibilidade.

Disponibilidade semanal ilustrativa

Verde: disponibilidade típica em algum período do dia. Horários específicos, feriados e restrições operacionais não estão representados.

Imagine que seja sábado e ocorra um evento político relevante no Brasil.

O USDC/BRL pode se mover imediatamente, enquanto o mercado de futuros de dólar da B3 permanece fechado.

O último preço negociado na sexta-feira deixa de ser uma referência necessariamente executável.

Uma mesa pode responder aumentando spreads, reduzindo limites de execução, utilizando mercados cripto como proxy, ajustando seu skew ou mantendo inventário e hedge antecipadamente.

Isso explica por que um produto de câmbio disponível 24/7 pode apresentar preços diferentes durante o fim de semana.

## **12. Quem efetivamente assume o risco: ARQ ou Avenia?**

Existem três modelos possíveis de arquitetura.

**Modelo A — Riskless principal**

Execução back-to-back

Cliente

ARQ

Avenia

O ARQ executa uma operação correspondente com a Avenia para cada operação do cliente. O risco direcional tende a ser pequeno, mas permanecem riscos de execução, latência e settlement.

**Modelo B — Internalização parcial**

Hedge do fluxo residual

Clientes

ARQ Inventory

Avenia

O ARQ absorve parte do fluxo em inventário próprio e utiliza a Avenia para executar o desequilíbrio residual.

**Modelo C — Mesa própria**

Principal com múltiplos LPs

Clientes ARQ

**ARQ / mesa OTC**

Pricing · Inventory · Hedge

Avenia

Exchanges

Outros LPs

O ARQ internaliza mais etapas da execução, utilizando diferentes provedores de liquidez e instrumentos de hedge.

| Característica             | Modelo A | Modelo B | Modelo C |
| -------------------------- | -------- | -------- | -------- |
| Market risk                | Baixo    | Médio    | Maior    |
| Capital próprio necessário | Menor    | Médio    | Maior    |
| Complexidade tecnológica   | Menor    | Média    | Alta     |
| Margem potencial           | Menor    | Média    | Maior    |
| Dependência de LP          | Alta     | Média    | Menor    |
| Complexidade regulatória   | Menor    | Maior    | Maior    |

A existência da DA Global Limited em Gibraltar, com atividade OTC como principal, torna plausível uma arquitetura de execução própria dentro do grupo ARQ.

Entretanto, isso não comprova que a entidade seja responsável pelo hedge ou pela execução de todas as operações brasileiras.

## **13. Como analisar o P&L completo da operação?**

Uma mesa de on-ramp e off-ramp não deve avaliar sua rentabilidade apenas pelo spread cobrado do cliente.

### **Economics de uma mesa de ramp**

Modelo mensal hipotético · P&L antes de impostos e custos fixos não incluídos

Volume mensal

**100 mi BRL**

Spread médio capturado

**25 bps**

Fluxo internalizado

**75%**

Custo de execução externa

**10 bps**

Custo operacional variável

**3 bps**

Custo de capital alocado

**2 bps**

Receita bruta de spread

R$ 250.000,00

Execução externa

-R$ 25.000,00

Pagamentos e operação

-R$ 30.000,00

Custo de capital

-R$ 20.000,00

Resultado mensal estimado

**R$ 175.000,00**

Margem efetiva sobre o volume

**17.5 bps**

Não inclui P&L direcional, perdas de crédito, depeg, receitas de interchange ou eventual remuneração das reservas de stablecoins.

Observe como a capacidade de internalizar fluxo pode melhorar significativamente a rentabilidade sem aumentar o spread cobrado do cliente.

Essa é uma das vantagens econômicas de possuir uma base grande e diversificada de clientes com necessidades financeiras opostas.

## **14. Os riscos residuais após o hedge**

Mesmo uma mesa delta-neutral continua exposta a diversos riscos.

| Risco             | Exemplo                                              |
| ----------------- | ---------------------------------------------------- |
| FX delta          | Exposição residual ao USD/BRL                        |
| Stablecoin basis  | USDC perde a paridade com USD                        |
| Futures basis     | Futuro e spot apresentam comportamentos diferentes   |
| Funding risk      | Custo de manter posições financiadas                 |
| Margin risk       | Chamadas de margem em derivativos                    |
| Gap risk          | Mercado se move enquanto o hedge está indisponível   |
| Adverse selection | Cliente executa uma cotação desatualizada            |
| Inventory risk    | Falta de ativos disponíveis para entrega             |
| Counterparty risk | LP não honra a operação                              |
| Settlement risk   | Descasamento entre as pernas                         |
| Regulatory risk   | Instrumento ou contraparte fora do escopo autorizado |

**Delta-neutral não significa risk-free.**

Também é necessário distinguir inventário próprio de ativos mantidos em custódia para clientes. Se uma instituição possui 10 milhões de USDC em custódia e obrigações correspondentes de 10 milhões de USDC perante seus clientes, isso não representa automaticamente uma exposição cambial própria comprada de US$ 10 milhões.

O hedge deve considerar a posição econômica líquida, incluindo ativos, passivos, operações pendentes e derivativos.

## **15. Arquitetura tecnológica consolidada**

Feedback de inventário para o pricer

Arquitetura de referência para uma mesa institucional de ramp. Não representa um diagrama interno confirmado do ARQ ou da Avenia.

O produto oferecido ao cliente é simples: comprar ou vender dólares digitais.

Por trás dele pode existir uma infraestrutura bastante semelhante à de uma mesa institucional de market making, com a complexidade adicional de pagamentos fiduciários e liquidação em blockchain.

## **16. Teste de conhecimento**

**1. O dólar comercial está a R$ 5,00. O USDC necessariamente precisa ser negociado a R$ 5,00 no Brasil?**

Sim

Não

Correto

Existem basis local, diferenças de paridade, custos de liquidez e fricções de settlement.

**2. Uma mesa está com estoque excessivo de BRL e pouco USDC. Qual ajuste de skew tende a ajudar?**

Reduzir bid e ask

Aumentar bid e ask

Manter obrigatoriamente os preços

Correto

Um bid maior incentiva a venda de USDC pelos clientes, enquanto um ask maior desincentiva novas compras.

**3. Uma mesa compra 100 mil USDC a R$ 4,99 e vende 100 mil a R$ 5,01. Qual é a receita bruta?**

R$ 1.000

R$ 2.000

R$ 10.000

Correto

A captura do spread de R$ 0,02 sobre 100 mil tokens gera R$ 2 mil.

**4. Uma mesa está long 1 milhão de USDC e short USD/BRL no mesmo notional. O USDC perde 2% de sua paridade, com USD/BRL constante. Existe perda?**

Não, o hedge é integral

Sim, o risco de depeg permanece

Correto

O hedge USD/BRL não neutraliza a variação do USDC/USD.

**5. Vender dólar futuro na B3 resolve a falta de USDC disponível para entregar a um cliente?**

Sim

Não

Correto

O futuro gerencia exposição econômica, mas não entrega USDC. É necessário rebalanceamento físico ou outra fonte de liquidez.

**6. Uma instituição possui 10 milhões de USDC em custódia e deve exatamente 10 milhões de USDC aos clientes. Qual é seu delta próprio decorrente exclusivamente dessas posições?**

Long US$ 10 milhões

Short US$ 10 milhões

Aproximadamente zero

Correto

Os ativos e passivos denominados em USDC se compensam economicamente, embora permaneçam riscos de custódia e liquidez.

**7. Por que internalizar fluxo pode melhorar a rentabilidade?**

Porque elimina todas as obrigações regulatórias

Porque reduz a necessidade de execução externa e permite capturar spread

Porque permite emitir USDC sem lastro

Correto

Fluxos opostos reduzem o desequilíbrio de inventário e os custos de execução externa.

## **Resultado: 7/7**

## **TL;DR — O que você precisa memorizar**

| Conceito              | Definição                                             |
| --------------------- | ----------------------------------------------------- |
| Fair value            | Referência econômica de preço                         |
| Basis                 | Diferença entre mercados relacionados                 |
| Bid/ask               | Preços de compra e venda                              |
| Spread                | Remuneração bruta pela intermediação                  |
| Markup                | Margem adicionada pelo distribuidor                   |
| Skew                  | Deslocamento das cotações para influenciar o fluxo    |
| Liquidity aggregation | Consolidação de fontes de liquidez                    |
| Internalization       | Absorção de fluxos opostos                            |
| Delta                 | Sensibilidade da posição ao preço                     |
| Hedge                 | Neutralização de exposição econômica                  |
| Rebalancing           | Recomposição dos ativos disponíveis                   |
| Adverse selection     | Execução contra fluxo informacionalmente desfavorável |
| Treasury              | Gestão de recursos, liquidez e capital                |

A frase mais importante desta etapa é:

**Uma mesa de on-ramp e off-ramp pode ganhar dinheiro capturando spread, internalizando fluxo e distribuindo liquidez, sem necessariamente assumir risco direcional. Mas precisa gerenciar separadamente exposição econômica, disponibilidade física dos ativos e obrigações de liquidação.**

Próxima etapa · 5/10

**Cartões: authorization, clearing e settlement**

Como uma compra em um restaurante no exterior se transforma em uma obrigação financeira entre a Pier 5, a Mastercard, o emissor e a adquirente. Quando os dólares digitais são debitados, quem efetivamente paga o estabelecimento e onde ocorre a conversão cambial.

Avançar

---

## Apêndice editorial — Reconstrução dos elementos interativos

As fórmulas e diagramas abaixo são reconstruções didáticas, não transcrições do código original dos widgets. Os valores exibidos no texto recebido foram preservados. Os limites dos controles e os gráficos originais não estavam disponíveis.

### Fórmulas dos simuladores

- **Basis:** preço sintético = USD/BRL × USDC/USD; preço local = preço sintético × (1 + basis/10.000); diferença por milhão = (preço local − preço sintético) × 1.000.000.
- **Receita por operação:** wholesale = mid × (1 + spread/10.000); retail = wholesale × (1 + markup/10.000); quantidade = volume/retail; receita Avenia = quantidade × (wholesale − mid); receita ARQ = quantidade × (retail − wholesale); hedge = quantidade × mid × custo em bps/10.000; margem Avenia = receita Avenia − hedge. Arredondamentos podem produzir pequenas diferenças.
- **Inventory skew:** skew em bps = (alvo percentual − inventário percentual) × sensibilidade; bid = mid × (1 + (skew − half-spread)/10.000); ask = mid × (1 + (skew + half-spread)/10.000).
- **Hedge:** P&L inventário = quantidade × (FX final × peg final − FX inicial); P&L hedge = quantidade × hedge ratio × (FX inicial − FX final); P&L líquido = soma dos dois.
- **Economics mensal:** receita = volume × spread/10.000; execução externa = volume × (1 − fração internalizada) × custo externo/10.000; custos operacional e de capital = volume × respectivos bps/10.000; resultado = receita − custos; margem efetiva = resultado/volume × 10.000.

### Arquitetura tecnológica de referência (seção 15)

```mermaid
flowchart TD
    MD[Exchanges, OTC, FX, emissores e fluxo] --> AG[Liquidity Aggregator]
    AG --> PR[Pricing Engine]
    PR --> RFQ[RFQ / API]
    RFQ --> EX[Execution Engine]
    EX --> PM[Position Manager]
    EX --> SE[Settlement Engine]
    PM --> HE[Hedge Engine]
    PM --> TR[Treasury Engine]
    SE --> TR
    PM -. Feedback de inventário .-> PR
```

### Modelos de execução (seção 12)

```mermaid
flowchart LR
    subgraph A[Modelo A — Riskless principal]
      A1[Cliente] --> A2[ARQ] --> A3[Avenia]
    end
    subgraph B[Modelo B — Internalização parcial]
      B1[Clientes] --> B2[ARQ Inventory] --> B3[Avenia — residual]
    end
    subgraph C[Modelo C — Mesa própria]
      C1[Clientes ARQ] --> C2[ARQ / mesa OTC]
      C2 --> C3[Avenia]
      C2 --> C4[Exchanges]
      C2 --> C5[Outros LPs]
    end
```

### Disponibilidade semanal (seção 11)

Representação qualitativa reconstruída: stablecoins e exchanges cripto operam tipicamente todos os dias; Pix possui disponibilidade contínua, sujeita a restrições operacionais; mercado cambial tradicional e futuros B3 operam tipicamente em dias úteis, em horários específicos. O gráfico original não foi recuperado.

### Gabarito

1. Não.
2. Aumentar bid e ask.
3. R$ 2.000.
4. Sim, o risco de depeg permanece.
5. Não.
6. Aproximadamente zero.
7. Porque reduz a necessidade de execução externa e permite capturar spread.
