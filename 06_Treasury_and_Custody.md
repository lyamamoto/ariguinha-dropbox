# **ARQ Education — Etapa 6/10**

Progresso do programa

**60%**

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

# **Tesouraria, custódia e liquidação internacional**

**Objetivo:** entender como uma fintech global organiza seus recursos financeiros entre diferentes pessoas jurídicas, moedas, custodiantes, contas bancárias e blockchains, garantindo que todas as obrigações sejam honradas.

Se a etapa 4 explicou a mesa de trading e a etapa 5 explicou o cartão, esta etapa explica a infraestrutura financeira que sustenta ambos.

Os balanços, fluxos intercompany e mecanismos de tesouraria apresentados são modelos didáticos. Não temos acesso aos balanços individualizados nem aos contratos internos do ARQ.

## **1. O problema fundamental da tesouraria**

Imagine que o grupo ARQ possua US$ 100 milhões distribuídos da seguinte maneira:

Distribuição hipotética de recursos

## **US$ 100 milhões**

Stablecoins em custódia para clientes

**US$ 80 mi**

Inventário próprio de stablecoins

**US$ 8 mi**

Contas bancárias offshore

**US$ 5 mi**

Recursos próprios em BRL

**US$ 4 mi**

Garantias e collateral

**US$ 3 mi**

USD bancário offshore disponível, supondo ausência de restrições

**US$ 5 mi**

Agora imagine que a estrutura emissora do cartão precise liquidar US$ 7 milhões em obrigações perante o arranjo Mastercard.

Apesar de possuir US$ 100 milhões em recursos distribuídos pelo ecossistema, o grupo pode enfrentar um problema de liquidez.

Por quê?

Porque os recursos podem estar na moeda errada, na pessoa jurídica errada, na jurisdição errada, comprometidos como garantia ou pertencer juridicamente aos clientes.

**Patrimônio, saldo, liquidez e disponibilidade jurídica são coisas diferentes.**

## **2. Os cinco tipos de recursos financeiros**

Uma tesouraria institucional precisa classificar seus recursos antes de decidir como utilizá-los.

| Categoria             | Finalidade                           | Livre utilização?       |
| --------------------- | ------------------------------------ | ----------------------- |
| Client assets         | Ativos pertencentes aos clientes     | Não                     |
| Proprietary inventory | Inventário próprio para trading      | Conforme limites        |
| Operating cash        | Despesas e funcionamento da empresa  | Geralmente              |
| Settlement float      | Liquidação de obrigações financeiras | Conforme compromissos   |
| Collateral            | Garantia de obrigações               | Não, enquanto vinculado |

**Recursos dos clientes**

**US$ 80 mi**

Não constituem capital livre da fintech.

**Recursos próprios**

**US$ 20 mi**

Incluem inventário, caixa operacional e garantias.

Mesmo quando os ativos dos clientes e da empresa estão tecnicamente acessíveis pela mesma infraestrutura de custódia, isso não significa que possam ser utilizados indistintamente.

A segregação precisa existir nas dimensões contábil, operacional e jurídica.

## **3. Como funciona a custódia omnibus?**

Existem dois modelos fundamentais de organização de wallets.

**Segregated wallets**

Carteiras individualizadas

Cliente A

**1.000 USDs**

Cliente B

**2.000 USDs**

Cliente C

**3.000 USDs**

Três wallets distintas

**Omnibus wallet**

Carteira coletiva

**6.000 USDs**

Ledger interno

Cliente A

**1.000**

Cliente B

**2.000**

Cliente C

**3.000**

Uma wallet, três posições

| Característica                      | Segregated              | Omnibus                    |
| ----------------------------------- | ----------------------- | -------------------------- |
| Custo operacional                   | Maior                   | Menor                      |
| Movimentações on-chain              | Mais frequentes         | Potencialmente menores     |
| Eficiência de capital               | Menor em certos modelos | Potencialmente maior       |
| Rastreabilidade individual on-chain | Maior                   | Menor                      |
| Dependência do ledger interno       | Menor                   | Maior                      |
| Reconciliação                       | Por carteira e cliente  | Agregada e individualizada |

