# ARQ — Entidades jurídicas e riscos regulatórios

Análise de inteligência regulatória — 10 de dezembro de 2026.

Cenário principal: residente fiscal brasileiro que deposita reais via Pix, mantém saldo em dólares digitais e utiliza o cartão internacional do ARQ. A análise distingue risco regulatório (reenquadramento, mudança normativa ou autorização adicional), risco de compliance (AML/KYC, sanções e reporte) e risco jurídico e prudencial (insolvência, segregação patrimonial e exigibilidade). A existência desses riscos não significa irregularidade.

## 1. Marco cambial brasileiro

Desde 2 de fevereiro de 2026, as Resoluções BCB 519, 520 e 521 regulamentam a prestação de serviços de ativos virtuais e sua relação com o mercado de câmbio. A Resolução 521 enquadra no mercado de câmbio a compra, venda e troca de ativos virtuais referenciados em moedas fiduciárias; pagamentos e transferências internacionais com ativos virtuais; transferências para liquidação de obrigações decorrentes do uso internacional de cartões; e determinadas transferências envolvendo carteiras autocustodiadas. Desde 4 de maio de 2026, passaram a ser exigidos reportes sobre essas operações.

Não basta argumentar que BRL → USDC é uma negociação de criptoativos, e não uma operação sujeita à regulamentação cambial. Enquadramento cambial não implica automaticamente identidade com contrato de câmbio tradicional para fins tributários.

| Norma | Objeto |
|---|---|
| Lei 14.478/2022 | Marco legal dos ativos virtuais |
| Decreto 11.563/2023 | Competência regulatória do BCB |
| Lei 14.286/2021 | Marco legal do câmbio |
| Resolução BCB 519/2025 | Autorização das prestadoras de serviços de ativos virtuais |
| Resolução BCB 520/2025 | Funcionamento, governança e modalidades de atuação |
| Resolução BCB 521/2025 | Enquadramento cambial e capitais internacionais |
| Resolução CMN 5.280/2026 | Aplicação do sigilo financeiro às SPSAVs |

## 2. Mapa das pessoas jurídicas

| Pessoa jurídica | Jurisdição | Função |
|---|---|---|
| D.A. Sociedade Prestadora de Serviços de Ativos Virtuais Ltda. | Brasil | Intermediação de ativos virtuais |
| Atlas Brasil ARQ Instituição de Pagamento Ltda. | Brasil | Pagamentos locais e cartão em reais |
| Atlas Brasil Holding Financeira Ltda. | Brasil | Holding de controle |
| Avenia Sociedade Prestadora de Serviços de Ativos Virtuais Ltda. | Brasil | Conversão fiat/cripto |
| Avenia Participações | Brasil | Holding societária |
| Woovi Instituição de Pagamento Ltda. | Brasil | Infraestrutura de pagamentos |
| DA Global Limited | Gibraltar | OTC de ativos virtuais |
| Pier 5 S.A. de C.V. | México | Cartão internacional |
| Bridge Building Inc. | EUA | Emissão do USDs |
| Circle Internet Financial, LLC | EUA | Emissão de USDC nos EUA |
| Mastercard | EUA / estrutura global | Arranjo de pagamentos |
| Lead Bank | EUA | Infraestrutura bancária das reservas |
| BNY Mellon | EUA | Infraestrutura de custódia das reservas |
| BlackRock | EUA | Gestão de ativos das reservas |
| BPM LLP | EUA | Verificação independente das reservas |
| Oslo Capital DTVM S.A. | Brasil | Distribuição de valores mobiliários |

```mermaid
flowchart TD
 C[Cliente brasileiro] --> IP[Atlas Brasil ARQ IP]
 C --> PS[ARQ PSAV]
 IP -.-> W[Woovi IP]
 PS -.-> A[Avenia PSAV]
 W -.-> A
 A -.-> G[DA Global Limited]
 A -.-> P[Pier 5]
 G -.-> B[Bridge]
 P -.-> M[Mastercard]
 B -.-> M
```
Conexões tracejadas representam relações possíveis, não contratos bilaterais ou rotas confirmadas.

## 3. Entidades do grupo ARQ

### 3.1. D.A. Sociedade Prestadora de Serviços de Ativos Virtuais Ltda.

