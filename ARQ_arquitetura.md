# ARQ — Câmbio, on-ramp, off-ramp e card settlement

O ARQ (antigo DolarApp) funciona, conceitualmente, como uma combinação de **conta digital denominada em dólar, infraestrutura de stablecoins, provedores locais de câmbio e infraestrutura tradicional de pagamentos via cartão**.

Para entender a arquitetura, é importante separar quatro operações que, para o usuário final, parecem acontecer dentro de uma mesma instituição:

- **On-ramp:** conversão de BRL depositados via Pix em ativos digitais denominados em USD.
- **Custódia e ledger:** manutenção do saldo em dólares digitais e contabilização das posições dos clientes.
- **Off-ramp:** conversão desses ativos digitais em BRL, com retirada via Pix.
- **Card settlement:** autorização, compensação e liquidação financeira das compras realizadas com cartão na rede Mastercard.

A Avenia entra principalmente na discussão sobre a conexão entre o sistema financeiro brasileiro e o mercado de stablecoins. Já a liquidação do cartão é uma operação distinta, que não necessariamente envolve uma transação on-chain a cada compra.

## 1. Quem são os participantes da operação?

Há duas novidades particularmente relevantes na arquitetura do ARQ em 2026: a introdução de uma stablecoin própria, emitida pela Bridge (Stripe), e a inclusão do ARQ no programa de liquidação em stablecoins da Mastercard.

| Instituição | Função na arquitetura |
|---|---|
| ARQ | Interface, experiência do cliente e orquestração das operações |
| ARQ PSAV | Intermediação de ativos virtuais no Brasil |
| Atlas Brasil ARQ IP | Contas de pagamento em reais e serviços locais |
| Avenia (antiga BRLA Digital) | On-ramp, off-ramp e infraestrutura de conversão entre fiat e stablecoins |
| Woovi IP | Infraestrutura Pix utilizada pela Avenia na integração internacional do ARQ |
| Circle | Emissora do USDC |
| Bridge (Stripe) | Emissora do USDs, stablecoin exclusiva do ARQ |
| Pier 5 S.A. de C.V. | Entidade mexicana responsável pelos serviços do cartão internacional |
| Mastercard | Rede de autorização, compensação e liquidação dos cartões |
| Adquirente | Processamento e pagamento ao estabelecimento comercial |

Essas entidades não necessariamente participam de todas as transações. O caminho depende do país de registro da conta e do produto utilizado.

## 2. Como funciona o on-ramp?

Consideremos um depósito de R$ 5.000, com uma cotação hipotética de R$ 5,00 por dólar e desconsiderando taxas.

**Fluxo conceitual de on-ramp via Avenia**

```text
Cliente — banco brasileiro: R$ 5.000
  ↓ Pix · BRL
Instituição de pagamento
  Recebimento e liquidação no SPI
  ↓
Avenia / provedor de liquidez
  Execução BRL → stablecoin
  5.000 BRL → 1.000 USDC
  ↓ Entrega do ativo digital
Infraestrutura de custódia do ARQ
  Eventual conversão USDC → USDs
  ↓
Ledger do cliente no ARQ: US$ 1.000
```

O ponto fundamental é que, economicamente, o cliente está comprando um ativo virtual denominado em dólar, em vez de necessariamente contratar uma operação convencional de câmbio seguida de uma remessa bancária internacional.

### Onde exatamente entra a Avenia?

A documentação pública da API da Avenia permite entender bastante bem sua função. A empresa oferece uma infraestrutura de execução que suporta:

- BRL via Pix → USDC, USDT, BRLA ou EURC;
- USD via ACH/Wire → USDC ou USDT;
- Stablecoins → BRL via Pix;
- Stablecoins → moedas fiduciárias via transferências bancárias;
- Swaps entre diferentes blockchains.

A integração é estruturada em dois conceitos: **Quote e Ticket**.

O fluxo técnico simplificado seria:

```mermaid
sequenceDiagram
 participant A as ARQ Backend
 participant B as Avenia API
 A->>B: Request quote (BRL/USDC)
 B-->>A: Price + fees + expiration
 A->>B: Create ticket
 B-->>A: Payment instructions
 B-->>A: Pix received / processing
 B-->>A: Webhook: operation completed
```

A cotação da API possui validade de 15 segundos. O ticket representa a operação a ser executada, com acompanhamento de status e notificações por webhook.

