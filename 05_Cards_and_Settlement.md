# **ARQ Education — Etapa 5/10**

Progresso do programa

**50%**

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

## **Cartões: authorization, clearing e settlement**

**Objetivo:** entender como uma stablecoin mantida em custódia pelo ARQ permite pagar uma conta em um restaurante no exterior, mesmo que o estabelecimento não aceite criptomoedas.

Vamos separar três dimensões que normalmente são confundidas: a comunicação entre instituições, a constituição de obrigações financeiras e a efetiva movimentação de dinheiro.

## **1. O problema fundamental**

Imagine que você tenha 1.000 USDs no ARQ e esteja jantando em Nova York.

A conta do restaurante é de US$ 100.

**Você**

**1.000 USDs**

Ativos virtuais

**Restaurante**

**US$ 100**

Quer receber dólares bancários

**Cartão ARQ Mastercard**

Conecta os dois ecossistemas

O restaurante não precisa conhecer o ARQ, a Bridge, a Avenia ou sequer saber o que é uma stablecoin.

Para ele, trata-se de uma transação convencional de cartão Mastercard.

**O cartão funciona como uma camada de interoperabilidade entre o ecossistema cripto e a infraestrutura tradicional de pagamentos.**

## **2. O modelo de quatro partes**

Antes de entender o ARQ, precisamos entender como funciona um cartão convencional.

| Ator         | Função                                                             |
| ------------ | ------------------------------------------------------------------ |
| Cardholder   | Titular que realiza a compra                                       |
| Merchant     | Estabelecimento que vende o produto                                |
| Issuer       | Instituição emissora responsável pelo cartão perante o arranjo     |
| Acquirer     | Instituição que credencia e processa pagamentos do estabelecimento |
| Card network | Bandeira que estabelece regras e conecta os participantes          |

A Mastercard não é necessariamente quem concede crédito, mantém seu saldo ou financia a compra.

Ela fornece a rede, os protocolos, as regras e a infraestrutura de processamento e liquidação entre participantes.

## **3. Onde entram as entidades do ARQ?**

No caso do cartão internacional do ARQ, existe uma camada adicional entre o cliente e a infraestrutura Mastercard.

**Cliente ARQ**

Titular do cartão

**ARQ — Ledger e custódia**

Controle do saldo em USDs

**Pier 5 S.A. de C.V.**

Entidade mexicana identificada nos termos do cartão global

**Issuer / BIN Sponsor / Processor**

Estrutura emissora e operacional exata não confirmada

**Mastercard**

Rede internacional

**Adquirente → Restaurante**

Três conceitos importantes:

| Conceito         | Definição                                                                              |
| ---------------- | -------------------------------------------------------------------------------------- |
| BIN Sponsor      | Instituição que disponibiliza acesso à infraestrutura de emissão sob um BIN autorizado |
| Issuer of Record | Emissor formalmente responsável pelo cartão perante o arranjo                          |
| Issuer Processor | Infraestrutura tecnológica que processa autorizações, transações e eventos do cartão   |

Uma mesma instituição pode acumular essas funções, ou elas podem ser distribuídas entre diferentes empresas.

**A identificação da Pier 5 nos termos contratuais não comprova que ela seja diretamente o membro principal da Mastercard responsável pela liquidação.**

Essa é uma das lacunas relevantes da nossa investigação anterior.

## **4. As três etapas de um pagamento**

Um pagamento com cartão não é uma única operação financeira instantânea.

Ele é dividido em três processos.

1. **Authorization — Autorização**

   Tipicamente segundos

   O emissor verifica se a compra pode ser realizada e reserva o limite ou saldo correspondente.
2. **Clearing — Compensação**

   Posteriormente à captura

   A transação definitiva é apresentada, validada e utilizada para calcular as obrigações financeiras entre participantes.
3. **Settlement — Liquidação**

   Conforme os ciclos do arranjo

   As obrigações financeiras são efetivamente liquidadas entre as instituições.

Uma analogia com electronic trading:

| Cartões       | Electronic trading                         |
| ------------- | ------------------------------------------ |
| Authorization | Risk check e reserva de recursos           |
| Capture       | Confirmação do valor a cobrar              |
| Clearing      | Confirmação e apuração das obrigações      |
| Settlement    | Liquidação financeira                      |
| Reversal      | Cancelamento da autorização                |
| Chargeback    | Contestação e eventual reversão financeira |

