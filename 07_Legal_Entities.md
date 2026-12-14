# ARQ Education — Etapa 7/10
Progresso do programa
70%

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

# Arquitetura societária e jurisdições
**Objetivo:** entender por que uma fintech como o ARQ precisa de diferentes pessoas jurídicas em diferentes países, quais atividades cada uma desempenha e quais vantagens econômicas, jurídicas e regulatórias essa arquitetura proporciona.

Nas seis primeiras etapas, estudamos a engenharia financeira da operação. Agora começaremos a estudar sua engenharia jurídica.

Esta etapa utiliza as entidades identificadas na nossa investigação anterior. As motivações estratégicas e relações financeiras não documentadas serão tratadas como hipóteses, não como fatos confirmados.
## 1. O problema fundamental
Imagine que você queira criar uma empresa que ofereça simultaneamente:
- Contas de pagamento em reais e Pix.
- Compra e venda de stablecoins.
- Custódia de ativos virtuais.
- Trading OTC institucional.
- Cartões internacionais.
- Investimentos no exterior.
- Transferências internacionais.
Do ponto de vista tecnológico, tudo isso pode estar integrado em um único aplicativo.

Do ponto de vista jurídico, são atividades distintas, potencialmente sujeitas a diferentes licenças, reguladores, exigências de capital e regimes tributários.
ARQ
Uma marca · Um aplicativo · Uma experiência
Camada jurídica subjacente
Instituição de pagamento
Brasil

Prestadora de ativos virtuais
Brasil

Mesa OTC / DLT
Gibraltar

Programa de cartões
México

Emissor de stablecoin
Estados Unidos

Distribuição de investimentos
Brasil

O aplicativo é uma interface comercial unificada sobre uma infraestrutura jurídica fragmentada.

Essa fragmentação não é exclusiva das fintechs. É também uma característica dos grandes conglomerados financeiros tradicionais.
## 2. Marca, grupo econômico e pessoa jurídica
Precisamos distinguir quatro conceitos.

| Conceito | Significado |
| --- | --- |
| Marca | Identidade comercial apresentada ao cliente |
| Grupo econômico | Conjunto de empresas relacionadas por controle ou participação |
| Pessoa jurídica | Entidade titular de direitos e obrigações |
| Licença regulatória | Permissão concedida a determinada entidade para exercer atividades específicas |

Uma licença pertence à pessoa jurídica autorizada, dentro de determinado escopo. Ela não pertence genericamente à marca.

Uma empresa do grupo possuir autorização para operar pagamentos não significa que todas as demais possam exercer essa atividade.
### Analogia com o mercado financeiro tradicional
Pense na estrutura de um conglomerado como o Itaú.

| Entidade funcional | Atividade |
| --- | --- |
| Banco | Depósitos, crédito e operações bancárias |
| Corretora | Intermediação de valores mobiliários |
| Asset management | Gestão de recursos de terceiros |
| Veículo offshore | Operações em determinada jurisdição |
| Instituição de pagamento | Serviços de pagamento |

O cliente pode enxergar uma única marca, mas cada operação pode ser contratada com uma entidade diferente.

O ARQ segue uma lógica funcional semelhante, embora com uma infraestrutura baseada em ativos virtuais.
## 3. Anatomia jurídica do ecossistema ARQ
ARQ / DolarApp
Marca e ecossistema comercial

Entidades associadas à operação ARQ

🇧🇷
Atlas Brasil ARQ IP
Pagamentos domésticos e BRL

🇧🇷
D.A. PSAV
Serviços de ativos virtuais

🇬🇮
DA Global Limited
OTC e serviços DLT

🇲🇽
Pier 5 S.A. de C.V.
Estrutura contratual do cartão global

Contrapartes e infraestrutura externa

🇧🇷
Avenia
Ramp e liquidez

🇧🇷
Woovi
Infraestrutura Pix

🇺🇸
Bridge / Stripe
Emissão de USDs

🇺🇸
Mastercard
Arranjo de cartões

🇺🇸
Bancos e custodiantes
Infraestrutura financeira

🇧🇷
Oslo Capital DTVM
Distribuição de investimentos

Mapa funcional, não organograma de participações societárias. Não representa relações de controle acionário verificadas.
A primeira distinção importante é que nem toda empresa envolvida no produto ARQ pertence ao grupo ARQ.

Bridge, Mastercard e Avenia são contrapartes externas. Seus patrimônios, licenças e responsabilidades não se confundem com os do ARQ.
## 4. Por que o Brasil precisa de duas entidades?
🇧🇷
Infraestrutura brasileira

Atlas Brasil ARQ IP
Instituição de pagamento
Contas de pagamento

Pix e BRL

Instrumentos de pagamento

