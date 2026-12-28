---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 1
week_title: "Market Foundations"
lesson_number: 3
lesson_id: "aqf-w01-l03"
title: "Estrutura do sistema financeiro"
version: "0.1.0"
status: "draft"
guiding_question: "Quem conecta o dinheiro de quem tem recursos às necessidades de quem precisa deles?"
prerequisites: ["aqf-w01-l01", "aqf-w01-l02"]
learning_objectives:
  - "Distinguir intermediação bancária de captação direta no mercado de capitais."
  - "Identificar os principais participantes, instituições e segmentos do sistema financeiro."
  - "Diferenciar mercado primário de secundário e bolsa de balcão."
  - "Entender o papel da negociação, compensação, contraparte central, liquidação e custódia."
estimated_minutes:
  guided_study: 40
  independent_reading: 60
  labs_and_exercises: 30
  review_or_mentoring: 30
next_lesson_id: "aqf-w01-l04"
tags: ["sistema financeiro", "intermediação", "mercado de capitais", "bolsa", "balcão", "clearing", "liquidação"]
---

# Estrutura do sistema financeiro

## 1. Motivação — O que acontece quando você compra uma ação?

Imagine que você abra uma plataforma de investimentos, compre uma ação por R$ 100 e receba a confirmação da negociação quase instantaneamente.

Para quem foram os R$ 100? Para a empresa que emitiu a ação? Para o investidor que a vendeu? Para a corretora? Para a bolsa?

E quem garante que você receberá a ação depois de pagar?

Nas aulas anteriores, entendemos como os preços se formam e por que o dinheiro tem valor no tempo. Agora, vamos conhecer a estrutura que permite colocar essas ideias em prática, conectando milhões de decisões econômicas a um conjunto de instituições, mercados e sistemas.

Todos os números e operações dos exemplos são hipotéticos. Usaremos o Brasil como referência institucional, sem assumir que todos os mercados do mundo funcionem da mesma maneira.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Distinguir intermediação bancária de captação direta no mercado de capitais.
- Identificar os principais participantes, instituições e segmentos do sistema financeiro.
- Diferenciar mercado primário de secundário e bolsa de balcão.
- Entender o papel da negociação, compensação, contraparte central, liquidação e custódia.

**Pré-requisitos:** Aulas 01 e 02.

## 3. Quem tem dinheiro e quem precisa de dinheiro

### O problema que o sistema financeiro resolve

Maria tem R$ 100 mil disponíveis e não pretende utilizá-los no próximo ano. Uma pequena indústria precisa de R$ 100 mil agora para comprar uma máquina que produzirá receita ao longo do tempo.

Na ausência de um sistema financeiro, Maria teria de encontrar por conta própria alguém que quisesse receber seus recursos, avaliar se essa pessoa conseguiria devolvê-los e negociar as condições de pagamento.

O sistema financeiro torna esse encontro muito mais viável. Ele permite que recursos sejam transferidos entre agentes, que pagamentos sejam realizados, que riscos sejam negociados e que direitos sobre ativos sejam mantidos e transferidos.

Chamamos de **superavitário** o agente com recursos disponíveis além de suas necessidades imediatas, e de **deficitário** aquele que precisa de recursos adicionais. A mesma pessoa ou empresa pode ocupar papéis distintos em momentos diferentes.

### Dois caminhos para captar recursos

Há dois mecanismos fundamentais para conectar Maria à indústria.

**Intermediação bancária.** Maria realiza uma aplicação no banco. O banco concede um empréstimo à indústria. Surgem dois contratos distintos: o banco deve dinheiro a Maria e a indústria deve dinheiro ao banco. Maria não se torna credora direta da indústria.

**Captação no mercado de capitais.** A indústria emite um título de dívida, isto é, um documento ou registro que representa seu compromisso de pagar valores em determinadas datas. Maria adquire esse título e passa a ter um direito financeiro contra a própria emissora.

Investidores, bancos e corretoras podem participar dos dois caminhos, mas com funções diferentes. O ponto decisivo é identificar **quem é a contraparte econômica do investidor e quem assume o risco de crédito**.