Uma wallet omnibus pode ser perfeitamente compatível com a segregação patrimonial, desde que a estrutura jurídica, contábil e operacional seja adequada.

**Segregação tecnológica não é sinônimo de segregação jurídica.**

Não confirmamos qual estrutura específica de wallets o ARQ utiliza para cada categoria de cliente.

## **4. Hot wallet, warm wallet e cold wallet**

Uma instituição também precisa equilibrar segurança e disponibilidade operacional.

Distribuição ilustrativa de 100 milhões de stablecoins

80%

**Hot wallet**

**US$ 5 mi**

Saques, transferências e liquidação imediata.

**Warm wallet**

**US$ 15 mi**

Reposição operacional mediante controles adicionais.

**Cold wallet**

**US$ 80 mi**

Armazenamento com chaves isoladas e acesso mais restrito.

Uma infraestrutura institucional de custódia pode utilizar MPC, HSMs, multisig, whitelists, políticas de aprovação e limites de transferência.

O MPC, por exemplo, permite distribuir o processo de assinatura entre diferentes componentes sem concentrar necessariamente uma chave privada completa em um único dispositivo.

Entretanto, essas tecnologias resolvem principalmente problemas de controle e segurança operacional. Elas não determinam, por si mesmas, quem é o proprietário jurídico dos ativos.

## **5. O que significa estar 100% lastreado?**

Precisamos distinguir três níveis de cobertura.

Nível 1

**Cobertura do emissor**

Reservas financeiras da Bridge

USDs emitidos

Nível 2

**Cobertura do custodiante**

USDs efetivamente custodiados

USDs devidos aos clientes

Nível 3

**Cobertura de liquidação**

Recursos disponíveis para settlement

Obrigações financeiras exigíveis

Os três indicadores são independentes.

A Bridge pode possuir reservas equivalentes a 100% dos USDs emitidos, enquanto o custodiante apresenta um déficit de tokens ou a estrutura emissora do cartão não possui liquidez suficiente.

### **Simulador de cobertura financeira**

Cobertura do emissor

110%

Cobertura da custódia

107%

Cobertura do settlement

102%

Os três indicadores apresentam cobertura integral neste cenário simplificado.

Cobertura nominal não garante qualidade dos ativos, disponibilidade jurídica ou solvência integral.

Essa distinção é essencial para interpretar relatórios de proof of reserves.

Um relatório sobre as reservas da Bridge não comprova automaticamente a solvência do ARQ.

## **6. A arquitetura financeira por pessoa jurídica**

Uma das maiores dificuldades de uma tesouraria global é que o grupo econômico não constitui um único balanço operacional.

**🇧🇷**

**Atlas ARQ IP**

Brasil · Pagamentos domésticos

Recursos associados à atividade

BRL, contas de pagamento e infraestrutura Pix

**🇧🇷**

**D.A. PSAV**

Brasil · Serviços de ativos virtuais

Recursos associados à atividade

Ativos virtuais, direitos e obrigações de intermediação

**🇬🇮**

**DA Global Limited**

Gibraltar · Trading e serviços DLT

Recursos associados à atividade

Potencial inventário OTC e posições de negociação

**🇲🇽**

**Pier 5**

México · Estrutura contratual do cartão global

Recursos associados à atividade

Potenciais recebíveis, garantias e obrigações do programa

**🇺🇸**

**Bridge**

Estados Unidos · Emissão e resgate de stablecoins

Recursos associados à atividade

Reservas fiduciárias associadas aos USDs

Mapa funcional das entidades identificadas. A Bridge é uma contraparte externa, não uma empresa do grupo ARQ. A alocação efetiva dos ativos entre entidades não foi confirmada.

Uma empresa brasileira não pode simplesmente utilizar os recursos de uma empresa mexicana ou americana como se fossem seus.

Mesmo entre empresas do mesmo grupo, a transferência de recursos precisa possuir fundamento jurídico, contábil, contratual e, quando aplicável, regulatório.

## **7. Intercompany: como o dinheiro circula dentro do grupo?**