Brasil; CNPJ 61.469.681/0001-26; BCB; intermediária de ativos virtuais; regime de transição divulgado; exposição estimada muito alta.

Responsável por inserir a operação de ativos virtuais no perímetro regulatório brasileiro. Termos atualizados em 20/07/2026 preveem custodiantes estrangeiros e provedores externos de liquidez. Candidata natural a assumir a relação regulatória com o cliente brasileiro.

| Risco | Exposição |
|---|---|
| Autorização definitiva | Obtenção de autorização do BCB no regime de transição |
| Autorização cambial | Enquadramento para operar stablecoins no mercado de câmbio |
| Custódia offshore | Seleção e supervisão de custodiantes |
| Segregação patrimonial | Separação dos ativos próprios e dos clientes |
| AML/KYC | Clientes, beneficiários finais, origem e destino dos recursos |
| Reporte regulatório | Informações cambiais e de ativos virtuais |
| Conflito de interesses | Entidades relacionadas e formação de preço retail |
| Best execution e transparência | Divulgação de preços, custos e condições |
| Terceirização | Dependência de Avenia, Bridge e outros |
| Tributário | Caracterização e recolhimentos |
| Continuidade | Indisponibilidade de parceiros |

Regime de transição não equivale a autorização definitiva nem comprova autorização cambial. Estágio individual do pedido não confirmado.

### 3.2. Atlas Brasil ARQ Instituição de Pagamento Ltda.

Brasil; CNPJ 27.126.513/0001-08; BCB; IP autorizada segundo seus termos; exposição alta. Em julho de 2026 houve comunicado de controle societário; termos de novembro identificam a instituição como autorizada e emissora de instrumento pós-pago.

Finalidade: internalizar contas de pagamento em BRL, Pix, emissão de instrumentos, cartão local e integração com ARQ. Escopo: Lei 12.865/2013, regulamentação das IPs, Pix e SPB. Autorização de IP não equivale a licença bancária ou cambial.

| Risco | Exposição |
|---|---|
| Desvio de escopo | Atividades reservadas a outras instituições |
| Segregação | Uso indevido dos saldos de pagamento |
| Pix e fraude | Contas-laranja, engenharia social, MED |
| Integração com PSAV | Transferências fiat/cripto |
| Liquidez | Retiradas e pagamentos |
| Capital | Requisitos regulatórios |
| Governança | Partes relacionadas |
| Crédito | Financiamento fora do escopo autorizado |

Saldos em reais e stablecoins têm regimes distintos; nenhum deve ser automaticamente tratado como depósito bancário coberto pelo FGC.

### 3.3. Pier 5 S.A. de C.V.

México; RFC DME210525LC7; sociedade anônima de capital variável; cartão internacional; exposição muito alta. Contraparte contratual do cliente no cartão internacional. Finalidade provável: centralizar contratos e operação global de cartões. Não confirmados BIN sponsor, propriedade do BIN ou condição de membro principal Mastercard.

Escopo potencial: legislação financeira mexicana, Ley Fintech, Banco de México, CNBV e AML. A forma societária não comprova licença financeira.

| Risco | Exposição |
|---|---|
| Oferta transfronteiriça | Cartão estrangeiro a residentes brasileiros |
| Perímetro de emissão | Licenças ou patrocinador autorizado |
| Câmbio brasileiro | Settlement internacional com stablecoins |
| IOF | Tratamento tributário subjacente |
| Consumidor | Aplicabilidade do CDC |
| Jurisdição | Contrato mexicano com residente brasileiro |
| Settlement | Obrigações perante bandeira ou patrocinador |
| Chargebacks | Contestações, fraudes e reversões |
| Colateral | Garantias perante parceiros |
| AML e sanções | Pagamentos internacionais |

A Resolução 521 torna mais relevante o debate sobre financiamento de cartão estrangeiro via stablecoins. Enquadramento cambial e incidência de IOF não são automaticamente a mesma coisa. Não há base suficiente para afirmar evasão fiscal ou IOF não recolhido.

### 3.4. DA Global Limited

Gibraltar; registro 124969; GFSC; OTC de ativos virtuais; exposição alta. Permissões relacionadas a conversão OTC e custódia. Termos indicam negociação como principal, por conta própria, e possibilidade de custódia por parceiros.