```aqf-widget
schema_version: "1.0"
id: funding-routes
type: scenario-analysis
title: "Dois caminhos para o mesmo capital"
learning_objective: "Identificar as relações de crédito e os fluxos financeiros na intermediação bancária e na emissão direta de dívida."
instruction: "Alterne a forma de financiamento da indústria e compare os pagamentos, os credores e os devedores. Altere o capital para observar a escala dos fluxos."
data:
  kind: hypothetical
  initial_capital_BRL: 100000
  bank_funding_rate_percent: 8
  bank_loan_rate_percent: 12
  direct_debt_rate_percent: 10
  maturity_years: 1
assumptions:
  - "Exemplo de fluxos contratuais simplificados, com mesmo principal e vencimento de um ano; pagamento integral no vencimento, sem custos ou inadimplência."
  - "Representamos financiamento e empréstimo do banco com valores coincidentes para comparar contratos; um banco real não precisa captar previamente um depósito específico para conceder cada empréstimo."
  - "Taxas meramente ilustrativas; riscos e condições dos dois caminhos não são necessariamente equivalentes."
inputs:
  - id: route
    label: "Forma de financiamento"
    type: select
    unit: "categoria"
    options:
      - {id: bank, label: "Intermediação bancária"}
      - {id: direct, label: "Emissão de título de dívida"}
    default: bank
  - {id: capital, label: "Capital inicial", type: slider, unit: "BRL", min: 50000, max: 200000, step: 25000, default: 100000}
model:
  definitions:
    - {symbol: route, unit: "categoria", meaning: "Rota selecionada"}
    - {symbol: capital, unit: "BRL", meaning: "Principal"}
    - {symbol: investor_return, unit: "BRL", meaning: "Juros recebidos por Maria no vencimento"}
    - {symbol: company_interest, unit: "BRL", meaning: "Juros pagos pela indústria no vencimento"}
    - {symbol: investor_payment, unit: "BRL", meaning: "Principal mais juros a receber por Maria"}
    - {symbol: company_payment, unit: "BRL", meaning: "Principal mais juros pagos pela indústria"}
    - {symbol: bank_difference, unit: "BRL", meaning: "Diferença bruta de juros no exemplo; não é lucro líquido"}
  expressions:
    - target: investor_return
      algorithm: "Se route=bank, capital*0.08; se route=direct, capital*0.10."
    - target: company_interest
      algorithm: "Se route=bank, capital*0.12; se route=direct, capital*0.10."
    - {target: investor_payment, formula: "capital + investor_return"}
    - {target: company_payment, formula: "capital + company_interest"}
    - {target: bank_difference, formula: "company_interest - investor_return"}
visualization:
  kind: flow-diagram
  layout: "Diagramas com nós de Maria, banco e indústria na rota bank; Maria e indústria na rota direct. Separar em dois painéis rotulados 'Hoje' e 'Daqui a um ano', mantendo o mesmo alinhamento dos nós. Setas de dinheiro iniciais vão da esquerda para a direita; no vencimento, da direita para a esquerda. Exibir valores em reais junto a cada seta e um rótulo de contrato por ligação. Em mobile empilhar os painéis. Não representar dinheiro preso em linha direta de repasse: são fluxos de dois contratos distintos."
  bank:
    today: "Maria → banco: capital (aplicação); banco → indústria: capital (empréstimo)."
    maturity: "Indústria → banco: company_payment; banco → Maria: investor_payment."
    claims: "Maria tem direito contra o banco; banco tem direito contra a indústria. O banco assume o risco de crédito da indústria e permanece obrigado segundo o contrato com Maria."
    takeaway: "Diferença bruta de juros do banco = bank_difference, antes de quaisquer despesas, perdas, impostos e custos."
  direct:
    today: "Maria → indústria: capital (aquisição do título emitido)."
    maturity: "Indústria → Maria: company_payment = investor_payment."
    claims: "Maria tem direito de crédito contra a indústria. Intermediários podem facilitar a emissão e prestar serviços, sem necessariamente assumir a dívida."
    takeaway: "Não há margem de intermediação bancária neste modelo; eventuais custos de emissão e intermediação não estão representados."
outputs:
  - {id: investor, variable: investor_return, label: "Juros recebidos por Maria", unit: "BRL", decimals: 2}
  - {id: borrower, variable: company_interest, label: "Juros pagos pela indústria", unit: "BRL", decimals: 2}
  - {id: gross-interest-difference, variable: bank_difference, label: "Diferença bruta de juros no banco", unit: "BRL", decimals: 2}
behavior:
  update: "Ambos os controles atualizam o mesmo estado. Ao trocar a rota, redesenhar nós, setas, contratos e titularidade dos direitos. Preservar o capital selecionado; na rota direct, manter métrica bank_difference=0 para testes, exibir 'Não se aplica — sem banco no exemplo' nessa métrica, não sugerir lucro ou custo zero em operações reais. Usar setas claramente distintas de rótulos de direitos de crédito; a linha de direitos não representa um terceiro fluxo de dinheiro."
  reset: true
  invalid_input: "Aceitar somente bank/direct e capital entre 50000 e 200000, em passos de 25000."
  persistence: false
experiments:
  - action: "Alterne de intermediação bancária para emissão de título."
    question: "Quem deve dinheiro a Maria em cada situação?"
    expected_insight: "Na primeira, o banco; na segunda, a emissora do título."
  - action: "Volte à rota bancária e examine a diferença entre os juros do empréstimo e os juros da aplicação."
    question: "Essa diferença representa o lucro líquido do banco?"
    expected_insight: "Não. O banco ainda incorre em custos, riscos e outras despesas."
fallback:
  description: "Com R$ 100.000, na rota bancária a indústria devolve R$ 112.000 ao banco, que devolve R$ 108.000 a Maria; diferença bruta de juros de R$ 4.000. Na rota direta, a indústria paga R$ 110.000 diretamente a Maria."
  default_inputs: {route: bank, capital: 100000}
  default_outputs: {investor_return: 8000, company_interest: 12000, investor_payment: 108000, company_payment: 112000, bank_difference: 4000}
  alternative_text: "Dois contratos na rota bancária, um contrato de dívida com a emissora na rota direta. A troca de rota muda contra quem Maria possui um direito."
validation:
  numerical_cases:
    - {name: bank_default, inputs: {route: bank, capital: 100000}, expected: {investor_return: 8000, company_interest: 12000, investor_payment: 108000, company_payment: 112000, bank_difference: 4000}, tolerance: 0.000001}
    - {name: direct_default_capital, inputs: {route: direct, capital: 100000}, expected: {investor_return: 10000, company_interest: 10000, investor_payment: 110000, company_payment: 110000, bank_difference: 0}, tolerance: 0.000001}
    - {name: bank_minimum, inputs: {route: bank, capital: 50000}, expected: {investor_return: 4000, company_interest: 6000, investor_payment: 54000, company_payment: 56000, bank_difference: 2000}, tolerance: 0.000001}
    - {name: bank_maximum, inputs: {route: bank, capital: 200000}, expected: {investor_return: 16000, company_interest: 24000, bank_difference: 8000}, tolerance: 0.000001}
    - {name: direct_maximum, inputs: {route: direct, capital: 200000}, expected: {investor_return: 20000, company_interest: 20000, investor_payment: 220000, company_payment: 220000, bank_difference: 0}, tolerance: 0.000001}
  invariants:
    - "Em ambos os cenários, a indústria recebe capital no início e devolve capital mais juros no vencimento."
    - "Na rota bank, a diferença bruta de juros é 4% do capital; na rota direct, juros recebidos por Maria e pagos pela indústria coincidem."
    - "A contraparte econômica de Maria corresponde à rota; nenhum diagrama indica que ela emprestou diretamente à indústria na rota bank."
  interactions:
    - "Alternar rota preserva capital e troca nós, fluxos e credores."
    - "Alterar capital redimensiona todos os valores monetários proporcionalmente."
    - "Restaurar volta à rota bank e ao estado de R$ 100000; leitura de fluxos funciona em desktop e mobile."
```

Um cuidado: os depósitos bancários e a concessão de crédito não seguem necessariamente uma sequência em que o banco recebe exatamente o dinheiro de um poupador antes de emprestá-lo a outro. Um empréstimo bancário pode criar um saldo em depósito; o banco precisa administrar suas fontes de financiamento (funding), liquidez, capital e riscos. Vamos explorar isso nas aulas de balanço e tesouraria.

## 4. O ecossistema de mercados e instituições

### Quatro famílias de mercados

A intermediação financeira não se resume a empréstimos. Podemos identificar quatro famílias de mercados de acordo com a finalidade predominante dos negócios:

| Mercado | Função econômica | Exemplo |
|---|---|---|
| Monetário | Movimentar liquidez e recursos de curto prazo | Um banco obtém recursos para fechar seu caixa diário. |
| Crédito | Financiar pessoas e empresas | Um banco concede crédito para aquisição de um equipamento. |
| Capitais | Permitir captação e negociação de títulos de dívida e participação no patrimônio | Uma empresa emite debêntures (títulos de dívida corporativa) ou ações. |
| Câmbio | Converter e negociar moedas | Uma importadora compra dólares para pagar um fornecedor estrangeiro. |

