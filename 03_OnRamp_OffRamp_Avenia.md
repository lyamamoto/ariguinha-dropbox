# **ARQ Education — Etapa 3/10**

Progresso do programa

**30%**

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

# **On-ramp e off-ramp: o papel da Avenia**

**Objetivo:** entender como dinheiro fiduciário se transforma em stablecoins e vice-versa, quem são as contrapartes financeiras, como ocorre a liquidação e qual problema a Avenia resolve para o ARQ.

## **1. O problema fundamental**

Imagine que você seja uma fintech americana que possui USDC em uma wallet, mas deseja oferecer serviços financeiros a brasileiros.

Você possui acesso à blockchain, mas não necessariamente possui:

- Conta bancária em reais;
- Acesso ao Pix;
- Liquidez no par USDC/BRL;
- Infraestrutura regulatória brasileira;
- Capacidade de identificar e reconciliar pagamentos locais;
- Autorização para realizar determinadas operações financeiras no Brasil.

É precisamente esse conjunto de problemas que um provedor como a Avenia ajuda a resolver.

**Sistema financeiro brasileiro**

BRL · Pix · Bancos · IPs

# **Avenia**

Liquidez + pagamentos + execução + compliance

**Ecossistema financeiro digital**

USDC · USDT · BRLA · Blockchain

A Avenia funciona como uma **ponte financeira e operacional entre dois sistemas de liquidação diferentes**.

## **2. O que são on-ramp e off-ramp?**

| Operação      | Entrada          | Saída               |
| ------------- | ---------------- | ------------------- |
| On-ramp       | Moeda fiduciária | Ativo virtual       |
| Off-ramp      | Ativo virtual    | Moeda fiduciária    |
| Crypto swap   | Ativo virtual    | Outro ativo virtual |
| Fiat transfer | Moeda fiduciária | Moeda fiduciária    |

**On-ramp**

Entrada no ecossistema cripto

# **R$ 5.000**

Avenia

# **1.000 USDC**

**Off-ramp**

Saída do ecossistema cripto

# **1.000 USDC**

Avenia

# **R$ 5.000**

Cotação hipotética de R$ 5,00, sem spreads, tributos ou tarifas.

Observe que o on-ramp não precisa envolver mint, assim como o off-ramp não precisa envolver burn.

Conforme aprendemos na etapa anterior, ambos podem ser executados integralmente no mercado secundário.

## **3. O on-ramp passo a passo**

Imagine que você tenha R$ 10.000 no Itaú e queira comprar dólares digitais no ARQ.

Consideremos uma rota ilustrativa utilizando a Avenia como LP.

1. **Solicitação de cotação**

   O ARQ consulta seu provedor de liquidez para obter um preço executável de BRL/USDC.

   Quote: 5,00 BRL por USDC.
2. **Aceitação da cotação**

   O cliente confirma a operação e o ARQ cria uma instrução de execução.

   Ordem: comprar 2.000 USDC.
3. **Pagamento fiduciário**

   Os R$ 10.000 são transferidos via Pix para a estrutura de recebimento indicada.

   Settlement leg 1: BRL.
4. **Execução financeira**

   A Avenia disponibiliza os 2.000 USDC utilizando inventário próprio ou liquidez externa.

   Trade execution: BRL/USDC.
5. **Entrega dos ativos virtuais**

   Os USDC são entregues à infraestrutura de custódia indicada pelo ARQ.

   Settlement leg 2: USDC.
6. **Eventual conversão para USDs**

   O ARQ pode utilizar a infraestrutura da Bridge para converter os ativos recebidos em sua stablecoin dedicada.

   USDC → USDs, conforme a rota disponível.
7. **Atualização do ledger**

   O ARQ credita o saldo correspondente ao cliente.
   # **US$ 2.000**

Essa sequência é conceitual. Na prática, a ordem temporal pode variar, especialmente quando existem contas pré-financiadas, limites de crédito e liquidação agregada.

## **4. O que acontece com o balanço da Avenia?**

Este é um dos pontos mais importantes da etapa.

