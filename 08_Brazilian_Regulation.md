# ARQ Education — Etapa 8/10
Progresso do programa
80%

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

# Regulação brasileira: pagamentos, cripto e câmbio
**Objetivo:** compreender como o Banco Central enquadra as operações realizadas pelo ARQ e pela Avenia, quais autorizações são necessárias e por que a regulamentação de ativos virtuais representa uma mudança estrutural para esse modelo de negócio.

Esta é provavelmente a etapa mais importante para compreender a viabilidade regulatória do ARQ no Brasil.
## 1. O problema fundamental
Imagine três maneiras de um brasileiro utilizar R$ 5.000 para realizar uma compra de US$ 1.000 no exterior.
Modelo A — Banco tradicional
BRL

Câmbio

USD

Pagamento

Modelo B — Conta internacional
BRL

Remessa

Conta USD

Cartão

Modelo C — Fintech cripto
BRL

On-ramp

Stablecoin

Cartão

Resultado econômico semelhanteUS$ 1.000
Capacidade de consumo internacional

Historicamente, os três modelos foram desenvolvidos sob regimes jurídicos diferentes.

O desafio do regulador é evitar que a simples substituição de dólares bancários por tokens digitais permita que atividades economicamente semelhantes escapem de controles considerados necessários.

Isso não significa que todas as operações devam receber tratamento jurídico ou tributário idêntico.

Significa que utilizar uma stablecoin não exclui automaticamente uma operação do perímetro regulatório de câmbio.
## 2. A pirâmide regulatória brasileira
Para entender a regulamentação, precisamos primeiro entender a hierarquia das normas.
Leis federais

Congresso Nacional

Decretos e resoluções do CMN

Diretrizes e competências

Resoluções BCB

Regulamentação das atividades

Instruções normativas
Procedimentos, informações e implementação operacional

As leis estabelecem os fundamentos. Os decretos e atos dos reguladores detalham como esses fundamentos são implementados, dentro de suas respectivas competências.

No nosso caso, existem três grandes pilares legislativos.

| Legislação | Objeto |
| --- | --- |
| Lei 12.865/2013 | Instituições e arranjos de pagamento |
| Lei 14.286/2021 | Marco legal do câmbio |
| Lei 14.478/2022 | Marco legal dos ativos virtuais |
| Decreto 11.563/2023 | Competência regulatória do BCB sobre prestadores de ativos virtuais |

A arquitetura do ARQ está justamente na interseção desses três pilares.
## 3. Evolução histórica da regulamentação
1. 2013 — Marco dos pagamentos
Lei 12.865Cria o arcabouço para instituições de pagamento, permitindo maior competição com os bancos tradicionais.
2. 2020 — Pix

Infraestrutura de pagamentos instantâneos que reduz drasticamente a fricção da perna fiduciária brasileira.
3. 2021 — Novo marco cambial
Lei 14.286Moderniza a regulamentação do mercado de câmbio e dos capitais internacionais.
4. 2022 — Marco dos ativos virtuais
Lei 14.478Estabelece a base legal para regulamentação dos prestadores de serviços de ativos virtuais.
5. 2023 — Definição do regulador

O Banco Central recebe competência para regular e supervisionar os prestadores de serviços de ativos virtuais, ressalvadas as competências da CVM.
6. Novembro de 2025 — Regulamentação das PSAVs

Publicação das Resoluções BCB 519, 520 e 521.
7. Fevereiro de 2026 — Entrada em vigor

Começa a implementação do novo regime de autorização, funcionamento e enquadramento cambial.
8. Maio de 2026 — Reporting cambial

Entram em vigor dispositivos relacionados ao envio de informações sobre as operações com ativos virtuais abrangidas pela regulamentação cambial.

A mudança fundamental de 2026 é que o mercado de ativos virtuais passa a integrar de maneira muito mais explícita a infraestrutura financeira supervisionada pelo Banco Central.

Banco Central+1

## 4. Banco, IP, PSAV e instituição autorizada a operar câmbio
Essas quatro classificações não são equivalentes.

| Atividade | Banco | IP | PSAV |
| --- | --- | --- | --- |
| Depósitos bancários | Conforme modalidade | Não | Não |
| Contas de pagamento | Conforme escopo | Sim, conforme modalidade | Não automaticamente |
| Pix | Conforme participação | Conforme participação | Não automaticamente |
| Crédito bancário | Conforme modalidade | Não por mera condição de IP | Não automaticamente |
| Serviços de ativos virtuais | Conforme permissões | Conforme permissões | Conforme modalidade |
| Operações cambiais | Conforme autorização | Conforme autorização | Conforme autorização |

A autorização cambial é uma dimensão adicional do licenciamento.
Autorização de funcionamento
Qual tipo de instituição você pode ser?

Permissões operacionais
Quais atividades você pode exercer?

Autorização cambial, quando exigida
Quais operações do mercado de câmbio você pode realizar?