As fronteiras não são perfeitamente rígidas. Um banco pode atuar nos quatro mercados; um título de curto prazo pode conectar necessidades de crédito e de liquidez. O objetivo dessa classificação é compreender para que serve a operação.

### Quem faz o quê?

| Participante | Papel |
|---|---|
| Investidores e emissores | Investidores destinam recursos e assumem exposições; emissores captam capital ou dívida. |
| Bancos | Intermedeiam recursos, concedem crédito, prestam serviços financeiros e operam também por conta própria. |
| Instituições de pagamento | Viabilizam serviços de pagamento e movimentação de recursos; não são necessariamente bancos. |
| Gestores de recursos (*asset managers*) | Tomam decisões de investimento para fundos ou carteiras, dentro de seus mandatos. |
| Corretoras (*brokers*) | Intermedeiam o acesso e a execução de negócios para clientes. |
| Negociadores por conta própria (*dealers*) | Compram e vendem utilizando seu próprio balanço e assumindo a exposição decorrente. |
| Formadores de mercado (*market makers*) | Disponibilizam ofertas de compra e venda para fornecer liquidez, de acordo com as regras e estratégias aplicáveis. |
| Operadores de mercado e infraestruturas | Mantêm ambientes de negociação, registro, compensação, liquidação e depósito centralizado. |

No vocabulário de mercado, costuma-se chamar de **buy-side** o conjunto de instituições que tomam decisões de investimento e alocação de recursos, como gestoras e fundos de pensão; e de **sell-side** o conjunto de intermediários e fornecedores de produtos, cotações e serviços de negociação, como bancos de investimento e corretoras.

O nome não indica a direção da ordem: uma gestora buy-side também vende ações, e um banco sell-side também compra ativos. Uma instituição pode exercer diferentes papéis. A atividade, e não apenas o nome da instituição, determina a exposição e a responsabilidade.

### Quem define e supervisiona as regras?

No Brasil, o Sistema Financeiro Nacional (SFN) reúne participantes com três níveis de atuação: formulação de diretrizes, supervisão e operação. Para os mercados que estudaremos, vale conhecer este mapa:

| Instituição | Papel principal |
|---|---|
| CMN — Conselho Monetário Nacional | Define diretrizes gerais das políticas monetária, creditícia e cambial. |
| Banco Central do Brasil (BCB) | Executa a política monetária e exerce regulação, supervisão e outras funções dentro de suas competências, inclusive sobre instituições financeiras e sistemas de pagamento. |
| CVM — Comissão de Valores Mobiliários | Regula e fiscaliza o mercado de valores mobiliários, incluindo atividades de emissores, intermediários e mercados organizados sob sua competência. |
| Operadores | Prestam os serviços e realizam as atividades de mercado: bancos, corretoras, bolsas e outras instituições. |

Há também ramos de seguros e previdência complementar, com órgãos próprios. Para esta trilha, o foco será o ramo monetário, de crédito, capitais e câmbio.

A B3, por exemplo, opera infraestruturas de negociação e pós-negociação. Ela não é o Banco Central nem a CVM: administra serviços de mercado sob regras e supervisão aplicáveis.

## 5. Mercado primário e secundário — Para quem vai o dinheiro?

Imagine que uma empresa emita um lote de 1.000 novas ações por R$ 100 cada. Um investidor A compra todas as ações e a empresa recebe R$ 100 mil, antes de custos de emissão. O investidor passa a possuir uma participação no capital da empresa, por meio das ações.

Isso é **mercado primário**: a emissão de novos ativos permite que o emissor obtenha recursos.

Algum tempo depois, o investidor A vende 400 dessas ações ao investidor B por R$ 120 cada. O investidor B paga R$ 48 mil ao investidor A. A empresa não recebe esses R$ 48 mil: as ações já existiam, e agora apenas mudam de proprietário.

Isso é **mercado secundário**.

