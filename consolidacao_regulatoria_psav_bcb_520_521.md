# Arquitetura Regulatória, Operacional e Tributária para Intermediação de Ativos Virtuais (PSAV) — Resoluções BCB nº 520/2025 e 521/2025

Este documento consolida a análise regulatória, tecnológica e fiscal sobre a atuação de um grande banco brasileiro autorizado como Prestador de Serviços de Ativos Virtuais (PSAV) nas modalidades de intermediação e custódia, operando de forma híbrida entre um provedor de liquidez externo (*agency*) e sua própria tesouraria (*principal*) abastecida por um veículo *offshore* do mesmo grupo econômico.

---

## 1. Diferenças Regulatórias: Modo *Agency* vs. Modo *Principal* (Resolução BCB nº 520/2025)

Embora a Resolução BCB nº 520/2025 não utilize os termos *agency* ou *principal*, ela distingue claramente a execução por conta de terceiros (art. 7º) da atuação como contraparte própria ou provedor de liquidez coligado (arts. 2º, 67 e 69).

| Dimensão Regulatória | Modo *Agency* (Execução por conta de terceiros) | Modo *Principal* (Contraparte própria / Coligada) |
| :--- | :--- | :--- |
| **Natureza da Relação** | A PSAV atua apenas como roteadora/executora da ordem do cliente contra terceiros (livro de ofertas ou provedores de liquidez externos). | A própria PSAV (ou entidade coligada/controlada) assume a ponta contrária da operação de compra, venda ou troca com o cliente. |
| **Disclosure Pré-Negociação (Art. 67, § 6º)** | Deve informar o risco de contraparte e liquidação do **ofertante externo** e esclarecer se garante ou não a efetivação caso o terceiro não honre a cotação. | Deve **declarar explicitamente** antes da operação que ela própria (ou coligada/controlada) está atuando como contraparte na oferta apresentada. |
| **Formação de Preço e *Best Execution* (Art. 69, VII)** | Foco no roteamento eficiente e transparência de taxas/spreads cobrados pelo serviço de intermediação. | Obrigação de comprovar **melhor execução (*best execution*)** utilizando **fontes independentes de referência de preço**, provando que sua cotação própria não prejudica o cliente. |
| **Segregação Funcional e *Chinese Wall* (Art. 69, I e II)** | Não há mesa proprietária disputando fluxo; controles focam na equidade entre diferentes perfis de clientes. | Exige **separação formal de unidades** (mesa por conta própria vs. mesa de clientes) e barreiras de informação para impedir *front-running* ou uso privilegiado do fluxo de ordens. |
| **Segregação Patrimonial e Balanço** | Os recursos e ativos transitam em contas/carteiras segregadas de clientes, sem exposição de risco de mercado no balanço da PSAV. | Exige inventário/caixa próprio rigorosamente separado dos saldos de clientes, submetendo a PSAV a risco de mercado, liquidez e exigências prudenciais sobre a carteira própria. |
| **Provedores de Liquidez e *Market Makers*** | A PSAV contrata terceiros externos (definidos no art. 2º, X e XIV) para dar liquidez ao ambiente. | Se a própria PSAV (ou empresa do grupo) atua como formadora de mercado ou provedora de liquidez, precisa de regras claras de governança e transparência contratual sobre esse papel. |

---

## 2. Desenho Operacional e Tecnológico: Roteamento Híbrido via SOR (*Smart Order Router*)

Para abstrair a experiência do cliente em uma jornada única — escolhendo dinamicamente o melhor preço entre um provedor de liquidez doméstico em regime transitório (*agency*) e a tesouraria própria (*principal*) —, o banco deve segregar a camada de roteamento da camada de execução e custódia.

### Fluxo Operacional (*Blind Auction* / RFQ)

