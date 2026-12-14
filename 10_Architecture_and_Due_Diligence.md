# ARQ Education — Etapa 10/10
Progresso do programa
100%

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

# Arquitetura consolidada, riscos e due diligence
Objetivo: reunir todo o conhecimento das nove etapas anteriores para reconstruir o ARQ como uma instituição financeira global, compreender seus economics, identificar seus pontos de fragilidade e avaliar sua tese de negócio sob a perspectiva de um banco de investimento.

Você acertou também as 15 questões da etapa anterior. Nesta última etapa, vamos deixar de estudar os componentes isoladamente e passar a analisar o sistema como um todo.

A ideia é que, ao terminar, você consiga conduzir uma discussão técnica, financeira e regulatória com os executivos do ARQ, da Avenia ou de um banco interessado em desenvolver um produto concorrente.
## 1. O que o ARQ realmente é?
Do ponto de vista do consumidor, o ARQ é uma conta internacional que permite comprar dólares digitais, realizar transferências e gastar no exterior.

Do ponto de vista institucional, é uma combinação de sete negócios.

Digital banking
Interface, onboarding, relacionamento e distribuição.

Foreign exchange & trading
Conversão de ativos, precificação, execução e liquidez.

Digital asset custody
Custódia, controle patrimonial e ledger dos clientes.

Card issuing program
Programa internacional de cartões e pagamentos.

Global treasury
Funding, inventário, hedge e liquidação.

Stablecoin distribution
Distribuição de USDs e integração com a Bridge.

Regulated financial infrastructure
Licenciamento, compliance, reporting e governança.

O aplicativo é apenas a camada visível de uma infraestrutura financeira muito mais complexa.
## 2. A arquitetura consolidada
Reconstrução funcional consolidada. Linhas tracejadas indicam integrações ou rotas específicas não confirmadas. Linhas contínuas representam relações funcionais gerais, não necessariamente contratos diretos ou fluxos de dinheiro.
O diferencial dessa arquitetura é a possibilidade de desacoplar a originação do cliente, a execução financeira, a custódia, a emissão monetária e a liquidação dos pagamentos.

Cada componente pode ser desenvolvido internamente ou contratado de um parceiro especializado.
## 3. As entidades e suas responsabilidades

| Entidade | Jurisdição | Função principal |
| --- | --- | --- |
| Atlas Brasil ARQ IP | 🇧🇷 Brasil | Pagamentos fiduciários e Pix |
| D.A. PSAV | 🇧🇷 Brasil | Intermediação de ativos virtuais |
| Avenia | 🇧🇷 Brasil | Ramp, liquidez e conversão |
| Woovi | 🇧🇷 Brasil | Infraestrutura de pagamentos |
| DA Global | 🇬🇮 Gibraltar | Trading OTC e serviços DLT |
| Pier 5 | 🇲🇽 México | Contraparte contratual do cartão global |
| Bridge | 🇺🇸 EUA | Emissão e resgate de USDs |
| Circle | 🇺🇸 EUA | Emissão de USDC, potencial instrumento de liquidez |
| Lead Bank | 🇺🇸 EUA | Infraestrutura bancária associada às reservas |
| BNY Mellon | 🇺🇸 EUA | Custódia e administração financeira |
| BlackRock | 🇺🇸 EUA | Gestão de ativos associados às reservas |
| Mastercard | 🌐 Global | Rede internacional de cartões |
| Oslo Capital DTVM | 🇧🇷 Brasil | Distribuição de investimentos |

Nem todas pertencem ao grupo econômico ARQ. Algumas são subsidiárias, outras são fornecedoras de infraestrutura e outras são contrapartes financeiras independentes.

Essa distinção é fundamental para entender o risco de crédito e a responsabilidade jurídica de cada participante.
## 4. Os quatro fluxos de uma operação financeira
Uma das principais conclusões de todo o nosso estudo é que uma operação financeira não possui apenas um fluxo.
Money flow

Movimentação de moeda fiduciária.
BRL via Pix, USD bancário, settlement.

Asset flow

Movimentação e titularidade dos ativos financeiros.
USDC, USDs, inventário, reservas.

Information flow

Movimentação de informações e registros.
RFQ, ledger, authorization, clearing, reporting.

Legal flow

Constituição, transferência e extinção de direitos e obrigações.
Contratos, propriedade, créditos, garantias.

Esses quatro fluxos não precisam ocorrer simultaneamente.

Uma compra com cartão pode ser autorizada instantaneamente, registrada no ledger em segundos, apresentada no clearing horas depois e liquidada financeiramente no dia seguinte.

A obrigação jurídica pode surgir antes da movimentação efetiva dos ativos.
## 5. Reconstrução end-to-end de uma operação
Vamos acompanhar um cliente que deposita R$ 10.000, compra dólares digitais, realiza uma compra internacional de US$ 500 e posteriormente resgata todo o saldo restante.

Premissas iniciais: USD/BRL de R$ 5,00, stablecoin no peg, ausência de taxas e spreads para simplificar.
Simulador do ciclo financeiro
7/7

1234567
Saque via Pix
Os reais são transferidos de volta à conta bancária do cliente.
Participantes funcionais: Atlas IP / infraestrutura Pix
Saldo BRLR$ 0

USDs disponíveis0

USDs reservados0

Consumo internacional contabilizadoUS$ 500

Valor devolvido ao banco do cliente
R$ 7.500

Anterior
Próximo
Sequência didática. Os mecanismos efetivos de custódia, débito e liquidação do cartão ARQ podem ser diferentes.
O cliente consumiu o equivalente a R$ 2.500 no exterior e recuperou R$ 7.500.