```aqf-widget
schema_version: "1.0"
id: primary-secondary
type: financial-simulator
title: "Siga o dinheiro e as ações"
learning_objective: "Distinguir a captação do emissor na emissão de ações da transferência de ativos entre investidores."
instruction: "A empresa já emitiu 1.000 ações a R$ 100. Altere a quantidade revendida por A e o preço da revenda; compare os dois momentos."
data:
  kind: hypothetical
  issued_shares: 1000
  issuance_price_BRL_per_share: 100
  description: "Lote específico de ações novas; não representa necessariamente todo o capital da sociedade."
assumptions:
  - "Emissão integralmente adquirida por A; revenda concluída entre A e B, sem custos."
  - "Não há nova emissão, recompra, dividendos ou mudança no lote durante a revenda."
inputs:
  - {id: q, label: "Quantidade revendida a B", type: slider, unit: "ações", min: 100, max: 1000, step: 100, default: 400}
  - {id: price, label: "Preço na revenda", type: slider, unit: "BRL/ação", min: 80, max: 150, step: 5, default: 120}
model:
  definitions:
    - {symbol: q, unit: "ações", meaning: "Quantidade transferida de A a B"}
    - {symbol: price, unit: "BRL/ação", meaning: "Preço negociado"}
    - {symbol: issuance_cash, unit: "BRL", meaning: "Recursos recebidos pela emissora na emissão"}
    - {symbol: secondary_cash, unit: "BRL", meaning: "Pagamento de B a A pela revenda"}
    - {symbol: issuer_secondary_cash, unit: "BRL", meaning: "Recursos recebidos pela emissora na revenda"}
    - {symbol: shares_a, unit: "ações", meaning: "Ações do lote remanescentes em A"}
    - {symbol: shares_b, unit: "ações", meaning: "Ações do lote transferidas a B"}
    - {symbol: shares_total, unit: "ações", meaning: "Total de ações do lote após a revenda"}
  expressions:
    - {target: issuance_cash, formula: "1000 * 100"}
    - {target: secondary_cash, formula: "q * price"}
    - {target: issuer_secondary_cash, formula: "0"}
    - {target: shares_a, formula: "1000 - q"}
    - {target: shares_b, formula: "q"}
    - {target: shares_total, formula: "shares_a + shares_b"}
visualization:
  kind: flow-diagram
  layout: "Dois painéis em sequência, '1. Emissão (mercado primário)' e '2. Revenda (mercado secundário)'. Mostrar setas de dinheiro azuis e de ações verdes, rotuladas explicitamente, apontando em sentidos opostos. No primeiro, A paga R$ 100.000 à empresa e recebe 1.000 ações novas. No segundo, B paga secondary_cash a A e recebe q ações. A empresa aparece em nó neutro com texto 'Não recebe recursos nesta revenda', sem seta de dinheiro ou ações conectada a ela. Abaixo, barra empilhada de posse do lote: 1.000 ações de A antes, shares_a e shares_b depois, em escala de 0–1.000, cores distintas e rótulos numéricos. Se shares_a=0, mostrar valor zero em legenda sem segmento fictício."
  labels: ["Dinheiro", "Ações", "Empresa emissora", "Investidor A", "Investidor B"]
outputs:
  - {id: primary-cash, variable: issuance_cash, label: "Captação da empresa na emissão", unit: "BRL", decimals: 2}
  - {id: resale-cash, variable: secondary_cash, label: "Pagamento de B a A", unit: "BRL", decimals: 2}
  - {id: issuer-secondary, variable: issuer_secondary_cash, label: "Nova entrada de caixa na empresa pela revenda", unit: "BRL", decimals: 2}
  - {id: total-shares, variable: shares_total, label: "Total de ações do lote", unit: "ações", decimals: 0}
behavior:
  update: "Atualizar valores e setas apenas no painel secundário e na barra de posse depois; painel primário e ações totais permanecem fixos. Apresentar fluxo monetário e fluxo de ações separadamente; não mostrar lucro de A nem alterar receita da empresa. Cada nova configuração parte da emissão original, sem acumular revendas."
  reset: true
  invalid_input: "Aceitar q inteiro de 100 a 1000 em passos de 100 e price de 80 a 150 em passos de 5."
  persistence: false
experiments:
  - action: "Aumente o preço de revenda de R$ 120 para R$ 150, mantendo 400 ações."
    question: "A empresa recebe dinheiro adicional por causa dessa valorização?"
    expected_insight: "Não. O pagamento entre investidores muda, enquanto a captação na emissão permanece R$ 100 mil."
  - action: "Revenda todas as 1.000 ações a B."
    question: "Quantas ações novas surgem nessa negociação?"
    expected_insight: "Nenhuma. O lote existente muda de proprietário."
fallback:
  description: "A compra 1.000 ações novas a R$ 100, pagando R$ 100.000 à emissora. Depois B compra 400 ações de A por R$ 120, pagando R$ 48.000 a A. A mantém 600 ações, B possui 400; a emissora não recebe dinheiro nessa revenda."
  default_inputs: {q: 400, price: 120}
  default_outputs: {issuance_cash: 100000, secondary_cash: 48000, issuer_secondary_cash: 0, shares_a: 600, shares_b: 400, shares_total: 1000}
  alternative_text: "Na emissão, dinheiro vai à empresa em troca de ações novas. Na revenda, dinheiro e ações existentes circulam entre investidores."
validation:
  numerical_cases:
    - {name: baseline, inputs: {q: 400, price: 120}, expected: {issuance_cash: 100000, secondary_cash: 48000, issuer_secondary_cash: 0, shares_a: 600, shares_b: 400, shares_total: 1000}, tolerance: 0.000001}
    - {name: higher_price, inputs: {q: 400, price: 150}, expected: {secondary_cash: 60000, issuer_secondary_cash: 0, shares_a: 600, shares_b: 400, shares_total: 1000}, tolerance: 0.000001}
    - {name: all_shares, inputs: {q: 1000, price: 80}, expected: {secondary_cash: 80000, issuer_secondary_cash: 0, shares_a: 0, shares_b: 1000, shares_total: 1000}, tolerance: 0.000001}
    - {name: minimum, inputs: {q: 100, price: 80}, expected: {secondary_cash: 8000, shares_a: 900, shares_b: 100, shares_total: 1000}, tolerance: 0.000001}
    - {name: maximum, inputs: {q: 1000, price: 150}, expected: {secondary_cash: 150000, issuer_secondary_cash: 0, shares_a: 0, shares_b: 1000, shares_total: 1000}, tolerance: 0.000001}
  invariants:
    - "issuance_cash=100000 e issuer_secondary_cash=0 em qualquer cenário."
    - "shares_a+shares_b=1000; nenhuma quantidade negativa."
    - "B paga exatamente q*price a A; a revenda não cria ações."
  interactions:
    - "Alterar preço modifica apenas pagamento da revenda; alterar q também modifica a barra de posse."
    - "Painel de emissão fixo e setas corretamente direcionadas; sem seta de revenda para a empresa."
    - "Restaurar recupera baseline; rótulos de ações e moeda são visíveis em telas estreitas."
```

Se o mercado secundário não oferece dinheiro novo diretamente à empresa, por que é tão importante para ela?

Porque investir é mais atraente quando existe a possibilidade de vender o ativo posteriormente. Um mercado secundário líquido facilita a saída dos investidores, o que pode favorecer futuras captações. *Liquidez*, aqui, é a facilidade de negociar uma quantidade desejada sem demora ou impacto excessivo no preço.

## 6. Bolsa e balcão — Onde e como as pessoas negociam?

Na Aula 01, vimos um livro de ofertas. Esse livro é um mecanismo de negociação: diversos participantes enviam ofertas, que podem ser executadas segundo as regras do ambiente.

O ambiente que possibilita essas operações é frequentemente chamado de **venue** (*trading venue*). Uma bolsa é um tipo de venue organizada, com regras de acesso, negociação e divulgação de informações.

Compare duas situações:

- Uma gestora quer comprar ações negociadas em bolsa. Por meio da corretora, envia sua ordem para um ambiente em que diversas ofertas podem competir.
- Uma importadora precisa comprar US$ 1 milhão. Solicita cotações a três bancos; cada banco observa suas condições de mercado e oferece um preço. A empresa aceita uma proposta e negocia com aquele banco como contraparte.

A segunda situação ilustra negociação de **balcão** (*over-the-counter*, OTC). Frequentemente ocorre por negociação bilateral ou solicitação de cotação (*request for quote*, RFQ), inclusive em sistemas eletrônicos.

| Dimensão | Bolsa, exemplo típico | Balcão, exemplo típico |
|---|---|---|
| Formação do negócio | Interação de ofertas em ambiente multilateral | Cotação ou acordo entre contrapartes, eventualmente por plataforma multilateral |
| Instrumentos | Frequentemente padronizados | Podem ser padronizados ou adaptados às partes |
| Transparência e acesso | Regras próprias do ambiente, normalmente com divulgação de mercado | Dependem do instrumento, da plataforma e das regras aplicáveis |
| Pós-negociação | Frequentemente usa infraestrutura centralizada | Pode ser bilateral, registrada ou compensada centralmente |