```text
[App / Canal do Banco] 
        │
        ▼ (1. Pedido de Cotação - RFQ)
[SOR / Motor de Intermediação do Banco (PSAV)]
        ├──────────────────────────────┐
        ▼                              ▼
[API Parceiro Externo]         [API Tesouraria Banco]
 (Modo Agency / Transitório)    (Modo Principal / Mesa Própria)
        │                              │
        └──────────────┬───────────────┘
                       ▼ (2. Seleção do Melhor Preço + Regra de Desempate)
        [Geração de Oferta Firme + Disclosure Dinâmico]
                       │
                       ▼ (3. Aceite do Cliente)
        ┌──────────────┴───────────────┐
        ▼ (Rota A: Terceiro)           ▼ (Rota B: Tesouraria)
[Liquidação via Parceiro]       [Liquidação Interna (On-Us)]
        │                              │
        └──────────────┬───────────────┘
                       ▼ (4. Crédito na Carteira Segregada)
        [Custódia Própria do Banco (PSAV Custodiante)]
```

### Travas Regulatórias e Tecnológicas Indispensáveis

1. **Leilão Cego (*Chinese Wall* — Art. 69, I e II):** A tesouraria não pode visualizar a cotação enviada pelo provedor externo antes de precificar sua própria oferta. O SOR consulta ambas as pontas simultaneamente e às cegas, registrando *timestamps* e cotações de referência externas para auditoria do BCB.
2. ***Disclosure* Dinâmico na UX (Art. 67, § 6º):** A tela de confirmação mantém um fluxo único, mas injeta dinamicamente a cláusula de contraparte da rota vencedora antes do clique final do cliente:
   * *Rota Tesouraria:* Declara que o banco atua como contraparte direta e garante a liquidação.
   * *Rota Parceiro Externo:* Identifica o provedor de liquidez parceiro e explicita a alocação do risco de liquidação.
3. **Segregação Patrimonial na Custódia:** Separação contábil e *on-chain* estrita entre a **carteira proprietária da tesouraria** (sujeita a marcação a mercado e capital prudencial) e a **carteira segregada de clientes** (custódia PSAV).
4. **Contingência no Regime Transitório (Art. 68):** Como o parceiro doméstico opera sob o regime transitório aguardando deferimento de SPSAV, o SOR deve contar com *failover* automático para desviar 100% do fluxo à tesouraria em caso de indisponibilidade ou restrição regulatória do terceiro, além de monitoramento contínuo de PLD/FT.

---

## 3. Gestão de Risco da Tesouraria: *Hedge* 1:1 vs. *Warehousing* e *Best Execution*

* **Hedge 1:1 (*Back-to-Back*) não descaracteriza o modo *Principal*:** O que define a atuação como *principal* é a assunção de risco jurídico, patrimonial e de liquidação perante o cliente (dois contratos independentes). Mesmo que a tesouraria zere sua exposição instantaneamente após fechar com o cliente, ela permanece obrigada a honrar a liquidação caso sua contraparte de *hedge* falhe. O único risco regulatório ocorreria se o banco usasse ordens pendentes de clientes antes do fechamento para cotar no mercado e repassar *markup* oculto fingindo atuar como *agency*.
* **Comprovação de *Best Execution* quando o *Hedge* ocorre em momento distinto ($T_1 
eq T_0$):** Sob o art. 69, VII da Resolução 520, o *best execution* é aferido no **exato milissegundo do fechamento com o cliente ($T_0$)** contra **fontes independentes de referência de preço** (ex.: índices institucionais como CF Benchmarks, Kaiko ou livros consolidados de grandes *exchanges* globais), e não contra o custo posterior do *hedge*.
* **Auditoria (*Transaction Cost Analysis* — TCA):** O SOR grava um *snapshot* imutável em $T_0$ contendo o preço entregue ao cliente, a cotação do parceiro externo e a média ponderada das fontes independentes. O ganho ou perda entre $T_0$ e o momento do *hedge* ($T_1$) compõe exclusivamente o P&L da mesa proprietária do banco. Ajustes de *spread* por gestão de estoque (*inventory skew*) são permitidos, desde que o preço final permaneça alinhado aos índices de referência e competitivo frente ao parceiro externo.

---

## 4. Veículo *Offshore* do Próprio Grupo como Único Provedor de Liquidez