Imagine que a entidade brasileira tenha recebido recursos de clientes e que a estrutura mexicana precise financiar obrigações do cartão.

Existem diferentes mecanismos jurídicos para organizar os fluxos entre empresas.

| Instrumento           | Natureza                                       |
| --------------------- | ---------------------------------------------- |
| Intercompany loan     | Empréstimo entre empresas do grupo             |
| Capital contribution  | Aporte de capital                              |
| Service agreement     | Pagamento por serviços prestados               |
| Intercompany trade    | Compra e venda de ativos                       |
| Dividend distribution | Distribuição de lucros                         |
| Settlement agreement  | Liquidação de obrigações contratuais           |
| Cash pooling          | Gestão centralizada de caixa, quando permitida |

Cada mecanismo possui consequências diferentes sobre balanço, tributação, exposição cambial, capital regulatório e disponibilidade dos recursos.

### **Exemplo: empréstimo intercompany de US$ 1 milhão**

**Empresa A**

Credora

Alterações no ativo

Caixa

−$1 mi

Recebível

+$1 mi

Variação patrimonial imediata

**US$ 0**

**Empresa B**

Devedora

Alterações no balanço

Caixa

+$1 mi

Dívida

+$1 mi

Variação patrimonial imediata

**US$ 0**

No balanço consolidado do grupo, o recebível e a dívida intercompany são eliminados.

Nos balanços individuais, continuam existindo.

Isso é extremamente relevante porque os reguladores, credores e administradores judiciais podem analisar a situação de cada pessoa jurídica separadamente.

## **8. Como as stablecoins permitem movimentar liquidez internacionalmente?**

Considere duas entidades autorizadas a realizar determinada transferência de recursos.

Uma possui dólares bancários nos Estados Unidos. A outra precisa de liquidez digital em Gibraltar.

**Rota tradicional**

Correspondent banking

Banco de origem

Banco correspondente

Banco de destino

**Rota digital**

Stablecoin settlement

Wallet de origem

Blockchain

Wallet de destino

| Característica        | Bancária tradicional      | Stablecoin                          |
| --------------------- | ------------------------- | ----------------------------------- |
| Disponibilidade       | Depende da infraestrutura | Potencialmente 24/7                 |
| Intermediários        | Bancos e correspondentes  | Emissor, custódia e blockchain      |
| Ativo transferido     | Moeda bancária            | Ativo virtual                       |
| Finalidade            | Conforme sistema bancário | Conforme rede e regras jurídicas    |
| Transparência técnica | Predominantemente privada | Potencialmente verificável on-chain |
| Compliance            | Obrigatório               | Igualmente aplicável                |
| Conversão para fiat   | Já está em fiat           | Pode exigir resgate ou venda        |

A grande vantagem é que a transferência de uma stablecoin não precisa acompanhar os horários de funcionamento dos sistemas bancários tradicionais.

Mas o mint, o resgate e a disponibilização de dinheiro fiduciário podem continuar dependendo desses horários.

**A blockchain resolve parte do problema de movimentação internacional de liquidez, não todo o problema.**

## **9. Prefunding, collateral e margin**

Esses três conceitos frequentemente aparecem juntos, mas possuem finalidades diferentes.

**Prefunding**

Recursos antecipados para realizar pagamentos.

Financia a obrigação.

**Collateral**

Ativos vinculados como garantia.

Protege o credor.

**Margin**

Garantia associada a posições financeiras.

Cobre exposições.

Imagine que uma fintech mantenha US$ 10 milhões em uma conta de settlement, US$ 3 milhões como garantia do programa Mastercard e US$ 2 milhões como margem para posições de hedge.

São US$ 15 milhões alocados em infraestrutura financeira.

Entretanto, apenas os recursos elegíveis para determinado pagamento podem ser utilizados para aquela finalidade.

### **Haircut de collateral**

Uma contraparte pode aceitar stablecoins como garantia, mas atribuir a elas um valor inferior ao nominal para fins de cobertura de risco.

Exposição a garantir

**US$ 10 mi**

Haircut da garantia

**36%**

Valor nominal de collateral necessário