A analogia não é perfeita, mas ajuda a construir o modelo mental.

## **5. Authorization: o que acontece quando você aproxima o cartão?**

Você aproxima seu cartão ARQ da maquininha do restaurante para pagar US$ 100.

Fluxo de mensagens de autorização

Arquitetura ilustrativa de integração entre o emissor, seu processador e o ledger ARQ.

O sistema verifica saldo disponível, limites, validade do cartão, indicadores de fraude, restrições geográficas e regras de compliance.

Se tudo estiver correto, a transação é aprovada.

### **O que acontece com seu saldo?**

Antes da autorização

**1.000 USDs**

Disponível

1.000

Reservado

0

Depois da autorização

**900 USDs**

Disponível

900

Reservado

100

Nesse momento, em uma arquitetura baseada em reservas de saldo:

- O restaurante ainda não recebeu o dinheiro.
- A liquidação interbancária ainda não aconteceu.
- Não precisa ter ocorrido uma transferência on-chain.
- Não precisa ter ocorrido um burn de USDs.

O sistema apenas autorizou a operação e comprometeu parte dos recursos disponíveis.

## **6. Capture: por que o valor definitivo pode mudar?**

Nos Estados Unidos, é comum que a gorjeta seja adicionada depois da autorização inicial.

Imagine uma conta de US$ 100 com gorjeta de US$ 20.

Valor autorizado inicialmente

**US$ 100**

Gorjeta adicionada

**US$ 20**

**Valor capturado**

**US$ 120**

A captura é a confirmação do valor que o estabelecimento pretende efetivamente cobrar.

O valor capturado pode ser igual, inferior ou, dentro das regras aplicáveis, superior ao inicialmente autorizado.

Isso também explica as pré-autorizações de hotéis, locadoras de veículos e postos de combustível.

### **Simulador de saldo e autorização**

Saldo inicial

**1000 USDs**

Valor autorizado

**US$ 100**

Valor capturado

**US$ 560**

Autorização · Captura · Cancelamento

Saldo disponível

**1.000 USDs**

Disponível

**1000 USDs**

Reservado

**0 USDs**

Consumido

**0 USDs**

Modelo simplificado, assumindo paridade de 1 USDs por USD e captura aceita. Não representa as regras específicas do ARQ.

Esse descasamento entre autorização e captura cria um potencial risco de crédito, mesmo em um produto que normalmente exige saldo previamente disponível.

## **7. Clearing: como são calculadas as obrigações?**

Durante o clearing, as transações capturadas são apresentadas à rede e processadas conforme as regras do arranjo.

A Mastercard calcula ou coordena a apuração de valores devidos entre emissores e adquirentes, considerando transações, tarifas, interchange, ajustes, devoluções e conversões cambiais.

Imagine o seguinte fluxo simplificado de uma instituição emissora.

| Transação                    | Obrigação financeira |
| ---------------------------- | -------------------- |
| Restaurante em Nova York     | US$ 120              |
| Hotel em Miami               | US$ 500              |
| Loja em Orlando              | US$ 300              |
| Restaurante em Chicago       | US$ 80               |
| Devolução de compra anterior | −US$ 100             |
| **Obrigação líquida**        | **US$ 900**          |

Nesse modelo, não é necessário realizar cinco transferências bancárias internacionais independentes.

As obrigações elegíveis podem ser agregadas e compensadas nos respectivos ciclos de liquidação.

**Clearing é a determinação de quem deve quanto para quem. Settlement é o pagamento dessa dívida.**

## **8. Settlement: quem efetivamente paga o restaurante?**

No modelo tradicional, a liquidação ocorre em moeda fiduciária por meio das instituições e contas de liquidação participantes do arranjo.

**Tesouraria ARQ / estrutura emissora**

Disponibiliza recursos para honrar as compras

Funding da obrigação

**Issuer Settlement Account**

Conta fiduciária de liquidação

Liquidação conforme regras Mastercard

**Acquirer Settlement Account**

Recursos recebidos pela adquirente

Repasse líquido das tarifas

**Restaurante**

Recebe dólares em sua conta bancária

O restaurante recebe os recursos da adquirente conforme seu contrato de credenciamento.

O prazo desse recebimento não precisa coincidir exatamente com o prazo de liquidação entre emissor e adquirente.