Finalidade provável: centralizar execução, inventário, liquidez e exposição de mercado. Escopo: Financial Services Act 2019, regime DLT da GFSC e Proceeds of Crime Act 2015.

| Risco | Exposição |
|---|---|
| Market risk | Moedas e stablecoins |
| Counterparty risk | Exchanges, LPs, bancos e custodiantes |
| Passporting | Licença não autoriza automaticamente atuação em outros países |
| Transfer pricing | Precificação intragrupo |
| Economic substance | Estrutura compatível com atividade licenciada |
| AML | Origem, destino e beneficiários |
| Custódia | Terceirização e segregação |
| Conflito de interesses | Negociação contra partes relacionadas ou clientes |

Participação específica no fluxo brasileiro e concentração de hedge não confirmadas.

## 4. Entidades do grupo Avenia

### 4.1. Avenia Sociedade Prestadora de Serviços de Ativos Virtuais Ltda.

Brasil; CNPJ 50.224.164/0001-70; constituição 05/04/2023; capital cadastrado R$ 29,22 milhões; BCB; exposição muito alta. Antiga BRLA Digital. Para contas ARQ registradas fora do Brasil, documentos identificam Avenia como contraparte Pix utilizando Woovi IP. Não é apenas fornecedora de software nesse fluxo.

Finalidade: infraestrutura B2B de liquidez BRL/stablecoin, on-ramp/off-ramp, execução, liquidação e pagamentos locais.

| Risco | Exposição | Relevância |
|---|---|---|
| Licenciamento PSAV | Intermediação | Muito alta |
| Licenciamento cambial | Stablecoins e transferências internacionais | Muito alta |
| Pagamentos de terceiros | Ordenante e beneficiário | Muito alta |
| Nested relationships | Acesso indireto ao sistema brasileiro | Muito alta |
| AML/KYC | Informações coletadas por parceiros | Muito alta |
| Travel Rule | Informações sobre transferências | Alta |
| Emissão BRLA | Enquadramento e governança | Alta |
| Reporte cambial | Identificação e classificação | Alta |
| Liquidez | Obrigações fiat e cripto | Alta |
| Custódia | Ativos durante settlement | Alta |
| Terceirização | IPs e bancos | Alta |

Autorizações definitivas PSAV e cambial não confirmadas.

**Nested relationships:** cliente argentino → ARQ estrangeiro → Avenia PSAV → Woovi IP → beneficiário brasileiro. A cadeia precisa identificar verdadeiro ordenante econômico, beneficiário final, origem, finalidade, jurisdição, histórico, sanções e padrões de lavagem. É semelhante a correspondent banking e prime brokerage com acesso indireto. KYC do ARQ não elimina as responsabilidades próprias da Avenia.

### 4.2. Woovi Instituição de Pagamento Ltda.

Brasil; CNPJ 54.811.417/0001-63; BCB; pagamentos; exposição alta. Comunicado 46.390 de 30/11/2026 identifica Avenia Participações como pretendente a controladora indireta, não comprova aprovação definitiva. Finalidade: camada fiduciária de pagamentos.

Riscos: AML indireto; Pix, fraude e devoluções; contas concentradoras e identificação dos usuários finais; desvio de finalidade; concentração intragrupo; aprovação de alteração de controle; liquidez e settlement; segurança cibernética. Não confirmado se liquida diretamente no SPI.

### 4.3. Holdings

Avenia Participações, Brasil, CNPJ 56.885.750/0001-42, pretendente a controladora indireta da Woovi. Atlas Brasil Holding Financeira Ltda., Brasil, CNPJ 59.436.684/0001-11, identificada no processo de controle da Atlas. Exposição média: aprovação de controle, beneficiários finais, origem de capital, governança, operações intragrupo e suporte às subsidiárias. Holdings não herdam licenças das controladas.

## 5. Stablecoins e lastro

### 5.1. Bridge Building Inc.

EUA; grupo Stripe; emissora USDs; GENIUS Act; exposição muito alta. ARQ distribui o ativo. Aprovação condicional do OCC para constituir national trust bank anunciada em fevereiro de 2026; conclusão e identidade jurídica da futura entidade bancária não confirmadas.

Finalidade: emitir, administrar e resgatar stablecoins e coordenar reservas.