**US$ 15.63 mi**

Capital adicional imobilizado pelo haircut

**US$ 5.63 mi**

Modelo hipotético, sem requisitos adicionais de margem ou concentração.

O haircut reduz o valor reconhecido da garantia para proteger a contraparte contra oscilações de preço, risco de liquidez e dificuldades de execução.

## **10. Asset-Liability Management (ALM)**

Aqui entramos em um conceito clássico de tesouraria bancária.

**ALM é a gestão dos descasamentos entre ativos e passivos.**

Esses descasamentos podem ocorrer em moeda, prazo, liquidez, jurisdição e entidade jurídica.

Imagine o seguinte balanço simplificado de uma fintech:

**Ativos**

US$ 100 milhões

80 mi

Stablecoins

10 mi · Caixa

10 mi · Recebíveis

**Passivos + PL**

US$ 100 milhões

80 mi

Saldos dos clientes

10 mi · Settlement

10 mi · PL

Representação contábil ilustrativa. O reconhecimento de ativos custodiados no balanço depende da natureza jurídica e das normas contábeis aplicáveis.

Essa empresa apresenta patrimônio líquido positivo de US$ 10 milhões.

Mas suponha que os US$ 10 milhões em obrigações de settlement vençam hoje e que os US$ 10 milhões em caixa estejam bloqueados como garantia.

A empresa pode ser solvente e não conseguir honrar suas obrigações imediatamente.

O ALM procura evitar justamente esse tipo de descasamento.

## **11. Liquidity ladder: quando o dinheiro entra e sai?**

Uma tesouraria não analisa apenas o saldo atual. Ela projeta os fluxos futuros.

| Horizonte | Entradas previstas | Saídas previstas | Fluxo líquido |
| --------- | ------------------ | ---------------- | ------------- |
| Hoje      | US$ 3 mi           | US$ 5 mi         | −US$ 2 mi     |
| Amanhã    | US$ 4 mi           | US$ 5 mi         | −US$ 1 mi     |
| D+2       | US$ 6 mi           | US$ 4 mi         | +US$ 2 mi     |
| D+3       | US$ 5 mi           | US$ 3 mi         | +US$ 2 mi     |
| D+4       | US$ 4 mi           | US$ 3 mi         | +US$ 1 mi     |

Apesar de apresentar fluxo acumulado positivo ao final do período, a empresa precisa sobreviver aos primeiros dias.

### **Simulador de liquidity ladder**

Caixa inicial disponível

**US$ 4 mi**

Multiplicador de estresse das saídas

**1.00x**

Buffer mínimo de liquidez

**US$ 1 mi**

Caixa projetado

Buffer mínimo

Menor saldo projetado

**US$ 1.00 mi**

Funding adicional necessário

**US$ 0.00 mi**

Uma tesouraria sofisticada mantém uma liquidity ladder separada por moeda, entidade jurídica, custodiante e infraestrutura de settlement.

O caixa consolidado do grupo é apenas uma das visões necessárias.

## **12. Reconciliação: como garantir que tudo fecha?**

Imagine a quantidade de sistemas independentes envolvidos em uma operação como a do ARQ.

**Ledger ARQ**

Saldos dos clientes

**Blockchain**

Tokens efetivamente existentes

**Custodiante**

Posições e movimentações

**Atlas / Woovi**

Pagamentos Pix

**Bridge**

Mint e redeem

**Avenia / LPs**

Execuções financeiras

**Mastercard / Processor**

Eventos e clearing

**Settlement banks**

Extratos fiduciários

**Reconciliation Engine**

Conciliação de saldos, posições, operações e obrigações

**Matched**

Registros conciliados

**Breaks**

Divergências investigadas

Existem pelo menos quatro tipos fundamentais de reconciliação.

| Tipo                      | Pergunta respondida                                          |
| ------------------------- | ------------------------------------------------------------ |
| Trade reconciliation      | Todas as negociações foram registradas corretamente?         |
| Cash reconciliation       | O saldo contábil corresponde ao extrato bancário?            |
| Position reconciliation   | As posições registradas correspondem aos ativos custodiados? |
| Settlement reconciliation | Todas as obrigações foram efetivamente liquidadas?           |