Regulador principal: Banco Central

D.A. PSAV
Prestadora de serviços de ativos virtuais
Intermediação cripto

Compra e venda

Serviços relacionados à custódia

Regulador principal: Banco Central

Atlas Brasil ARQ Instituição de Pagamento Ltda.
CNPJ: 27.126.513/0001-08.

Sua função é fornecer a infraestrutura regulada relacionada ao sistema brasileiro de pagamentos.
D.A. Sociedade Prestadora de Serviços de Ativos Virtuais Ltda.
CNPJ: 61.469.681/0001-26.

Sua função declarada é a prestação de serviços relacionados aos ativos virtuais, incluindo a intermediação de operações.

A autorização definitiva e o escopo cambial específico da PSAV não foram individualmente confirmados na nossa investigação.
### Por que separar?
Porque receber reais em uma conta de pagamento e intermediar a aquisição de uma stablecoin são atividades juridicamente diferentes.

| Dimensão | IP | PSAV |
| --- | --- | --- |
| Ativo principal | Moeda fiduciária | Ativos virtuais |
| Infraestrutura | Sistema de pagamentos | Custódia, trading e blockchain |
| Risco predominante | Pagamentos, fraude e liquidez | Custódia, mercado e contraparte |
| Regime regulatório | Instituições de pagamento | Prestadores de ativos virtuais |
| Autorização cambial | Não automática | Não automática |

A separação pode facilitar a organização das responsabilidades e o atendimento aos requisitos regulatórios de cada atividade.

Não significa que seja universalmente obrigatório constituir duas empresas distintas para exercer essas atividades.
## 5. Por que Gibraltar?

DA Global Limited
🇬🇮 Gibraltar — Entidade registrada sob o número 124969, com permissões relacionadas a serviços DLT perante a Gibraltar Financial Services Commission (GFSC).

Gibraltar é uma jurisdição que desenvolveu relativamente cedo um regime regulatório específico para empresas que utilizam distributed ledger technology.

DLT significa Distributed Ledger Technology, categoria tecnológica que inclui blockchains.

Uma entidade como a DA Global pode desempenhar funções relacionadas a negociação OTC, custódia e serviços de ativos virtuais, dentro do escopo de suas permissões.
### A distinção entre principal e agent
Nos termos analisados anteriormente, a DA Global declara atuar como principal em suas negociações.

Isso é economicamente relevante.
Agency model
Cliente
Intermediário
Liquidity provider
O intermediário executa em nome do cliente.

Principal model
Cliente
Dealer / OTC desk
Mercado de hedge
O dealer é contraparte direta da negociação.

| Característica | Agent | Principal |
| --- | --- | --- |
| Contraparte do cliente | Terceiro | Própria instituição |
| Receita típica | Comissão | Spread |
| Inventário próprio | Não necessariamente | Possível |
| Risco de mercado | Geralmente menor | Potencialmente maior |
| Hedge | Não necessariamente | Frequentemente necessário |
| Conflitos de interesse | Seleção de execução | Precificação e inventário |

É uma distinção familiar para quem trabalha em uma mesa de trading institucional.
### Possíveis razões estratégicas para Gibraltar
- Regime regulatório especializado em ativos virtuais.
- Segurança jurídica para atividades OTC.
- Centralização de inventário e relacionamentos institucionais.
- Atendimento internacional, onde permitido.
- Potencial eficiência societária e tributária.
Essas são vantagens potenciais da estrutura. Não temos evidência suficiente para determinar qual delas motivou efetivamente a escolha do ARQ.

Uma licença em Gibraltar também não funciona como passaporte regulatório universal para atender clientes brasileiros.
## 6. Por que o México?

Pier 5 S.A. de C.V.
🇲🇽 México · RFC DME210525LC7 — Entidade identificada nos termos contratuais do cartão global do ARQ.

S.A. de C.V. significa Sociedad Anónima de Capital Variable, uma forma societária mexicana.

É uma forma de constituição empresarial, não uma licença financeira.

A utilização de uma entidade mexicana para estruturar um programa internacional de cartões pode permitir centralizar contratos, infraestrutura de emissão e relacionamentos com parceiros financeiros.
🇧🇷 Brasil
Clientes

🇦🇷 Argentina
Clientes

🇲🇽 México
Clientes

Pier 5
Camada contratual do programa global

Issuer / BIN Sponsor / Processor
Contrapartes operacionais não identificadas integralmente

Mastercard
Aceitação internacional

Em vez de replicar toda a infraestrutura de emissão de cartões em cada país, uma fintech pode procurar centralizar um programa internacional, respeitando as regras de cada mercado atendido.
### Potenciais vantagens