No Brasil, vale ainda distinguir **bolsa**, **balcão organizado** (ambientes autorizados que podem oferecer negociação e registro) e **balcão não organizado**. São categorias que dependem das características e regras do mercado, não apenas da aparência da interface.

> **Common Pitfall** — Balcão não é sinônimo de mercado ilegal, sem supervisão, manual ou sem compensação central. Da mesma forma, nem toda negociação eletrônica ocorre em bolsa. São aspectos distintos: como o negócio é acordado, onde é registrado e como será liquidado.

## 7. Depois do negócio — Negociar não é liquidar

### O que falta depois de comprar uma ação?

Imagine uma compra em bolsa de 100 ações a R$ 10. O negócio foi confirmado às 10h. A partir desse momento, o comprador assumiu a obrigação de pagar R$ 1.000 e o vendedor assumiu a obrigação de entregar 100 ações.

Mas confirmar que o negócio aconteceu não significa que dinheiro e ações já foram definitivamente transferidos.

| Etapa ou função | O que acontece |
|---|---|
| Negociação (*execution*) | O negócio é acordado: ativo, preço, quantidade e condições. |
| Compensação (*clearing*) | São apuradas as obrigações a cumprir; uma câmara de compensação pode apurar saldos líquidos. |
| Liquidação (*settlement*) | O dinheiro e os ativos são transferidos definitivamente segundo as regras aplicáveis. |
| Depósito centralizado (*central securities depository*, CSD) | Mantém contas e assegura a integridade dos títulos depositados no sistema central. |
| Custódia (*custody*) | Guarda ou controla ativos por conta do titular e presta serviços relacionados a esses ativos. |
| Registro (*trade repository*) | Mantém o registro de dados das operações, quando aplicável; não necessariamente compensa ou liquida. |

O dia da negociação costuma ser representado por D (ou T, em inglês). Uma liquidação em D+2, por exemplo, ocorre dois dias úteis depois, segundo o calendário aplicável. O prazo efetivo depende do instrumento e do mercado.

Uma infraestrutura pode desempenhar várias dessas funções. Mas conceitualmente elas são diferentes. Um sistema que registra uma negociação, por exemplo, não necessariamente garante sua liquidação.

### Por que existe uma contraparte central?

Suponha que três participantes de mercado tenham realizado negócios e todos precisem entregar ações ou dinheiro no fim do dia.

Sem compensação, cada negócio pode exigir uma transferência independente. Se existir uma infraestrutura que compense as obrigações compatíveis, os participantes podem liquidar apenas seus saldos líquidos.

Em mercados com uma **contraparte central** (*central counterparty*, CCP), ela se interpõe juridicamente nos negócios elegíveis. Para os participantes que acessam a CCP diretamente, ela assume a posição de contraparte das obrigações compensadas. Assim, em vez de depender exclusivamente de cada contraparte original, esses participantes passam a depender da infraestrutura e de suas regras de gerenciamento de risco.

Vamos utilizar um exemplo simples de compensação multilateral, sem custos, com todos os negócios sobre a mesma ação, a R$ 10, e com a mesma data de liquidação.