Em termos de trading, a Avenia funciona mais como um **provedor de liquidez OTC com infraestrutura integrada de settlement fiat/crypto** do que como uma simples exchange.

Ela abstrai para o ARQ uma série de problemas operacionais: recebimento de reais, precificação, sourcing de liquidez, entrega de stablecoins, reconciliação e compliance.

### A Avenia participa de todo on-ramp brasileiro?

Aqui existe uma distinção importante.

O ARQ confirma expressamente que utiliza a Avenia para operações Pix de clientes com contas registradas fora do Brasil, inclusive identificando a Woovi como instituição de pagamento.

Entretanto, para clientes com contas brasileiras, o ARQ já possui sua própria instituição de pagamento e sua própria PSAV. Não encontrei confirmação de que **100% das conversões BRL/USDC de residentes brasileiros sejam roteadas pela Avenia**.

Portanto, o fluxo acima representa uma rota tecnicamente suportada, mas não necessariamente a única utilizada pelo ARQ.

## 3. Como funciona o off-ramp?

O off-ramp é essencialmente a operação inversa. Imagine que você queira resgatar US$ 1.000 para sua conta no Itaú.

```text
Saldo do cliente no ARQ: 1.000 USDs
  ↓ Entrega ou conversão da stablecoin
Avenia / provedor de liquidez
  Compra de stablecoin contra BRL
  1.000 USD → R$ 4.980
  ↓ Liquidação em reais via Pix
Conta bancária do cliente: R$ 4.980
```

A Avenia não precisa necessariamente vender a stablecoin em uma exchange naquele exato instante para realizar o Pix.

Como provedor de liquidez, ela pode, em tese:

- Manter inventário próprio em BRL e stablecoins;
- Internalizar fluxos de compra e venda de diferentes clientes;
- Executar hedge em exchanges ou mesas OTC;
- Rebalancear suas posições de tesouraria periodicamente;
- Utilizar outros provedores de liquidez.

Essa distinção é importante porque o **settlement com o cliente pode ser desacoplado da execução do hedge no mercado**.

A estratégia específica de hedge e gerenciamento de inventário da Avenia não está divulgada na documentação consultada.

## 4. Onde está o spread cambial?

Existem potencialmente dois níveis de precificação:

1. O preço wholesale que a Avenia oferece ao ARQ.
2. O preço retail que o ARQ oferece ao cliente final.

O ARQ pode adicionar um markup sobre o preço recebido ou negociar condições comerciais específicas com seus provedores.

### Simulador de precificação do on-ramp

Exemplo hipotético — não representa os spreads comerciais efetivos das empresas.

| Campo | Valor |
|---|---:|
| Valor do aporte (R$) | 10.000,00 |
| Mid-market USD/BRL | 5,00 |
| Spread do provedor de liquidez | 15 bps |
| Markup do ARQ | 10 bps |
| Preço wholesale | 5,00750 |
| Preço retail | 5,01251 |
| Custo econômico do spread | 24,95 |
| Saldo creditado ao cliente | US$ 1.995,01 |
| Receita bruta teórica do LP | R$ 14,96 |
| Receita bruta teórica do ARQ | R$ 9,99 |

Na prática, a formação do preço também pode incorporar o basis USDC/USD, o prêmio do mercado brasileiro de stablecoins, custos de hedge, funding, inventário e custos operacionais.

Não é necessariamente uma cotação derivada diretamente do dólar comercial ou do futuro de dólar da B3.

## 5. O ARQ está deixando de utilizar USDC?

Essa é uma das mudanças mais interessantes da empresa.

O ARQ anunciou a migração de seu saldo em dólares digitais de USDC para **USDs**, uma stablecoin emitida exclusivamente para o ARQ pela Bridge, empresa da Stripe.

| Característica | USDC | USDs |
|---|---|---|
| Emissor | Circle | Bridge (Stripe) |
| Utilização | Mercado global | Exclusiva para o ARQ |
| Paridade pretendida | 1 USD | 1 USD |
| Blockchain | Multichain | Tempo |
| Lastro | Reservas da Circle | Reservas administradas pela Bridge |
| Distribuição | Diversas instituições | ARQ |

Segundo a página de transparência do ARQ, as reservas do USDs incluem caixa e títulos de curto prazo do Tesouro americano, com participação de BlackRock, BNY Mellon e Lead Bank na infraestrutura de custódia.