A adquirente pode, inclusive, antecipar recursos ao estabelecimento.

## **9. Onde acontece a conversão de USDs para dólares?**

Esta é a questão central da arquitetura financeira do cartão ARQ.

Existem pelo menos três modelos possíveis.

**Modelo A — Liquidação fiduciária com resgate**

USDs mantidos em custódia

Redeem / burn via Bridge

USD bancário

Conta de liquidação do emissor

O ARQ ou sua contraparte resgata stablecoins para financiar as obrigações do cartão.

**Modelo B — Liquidação fiduciária com inventário pré-financiado**

**Pool cripto**

USDs dos clientes

**Pool fiduciário**

USD disponíveis para settlement

Rebalanceamento periódico

Liquidação Mastercard em USD

As compras são financiadas por recursos fiduciários já disponíveis. A tesouraria recompõe esses recursos posteriormente.

**Modelo C — Stablecoin settlement**

Tesouraria em stablecoins

Transferência de stablecoin elegível

Infraestrutura de settlement do arranjo

Adquirente / agente de liquidação

A obrigação entre participantes pode ser liquidada em stablecoins, sem exigir que o estabelecimento receba cripto.

| Característica           | Modelo A                | Modelo B                        | Modelo C                    |
| ------------------------ | ----------------------- | ------------------------------- | --------------------------- |
| Settlement asset         | USD                     | USD                             | Stablecoin elegível         |
| Resgate de stablecoin    | Necessário nessa rota   | Periódico, conforme necessidade | Não necessariamente         |
| Prefunding fiduciário    | Depende                 | Elevado                         | Potencialmente menor        |
| Dependência bancária     | Alta                    | Alta                            | Potencialmente menor        |
| Liquidação on-chain      | Não na perna Mastercard | Não na perna Mastercard         | Possível                    |
| Complexidade regulatória | Alta                    | Alta                            | Alta, com riscos adicionais |

Esses modelos não são mutuamente exclusivos. Uma arquitetura real pode combinar os três.

Na nossa pesquisa anterior, identificamos o anúncio da Mastercard envolvendo o ARQ na expansão de sua infraestrutura de stablecoin settlement.

Entretanto, **não confirmamos se essa modalidade já está operacional para o ARQ, nem se o USDs é diretamente elegível como ativo de liquidação**.

Portanto, não devemos assumir que cada compra com cartão ARQ resulte em uma transferência de USDs para a Mastercard.

## **10. Prefunding: por que o ARQ precisa de capital?**

Imagine que o ARQ processe US$ 5 milhões em compras internacionais por dia.

Mesmo que todos os clientes tenham stablecoins suficientes, a estrutura emissora pode precisar de dólares bancários para honrar suas obrigações.

O lastro das stablecoins mantido pela Bridge não é automaticamente um saldo bancário disponível para a Pier 5.

São recursos em entidades jurídicas diferentes.

### **Simulador de necessidade de prefunding**

Volume diário de compras

**US$ 5 mi**

Janela de financiamento

**2 dias**

Buffer de liquidez

**25%**

Custo de oportunidade anual

**4.00%**

Necessidade estimada de recursos

**US$ 12.50 milhões**

Obrigações projetadas

**US$ 10.00 mi**

Buffer

**US$ 2.50 mi**

Custo de oportunidade anual estimado

**US$ 500.000**

Modelo hipotético sem compensação de outros fluxos, linhas de crédito ou remuneração dos saldos pré-financiados.

Esse é um dos motivos pelos quais stablecoin settlement pode ser estrategicamente interessante.

Ele pode reduzir determinados descasamentos de liquidez e a necessidade de manter recursos ociosos em múltiplas instituições financeiras.

Mas não elimina automaticamente a necessidade de prefunding, garantias ou capital.

## **11. E se a compra for em euros?**

Até agora consideramos uma compra em USD utilizando uma stablecoin referenciada em USD.

Imagine agora que você esteja em Paris e pague uma conta de €100.

Moeda da transação

**€ 100**

Conversão EUR/USD

Valor equivalente em USD

**US$ 110**

Débito no ledger

Saldo consumido

**110 USDs**

Cotação hipotética de EUR/USD = 1,10, sem tarifas.

Existem três moedas que precisam ser distinguidas.