```aqf-widget
schema_version: "1.0"
id: clearing-netting
type: financial-simulator
title: "Do volume negociado ao valor a liquidar"
learning_objective: "Entender como a compensação reduz as transferências necessárias sem alterar os negócios executados."
instruction: "A compra 100 ações de B; B compra 60 ações de C; C compra uma quantidade ajustável de A. Altere a terceira compra e compare as obrigações brutas e líquidas."
data:
  kind: hypothetical
  price_BRL_per_share: 10
  trades:
    - {buyer: A, seller: B, shares: 100}
    - {buyer: B, seller: C, shares: 60}
    - {buyer: C, seller: A, shares: q}
assumptions:
  - "Todos os negócios são sobre o mesmo ativo, na mesma moeda, com a mesma data de liquidação e elegíveis para a mesma compensação multilateral."
  - "Participantes A, B e C acessam a infraestrutura no modelo simplificado. Negócios aceitos e integralmente cumpridos; sem custos, falhas ou obrigações adicionais."
  - "O volume bruto é contado uma vez por negócio, sem duplicar as pontas compradora e vendedora."
inputs:
  - {id: q, label: "Ações que C compra de A", type: slider, unit: "ações", min: 0, max: 100, step: 10, default: 20}
model:
  definitions:
    - {symbol: q, unit: "ações", meaning: "Terceira compra; 0 significa não realizar esse negócio"}
    - {symbol: a_shares, unit: "ações", meaning: "Saldo líquido em ações de A; positivo a receber"}
    - {symbol: b_shares, unit: "ações", meaning: "Saldo líquido em ações de B; positivo a receber"}
    - {symbol: c_shares, unit: "ações", meaning: "Saldo líquido em ações de C; positivo a receber"}
    - {symbol: a_cash, unit: "BRL", meaning: "Saldo líquido em dinheiro de A; positivo a receber"}
    - {symbol: b_cash, unit: "BRL", meaning: "Saldo líquido em dinheiro de B; positivo a receber"}
    - {symbol: c_cash, unit: "BRL", meaning: "Saldo líquido em dinheiro de C; positivo a receber"}
    - {symbol: gross_shares, unit: "ações", meaning: "Quantidade bruta transferida se cada negócio fosse liquidado individualmente"}
    - {symbol: net_shares, unit: "ações", meaning: "Soma das quantidades líquidas a entregar; igual ao total a receber"}
    - {symbol: gross_cash, unit: "BRL", meaning: "Soma dos pagamentos brutos dos negócios"}
    - {symbol: net_cash, unit: "BRL", meaning: "Soma dos pagamentos líquidos devidos pelos participantes pagadores"}
    - {symbol: reduction, unit: "%", meaning: "Redução do montante total de pagamentos sob compensação"}
  expressions:
    - {target: a_shares, formula: "100 - q"}
    - {target: b_shares, formula: "60 - 100"}
    - {target: c_shares, formula: "q - 60"}
    - {target: a_cash, formula: "-10 * a_shares"}
    - {target: b_cash, formula: "-10 * b_shares"}
    - {target: c_cash, formula: "-10 * c_shares"}
    - {target: gross_shares, formula: "160 + q"}
    - {target: net_shares, formula: "max(a_shares,0) + max(b_shares,0) + max(c_shares,0)"}
    - {target: gross_cash, formula: "10 * gross_shares"}
    - {target: net_cash, formula: "max(-a_cash,0) + max(-b_cash,0) + max(-c_cash,0)"}
    - {target: reduction, formula: "100 * (1 - net_cash/gross_cash)"}
visualization:
  kind: clearing-comparison
  layout: "Parte superior com os três negócios em tabela (comprador, vendedor, quantidade, dinheiro devido pelo comprador); destacar a terceira linha variável e marcar 'sem terceiro negócio' quando q=0. Ao lado ou abaixo, painel 'Após compensação' com A, B e C listados, cada um com saldo líquido em ações e em dinheiro. Para cada saldo, indicar sinal numérico e texto a receber (positivo), a entregar/pagar (negativo) ou sem obrigação (zero). No estado inicial mostrar A +80 ações e −R$ 800; B −40 ações e +R$ 400; C −40 ações e +R$ 400. Representar os saldos por tabela e setas opcionais para um nó 'Ambiente de compensação', não inventar transferências bilaterais específicas. Abaixo, duas barras com mesma escala fixa 0–2600 BRL para gross_cash e net_cash e resultado reduction. Informar que são somas dos pagamentos devidos, sem duplicar recebimentos. Não afirmar que todo o dinheiro passa fisicamente pela CCP. Usar rótulos e sinais além de cor."
outputs:
  - {id: gross-amount, variable: gross_cash, label: "Pagamentos brutos", unit: "BRL", decimals: 2}
  - {id: net-amount, variable: net_cash, label: "Pagamentos líquidos", unit: "BRL", decimals: 2}
  - {id: saving, variable: reduction, label: "Redução das transferências de dinheiro", unit: "%", decimals: 2}
  - {id: gross-quantity, variable: gross_shares, label: "Ações a transferir sem compensação", unit: "ações", decimals: 0}
  - {id: net-quantity, variable: net_shares, label: "Ações a transferir após compensação", unit: "ações", decimals: 0}
behavior:
  update: "Recalcular todos os saldos, tabelas, barras e métricas a cada alteração de q. Exibir saldo zero como 'sem obrigação líquida'; evitar que −0 apareça. Manter gross_cash como montante negociado, nunca alterá-lo em função do netting. Comparação representa dois modos de liquidar o mesmo conjunto de negócios selecionado, não novos negócios."
  reset: true
  invalid_input: "Aceitar q de 0 a 100 em passos de 10; sem valores negativos ou fora do passo."
  persistence: false
experiments:
  - action: "Ajuste q para 60 ações."
    question: "Por que C fica sem obrigações líquidas, embora tenha negociado?"
    expected_insight: "C vendeu e comprou 60 ações pelo mesmo preço, de modo que suas obrigações de ambas as naturezas se anulam no exemplo."
  - action: "Ajuste q para 100 ações."
    question: "O valor negociado foi maior do que no cenário inicial. O valor líquido também aumentou?"
    expected_insight: "Não. Os pagamentos brutos chegam a R$ 2.600 e os líquidos somam R$ 400. Saldos dependem da direção das operações de cada participante."
fallback:
  description: "A compra 100 ações de B (R$ 1.000), B compra 60 ações de C (R$ 600), C compra 20 ações de A (R$ 200). A recebe 80 ações e paga R$ 800; B e C entregam 40 ações e recebem R$ 400 cada. Total bruto: R$ 1.800 e 180 ações. Total líquido de pagamentos: R$ 800 e 80 ações. Redução de 55,56%."
  default_inputs: {q: 20}
  default_outputs: {a_shares: 80, b_shares: -40, c_shares: -40, a_cash: -800, b_cash: 400, c_cash: 400, gross_shares: 180, net_shares: 80, gross_cash: 1800, net_cash: 800, reduction: 55.555555555556}
  alternative_text: "Cada negócio tem comprador e vendedor. Depois de apurar saldos por participante, os totais líquidos de dinheiro e ações diminuem, sem alterar os negócios já realizados."
validation:
  numerical_cases:
    - {name: baseline, inputs: {q: 20}, expected: {a_shares: 80, b_shares: -40, c_shares: -40, a_cash: -800, b_cash: 400, c_cash: 400, gross_shares: 180, net_shares: 80, gross_cash: 1800, net_cash: 800, reduction: 55.555555555556}, tolerance: 0.000001}
    - {name: no_third_trade, inputs: {q: 0}, expected: {a_shares: 100, b_shares: -40, c_shares: -60, gross_shares: 160, net_shares: 100, gross_cash: 1600, net_cash: 1000, reduction: 37.5}, tolerance: 0.000001}
    - {name: c_nets_out, inputs: {q: 60}, expected: {a_shares: 40, b_shares: -40, c_shares: 0, c_cash: 0, gross_shares: 220, net_shares: 40, gross_cash: 2200, net_cash: 400, reduction: 81.818181818182}, tolerance: 0.000001}
    - {name: both_buyers, inputs: {q: 80}, expected: {a_shares: 20, b_shares: -40, c_shares: 20, a_cash: -200, b_cash: 400, c_cash: -200, gross_cash: 2400, net_cash: 400, reduction: 83.333333333333}, tolerance: 0.000001}
    - {name: upper_domain, inputs: {q: 100}, expected: {a_shares: 0, b_shares: -40, c_shares: 40, a_cash: 0, b_cash: 400, c_cash: -400, gross_shares: 260, net_shares: 40, gross_cash: 2600, net_cash: 400, reduction: 84.615384615385}, tolerance: 0.000001}
  invariants:
    - "A soma dos três saldos de ações e a soma dos três saldos de dinheiro são ambas zero."
    - "net_shares é também a soma absoluta dos saldos negativos de ações; net_cash é também a soma dos saldos positivos de dinheiro."
    - "net_cash=10*net_shares neste caso específico de preço único; gross_cash=10*gross_shares."
    - "0 <= net_cash <= gross_cash, gross_cash>0. O número bruto de negócios efetivamente realizados é 2 se q=0, 3 caso contrário."
  interactions:
    - "q=60: C tem dois saldos zero e deve ser mostrado como sem obrigação líquida; q=80: C tem ações a receber e dinheiro a pagar."
    - "Atualizar simultaneamente o quadro de negócios, os saldos e ambas as barras; reset retorna a q=20."
    - "Sem sobreposição de valores e sinais; tabelas legíveis em desktop e mobile, sem depender de cor."
```

Compensar não equivale a eliminar todo o risco. Uma CCP administra o risco dos participantes por meio de mecanismos como garantias, limites e regras para situações de inadimplência. Isso não significa que a CCP seja infalível ou que haja proteção contra prejuízos decorrentes da queda do preço de um ativo.