Isso tem uma implicação estratégica importante: o ARQ deixa de depender exclusivamente de uma stablecoin genérica de terceiros e passa a ter uma infraestrutura monetária digital dedicada ao seu ecossistema.

Potencialmente, isso também permite negociar participação na receita financeira gerada pelas reservas da stablecoin. Entretanto, o acordo comercial entre Bridge e ARQ não é público.

## 6. Como é liquidado um pagamento no cartão no exterior?

Aqui é necessário separar três momentos: **authorization, clearing e settlement**.

Imagine que você tenha 1.000 USDs no ARQ e faça uma compra de US$ 100 em um restaurante nos Estados Unidos.

### Etapa 1 — Authorization

```text
Restaurante / POS
  ↕
Adquirente americana
  ↕
Mastercard
  ↕
Emissor / processador do ARQ
  ↕
Ledger e controle de saldo ARQ
```

| Saldo anterior | Saldo disponível após autorização |
|---|---|
| 1.000 USDs | 900 USDs |

O emissor ou processador verifica o saldo disponível, os limites e as regras antifraude. Aprovada a transação, o valor é reservado ou debitado no ledger.

**Nenhum dólar precisa ser efetivamente transferido ao restaurante nesse momento. Tampouco é necessária uma transação na blockchain.**

A autorização é fundamentalmente uma troca de mensagens entre sistemas.

### Etapa 2 — Clearing

Posteriormente, o estabelecimento captura a transação, e a adquirente envia os dados financeiros definitivos pela Mastercard.

Nessa etapa são apurados:

- Valor definitivo da compra;
- Interchange fee;
- Tarifas da bandeira;
- Eventuais conversões cambiais;
- Obrigações financeiras entre participantes;
- Ajustes de autorizações anteriores.

É por isso que uma compra pode inicialmente aparecer como pendente e depois ter seu valor confirmado ou ajustado.

### Etapa 3 — Settlement

É quando ocorre a efetiva transferência financeira entre os participantes da rede.

Existem dois modelos relevantes para o ARQ.

#### Modelo tradicional — liquidação em fiat

```text
Tesouraria cripto do ARQ (USDC / USDs)
  ↓ Resgate, venda ou conversão
Conta bancária de settlement (USD fiduciário)
  ↓
Infraestrutura de liquidação Mastercard
  Liquidação das obrigações financeiras
  ↓
Adquirente
  ↓
Restaurante
  Recebe USD fiduciário, descontadas as taxas contratuais
```

Nesse modelo, a tesouraria do ARQ precisa garantir que existam dólares fiduciários suficientes nas contas utilizadas para liquidação.

Não é necessário fazer o resgate individual de US$ 100 em stablecoins a cada compra. O ARQ pode manter contas pré-financiadas e realizar operações agregadas de rebalanceamento.

#### Novo modelo — liquidação diretamente em stablecoins

Em junho de 2026, a Mastercard anunciou a expansão de sua infraestrutura de settlement em stablecoins e citou nominalmente o ARQ entre os primeiros participantes previstos para os Estados Unidos e a América Latina.

```text
Tesouraria cripto do ARQ
  Stablecoin elegível para settlement
  ↓ Transferência on-chain
Infraestrutura de settlement Mastercard
  ↓
Adquirente / parceiro de liquidação
  Stablecoin ou fiat, conforme a integração
  ↓
Restaurante
  Recebe moeda fiduciária normalmente
```

Isso potencialmente elimina a necessidade de conversão prévia de stablecoins em dólares bancários para determinadas obrigações de settlement.

As vantagens são relevantes:

- Liquidação potencialmente disponível 24/7;
- Menor necessidade de capital pré-posicionado em contas bancárias;
- Menor dependência de horários bancários;
- Maior eficiência na gestão de liquidez;
- Redução de custos de movimentação internacional de recursos.

**Ressalva:** o anúncio confirma a participação prevista do ARQ, mas não encontrei confirmação de que todas as suas transações já sejam liquidadas dessa forma, nem de que o USDs seja diretamente aceito pela Mastercard como ativo de settlement.

## 7. E se eu fizer uma compra em uma moeda diferente do dólar?

Imagine uma compra de 1.000 pesos uruguaios.

O ARQ precisa determinar o equivalente em dólares digitais que será debitado do cliente, enquanto a adquirente uruguaia precisa receber os recursos na moeda de liquidação acordada com a bandeira.