Mas, durante todo esse processo, não foi necessariamente preciso realizar uma remessa bancária internacional individualizada em seu nome.

A infraestrutura pode operar com inventário, prefunding, internalização e liquidação agregada.
## 6. Reconstrução dos balanços
Vamos considerar uma versão simplificada da arquitetura, na qual os ativos dos clientes estão integralmente cobertos por stablecoins mantidas em custódia.
Camada 1 — Cliente
Ativo econômico2.000 USDs
Saldo disponível

Patrimônio equivalenteR$ 10.000
Ao câmbio inicial

Camada 2 — Cobertura patrimonial da custódia
Ativos custodiados2.000 USDs

Direitos dos clientes2.000 USDs

Camada 3 — Emissor da stablecoin
Reservas fiduciáriasUS$ 2.000

Tokens emitidos2.000 USDs

Representação econômica, não demonstração contábil oficial. Ativos segregados de clientes podem não integrar o balanço patrimonial próprio do custodiante.
Observe que não existem US$ 6.000 de riqueza nessa estrutura.

Existem diferentes registros e direitos econômicos associados aos mesmos US$ 2.000 de valor subjacente.

Somar reservas, tokens emitidos e saldos dos clientes como se fossem ativos independentes produziria dupla ou tripla contagem.
## 7. A distinção entre três tipos de inventário

| Inventário | Proprietário econômico | Finalidade |
| --- | --- | --- |
| Customer assets | Clientes | Cobertura dos saldos custodiados |
| House inventory | Instituição | Trading, execução e market making |
| Settlement inventory | Conforme titularidade contratual | Cumprimento de obrigações financeiras |

Essa separação é absolutamente crítica.

Se o ARQ possui US$ 300 milhões em ativos custodiados de clientes, isso não significa que tenha US$ 300 milhões de capital próprio disponível para financiar suas operações.

Da mesma forma, a tesouraria não deveria utilizar livremente ativos segregados de clientes para cobrir déficits de liquidez próprios.
## 8. O sistema nervoso central: reconciliação
Uma fintech dessa natureza precisa conciliar continuamente diferentes fontes de verdade.
Bank statements
Saldos fiduciários

Blockchain
Saldos on-chain

Custodian records
Ativos custodiados

Customer ledger
Direitos dos clientes

Trading records
Execuções e posições

Card clearing
Obrigações do cartão

Reconciliation Engine
Matching · Break detection · Exception management

Matched

Break

Simulador de cobertura dos clientes
Direitos dos clientes
US$ 100 mi

Ativos de clientes em wallets próprias da operação
US$ 65 mi

Ativos de clientes em custodiante externo
US$ 35 mi

Ativos a receber de contrapartes
US$ 5 mi

Inventário próprio da instituição
US$ 10 mi

Direitos dos clientes
US$ 100 mi

Ativos de clientes efetivamente disponíveis
US$ 100 mi

Cobertura patrimonial disponível100.0%

Excedente / déficitUS$ 0.0 mi

US$ 5 mi a receber e US$ 10 mi de inventário próprio não foram incluídos na cobertura disponível. O modelo pressupõe titularidade correta, ausência de gravames e nenhuma dupla contagem.
Um recebível de uma contraparte pode ser um ativo contabilmente válido, mas não necessariamente está disponível para atender um saque imediato.

Essa é a diferença entre cobertura contábil, cobertura patrimonial e liquidez efetiva.
## 9. Como o ARQ ganha dinheiro?
Podemos identificar seis fontes potenciais de receita.

| Fonte | Driver econômico | Natureza |
| --- | --- | --- |
| Spread cambial e cripto | Volume convertido | Transacional |
| Interchange | Volume gasto no cartão | Transacional |
| Reserve revenue sharing | Estoque de stablecoins | Recorrente |
| Serviços premium | Clientes pagantes | Recorrente |
| Distribuição de investimentos | AUM e produtos distribuídos | Recorrente/transacional |
| Infraestrutura B2B | Volume e serviços institucionais | Contratual |

O spread é a fonte mais intuitiva. Mas a combinação de interchange e uma eventual participação na receita das reservas pode transformar significativamente os economics do produto.

As receitas efetivas, suas margens e os contratos de compartilhamento não foram confirmados.
## 10. A economia de um único cliente
Imagine um cliente que mantenha saldo médio de US$ 5.000, converta US$ 20.000 por ano e gaste US$ 12.000 no cartão.
Unit economics anual
Saldo médio
US$ 5.000

Volume convertido anualmente
US$ 20.000

Gasto anual no cartão
US$ 12.000

Margem líquida de execução
50 bps

Interchange líquido retido
80 bps

Yield das reservas
4%

Participação efetiva na receita das reservas
40%

Outros custos variáveis anuais por cliente
80 USD

Trading spread
US$ 100.00

Interchange
US$ 96.00

Reserve revenue
US$ 80.00

Receita líquida das três fontesUS$ 276.00

Margem de contribuição anualUS$ 196.00

Modelo hipotético antes de CAC, despesas fixas e impostos. Pressupõe que o saldo médio esteja integralmente representado por stablecoins elegíveis à receita das reservas.
Experimente zerar o spread.

O cliente ainda pode ser rentável graças ao cartão e à eventual receita das reservas.

Isso explica por que uma fintech pode oferecer conversão cambial extremamente competitiva: o objetivo pode ser maximizar a rentabilidade do relacionamento completo, e não de cada operação isoladamente.
## 11. O P&L consolidado do negócio
Vamos agora extrapolar o modelo para uma fintech de escala relevante.
Simulador financeiro consolidado
Todos os parâmetros são editáveis e hipotéticos.Clientes ativos
500 mil