| Dimensão | Benefício potencial |
| --- | --- |
| Escala | Compartilhamento da infraestrutura |
| Tecnologia | Menor duplicação de integrações |
| Negociação | Maior volume agregado perante parceiros |
| Tesouraria | Centralização de determinados fluxos |
| Comercial | Produto internacional relativamente uniforme |

Entretanto, existem questões regulatórias importantes: oferta transfronteiriça, identificação do emissor formal, proteção do consumidor, tributação e enquadramento cambial.

Emitir ou contratar um cartão no exterior não torna automaticamente sua utilização por residentes brasileiros imune à legislação brasileira.
## 7. Por que os Estados Unidos?

Bridge Building Inc.
🇺🇸 Estados Unidos · Grupo Stripe — Infraestrutura de emissão e resgate da stablecoin USDs utilizada pelo ARQ.

A Bridge permite que o ARQ utilize uma stablecoin dedicada sem necessariamente constituir sua própria infraestrutura regulada de emissão monetária digital.
ARQ
Distribuição, experiência do cliente e serviços financeiros
Emissão, resgate e integração
Bridge
Stablecoin issuance infrastructure

Bancos
Reservas em dinheiro

Treasuries
Reservas em títulos públicos

Na investigação anterior, também identificamos instituições associadas à infraestrutura de reservas e assurance, como Lead Bank, BNY Mellon, BlackRock e BPM.

A divisão exata das responsabilidades contratuais entre essas instituições não foi integralmente verificada.
### Build versus buy
O ARQ poderia, conceitualmente, desenvolver sua própria estrutura de emissão ou contratar uma infraestrutura especializada.

| Dimensão | Emissão própria | Bridge |
| --- | --- | --- |
| Desenvolvimento | Interno | Terceirizado |
| Licenciamento | Responsabilidade própria | Principalmente do emissor contratado |
| Gestão das reservas | Própria | Estrutura contratada |
| Controle econômico | Potencialmente maior | Compartilhado contratualmente |
| Time to market | Maior | Potencialmente menor |
| Risco de contraparte externa | Menor nessa camada | Maior |
| Complexidade operacional | Muito alta | Parcialmente terceirizada |

Terceirizar a emissão não elimina as responsabilidades regulatórias do ARQ como distribuidor, intermediário ou custodiante.
## 8. Avenia e Woovi: integração vertical
A arquitetura da Avenia também merece atenção.
Avenia Participações
Estrutura societária de participação

Avenia PSAV
Liquidez, conversão e ativos virtuais

Woovi IP
Infraestrutura de pagamentos

Controle indireto proposto

O comunicado BCB 46.390 identificou uma proposta de controle indireto da Woovi pela Avenia Participações. A conclusão da operação não foi confirmada.
A integração dessas duas atividades pode permitir que a Avenia controle uma parcela maior da cadeia de valor.

Antes, uma empresa de on-ramp pode depender de uma instituição de pagamento externa para receber reais. Com uma IP integrada ao grupo, pode potencialmente internalizar parte dessa infraestrutura.

| Camada | Função |
| --- | --- |
| IP | Receber e enviar moeda fiduciária |
| PSAV | Intermediar e executar operações com ativos virtuais |
| Liquidity desk | Precificar, executar e rebalancear |
| Blockchain infrastructure | Transferir ativos digitais |

Essa é uma tendência importante: empresas cripto estão incorporando infraestrutura financeira tradicional, enquanto instituições tradicionais estão incorporando infraestrutura cripto.
## 9. Holding, subsidiária e filial
Agora precisamos compreender como as empresas podem se relacionar societariamente.
Acionistas / Investidores

Holding
Detém participações societárias

Subsidiária A
Operação própria

Subsidiária B
Operação própria

Subsidiária C
Operação própria

Estrutura societária genérica, não representação do controle acionário efetivo do ARQ.

| Conceito | Definição |
| --- | --- |
| Holding | Empresa que detém participações em outras empresas |
| Subsidiary | Pessoa jurídica controlada por outra empresa |
| Branch | Filial ou estabelecimento da mesma pessoa jurídica |
| Affiliate | Empresa relacionada societariamente |
| UBO | Beneficiário final da estrutura de propriedade |
| SPV | Veículo constituído para uma finalidade específica |
| Operating company | Empresa que efetivamente exerce a atividade operacional |

A diferença mais importante é entre uma subsidiária e uma filial.

Uma subsidiária normalmente possui personalidade jurídica e patrimônio próprios. Uma filial, em regra, integra a mesma pessoa jurídica da matriz.

Essa escolha afeta responsabilidade, insolvência, tributação e supervisão regulatória.