Em uma infraestrutura institucional, a reconciliação é uma camada de controle independente da execução.

Não basta que o execution engine informe que uma operação foi concluída. É necessário confrontar essa informação com evidências externas.

## **13. Double-entry ledger: a base contábil**

Imagine que um cliente deposite R$ 5.000 em uma conta de pagamento e, posteriormente, utilize esse saldo para comprar 1.000 USDs.

Em um modelo contábil simplificado de uma instituição que reconhece os recursos e as obrigações em seu balanço:

**Evento 1 — Recebimento do Pix**

| Conta contábil             | Débito | Crédito |
| -------------------------- | ------ | ------- |
| Caixa BRL (ativo)          | 5.000  | —       |
| Saldo do cliente (passivo) | —      | 5.000   |

**Evento 2 — Aquisição dos USDs**

| Conta contábil | Débito | Crédito |
| --- | --- | --- |
| Stablecoins (ativo) | 5.000 | —     |
| Caixa BRL (ativo)   | —     | 5.000 |

**Evento 3 — Conversão do saldo do cliente**

| Conta contábil | Débito | Crédito |
| --- | --- | --- |
| Passivo do cliente em BRL  | 5.000 | —     |
| Passivo do cliente em USDs | —     | 5.000 |

Valores em BRL equivalente. Exemplo sem spreads, impostos ou tarifas, tratando a operação como realizada em uma única entidade para fins didáticos.

O resultado econômico é:

| Posição           | Antes    | Depois |
| ----------------- | -------- | ------ |
| Caixa BRL         | R$ 5.000 | R$ 0   |
| Ativo em USDs     | 0        | 1.000  |
| Obrigação em BRL  | R$ 5.000 | R$ 0   |
| Obrigação em USDs | 0        | 1.000  |

A instituição permanece economicamente casada em relação ao cliente.

Na arquitetura real do ARQ, esses lançamentos podem estar distribuídos entre a IP, a PSAV e outras contrapartes, exigindo contas intercompany e tratamento contábil específico.

Além disso, ativos mantidos em mera custódia podem exigir tratamento fora do balanço patrimonial.

## **14. Como a tesouraria otimiza o capital?**

Uma tesouraria pode manter recursos suficientes para suportar o pico de todas as operações individualmente.

Isso seria conservador, mas potencialmente muito caro.

A alternativa é otimizar a alocação utilizando previsibilidade de fluxo, netting, linhas de crédito, rebalanceamento e buffers dinâmicos.

### **Simulador de eficiência de capital**

Capital operacional originalmente alocado

**US$ 30 mi**

Redução hipotética da necessidade de capital

**40%**

Custo de oportunidade anual

**5.00%**

Capital antes da otimização

US$ 30 mi

Capital depois da otimização

US$ 18.0 mi

Capital liberado

**US$ 12.0 mi**

Benefício econômico anual

**US$ 600.000**

Otimização hipotética, não uma estimativa de capital regulatório. Reduzir buffers também pode aumentar o risco de liquidez.

Essa é uma das teses econômicas mais relevantes da utilização institucional de stablecoins.

Seu benefício não está necessariamente em oferecer uma cotação cambial melhor. Pode estar em reduzir o capital imobilizado na infraestrutura financeira internacional.

## **15. O que acontece em um cenário de estresse?**

Imagine uma sexta-feira à noite em que ocorrem simultaneamente:

- Aumento expressivo dos saques dos clientes;
- Crescimento das compras internacionais;
- Depeg de uma stablecoin;
- Chamadas de margem dos hedges;
- Indisponibilidade temporária de resgates fiduciários.

### **Stress test de tesouraria**

Valores em US$ milhões · Horizonte imediato

Caixa livre disponível

**20 mi**

Linha de crédito utilizável

**0 mi**

Saques fiduciários a financiar

**5 mi**

Settlement dos cartões

**4 mi**

Margin calls

**2 mi**

Outras obrigações extraordinárias

**3 mi**

Recursos disponíveis