Saldo médio por cliente
600 USD

Volume anual convertido por cliente
6.000 USD

Gasto anual no cartão por cliente
4.000 USD

Monetização e custos
Margem líquida de trading
35 bps

Interchange líquido
60 bps

Yield efetivamente retido sobre saldos
1.5%

Outros custos variáveis por cliente
20 USD/ano

Despesas fixas anuais
12 mi USD

Capital próprio
30 mi USD

Tributação efetiva hipotética
25%

Saldos médios agregadosUS$ 300 mi

Volume anual convertidoUS$ 3.00 bi

Demonstração de resultado simplificada
Trading

US$ 10.50 mi

Interchange

US$ 12.00 mi

Receita das reservas

US$ 4.50 mi

Receita líquida das fontes modeladas

US$ 27.00 mi

Outros custos variáveis

−US$ 10.00 mi

Despesas fixas

−US$ 12.00 mi

Resultado antes dos tributos

US$ 5.00 mi

Tributos sobre lucro

−US$ 1.25 mi

Lucro líquido estimadoUS$ 3.75 mi

ROE12.5%

Margem líquida13.9%

Receita anual por clienteUS$ 54.00

Restaurar cenário-baseNão representa demonstrações financeiras ou projeções reais do ARQ. Exclui perdas extraordinárias, custos financeiros não incorporados às margens, efeitos contábeis e outras receitas.
Esse modelo permite compreender por que a escala é tão importante.

O custo de desenvolver um ledger, integrar a Mastercard, obter licenças e construir uma infraestrutura de compliance pode ser elevado, mas parte relevante desse custo pode ser diluída conforme a base de clientes cresce.
## 12. O flywheel do negócio
Ciclo de crescimento potencial. Depende de margens positivas, retenção de clientes e capacidade operacional.
Existe também um flywheel especificamente relacionado ao trading.

Mais clientes geram mais fluxo bilateral, que pode aumentar a internalização, reduzir a necessidade de execução externa, melhorar os spreads e atrair mais clientes.

Esse mecanismo é semelhante ao encontrado em mesas de market making e plataformas de electronic trading.
## 13. A arquitetura tecnológica ideal
Pensando na infraestrutura que você desenvolve no Itaú BBA, podemos representar o ARQ como uma arquitetura orientada a serviços financeiros especializados.
Mobile App / API Gateway / BFF

Customer & KYC

Payment Engine

RFQ / Pricer

Card Processing

Financial Ledger

Double-entry · Holds · Balances · Audit trail

Execution Engine

Position Manager

Hedge Engine

Treasury Engine

Custody Engine

Settlement Engine

Integration Layer
FIX · REST · WebSocket · Blockchain RPC · Webhooks
Banks / Pix

Avenia / LPs

Exchanges

Bridge

Custodians

Card Network

Serviços transversaisRisk Management

AML / Sanctions

Reconciliation

Regulatory Reporting

Observability

Accounting

Arquitetura de referência proposta para esse modelo de negócio. Não representa a implementação interna conhecida do ARQ.
O componente mais crítico não é necessariamente o execution engine.

É o financial ledger, porque ele representa os direitos dos clientes, os bloqueios de saldo, as obrigações pendentes e os eventos financeiros que precisam ser reconciliados com os sistemas externos.

Uma execução duplicada pode produzir uma perda de trading. Um erro sistêmico no ledger pode comprometer a integridade patrimonial de toda a instituição.
## 14. Os invariantes financeiros
Em engenharia de software, um invariante é uma propriedade que deve permanecer verdadeira independentemente da sequência de eventos.

Em uma fintech financeira, alguns invariantes são especialmente importantes.

| Invariante | Objetivo |
| --- | --- |
| Double-entry balance | Débitos e créditos devem fechar por moeda e entidade |
| Customer asset coverage | Ativos elegíveis devem cobrir os direitos dos clientes |
| No double spending | Um saldo reservado não pode ser gasto novamente |
| Idempotency | Uma mesma operação não pode ser contabilizada duas vezes |
| Position consistency | Posições devem refletir execuções e movimentações |
| Legal entity isolation | Recursos de entidades distintas não podem ser confundidos |
| Settlement completeness | Obrigações devem ser liquidadas ou permanecer registradas |
| Auditability | Todo lançamento deve possuir origem rastreável |

Por exemplo, receber duas vezes o mesmo webhook de confirmação de um Pix não pode produzir dois créditos na conta do cliente.

A arquitetura precisa lidar com entrega duplicada de mensagens, eventos fora de ordem, indisponibilidade de contrapartes e falhas parciais de settlement.
## 15. Verticalização: construir ou contratar?
Uma das decisões estratégicas mais importantes para o ARQ é determinar quais componentes devem ser próprios.

| Componente | Terceirizar | Verticalizar |
| --- | --- | --- |
| On-ramp | Menor complexidade inicial | Maior controle de margem |
| Pix | Integração rápida | Controle da perna fiduciária |
| Trading | Liquidez pronta | Internalização e hedge próprios |
| Stablecoin | Utilizar USDC | Customização e potencial receita |
| Custódia | Especialização externa | Maior controle operacional |
| Cartão | Programa patrocinado | Maior controle do interchange |
| Compliance | Ferramentas especializadas | Controle e governança próprios |

A evolução societária identificada nas etapas anteriores é compatível com uma estratégia de verticalização seletiva.

O ARQ pode aumentar o controle sobre originação, pagamentos, intermediação e monetização, mantendo parceiros especializados em emissão de stablecoins, rede de cartões e outros serviços.