Na investigação anterior, identificamos a Atlas Brasil Holding Financeira Ltda., mas não reconstruímos integralmente a cadeia de controle e beneficiários finais do grupo ARQ.
## 10. Ring-fencing: isolamento de riscos
Ring-fencing é a criação de barreiras jurídicas, financeiras ou operacionais para limitar a propagação de riscos entre atividades.

Imagine duas arquiteturas alternativas.
### Simulador de isolamento patrimonial

Empresa única | Empresas separadas

Perda na mesa de trading
US$ 0 mi

Garantia concedida pela IP à mesa
US$ 0 mi

Pagamentos

Capital: US$ 10 mi

Capital remanescente: US$ 10 mi
Trading

Capital: US$ 5 mi

Capital remanescente: US$ 5 mi
Cartões

Capital: US$ 5 mi

Capital remanescente: US$ 5 mi

Capital preservado

Perdas absorvidas

Exposição das outras atividades à perda de trading: US$ 0 mi
Modelo simplificado. Pressupõe responsabilidade limitada e ausência de outras exposições intercompany, salvo a garantia selecionada. Não representa uma ordem legal de absorção de perdas.
Em uma estrutura segregada, uma perda na mesa OTC não deveria automaticamente consumir o patrimônio de uma instituição de pagamento juridicamente independente.

Entretanto, o isolamento pode ser comprometido por garantias cruzadas, empréstimos intercompany, confusão patrimonial, dependências operacionais e determinadas hipóteses legais de responsabilização.

Separar CNPJs não é suficiente para separar riscos.
## 11. Bankruptcy remoteness
Esse conceito é especialmente relevante para stablecoins e custódia.

Bankruptcy remoteness é a estruturação de ativos ou veículos para reduzir sua exposição à insolvência de outras entidades.

Imagine US$ 100 milhões em ativos de clientes e US$ 10 milhões em patrimônio próprio da fintech.
Sem proteção patrimonial adequada
US$ 100 mi

Ativos de clientes

US$ 10 mi próprios

Possibilidade de disputa entre clientes e demais credores.

Com proteção patrimonial adequada
US$ 100 mi

Ativos segregados

US$ 10 mi próprios

Maior proteção potencial contra credores da fintech.

A proteção efetiva depende de titularidade, contratos, legislação aplicável, estrutura de custódia e tratamento em processos de insolvência.

No caso do ARQ, precisamos avaliar essa proteção em pelo menos três níveis:

| Nível | Questão jurídica |
| --- | --- |
| Bridge | As reservas estão protegidas dos credores do emissor? |
| Custodiante | Os USDs estão protegidos dos credores do custodiante? |
| ARQ | Os clientes possuem direitos oponíveis aos credores da fintech? |

Uma estrutura pode ser robusta no primeiro nível e apresentar fragilidades nos demais.
## 12. Regulação por atividade versus regulação por entidade
Existem duas perspectivas complementares para analisar uma instituição financeira.

Entity-based regulation: quais regras se aplicam à pessoa jurídica em razão de sua natureza e autorização?

Activity-based regulation: quais regras se aplicam em razão da atividade efetivamente exercida?

| Atividade | Possível perímetro regulatório |
| --- | --- |
| Receber BRL | Pagamentos ou atividade bancária |
| Comprar e vender stablecoins | Ativos virtuais e, conforme a operação, câmbio |
| Custodiar tokens | Custódia de ativos virtuais |
| Emitir stablecoins | Regime de emissão aplicável |
| Emitir cartões | Pagamentos e eventualmente crédito |
| Transferir valor internacionalmente | Câmbio e pagamentos transfronteiriços |
| Distribuir investimentos | Mercado de capitais |
| Operar derivativos | Regulação financeira e de derivativos |

Uma mesma operação comercial pode acionar simultaneamente diferentes perímetros regulatórios.

Por exemplo, uma transferência internacional utilizando stablecoins pode envolver regras de ativos virtuais, câmbio, prevenção à lavagem de dinheiro e proteção do consumidor.

A tecnologia utilizada não determina sozinha a classificação jurídica.
## 13. Regulatory arbitrage: por que distribuir atividades entre países?
Arbitragem regulatória é a organização de atividades de modo a aproveitar diferenças entre regimes jurídicos e regulatórios.

É conceitualmente semelhante à arbitragem financeira, mas o diferencial explorado não é necessariamente um preço de mercado.

Pode ser uma diferença de custo regulatório, tributação, capital exigido, permissões operacionais ou velocidade de licenciamento.
🇧🇷
Brasil
Originação de clientes, Pix, pagamentos e intermediação local

🇬🇮
Gibraltar
Infraestrutura especializada em DLT e OTC

🇲🇽
México
Estrutura contratual do programa internacional de cartões