| Conceito             | Exemplo                                                |
| -------------------- | ------------------------------------------------------ |
| Transaction currency | EUR — moeda da compra                                  |
| Billing currency     | USD — moeda de cobrança do titular                     |
| Settlement currency  | USD, EUR ou outro ativo contratado entre participantes |

A moeda de cobrança do cliente não precisa ser igual à moeda utilizada para liquidar a obrigação entre as instituições.

### **Simulador de conversão internacional**

Valor da compra

**€ 1740**

EUR/USD de referência

**1.1000**

Markup da conversão do cartão

**5.6%**

Markup da conversão DCC

**5.0%**

Pagamento em EUR

**US$ 2021.18**

Conversão pelo fluxo do cartão

Pagamento via DCC

**US$ 2009.70**

Conversão oferecida pelo estabelecimento

Diferença de custo da DCC

US$ -11.48

Valores ilustrativos. Não representam tarifas reais do ARQ.

**DCC (Dynamic Currency Conversion)** é quando o estabelecimento ou sua adquirente oferece a conversão para a moeda do seu cartão.

Nesse caso, a conversão é feita do lado da adquirência, em vez de seguir o fluxo normal de conversão do cartão.

## **12. Como o ARQ ganha dinheiro com o cartão?**

Existe uma fonte de receita diferente do spread cambial: o **interchange**.

Imagine uma compra de US$ 100, com uma taxa total de aceitação do cartão de 2,5%.

Compra realizada pelo cliente

**US$ 100,00**

Recebimento líquido do estabelecimento

**US$ 97,50**

Merchant Discount Rate (MDR)

**US$ 2,50**

Distribuição econômica hipotética dos US$ 2,50

$1,50

$0,30

$0,70

Interchange — emissor

**US$ 1,50**

Tarifas da rede

**US$ 0,30**

Margem bruta da adquirência

**US$ 0,70**

Exemplo econômico simplificado. Na prática, tarifas da rede podem ser cobradas separadamente de emissores e adquirentes.

O interchange é uma remuneração normalmente destinada ao emissor, que pode compartilhá-la contratualmente com o gestor do programa de cartões.

O ARQ pode potencialmente participar dessa receita.

O percentual depende da jurisdição, categoria do cartão, tipo de estabelecimento, natureza da transação e contratos entre os participantes.

### **Simulador de economics do cartão**

Modelo mensal hipotético

Volume mensal de compras

**50 mi USD**

Interchange médio

**2.65%**

Participação do ARQ no interchange

**90%**

Custo operacional do programa

**0.3%**

Perdas com fraude e disputas

**0.1%**

Interchange total gerado

$1,325,000

Receita atribuída ao ARQ

$1,192,500

Custos operacionais

-$150,000

Perdas financeiras

-$50,000

Margem de contribuição mensal

**$992,500**

Não inclui custos fixos, impostos, receitas cambiais, remuneração do lastro ou custo de prefunding. O contrato comercial real do ARQ não é público.

Agora começamos a entender por que uma fintech como o ARQ pode oferecer conversões cambiais relativamente baratas.

O cliente pode gerar receita em diferentes momentos de seu relacionamento com a plataforma.

| Fonte potencial         | Evento econômico                    |
| ----------------------- | ----------------------------------- |
| Spread cambial          | Compra ou venda de dólares digitais |
| Revenue share do lastro | Manutenção de saldo em USDs         |
| Interchange             | Utilização do cartão                |
| Tarifas                 | Serviços específicos                |
| Produtos financeiros    | Investimentos e serviços adicionais |

A estratégia econômica pode ser maximizar o valor do relacionamento completo, em vez de maximizar a margem de cada conversão cambial.

## **13. Chargeback: o problema da reversibilidade**

Uma transferência on-chain e uma compra com cartão possuem características diferentes de reversibilidade.

Imagine que você pague US$ 100 por um produto que nunca foi entregue.

Você contesta a compra junto ao emissor.

1. Compra de US$ 100 autorizada e liquidada.
2. Cliente abre uma contestação.
3. Emissor avalia a disputa conforme as regras do arranjo.
4. Adquirente e estabelecimento podem apresentar evidências.
5. Se a contestação for procedente, ocorre o ajuste financeiro correspondente.
6. ARQ restitui o saldo do cliente conforme as regras aplicáveis.

Mesmo que os USDs originais tenham sido resgatados e destruídos pela Bridge, isso não impede necessariamente a restituição.