| Reservas divulgadas em 09/12/2026 | Valor |
|---|---:|
| Total | US$ 277,31 milhões |
| USDs em circulação | US$ 277,04 milhões |
| Cobertura | 100,10% |
| Caixa | US$ 15,51 milhões (5,6%) |
| Títulos do Tesouro | US$ 261,80 milhões (94,4%) |

Dados divulgados na página de transparência, não auditados continuamente.

Riscos: autorização de emissão; elegibilidade e segregação das reservas; resgate; liquidez intradiária; BSA/AML; OFAC; freeze/blacklist; distribuição internacional; smart contracts (mint/burn); insolvência e prioridade dos detentores; transparência e verificação.

**Direito de resgate:** modelo A: cliente titular → Bridge → reservas. Modelo B: cliente → ARQ/custodiante omnibus → Bridge/reservas. Em insolvência, importa distinguir propriedade individualizada, direito beneficiário e mero crédito contratual. Cadeia de titularidade não determinada com segurança.

### 5.2. Circle Internet Financial, LLC

EUA; emissão americana de USDC; transmissão de dinheiro e regulamentação financeira aplicável; exposição alta. Relevante para liquidez mesmo com migração para USDs. Riscos: lastro, resgates, sanções, bloqueio de endereços, concentração bancária, distribuição internacional e regras de stablecoins. Contraparte específica do ARQ não identificada.

### 5.3. Lead Bank, BNY Mellon e BlackRock

| Instituição | Jurisdição | Papel provável | Riscos |
|---|---|---|---|
| Lead Bank | EUA | Depósitos e infraestrutura bancária | AML, sanções, concentração fintech, titularidade dos depósitos, liquidez e supervisão |
| The Bank of New York Mellon | EUA | Custódia e administração | Segregação, custódia fiduciária, sanções, reconciliação e responsabilidade |
| BlackRock | EUA | Gestão de fundos de títulos públicos | Mandato, elegibilidade, liquidez, valuation, conflitos e SEC |

Contratos, fundos e subsidiárias específicos não individualizados. Não necessariamente têm obrigação direta perante cada cliente ARQ.

### 5.4. BPM LLP

EUA; contabilidade e assurance; verificações mensais das reservas; exposição baixa a média. Riscos de independência, qualidade dos procedimentos, declarações incorretas e padrões profissionais. Atestação periódica não equivale a auditoria integral e contínua.

## 6. Cartão e settlement

### 6.1. Mastercard Incorporated e subsidiárias

Controladora nos EUA; arranjo global; autorização, clearing e coordenação de settlement; exposição média a alta. Não é por padrão a instituição que concede crédito ou mantém saldo do cliente.

Riscos: admissão e due diligence de participantes; elegibilidade de stablecoins; finalidade jurídica da liquidação; AML e sanções; continuidade sistêmica; antitruste, interchange e concorrência; dados financeiros internacionais; inadimplemento. Pessoa jurídica contratada pela Pier 5 não identificada.

### 6.2. Entidades não identificadas

| Entidade | Responsabilidade | Identificação |
|---|---|---|
| BIN sponsor | Patrocínio perante a bandeira | Não confirmada |
| Issuer of record | Emissor formal | Não confirmada independentemente |
| Issuer processor | Autorizações e processamento | Não confirmada |
| Settlement bank | Liquidação financeira | Não confirmado |
| Settlement agent | Agente de liquidação | Não confirmado |
| Custodiante do colateral | Garantias | Não confirmado |

Pier 5 é contraparte contratual, mas isso não determina quem assume obrigação final perante Mastercard. Eventual banco patrocinador assume riscos de crédito, compliance, liquidez e supervisão.

### 6.3. Adquirente e estabelecimento

Variam conforme a compra. Adquirente: fraude, chargeback, merchant underwriting, sanções, estabelecimentos proibidos e continuidade; regulação local e regras da bandeira. Merchant: tributação, consumidor e legalidade da atividade. Normalmente não assume exposição direta ao USDs.

## 7. Outras entidades

Oslo Capital DTVM S.A., Brasil, CNPJ 13.673.855/0001-25, BCB/CVM, distribuição de valores mobiliários; exposição alta no produto de investimentos. Parecer CVM 33 e regras de oferta de produtos estrangeiros. Riscos: suitability, distribuição irregular, remuneração, conflitos, AML e divulgação. Sem evidência de participação direta no on/off-ramp ou cartão.