🇺🇸
Estados Unidos
Emissão de stablecoins e infraestrutura de reservas em USD

Interpretação funcional da arquitetura identificada, não comprovação de intenção de arbitragem regulatória.
Existem três situações que não devem ser confundidas.

| Estratégia | Característica |
| --- | --- |
| Especialização jurisdicional | Escolher uma jurisdição adequada à atividade |
| Arbitragem regulatória lícita | Aproveitar diferenças regulatórias respeitando as normas aplicáveis |
| Evasão regulatória | Utilizar estruturas para contornar ilegalmente obrigações aplicáveis |

A existência de uma empresa offshore não constitui, por si só, evidência de irregularidade.

O ponto decisivo é se a estrutura possui substância econômica e respeita as regras das jurisdições envolvidas.
## 14. Substance over form
Este é provavelmente o princípio jurídico mais importante para compreender a arquitetura do ARQ.

Substance over form significa analisar a realidade econômica de uma operação, e não apenas sua denominação contratual ou forma societária.

Imagine três operações.
Operação A — Remessa internacional de dólares
BRL → USD → Exterior

Operação B — Compra e transferência de stablecoins
BRL → USDs → Wallet estrangeira

Operação C — Aquisição de ativos virtuais seguida de pagamento internacional
BRL → USDs → Cartão global

Análise regulatória
Qual atividade econômica está efetivamente sendo realizada?

As três operações podem produzir resultados econômicos semelhantes, embora utilizem instrumentos jurídicos e tecnológicos diferentes.

Isso não significa que tenham necessariamente o mesmo tratamento tributário ou regulatório.

Significa que o regulador pode analisar a finalidade econômica, os fluxos financeiros, as contrapartes, os direitos constituídos e as obrigações efetivamente assumidas.

Esse é um dos fundamentos para compreender a Resolução BCB 521, que estudaremos na próxima etapa.
## 15. Transfer pricing: como distribuir receitas entre empresas?
Imagine que uma operação de conversão cambial gere US$ 100 de receita econômica para o grupo.

Qual empresa deve reconhecer essa receita?

A entidade brasileira que originou o cliente? A mesa OTC em Gibraltar? A empresa responsável pela tecnologia?

Depende das funções desempenhadas, dos ativos empregados, dos riscos assumidos e dos contratos intercompany.
### Simulador de distribuição intercompany de receita
Volume mensal negociado
US$ 320 mi

Spread econômico bruto
15 bps

Participação da originação brasileira
40%

Participação da infraestrutura tecnológica
20%

Receita econômica bruta mensal: US$ 480.000

Originação brasileira
40% da receita
US$ 192.000

Mesa OTC offshore
40% da receita
US$ 192.000

Infraestrutura tecnológica
20% da receita
US$ 96.000

Distribuição puramente hipotética. Não representa os contratos do ARQ nem demonstra conformidade com regras de preços de transferência.
O princípio internacional de arm's length procura estabelecer que operações entre partes relacionadas sejam remuneradas em condições compatíveis com aquelas que seriam praticadas entre partes independentes.

Uma empresa offshore não pode necessariamente apropriar-se de todo o lucro apenas porque formalmente figura como contraparte da negociação.

É preciso avaliar onde o valor econômico foi efetivamente produzido.

Estudaremos as consequências tributárias na etapa 9.
## 16. Verticalização versus terceirização
Uma das características mais interessantes da evolução do DolarApp para o ARQ é o movimento de internalização de determinadas camadas da infraestrutura.
Modelo conceitual de evolução estratégica

**Modelo mais terceirizado**
Aplicativo próprio

IP parceira

Ramp externo

Stablecoin de terceiros

Programa de cartões parceiro

Modelo mais verticalizado
Aplicativo próprio

IP do ecossistema

PSAV do ecossistema

Stablecoin dedicada

Programa global de cartões

Camadas mais internalizadas

Dependência de infraestrutura ou parceiros externos
A stablecoin dedicada continua sendo emitida pela Bridge. O programa de cartões continua dependendo da infraestrutura do arranjo e de seus participantes.
A verticalização pode proporcionar maior controle sobre margens, experiência do cliente, execução, dados, disponibilidade e dependência de terceiros.

Por outro lado, aumenta a complexidade regulatória, os custos fixos, as responsabilidades operacionais e a necessidade de capital.
### Simulador de economics da verticalização
Volume mensal
100 mi USD

Custo variável terceirizado
65 bps

Custo variável internalizado
10 bps

Custo fixo mensal adicional
150 mil USD

Custo mensal terceirizado
US$ 650.000

Custo mensal internalizado
US$ 250.000