Perímetro operacional autorizado

Pense nessas autorizações como permissões de um sistema RBAC (Role-Based Access Control).

Uma entidade possuir determinada role não significa que tenha acesso a todos os recursos do sistema financeiro.
## 5. O tripé regulatório: Resoluções 519, 520 e 521
519

Autorização — Quem pode operar?

Processos de autorização, estrutura de controle, administradores e transição regulatória.

520

Funcionamento — Como deve operar?

Modalidades de prestação de serviços, governança, controles, segurança e proteção dos clientes.

521

Câmbio — Quais operações entram no mercado cambial?

Enquadramento de operações com ativos virtuais, transferências internacionais e obrigações informacionais.

As três resoluções são complementares. A 521 é particularmente relevante para o modelo de negócio do ARQ.

Banco Central+2

## 6. Resolução 519: a autorização de funcionamento
Antes de autorizar uma instituição financeira, o Banco Central precisa compreender quem está por trás da operação e se a instituição possui condições de funcionar adequadamente.

Isso envolve aspectos como:

| Dimensão | O que se procura avaliar |
| --- | --- |
| Controle societário | Quem controla a instituição? |
| UBO | Quem são os beneficiários finais? |
| Capital | Os recursos são suficientes e possuem origem legítima? |
| Administradores | Possuem capacidade e reputação adequadas? |
| Governança | Existem estruturas efetivas de supervisão? |
| Tecnologia | A infraestrutura é compatível com os riscos? |
| Modelo de negócio | A operação é economicamente viável? |
| Compliance | A instituição consegue cumprir suas obrigações? |

Regime de transição
Uma particularidade importante é que já existiam empresas operando no mercado cripto antes da regulamentação.
Empresa preexistente
Operava antes do novo regime

Regime de transição
Adequação e cumprimento dos requisitos aplicáveis

Pedido de autorização
Documentação e análise pelo BCB

Deferimento

Indeferimento

A possibilidade de continuar operando durante a transição depende do cumprimento das condições normativas.

Operar durante um regime de transição não é sinônimo de possuir autorização definitiva.

Esse é um ponto que precisamos verificar individualmente tanto para a D.A. PSAV quanto para a Avenia.
## 7. Resolução 520: as três modalidades de PSAV
O Banco Central estabeleceu três classificações para as sociedades especializadas na prestação de serviços de ativos virtuais.
Intermediária de ativos virtuais
Intermediação e serviços relacionados à negociação de ativos virtuais.

Custodiante de ativos virtuais
Serviços relacionados à guarda, controle e administração dos ativos custodiados.

Corretora de ativos virtuais
Combinação das atividades de intermediação e custódia, conforme o regime aplicável.

A regulamentação também permite que determinadas instituições já autorizadas pelo Banco Central prestem serviços de ativos virtuais, observadas as condições aplicáveis.

Banco Central+1

PSAV versus SPSAV
Existe uma distinção terminológica:
- PSAV: prestadora de serviços de ativos virtuais, conceito mais abrangente.
- SPSAV: sociedade prestadora de serviços de ativos virtuais, categoria societária especializada criada pela regulamentação.
Um banco que presta serviços de ativos virtuais pode ser uma PSAV sem necessariamente constituir uma SPSAV separada.
## 8. Stablecoin não é depósito bancário
A regulamentação de uma instituição não altera automaticamente a natureza jurídica de todos os produtos oferecidos por ela.

| Instrumento | Natureza |
| --- | --- |
| BRL em conta corrente | Depósito bancário |
| BRL em conta de pagamento | Saldo em conta de pagamento |
| USD em banco americano | Depósito bancário estrangeiro |
| USDC | Ativo virtual referenciado em USD |
| USDs | Ativo virtual referenciado em USD |
| BRLA | Ativo virtual referenciado em BRL |
| BTC | Ativo virtual sem referência fiduciária fixa |
| Drex | Infraestrutura e iniciativa de moeda digital do BCB |

A stablecoin representa uma categoria particularmente relevante porque pode funcionar economicamente como substituto de determinados instrumentos monetários.

Mas isso não significa que possua a mesma natureza jurídica, proteção patrimonial ou garantia de um depósito bancário.
## 9. Resolução 521: o coração da questão
A Resolução 521 introduziu o artigo 76-A na Resolução BCB 277, incluindo quatro categorias de serviços com ativos virtuais no mercado cambial.
Art. 76-A · Inciso IPagamentos e transferências internacionais
Brasil → Stablecoin → Exterior

Movimentação internacional de valor utilizando ativos virtuais.

Art. 76-A · Inciso IIObrigações de cartões internacionais
Cliente → Ativo virtual → Obrigação do cartão

Transferências de ativos virtuais associadas ao cumprimento de obrigações do uso internacional de instrumentos de pagamento.