DolarApp México S.A. de C.V. – SSE: Argentina, sucursal mexicana, serviços locais de ativos virtuais, registro CNV 92 e obrigações UIF. GRP Tech MX 1.0 S.A. de C.V.: México, assessoria independente de investimentos. Participação no fluxo brasileiro não confirmada.

## 8. Reconstrução jurídica de uma operação completa

Exemplo: R$ 10.000, cotação hipotética R$ 5,00, compra de US$ 500 nos EUA, sem custos.

1. Banco brasileiro → Atlas IP: depósito Pix; pagamentos domésticos.
2. Cliente → ARQ PSAV: ordem de compra de 2.000 dólares digitais; ativos virtuais e câmbio.
3. ARQ PSAV → Avenia, DA Global ou outro LP: execução wholesale hipotética, OTC e eventual transferência internacional.
4. Bridge → custódia ARQ: disponibilização USDs; emissão, custódia, segregação e direitos.
5. Cliente → merchant → adquirente → Mastercard → cartão ARQ: compra de US$ 500; contrato Pier 5.
6. Débito de 500 USDs: redução do saldo; utilização ou alienação conforme estrutura efetiva.
7. Pier 5 ou emissor patrocinador → Mastercard → adquirente: settlement fiat ou stablecoin elegível.
8. Adquirente → merchant: pagamento local. Saldo remanescente: 1.500 USDs.

É necessário determinar se a stablecoin é vendida pelo cliente, transferida como colateral, resgatada pela tesouraria ou utilizada diretamente para extinguir obrigação. Cada alternativa pode ter consequências jurídicas, contábeis, tributárias e regulatórias distintas.

## 9. Matriz consolidada de riscos

Avaliação qualitativa de exposição inerente, não de irregularidades ou qualidade dos controles. Escala: 0 residual; 1 baixa; 2 alta; 3 muito alta.

| Entidade | LIC | FX | AML | CUST | SET | TAX | XBR |
|---|---:|---:|---:|---:|---:|---:|---:|
| ARQ PSAV | 3 | 3 | 3 | 3 | 2 | 3 | 3 |
| Atlas IP | 3 | 1 | 3 | 2 | 3 | 2 | 2 |
| Pier 5 | 3 | 3 | 3 | 2 | 3 | 3 | 3 |
| DA Global | 2 | 3 | 3 | 2 | 2 | 3 | 3 |
| Avenia | 3 | 3 | 3 | 2 | 3 | 3 | 3 |
| Woovi | 2 | 1 | 3 | 1 | 3 | 2 | 2 |
| Bridge | 3 | 1 | 3 | 3 | 3 | 2 | 3 |
| Circle | 3 | 1 | 3 | 3 | 3 | 2 | 3 |
| Mastercard | 2 | 1 | 2 | 1 | 3 | 2 | 2 |
| Lead Bank | 2 | 1 | 3 | 2 | 3 | 1 | 2 |
| BNY Mellon | 2 | 1 | 2 | 3 | 2 | 1 | 2 |
| BlackRock | 2 | 0 | 1 | 2 | 2 | 1 | 1 |
| Oslo DTVM | 3 | 1 | 3 | 2 | 1 | 2 | 2 |
| Holdings | 2 | 0 | 1 | 0 | 0 | 2 | 2 |

LIC: licenciamento; FX: câmbio brasileiro; AML: lavagem e sanções; CUST: custódia; SET: liquidação; TAX: tributário; XBR: transfronteiriço.

## 10. Dez principais riscos estruturais

| Risco | Entidades mais expostas | Materialidade |
|---|---|---|
| Reenquadramento cambial | ARQ PSAV, Avenia, Pier 5 | Muito alta |
| Autorizações PSAV | ARQ PSAV, Avenia | Muito alta |
| IOF | ARQ PSAV, Pier 5, Avenia | Muito alta |
| AML transfronteiriço | Avenia, Woovi, ARQ, DA Global | Muito alta |
| Titularidade de stablecoins | ARQ PSAV, Bridge, custodiantes | Muito alta |
| Insolvência | ARQ, Bridge, Avenia | Muito alta |
| Emissão internacional | Pier 5, eventual BIN sponsor | Alta |
| Transfer pricing | ARQ PSAV, DA Global, Pier 5 | Alta |
| Dependência de terceiros | Todas operacionais | Alta |
| Dados internacionais | ARQ, Avenia, Mastercard, Bridge | Alta |