**US$ 20 mi**

Obrigações exigíveis

**US$ 14 mi**

Liquidez remanescente

## **US$ 6.0 mi**

Índice de cobertura imediata

**142.9%**

Pressupõe recursos fungíveis e legalmente disponíveis para essas obrigações. Uma análise real precisaria separar entidades, moedas, recursos de clientes e garantias.

Uma característica importante das crises financeiras é que riscos aparentemente independentes podem se materializar simultaneamente.

O hedge que protege a empresa contra perdas econômicas pode exigir chamadas de margem justamente quando ela mais precisa de caixa.

É por isso que **market risk management e liquidity risk management precisam estar integrados, mas não podem ser confundidos.**

## **16. O que acontece se uma das entidades falir?**

Esta é a conexão entre tesouraria, custódia e arquitetura jurídica.

| Entidade insolvente | Potencial consequência                                          |
| ------------------- | --------------------------------------------------------------- |
| Bridge              | Dificuldade de resgate ou disputa sobre as reservas             |
| ARQ PSAV            | Disputa sobre titularidade e restituição dos ativos custodiados |
| Atlas IP            | Indisponibilidade de pagamentos e recuperação dos saldos        |
| Avenia              | Operações pendentes, recebíveis e recursos em trânsito          |
| Woovi               | Interrupção de pagamentos e eventual exposição financeira       |
| DA Global           | Exposição OTC, inventário e recebíveis intercompany             |
| Pier 5              | Interrupção do programa de cartões e obrigações contratuais     |
| Custodiante         | Dificuldade de acesso ou recuperação dos ativos                 |
| Settlement bank     | Indisponibilidade de recursos fiduciários                       |

A pergunta correta não é simplesmente se o grupo ARQ possui dinheiro suficiente.

É necessário determinar:

**Quem é o proprietário do ativo, quem é o devedor da obrigação, qual é o credor e qual legislação disciplina a recuperação dos recursos?**

Uma estrutura com múltiplas entidades pode limitar a propagação de determinados riscos, mas também pode criar dependências operacionais e dificuldades de recuperação transfronteiriça.

## **17. Arquitetura consolidada da tesouraria**

Agora conseguimos conectar todas as etapas anteriores.

**Fluxos de entrada**

Pix · On-ramp · Depósitos

**Fluxos de saída**

Off-ramp · Cartões · Saques

**Ledger & Position Manager**

Ativos, passivos, reservas e posições por entidade

**Treasury Engine**

Orquestração central de liquidez e capital

Cash forecasting

Liquidity ladder

ALM

Collateral management

Intercompany funding

Rebalancing

Counterparty limits

Stress testing

**Bancos / IPs**

BRL e USD

**Custodiantes**

Wallets e ativos virtuais

**Bridge**

Mint e redeem

**Avenia / LPs**

Liquidez e execução

**Hedge venues**

Derivativos e margem

**Card settlement**

Obrigações do emissor

**Independent Reconciliation & Risk Control**

Validação externa, auditoria e controles financeiros

Arquitetura tecnológica de referência, não um diagrama interno confirmado do ARQ.

Sob a perspectiva de engenharia, o Treasury Engine funciona como um orquestrador de recursos distribuídos, sujeito a restrições financeiras, jurídicas e temporais.

Uma formulação sofisticada desse problema poderia utilizar otimização matemática para minimizar:

$$
C_{capital}+C_{funding}+C_{transferência}+C_{execução}
$$

Sujeito a restrições de liquidez mínima, limites de contraparte, segregação patrimonial, garantias, horários operacionais e permissões regulatórias.

Não é simplesmente um algoritmo que movimenta dinheiro de onde sobra para onde falta. Ele precisa saber quais movimentações são efetivamente permitidas.

## **18. Teste de conhecimento**

**1. Uma fintech possui US$ 100 milhões em ativos de clientes. Ela pode utilizar livremente esses recursos para financiar despesas próprias?**

Sim

Não

Correto

Ativos de clientes não são capital próprio livremente disponível. Sua utilização depende da natureza jurídica e das autorizações aplicáveis.