Art. 76-A · Inciso IIICarteiras autocustodiadas
PSAV ↔ Wallet própria

Determinadas transferências envolvendo autocustódia, mesmo sem pagamento internacional.

Art. 76-A · Inciso IVNegociação de stablecoins fiduciárias
BRL ↔ USDC / USDs / BRLA

Compra, venda ou troca de ativos virtuais referenciados em moeda fiduciária.

Essas quatro categorias atingem diretamente várias atividades presentes no ecossistema ARQ/Avenia.

Banco Central+1

A seguir, vamos analisar cada uma separadamente.
## 10. Inciso I — Transferências internacionais
Imagine que um brasileiro envie USDC para um fornecedor americano utilizando uma PSAV.
🇧🇷 Pagador brasileiro
10.000 USDC

PSAV
Intermediação da transferência

Blockchain
Infraestrutura de transferência

🇺🇸 Fornecedor americano
10.000 USDC

Não houve necessariamente:
- Conversão de reais em dólares bancários.
- Mensagem SWIFT.
- Banco correspondente.
- Transferência fiduciária internacional.
Mesmo assim, houve uma transferência internacional de valor intermediada por uma prestadora de serviços.

O conceito regulatório de câmbio passa a abranger essa atividade.
## 11. Inciso II — Cartões internacionais
Este é possivelmente o dispositivo mais importante para o modelo do ARQ.

Imagine a seguinte operação:
Saldo inicial do cliente ARQ1.000 USDs

Compra internacional de US$ 200
Pier 5 / estrutura emissora
Obrigação decorrente do cartãoUS$ 200

Eventual transferência de USDs para cumprir a obrigação
Liquidação financeira
Stablecoin ou conversão para fiat, conforme a estrutura

Saldo remanescente
800 USDs

O dispositivo alcança a transferência de ativos virtuais vinculada ao cumprimento de obrigações decorrentes do uso internacional do cartão.

Portanto, a utilização de um cartão estruturado no México não afasta, por si só, o enquadramento da atividade realizada pela PSAV brasileira.
A questão jurídica central do ARQ
Precisamos determinar o que efetivamente acontece com os 200 USDs do cliente.

| Possível mecanismo | Questão regulatória |
| --- | --- |
| Transferência ao emissor | Enquadramento direto da transferência vinculada ao cartão |
| Venda dos USDs por BRL | Enquadramento da negociação da stablecoin e análise da liquidação posterior |
| Resgate dos USDs | Natureza do resgate e destino dos recursos |
| Utilização como garantia | Natureza da garantia e eventual execução |
| Débito exclusivamente no ledger | Qual transferência econômica ou jurídica ocorre por trás do lançamento? |

Não sabemos qual mecanismo contratual e operacional é efetivamente utilizado pelo ARQ em todas as compras.

O débito no aplicativo, isoladamente, não responde a essa pergunta.
## 12. Inciso III — Autocustódia
Imagine que você compre 10.000 USDC em uma exchange brasileira e transfira os tokens para sua Ledger.
PSAV brasileira
Custódia institucional

Wallet pessoal
Autocustódia

10.000 USDC

Mesmo sem uma transferência internacional, a operação intermediada pode integrar o perímetro cambial.
Por quê?

Porque, ao sair da custódia institucional, o ativo deixa de estar diretamente sob o controle de uma entidade supervisionada.

A instituição precisa implementar procedimentos para identificar o proprietário da carteira e verificar a origem e o destino dos ativos.

Isso não equivale a uma proibição geral da autocustódia.

Também não significa que toda transferência P2P entre duas wallets privadas, sem participação de uma PSAV, esteja automaticamente abrangida por esse dispositivo.
## 13. Inciso IV — Compra e venda de stablecoins
Esta é a mudança mais abrangente para o mercado de trading cripto brasileiro.

Considere uma mesa que execute os seguintes pares:

| Par negociado | Enquadramento potencial pelo inciso IV |
| --- | --- |
| BTC/BRL | Não apenas por esse inciso |
| ETH/BRL | Não apenas por esse inciso |
| USDC/BRL | Sim |
| USDT/BRL | Sim |
| USDs/BRL | Sim |
| USDC/USDT | Sim |
| BRLA/BRL | Sim |
| BTC/USDC | Pode ser abrangido pela perna em stablecoin |

O inciso IV não se limita a stablecoins referenciadas em moedas estrangeiras.

Uma stablecoin referenciada em reais também pode estar abrangida.

Mercado de câmbio, nesse contexto regulatório, é um conceito mais amplo do que a simples conversão entre duas moedas fiduciárias.

Além disso, o artigo diferencia a atuação da PSAV como compradora ou vendedora das demais formas de intermediação. A identificação do modelo principal versus agency é relevante para o enquadramento preciso.
## 14. Simulador de enquadramento regulatório
Experimente alterar o tipo de operação para visualizar quais camadas regulatórias podem ser acionadas.
Selecione a operaçãoCompra internacional com cartão bancário convencional