Utilizar um veículo *offshore* do mesmo conglomerado como provedor exclusivo da tesouraria é permitido, mas aciona obrigações cruzadas:

1. **Perímetro Cambial (Resolução BCB nº 521/2025):** A operação deixa de ser puramente doméstica e entra nas regras de transferências internacionais de ativos virtuais e reporte ao Banco Central.
2. **Conflito de Interesses e Duplo *Markup* (Res. 520, Art. 67, § 6º e Art. 69):** A regulação equipara coligadas e controladas à própria PSAV. O banco não pode mascarar o *spread* cobrado do cliente dividindo-o entre uma margem baixa no Brasil e um *markup* elevado na *offshore*. O monitoramento de *best execution* deve auditar o preço *all-in* final.
3. **Dependência Operacional:** Ter um único provedor cria um *Single Point of Failure*, exigindo planos documentados de continuidade de negócios.
4. **Consolidação Prudencial (Resolução BCB nº 580/2026):** Se a *offshore* integrar o conglomerado prudencial do banco no Brasil, o risco de mercado transferido da tesouraria local para a *offshore* retorna no cálculo de capital consolidado até que a *offshore* realize *hedge* com terceiros externos ao grupo.
5. **Preços de Transferência (*Transfer Pricing* — Lei nº 14.596/2023):** Por serem partes vinculadas, os *spreads* cobrados pela *offshore* do banco brasileiro devem obedecer ao princípio *Arm's Length* (comparáveis a transações entre partes independentes), exigindo documentação de *benchmarking* para evitar glosa fiscal de IRPJ/CSLL.

---

## 5. Vedação de Negociação Direta Cripto vs. USD e Tratamento de IOF-Câmbio

### Proibição de Liquidação em Moeda Estrangeira (Res. BCB nº 521/2025, Art. 76-A, § 2º)
O banco brasileiro **não pode** comprar ou vender ativos virtuais contra dólar americano (USD) diretamente com o veículo *offshore*. As operações de compra e venda de ativos virtuais no âmbito de PSAVs no Brasil devem ser liquidadas exclusivamente em **Reais (BRL)**.

Para viabilizar o fluxo, a tesouraria deve segregar a operação em duas pernas ou utilizar liquidação doméstica em BRL via Conta de Não Residente (CNR).

### Alternativas Operacionais e Impacto Tributário (IOF-Câmbio)

| Modalidade de Liquidação com a *Offshore* | Mecânica Operacional | Incidência de IOF-Câmbio | Base Legal e Impacto Competitivo |
| :--- | :--- | :--- | :--- |
| **1. Operação Interbancária de Câmbio + Transferência Cripto** | O banco ajusta sua posição de câmbio no mercado interbancário doméstico e realiza transferência internacional de ativos virtuais (Art. 76-B/76-C da Res. 521). | **Alíquota 0%** no giro interbancário | **Art. 15-B, I, do Decreto nº 6.306/2007.** Mantém a competitividade da tesouraria sem adicionar custo tributário por transação. |
| **2. Remessa Financeira Direta em USD à *Offshore* + Transferência Cripto** | O banco fecha câmbio remetendo USD diretamente da sua conta no Brasil para a conta da *offshore* no exterior, recebendo os ativos *on-chain*. | **Incidência plena (1,1% a 3,5% na saída; 0,38% na entrada)** | **Decreto nº 12.499/2025.** Torna o *spread* da tesouraria inviável frente ao provedor doméstico no varejo/institucional. |
| **3. Liquidação em BRL via Conta de Não Residente (CNR)** | A *offshore* mantém CNR em BRL no Brasil; o banco paga/recebe em Reais no país (cumprindo o art. 76-A, § 2º) e a *offshore* gerencia o câmbio USD/BRL no exterior. | **Não há fato gerador de IOF-Câmbio** | **Solução de Consulta Cosit nº 218/2026.** Elimina o IOF-Câmbio no Brasil por não haver entrega simultânea de moeda estrangeira no país (exige substância econômica real para evitar requalificação fiscal por simulação). |