Uma lógica importante na liquidação de títulos é a **entrega contra pagamento** (*delivery versus payment*, DvP): a transferência final do título é condicionada à transferência final do dinheiro e vice-versa, conforme o desenho do sistema. Isso reduz o risco de uma parte entregar o principal e não receber a contrapartida.

No Brasil, o **Sistema de Pagamentos Brasileiro (SPB)** reúne infraestruturas de transferência, registro, depósito e liquidação, além de arranjos de pagamento. O dinheiro que usamos e os ativos que negociamos dependem de sistemas capazes de registrar e efetivar essas obrigações.

> **Quant Perspective** — Uma confirmação de execução e uma confirmação de liquidação não são o mesmo evento em um sistema. O software precisa saber se um negócio foi executado, se foi aceito na compensação e se as transferências já são definitivas. Confundir esses estados pode produzir saldos, disponibilidades e posições inconsistentes.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "Toda compra de ações financia diretamente a empresa." | Na emissão primária, o emissor capta. Na revenda, o pagamento vai ao vendedor do ativo. |
| "O banco só empresta o dinheiro de um depositante específico." | Os contratos são distintos; o banco administra seu balanço, suas fontes de financiamento e seus riscos. |
| "Buy-side é quem compra e sell-side é quem vende." | Esses termos descrevem funções econômicas; ambos podem comprar e vender. |
| "Balcão é necessariamente um mercado sem regulação." | A forma de negociação não determina, por si só, a regulação nem a organização do pós-trade. |
| "Executado significa liquidado." | Execução cria uma obrigação; liquidação realiza as transferências definitivas. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Procure identificar quem deve o quê a quem, para onde vai o dinheiro e em que etapa a operação está."
questions:
  - id: bank-counterparty
    type: single-choice
    learning_objective: "Identificar os contratos da intermediação bancária."
    prompt: "Maria possui uma aplicação que representa uma dívida de um banco. O banco empresta o mesmo valor a uma indústria. Contra quem Maria possui o direito de receber o pagamento de sua aplicação?"
    options:
      - {id: a, label: "Contra a indústria, diretamente."}
      - {id: b, label: "Contra o banco, nos termos da aplicação."}
      - {id: c, label: "Contra a bolsa de valores."}
    answer:
      correct_ids: [b]
      explanation: "A aplicação e o empréstimo são obrigações contratuais distintas. Maria é credora do banco, que é credor da indústria."
    feedback:
      correct: "Isso. Identificar a contraparte é essencial para entender a exposição."
      incorrect: "Separe os dois contratos e identifique quem assumiu a obrigação diante de Maria."
  - id: participant
    type: single-choice
    learning_objective: "Distinguir função de mercado de direção de uma ordem."
    prompt: "Uma gestora vende ações de uma carteira. Um banco que atua como dealer compra essas ações por conta própria. A venda transforma a gestora em uma instituição sell-side?"
    options:
      - {id: a, label: "Sim, porque realizou uma venda."}
      - {id: b, label: "Sim, porque toda gestora é uma corretora."}
      - {id: c, label: "Não; buy-side e sell-side descrevem funções econômicas, não o lado de uma ordem específica."}
    answer:
      correct_ids: [c]
      explanation: "A gestora continua tomando decisões de investimento para uma carteira. A direção de uma negociação não redefine sua função."
    feedback:
      correct: "Correto. Um participante buy-side pode comprar ou vender ativos."
      incorrect: "Pense no serviço ou função do participante, independentemente da direção do negócio."
  - id: primary-secondary
    type: single-choice
    learning_objective: "Identificar o destinatário do dinheiro em mercado secundário."
    prompt: "Uma empresa emitiu ações no ano passado. Hoje, você compra 200 dessas ações de outro investidor por R$ 50 cada. Quem recebe os R$ 10 mil da transação, sem considerar custos?"
    options:
      - {id: a, label: "O investidor vendedor."}
      - {id: b, label: "A companhia emissora."}
      - {id: c, label: "A CVM."}
    answer:
      correct_ids: [a]
      explanation: "Como as ações já existem, trata-se de transferência no mercado secundário. O dinheiro vai ao vendedor, e as ações ao comprador."
    feedback:
      correct: "Correto. Não houve uma emissão de novas ações."
      incorrect: "Identifique se existem ações novas ou se um ativo existente está mudando de proprietário."
  - id: otc
    type: single-choice
    learning_objective: "Reconhecer o que caracteriza um negócio de balcão."
    prompt: "Uma importadora solicita cotações eletronicamente a três bancos e aceita a proposta de um deles. Qual conclusão é adequada?"
    options:
      - {id: a, label: "A negociação é em bolsa porque ocorreu eletronicamente."}
      - {id: b, label: "A negociação pode ser de balcão, mesmo sendo eletrônica e sujeita a regras."}
      - {id: c, label: "Toda negociação de balcão é proibida."}
    answer:
      correct_ids: [b]
      explanation: "O mecanismo descrito é uma negociação por cotação entre contrapartes. O uso de software não implica negociação em bolsa, e OTC não significa ausência de regulação."
    feedback:
      correct: "Isso. Distinga meio eletrônico, mecanismo de negociação e categoria de mercado."
      incorrect: "Considere como o negócio é acordado e com quem, e não apenas a tecnologia utilizada."
  - id: sfn
    type: single-choice
    learning_objective: "Distinguir instituições reguladoras de operadores de mercado."
    prompt: "Qual instituição brasileira tem como uma de suas principais atribuições a regulação e fiscalização do mercado de valores mobiliários?"
    options:
      - {id: a, label: "Uma corretora que executa ordens."}
      - {id: b, label: "Uma empresa que emite ações."}
      - {id: c, label: "Comissão de Valores Mobiliários (CVM)."}
    answer:
      correct_ids: [c]
      explanation: "A CVM atua na regulação e supervisão do mercado de valores mobiliários dentro de sua competência. Corretoras e companhias exercem atividades de mercado."
    feedback:
      correct: "Correto. Diferencie operadores de autoridades."
      incorrect: "Procure a instituição responsável pela fiscalização, não aquela que realiza negócios."
  - id: clearing
    type: numeric
    learning_objective: "Calcular obrigações líquidas em um exemplo com compensação."
    prompt: "A compra 100 ações de B, B compra 60 de C e C compra 60 de A, todas a R$ 10, no mesmo ciclo de liquidação. Qual é o total de dinheiro a pagar pelos participantes pagadores após a compensação, em reais, sem duplicar os recebimentos?"
    answer:
      expected_value: 400
      unit: "BRL"
      tolerance: 0.01
      explanation: "A recebe 40 ações e paga R$ 400 líquidos; B entrega 40 ações e recebe R$ 400; C tem saldo zero. O montante líquido a pagar é R$ 400, embora o volume bruto seja R$ 2.200."
    feedback:
      correct: "Correto. Compensar obrigações reduz o montante a transferir, não o volume dos negócios."
      incorrect: "Apure compras menos vendas de cada participante e some apenas os valores líquidos que precisam ser pagos."
  - id: settlement
    type: single-choice
    learning_objective: "Distinguir execução e liquidação."
    prompt: "Uma ordem já foi executada e a obrigação de pagar e entregar ativos foi confirmada, mas as transferências definitivas ainda não ocorreram. Qual é a situação?"
    options:
      - {id: a, label: "A negociação ocorreu, mas a liquidação ainda está pendente."}
      - {id: b, label: "A liquidação já ocorreu porque o preço foi definido."}
      - {id: c, label: "Não existe obrigação até o dinheiro ser transferido."}
    answer:
      correct_ids: [a]
      explanation: "O negócio confirmado cria obrigações; a liquidação definitiva é uma etapa distinta. Pode haver um intervalo entre ambas."
    feedback:
      correct: "Isso. Estados distintos devem ter representações distintas em um sistema."
      incorrect: "Separe o acordo que cria a obrigação de seu cumprimento definitivo."
  - id: ccp
    type: single-choice
    learning_objective: "Entender o papel e a limitação de uma CCP."
    prompt: "Uma operação elegível é compensada por uma contraparte central. Qual afirmação está correta?"
    options:
      - {id: a, label: "A contraparte central garante que o preço do ativo não irá cair."}
      - {id: b, label: "A contraparte central assume o papel de contraparte das obrigações compensadas e gerencia riscos, sem eliminar todo risco de mercado ou inadimplência."}
      - {id: c, label: "A contraparte central serve apenas para armazenar o histórico dos preços."}
    answer:
      correct_ids: [b]
      explanation: "CCPs se interpõem nas obrigações elegíveis e adotam controles de risco. Isso não protege o investidor de perdas de preço nem torna toda inadimplência impossível."
    feedback:
      correct: "Correto. Risco de contraparte e risco de mercado são coisas distintas."
      incorrect: "Pense em quem fica responsável pelo cumprimento das obrigações, não em quem determina ou assegura um preço."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: b, c, a, b, c, 400 BRL (tolerância absoluta 0,01), a, b, respectivamente."
  - "Pergunta numérica aceita 400 e 400,00; campo vazio não equivale a zero."
  - "Não mostrar gabarito antes da tentativa de cada pergunta; permitir nova tentativa com feedback e explicação."
  - "Fallback e impressão separam perguntas e respostas."