Pagamentos fiduciários / cartões

Aplicável
Serviços de ativos virtuais

Não diretamente
Mercado de câmbio

Aplicável
Operação transfronteiriça

Aplicável

Pagamento internacional pela infraestrutura financeira tradicional.
Modelo didático que pressupõe intermediação institucional quando aplicável. Não substitui a análise jurídica da operação concreta.
Perceba que uma operação pode pertencer simultaneamente a múltiplos perímetros regulatórios.

Não existe necessariamente uma relação de exclusão entre ser uma operação cripto e ser uma operação cambial.
## 15. Duas restrições particularmente importantes
O artigo 76-A também estabelece restrições que merecem atenção especial de uma mesa institucional.
Negociação com liquidação em moeda estrangeira
O dispositivo restringe a compra e venda de ativos virtuais com pagamento ou recebimento em moeda estrangeira, inclusive em livros de negociação, no âmbito por ele disciplinado.

| Operação | Análise preliminar |
| --- | --- |
| Comprar USDC pagando BRL | Possível dentro do regime autorizado |
| Comprar USDC pagando USD bancário | Restrição relevante |
| Trocar USDC por USDT | Operação entre ativos virtuais |
| Comprar BTC pagando USD bancário | Restrição a analisar no perímetro aplicável |

USD bancário e USDC não são juridicamente a mesma coisa.

Isso pode produzir consequências importantes para a arquitetura de execução e hedge de uma mesa brasileira que utilize venues offshore.
Movimentação de recursos de terceiros
Também existe restrição à movimentação de recursos no interesse de terceiros, com exceção específica para serviços prestados a instituições autorizadas a operar câmbio que atuem no interesse dos próprios clientes.

Banco Central

Cliente final

Fintech / Instituição financeira
Originação e relacionamento com o cliente

Avenia / PSAV B2B
Execução e movimentação financeira

Questão de compliance

A fintech intermediária possui as autorizações necessárias? A operação é própria ou realizada no interesse de terceiros? A estrutura se enquadra na exceção prevista?

Esse dispositivo é especialmente relevante para modelos B2B de ramp, embedded finance e infraestrutura financeira white-label.
## 16. O caso Avenia: infraestrutura ou instituição financeira?
Uma empresa que apenas fornece software possui uma posição regulatória diferente de uma empresa que recebe recursos, executa negociações e realiza liquidações.
Software provider

Fornece API

Não recebe recursos

Não assume posição financeira

Não liquida operações

Predominantemente tecnologia

Financial intermediary

Recebe ou movimenta recursos

Executa conversões

Pode assumir exposição

Realiza liquidação

Potencial atividade financeira regulada

A Avenia não parece ser simplesmente uma fornecedora de software.

Na investigação anterior, identificamos sua participação explícita como contraparte Pix em determinados fluxos internacionais do ARQ, utilizando infraestrutura da Woovi.

Consequentemente, é necessário analisar sua atividade econômica, suas autorizações e a natureza das operações realizadas em nome próprio ou de terceiros.

Não confirmamos, entretanto, que a Avenia execute todas as conversões dos clientes brasileiros do ARQ.
## 17. AML, KYC, KYB e KYT
Agora entramos na infraestrutura de prevenção à lavagem de dinheiro.

| Sigla | Significado | Pergunta fundamental |
| --- | --- | --- |
| AML | Anti-Money Laundering | Existe lavagem de dinheiro? |
| KYC | Know Your Customer | Quem é o cliente? |
| KYB | Know Your Business | Quem é a empresa contraparte? |
| UBO | Ultimate Beneficial Owner | Quem é o beneficiário final? |
| KYT | Know Your Transaction | Qual é a natureza da transação? |
| SoF | Source of Funds | De onde vieram estes recursos? |
| SoW | Source of Wealth | Como o patrimônio foi constituído? |
| PEP | Politically Exposed Person | Existe exposição política relevante? |
| CFT | Countering Financing of Terrorism | Existe financiamento ao terrorismo? |

Em uma operação tradicional, o banco possui informações sobre seu cliente e determinados elementos da transferência.

Em uma operação com ativos virtuais, surge uma camada adicional: o histórico on-chain dos ativos e dos endereços envolvidos.
Identidade
CPF, documentos, biometria

Perfil financeiro
Renda, patrimônio e atividade

Transação
Valor, frequência e finalidade

Blockchain
Wallets, histórico e exposição

Contrapartes
Empresas, beneficiários e jurisdições

Sanções
Listas restritivas e alertas

AML / Transaction Monitoring Engine
Monitoramento baseado em risco

Processamento

Investigação

Medidas cabíveis