A Avenia apresenta uma lógica potencialmente semelhante na integração entre ramp e infraestrutura Pix da Woovi, embora a situação definitiva do controle societário precise ser verificada.
## 16. O mapa completo de riscos

| Risco | Ramp | Trading | Custódia | Cartão | Emissão |
| --- | --- | --- | --- | --- | --- |
| Mercado | 2 | 3 | 1 | 1 | 1 |
| Liquidez | 3 | 3 | 3 | 3 | 3 |
| Contraparte | 3 | 3 | 3 | 3 | 2 |
| Settlement | 3 | 3 | 2 | 3 | 2 |
| Operacional | 3 | 3 | 3 | 3 | 3 |
| Custódia | 2 | 2 | 3 | 1 | 3 |
| Regulatório | 3 | 3 | 3 | 3 | 3 |
| Tributário | 3 | 2 | 2 | 3 | 2 |
| AML / sanções | 3 | 3 | 3 | 3 | 3 |
| Fraude | 3 | 2 | 3 | 3 | 2 |
| Tecnológico | 3 | 3 | 3 | 3 | 3 |
| Concentração | 2 | 2 | 3 | 3 | 3 |

0 · Residual

1 · Baixo

2 · Alto

3 · Muito alto

Relevância potencial de cada risco antes de mitigadores. Avaliação qualitativa, não mensuração de risco residual do ARQ.
A principal complexidade é que os riscos não são independentes.

Um problema regulatório pode provocar uma corrida por saques, que gera uma crise de liquidez, que exige venda de ativos, que produz perdas financeiras e eventualmente compromete a solvência.
## 17. Stress test — corrida por resgates
Imagine que uma fintech mantenha US$ 300 milhões em direitos de clientes integralmente cobertos por stablecoins.

Uma notícia negativa provoca uma demanda extraordinária por resgates.
Liquidity stress test — horizonte de 24h
Direitos dos clientes
300 mi USD

Clientes solicitando resgate (% dos saldos)
60%

Liquidez imediata em fiat
10%

Capacidade adicional de resgate com emissor
5%

Capacidade adicional de venda no mercado
10%

Desconto na venda secundária
3%

Demanda por resgates
US$ 180.00 mi

Liquidez mobilizável
US$ 74.10 mi

Déficit de liquidezUS$ 105.90 mi

Perda na venda necessáriaUS$ 0.90 mi

A instituição não consegue atender integralmente à demanda no horizonte considerado, mesmo que seus ativos sejam suficientes em condições normais.

Simular corrida durante indisponibilidade do emissorModelo hipotético de conversão para fiat. As fontes de liquidez são distintas, sem dupla contagem, e pressupõem autorização jurídica para sua utilização.
O fato de uma stablecoin possuir 100% de lastro não garante que uma fintech distribuidora consiga transformar todos os tokens em moeda fiduciária dentro de 24 horas.

Existem duas camadas diferentes de risco de liquidez: a do emissor e a do distribuidor.
## 18. Stress test — risco de mercado e depeg
Imagine que a tesouraria possua US$ 20 milhões em inventário próprio de stablecoins, integralmente protegido contra variação do USD/BRL por meio de derivativos.

Ainda assim, a stablecoin pode perder seu peg.
Inventário próprio
20 mi USD

Preço final da stablecoin
0.97 USD

Hedge cambial
100%

Variação do USD/BRL
-5%

Patrimônio inicial
10 mi USD

P&L do inventário
US$ -1.570 mi

P&L do hedge
US$ 1.000 mi

P&L combinadoUS$ -0.570 mi

Impacto sobre patrimônio-5.70%

P&L medido em BRL e convertido para USD pela cotação inicial. Exclui carry, basis dos derivativos, margem e custos de execução.
Esse é um exemplo clássico de basis risk.

A instituição protegeu sua exposição cambial, mas o instrumento utilizado no hedge não protege integralmente o risco específico da stablecoin.
## 19. Os pontos únicos de falha
Uma arquitetura modular permite especialização, mas também pode produzir dependências críticas.

| Evento | Consequência potencial |
| --- | --- |
| Avenia indisponível | Interrupção dos fluxos que dependem de sua infraestrutura |
| Atlas IP indisponível | Comprometimento da movimentação fiduciária local |
| Bridge suspende resgates | Dificuldade de conversão primária de USDs |
| Custodiante indisponível | Impossibilidade de movimentar determinados ativos |
| Blockchain congestionada | Atrasos nas transferências on-chain |
| Emissor do cartão suspende programa | Interrupção dos pagamentos internacionais |
| Ledger inconsistente | Perda de confiabilidade dos saldos |
| Licença restringida | Necessidade de reestruturar ou suspender atividades |

A redundância mais difícil não é tecnológica.

É a redundância jurídica e financeira.

Substituir uma API pode levar dias. Substituir um emissor de cartão, migrar a custódia ou contratar uma nova infraestrutura financeira regulada pode levar meses.
## 20. Due diligence: fatos versus hipóteses
Depois de toda a investigação, precisamos separar rigorosamente o que identificamos em documentação pública do que inferimos a partir da lógica econômica.
Identificado em documentação pública

Existência da Atlas IP, D.A. PSAV, DA Global e Pier 5; integração Avenia/Woovi em determinados fluxos internacionais; USDs associado à Bridge; estrutura de reservas divulgada; programa Mastercard; arcabouço regulatório brasileiro.

Inferências economicamente plausíveis

Internalização de fluxo, inventário próprio, agregação de liquidez, hedge centralizado, prefunding, settlement agregado, verticalização para captura de margem.