```

## 10. Key Takeaways

- O sistema financeiro facilita a circulação de recursos e conecta diferentes necessidades econômicas. Compreender os contratos permite identificar credores, devedores e riscos.
- Bancos, investidores, gestores, corretoras, dealers e infraestruturas exercem papéis distintos, frequentemente dentro de uma mesma cadeia de negócios.
- No mercado primário, novas emissões possibilitam captação; no secundário, ativos existentes mudam de proprietário.
- Bolsa e balcão são formas distintas de organizar negócios. Negociação eletrônica, transparência, registro e liquidação são características que devem ser analisadas separadamente.
- Negociar, compensar, liquidar e custodiar são funções diferentes. A compensação pode reduzir o montante a transferir; a liquidação efetiva obrigações.

**Próxima aula — Microestrutura de mercado:** vamos aprofundar a dinâmica da negociação, entendendo como ordens, liquidez, preços e participantes interagem dentro de uma venue.

## 11. Referências

- Banco Central do Brasil. [Sistema Financeiro Nacional](https://www.bcb.gov.br/estabilidadefinanceira/sfn). Organização do SFN, papéis dos agentes e classificação dos mercados.
- Portal do Investidor (CVM). [Mercado Primário x Mercado Secundário](https://www.gov.br/investidor/pt-br/investir/como-investir/como-funciona-a-bolsa/mercado-primario-x-mercado-secundario/). Captação e negociação entre investidores.
- Comissão de Valores Mobiliários. [Resolução CVM 135](https://conteudo.cvm.gov.br/legislacao/resolucoes/resol135.html) e [Estudo sobre internalização de ordens (2024), seção II.2.2](https://www.gov.br/cvm/pt-br/centrais-de-conteudo/publicacoes/estudos/20240509-estudo-asa-air-internalizacao-de-ordens.pdf). Características dos mercados organizados de bolsa e balcão e do balcão não organizado. Referências para a distinção institucional, não para reproduzir regras operacionais específicas.
- Banco Central do Brasil. [Sistema de Pagamentos Brasileiro](https://www.bcb.gov.br/estabilidadefinanceira/spb). Arranjos de pagamentos e funções das infraestruturas.
- Bank of England. [Money creation in the modern economy](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy) (2014). Criação de depósitos pelo crédito bancário; aprofundamento para as aulas de balanço e tesouraria.
- B3. [Compensação, liquidação e gerenciamento de riscos](https://www.b3.com.br/pt_br/regulacao/estrutura-normativa/regulamentos-e-manuais/compensacao-liquidacao-e-gerenciamento-de-riscos.htm). Exemplo público de infraestrutura de pós-negociação e contraparte central.
- CPSS–IOSCO. *Principles for Financial Market Infrastructures* (2012). [Publicação](https://www.bis.org/publications/principles-financial-market-infrastructures.pdf). Conceitos de compensação, liquidação, contraparte central e entrega contra pagamento; leitura complementar para a Aula 15.
- BIS/CPMI–IOSCO. [PFMI database — tipos de infraestruturas](https://www.bis.org/committees/cpmi/pfmi/l2-database). Definições de sistemas de pagamento, depositárias centrais, sistemas de liquidação, CCPs e registradoras.

<!-- AUTHOR: Aula 03, versão 0.1.0, fonte canônica para produção HTML. Framework preservado: Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema 1.0. Referências institucionais conferidas em 28/12/2026; números inteiramente hipotéticos. Conteúdo introdutório, com aprofundamentos de risco, balanço, margem, ciclo de vida e microestrutura reservados às respectivas aulas. Especificações de componentes e gabaritos destinam-se ao agente implementador. As durações incluem leitura complementar, experimentação e discussão; não são tempo de leitura contínua. -->