Um alerta não significa necessariamente que ocorreu um crime. Significa que existem elementos que podem exigir investigação adicional e, conforme o caso, comunicação às autoridades competentes.
## 18. Nested relationships: quem conhece o cliente final?
Imagine um argentino que utilize o ARQ para realizar um pagamento Pix a um brasileiro.
🇦🇷 Cliente argentino
Ordenante econômico

ARQ internacional
Relacionamento com o cliente

Avenia
Infraestrutura de conversão e pagamento

Woovi
Infraestrutura Pix

Banco brasileiro
Instituição do destinatário

🇧🇷 Beneficiário brasileiro
Destinatário econômico
Representação funcional simplificada do tipo de fluxo identificado anteriormente.
O banco do beneficiário pode receber uma transferência cujo remetente formal seja uma instituição brasileira.

Mas o ordenante econômico original está na Argentina.

Surge, então, um problema semelhante ao encontrado em correspondent banking e nested relationships.

Cada instituição precisa conhecer adequadamente suas contrapartes, cumprir suas obrigações de identificação e assegurar a disponibilidade das informações necessárias sobre a operação.

Terceirizar o onboarding ou utilizar o KYC de um parceiro não elimina automaticamente as responsabilidades próprias de AML.
## 19. Travel Rule
A Travel Rule é um mecanismo desenvolvido no âmbito dos padrões internacionais do FATF/GAFI para assegurar que determinadas informações sobre ordenantes e beneficiários acompanhem transferências financeiras, inclusive transferências de ativos virtuais.
Dois fluxos paralelosFluxo financeiro
PSAV A
Blockchain
PSAV B

Transferência dos tokens
Fluxo informacional
PSAV A
Canal seguro de dados
PSAV B

Identificação do ordenante e beneficiário

Os dados pessoais não precisam ser publicados na blockchain.

Podem ser transmitidos por infraestrutura informacional separada, observados os requisitos regulatórios e de proteção de dados.

A aplicação concreta depende da legislação local, das contrapartes, da natureza da transferência e das regras vigentes.
## 20. Reporting ao Banco Central
Uma das consequências mais importantes do novo enquadramento é a obrigação de produzir informações regulatórias estruturadas.

Para determinadas transferências internacionais com ativos virtuais, o Banco Central exige informações que permitem identificar a operação, sua finalidade, o cliente, o ativo utilizado, seu valor de referência e a contraparte estrangeira.

Banco Central

Exemplo de registro regulatório
Regulatory transaction record

Operation ID
TX-00018492

Operation type
International transfer

Direction
Outbound

Customer ID
CLIENT-8271

Virtual asset
USDC

Quantity
10.000

BRL reference price
5,00

BRL equivalent
50.000,00

Destination country
United States

Purpose
Payment for services

Beneficiary
Foreign supplier

Exemplo fictício de modelo de dados interno. Não representa o layout oficial de transmissão ao BCB.
Isso exige que a infraestrutura de trading não registre apenas preço, quantidade, instrumento e contraparte de execução.

Ela também precisa preservar informações sobre a natureza econômica e regulatória da operação.
## 21. Como isso impacta a arquitetura tecnológica?
Pensando especificamente em uma infraestrutura institucional de electronic trading, a regulamentação cria requisitos que atravessam todo o ciclo de vida da negociação.
1

Client onboarding
KYC, KYB, UBO, perfil e elegibilidade

2

RFQ / Order entry
Identificação da operação, finalidade e permissões

3

Pre-trade compliance
Limites, sanções e enquadramento regulatório

4

Pricing & execution
Cotação, execução e contraparte autorizada

5

Post-trade
Registro econômico, jurídico e contábil

6

Settlement
Origem, destino e disponibilidade dos ativos

7

Reconciliation
Conciliação de execução, custódia e caixa

8

Regulatory reporting
Informações estruturadas para o regulador

Na prática, uma arquitetura sofisticada pode precisar de um Regulatory Classification Engine, responsável por classificar cada operação considerando:
```csharp
public record RegulatoryContext(
    string LegalEntityId,
    string CustomerId,
    string CustomerResidency,
    string CounterpartyId,
    string CounterpartyJurisdiction,
    string BaseAsset,
    string QuoteAsset,
    string SettlementAsset,
    string OperationPurpose,
    string ExecutionCapacity,
    string CustodyType
);
```

O mesmo par negociado pode apresentar consequências regulatórias diferentes dependendo da entidade executora, da finalidade, da capacidade em que a instituição atua e do mecanismo de liquidação.

Para uma mesa como a que você desenvolve no Itaú, isso significa que o modelo de dados regulatório não deveria ser simplesmente uma extensão do trade capture. Ele precisa estar integrado à arquitetura de execução, posições, custódia e settlement.
## 22. Câmbio regulatório versus IOF
Esta distinção é absolutamente fundamental.

Existem três dimensões independentes.
Dimensão econômicaA operação funciona como conversão monetária?

Analisa o resultado econômico produzido.

Dimensão regulatóriaA operação integra o mercado de câmbio?