Exemplo hipotético · USD/UYU = 40

| Saldo debitado | Valor da compra |
|---|---|
| 25 USDs | 1.000 UYU |

ARQ → Mastercard → Adquirente uruguaia → Estabelecimento

O ARQ informa que compras em USD e EUR utilizam preferencialmente o saldo digital correspondente, enquanto compras em outras moedas são convertidas pela taxa aplicável à transação.

Não há evidência de que a Avenia participe dessa conversão USD/UYU. Essa operação pertence à infraestrutura de cartões e à gestão de tesouraria do emissor e seus parceiros.

## 8. Como o ARQ ganha dinheiro?

As possíveis fontes de receita são bastante interessantes sob a perspectiva de uma operação financeira:

| Fonte de receita | Mecanismo |
|---|---|
| Spread cambial | Diferença entre preço wholesale e retail |
| Interchange | Parcela das receitas geradas pelo uso do cartão |
| Float | Remuneração de recursos mantidos em tesouraria, quando aplicável |
| Reservas do USDs | Potencial compartilhamento do rendimento do lastro |
| Assinaturas | Planos premium |
| Transferências | Tarifas de determinados serviços internacionais |
| Investimentos | Receitas comerciais relacionadas à distribuição de produtos |

A participação nas receitas das reservas e os demais acordos entre os parceiros são hipóteses econômicas plausíveis, não informações financeiras confirmadas.

## 9. Comparação com uma mesa de electronic trading

Fazendo um paralelo com a arquitetura de uma mesa de cripto institucional, eu enxergaria o ARQ da seguinte maneira:

| Componente de trading | Equivalente no ARQ |
|---|---|
| Client-facing pricer | Cotação apresentada no aplicativo |
| Liquidity provider | Avenia e outros potenciais LPs |
| Execution engine | Orquestração de conversões |
| Position management | Inventário em fiat e stablecoins |
| PMS | Ledger de posições dos clientes |
| Hedge engine | Gerenciamento da exposição cambial |
| Custody | Infraestrutura de custódia de ativos virtuais |
| Settlement engine | Pix, ACH, Wire, blockchain e Mastercard |
| Reconciliation | Reconciliação bancária, on-chain e de cartões |

O diferencial é que o ARQ utiliza essa infraestrutura para oferecer um produto de pagamentos de varejo, em vez de um produto explícito de trading.

## 10. Arquitetura consolidada

```mermaid
flowchart TD
 A[Cliente brasileiro] -->|Pix| B[Atlas IP / parceiro Pix — BRL]
 B --> C[Avenia / outros LPs — On-ramp / Off-ramp]
 B --> D[ARQ PSAV — Intermediação]
 C --> E[ARQ Ledger + Treasury — USDC / USDs / EURc]
 D --> E
 E --> F[Bridge / Circle — Mint / Redeem]
 E --> G[Pier 5 / Mastercard — Card settlement]
 G --> H[Adquirente / Merchant]
```

Reconstrução conceitual da arquitetura com base nas integrações e entidades publicamente identificadas, não um diagrama interno oficial.

**Minha interpretação do modelo de negócio é que o ARQ está construindo uma instituição de pagamentos internacional cuja camada central de tesouraria é baseada em stablecoins, mas cujas extremidades continuam integradas ao sistema financeiro tradicional.**

A Avenia resolve parte da conectividade entre o mercado brasileiro e essa tesouraria digital. A Bridge fornece a infraestrutura monetária digital. A Mastercard resolve a aceitação comercial global.

O usuário não precisa saber que existe cripto em nenhuma dessas etapas.

### Documentação técnica para aprofundamento

- [Avenia — API de operações, quotes e tickets](https://integration-guide.avenia.io/docs/Operations/)
- [ARQ — Termos de serviços de ativos virtuais no Brasil](https://www.arqfinance.com/pt-BR/legal/bra-virtual-assets)
- [ARQ — Transparência e reservas do USDs](https://www.arqfinance.com/pt-BR/transparency)
- [ARQ — Integração Pix com a Avenia](https://www.arqfinance.com/en-BR/help/articles/paying-with-pix-from-an-account-outside-brazil)
- [Mastercard — Expansão do settlement em stablecoins e participação do ARQ](https://stage.mastercard.com/us/en/news-and-trends/press/2026/june/mastercard-expands-settlement-capabilities-to-include-stablecoin.html)