Suponha que a Avenia mantenha inventário próprio em reais e USDC e execute a operação como principal.

### **Simulador de inventário da Avenia**

Inventário hipotético · USD/BRL = 5,00 · Sem spread

On-ramp | Off-ramp

Volume da operação

**R$ 10.000**

|                    | Antes     | Depois    |
| ------------------ | --------- | --------- |
| BRL                | 1.000.000 | 1.010.000 |
| USDC               | 200.000   | 198.000   |
| Equivalente em BRL | 2.000.000 | 2.000.000 |

Composição do inventário antes

Composição do inventário depois

BRL

**50.5%**

USDC

**49.5%**

A operação não necessariamente altera o valor econômico total do inventário no instante da execução, mas altera sua composição e, consequentemente, sua exposição cambial.

Se milhares de brasileiros fizerem on-ramp simultaneamente, a Avenia poderá acumular reais e consumir seu estoque de stablecoins.

Ela precisará rebalancear seu inventário ou acessar liquidez externa.

Esse será um dos principais assuntos da etapa 4.

## **5. O dinheiro realmente sai do Brasil?**

Aqui existe uma distinção extremamente importante.

Considere uma operação na qual a Avenia já possui USDC em uma wallet e recebe reais em uma conta bancária brasileira.

Leg fiduciária — sistema bancário brasileiro

**Cliente**

Conta no Itaú

R$ 10.000 · Pix

**Avenia**

Conta no Brasil

Leg cripto — blockchain

**Avenia**

Wallet

2.000 USDC · On-chain

**ARQ**

Wallet de destino

Os reais podem permanecer integralmente dentro do sistema bancário brasileiro.

O que muda é a titularidade econômica dos ativos.

Não precisa existir, naquele instante, uma transferência SWIFT, uma remessa bancária internacional ou uma compra de dólares fiduciários.

Entretanto, isso não significa que a operação esteja fora do perímetro cambial.

**A movimentação física ou bancária do dinheiro e a caracterização jurídica de uma operação de câmbio são conceitos diferentes.**

A regulamentação brasileira de 2026 passou a incluir expressamente determinadas operações com stablecoins no mercado de câmbio.

## **6. Como funciona o off-ramp?**

O off-ramp é a operação inversa.

**Cliente ARQ**

# **1.000 USDs**

Débito no ledger e eventual conversão

**Tesouraria ARQ**

Disponibiliza USDC ou outro ativo aceito

Entrega de 1.000 USDC

**Avenia**

Compra USDC contra BRL

Pix via infraestrutura de pagamentos

**Conta bancária do cliente**

# **R$ 5.000**

A Avenia pode utilizar os reais que recebeu de outros clientes realizando on-ramp para financiar esse off-ramp.

Isso cria uma complementaridade natural entre os dois fluxos.

## **7. Internalização e netting**

Imagine que, durante um determinado período, dois clientes realizem operações em direções opostas.

**Cliente A**

On-ramp

# **R$ 100.000**

**20.000 USDC**

**Cliente B**

Off-ramp

# **20.000 USDC**

**R$ 100.000**

A Avenia pode absorver os dois fluxos utilizando seu inventário, sem necessariamente executar operações adicionais no mercado externo.

### **Simulador de internalização de fluxo**

Volume de on-ramp

**R$ 1.000.000**

Volume de off-ramp

**R$ 800.000**

On-ramp

Off-ramp

Volume bruto negociado

## **R$ 1.800.000**

Volume residual

## **R$ 200.000**

Fluxo compensado internamente

## **88.9%**

Desequilíbrio de inventário

## **+40.000 USDC**

USDC a recompor

A tesouraria acumula BRL e consome USDC.

Modelo simplificado de compensação econômica, não necessariamente de netting jurídico das obrigações.

Quanto mais equilibrado for o fluxo bilateral, menor tende a ser a necessidade de negociação externa, movimentação de capital e rebalanceamento.

É a mesma lógica econômica de uma mesa de market making que internaliza fluxo de clientes.

## **8. Como funciona a integração tecnológica?**