**2. Uma wallet omnibus é necessariamente incompatível com segregação patrimonial?**

Sim

Não

Correto

A segregação jurídica e contábil pode existir mesmo em uma carteira coletiva.

**3. A Bridge comprova reservas equivalentes a 100% dos USDs emitidos. Isso comprova a solvência do ARQ?**

Sim

Não

Correto

A cobertura das reservas do emissor é independente da cobertura da custódia e da solvência dos intermediários.

**4. Uma empresa possui patrimônio líquido positivo, mas não consegue liquidar uma obrigação que vence hoje. Qual é o problema imediato?**

Necessariamente insolvência patrimonial

Liquidez

Necessariamente depeg

Correto

A empresa pode possuir ativos suficientes, mas não conseguir disponibilizá-los no prazo necessário.

**5. Uma dívida intercompany é eliminada no balanço consolidado. Ela deixa de existir juridicamente entre as duas empresas?**

Sim

Não

Correto

A eliminação contábil consolidada não extingue a obrigação jurídica individual.

**6. Para garantir US$ 9 milhões de exposição com um haircut de 10%, quanto collateral nominal é necessário?**

US$ 9 milhões

US$ 9,9 milhões

US$ 10 milhões

Correto

O cálculo é 9 dividido por 0,90, resultando em US$ 10 milhões.

**7. Uma transferência internacional de stablecoins pode ocorrer 24/7. Isso garante que seu resgate em dólares bancários também esteja disponível 24/7?**

Sim

Não

Correto

O resgate pode depender de instituições bancárias, horários, compliance e liquidez fiduciária.

**8. Qual é a função da liquidity ladder?**

Projetar entradas, saídas e necessidades de funding ao longo do tempo

Determinar exclusivamente o fair value do USDC

Calcular o interchange do cartão

Correto

A liquidity ladder identifica descasamentos temporais e potenciais déficits de liquidez.

**9. Uma posição derivativa protege o inventário contra oscilações cambiais. Ela ainda pode gerar problemas de liquidez?**

Sim, por exemplo através de margin calls

Não, porque o hedge elimina todos os riscos

Correto

A proteção econômica não elimina a necessidade de disponibilizar recursos para chamadas de margem.

**10. Qual é a principal função de uma tesouraria institucional global?**

Maximizar o saldo consolidado em stablecoins

Garantir recursos disponíveis na entidade, moeda, local e momento corretos

Manter todos os recursos em uma única wallet

Correto

A gestão eficiente precisa considerar disponibilidade operacional, financeira e jurídica.

## **Resultado: 10/10**

## **TL;DR — O que você precisa memorizar**

| Conceito              | Definição                                                     |
| --------------------- | ------------------------------------------------------------- |
| Treasury              | Gestão de liquidez, funding e capital                         |
| Omnibus wallet        | Carteira coletiva com individualização das posições           |
| Segregation           | Separação patrimonial e operacional dos recursos              |
| Client assets         | Ativos pertencentes aos clientes                              |
| Proprietary inventory | Inventário pertencente à instituição                          |
| Prefunding            | Recursos antecipados para pagamentos                          |
| Collateral            | Ativos vinculados como garantia                               |
| Haircut               | Desconto aplicado ao valor reconhecido da garantia            |
| Margin call           | Exigência adicional de recursos para cobertura de exposição   |
| Intercompany          | Relações financeiras entre empresas do mesmo grupo            |
| Cash pooling          | Gestão centralizada de recursos financeiros                   |
| ALM                   | Gestão dos descasamentos entre ativos e passivos              |
| Liquidity ladder      | Projeção temporal de disponibilidade financeira               |
| Double-entry ledger   | Contabilidade por partidas dobradas                           |
| Reconciliation        | Confronto dos registros internos com evidências independentes |
| Capital efficiency    | Redução dos recursos necessários para sustentar a operação    |
| Stress testing        | Avaliação da capacidade de sobreviver a cenários adversos     |

A frase mais importante desta etapa é:

**Uma tesouraria global não gerencia simplesmente dinheiro. Ela gerencia direitos, obrigações e disponibilidade de ativos distribuídos entre diferentes pessoas jurídicas, moedas, jurisdições e infraestruturas de liquidação.**