### 10.1. Arbitragem regulatória

Brasil: originação e distribuição; Gibraltar: OTC; México: cartão; EUA: emissão digital. O risco surge quando o regulador analisa a substância econômica consolidada, em vez de cada contrato isoladamente. Compra de stablecoin, transferência offshore e financiamento de cartão podem constituir cadeia sujeita ao câmbio brasileiro. Isso não torna a estrutura necessariamente irregular, mas pode exigir autorizações, controles e reportes.

### 10.2. Tributário

| Evento | Questão |
|---|---|
| Compra USDs | Eventual IOF conforme caracterização |
| Venda USDs | Ganho patrimonial |
| Compra no cartão | Alienação de ativo e câmbio |
| Transferência offshore | Obrigações fiscais e declaratórias |
| Spread intragrupo | Transfer pricing |
| Serviços estrangeiros | IRRF, CIDE, PIS/Cofins-Importação, ISS quando aplicáveis |
| Reservas | Tributação e distribuição internacional |
| Lucros estrangeiros | Residência fiscal, estabelecimento permanente e regras aplicáveis |

Incidência depende dos contratos, natureza, contabilização e fluxo efetivo.

### 10.3. Insolvência e segregação

| Entidade insolvente | Possível consequência |
|---|---|
| Atlas IP | Indisponibilidade temporária de reais |
| ARQ PSAV | Disputa sobre titularidade e restituição |
| Avenia | Recursos em trânsito não liquidados |
| DA Global | Inadimplemento OTC |
| Pier 5 | Interrupção do cartão e obrigações pendentes |
| Bridge | Mecanismos jurídicos de proteção das reservas |
| Custodiante | Dificuldade de recuperação |
| Banco das reservas | Indisponibilidade de parte do lastro |

**Proof of reserves não é proof of ownership, nem proof of solvency de toda a cadeia de intermediários.**

## 11. Checklist de due diligence institucional

### Estrutura societária
- [ ] Organograma societário completo e beneficiários finais
- [ ] Relação das entidades operacionais e holdings
- [ ] Contratos de prestação de serviços intragrupo

### Licenciamento
- [ ] Autorização ou protocolo de autorização da ARQ PSAV
- [ ] Autorização ou protocolo da Avenia PSAV
- [ ] Autorizações cambiais aplicáveis
- [ ] Autorizações da Atlas e da Woovi
- [ ] Escopo vigente da licença da DA Global em Gibraltar
- [ ] Licenças mexicanas e estrutura de emissão do cartão
- [ ] Autorizações americanas da Bridge

### Trading e tesouraria
- [ ] Contratos com LPs e contrapartes OTC
- [ ] Identificação da entidade que mantém o inventário
- [ ] Política de hedge e exposição cambial
- [ ] Política de transfer pricing
- [ ] Fluxograma de movimentação financeira entre entidades

### Custódia e stablecoins
- [ ] Contrato de emissão e distribuição do USDs
- [ ] Identificação dos custodiantes e titulares das wallets
- [ ] Política de segregação patrimonial
- [ ] Direitos de resgate direto e indireto
- [ ] Legal opinion sobre insolvência dos intermediários
- [ ] Atestações de reservas e reconciliação do ledger

### Cartões e settlement
- [ ] Contrato de emissão com a Mastercard
- [ ] Identificação do BIN sponsor e issuer of record
- [ ] Identificação do settlement bank
- [ ] Política de prefunding e colateral
- [ ] Moeda e ativo utilizados no settlement
- [ ] Fluxo de clearing, chargeback e liquidação

### Compliance e tributário
- [ ] Política AML/KYC e compartilhamento de dados
- [ ] Matriz de responsabilidades entre ARQ, Avenia e Woovi
- [ ] Procedimentos de reporte cambial ao BCB
- [ ] Parecer jurídico sobre incidência de IOF
- [ ] Parecer sobre oferta transfronteiriça de cartões
- [ ] Política de sanções e blockchain analytics

## 12. Interpretação estratégica

Modelo original: parceiros locais de on-ramp → USDC de terceiros → cartão internacional. Modelo em desenvolvimento: IP brasileira, PSAV brasileira, OTC em Gibraltar, cartão mexicano, stablecoin dedicada e investimentos regulados. Maior verticalização e especialização jurídica.