A API da Avenia abstrai grande parte dessa complexidade utilizando dois conceitos centrais.

| Conceito             | Equivalente em electronic trading |
| -------------------- | --------------------------------- |
| Quote                | Cotação executável                |
| Ticket               | Instrução de operação financeira  |
| Quote expiration     | Validade da cotação               |
| Payment instructions | Settlement instructions           |
| Webhook              | Notificação assíncrona de status  |
| Transaction ID       | Identificador para reconciliação  |

**Diagrama de sequência simplificado**

Representação conceitual, não uma reprodução literal do protocolo da API.

Existe uma diferença importante em relação a uma API convencional de trading.

Em uma exchange, a execução normalmente acontece utilizando saldos previamente depositados. Em uma API de ramp, a execução pode depender de eventos externos de pagamento e liquidação.

Por isso, o ticket funciona mais como uma **state machine de execução e settlement**.

Máquina de estados ilustrativa

Quote created

Quote accepted

Awaiting funds

Funds received

Processing

Settlement pending

Completed

Estados alternativos possíveis

Expired

·

Failed

·

Refunded

A nomenclatura acima é didática, não a enumeração oficial dos estados da Avenia.

## **9. Onde entra a Woovi?**

É necessário distinguir a execução financeira da infraestrutura de pagamentos.

**ARQ**

Distribuição e relacionamento com o cliente

**Avenia PSAV**

Conversão BRL/cripto e liquidez

**Woovi IP**

Leg fiduciária

Sistema Pix

**Custódia / LPs**

Leg cripto

Blockchain

| Entidade     | Especialização                                             |
| ------------ | ---------------------------------------------------------- |
| ARQ PSAV     | Intermediação de ativos virtuais para clientes brasileiros |
| Atlas ARQ IP | Infraestrutura própria de pagamentos domésticos            |
| Avenia PSAV  | Conversão e infraestrutura de liquidez                     |
| Woovi IP     | Infraestrutura de pagamentos utilizada pela Avenia         |
| Bridge       | Emissão e resgate do USDs                                  |
| Circle       | Emissão e resgate do USDC                                  |

A Avenia e a Woovi desempenham funções complementares, mas juridicamente distintas.

A integração Avenia/Woovi está expressamente identificada pelo ARQ no produto Pix para contas registradas fora do Brasil. Não está confirmado que todas as operações de clientes brasileiros utilizem essa mesma rota, especialmente após a incorporação da infraestrutura própria da Atlas.

## **10. O risco de settlement**

Uma negociação BRL/USDC envolve dois sistemas independentes.

O Pix liquida em infraestrutura fiduciária. A stablecoin liquida em blockchain ou em uma infraestrutura de custódia.

Não existe necessariamente atomicidade entre essas duas pernas.

**Cenário A**

BRL entregue

USDC não entregue

O comprador fica exposto à contraparte até receber os tokens ou recuperar os reais.

**Cenário B**

BRL não entregue

USDC entregue

O vendedor fica exposto à contraparte até receber os reais.

Esse problema é análogo ao **Herstatt risk**, ou principal risk, do mercado tradicional de câmbio.

Existem diferentes mecanismos para mitigá-lo.

| Mecanismo              | Funcionamento                                                |
| ---------------------- | ------------------------------------------------------------ |
| Prefunding             | Recursos depositados antes da execução                       |
| Credit limit           | Exposição limitada à contraparte                             |
| Escrow                 | Recursos mantidos por terceiro até cumprimento das condições |
| Netting                | Compensação de obrigações elegíveis                          |
| Collateral             | Garantias contra inadimplemento                              |
| Payment versus Payment | Liquidação condicionada de ambas as pernas                   |
| Reconciliation         | Identificação de divergências entre sistemas                 |

O prefunding reduz determinados riscos de execução, mas pode aumentar a exposição à instituição que mantém os recursos antecipadamente.

Não conhecemos os mecanismos específicos contratados entre ARQ e Avenia.

## **11. O que a Avenia efetivamente vende ao ARQ?**