Economia mensal com verticalização: US$ 400.000
Volume mensal de break-even: US$ 27.3 milhões
Modelo hipotético. Não inclui capital regulatório, investimento inicial, impostos ou custo de oportunidade do capital.
Essa dinâmica ajuda a explicar por que uma fintech pode começar utilizando parceiros externos e, conforme ganha escala, buscar suas próprias licenças e infraestrutura.
## 17. Quem responde perante o cliente?
Imagine que um cliente brasileiro realize as seguintes operações no mesmo aplicativo.

| Operação | Entidade ou estrutura potencialmente responsável |
| --- | --- |
| Deposita R$ 5.000 via Pix | Atlas IP ou infraestrutura de pagamento aplicável |
| Compra 1.000 USDs | D.A. PSAV |
| Mantém USDs em custódia | PSAV e custodiante contratado |
| Stablecoin perde capacidade de resgate | Bridge, conforme os direitos do titular |
| Realiza compra internacional | Pier 5 e estrutura emissora |
| Contesta compra internacional | Entidade contratual e emissor do cartão |
| Investe em produto financeiro | Distribuidor e instituição responsável pelo produto |

Para o cliente, todos esses serviços aparecem sob a marca ARQ.

Para um advogado, regulador, auditor ou gestor de risco, é necessário decompor cada operação.
### Exemplo: o cliente perde US$ 1.000
Cliente não consegue recuperar 1.000 USDs

Qual foi a origem do problema?

**Déficit nas reservas**
Investigar emissor da stablecoin e estrutura das reservas
Desaparecimento dos tokens
Investigar custódia, controle das wallets e responsabilidade contratual
Erro no saldo do aplicativo
Investigar ledger, reconciliação e entidade contratada
Bloqueio regulatório
Investigar fundamento jurídico, jurisdição e autoridade competente
Insolvência de uma contraparte
Investigar titularidade, garantias e prioridade dos credores

O mesmo prejuízo econômico pode ter origens jurídicas completamente diferentes.

Por isso, analisar apenas a reputação ou a solvência consolidada da marca é insuficiente.
## 18. Arquitetura jurídica de uma operação completa
Vamos conectar as sete etapas estudadas até agora.

Imagine um brasileiro que deposita R$ 10.000, compra 2.000 USDs e utiliza US$ 500 em uma viagem internacional.
Cliente brasileiro
R$ 10.000

Pix
🇧🇷 Atlas IP
Perna fiduciária brasileira
Ordem de conversão
🇧🇷 D.A. PSAV
Intermediação de ativos virtuais

🇧🇷 Avenia / LP
Possível rota de liquidez

🇬🇮 DA Global
Possível contraparte OTC

🇺🇸 Bridge / infraestrutura de custódia
Emissão e disponibilização de USDs

Saldo no aplicativo ARQ

2.000 USDs

Compra internacional de US$ 500
🇲🇽 Pier 5 / estrutura emissora
Programa internacional de cartões

Mastercard → Adquirente → Merchant
Compensação, liquidação e pagamento

Saldo remanescente do cliente
1.500 USDs

Cotação hipotética de R$ 5,00, sem custos. O diagrama representa relações funcionais, não uma sequência comprovada de transferências. A rota OTC, a custódia e a liquidação internacional efetivas permanecem parcialmente não confirmadas.
O que parece ser uma simples compra de dólares digitais seguida de um pagamento com cartão pode envolver múltiplos contratos, pessoas jurídicas, jurisdições e regimes regulatórios.
## 19. Heatmap das responsabilidades regulatórias
A tabela abaixo representa a relevância potencial de cada dimensão para cada entidade, não uma avaliação de probabilidade de infração.

| Entidade | LIC | FX | AML | CUST | SET | XBR |
| --- | --- | --- | --- | --- | --- | --- |
| ARQ PSAV | 3 | 3 | 3 | 3 | 2 | 3 |
| Atlas IP | 3 | 1 | 3 | 2 | 3 | 2 |
| Pier 5 | 3 | 3 | 3 | 2 | 3 | 3 |
| DA Global | 2 | 3 | 3 | 2 | 2 | 3 |
| Avenia | 3 | 3 | 3 | 2 | 3 | 3 |
| Woovi | 2 | 1 | 3 | 1 | 3 | 2 |
| Bridge | 3 | 1 | 3 | 3 | 3 | 3 |
| Mastercard | 2 | 1 | 2 | 1 | 3 | 2 |
| Holdings | 2 | 0 | 1 | 0 | 0 | 2 |

0 · Residual

1 · Baixa

2 · Alta

3 · Muito alta

LIC: licenciamento · FX: câmbio · AML: prevenção à lavagem de dinheiro · CUST: custódia · SET: settlement · XBR: operações transfronteiriças.
A entidade que concentra maior relevância regulatória não é necessariamente aquela que concentra maior receita ou maior volume financeiro.
## 20. Teste de conhecimento
Questões respondidas
12/12