Não confirmado

Revenue sharing com Bridge, P&L por entidade, rota exata das operações brasileiras, issuer of record, titularidade das wallets, settlement efetivo em stablecoins, autorizações cambiais individuais e contratos intercompany.

Essa separação é o que distingue uma boa análise de arquitetura financeira de uma narrativa especulativa.
## 21. As perguntas que eu faria aos executivos do ARQ
Se você estivesse em uma reunião institucional com o CEO, CFO, CTO e responsável por compliance do ARQ, estas seriam as perguntas prioritárias.
Checklist de due diligence institucional
0/25

Trading & Liquidity
- [ ] Qual entidade atua como principal nas operações de conversão?
- [ ] Qual percentual do fluxo é internalizado?
- [ ] Quais são os principais LPs e venues?
- [ ] Como são gerenciados inventário, hedge e exposição cambial?
- [ ] Qual é o custo efetivo de execução em bps?

Treasury & Custody
- [ ] Quem possui a titularidade jurídica dos USDs dos clientes?
- [ ] Onde estão as wallets e quem controla as chaves?
- [ ] Como é comprovada a segregação patrimonial?
- [ ] Quais são os limites de resgate e liquidez intraday?
- [ ] Como são conciliados ledger, blockchain, custodiantes e bancos?

Card & Settlement
- [ ] Quem é o issuer of record e o BIN sponsor?
- [ ] Qual entidade possui a obrigação de settlement?
- [ ] Qual ativo é efetivamente utilizado na liquidação?
- [ ] Existe prefunding ou colateralização do programa?
- [ ] Qual percentual do interchange permanece com o ARQ?

Economics
- [ ] Existe compartilhamento da receita das reservas com a Bridge?
- [ ] Qual é a margem de contribuição por cliente?
- [ ] Qual é o CAC e o prazo de recuperação?
- [ ] Qual é a distribuição da receita entre trading, cartão e outros produtos?
- [ ] Qual é o retorno sobre o capital próprio?

Legal & Regulatory
- [ ] Quais entidades possuem autorização definitiva e cambial?
- [ ] Qual é o enquadramento jurídico de cada fluxo no art. 76-A?
- [ ] Qual é o fundamento tributário para o tratamento do IOF?
- [ ] Como são remuneradas as entidades offshore?
- [ ] Quais são os direitos dos clientes em caso de insolvência?
Copiar roteiro de due diligence
As respostas a essas 25 perguntas permitiriam transformar nossa reconstrução conceitual em uma análise institucional fundamentada em dados.
## 22. ARQ versus uma instituição financeira tradicional
Agora podemos comparar os dois modelos sem olhar apenas para a cotação oferecida ao cliente.

| Dimensão | ARQ / fintech cripto | Banco tradicional |
| --- | --- | --- |
| Ativo monetário | Stablecoin | Depósito bancário |
| Infraestrutura | Blockchain e APIs | Sistemas bancários e APIs |
| Execução | OTC, exchanges e LPs | Mesas FX e contrapartes |
| Settlement | Fiat e potencialmente on-chain | Bancos correspondentes e sistemas financeiros |
| Funding | Capital, parceiros e recursos próprios | Depósitos e mercado financeiro |
| Receita | Spread, cartão e potencial reserve yield | Spread, cartão, NII e serviços |
| Capital regulatório | Conforme entidades e atividades | Regime prudencial bancário |
| Distribuição | Digital e especializada | Base ampla e multicanal |
| Operação 24/7 | Potencialmente nativa | Dependente da infraestrutura |
| Proteção patrimonial | Conforme contratos e segregação | Conforme regime bancário e produto |

O banco possui uma vantagem estrutural particularmente importante: acesso a funding fiduciário, capital e infraestrutura regulatória já estabelecida.

A fintech possui outra: pode construir sua arquitetura desde o início sem depender integralmente dos sistemas legados.

Nenhuma dessas vantagens é necessariamente permanente.
## 23. Como eu avaliaria a oportunidade para o Itaú
Considerando sua experiência em electronic trading e a infraestrutura de execução cripto que você vem desenvolvendo no Itaú BBA, vejo três estratégias institucionais possíveis.
Estratégia ATornar-se fornecedor de liquidez para fintechs

Oferecer RFQ institucional, conversão BRL/stablecoin, hedge e settlement para empresas como ARQ e Avenia.
Monetização: spread B2B e serviços financeiros.

Estratégia BDesenvolver uma conta internacional baseada em stablecoins

Integrar trading cripto, custódia, Pix e cartões à distribuição do banco.
Monetização: relacionamento completo com o cliente.

Estratégia CConstruir infraestrutura financeira como serviço

Disponibilizar APIs de liquidez, pagamentos, custódia, conversão e liquidação para outras instituições.
Monetização: infraestrutura B2B e escala institucional.

Comparação estratégica interativa
Ajuste a importância de cada critério para visualizar qual estratégia apresenta maior aderência.
Velocidade de implementação
8/10

Potencial de receita
8/10

Simplicidade regulatória
7/10

Aderência à infraestrutura existente
10/10

Eficiência de capital
8/10

Potencial estratégico de longo prazo
9/10

## 1. A — Liquidity provider institucional

7.86

Ver notas por critério

## 2. C — Infraestrutura financeira B2B

7.40

Ver notas por critério

## 3. B — Conta internacional própria

6.92

Ver notas por critério

Notas atribuídas qualitativamente para fins de discussão estratégica. Não representam um business case interno do Itaú.
A estratégia A me parece o ponto de entrada mais natural para a infraestrutura de uma mesa de trading institucional.