O produto não é simplesmente USDC.

| Camada         | Serviço fornecido                       |
| -------------- | --------------------------------------- |
| Market data    | Referência de preço                     |
| Pricing        | Cotação executável                      |
| Execution      | Conversão entre ativos                  |
| Liquidity      | Capacidade de absorver volume           |
| Payments       | Recebimento e envio de fiat             |
| Settlement     | Entrega dos recursos                    |
| Compliance     | Controles associados às suas atividades |
| Reconciliation | Conciliação das operações               |
| Integration    | API unificada                           |

Em outras palavras, a Avenia oferece uma espécie de **Liquidity and Settlement as a Service**.

O ARQ não precisa construir individualmente toda essa infraestrutura para acessar o mercado brasileiro.

Isso também explica por que contratar uma Avenia é diferente de simplesmente abrir uma conta institucional em uma exchange de criptomoedas.

## **12. Riscos introduzidos pelo on-ramp e off-ramp**

| Risco             | Origem                                          |
| ----------------- | ----------------------------------------------- |
| Market risk       | Oscilação do USD/BRL e do basis das stablecoins |
| Inventory risk    | Desequilíbrio entre compras e vendas            |
| Counterparty risk | Inadimplemento de um participante               |
| Settlement risk   | Uma perna liquidada sem a outra                 |
| Liquidity risk    | Falta de BRL ou stablecoins disponíveis         |
| Operational risk  | Falha de API, webhook ou reconciliação          |
| AML risk          | Origem ou destino ilícito dos recursos          |
| Regulatory risk   | Escopo de atuação e autorizações cambiais       |
| Custody risk      | Perda ou indisponibilidade dos ativos           |
| Fraud risk        | Fraudes bancárias e transações não autorizadas  |

Observe que a terceirização pode transferir parte da execução e da exposição econômica para a Avenia, mas não elimina automaticamente as responsabilidades regulatórias do ARQ.

## **13. Teste de conhecimento**

**1. Quando a Avenia vende USDC de seu inventário e recebe BRL, é necessário que a Circle realize um mint?**

Sim

- [x] Não

Correto

A negociação pode ocorrer inteiramente no mercado secundário.

**2. Em um on-ramp executado pela Avenia como principal, qual é a alteração imediata em seu inventário?**

Diminui BRL e aumenta USDC

- [x] Aumenta BRL e diminui USDC

Ambos aumentam

Correto

A Avenia recebe reais e entrega stablecoins.

**3. Se a Avenia processa R$ 10 milhões de on-ramp e R$ 8 milhões de off-ramp, qual é o desequilíbrio líquido, desconsiderando spreads?**

R$ 18 milhões

R$ 8 milhões

- [x] R$ 2 milhões

Correto

O volume bruto é R$ 18 milhões, mas o desequilíbrio econômico líquido é de R$ 2 milhões.

**4. Se os reais permanecem em contas bancárias brasileiras, a operação está necessariamente fora da regulamentação cambial?**

Sim

- [x] Não

Correto

O enquadramento jurídico depende da natureza da operação, não apenas da movimentação bancária dos reais.

**5. Qual é a principal diferença funcional entre Avenia PSAV e Woovi IP?**

- [x] Avenia executa conversões de ativos virtuais; Woovi fornece infraestrutura de pagamentos

Woovi emite USDC; Avenia opera cartões

São juridicamente a mesma entidade

Correto

São entidades com funções e perímetros regulatórios distintos.

**6. Qual risco existe quando uma perna da negociação é liquidada, mas a contraparte não entrega a outra?**

Apenas market risk

- [x] Settlement risk / principal risk

Apenas risco de inflação

Correto

Uma parte pode ficar exposta ao valor integral que entregou sem receber a contraprestação.

## **Resultado: 6/6**

## **TL;DR — O que você precisa memorizar**