Analisa o enquadramento perante o Banco Central.

Dimensão tributáriaA operação realiza o fato gerador do IOF?

Analisa a legislação tributária aplicável.

O fato de o Banco Central incluir uma operação no mercado cambial não significa automaticamente que determinada alíquota de IOF passe a incidir sobre ela.

A incidência tributária depende de fundamento legal próprio.

Portanto, são igualmente inadequadas duas conclusões automáticas:
- "Stablecoin é cripto, então nunca incide IOF."
- "Stablecoin entrou no mercado de câmbio, então necessariamente incide o mesmo IOF do cartão internacional."
A análise tributária será aprofundada na etapa 9.
## 23. Por que isso pode mudar os economics do ARQ?
Imagine que uma fintech ofereça uma cotação competitiva graças à combinação de liquidez cripto, automação e infraestrutura offshore.

Uma mudança tributária ou regulatória pode reduzir parte dessa vantagem.
Simulador de competitividade
Valor disponível em BRL
R$ 10.000

USD/BRL de referência
R$ 5,5

Modelo bancário tradicional
Spread
4.0%

Tributação hipotética
3.5%

Modelo baseado em stablecoins
Spread
0.8%

Tributação hipotética
0.0%

Custo regulatório repassado
0.2%

Modelo bancário
US$ 1.689,13

Modelo stablecoin
US$ 1.800,18

Vantagem relativa do modelo stablecoin: **+6.57%**
Diferença de poder de compra: US$ 111.05

Todos os spreads, tributos e custos são parâmetros hipotéticos. Não representam alíquotas vigentes nem preços efetivamente praticados pelo ARQ.
Experimente igualar a tributação dos dois modelos.

Você perceberá que a infraestrutura baseada em stablecoins ainda pode apresentar vantagem competitiva se possuir custos de execução, funding e settlement inferiores.

Essa é a distinção entre duas possíveis vantagens:

| Vantagem | Sustentabilidade potencial |
| --- | --- |
| Diferença de tratamento tributário | Dependente da legislação |
| Eficiência tecnológica | Estrutural |
| Menor custo de execução | Estrutural, mas competitiva |
| Settlement mais eficiente | Estrutural |
| Menor capital imobilizado | Estrutural |
| Diferença de exigência regulatória | Dependente da regulamentação |

Uma tese de negócio baseada exclusivamente em diferenças tributárias tende a ser mais vulnerável a mudanças legislativas do que uma baseada em eficiência financeira e tecnológica.
## 24. Capital regulatório e capital econômico
A regulamentação também pode alterar a quantidade de capital necessária para sustentar uma operação.

Precisamos distinguir três conceitos.

| Conceito | Definição |
| --- | --- |
| Capital regulatório | Recursos próprios exigidos pelas normas aplicáveis |
| Capital econômico | Capital necessário para absorver riscos estimados |
| Capital operacional | Recursos necessários para manter a operação funcionando |

Esses valores não são necessariamente aditivos, porque determinados recursos podem cumprir mais de uma função, enquanto outros possuem restrições de disponibilidade.
Simulador de impacto no ROE
Volume anual negociado
1.000 mi USD

Margem após custos variáveis
30 bps

Despesas fixas anuais
1,5 mi USD

Patrimônio necessário
10 mi USD

Resultado anual antes dos tributosUS$ 1.50 mi

Retorno sobre patrimônio antes dos tributos15.0%

Modelo econômico simplificado. O patrimônio selecionado não corresponde a uma exigência normativa específica.
A regulamentação pode reduzir o retorno sobre o capital de uma fintech mesmo sem alterar diretamente seu spread.

Basta aumentar o patrimônio necessário, os custos de compliance ou a quantidade de recursos imobilizados.

Por outro lado, pode elevar as barreiras de entrada e favorecer instituições maiores, mais capitalizadas e com infraestrutura regulatória madura.
## 25. Heatmap regulatório das entidades brasileiras

| Dimensão | Atlas | ARQ PSAV | Avenia | Woovi |
| --- | --- | --- | --- | --- |
| Licenciamento | 3 | 3 | 3 | 2 |
| Câmbio | 1 | 3 | 3 | 1 |
| AML / KYC | 3 | 3 | 3 | 3 |
| Custódia cripto | 1 | 3 | 2 | 0 |
| Pix | 3 | 1 | 2 | 3 |
| Reporting cambial | 1 | 3 | 3 | 1 |
| Recursos de terceiros | 3 | 3 | 3 | 3 |
| Cross-border | 2 | 3 | 3 | 2 |
| Liquidez e settlement | 3 | 2 | 3 | 3 |
| Terceirização | 2 | 3 | 3 | 2 |

0 · Residual

1 · Baixa

2 · Alta

3 · Muito alta

