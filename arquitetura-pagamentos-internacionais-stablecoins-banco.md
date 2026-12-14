# Estruturação de Produto de Pagamentos Internacionais com Ativos Virtuais (Stablecoins)

**Data de referência:** Dezembro de 2026  
**Escopo:** Panorama regulatório do Banco Central do Brasil (BCB), enquadramento tributário (Receita Federal) e arquitetura operacional interna (4 blocos paralelos).

---

## 1. Panorama Regulatório: Licenças de PSAV/SPSAV e Bancos (BCB)

Em **11 de dezembro de 2026**, o Banco Central do Brasil divulgou a listagem oficial das instituições participantes do mercado de ativos virtuais, dividida entre entidades em processo de autorização e instituições financeiras já habilitadas mediante comunicação prévia (Resoluções BCB nº 519/2025 e nº 520/2025; Instrução Normativa BCB nº 701/2026).

### 1.1. Status dos Participantes no Mercado Brasileiro
* **SPSAVs em Processo de Autorização (120 pedidos):** Corretoras nativas de cripto que operavam antes de 2 de fevereiro de 2026 e protocolaram pedido até **30 de outubro de 2026** (ex.: Mercado Bitcoin, Binance, Coinbase Brasil, OKX, Bybit Brasil, Foxbit, Transfero, Ripio, Nu Crypto). Possuem autorização transitória válida para manter os serviços existentes durante a análise do BCB.
* **Saídas Voluntárias e Pedidos Negados:**
  * *Encerramento voluntário de varejo:* Plataformas menores como **Bity (Bitypreço e Bitybank)** encerraram operações para clientes em outubro de 2026 diante dos requisitos de capital e governança, migrando saldos para parceiros (Bipa e Mercado Bitcoin, com prazo de saque em reais até 2 de abril de 2027). Movimentos semelhantes ocorreram com Bitso (varejo), Revolut (cripto no Brasil), Coinext, NovaDAX e Digitra.com.
  * *Pedidos indeferidos/arquivados:* Empresas com pedido negado (ex.: Higherway Tech Soluções) têm prazo legal de **30 dias** para encerrar atividades.
* **Instituições Financeiras Autorizadas (25 no total):** Bancos e corretoras tradicionais elegíveis operam mediante comunicação prévia e certificação técnica, sem necessidade de constituir uma SPSAV separada.

### 1.2. Modalidades de Atuação: Bancos vs. SPSAVs

| Tipo de Instituição | Modalidades Regulatórias | Escopo Operacional |
| :--- | :--- | :--- |
| **SPSAV (Nativa Cripto)** | **Intermediária**, **Custodiante** ou **Corretora de Ativos Virtuais** | Intermediária e Custodiante não acumulam funções; apenas a **Corretora** combina intermediação e custódia. |
| **Instituição Financeira (Banco)** | **Intermediação** e/ou **Custódia** | O banco comunica ao BCB se atuará em intermediação, custódia ou ambas (equivalente na prática a uma corretora). |

#### Enquadramento de Bancos de Referência
* **Itaú Unibanco S.A.:** Habilitado para **Custódia e Intermediação** *(a corretora Avenue Securities consta separadamente apenas como Intermediária)*.
* **Banco BTG Pactual S.A.:** Habilitado para **Custódia e Intermediação**.
* **Banco XP S.A.:** Habilitado exclusivamente para **Intermediação** (depende de custodiante terceirizado habilitado).

---

## 2. Operação de Intermediação e Custódia no Brasil