- **On-ramp:** fiat → cripto.
- **Off-ramp:** cripto → fiat.
- **Avenia:** infraestrutura de liquidez, execução e liquidação entre esses ecossistemas.
- **Woovi:** infraestrutura de pagamentos fiduciários.
- **Quote:** preço executável com condições determinadas.
- **Ticket:** instrução de execução e liquidação.
- **Inventory:** estoque de ativos utilizado para absorver operações.
- **Internalization:** absorção de fluxos de clientes sem execução externa correspondente.
- **Prefunding:** disponibilização antecipada de recursos.
- **Settlement risk:** risco de entregar um ativo sem receber a contraprestação.

A frase mais importante desta etapa é:

**O on-ramp não é simplesmente uma remessa internacional nem uma emissão de stablecoins. É uma negociação entre ativos pertencentes a sistemas financeiros distintos, que exige liquidez, execução, liquidação e enquadramento regulatório. A Avenia abstrai essa complexidade para seus clientes institucionais.**

Próxima etapa · 4/10

**Precificação, liquidez, inventário e hedge**

Como a Avenia forma seu bid/ask, de onde vem a liquidez, como captura spread, como neutraliza seu delta cambial e como o ARQ pode monetizar o fluxo de clientes.

Avançar

---

## Apêndice editorial — Reconstrução dos elementos interativos

Os diagramas e fórmulas abaixo são reconstruções didáticas a partir do texto colado, não transcrições dos widgets originais.

### Ponte financeira

```mermaid
flowchart LR
    A[BRL · Pix · Bancos · IPs] <--> B[Avenia: liquidez, pagamentos, execução, compliance]
    B <--> C[USDC · USDT · BRLA · Blockchain]
```

### Pernas de liquidação

```mermaid
flowchart LR
    A[Cliente: Itaú] -->|Pix R$ 10.000| B[Avenia: conta no Brasil]
    C[Avenia: wallet] -->|2.000 USDC| D[ARQ: wallet de destino]
```

### Integração tecnológica — sequência conceitual

```mermaid
sequenceDiagram
    participant ARQ
    participant Avenia
    ARQ->>Avenia: Solicitar quote
    Avenia-->>ARQ: Cotação executável
    ARQ->>Avenia: Aceitar quote / ticket
    Avenia-->>ARQ: Payment instructions
    Note over ARQ,Avenia: Pagamento e confirmação de fundos
    Avenia-->>ARQ: Processamento e liquidação
    Avenia-->>ARQ: Webhook de status / Transaction ID
```

```mermaid
stateDiagram-v2
    [*] --> QuoteCreated
    QuoteCreated --> QuoteAccepted
    QuoteAccepted --> AwaitingFunds
    AwaitingFunds --> FundsReceived
    FundsReceived --> Processing
    Processing --> SettlementPending
    SettlementPending --> Completed
    QuoteCreated --> Expired
    Processing --> Failed
    Failed --> Refunded
```

### Simulador de inventário

- Parâmetros: estoque inicial de BRL (1.000.000), USDC (200.000), cotação (5 BRL/USDC), volume V em BRL (10.000 no cenário apresentado), direção (on-ramp ou off-ramp).
- On-ramp: BRL final = BRL inicial + V; USDC final = USDC inicial − V/5.
- Off-ramp: BRL final = BRL inicial − V; USDC final = USDC inicial + V/5.
- Valor total em BRL = BRL final + 5 × USDC final.
- Participação BRL = BRL final / valor total; participação USDC = 5 × USDC final / valor total.
- Pressupõe inventário suficiente, preço constante e ausência de spread.

### Simulador de internalização

- O = volume de on-ramp em BRL; F = volume de off-ramp em BRL.
- Volume bruto = O + F.
- Volume residual = |O − F|.
- Fluxo compensado = 2 × min(O, F) / (O + F), quando o volume bruto é positivo.
- USDC a recompor = (O − F)/5; valor negativo indica excedente de USDC.
- Cenário apresentado: O = R$ 1.000.000; F = R$ 800.000; bruto = R$ 1.800.000; residual = R$ 200.000; compensação = 88,9%; recomposição = 40.000 USDC.

Os controles originais e seus limites não estão integralmente presentes na cópia. Os resultados exibidos no texto foram preservados.