A estratégia C representa uma evolução possível dessa capacidade, enquanto a B exige maior integração com varejo, produtos, cartões e distribuição.

A vantagem de começar pela liquidez é que ela pode monetizar uma competência já desenvolvida sem exigir que o banco replique imediatamente toda a arquitetura comercial do ARQ.
## 24. Indicadores que eu monitoraria
Se estivesse acompanhando esse negócio mensalmente, estes seriam os principais KPIs.

| KPI | O que mede |
| --- | --- |
| MAU | Clientes ativos mensais |
| Average balance | Saldo médio por cliente |
| Trading volume | Volume financeiro convertido |
| Card TPV | Volume total gasto no cartão |
| Net trading spread | Margem efetiva de execução |
| Internalization rate | Percentual de fluxo compensado internamente |
| Net interchange | Receita líquida sobre gastos no cartão |
| Effective reserve yield | Receita efetivamente retida sobre saldos |
| ARPU | Receita média por cliente |
| CAC | Custo de aquisição |
| LTV/CAC | Retorno econômico da aquisição |
| Contribution margin | Receita menos custos variáveis |
| Liquidity coverage | Capacidade de atender saídas |
| Reconciliation breaks | Divergências patrimoniais e operacionais |
| Settlement failures | Falhas de liquidação |
| ROE | Retorno sobre patrimônio próprio |

Os quatro indicadores que considero mais interessantes para entender a qualidade econômica desse modelo são saldo médio por cliente, margem de contribuição, taxa de internalização e ROE.

Eles ajudam a distinguir uma fintech que apenas cresce em volume de uma infraestrutura financeira que efetivamente cria valor econômico.
## 25. Avaliação estratégica consolidada
Avaliação conceitual do modelo de negócio, não da execução comprovada do ARQPotencial de escalabilidade

9.0

Diversificação potencial de receitas

8.5

Eficiência tecnológica potencial

9.0

Potencial de expansão internacional

9.0

Defensabilidade competitiva

7.0

Resiliência à convergência tributária

6.5

Independência de fornecedores críticos

4.5

Simplicidade regulatória

3.0

Simplicidade operacional

4.0

Transparência pública para due diligence

5.0

Escala subjetiva de 0 a 10, em que valores maiores são mais favoráveis. Não constitui rating de crédito, valuation ou avaliação de compliance.
O modelo possui grande potencial econômico e tecnológico, mas sua complexidade regulatória e a dependência de múltiplas contrapartes não devem ser subestimadas.

O principal desafio é escalar sem perder controle sobre a integridade patrimonial, a liquidez e a responsabilidade jurídica de cada entidade.

## 26. Exame final — ARQ Education
Este teste consolida o conhecimento das dez etapas, desde a natureza do dinheiro até a arquitetura institucional completa.
Exame de conclusão
20/20

**1. Um cliente possui 10.000 USDs no aplicativo. Isso significa necessariamente que possui um depósito bancário de US$ 10.000?**

Sim

Não

**Correto**
O saldo representa um direito cuja natureza depende do ativo e dos contratos.

**2. Uma transferência entre dois clientes custodiados pela mesma fintech exige necessariamente uma transação on-chain?**

Sim

Não

**Correto**
Pode ser realizada exclusivamente no ledger interno.

**3. Uma stablecoin possui US$ 100 milhões em reservas e US$ 100 milhões em circulação. Isso garante liquidez imediata para todos os resgates?**

Sim

Não

**Correto**
Solvência e liquidez são dimensões diferentes.

**4. Todo on-ramp exige emissão de novas stablecoins?**

Sim

Não

**Correto**
Pode utilizar tokens existentes em inventário ou adquiridos no mercado secundário.

**5. Qual é a principal função econômica da Avenia no modelo estudado?**

Emitir dólares americanos

Fornecer infraestrutura de conversão, liquidez e pagamentos

Operar a rede Mastercard

**Correto**
A Avenia abstrai a complexidade da execução e da liquidação entre fiat e cripto.

**6. Uma mesa compra 100.000 USDC a R$ 4,99 e vende a R$ 5,01. Qual o spread bruto capturado?**

R$ 200

R$ 2.000

R$ 20.000

**Correto**
100.000 × R$ 0,02 = R$ 2.000.

**7. Uma mesa com hedge cambial integral possui necessariamente stablecoins suficientes para atender saques?**

Sim

Não

**Correto**
Hedge econômico não substitui rebalancing e liquidez física.

**8. Qual evento do cartão normalmente consolida os dados financeiros da transação apresentada?**

Authorization

Clearing

Onboarding

**Correto**
O clearing estabelece os dados e obrigações a liquidar conforme as regras da rede.

**9. O estabelecimento precisa receber USDs para que o cliente possa gastar USDs?**

Sim

Não

**Correto**
A infraestrutura emissora pode converter e liquidar em fiat.

**10. A Mastercard é necessariamente a instituição que custodia os ativos dos clientes?**

Sim

Não

**Correto**
A Mastercard atua como rede e infraestrutura de pagamentos, não necessariamente como custodiante.

**11. US$ 300 milhões em ativos de clientes equivalem a US$ 300 milhões de capital próprio da fintech?**

Sim

Não

**Correto**
Ativos custodiados e patrimônio próprio são conceitos distintos.

**12. A licença de uma entidade em Gibraltar é automaticamente válida no Brasil?**

Sim

Não

**Correto**
As permissões regulatórias possuem perímetros jurisdicionais próprios.

**13. Qual resolução do BCB incluiu determinadas operações cripto no mercado cambial?**

519

520

521

**Correto**
A Resolução 521 alterou a regulamentação do mercado de câmbio.