| Objetivo | Instrumento |
|---|---|
| Reduzir dependência de parceiros de pagamentos | Atlas IP |
| Internalizar responsabilidade regulatória brasileira | ARQ PSAV |
| Centralizar parte da execução internacional | DA Global |
| Preservar infraestrutura global de cartões | Pier 5 |
| Capturar maior valor econômico da infraestrutura monetária | USDs emitido pela Bridge |

A Avenia parece seguir estratégia semelhante voltada ao B2B, com movimento societário envolvendo Woovi. Ambas potencialmente reduzem dependência de intermediários e internalizam responsabilidades regulatórias.

## 13. Avaliação final por entidade

| Entidade | Principal risco | Exposição estimada |
|---|---|---|
| ARQ PSAV | Licenciamento e enquadramento cambial | Muito alta |
| Avenia PSAV | Câmbio, AML e intermediação transfronteiriça | Muito alta |
| Pier 5 | Cartão offshore, settlement e tributação | Muito alta |
| Bridge | Emissão, reservas e resgate | Muito alta |
| DA Global | OTC internacional e intragrupo | Alta |
| Atlas IP | Pagamentos e integração com ativos virtuais | Alta |
| Woovi IP | Pagamentos indiretos e AML | Alta |
| Circle | Emissão e resgate | Alta |
| Oslo DTVM | Distribuição de investimentos | Alta |
| Mastercard | Governança e settlement | Média a alta |
| Lead Bank | Compliance bancário e reservas | Média a alta |
| BNY Mellon | Custódia e segregação | Média a alta |
| BlackRock | Gestão de reservas | Média |
| Holdings | Controle societário e governança | Média |
| BPM LLP | Responsabilidade pelas verificações | Baixa a média |

**A principal conclusão é que o maior risco regulatório do ARQ no Brasil está na conexão entre a originação doméstica de recursos, a negociação de stablecoins e a liquidação de obrigações financeiras internacionais.** O BCB passou a regulamentar expressamente essa conexão em 2026.

Cinco lacunas materiais: autorizações cambiais individuais; rota wholesale efetivamente utilizada; emissor formal perante Mastercard; titularidade jurídica dos ativos em custódia; mecanismo efetivo de settlement internacional. Sem essas informações, é prematuro concluir definitivamente sobre conformidade.

## 14. Fontes primárias para aprofundamento

- [ARQ — termos legais](https://www.arqfinance.com/pt-BR/legal)
- [ARQ PSAV — contrato](https://www.arqfinance.com/pt-BR/legal/bra-virtual-assets)
- [Pier 5 — contrato do cartão](https://www.arqfinance.com/pt-AR/legal/terminos_y_condiciones_tarjeta_de_credito_global_all_countries)
- [GFSC — DA Global](https://www.fsc.gi/regulated-entity/da-global-limited-30084)
- [DA Global — termos OTC](https://cdn.dolarapp.com/legal/gib_terms_of_use_eng.pdf?t=1780298943512)
- [ARQ — Pix internacional Avenia/Woovi](https://www.arqfinance.com/pt-AR/help/articles/paying-with-pix-from-an-account-outside-brazil)
- [BCB — Comunicado 46.390](https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=46390&tipo=Comunicado)
- [BCB — Comunicado 45.537](https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=45537&tipo=Comunicado)
- [BCB — Resolução 520](https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=520&tipo=Resolu%C3%A7%C3%A3o+bcb)
- [BCB — Resolução 521](https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=521&tipo=Resolu%C3%A7%C3%A3o+BCB)
- [ARQ — transparência](https://www.arqfinance.com/pt-BR/transparency)
- [Bridge — aprovação condicional OCC](https://bridge.xyz/blog/bridge-receives-occ-conditional-approval-to-organize-a-federally-chartered-national-trust-bank)
- [OCC — GENIUS Act](https://occ.gov/topics/charters-and-licensing/genius-act/index-genius-act.html)

*Consolidação da análise anterior, com redação compactada e componentes interativos convertidos em texto, tabelas e checklist. Não houve nova verificação independente das fontes nesta etapa. Hipóteses sobre fluxos intragrupo e classificações de risco são inferências analíticas, não informações internas confirmadas nem parecer jurídico formal.*