* **Jurisdição e Segregação:** Atuando pelo CNPJ brasileiro do banco, a relação contratual, a guarda das chaves privadas e a segregação patrimonial ocorrem sob jurisdição brasileira (Resolução BCB nº 520/2025). Os ativos virtuais dos clientes não se comunicam com o patrimônio próprio da instituição.
* **Modelo de Execução (*Agency* vs. *Principal*):**
  * ***Agency*:** O banco roteia a ordem do cliente para provedores de liquidez ou bolsas parceiras, cobrando comissão/*spread*.
  * ***Principal*:** O banco atua como contraparte direta utilizando estoque próprio (mesa proprietária) para dar liquidez imediata, observando regras de transparência, melhor execução e segregação contábil.

---

## 3. Enquadramento Regulatório de Pagamentos Internacionais

### 3.1. Resolução BCB nº 521/2025 (Mercado de Câmbio)
* **Classificação:** O pagamento ou transferência internacional utilizando ativos virtuais, bem como a transferência de ativo virtual para liquidar obrigações no exterior, é enquadrado no **mercado de câmbio e capitais internacionais**.
* **Vantagem do Banco Autorizado:** Como a operação parte de um banco múltiplo autorizado a operar em câmbio, **não se aplica o limite de US$ 100.000,00 por transação** (restrição aplicável a SPSAVs quando a contraparte estrangeira não é autorizada em câmbio).
* **Vedação ao eFX (Resolução BCB nº 561):** É expressamente proibido utilizar *stablecoins* para liquidar pagamentos internacionais sob o regime simplificado de **eFX**. O registro deve ocorrer estritamente como transferência internacional com ativos virtuais.
* **Vedação a Moeda Estrangeira Local:** A liquidação da compra/venda de ativos virtuais com o cliente doméstico no Brasil deve ocorrer obrigatoriamente em **reais (BRL)**.
* **Rastreabilidade (*Travel Rule*):** Obrigatória a identificação completa do pagador e do beneficiário final, verificação de origem/destino (PLD/FT) e reporte regulatório ao BCB.

---

## 4. Regime Tributário (IOF, IR e Comércio Exterior)

### 4.1. IOF-Câmbio (SC Cosit nº 218/2026)
* A Receita Federal estabeleceu que a compra, venda ou permuta de *stablecoins* **não caracteriza operação de câmbio por si só**, não gerando incidência de **IOF-câmbio** para o cliente doméstico.
* Caso o banco feche contrato de câmbio tradicional no exterior em nome próprio para recompor seu estoque/liquidez junto a parceiros internacionais, a tributação ocorre na ponta proprietária da instituição (absorvida na formação de *spread*).

### 4.2. Imposto de Renda (Ganho de Capital e IRRF)
* **Gatilho de Alienação:** A entrega da *stablecoin* para liquidar um pagamento no exterior configura **alienação** (uso como meio de pagamento). Se houver variação cambial positiva entre a aquisição e a liquidação, apura-se ganho de capital:
  * **Pessoa Física (custódia no Brasil):** Isenção mensal se o total de alienações de criptoativos (vendas + permutas + pagamentos) no mês for de até **R$ 35.000,00**. Acima desse valor, alíquota progressiva a partir de **15%** via DARF. *(Nota: Custódia no exterior segue a Lei nº 14.754/2023, com alíquota fixa de 15% na declaração anual, sem isenção mensal).*
  * **Pessoa Jurídica (B2B):** Sem faixa de isenção; eventual ganho integra a base de cálculo de **IRPJ e CSLL** conforme o regime tributário da empresa.
* **Tributos na Remessa (IRRF, CIDE, PIS/COFINS-Importação):** O uso de *stablecoins* não afasta a retenção na fonte sobre a natureza econômica da remessa internacional (ex.: pagamento de serviços, licenças de software ou royalties no exterior).

### 4.3. Desenho Contratual: Titularidade do Ativo
* **Modelo A (Compra + Instrução de Pagamento):** O cliente adquire a *stablecoin* do banco (como *principal*) e instrui a transferência para o parceiro de *off-ramp* pagar o beneficiário final. Preserva com clareza a não incidência de IOF-câmbio (SC Cosit 218/2026), exigindo apenas fornecer ao cliente o comprovante de custo de aquisição para eventual apuração de ganho de capital.
* **Modelo B (Serviço de Pagamento com Trilho Interno):** O cliente paga em BRL e o banco utiliza *stablecoins* apenas no *backend*. Simplifica a jornada fiscal do cliente, mas exige validação jurídica rigorosa para não ser reclassificado pela Receita como contrato de câmbio tradicional sujeito a IOF.

### 4.4. Particularidades de Comércio Exterior (Importação e Exportação)
* **Importação:** Exige vinculação da operação à **DUIMP / Declaração de Importação** para comprovação aduaneira e fiscal da liquidação financeira.
* **Exportação:** No fluxo inverso (recebimento via parceiro -> *stablecoin* -> BRL), exige comprovação documental da operação comercial (**DUE**) e aderência às regras de ingresso de receitas de exportação.

---

## 5. Arquitetura Operacional Interna (4 Blocos Paralelos)

Para acelerar a implementação dentro do banco aproveitando **Conta Corrente/Pix**, **Mesa de Trading** e **Tesouraria (ALM)**, o desenvolvimento pode ser dividido em quatro frentes independentes:

| Bloco | Infraestrutura Interna | Escopo e Evolução Paralela (MVP vs. Escala) | Controles e Travas Regulatórias |
| :--- | :--- | :--- | :--- |
| **1. On-Ramp**<br>*(BRL → Stablecoin)* | **Conta Corrente / Pix + Mesa de Trading** | **MVP:** Débito em conta/Pix e venda via mesa como *principal* usando estoque próprio.<br>**Escala:** Motor de cotação automática (*RFQ*) com *spread* dinâmico (PF vs. B2B/Comex). | Segregação contábil entre estoque proprietário da mesa e ativo vendido ao cliente (Res. BCB 520). Emissão de comprovante fiscal de aquisição. |
| **2. Custódia**<br>*(Guarda e Governança)* | **Infraestrutura Cripto / Segurança Cibernética** | **MVP:** Custódia transitória (*pass-through*) para liquidação imediata.<br>**Escala:** Carteiras segregadas para clientes B2B/PF manterem saldo em *stablecoin*. | Segregação patrimonial absoluta (Res. BCB 520). Reporte mensal obrigatório à Receita Federal (**DeCripto / IN 1.888**). |
| **3. Off-Ramp**<br>*(Stablecoin → Fiat Exterior)* | **Integração Ripple Payments + Câmbio / PLD** | **MVP:** Envio da *stablecoin* para a Ripple Payments com instrução de *payout* (USD/EUR via ACH, SEPA ou SWIFT).<br>**Escala:** Roteamento multi-corredor e *webhooks* de confirmação de liquidação. | Registro no mercado de câmbio como transferência internacional com ativo virtual (Res. BCB 521; vedado eFX pela Res. 561). Envio de dados da **Travel Rule** e validação de DUIMP/DUE (Comex). |
| **4. Settlement**<br>*(Liquidação e Funding)* | **Tesouraria (ALM) + Contabilidade (COSIF)** | **MVP:** Rebalanceamento diário de caixa entre BRL (Pix) e USD/stablecoin (Ripple).<br>**Escala:** Gestão de liquidez intradiária, *hedge* cambial da posição da mesa e conciliação automatizada. | Recomposição de liquidez da mesa feita em lotes (*batch*) pela ALM, absorvendo custos cambiais/tributários no *spread* institucional. |

### 5.1. Pilares para Execução Paralela sem Gargalos
1. **Sub-Ledger Interno Desacoplado:** Isola a contabilidade de posição entre Conta Corrente/Pix, Mesa e Custódia, permitindo testar o *On-Ramp* e o *RFQ* antes da conclusão total da infraestrutura de assinatura de chaves (MPC/HSM) e *whitelist* da Ripple.
2. **ALM como Amortecedor de Liquidez:** A Tesouraria financia um inventário rotativo de *stablecoins* na Mesa, permitindo liquidação instantânea ao cliente (via Pix + envio *on-chain* imediato) e recomposição de caixa em lotes ao longo do dia sem risco de *slippage* por transação.
3. **Esteira Compartilhada de PLD/FT e Comex:** Serviço centralizado acoplado antes do disparo do *Off-Ramp* para validar *invoices*, retenção de IRRF (serviços B2B) e vinculação de DUIMP/DUE (importadores/exportadores).