**14. A classificação cambial de uma operação pelo BCB cria automaticamente um fato gerador de IOF?**

Sim

Não

**Correto**
A incidência tributária exige fundamento legal próprio.

**15. Uma stablecoin referenciada em USD pode produzir ganho tributável em BRL?**

Sim

Não

**Correto**
A variação cambial pode produzir ganho quando realizado.

**16. Qual é o objetivo da FAR Analysis?**

Calcular o peg de uma stablecoin

Analisar funções, ativos e riscos para fins de preços de transferência

Calcular o interchange

**Correto**
A remuneração intercompany precisa refletir a realidade econômica.

**17. Uma fintech possui US$ 300 milhões em reservas remuneradas a 4% e recebe hipoteticamente 50% dessa receita. Qual seria sua receita bruta anual, antes de custos?**

US$ 600 mil

US$ 6 milhões

US$ 12 milhões

**Correto**
300 milhões × 4% × 50% = US$ 6 milhões.

**18. Uma fintech possui US$ 100 milhões em direitos de clientes e US$ 90 milhões em ativos segregados disponíveis. Possui ainda US$ 10 milhões a receber. Qual a cobertura imediatamente disponível?**

90%

100%

110%

**Correto**
Recebíveis ainda não liquidados não são ativos imediatamente disponíveis.

**19. Qual componente tecnológico deve representar de maneira consistente os direitos dos clientes e os bloqueios de saldo?**

Market data aggregator

Financial ledger

Pricing engine

**Correto**
O ledger financeiro é o registro central dos direitos e obrigações.

**20. Qual vantagem competitiva tende a ser mais sustentável após a convergência regulatória?**

Ausência temporária de tributação

Estrutura societária offshore por si só

Eficiência estrutural de execução, funding, pagamentos e settlement

**Correto**
A eficiência estrutural pode sobreviver à eliminação de diferenças regulatórias.

Domínio conceitual completo
Excelente compreensão dos fundamentos e das relações entre as diferentes camadas financeiras.Refazer exame

## TL;DR — O consolidado das dez etapas

| Etapa | Principal aprendizado |
| --- | --- |
| 1. Dinheiro | Saldo, ativo, custódia e lastro são conceitos distintos. |
| 2. Stablecoins | Emissão e resgate conectam tokens a reservas fiduciárias. |
| 3. Ramp | Avenia conecta sistemas fiduciários e cripto por meio de liquidez e execução. |
| 4. Trading | Spread, internalização, inventário e hedge determinam os economics da conversão. |
| 5. Cartões | Authorization, clearing e settlement são eventos diferentes. |
| 6. Tesouraria | Exposição econômica, liquidez física e obrigações precisam ser gerenciadas separadamente. |
| 7. Entidades | Cada pessoa jurídica possui responsabilidades, patrimônio e permissões próprias. |
| 8. Brasil | Stablecoins e determinados fluxos cripto integram o perímetro cambial regulado. |
| 9. Internacional | Licenciamento, tributação e substância econômica atravessam múltiplas jurisdições. |
| 10. Consolidação | O produto depende da integração consistente de todos esses componentes. |

## As dez conclusões mais importantes de todo o programa
01
O aplicativo não é a instituição financeira.
É a interface de uma arquitetura composta por diferentes entidades, ativos e obrigações.

02
Uma stablecoin não é simplesmente um dólar.
É um instrumento financeiro digital com emissor, reservas, direitos e riscos próprios.

03
A blockchain não substitui toda a infraestrutura bancária.
Ela substitui ou complementa determinadas camadas de transferência e liquidação.

04
A Avenia oferece muito mais do que uma API.
Seu valor econômico está na combinação de liquidez, conversão, execução e pagamentos.

05
Trading não é necessariamente especulação.
Uma mesa pode capturar spread e internalizar fluxo mantendo exposição direcional reduzida.

06
O cartão abstrai a complexidade do settlement.
O estabelecimento pode receber moeda fiduciária enquanto o cliente utiliza ativos virtuais.

07
Lastro não é sinônimo de liquidez nem de segregação.
Essas três propriedades precisam ser verificadas independentemente.

08
Regulação e tributação são dimensões diferentes.
O enquadramento cambial não determina automaticamente o tratamento tributário.

09
O saldo do cliente não é capital próprio da fintech.
A rentabilidade precisa ser analisada em relação ao patrimônio efetivamente empregado.

10
A vantagem competitiva está na orquestração financeira.
O valor surge da capacidade de combinar trading, pagamentos, custódia, distribuição e settlement de forma eficiente.

## Minha conclusão sobre o ARQ
Eu não classificaria o ARQ simplesmente como uma corretora de criptomoedas, uma conta internacional ou uma fintech de câmbio.

A classificação que considero mais adequada é:

Stablecoin-native global financial platform.

Uma plataforma que utiliza stablecoins como camada monetária e potencial infraestrutura de liquidação, combinando serviços financeiros regulados em diferentes jurisdições para entregar uma experiência bancária internacional ao consumidor.

A inovação não está necessariamente em nenhum dos componentes isoladamente. Bancos já possuem mesas de câmbio, exchanges já possuem custódia, emissores já possuem cartões e stablecoins já possuem reservas.

A inovação está em combinar esses componentes em uma arquitetura que potencialmente reduz custos, aumenta a disponibilidade operacional e permite novas formas de monetização.

Para o Itaú, o aprendizado mais relevante é que não é necessário abandonar a arquitetura bancária para incorporar as vantagens da arquitetura cripto.