**1. Uma empresa do grupo ARQ possui autorização como instituição de pagamento. Todas as demais empresas do grupo podem exercer essa atividade?**

- [ ] Sim

- [x] Não

**Correto**
A autorização pertence à pessoa jurídica autorizada e está limitada ao seu escopo.

**2. Qual é a principal diferença entre uma subsidiária e uma filial?**

- [x] A subsidiária possui personalidade jurídica própria; a filial geralmente integra a mesma pessoa jurídica da matriz

- [ ] A filial sempre possui mais capital

- [ ] Não existe diferença jurídica

**Correto**
Essa distinção afeta responsabilidade, patrimônio e insolvência.

**3. A licença DLT de Gibraltar autoriza automaticamente a DA Global a prestar qualquer serviço financeiro a residentes brasileiros?**

- [ ] Sim

- [x] Não

**Correto**
A prestação transfronteiriça também precisa respeitar as regras aplicáveis no mercado atendido.

**4. Quando uma mesa OTC atua como principal, qual é sua característica fundamental?**

- [ ] Ela apenas encaminha ordens para terceiros

- [x] Ela atua como contraparte direta do cliente

- [ ] Ela não pode possuir inventário

**Correto**
O dealer negocia como contraparte e pode assumir exposição econômica própria.

**5. A Bridge pertence necessariamente ao grupo ARQ por emitir sua stablecoin dedicada?**

- [ ] Sim

- [x] Não

**Correto**
A Bridge é uma contraparte externa pertencente ao grupo Stripe.

**6. O que é ring-fencing?**

- [x] Isolamento jurídico, financeiro ou operacional de riscos

- [ ] Centralização de todos os recursos em uma wallet

- [ ] Eliminação de impostos internacionais

**Correto**
O ring-fencing procura limitar a propagação de riscos entre atividades e entidades.

**7. Uma IP concede garantia integral às obrigações de uma mesa OTC do mesmo grupo. Isso pode comprometer o isolamento patrimonial?**

- [x] Sim

- [ ] Não

**Correto**
Garantias cruzadas podem transmitir perdas entre entidades juridicamente distintas.

**8. O que significa substance over form?**

- [ ] Considerar exclusivamente o nome do contrato

- [x] Analisar a realidade econômica subjacente à estrutura jurídica

- [ ] Desconsiderar completamente a legislação

**Correto**
A classificação de uma atividade não depende exclusivamente de sua denominação contratual.

**9. Constituir uma empresa offshore é, por si só, evidência de evasão regulatória?**

- [ ] Sim

- [x] Não

**Correto**
A utilização de estruturas internacionais pode ser legítima, desde que respeite as normas aplicáveis.

**10. O princípio arm's length procura estabelecer qual condição?**

- [ ] Todo lucro deve ser reconhecido na holding

- [x] Operações entre partes relacionadas devem observar condições compatíveis com aquelas entre partes independentes

- [ ] Empresas relacionadas não podem negociar entre si

**Correto**
É um fundamento das regras de preços de transferência.

**11. A Pier 5 aparecer nos termos contratuais comprova que ela é o issuer of record perante a Mastercard?**

- [ ] Sim

- [x] Não

**Correto**
A contraparte contratual do cliente não é necessariamente o emissor formal responsável perante o arranjo.

**12. Por que uma fintech pode preferir verticalizar sua infraestrutura conforme ganha escala?**

- [ ] Porque deixa de estar sujeita à regulação

- [x] Porque pode capturar margens e reduzir dependências, assumindo custos e responsabilidades adicionais

- [ ] Porque elimina completamente o risco de contraparte

**Correto**
A verticalização é um trade-off entre controle, eficiência, capital e complexidade.

## Resultado: 12/12
Refazer teste
## TL;DR — O que você precisa memorizar

| Conceito | Definição |
| --- | --- |
| Legal entity | Pessoa jurídica titular de direitos e obrigações |
| Jurisdiction | Ordenamento jurídico ao qual determinada atividade ou entidade está sujeita |
| Holding | Empresa detentora de participações societárias |
| Subsidiary | Empresa controlada com personalidade jurídica própria |
| Branch | Filial da mesma pessoa jurídica |
| UBO | Beneficiário final |
| SPV | Veículo de propósito específico |
| Principal | Instituição que negocia como contraparte |
| Agent | Instituição que intermedeia em nome de terceiros |
| Ring-fencing | Isolamento de riscos entre atividades ou entidades |
| Bankruptcy remoteness | Proteção estrutural contra efeitos de insolvência |
| Regulatory perimeter | Conjunto de atividades e entidades abrangidas pela regulação |
| Regulatory arbitrage | Aproveitamento de diferenças entre regimes regulatórios |
| Substance over form | Prevalência da realidade econômica na análise jurídica |
| Transfer pricing | Precificação de operações entre partes relacionadas |
| Arm's length | Condições compatíveis com operações entre partes independentes |
| Vertical integration | Internalização de diferentes etapas da cadeia de valor |