A tesouraria pode adquirir outros USDs ou solicitar uma nova emissão para recompor o saldo.

Não é necessário fazer rollback da blockchain.

| Evento                 | Significado                                            |
| ---------------------- | ------------------------------------------------------ |
| Authorization reversal | Cancelamento da reserva inicial                        |
| Refund                 | Devolução iniciada pelo estabelecimento                |
| Chargeback             | Contestação processada conforme regras do arranjo      |
| Representment          | Defesa da transação pela adquirente ou estabelecimento |

A reversibilidade acontece na camada contratual, contábil e financeira do cartão, independentemente da finalidade das transações realizadas na blockchain.

## **14. O risco de crédito existe mesmo com saldo pré-pago?**

Sim. Um cartão financiado por stablecoins não elimina completamente o risco de crédito.

Imagine o seguinte cenário:

Saldo inicial do cliente

**100 USDs**

Compra autorizada

**US$ 100**

Valor definitivo apresentado

**US$ 120**

Potencial insuficiência de saldo

**US$ 20**

Dependendo das regras do arranjo, o emissor pode ter de honrar uma obrigação superior ao saldo disponível do cliente.

Outras fontes de exposição incluem autorizações offline, apresentação tardia de transações, diferenças cambiais entre autorização e clearing, fraudes, falhas de reconciliação e depeg da stablecoin.

Por isso, um produto aparentemente pré-pago pode introduzir exposições econômicas semelhantes a crédito de curtíssimo prazo.

Isso não significa necessariamente que sua classificação jurídica seja a de um cartão pré-pago. A classificação depende da estrutura contratual e regulatória.

## **15. Onde a Avenia entra no pagamento com cartão?**

Aqui conseguimos conectar esta etapa com as etapas 3 e 4.

**Etapa 1 — Funding do cliente**

BRL via Pix

**Avenia / LP / infraestrutura própria**

On-ramp BRL → stablecoin

**Ledger ARQ**

Saldo em USDs

**Etapa 2 — Consumo do saldo**

Cartão global / Pier 5 / estrutura emissora

**Tesouraria / Bridge / settlement agent**

Funding das obrigações internacionais

**Mastercard → Adquirente → Merchant**

A Avenia pode participar da entrada dos recursos no ecossistema ARQ, mas não precisa participar de cada pagamento realizado posteriormente.

Uma vez que o cliente possui USDs, a conversão necessária para financiar o cartão pode ocorrer diretamente entre stablecoins e dólares fiduciários, sem envolver BRL.

A Avenia poderia participar de operações adicionais de rebalanceamento de tesouraria, mas isso não foi confirmado.

## **16. A arquitetura tecnológica do cartão**

Sob a perspectiva de engenharia de software, a infraestrutura pode ser decomposta nos seguintes componentes.

**Mastercard / Issuer Processor**

Mensagens e eventos do cartão

**Card Authorization Engine**

Decisão síncrona de aprovação

**Risk Engine**

Fraude, limites, compliance

**Ledger Engine**

Saldo e reservas atômicas

**Capture / Clearing Events**

Processamento assíncrono

**Reconciliation Engine**

Ledger vs. clearing

**Settlement Engine**

Obrigações financeiras

**Treasury Engine**

Funding, liquidez, conversões e rebalanceamento

O caminho crítico de autorização precisa ser rápido e altamente disponível. Já os processos de clearing, settlement e reconciliação são predominantemente assíncronos.

| Requisito tecnológico      | Finalidade                             |
| -------------------------- | -------------------------------------- |
| Atomic balance reservation | Evitar double spending                 |
| Idempotency                | Evitar débitos duplicados              |
| Double-entry ledger        | Garantir consistência contábil         |
| Event-driven processing    | Processar eventos assíncronos          |
| State machine              | Controlar o ciclo de vida da transação |
| Reconciliation             | Detectar divergências financeiras      |
| High availability          | Evitar recusas por indisponibilidade   |
| Audit trail                | Garantir rastreabilidade regulatória   |

Assim como em uma execution engine institucional, é necessário separar o estado da operação, a posição econômica e a liquidação efetiva.

Essa arquitetura é uma referência didática, não uma descrição confirmada do código ou dos sistemas internos do ARQ.

## **17. Quais riscos cada participante assume?**