Até aqui, estudamos predominantemente **como a operação funciona**. Nas próximas quatro etapas, estudaremos **por que ela está juridicamente estruturada dessa maneira, quais são suas permissões e quais são seus riscos regulatórios**.

Próxima etapa · 7/10

**Arquitetura societária e jurisdições**

Por que Brasil, México, Gibraltar e Estados Unidos? Por que separar IP, PSAV, mesa OTC, emissor de stablecoin e programa de cartões? Vamos analisar a finalidade econômica e jurídica de cada entidade, a separação de responsabilidades, o ring-fencing de riscos e a lógica da estrutura societária do ARQ.

Avançar

---

## Apêndice editorial — Reconstrução dos elementos interativos

Os diagramas e fórmulas abaixo são reconstruções didáticas a partir do texto recebido, não reproduções do código original dos widgets. Os valores exibidos na aula foram mantidos.

### Custódia (seção 3)

```mermaid
flowchart LR
 A[Cliente A: 1000] --> WA[Wallet A]
 B[Cliente B: 2000] --> WB[Wallet B]
 C[Cliente C: 3000] --> WC[Wallet C]
 L[Ledger: A 1000, B 2000, C 3000] --> O[Omnibus: 6000 USDs]
```

### Rotas internacionais (seção 8)

```mermaid
flowchart LR
 A[Banco de origem] --> B[Banco correspondente] --> C[Banco de destino]
 D[Wallet de origem] --> E[Blockchain] --> F[Wallet de destino]
```

### Reconciliação (seção 12)

```mermaid
flowchart TD
 A[Ledger ARQ] --> R[Reconciliation Engine]
 B[Blockchain] --> R
 C[Custodiante] --> R
 D[Atlas / Woovi] --> R
 E[Bridge] --> R
 F[Avenia / LPs] --> R
 G[Mastercard / Processor] --> R
 H[Settlement banks] --> R
 R --> M[Matched]
 R --> N[Breaks]
```

### Arquitetura de tesouraria (seção 17)

```mermaid
flowchart TD
 I[Fluxos de entrada] --> L[Ledger & Position Manager]
 O[Fluxos de saída] --> L
 L --> T[Treasury Engine]
 T --> B[Bancos / IPs]
 T --> C[Custodiantes]
 T --> D[Bridge]
 T --> E[Avenia / LPs]
 T --> F[Hedge venues]
 T --> G[Card settlement]
 B & C & D & E & F & G --> R[Independent Reconciliation & Risk Control]
 R -.-> L
```

### Fórmulas dos cinco simuladores

| Simulador | Fórmula reconstruída | Resultado exibido |
| --- | --- | --- |
| Cobertura financeira | 100 × ativos elegíveis / obrigações correspondentes, por nível | 110%, 107%, 102% |
| Haircut | collateral = exposição / (1 − haircut); adicional = collateral − exposição | 10 / 0,64 = 15,625 mi; adicional 5,625 mi |
| Liquidity ladder | caixa(t) = caixa(t−1) + entradas(t) − multiplicador × saídas(t); funding = max(0, buffer − menor caixa) | trajetória 4 → 2 → 1 → 3 → 5 → 6 mi; funding 0 |
| Eficiência de capital | capital liberado = capital inicial × redução; benefício = capital liberado × custo de oportunidade | 12 mi; 600 mil/ano |
| Stress test | recursos = caixa + crédito; obrigações = soma das saídas; remanescente = recursos − obrigações; cobertura = 100 × recursos / obrigações | 20 mi − 14 mi = 6 mi; 142,9% |

Os intervalos e passos dos controles originais não estavam disponíveis.

### Gabarito do teste

1. Não.
2. Não.
3. Não.
4. Liquidez.
5. Não.
6. US$ 10 milhões.
7. Não.
8. Projetar entradas, saídas e necessidades de funding ao longo do tempo.
9. Sim, por exemplo através de margin calls.
10. Garantir recursos disponíveis na entidade, moeda, local e momento corretos.