### Resumo estratégico do ARQ

| Jurisdição | Função predominante identificada |
| --- | --- |
| 🇧🇷 Brasil | Originação, pagamentos e ativos virtuais |
| 🇬🇮 Gibraltar | Trading OTC e serviços DLT |
| 🇲🇽 México | Estrutura contratual do cartão global |
| 🇺🇸 Estados Unidos | Emissão de stablecoins e infraestrutura de reservas |

A frase mais importante desta etapa é:

Uma fintech global não é simplesmente uma empresa de tecnologia que movimenta dinheiro. É uma orquestradora de atividades financeiras distribuídas entre pessoas jurídicas, licenças, contratos e jurisdições, apresentadas ao consumidor por meio de uma experiência comercial unificada.

A sofisticação da arquitetura está em combinar essas estruturas de maneira economicamente eficiente, sem perder a conformidade regulatória, a segregação patrimonial e a capacidade de honrar as obrigações financeiras.

A partir da próxima etapa, entraremos no aspecto mais sensível da investigação: até que ponto a regulamentação brasileira permite essa arquitetura e quais atividades precisam ser enquadradas como operações de câmbio.

## Próxima etapa · 8/10

**Regulação brasileira: pagamentos, cripto e câmbio**
Lei 14.478, Lei 14.286, Resoluções BCB 519, 520 e 521, PSAVs, instituições de pagamento, autorizações cambiais, stablecoins, cartões internacionais, AML, Travel Rule e os limites regulatórios da arquitetura ARQ/Avenia.
Avançar

---

## Apêndice editorial — reconstrução dos elementos visuais e interativos

Os diagramas e fórmulas abaixo são reconstruções didáticas a partir do texto recebido, não elementos originais recuperados. Os controles interativos não são executáveis neste Markdown.

### Mapa funcional (não societário)

```mermaid
flowchart TD
 ARQ[ARQ / DolarApp] --> IP[Atlas IP — Brasil]
 ARQ --> PSAV[D.A. PSAV — Brasil]
 ARQ --> OTC[DA Global — Gibraltar]
 ARQ --> P[Pier 5 — México]
 ARQ -.-> A[Avenia / Woovi]
 ARQ -.-> B[Bridge / Stripe]
 P -.-> M[Mastercard e participantes]
 ARQ -.-> O[Oslo Capital DTVM]
```

### Holding genérica

```mermaid
flowchart TD
 A[Acionistas / Investidores] --> H[Holding]
 H --> S1[Subsidiária A]
 H --> S2[Subsidiária B]
 H --> S3[Subsidiária C]
```

### Operação completa — relações funcionais hipotéticas

```mermaid
flowchart TD
 C[Cliente: R$ 10.000] -->|Pix| I[Atlas IP]
 I --> P[D.A. PSAV]
 P -.-> A[Avenia / LP]
 P -.-> D[DA Global]
 A -.-> B[Bridge / custódia]
 D -.-> B
 B -.-> L[Ledger: 2.000 USDs]
 L -->|Compra US$ 500| E[Pier 5 / estrutura emissora]
 E --> M[Mastercard]
 M --> Q[Adquirente]
 Q --> R[Merchant]
 L --> S[Saldo remanescente: 1.500 USDs]
```

### Simuladores — fórmulas reconstruídas

- **Ring-fencing:** capitais iniciais de pagamentos, trading e cartões: US$ 10, 5 e 5 milhões. No cenário copiado, perda e garantia são zero; todos os capitais permanecem intactos. A regra exata de distribuição de perdas do widget não está disponível.
- **Transfer pricing:** receita bruta = volume × spread / 10.000. Originação = receita × 40%; tecnologia = receita × 20%; OTC = receita × (1 − 40% − 20%). Para US$ 320 milhões e 15 bps, receita de US$ 480.000, distribuída em US$ 192.000, US$ 96.000 e US$ 192.000, respectivamente.
- **Verticalização:** custo terceirizado = volume × 65 / 10.000; custo internalizado = volume × 10 / 10.000 + US$ 150.000. Economia = diferença entre custos. Break-even = 150.000 / ((65 − 10) / 10.000) ≈ US$ 27,3 milhões mensais.

Os intervalos dos controles e as imagens originais não constavam do texto recebido. Nenhuma atualização factual foi realizada.