Um banco capaz de combinar seu funding, capital, distribuição e licenciamento com uma infraestrutura moderna de electronic trading, stablecoins e settlement on-chain pode potencialmente reunir as vantagens dos dois modelos.

Limitações da análise: esta etapa consolida as investigações anteriores, sem nova verificação independente das fontes ou acesso a informações internas do ARQ. Os balanços, P&Ls, simuladores, notas estratégicas e arquiteturas tecnológicas foram construídos para fins didáticos. As autorizações individuais, contratos privados, receitas efetivas e mecanismos específicos de liquidação permanecem pontos de due diligence.

ARQ Education
Programa de formação técnica, financeira e regulatória
10/10
Etapas concluídas

100%
Conteúdo apresentado

20
Questões finais

Do ledger ao sistema financeiro global.

Fundamentos monetários, stablecoins, electronic trading, pagamentos internacionais, tesouraria, regulação, tributação, economics e due diligence institucional.


---

## Apêndice editorial — reconstrução estática dos elementos interativos

Os diagramas e fórmulas abaixo são reconstruções didáticas a partir do texto recebido, não transcrições do código dos widgets originais. Os valores exibidos no texto foram mantidos. Não houve nova verificação factual.

### Arquitetura funcional (conceitual)

```mermaid
flowchart TD
 C[Cliente] --> A[Aplicativo ARQ]
 A --> IP[Atlas IP]
 A --> PS[DA PSAV]
 PS -.-> AV[Avenia / Woovi]
 PS -.-> OTC[DA Global / LPs]
 PS --> L[Ledger e tesouraria]
 L --> CU[Custódia]
 CU -.-> B[Bridge / USDs]
 B --> R[Reservas]
 L -.-> P[Pier 5 / emissor]
 P --> M[Mastercard]
 M --> AC[Adquirente]
 AC --> E[Estabelecimento]
```

### Ciclo financeiro — reconstrução dos sete passos

| Passo | BRL | USDs disponíveis | USDs reservados |
| --- | ---: | ---: | ---: |
| Depósito Pix | 10.000 | 0 | 0 |
| Conversão | 0 | 2.000 | 0 |
| Autorização | 0 | 1.500 | 500 |
| Clearing | 0 | 1.500 | 0 |
| Settlement | 0 | 1.500 | 0 |
| Resgate | 7.500 | 0 | 0 |
| Saque Pix | 0 | 0 | 0 |

Sequência inferida; somente o último estado do widget estava visível no texto recebido.

### Fórmulas dos simuladores

- Cobertura disponível = (65 + 35) / 100 = 100%; excedente = 65 + 35 − 100 = 0 (US$ milhões). Recebíveis e inventário próprio excluídos.
- Unit economics: trading = 20.000 × 0,005 = 100; interchange = 12.000 × 0,008 = 96; reservas = 5.000 × 0,04 × 0,40 = 80; contribuição = 100 + 96 + 80 − 80 = 196 USD.
- P&L: saldos = clientes × saldo médio; volume = clientes × volume individual; receita = volume × spread + TPV × interchange + saldos × yield retido; resultado antes de impostos = receita − custos variáveis − fixos; lucro = 5 × (1 − 0,25) = 3,75 milhões; ROE = lucro / capital; margem = lucro / receita; ARPU = receita / clientes.
- Stress de liquidez: demanda = 300 × 60% = 180; capacidade = 300 × (10% + 5% + 10% × (1 − 3%)) = 74,1; déficit = 105,9; perda na venda = 300 × 10% × 3% = 0,9 (US$ milhões).
- Depeg: P&L inventário = 20 × (0,97 × 0,95 − 1) = −1,57; hedge = −20 × 100% × (−5%) = 1; combinado = −0,57; impacto = −0,57 / 10 = −5,7%.
- Comparação estratégica: score = soma das notas por critério multiplicadas pelos pesos / soma dos pesos. Notas individuais não estavam expandidas no texto; preservados os scores exibidos, sem inferir a matriz original.

### Flywheel

```mermaid
flowchart LR
 A[Mais clientes] --> B[Mais volume e saldos]
 B --> C[Mais receita e internalização]
 C --> D[Escala e menor custo unitário]
 D --> E[Melhores preços]
 E --> A
```

### Reconciliação e arquitetura tecnológica

```mermaid
flowchart TD
 A[Bank statements] --> R[Reconciliation Engine]
 B[Blockchain] --> R
 C[Custodian records] --> R
 D[Customer ledger] --> R
 E[Trading records] --> R
 F[Card clearing] --> R
 R --> G[Matched]
 R --> H[Break / exception management]
```

```mermaid
flowchart TD
 A[Mobile App / API Gateway / BFF] --> B[Customer KYC / Payment / RFQ / Card]
 B --> L[Financial Ledger: double-entry, holds, balances, audit]
 L --> E[Execution / Position / Hedge / Treasury / Custody / Settlement]
 E --> I[Integration Layer: FIX, REST, WS, RPC, webhooks]
 I --> P[Banks / Pix / Avenia / LPs / Exchanges / Bridge / Custodians / Card Network]
 T[Risk / AML / Reconciliation / Reporting / Observability / Accounting] -.-> L
 T -.-> E
```

### Gabarito do exame final

1. Não; 2. Não; 3. Não; 4. Não; 5. Infraestrutura de conversão, liquidez e pagamentos; 6. R$ 2.000; 7. Não; 8. Clearing; 9. Não; 10. Não; 11. Não; 12. Não; 13. 521; 14. Não; 15. Sim; 16. Funções, ativos e riscos; 17. US$ 6 milhões; 18. 90%; 19. Financial ledger; 20. Eficiência estrutural.