Avaliação qualitativa da relevância regulatória potencial, não probabilidade de infração ou constatação de irregularidade.
A D.A. PSAV e a Avenia concentram boa parte das questões cambiais porque estão posicionadas na interface entre moeda fiduciária, ativos virtuais e movimentação internacional de valor.
## 26. O que precisaríamos verificar em uma due diligence?
Checklist regulatório institucional
0/14

- [ ] Autorização de funcionamento da Atlas IP e respectivas modalidades
- [ ] Situação regulatória individual da D.A. PSAV
- [ ] Situação regulatória individual da Avenia
- [ ] Autorizações específicas para operações cambiais
- [ ] Enquadramento das operações nos quatro incisos do art. 76-A
- [ ] Contratos entre ARQ, Avenia e Woovi
- [ ] Modelo principal versus agency nas negociações
- [ ] Titularidade jurídica dos ativos dos clientes
- [ ] Fluxo de liquidação das obrigações dos cartões
- [ ] Procedimentos AML, KYC, KYT e Travel Rule
- [ ] Implementação do reporting cambial
- [ ] Parecer jurídico sobre movimentação de recursos de terceiros
- [ ] Parecer tributário sobre incidência de IOF
- [ ] Capital, governança e controles internos
Copiar checklist
Não basta verificar se a empresa possui um CNPJ, se aparece no cadastro do Banco Central ou se declara ser regulada.

É necessário confrontar a atividade efetivamente exercida com o escopo exato das permissões concedidas.
## 27. Teste de conhecimento
Questões respondidas
14/14


**1. Uma instituição de pagamento está automaticamente autorizada a realizar qualquer operação cambial?**

- [ ] Sim
- [x] Não

**Correto**

A autorização de funcionamento e a autorização cambial são dimensões distintas.


**2. Qual resolução disciplina os processos de autorização das SPSAVs?**

- [x] 519
- [ ] 520
- [ ] 521

**Correto**

A 519 trata dos processos de autorização.


**3. Qual resolução disciplina a constituição e o funcionamento das SPSAVs?**

- [ ] 519
- [x] 520
- [ ] 521

**Correto**

A 520 estabelece o regime operacional.


**4. Qual resolução incluiu determinadas operações com ativos virtuais no mercado de câmbio?**

- [ ] 519
- [ ] 520
- [x] 521

**Correto**

A 521 alterou a regulamentação cambial, incluindo o artigo 76-A na Resolução 277.


**5. Uma compra doméstica de USDC com BRL pode integrar o mercado cambial mesmo sem remessa internacional?**

- [x] Sim
- [ ] Não

**Correto**

A negociação de ativos virtuais referenciados em moeda fiduciária está abrangida pelo inciso IV.


**6. Uma stablecoin referenciada em BRL pode ser abrangida pelo inciso IV?**

- [x] Sim
- [ ] Não

**Correto**

O dispositivo não se restringe a moedas fiduciárias estrangeiras.


**7. Uma transferência de BTC de uma PSAV para uma carteira autocustodiada pode integrar o mercado cambial?**

- [x] Sim
- [ ] Não, porque BTC não é stablecoin

**Correto**

O inciso III não se restringe a stablecoins.


**8. A inclusão de uma operação no mercado cambial determina automaticamente a incidência de determinada alíquota de IOF?**

- [ ] Sim
- [x] Não

**Correto**

O enquadramento regulatório e o fato gerador tributário são questões distintas.


**9. A estruturação do cartão global no México afasta automaticamente a regulamentação brasileira?**

- [ ] Sim
- [x] Não

**Correto**

As atividades da PSAV brasileira e a oferta transfronteiriça precisam ser analisadas separadamente.


**10. A Travel Rule exige necessariamente que os dados pessoais sejam publicados na blockchain?**

- [ ] Sim
- [x] Não

**Correto**

As informações podem circular por infraestrutura separada e segura.


**11. Uma PSAV que utiliza o KYC de um parceiro fica automaticamente dispensada de suas próprias responsabilidades de AML?**

- [ ] Sim
- [x] Não

**Correto**

A utilização de terceiros não elimina automaticamente a responsabilidade regulatória da instituição.


**12. Uma empresa que opera regularmente durante um regime de transição possui necessariamente autorização definitiva?**

- [ ] Sim
- [x] Não

**Correto**

É necessário verificar individualmente o status da autorização.


**13. Qual é a principal diferença regulatória entre um fornecedor de software e uma empresa de on-ramp?**

- [ ] A linguagem de programação utilizada
- [x] A participação efetiva na movimentação, negociação e liquidação de recursos
- [ ] A localização dos servidores

**Correto**

O enquadramento depende da atividade efetivamente desempenhada.


**14. Se uma regulamentação aumentar o patrimônio necessário para uma fintech, mantendo seu lucro constante, o que acontece com seu ROE?**

- [ ] Aumenta
- [x] Diminui
- [ ] Permanece constante

**Correto**

O mesmo lucro passa a ser dividido por uma base maior de patrimônio.