| Ator                 | Principais riscos                                                          |
| -------------------- | -------------------------------------------------------------------------- |
| ARQ PSAV             | Custódia, conversão, segregação e reconciliação                            |
| Pier 5               | Obrigações contratuais, regulação transfronteiriça e estrutura do programa |
| Issuer / BIN Sponsor | Crédito, fraude, settlement e compliance                                   |
| Issuer Processor     | Disponibilidade, segurança e integridade operacional                       |
| Mastercard           | Integridade do arranjo, risco dos participantes e finalidade da liquidação |
| Bridge               | Resgate, reservas, liquidez e disponibilidade das stablecoins              |
| Settlement bank      | Liquidez, contraparte, AML e sanções                                       |
| Acquirer             | Fraude, chargebacks e risco dos estabelecimentos                           |
| Merchant             | Contestação, recebimento e custos de aceitação                             |

Existe ainda uma questão regulatória especialmente relevante para o Brasil.

A Resolução BCB 521 inclui determinadas transferências de ativos virtuais destinadas à liquidação de obrigações decorrentes da utilização internacional de cartões no perímetro cambial.

Portanto, utilizar stablecoins para liquidar um cartão internacional não torna automaticamente a operação alheia à regulamentação brasileira de câmbio.

Voltaremos a esse ponto em profundidade na etapa 8.

## **18. Teste de conhecimento**

**1. Quando você aproxima o cartão ARQ da maquininha e a compra é aprovada, o restaurante necessariamente já recebeu o dinheiro?**

Sim

Não

Correto

A autorização permite a compra e pode reservar recursos. A liquidação financeira acontece posteriormente.

**2. Qual é a diferença fundamental entre clearing e settlement?**

Clearing determina as obrigações; settlement liquida essas obrigações

Clearing movimenta stablecoins; settlement movimenta apenas reais

São sinônimos

Correto

Clearing apura quem deve quanto. Settlement efetivamente extingue as obrigações por meio da liquidação.

**3. Cada compra de US$ 100 com o cartão ARQ exige necessariamente um burn de 100 USDs?**

Sim

Não

Correto

A tesouraria pode utilizar prefunding, inventário, conversões agregadas ou outras modalidades de settlement.

**4. Se o emissor liquida suas obrigações com a Mastercard em stablecoins, o restaurante necessariamente recebe stablecoins?**

Sim

Não

Correto

A moeda de liquidação entre instituições pode ser diferente da moeda de recebimento do estabelecimento.

**5. Quem normalmente recebe a receita de interchange?**

O emissor, podendo compartilhá-la com o gestor do programa

Exclusivamente a Mastercard

Exclusivamente a Bridge

Correto

O interchange remunera normalmente o emissor. A distribuição econômica depende dos contratos.

**6. O ARQ possui US$ 100 milhões em stablecoins de clientes. Isso significa que a estrutura emissora possui US$ 100 milhões disponíveis em sua conta bancária de settlement?**

Sim

Não

Correto

São ativos, infraestruturas e potencialmente entidades jurídicas diferentes. A liquidez precisa ser disponibilizada na conta e no ativo corretos.

**7. Se os USDs utilizados em uma compra já foram destruídos via burn, ainda é possível realizar um chargeback?**

Não, porque a blockchain é irreversível

Sim, mediante ajustes financeiros e recomposição do saldo

Correto

O chargeback acontece na camada financeira e contratual. Não depende de reverter a transação original da blockchain.

**8. A identificação da Pier 5 nos termos do cartão global comprova que ela é o membro principal da Mastercard responsável pelo settlement?**

Sim

Não

Correto

É necessário identificar o issuer of record, o BIN sponsor e os contratos de participação no arranjo.

## **Resultado: 8/8**

## **TL;DR — O que você precisa memorizar**

| Conceito              | Definição                                                 |
| --------------------- | --------------------------------------------------------- |
| Issuer                | Emissor responsável pelo cartão                           |
| Acquirer              | Instituição que atende o estabelecimento                  |
| BIN Sponsor           | Instituição que viabiliza acesso à emissão                |
| Card network          | Rede que conecta e estabelece regras                      |
| Authorization         | Aprovação e comprometimento de recursos                   |
| Capture               | Confirmação do valor a cobrar                             |
| Clearing              | Apuração das obrigações financeiras                       |
| Settlement            | Liquidação efetiva das obrigações                         |
| Prefunding            | Disponibilização antecipada de recursos                   |
| Interchange           | Remuneração normalmente destinada ao emissor              |
| MDR                   | Custo de aceitação do cartão pelo estabelecimento         |
| DCC                   | Conversão cambial oferecida pela adquirência              |
| Chargeback            | Processo de contestação financeira                        |
| Stablecoin settlement | Liquidação de obrigações utilizando stablecoins elegíveis |

A frase mais importante desta etapa é:

**Um cartão cripto não precisa transferir criptomoedas ao estabelecimento. Ele transforma o saldo em ativos virtuais do cliente em capacidade de pagamento dentro de um arranjo tradicional, criando obrigações financeiras que podem ser liquidadas posteriormente em moeda fiduciária ou stablecoins.**

A grande questão arquitetural do ARQ não é como debitar 100 USDs do ledger. Isso é relativamente simples.

É como garantir que a entidade jurídica responsável pela obrigação perante a Mastercard possua os recursos corretos, na moeda correta, na jurisdição correta e no momento correto.

Próxima etapa · 6/10

**Tesouraria, custódia e liquidação internacional**

Como organizar os balanços de múltiplas entidades, wallets omnibus, contas bancárias offshore, prefunding, collateral, obrigações intercompany, reconciliação e movimentação internacional de capital. Vamos conectar todas as cinco etapas anteriores sob a perspectiva de uma tesouraria institucional.

Avançar

---

## Apêndice editorial — reconstrução dos elementos interativos

As representações abaixo são reconstruções didáticas, não transcrições dos widgets nem confirmação da arquitetura real. Os valores exibidos no texto original foram mantidos, inclusive os parâmetros modificados pelo leitor.

### Fluxo de autorização (seção 5)

```mermaid
sequenceDiagram
    participant M as Merchant
    participant A as Acquirer
    participant N as Mastercard
    participant I as Issuer / Processor
    participant L as Ledger ARQ
    M->>A: Solicitação de autorização
    A->>N: Autorização
    N->>I: Autorização
    I->>L: Verificar e reservar saldo
    L-->>I: Resultado
    I-->>N: Decisão
    N-->>A: Decisão
    A-->>M: Decisão
```

### Simuladores

- **Saldo e autorização:** saldo inicial S, autorização A, captura C. Inicial: disponível S, reservado 0, consumido 0. Após autorização: disponível S − A, reservado A. Após captura aceita: disponível S − C, reservado 0, consumido C. Cancelamento da autorização antes da captura: restaura S. No cenário recebido, S = 1.000, A = 100, C = 560; a tela está no estado inicial.
- **Prefunding:** obrigações = volume diário × dias; recursos = obrigações × (1 + buffer); custo anual = recursos × taxa de oportunidade. Com os parâmetros recebidos: US$ 12,5 milhões e US$ 500 mil anuais.
- **Conversão internacional:** custo normal = valor EUR × EUR/USD × (1 + markup cartão); custo DCC = valor EUR × EUR/USD × (1 + markup DCC); diferença = DCC − normal. Os resultados exibidos no original são preservados; com os parâmetros arredondados apresentados, o custo normal calculado é US$ 2.021,18 e o DCC é US$ 2.009,70.
- **Economics do cartão:** interchange = volume × taxa; receita ARQ = interchange × participação; contribuição = receita ARQ − volume × (custo operacional + perdas). Com os parâmetros recebidos: US$ 992.500 mensais.

### Arquitetura tecnológica (seção 16)

```mermaid
flowchart TD
    P[Mastercard / Issuer Processor] --> A[Card Authorization Engine]
    A --> R[Risk Engine]
    A --> L[Ledger Engine]
    P --> C[Capture / Clearing Events]
    C --> L
    C --> RE[Reconciliation Engine]
    L --> RE
    C --> S[Settlement Engine]
    S --> T[Treasury Engine]
    S --> RE
```

### Gabarito (seção 18)

1. Não.
2. Clearing determina as obrigações; settlement liquida essas obrigações.
3. Não.
4. Não.
5. O emissor, podendo compartilhá-la com o gestor do programa.
6. Não.
7. Sim, mediante ajustes financeiros e recomposição do saldo.
8. Não.

Os limites dos controles interativos e os desenhos originais não constavam no texto recebido.