## Resultado: 14/14
Refazer teste
## TL;DR — O que você precisa memorizar

| Conceito | Definição |
| --- | --- |
| Lei 12.865 | Marco dos pagamentos |
| Lei 14.286 | Marco cambial |
| Lei 14.478 | Marco dos ativos virtuais |
| Resolução 519 | Autorização de funcionamento |
| Resolução 520 | Funcionamento das PSAVs |
| Resolução 521 | Enquadramento cambial de operações cripto |
| Art. 76-A, I | Transferências e pagamentos internacionais |
| Art. 76-A, II | Obrigações de cartões internacionais |
| Art. 76-A, III | Transferências envolvendo autocustódia |
| Art. 76-A, IV | Negociação de stablecoins fiduciárias |
| AML | Prevenção à lavagem de dinheiro |
| KYT | Monitoramento da natureza das transações |
| Travel Rule | Compartilhamento de informações sobre transferências |
| Regulatory reporting | Prestação de informações ao regulador |
| Nested relationship | Cadeia de intermediação com clientes indiretos |
| Capital regulatório | Recursos próprios exigidos pela regulamentação |
| Regime de transição | Adequação ao novo regime de autorização |

As quatro conclusões estratégicas para o ARQ
01
O on-ramp de stablecoins passou a integrar explicitamente o perímetro cambial.
Isso aumenta a relevância das autorizações da D.A. PSAV e da Avenia.

02
O cartão internacional lastreado em cripto foi expressamente contemplado.
A estrutura mexicana não afasta automaticamente a regulamentação das atividades brasileiras.

03
A arquitetura B2B precisa ser analisada sob a perspectiva de recursos de terceiros.
A relação entre ARQ, Avenia e Woovi precisa possuir fundamento contratual e regulatório adequado.

04
A vantagem competitiva mais sustentável é a eficiência estrutural.
Trading, automação, liquidez, settlement e eficiência de capital podem continuar gerando valor mesmo com maior convergência regulatória.

A frase mais importante desta etapa é:

O Banco Central não precisa transformar uma stablecoin em moeda estrangeira para incluir sua negociação e utilização no mercado de câmbio. Basta regulamentar a atividade financeira realizada com esse instrumento, dentro de sua competência legal.

Essa é a mudança de paradigma que precisamos compreender para analisar o futuro das fintechs de câmbio baseadas em cripto no Brasil.
Fontes normativas principais
- Resolução BCB 519 — Autorização
- Resolução BCB 520 — Funcionamento
- Resolução BCB 521 — Câmbio
- Resolução BCB 277 — Regulamentação cambial consolidada
Limitações da análise: consultei as fontes normativas do BCB para esta etapa, mas não revalidei individualmente as autorizações das empresas, seus contratos privados ou todas as alterações normativas posteriores. Os simuladores e as arquiteturas tecnológicas são construções didáticas, não informações internas confirmadas do ARQ.

Próxima etapa · 9/10

**Regulação internacional, tributação e arbitragem regulatória**

GENIUS Act, Stripe/Bridge, Gibraltar, México, IOF, tributação de stablecoins, preços de transferência, substância econômica, estruturas offshore e a sustentabilidade das vantagens competitivas do ARQ perante bancos tradicionais.
Avançar

---

## Apêndice editorial — reconstruções dos elementos visuais

Os diagramas e fórmulas abaixo são reconstruções didáticas do texto recebido, não novos dados nem reprodução dos widgets interativos.

```mermaid
flowchart LR
 A[BRL] --> B[Câmbio] --> C[USD] --> D[Pagamento]
 E[BRL] --> F[Remessa] --> G[Conta USD] --> H[Cartão]
 I[BRL] --> J[On-ramp] --> K[Stablecoin] --> L[Cartão]
```

```mermaid
flowchart LR
 A[Cliente argentino] --> B[ARQ internacional] --> C[Avenia] --> D[Woovi] --> E[Banco brasileiro] --> F[Beneficiário brasileiro]
```

```mermaid
flowchart LR
 A[PSAV A] -->|Tokens| B[Blockchain] --> C[PSAV B]
 A -->|Dados| D[Canal seguro] --> C
```

### Simuladores

- Enquadramento regulatório: preservado o cenário selecionado no texto; as demais opções do widget não foram fornecidas.
- Competitividade: reconstrução compatível com os resultados exibidos: poder de compra = BRL / (cotação × (1 + spread) × (1 + tributação) × (1 + custo regulatório)). Vantagem relativa = poder de compra stablecoin / poder de compra bancário − 1.
- ROE: resultado antes dos tributos = volume anual × margem em bps / 10.000 − despesas fixas; ROE = resultado / patrimônio.

Os limites dos controles interativos não estavam presentes no texto recebido. As referências abreviadas de fontes foram mantidas conforme recebidas, sem revalidação normativa.
