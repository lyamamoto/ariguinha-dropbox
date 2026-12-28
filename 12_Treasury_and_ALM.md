---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 3
week_title: "Banking & Treasury"
lesson_number: 12
lesson_id: "aqf-w03-l12"
title: "Tesouraria bancária e ALM"
version: "0.1.0"
status: "draft"
guiding_question: "Como uma instituição transforma ativos e passivos de prazos, moedas e taxas diferentes em um balanço que consegue financiar, pagar e administrar?"
prerequisites: ["aqf-w01-l02", "aqf-w01-l03", "aqf-w01-l05", "aqf-w02-l07", "aqf-w02-l09", "aqf-w02-l10", "aqf-w03-l11"]
learning_objectives:
  - "Distinguir a gestão central de funding e liquidez, a função de ALM e a atividade de negociação de uma mesa de trading."
  - "Construir uma projeção de caixa por vencimentos, reconhecendo descasamentos, risco de refinanciamento e liquidez disponível."
  - "Estimar a sensibilidade da margem de juros a choques de taxa, distinguindo maturidade de reprecificação, resultado de juros de valor econômico e o efeito de um hedge."
  - "Explicar o propósito do Funds Transfer Pricing e reconciliar resultados gerenciais das áreas com o resultado financeiro da instituição."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 25
next_lesson_id: "aqf-w03-l13"
tags: ["bank treasury", "ALM", "funding", "liquidity ladder", "IRRBB", "repricing gap", "FTP"]
---

# Tesouraria bancária e ALM

## 1. Motivação — Um banco pode lucrar emprestando a 14% e se financiando a 8%?

Imagine que um banco conceda um empréstimo prefixado de cinco anos a 14% ao ano. Para financiá-lo, capta recursos a 8% ao ano, com vencimento em três meses.

A diferença inicial de seis pontos percentuais parece atraente. Entretanto, três meses depois, o banco terá de renovar ou substituir a captação, enquanto continua com o mesmo empréstimo de cinco anos.

Se as novas captações custarem 15% ao ano, a relação entre as receitas e despesas mudará. E, caso o banco não consiga renovar os recursos, precisará honrar a dívida que vence antes de receber a integralidade dos pagamentos do cliente.

Produzir crédito rentável não depende exclusivamente de cobrar uma taxa superior à de uma captação observada hoje. É necessário entender como esse ativo será financiado durante sua vida, quanto risco o descasamento gera e como administrá-lo.

**A tesouraria e a função de ALM ajudam a transformar uma coleção de negócios individuais em um balanço administrável.** Todos os valores, instituições, prazos e políticas desta aula são ilustrativos.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Distinguir a gestão central de funding e liquidez, a função de ALM e a atividade de negociação de uma mesa de trading.
- Construir uma projeção de caixa por vencimentos, reconhecendo descasamentos, risco de refinanciamento e liquidez disponível.
- Estimar a sensibilidade da margem de juros a choques de taxa, distinguindo maturidade de reprecificação, resultado de juros de valor econômico e o efeito de um hedge.
- Explicar o propósito do Funds Transfer Pricing e reconciliar resultados gerenciais das áreas com o resultado financeiro da instituição.

**Pré-requisitos principais:** Aulas 02, 03, 05, 07, 09, 10 e 11.

## 3. O que faz uma tesouraria bancária?

Na aula anterior, aprendemos a interpretar ativos, passivos e patrimônio líquido. Agora vamos considerar o problema de administrar esse balanço ao longo do tempo.

Uma instituição bancária normalmente conecta negócios que geram necessidades e disponibilidades de recursos: carteiras de crédito, depósitos, distribuição de produtos, investimentos, pagamentos e negociação de instrumentos financeiros. Nenhuma área, isoladamente, precisa tomar todas as decisões para financiar suas operações externas.

A **tesouraria** pode atuar como ponto central de gestão de caixa, financiamento e execução de operações destinadas a administrar os recursos e riscos do banco. **ALM (Asset and Liability Management)** é a disciplina de gerir conjuntamente ativos e passivos, buscando controlar os descasamentos estruturais de prazo, taxas, liquidez e moeda dentro da estratégia e dos limites da instituição.

| Função | Pergunta central |
|---|---|
| Caixa e liquidez | Temos os recursos necessários, nas contas e moedas corretas, para cumprir pagamentos hoje e nas próximas datas? |
| Funding | Quais fontes de recursos financiam a instituição, a que custo, por quanto tempo e com que capacidade de renovação? |
| ALM | Que riscos surgem da combinação de ativos e passivos, e como devem ser mensurados, limitados e administrados? |
| Tesouraria de mercado / mesas de negociação | Como executar e gerir posições, prover liquidez ou realizar hedges, de acordo com seu mandato? |

Essas atribuições podem se sobrepor. Em alguns bancos, a equipe de ALM faz parte da tesouraria e determinadas mesas executam hedges em seu nome; em outros, as áreas são separadas. Risco e controle financeiro exercem controles independentes segundo a governança. Um comitê de ativos e passivos (ALCO, *Asset and Liability Committee*) pode decidir diretrizes de balanço e exposição. Não há um organograma universal.

A posição de uma mesa que compra títulos para formar mercado e a posição adquirida para compor uma reserva estratégica de liquidez podem ser semelhantes em seus instrumentos, mas não necessariamente em objetivos, horizontes, limites ou formas de avaliação. A Aula 13 tratará com mais profundidade do negócio de trading.

### Transformação de prazos, taxas e moedas

A atividade bancária frequentemente combina ativos e obrigações diferentes. Os principais descasamentos são:

| Descasamento | Exemplo |
|---|---|
| Vencimento e liquidez | Crédito a cinco anos financiado por dívida de três meses. |
| Reprecificação de juros | Crédito com taxa fixa financiado por depósitos sensíveis à taxa básica. |
| Indexador | Receitas indexadas a uma taxa que não acompanha exatamente a taxa que remunera as captações. |
| Moeda | Ativo em USD financiado em BRL, sem compensação econômica suficiente ou sem recursos em USD nas datas necessárias. |

Um banco pode aceitar parcelas desses riscos dentro de uma estratégia definida. A gestão não exige que cada ativo tenha um passivo espelhado de maneira individual; ela exige conhecer as exposições agregadas, os riscos mantidos e as consequências dos cenários adversos.

## 4. Gestão de liquidez — O dinheiro precisa chegar antes do pagamento

Um banco pode obter caixa utilizando depósitos, captações no mercado, empréstimos interbancários, operações compromissadas, vencimentos e monetização de ativos. Cada fonte tem custo, prazo, condições contratuais e limitações. Funding mais curto pode, em certo cenário, ter custo menor, mas aumenta a frequência com que o banco fica exposto ao preço e à disponibilidade de renovação.

Na prática, a tesouraria precisa organizar um **fluxo de caixa por horizonte**, frequentemente chamado de *liquidity ladder* (escada de liquidez). As entradas e saídas são distribuídas pelas datas em que se espera que ocorram, e a disponibilidade acumulada de caixa é projetada.

Suponha que um banco comece com R$ 15 milhões de recursos imediatamente utilizáveis. No dia 7, vencerão R$ 20 milhões de captação institucional. Em um cenário de estresse, prevê-se que apenas metade desse valor será renovada com entrada dos novos recursos no dia 7. Há também R$ 10 milhões de retiradas extraordinárias de depósitos ao longo das três janelas.

A tabela mostra cada grupo de fluxos em milhões de reais, com desembolsos representados por valores negativos. Os intervalos não são sobrepostos.

| Fluxos (R$ mi) | Até o dia 1 | Dias 2–7 | Dias 8–30 |
|---|---:|---:|---:|
| Recebimentos ordinários | +4 | +8 | +16 |
| Pagamentos ordinários | −6 | −5 | −9 |
| Retiradas extraordinárias | −6 | −3 | −1 |
| Vencimento de captação | 0 | −20 | 0 |
| Nova captação no cenário | 0 | +10 | 0 |
| **Fluxo líquido de cada intervalo** | **−8** | **−10** | **+6** |
| **Disponibilidade acumulada teórica** | **7** | **−3** | **3** |

Apesar de projetar saldo positivo no dia 30, há uma insuficiência de R$ 3 milhões no dia 7. A instituição não pode presumir que os recebimentos do último intervalo estarão disponíveis antes do vencimento anterior. Um valor negativo na projeção é um alerta de necessidade de recursos, não uma conta autorizada a ficar descoberta.

Essa distinção explica por que acompanhar apenas o fluxo líquido mensal, ou apenas o tamanho total dos ativos, é insuficiente.

```aqf-widget
schema_version: "1.0"
id: treasury-liquidity-ladder
type: financial-simulator
title: "Em que data falta caixa?"
learning_objective: "Construir uma escada de liquidez e identificar o primeiro déficit e a maior necessidade acumulada de recursos em um cenário de saídas e renovação de funding."
instruction: "Altere o caixa inicial, a intensidade das retiradas de depósitos e o percentual de renovação da captação que vence no dia 7. Repare se o saldo final positivo esconde um déficit anterior."
data:
  kind: hypothetical
  scale: "Todos os fluxos e saldos em R$ mi."
  time_buckets: ["Dia 0", "Até dia 1", "Dias 2–7", "Dias 8–30"]
  ordinary_inflows: [4, 8, 16]
  ordinary_outflows: [6, 5, 9]
  deposit_stress_weights: [0.6, 0.3, 0.1]
  wholesale_maturity_BRL_mi: 20
assumptions:
  - "Tesouraria em BRL; saldo inicial é caixa livre e utilizável. Entradas e saídas ordinárias de cada intervalo são fixas, sem sobreposição entre intervalos. Não há venda de ativos, uso de colateral, receitas ou outras captações não explicitadas."
  - "Retiradas extraordinárias totais são divididas em 60% até o dia 1, 30% nos dias 2–7 e 10% nos dias 8–30; são adicionais aos pagamentos ordinários. Dívida de R$ 20 mi vence na segunda janela; a captação de substituição indicada é recebida nessa janela, antes ou juntamente com o vencimento, e tem vencimento posterior ao dia 30. Não descontar a amortização da dívida duas vezes."
  - "A projeção agrupa os fluxos por janela, sem ordem intrajanelas. Não garante disponibilidade de caixa intradiária ou nos dias intermediários. Renovação é uma hipótese de cenário, não promessa de acesso ao mercado. O saldo acumulado pode ficar negativo para diagnosticar necessidade de funding; não é simulação de liquidez efetivamente mantida após insuficiência."
  - "O pico é a maior insuficiência acumulada (recursos adicionais necessários se disponíveis tempestivamente, sem juros, amortização do funding adicional ou outros fluxos no horizonte); não é a soma dos déficits de cada janela. Não é cálculo de LCR, NSFR ou índice prudencial."
inputs:
  - {id: cash0, label: "Caixa utilizável no dia 0", type: slider, unit: "R$ mi", min: 5, max: 30, step: 5, default: 15}
  - {id: deposit_outflow, label: "Retiradas extraordinárias totais", type: slider, unit: "R$ mi em 30 dias", min: 0, max: 20, step: 5, default: 10}
  - {id: rollover_pct, label: "Renovação da captação de R$ 20 mi", type: slider, unit: "%", min: 0, max: 100, step: 25, default: 50}
model:
  definitions:
    - {symbol: cash0, unit: "R$ mi", meaning: "Liquidez própria disponível na abertura"}
    - {symbol: deposit_outflow, unit: "R$ mi", meaning: "Saída extraordinária total de depósitos ao longo de 30 dias"}
    - {symbol: rollover_pct, unit: "%", meaning: "Parcela da dívida vencendo no dia 7 reposta por nova captação recebida"}
    - {symbol: w1, unit: "R$ mi", meaning: "Retiradas extraordinárias até o dia 1, magnitude positiva"}
    - {symbol: w7, unit: "R$ mi", meaning: "Retiradas extraordinárias dos dias 2–7, magnitude positiva"}
    - {symbol: w30, unit: "R$ mi", meaning: "Retiradas extraordinárias dos dias 8–30, magnitude positiva"}
    - {symbol: rollover, unit: "R$ mi", meaning: "Nova captação no intervalo do dia 7"}
    - {symbol: nonrenewed, unit: "R$ mi", meaning: "Parcela do vencimento não renovada"}
    - {symbol: net1, unit: "R$ mi", meaning: "Fluxo líquido até o dia 1"}
    - {symbol: net7, unit: "R$ mi", meaning: "Fluxo líquido dos dias 2–7"}
    - {symbol: net30, unit: "R$ mi", meaning: "Fluxo líquido dos dias 8–30"}
    - {symbol: cash1, unit: "R$ mi", meaning: "Disponibilidade acumulada teórica ao fim da primeira janela"}
    - {symbol: cash7, unit: "R$ mi", meaning: "Disponibilidade acumulada teórica ao dia 7"}
    - {symbol: cash30, unit: "R$ mi", meaning: "Disponibilidade acumulada teórica ao dia 30"}
    - {symbol: minimum_cash, unit: "R$ mi", meaning: "Menor disponibilidade acumulada incluindo abertura"}
    - {symbol: peak_gap, unit: "R$ mi", meaning: "Maior insuficiência acumulada da projeção"}
    - {symbol: first_gap_day, unit: "dia / código", meaning: "Primeiro fim de janela com saldo negativo (1, 7 ou 30); 0 significa nenhuma janela com insuficiência"}
  expressions:
    - {target: w1, formula: "0.6*deposit_outflow"}
    - {target: w7, formula: "0.3*deposit_outflow"}
    - {target: w30, formula: "0.1*deposit_outflow"}
    - {target: rollover, formula: "20*rollover_pct/100"}
    - {target: nonrenewed, formula: "20-rollover"}
    - {target: net1, formula: "4-6-w1"}
    - {target: net7, formula: "8-5-w7-20+rollover"}
    - {target: net30, formula: "16-9-w30"}
    - {target: cash1, formula: "cash0+net1"}
    - {target: cash7, formula: "cash1+net7"}
    - {target: cash30, formula: "cash7+net30"}
    - {target: minimum_cash, formula: "min(cash0,cash1,cash7,cash30)"}
    - {target: peak_gap, formula: "max(0,-minimum_cash)"}
    - {target: first_gap_day, formula: "1 if cash1<0 else (7 if cash7<0 else (30 if cash30<0 else 0))"}
visualization:
  kind: liquidity-ladder
  layout: "Painel superior: por intervalo, barras divergentes empilhadas para entradas ordinárias (4,8,16) e nova captação (0,rollover,0) acima de zero; saídas ordinárias (−6,−5,−9), retiradas extraordinárias (−w1,−w7,−w30), vencimento (0,−20,0) abaixo de zero. Eixo Y fixo −35 a +30 R$ mi. Painel inferior alinhado por grupos temporais: pontos/linha de disponibilidade acumulada [cash0,cash1,cash7,cash30] em eixo Y fixo −35 a +40 R$ mi, com linha zero e região abaixo de zero identificada 'insuficiência de caixa no cenário'. Eixo X categórico de snapshots Dia 0, Dia 1, Dia 7, Dia 30, não linear em dias; segmentos ligam finais de janela apenas como guia visual, não desenham trajetória intradiária. Mostrar valores junto a marcadores, destacar primeiro fim de janela deficitário e menor saldo; não sugerir evento de insolvência ou acesso automático a financiamento. Cartões 'Pico de recursos adicionais necessários', 'Primeira janela insuficiente' (se first_gap_day=0 mostrar 'Nenhuma entre as janelas observadas', não 'dia zero'), 'Saldo projetado no dia 30'. Tabela reconciliatória com fluxos por intervalo, saldo acumulado e coluna dia 0 para caixa inicial. Desktop alinhamento de janelas, mobile painéis empilhados e tabela legível; estados expressos por texto além de cor."
outputs:
  - {id: rollover, variable: rollover, label: "Nova captação na janela do dia 7", unit: "R$ mi", decimals: 2}
  - {id: nonrenewed, variable: nonrenewed, label: "Principal não renovado", unit: "R$ mi", decimals: 2}
  - {id: net1, variable: net1, label: "Fluxo líquido até dia 1", unit: "R$ mi", decimals: 2}
  - {id: net7, variable: net7, label: "Fluxo líquido dias 2–7", unit: "R$ mi", decimals: 2}
  - {id: net30, variable: net30, label: "Fluxo líquido dias 8–30", unit: "R$ mi", decimals: 2}
  - {id: cash1, variable: cash1, label: "Saldo acumulado até dia 1", unit: "R$ mi", decimals: 2}
  - {id: cash7, variable: cash7, label: "Saldo acumulado até dia 7", unit: "R$ mi", decimals: 2}
  - {id: cash30, variable: cash30, label: "Saldo acumulado até dia 30", unit: "R$ mi", decimals: 2}
  - {id: peak_gap, variable: peak_gap, label: "Pico de recursos adicionais necessários", unit: "R$ mi", decimals: 2}
behavior:
  update: "Atualizar os três intervalos, painel de acumulados, tabela e cartões a partir do caixa inicial em todo movimento; não modificar caixa inicial ou inserir captações não declaradas para curar déficits. Fluxos positivos e negativos com sinais consistentes. first_gap_day é código, deve ser convertido na mensagem descrita; saldo exatamente zero cobre os pagamentos do modelo, mas sem folga. Se saldo negativo em alguma janela, alertar que a continuidade exige medidas que não estão modeladas. Usar valores brutos para calcular e arredondar apenas na exibição; função condicional de dia calculada na ordem temporal."
  reset: true
  invalid_input: "Rejeitar valores não finitos, fora do domínio ou do passo, preservar último estado válido e informar."
  persistence: false
experiments:
  - action: "Use caixa inicial 15, retiradas totais 10 e renovação 50%."
    question: "O saldo positivo do dia 30 elimina a falta de caixa durante o mês?"
    expected_insight: "Não. Saldos ao fim das janelas 7, −3 e 3 mi. A necessidade adicional de R$ 3 mi surge até o dia 7."
  - action: "Mantenha caixa 15 mi e retiradas 10 mi, compare renovação 0% e 100%."
    question: "Como a capacidade de renovação altera a projeção?"
    expected_insight: "Com 0%, saldo dia 7 −13 mi; com 100%, +7 mi. A entrada de 20 mi altera o caixa a partir da segunda janela, não o dia 1."
  - action: "Escolha caixa 10 mi, retiradas 20 mi, renovação 100%."
    question: "Renovar toda a captação resolve qualquer insuficiência?"
    expected_insight: "Não. Saldo −4 mi até dia 1, antes da renovação. O pico chega a R$ 7 mi até dia 7; assegurar apenas a dívida vencendo não cobre todo o estresse."
fallback:
  description: "Com saldo inicial R$ 15 mi, retiradas extraordinárias totais 10 mi (6,3,1) e 50% de renovação (10 mi) do vencimento de 20 mi, fluxos líquidos por janela −8, −10, +6 mi. Saldos acumulados 7, −3, +3 mi. Primeiro fim de janela insuficiente: dia 7; pico de recursos adicionais: 3 mi."
  default_inputs: {cash0: 15, deposit_outflow: 10, rollover_pct: 50}
  default_outputs: {w1: 6, w7: 3, w30: 1, rollover: 10, nonrenewed: 10, net1: -8, net7: -10, net30: 6, cash1: 7, cash7: -3, cash30: 3, minimum_cash: -3, peak_gap: 3, first_gap_day: 7}
  alternative_text: "O saldo projetado cruza abaixo de zero no dia 7 em função de vencimento não inteiramente renovado e retiradas, voltando a ficar positivo até dia 30. O déficit intermediário precisa ser tratado no seu prazo."
validation:
  numerical_cases:
    - {name: baseline, inputs: {cash0: 15, deposit_outflow: 10, rollover_pct: 50}, expected: {w1: 6, w7: 3, w30: 1, rollover: 10, net1: -8, net7: -10, net30: 6, cash1: 7, cash7: -3, cash30: 3, peak_gap: 3, first_gap_day: 7}, tolerance: 0.000001}
    - {name: no_rollover, inputs: {cash0: 15, deposit_outflow: 10, rollover_pct: 0}, expected: {nonrenewed: 20, cash1: 7, net7: -20, cash7: -13, cash30: -7, peak_gap: 13, first_gap_day: 7}, tolerance: 0.000001}
    - {name: full_rollover, inputs: {cash0: 15, deposit_outflow: 10, rollover_pct: 100}, expected: {nonrenewed: 0, cash1: 7, net7: 0, cash7: 7, cash30: 13, peak_gap: 0, first_gap_day: 0}, tolerance: 0.000001}
    - {name: early_stress_even_with_rollover, inputs: {cash0: 10, deposit_outflow: 20, rollover_pct: 100}, expected: {net1: -14, net7: -3, net30: 5, cash1: -4, cash7: -7, cash30: -2, minimum_cash: -7, peak_gap: 7, first_gap_day: 1}, tolerance: 0.000001}
    - {name: minimum_balance, inputs: {cash0: 5, deposit_outflow: 20, rollover_pct: 0}, expected: {cash1: -9, cash7: -32, cash30: -27, minimum_cash: -32, peak_gap: 32, first_gap_day: 1}, tolerance: 0.000001}
    - {name: partial_rollover, inputs: {cash0: 10, deposit_outflow: 10, rollover_pct: 75}, expected: {cash1: 2, net7: -5, cash7: -3, cash30: 3, peak_gap: 3, first_gap_day: 7}, tolerance: 0.000001}
    - {name: zero_at_boundary, inputs: {cash0: 5, deposit_outflow: 5, rollover_pct: 100}, expected: {cash1: 0, cash7: 1.5, cash30: 8, minimum_cash: 0, peak_gap: 0, first_gap_day: 0}, tolerance: 0.000001}
    - {name: highest_balance, inputs: {cash0: 30, deposit_outflow: 0, rollover_pct: 100}, expected: {cash1: 28, cash7: 31, cash30: 38, peak_gap: 0, first_gap_day: 0}, tolerance: 0.000001}
  invariants:
    - "w1+w7+w30=deposit_outflow; rollover+nonrenewed=20; cash30=cash0+8-deposit_outflow-nonrenewed."
    - "cash7=cash1+net7; cash30=cash7+net30; peak_gap=max(0,-cash1,-cash7,-cash30)."
    - "Renovação não muda cash1; maior renovação ou caixa inicial nunca aumenta o pico de insuficiência; maior retirada nunca reduz o pico. Saldo exatamente zero não é déficit."
    - "Todos os saldos e fluxos empilhados estão dentro dos domínios de visualização fixos."
  interactions:
    - "Alterar retirada atualiza cada intervalo na proporção indicada; alterar renovação afeta apenas a janela do dia 7 e os acumulados posteriores."
    - "Testar ausência de déficit, déficit antecipado, saldo zero ao fim de uma janela e recuperação apenas projetada em horizonte posterior."
    - "Restaurar volta aos três valores padrão. Tabela e mensagens acessíveis por teclado e sem hover."
```

### Do fluxo contratual ao fluxo comportamental

O vencimento contratual não é necessariamente a melhor estimativa do fluxo econômico. Depósitos à vista podem ser retirados a qualquer momento, mas uma parcela, em condições normais, permanece relativamente estável. Em cenário de estresse, essa estabilidade pode mudar. Linhas de crédito ainda não utilizadas podem se converter em desembolsos, e ajustes de derivativos podem gerar chamadas de margem.

Por isso, a projeção de caixa combina vencimentos conhecidos, estimativas comportamentais, cenários e testes de estresse. É essencial distinguir recebimentos já contratados de captações apenas esperadas.

Um **colchão de liquidez** é mantido com recursos disponíveis e ativos que podem ser monetizados em tempo hábil sob as condições adotadas. Um título bloqueado como garantia, por exemplo, pode não estar livre para venda. O colchão implica custo de oportunidade e, às vezes, custo de funding, mas reduz a vulnerabilidade a saídas inesperadas.

No referencial prudencial de Basileia, o LCR (*Liquidity Coverage Ratio*) relaciona estoque de ativos líquidos de alta qualidade elegíveis e saídas líquidas de caixa ponderadas em um cenário padronizado de 30 dias. O NSFR (*Net Stable Funding Ratio*) relaciona funding estável disponível ao funding estável requerido, na perspectiva estrutural de um ano. São métricas complementares, com regras próprias de cálculo. Nenhuma equivale simplesmente à projeção de três janelas do widget.

## 5. ALM e risco de juros — Quando o custo do dinheiro se move

O banco da motivação tem um empréstimo com taxa fixa e uma captação que vence a cada três meses. Ele está exposto tanto ao risco de refinanciamento quanto ao risco de reprecificação.

São riscos relacionados, mas não idênticos:

- **Vencimento:** quando o principal ou obrigação deve ser pago.
- **Reprecificação:** quando a taxa de juros aplicável poderá mudar.

Um empréstimo pós-fixado de cinco anos pode ter sua taxa atualizada diariamente, sem que o principal vença todos os dias. Já outro empréstimo de cinco anos pode ter juros fixos até o vencimento. Ambos apresentam o mesmo prazo contratual, mas sensibilidades de juros distintas.

Para analisar uma mudança nas taxas, considere novamente o balanço hipotético da Aula 11. Suponha saldos constantes por um ano e uma taxa de referência comum que muda no início do período. As taxas prefixadas ou componentes fixos não se alteram.

| Rubrica | Saldo de referência (R$ mi) | Taxa inicial | Comportamento neste exemplo |
|---|---:|---:|---|
| Crédito | 60 | 14% a.a. | Fixa durante o ano. |
| Títulos pós-fixados | 30 | 8% a.a. | Acompanha integralmente o choque. |
| Caixa não remunerado | 10 | 0% | Não acompanha o choque. |
| Depósitos | 70 | 8% a.a. | Incorpora 75% do choque. |
| Outras dívidas | 20 | 10% a.a. | Acompanha integralmente o choque. |
| PL de referência | 10 | Não contratual | Sem juros neste modelo. |

O percentual de repasse aos depósitos é chamado, neste contexto, de *deposit beta*. Se a taxa de referência subir dois pontos percentuais e o beta for 75%, o custo médio dos depósitos aumenta 1,5 ponto percentual. O beta efetivo depende do produto, do comportamento dos clientes, da competição e das hipóteses de modelagem; não é sempre fixo.

Podemos representar a sensibilidade da receita líquida de juros (NII) no cenário de um ano por um gap de reprecificação efetivo:

$$
G=A_{\mathrm{sensível}}-P_{\mathrm{sensível}}
$$

Neste modelo, os valores sensíveis representam saldos ponderados pelo percentual de repasse e pelo prazo de exposição ao choque. Como todos os itens variáveis reprecificam imediatamente e permanecem constantes por um ano, temos:

$$
G=30-(20+0{,}75\times70)=-42{,}5\ \text{R\$ mi}
$$

Para um choque absoluto $\Delta r$ em decimal, a mudança de NII no ano é $\Delta \mathrm{NII}=G\Delta r$. Com alta de 2 pontos percentuais ($\Delta r=0{,}02$), o resultado líquido de juros cai R$ 850 mil. A queda de R$ 3,2 mi para R$ 2,35 mi é relevante, mesmo que nenhum tomador fique inadimplente.

Essa aproximação vale para a parametrização utilizada. Em uma carteira real, os fluxos surgem em datas diferentes, a curva de juros pode mudar de forma não paralela, os indexadores podem divergir e o comportamento dos depósitos pode mudar.

### Como reduzir esse risco?

Uma forma de compensação natural seria combinar ativos e passivos de reprecificação semelhante. Outra seria negociar um derivativo. Por exemplo, para reduzir a exposição de um ativo prefixado financiado por obrigações pós-fixadas, pode-se modelar um *swap* em que o banco paga uma taxa fixa e recebe uma taxa flutuante sobre um nocional determinado.

O swap troca fluxos de juros. No exemplo, o principal nocional não é recebido do mercado: não confundir proteção contra a variação de taxas com captação de caixa. O hedge também pode gerar colateral, margem, basis entre indexadores e efeitos contábeis próprios.

```aqf-widget
schema_version: "1.0"
id: alm-repricing-and-swap
type: financial-simulator
title: "Como uma alta de juros afeta a margem de um banco?"
learning_objective: "Calcular o gap efetivo de reprecificação e a variação econômica dos juros com e sem um swap, observando a influência do beta dos depósitos."
instruction: "Ajuste o choque de juros, o repasse aos depósitos e o tamanho do swap que recebe flutuante e paga fixo. Compare o resultado econômico anual de juros antes e depois do hedge."
data:
  kind: hypothetical
  scale: "Saldos e resultados em R$ mi; taxas em % a.a., choques em pontos percentuais."
  balance: {cash_no_interest: 10, fixed_loans: 60, floating_securities: 30, deposits: 70, floating_borrowing: 20, equity: 10}
  baseline_rates_pct: {fixed_loans: 14, floating_securities: 8, deposits: 8, floating_borrowing: 10, swap_floating_index: 8, swap_fixed_coupon: 8}
assumptions:
  - "Cenário estático de um ano, saldos médios constantes, choque único no início do horizonte e integralmente vigente por um ano. Crédito prefixado R$ 60 mi a 14%, caixa R$ 10 mi sem juros, títulos R$ 30 mi com taxa inicialmente 8% e repasse integral, depósitos R$ 70 mi a 8% inicialmente e repasse conforme beta, outras dívidas R$ 20 mi a 10% inicialmente e repasse integral. Não há marcação a mercado dos instrumentos, vencimentos, novos negócios, mudança de volume, perdas de crédito ou outras receitas/despesas."
  - "Choque paralelo sobre um indexador de referência simplificado. Depósitos incorporam beta vezes a variação em pontos percentuais, não beta vezes o nível da taxa. As taxas permanecem positivas em todo domínio."
  - "Hedge hipotético de troca de juros na direção recebe variável/paga fixo, nocional de referência H, taxa fixa anual 8% e indexador flutuante inicialmente 8%. Em relação ao cenário sem choque, seu fluxo anual líquido é H vezes o choque em decimal, sem troca de principal. Hipótese didática de fluxo anual, não precificação real de um swap; sem marcação a mercado, custos, colateral, risco de contraparte e bases divergentes."
  - "NII pré-hedge representa juros dos ativos e passivos modelados; resultado pós-hedge é medida econômica de juros acrescida do fluxo do swap, não afirma classificação do swap no NII contábil nem mensura P&L total, EVE ou risco integral."
inputs:
  - {id: shock_pp, label: "Choque da taxa de referência", type: slider, unit: "p.p. a.a.", min: -3, max: 3, step: 0.5, default: 2}
  - {id: beta_pct, label: "Repasse do choque aos depósitos (beta)", type: slider, unit: "% do choque", min: 0, max: 100, step: 25, default: 75}
  - {id: hedge_notional, label: "Swap recebe flutuante / paga fixo", type: slider, unit: "R$ mi de nocional", min: 0, max: 60, step: 2.5, default: 0}
model:
  definitions:
    - {symbol: shock_pp, unit: "p.p. a.a.", meaning: "Choque da referência anual em pontos percentuais"}
    - {symbol: beta_pct, unit: "%", meaning: "Parcela de repasse do choque aos depósitos"}
    - {symbol: hedge_notional, unit: "R$ mi", meaning: "Nocional do swap na direção recebe flutuante/paga fixo"}
    - {symbol: dr, unit: "decimal a.a.", meaning: "Choque anual em decimal"}
    - {symbol: beta, unit: "decimal", meaning: "Coeficiente de repasse"}
    - {symbol: securities_yield, unit: "% a.a.", meaning: "Taxa dos títulos após choque"}
    - {symbol: deposits_cost, unit: "% a.a.", meaning: "Custo dos depósitos após repasse"}
    - {symbol: borrowing_cost, unit: "% a.a.", meaning: "Custo das outras dívidas após choque"}
    - {symbol: fixed_income, unit: "R$ mi", meaning: "Receita de juros dos créditos prefixados no ano"}
    - {symbol: securities_income, unit: "R$ mi", meaning: "Receita anual de juros dos títulos"}
    - {symbol: deposits_expense, unit: "R$ mi", meaning: "Despesa anual de juros de depósitos (magnitude)"}
    - {symbol: borrowing_expense, unit: "R$ mi", meaning: "Despesa anual de juros de outras dívidas (magnitude)"}
    - {symbol: base_nii, unit: "R$ mi", meaning: "NII anual sem choque"}
    - {symbol: sensitive_assets, unit: "R$ mi", meaning: "Saldo efetivo de ativos sensíveis"}
    - {symbol: sensitive_liabilities, unit: "R$ mi", meaning: "Saldo efetivo de passivos sensíveis ponderados pelo beta"}
    - {symbol: gap_before, unit: "R$ mi", meaning: "Gap de reprecificação efetivo sem hedge"}
    - {symbol: gap_after, unit: "R$ mi", meaning: "Gap efetivo considerando a exposição do swap"}
    - {symbol: delta_securities, unit: "R$ mi", meaning: "Variação da receita anual de juros de títulos"}
    - {symbol: delta_dep, unit: "R$ mi", meaning: "Efeito com sinal da variação do custo dos depósitos no NII"}
    - {symbol: delta_borrow, unit: "R$ mi", meaning: "Efeito com sinal da variação do custo das demais dívidas no NII"}
    - {symbol: delta_nii, unit: "R$ mi", meaning: "Mudança de NII pré-hedge em relação ao cenário-base"}
    - {symbol: nii, unit: "R$ mi", meaning: "NII anual pré-hedge no cenário"}
    - {symbol: swap_flow, unit: "R$ mi", meaning: "Fluxo líquido anual de juros recebido (+) ou pago (−) no swap hipotético"}
    - {symbol: hedged_income, unit: "R$ mi", meaning: "Resultado econômico de juros após incluir fluxo do swap"}
    - {symbol: delta_hedged, unit: "R$ mi", meaning: "Variação de resultado econômico de juros pós-hedge vs base sem choque"}
  expressions:
    - {target: dr, formula: "shock_pp/100"}
    - {target: beta, formula: "beta_pct/100"}
    - {target: securities_yield, formula: "8+shock_pp"}
    - {target: deposits_cost, formula: "8+beta*shock_pp"}
    - {target: borrowing_cost, formula: "10+shock_pp"}
    - {target: fixed_income, formula: "60*14/100"}
    - {target: securities_income, formula: "30*securities_yield/100"}
    - {target: deposits_expense, formula: "70*deposits_cost/100"}
    - {target: borrowing_expense, formula: "20*borrowing_cost/100"}
    - {target: base_nii, formula: "60*0.14+30*0.08-70*0.08-20*0.10"}
    - {target: sensitive_assets, formula: "30"}
    - {target: sensitive_liabilities, formula: "20+70*beta"}
    - {target: gap_before, formula: "sensitive_assets-sensitive_liabilities"}
    - {target: gap_after, formula: "gap_before+hedge_notional"}
    - {target: delta_securities, formula: "30*dr"}
    - {target: delta_dep, formula: "-70*beta*dr"}
    - {target: delta_borrow, formula: "-20*dr"}
    - {target: delta_nii, formula: "gap_before*dr"}
    - {target: nii, formula: "fixed_income+securities_income-deposits_expense-borrowing_expense"}
    - {target: swap_flow, formula: "hedge_notional*dr"}
    - {target: hedged_income, formula: "nii+swap_flow"}
    - {target: delta_hedged, formula: "gap_after*dr"}
visualization:
  kind: repricing-hedge-comparison
  layout: "Painel A: Waterfall de juros em R$ mi, eixo fixo 0 a 6. Colunas em ordem: NII-base (barra 0→base_nii), variação da receita de títulos (delta_securities), variação com sinal de juros dos depósitos (delta_dep), variação com sinal de juros de outras dívidas (delta_borrow), NII sem hedge (subtotal 0→nii), fluxo líquido do swap (delta swap_flow), resultado econômico com hedge (subtotal 0→hedged_income). Conectores de níveis cumulativos, cada delta rotulado com sinal e valor; subtotais não são novos fluxos. Se delta zero, mostrar rótulo sem área fictícia. Painel B: gráfico de sensibilidade à direita ou abaixo, eixo X fixo de −3 a +3 p.p. (choque), eixo Y de −2,2 a +2,2 R$ mi (mudança de resultado vs base). Duas retas f(x)=gap_before*x/100 e g(x)=gap_after*x/100, estilos distintos e legenda. Ambas passam por zero, marcar choque corrente em ambas e exibir gap_before, gap_after, delta_nii, delta_hedged e swap_flow; coincidentes quando hedge=0 mostrar legenda 'curvas coincidentes'. Caso gap_after=0, rotular 'sensibilidade de primeira ordem nula neste modelo', não 'sem risco'. A tabela exibe saldos, taxas antes/depois, receitas e despesas, incluindo caixa não remunerado e a explicação do beta. Mobile empilha; se preferir menos complexidade, ambos os painéis continuam obrigatórios pois distinguem formação de resultado e perfil de sensibilidade; manter fallback de tabela e valores sem hover."
outputs:
  - {id: base_nii, variable: base_nii, label: "NII anual sem choque", unit: "R$ mi", decimals: 3}
  - {id: gap_before, variable: gap_before, label: "Gap efetivo sem hedge", unit: "R$ mi", decimals: 2}
  - {id: gap_after, variable: gap_after, label: "Gap efetivo após hedge", unit: "R$ mi", decimals: 2}
  - {id: deposits_cost, variable: deposits_cost, label: "Taxa dos depósitos no cenário", unit: "% a.a.", decimals: 3}
  - {id: delta_nii, variable: delta_nii, label: "Variação do NII sem hedge", unit: "R$ mi", decimals: 3}
  - {id: nii, variable: nii, label: "NII no cenário sem hedge", unit: "R$ mi", decimals: 3}
  - {id: swap_flow, variable: swap_flow, label: "Fluxo anual do swap", unit: "R$ mi", decimals: 3}
  - {id: hedged_income, variable: hedged_income, label: "Resultado econômico de juros com hedge", unit: "R$ mi", decimals: 3}
  - {id: delta_hedged, variable: delta_hedged, label: "Variação econômica após hedge", unit: "R$ mi", decimals: 3}
behavior:
  update: "Recalcular integralmente todos os resultados. Choque movimenta o marcador e os fluxos, beta altera gaps e custo dos depósitos, hedge altera apenas exposição/fluxo do swap e resultado pós-hedge. A inclinação da reta é gap efetivo por 100, e não apenas nocional do hedge. Subtotais do waterfall não alteram níveis cumulativos. Identificar overhedge quando gap_before<0 e gap_after>0 (exposição de juros inverteu sinal neste modelo); se gap_before>=0, swap desta direção não reduz a sensibilidade, explicar que o instrumento oposto ou outra estrutura seria necessário para compensar gap positivo. Comparações de sinais com tolerância numérica de 1e−9 R$ mi; apresentar zero sem sinal negativo artificial."
  reset: true
  invalid_input: "Rejeitar valor fora de domínio/passo ou não finito; preservar estado anterior e diagnosticar."
  persistence: false
experiments:
  - action: "Mantenha beta 75%, choque +2 p.p. e hedge zero, e depois aumente H para R$ 42,5 mi."
    question: "Qual exposição o swap compensa?"
    expected_insight: "Antes, gap −42,5 mi e queda de NII de R$ 850 mil. Fluxo do swap +0,85 mi compensa neste cenário; resultado econômico volta a 3,2 mi."
  - action: "Mantenha o hedge de 42,5 mi e o beta de 75%, inverta o choque para −2 p.p."
    question: "O hedge funciona somente quando os juros sobem?"
    expected_insight: "Sem hedge, NII aumenta 0,85 mi; o swap paga 0,85 mi líquido. A compensação reduz tanto ganhos quanto perdas de sensibilidade no modelo linear."
  - action: "Mantenha choque +2 p.p. e hedge R$ 42,5 mi; reduza beta a 25%."
    question: "Um hedge calibrado para um comportamento de depósitos continua neutro?"
    expected_insight: "Gap sem hedge é −7,5 mi, e gap pós-hedge +35 mi. O resultado torna-se sensível à alta de juros no sentido oposto; o beta assumido importa."
fallback:
  description: "Taxas de referência no choque padrão +2 p.p.; beta 75%, sem swap. Títulos passam de 8% a 10%; depósitos de 8% a 9,5%; demais dívidas de 10% a 12%; crédito permanece em 14%. Receitas 8,4+3,0=11,4 mi; despesas 6,65+2,4=9,05 mi. NII 2,35 mi (ante o cenário-base de 3,2 mi), delta −0,85 mi e gap efetivo −42,5 mi. Um swap hipotético de 42,5 mi na direção recebe variável/paga fixo compensaria esse delta nestas hipóteses."
  default_inputs: {shock_pp: 2, beta_pct: 75, hedge_notional: 0}
  default_outputs: {dr: 0.02, beta: 0.75, securities_yield: 10, deposits_cost: 9.5, borrowing_cost: 12, fixed_income: 8.4, securities_income: 3, deposits_expense: 6.65, borrowing_expense: 2.4, base_nii: 3.2, sensitive_assets: 30, sensitive_liabilities: 72.5, gap_before: -42.5, gap_after: -42.5, delta_securities: 0.6, delta_dep: -1.05, delta_borrow: -0.4, delta_nii: -0.85, nii: 2.35, swap_flow: 0, hedged_income: 2.35, delta_hedged: -0.85}
  alternative_text: "O custo dos passivos varia mais que as receitas dos ativos no estado padrão. Um swap recebe variável/paga fixo adiciona exposição de juros positiva; seu nocional altera a inclinação da reta de sensibilidade, podendo compensar o gap sob as hipóteses."
validation:
  numerical_cases:
    - {name: baseline, inputs: {shock_pp: 2, beta_pct: 75, hedge_notional: 0}, expected: {gap_before: -42.5, gap_after: -42.5, deposits_cost: 9.5, delta_nii: -0.85, nii: 2.35, swap_flow: 0, hedged_income: 2.35, delta_hedged: -0.85}, tolerance: 0.000001}
    - {name: calibrated_hedge, inputs: {shock_pp: 2, beta_pct: 75, hedge_notional: 42.5}, expected: {gap_before: -42.5, gap_after: 0, delta_nii: -0.85, nii: 2.35, swap_flow: 0.85, hedged_income: 3.2, delta_hedged: 0}, tolerance: 0.000001}
    - {name: falling_rates, inputs: {shock_pp: -2, beta_pct: 75, hedge_notional: 42.5}, expected: {deposits_cost: 6.5, delta_nii: 0.85, nii: 4.05, swap_flow: -0.85, hedged_income: 3.2, gap_after: 0}, tolerance: 0.000001}
    - {name: changed_beta, inputs: {shock_pp: 2, beta_pct: 25, hedge_notional: 42.5}, expected: {gap_before: -7.5, gap_after: 35, deposits_cost: 8.5, delta_nii: -0.15, nii: 3.05, swap_flow: 0.85, hedged_income: 3.9, delta_hedged: 0.7}, tolerance: 0.000001}
    - {name: no_shock, inputs: {shock_pp: 0, beta_pct: 100, hedge_notional: 60}, expected: {gap_before: -60, gap_after: 0, nii: 3.2, swap_flow: 0, hedged_income: 3.2, delta_nii: 0}, tolerance: 0.000001}
    - {name: maximum_sensitive_increase, inputs: {shock_pp: 3, beta_pct: 0, hedge_notional: 60}, expected: {gap_before: 10, gap_after: 70, delta_nii: 0.3, nii: 3.5, swap_flow: 1.8, hedged_income: 5.3, delta_hedged: 2.1}, tolerance: 0.000001}
    - {name: maximum_sensitive_decrease, inputs: {shock_pp: -3, beta_pct: 0, hedge_notional: 60}, expected: {gap_before: 10, gap_after: 70, delta_nii: -0.3, nii: 2.9, swap_flow: -1.8, hedged_income: 1.1, delta_hedged: -2.1}, tolerance: 0.000001}
    - {name: fully_sensitive_liabilities, inputs: {shock_pp: 3, beta_pct: 100, hedge_notional: 0}, expected: {gap_before: -60, gap_after: -60, delta_nii: -1.8, nii: 1.4, delta_hedged: -1.8, hedged_income: 1.4}, tolerance: 0.000001}
  invariants:
    - "nii-base_nii=delta_nii=delta_securities+delta_dep+delta_borrow; hedged_income-base_nii=delta_hedged=delta_nii+swap_flow."
    - "gap_before=30-20-70*beta; gap_after=gap_before+hedge_notional. Hedge não altera NII pré-hedge, choque não muda gaps."
    - "Com choque zero, NII e resultado econômico com hedge são iguais ao base; rede de sensibilidades pode ser não nula. Com gap_after zero, delta_hedged zero para qualquer choque no domínio."
    - "Níveis de barras entre 0 e 6 mi; deltas das retas entre −2,2 e +2,2 mi no domínio estudado."
  interactions:
    - "Alterar beta impacta taxa média de depósitos, sensibilidade e NII; alterar hedge não muda taxas externas ou NII pré-hedge."
    - "Testar sinais com choque de alta/queda, gap zero, hedge zero (curvas coincidentes) e inversão de sensibilidade; estados expressam apenas o risco local simulado."
    - "Restaurar volta a +2 p.p., beta 75% e H=0. Exibir valores e explicação em tabela sem hover."
```

### Resultado de juros e valor econômico: duas lentes complementares

O banco pode ter uma exposição relevante mesmo quando seus juros contratuais não mudam imediatamente. Considere um título prefixado que paga somente R$ 110 mil daqui a um ano. Com taxa de desconto de 10% a.a., vale R$ 100 mil; com taxa de mercado de 12% a.a., passa a valer aproximadamente R$ 98.214,29. A promessa de R$ 110 mil não mudou, mas o valor presente mudou.

Por isso, a gestão de juros da carteira bancária (*banking book*) distingue, entre outros, dois tipos de medida:

- Variação projetada da margem de juros em horizonte definido (por exemplo, $\Delta\mathrm{NII}$).
- Variação do valor econômico do patrimônio (EVE, *Economic Value of Equity*), que aproxima o efeito de choques de juros sobre o valor presente dos fluxos econômicos de ativos, obrigações e posições fora do balanço relevantes, incluindo hedges.

O exemplo do título mostra uma parcela dessa segunda análise, não o EVE completo do banco. A mudança do valor econômico não implica necessariamente reconhecimento imediato da mesma perda na contabilidade. A classificação contábil e as regras aplicáveis determinam a apresentação do resultado.

Os dois enfoques são complementares. Um hedge que neutraliza a margem anual de juros de uma carteira não necessariamente neutraliza sua sensibilidade em valor econômico, sobretudo quando existem diferentes vencimentos, opções de amortização antecipada e choques na forma da curva.

## 6. Funding interno — Como a tesouraria precifica recursos para as áreas?

Imagine que uma área de crédito conceda um empréstimo de R$ 100 milhões, enquanto uma área de captação traz depósitos de clientes de R$ 70 milhões. O restante dos recursos é captado externamente pela tesouraria. Como atribuir o resultado de cada negócio?

A área de crédito gera receita, mas utiliza recursos financeiros. Ignorar o custo desses recursos poderia fazer qualquer empréstimo remunerado parecer lucrativo. A área de depósitos incorre em despesas, mas fornece funding ao banco. Avaliá-la somente pelos juros pagos aos clientes desconsideraria o benefício dos recursos captados.

O *Funds Transfer Pricing* (**FTP**, preço de transferência de fundos) é uma metodologia gerencial de atribuição de custos e benefícios de financiamento e liquidez às atividades que consomem ou fornecem recursos.

Uma implementação centralizada pode funcionar assim:

- A área que concede crédito paga uma taxa interna de funding sobre o ativo.
- A área que origina depósitos recebe uma remuneração interna pelo recurso fornecido.
- A tesouraria absorve os fluxos internos correspondentes e administra o financiamento externo e as exposições residuais segundo seu mandato.

Não são transferências de riqueza entre bancos e não necessariamente são pagamentos em dinheiro entre departamentos. São lançamentos gerenciais que atribuem resultado e riscos a unidades da mesma instituição.

Considere o exemplo incremental abaixo, em R$ milhões, ao longo de um ano. R$ 100 mi de empréstimos rendem 12% a.a., R$ 70 mi de depósitos custam 6% a.a. e os R$ 30 mi restantes são captados externamente a 10% a.a. Para simplificar, supomos um bloco inteiramente financiado por obrigações, e não um banco completo sem capital. As taxas internas ilustrativas são 10% para os empréstimos e 8% para os depósitos.

| Área | Receitas e despesas externas (R$ mi) | Transferências internas (R$ mi) | Resultado gerencial de juros (R$ mi) |
|---|---:|---:|---:|
| Crédito | +12,0 | −10,0 | +2,0 |
| Depósitos | −4,2 | +5,6 | +1,4 |
| Tesouraria | −3,0 | +10,0 −5,6 | +1,4 |
| **Consolidado** | **+4,8** | **0,0** | **+4,8** |

As transferências internas se anulam na visão consolidada. Mudar a taxa FTP redistribui o resultado gerencial, sem criar novas receitas de juros externas para o banco, mantidos os negócios e seus contratos.

O resíduo econômico da tesouraria não é automaticamente lucro líquido livre de risco. Ele incorpora, neste exemplo, a distribuição interna de receitas e despesas; pode refletir descasamentos assumidos, custos de liquidez e outros componentes em uma estrutura real. Despesas operacionais, perdas de crédito, custo de capital e impostos não estão incluídos.

```aqf-widget
schema_version: "1.0"
id: funds-transfer-pricing-reconciliation
type: financial-simulator
title: "Quem ganha o quê? O resultado gerencial por FTP"
learning_objective: "Reconciliar custos externos e transferências internas e identificar a diferença entre uma mudança da regra de atribuição de funding e uma mudança real de custo de mercado."
instruction: "Ajuste as taxas internas cobradas do crédito e creditadas à área de depósitos. Depois altere o custo da captação externa e compare os resultados de cada área e o consolidado."
data:
  kind: hypothetical
  scale: "Saldos e fluxos em R$ mi; taxas em % a.a."
  balances: {loans: 100, deposits: 70, external_funding: 30}
  external_rates_pct: {loan_yield: 12, deposit_cost: 6}
assumptions:
  - "Exemplo incremental de um conjunto de negócios com R$ 100 mi de ativos e financiamento por R$ 70 mi de depósitos e R$ 30 mi de captação externa marginal. O capital e demais rubricas do banco como um todo estão fora do bloco analisado (não supor que um banco possa operar sem capital)."
  - "Saldos permanecem constantes por um ano; taxa paga pelos tomadores 12% e custo dos depósitos 6% fixos. Taxa de captação externa é parâmetro do cenário comparativo de um ano; não afirmamos que uma dívida existente mude instantaneamente de taxa."
  - "FTP gerencial anual em dois preços independentes, ilustrativos: débito à unidade de crédito sobre 100 e crédito à unidade de depósitos sobre 70. Tesouraria recebe/paga exatamente as contrapartidas internas, sem cobrança FTP adicional sobre a captação que a própria tesouraria efetua. Não simular mudança de demanda, saldos ou decisões de concessão/desconto quando FTP muda."
  - "Resultados de juros somente, não lucro líquido, não cálculo de resultado regulatório, sem perdas de crédito, capital, hedges, taxas, impostos ou outros custos. Fluxos internos de atribuição gerencial não são pagamentos externos."
inputs:
  - {id: loan_ftp_pct, label: "FTP cobrado da área de crédito", type: slider, unit: "% a.a.", min: 6, max: 14, step: 1, default: 10}
  - {id: deposit_ftp_pct, label: "FTP creditado à área de depósitos", type: slider, unit: "% a.a.", min: 4, max: 12, step: 1, default: 8}
  - {id: market_cost_pct, label: "Taxa da captação externa da tesouraria", type: slider, unit: "% a.a.", min: 6, max: 14, step: 1, default: 10}
model:
  definitions:
    - {symbol: loan_ftp_pct, unit: "% a.a.", meaning: "Preço interno cobrado sobre empréstimos"}
    - {symbol: deposit_ftp_pct, unit: "% a.a.", meaning: "Remuneração interna creditada sobre depósitos"}
    - {symbol: market_cost_pct, unit: "% a.a.", meaning: "Custo anual da captação externa complementar"}
    - {symbol: loan_income, unit: "R$ mi", meaning: "Receita anual de juros dos tomadores"}
    - {symbol: deposit_expense, unit: "R$ mi", meaning: "Despesa anual de juros pagos aos depositantes, magnitude positiva"}
    - {symbol: market_expense, unit: "R$ mi", meaning: "Despesa anual da captação externa da tesouraria, magnitude positiva"}
    - {symbol: loan_ftp, unit: "R$ mi", meaning: "Cobrança FTP ao crédito e receita gerencial interna da tesouraria"}
    - {symbol: deposit_ftp, unit: "R$ mi", meaning: "Crédito FTP aos depósitos e despesa gerencial interna da tesouraria"}
    - {symbol: credit_result, unit: "R$ mi", meaning: "Resultado gerencial de juros da unidade de crédito"}
    - {symbol: deposit_result, unit: "R$ mi", meaning: "Resultado gerencial de juros da unidade de depósitos"}
    - {symbol: treasury_result, unit: "R$ mi", meaning: "Resultado residual gerencial de juros da tesouraria"}
    - {symbol: internal_net, unit: "R$ mi", meaning: "Soma algébrica dos créditos e débitos FTP internos"}
    - {symbol: sum_units, unit: "R$ mi", meaning: "Soma dos três resultados gerenciais por unidade"}
    - {symbol: consolidated, unit: "R$ mi", meaning: "Resultado de juros consolidado do bloco, calculado independentemente dos preços internos"}
  expressions:
    - {target: loan_income, formula: "100*12/100"}
    - {target: deposit_expense, formula: "70*6/100"}
    - {target: market_expense, formula: "30*market_cost_pct/100"}
    - {target: loan_ftp, formula: "100*loan_ftp_pct/100"}
    - {target: deposit_ftp, formula: "70*deposit_ftp_pct/100"}
    - {target: credit_result, formula: "loan_income-loan_ftp"}
    - {target: deposit_result, formula: "deposit_ftp-deposit_expense"}
    - {target: treasury_result, formula: "loan_ftp-deposit_ftp-market_expense"}
    - {target: internal_net, formula: "-loan_ftp+deposit_ftp+loan_ftp-deposit_ftp"}
    - {target: sum_units, formula: "credit_result+deposit_result+treasury_result"}
    - {target: consolidated, formula: "loan_income-deposit_expense-market_expense"}
visualization:
  kind: internal-funding-attribution
  layout: "Representação de relações de juros internos/externos, não fluxos de principal. Três cartões internos da mesma entidade lado a lado: Crédito, Tesouraria, Depósitos. Seta interna tracejada Crédito→Tesouraria rotulada 'FTP cobrado: loan_ftp R$ mi/ano'; seta interna tracejada Tesouraria→Depósitos rotulada 'FTP creditado: deposit_ftp R$ mi/ano'. Uma moldura ou legenda comum demonstra mesmo perímetro. Contrapartes externas distintas acima/abaixo, com setas sólidas referentes apenas a juros: Tomadores→Crédito (loan_income), Depósitos→Depositantes (deposit_expense), Tesouraria→Credores de mercado (market_expense); não representar depósitos como passando em dinheiro por essa cadeia. Em cada área, mostrar receita/despesa externa e débito/crédito interno, resultado gerencial com sinal. Abaixo, barras individuais de resultados crédito, depósitos e tesouraria e barra consolidada com estilo distinto, escala fixa de −7 a +10 R$ mi e linha zero; 'Consolidado = soma das três áreas' com valores assinados, não somar a barra consolidada uma segunda vez. Tabela com as cinco parcelas (internas espelhadas por área e externas), resultados e linha de totais mostrando internal_net=0. No mobile, diagrama pode virar relações descritas por linhas com setas e rótulos, preservando direção; barras e tabela com mesma unidade e leitura sem hover."
outputs:
  - {id: loan_ftp, variable: loan_ftp, label: "FTP cobrado do crédito", unit: "R$ mi", decimals: 2}
  - {id: deposit_ftp, variable: deposit_ftp, label: "FTP creditado aos depósitos", unit: "R$ mi", decimals: 2}
  - {id: market_expense, variable: market_expense, label: "Despesa de captação externa", unit: "R$ mi", decimals: 2}
  - {id: credit_result, variable: credit_result, label: "Resultado gerencial — Crédito", unit: "R$ mi", decimals: 2}
  - {id: deposit_result, variable: deposit_result, label: "Resultado gerencial — Depósitos", unit: "R$ mi", decimals: 2}
  - {id: treasury_result, variable: treasury_result, label: "Resultado gerencial — Tesouraria", unit: "R$ mi", decimals: 2}
  - {id: internal_net, variable: internal_net, label: "Resultado líquido das transferências internas", unit: "R$ mi", decimals: 2}
  - {id: consolidated, variable: consolidated, label: "Resultado de juros consolidado", unit: "R$ mi", decimals: 2}
behavior:
  update: "Cada alteração recalcula todas as parcelas sem arredondamento intermediário. Mudar FTP dos empréstimos deve alterar crédito e tesouraria em magnitudes opostas; mudar FTP dos depósitos deve alterar depósitos e tesouraria em magnitudes opostas. Custo externo altera tesouraria e consolidado, não os resultados das outras duas unidades quando FTP permanece fixo. Conferir sum_units=consolidated e internal_net=0 com tolerância 1e−9 R$ mi; zero deve ser formatado sem sinal negativo artificial. Destacar resultados negativos sem sugerir perda líquida de toda instituição. Escalas fixas e setas mantêm a direção dos fluxos de juros (magnitudes sempre positivas no domínio)."
  reset: true
  invalid_input: "Rejeitar valores fora do domínio/passo e não finitos; preservar estado válido e mostrar diagnóstico."
  persistence: false
experiments:
  - action: "No padrão, aumente FTP do crédito de 10% para 12%, sem alterar os demais parâmetros."
    question: "O banco passou a receber mais juros externos?"
    expected_insight: "Não. Crédito vai de 2 mi a zero; tesouraria de 1,4 mi a 3,4 mi; depósitos permanecem 1,4 mi; consolidado 4,8 mi. Mudou a atribuição."
  - action: "Volte ao padrão e aumente FTP dos depósitos de 8% a 10%."
    question: "Quem paga a remuneração gerencial adicional?"
    expected_insight: "Unidade de depósitos vai a 2,8 mi, tesouraria a zero, crédito permanece em 2 mi. Consolidado continua 4,8 mi."
  - action: "No padrão, aumente custo da captação externa de 10% para 12%."
    question: "Por que agora o resultado consolidado muda?"
    expected_insight: "Desembolso de juros a credores externos sobe de 3,0 mi a 3,6 mi. Tesouraria cai a 0,8 mi e consolidado a 4,2 mi, dado FTP fixo no cenário."
fallback:
  description: "Crédito: receita externa 12 mi, FTP cobrado 10 mi, resultado 2 mi. Depósitos: despesa externa 4,2 mi, FTP creditado 5,6 mi, resultado 1,4 mi. Tesouraria: FTP recebido 10 mi, FTP pago 5,6 mi, custo de captação externa 3 mi, resultado 1,4 mi. Transferências internas se anulam; consolidado de juros = 4,8 mi."
  default_inputs: {loan_ftp_pct: 10, deposit_ftp_pct: 8, market_cost_pct: 10}
  default_outputs: {loan_income: 12, deposit_expense: 4.2, market_expense: 3, loan_ftp: 10, deposit_ftp: 5.6, credit_result: 2, deposit_result: 1.4, treasury_result: 1.4, internal_net: 0, sum_units: 4.8, consolidated: 4.8}
  alternative_text: "O resultado das unidades se reconcilia pela anulação de transferências internas: Crédito e Depósitos recebem ou pagam FTP em contrapartida exata à Tesouraria. Somente receitas e despesas externas determinam os juros consolidados."
validation:
  numerical_cases:
    - {name: baseline, inputs: {loan_ftp_pct: 10, deposit_ftp_pct: 8, market_cost_pct: 10}, expected: {loan_ftp: 10, deposit_ftp: 5.6, market_expense: 3, credit_result: 2, deposit_result: 1.4, treasury_result: 1.4, internal_net: 0, sum_units: 4.8, consolidated: 4.8}, tolerance: 0.000001}
    - {name: higher_loan_ftp, inputs: {loan_ftp_pct: 12, deposit_ftp_pct: 8, market_cost_pct: 10}, expected: {credit_result: 0, deposit_result: 1.4, treasury_result: 3.4, consolidated: 4.8}, tolerance: 0.000001}
    - {name: higher_deposit_ftp, inputs: {loan_ftp_pct: 10, deposit_ftp_pct: 10, market_cost_pct: 10}, expected: {deposit_ftp: 7, credit_result: 2, deposit_result: 2.8, treasury_result: 0, consolidated: 4.8}, tolerance: 0.000001}
    - {name: higher_market_cost, inputs: {loan_ftp_pct: 10, deposit_ftp_pct: 8, market_cost_pct: 12}, expected: {market_expense: 3.6, credit_result: 2, deposit_result: 1.4, treasury_result: 0.8, consolidated: 4.2}, tolerance: 0.000001}
    - {name: negative_treasury, inputs: {loan_ftp_pct: 6, deposit_ftp_pct: 12, market_cost_pct: 14}, expected: {loan_ftp: 6, deposit_ftp: 8.4, market_expense: 4.2, credit_result: 6, deposit_result: 4.2, treasury_result: -6.6, sum_units: 3.6, consolidated: 3.6}, tolerance: 0.000001}
    - {name: negative_credit_and_deposits, inputs: {loan_ftp_pct: 14, deposit_ftp_pct: 4, market_cost_pct: 6}, expected: {loan_ftp: 14, deposit_ftp: 2.8, market_expense: 1.8, credit_result: -2, deposit_result: -1.4, treasury_result: 9.4, sum_units: 6, consolidated: 6}, tolerance: 0.000001}
  invariants:
    - "internal_net=0; sum_units=consolidated=12-4.2-market_expense; 100=70+30."
    - "FTP dos empréstimos redistribui resultado entre Crédito e Tesouraria; FTP dos depósitos redistribui resultado entre Depósitos e Tesouraria; nenhum muda consolidado no modelo."
    - "Mudança de custo externo impacta consolidated e treasury_result na mesma quantia com sinal; não muda os resultados gerenciais de Crédito e Depósitos mantendo FTP."
    - "Resultados de áreas e consolidado cabem na escala −7 a +10 R$ mi; setas representam juros, nunca principal."
  interactions:
    - "Testar mudanças nos dois FTPs individualmente com externo constante e no custo externo com FTP fixo."
    - "Mostrar resultado negativo de qualquer área, incluindo duas unidades simultaneamente com consolidado positivo; nenhuma transferência interna deve aparecer como receita externa."
    - "Restaurar volta a 10%, 8% e 10%. Resultado e fluxos acessíveis em tabela."
```

### Como uma taxa FTP é construída?

Em vez de usar uma taxa única para todos os produtos, uma metodologia pode considerar o custo marginal de financiamento para a moeda, o prazo e o perfil de reprecificação da operação. Um produto que utiliza recursos por vários anos deve refletir as condições de funding compatíveis com esse horizonte, e uma fonte de depósitos estável pode ter um benefício gerencial diferente de uma captação de curtíssimo prazo.

A taxa interna pode incorporar componentes de referência de juros, custo de liquidez, opções embutidas ou custo de manter liquidez contingente, conforme a política da instituição. Por exemplo, duas operações com o mesmo nocional de R$ 10 mi e prazos muito diferentes podem receber taxas internas distintas.

O FTP é uma ferramenta de incentivo: ajuda uma unidade a entender se o seu negócio contribui para o banco após considerar os recursos demandados. É necessário que a metodologia e os saldos sejam consistentes e que as áreas compreendam os riscos transferidos ou mantidos. Não basta fixar uma taxa interna para eliminar economicamente os riscos que existem no balanço consolidado.

## 7. O que acompanha uma tesouraria no dia a dia?

Uma boa visão de balanço conecta riscos estruturais a obrigações reais:

| Informação | Para que serve |
|---|---|
| Posição atual de caixa, reservas e garantias livres por conta e moeda | Identificar recursos efetivamente utilizáveis ou bloqueados. |
| Projeção de fluxos e vencimentos, inclusive ajustes e margens | Antecipar necessidades de pagamento e períodos de maior concentração. |
| Fontes, prazos, taxas e concentração de funding | Verificar risco de refinanciamento e custo marginal de levantar recursos. |
| Exposição a juros por faixa de reprecificação, indexador e moeda | Estimar efeitos no resultado e no valor econômico; orientar análise de compensações e hedges. |
| Utilização de limites e métricas prudenciais | Acompanhar exposição e capacidade operacional no mandato definido. |
| FTP, resultado das áreas e resultado consolidado | Avaliar incentivos, atribuições e contribuição econômica dos negócios. |

Parte desses dados muda em frequência intradiária; outros dependem de processos contábeis, projeções e modelos. Para um profissional quant, é uma oportunidade de combinar conhecimento de mercado, modelagem quantitativa e desenvolvimento de sistemas: conciliar posição contratual com posição efetiva, construir calendário de fluxos, parametrizar comportamento de clientes, simular cenários e produzir métricas explicáveis.

A separação entre **fluxos contratados, projetados e contabilizados** é especialmente importante. Um financiamento esperado, uma margem ainda em trânsito ou um saldo sujeito a restrições não devem aparecer automaticamente como disponibilidade de caixa.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Funding barato hoje significa funding barato durante toda a vida do ativo. | Avalie custos e disponibilidade nos prazos relevantes, inclusive necessidade de renovação. |
| Um saldo projetado positivo no fim do mês garante liquidez. | Verifique as insuficiências anteriores, nas datas e moedas de cada pagamento. |
| Vencimento e reprecificação são a mesma coisa. | Um ativo de longo prazo pode reapreçar diariamente; o principal continuará sujeito ao prazo contratado. |
| Todo aumento de juros melhora o resultado de um banco credor. | O efeito depende de quando e em quanto mudam as taxas de ativos, passivos e hedges. |
| Um hedge de NII resolve a liquidez e o risco de valor econômico. | Hedge de juros altera a exposição a taxas, não disponibiliza automaticamente o principal nem elimina riscos de EVE, base ou margem. |
| FTP gera receita adicional consolidada. | Débitos e créditos internos se anulam no mesmo perímetro; custos e receitas externos é que determinam o resultado consolidado neste exemplo. |

## 9. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Use as premissas de cada questão. Os dados são fictícios e não correspondem a índices prudenciais ou contratos de uma instituição real."
questions:
  - id: liquidity-gap-timing
    type: numeric
    learning_objective: "Calcular maior insuficiência acumulada em projeção de caixa."
    prompt: "Caixa inicial R$ 12 mi. Fluxos líquidos por três janelas não sobrepostas: −5 mi, −11 mi, +9 mi. Sem financiamento adicional ou outros fluxos, qual o pico de insuficiência acumulada de caixa em R$ mi?"
    answer:
      expected_value: 4
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "Saldos acumulados são 7, −4 e 5 mi. A maior insuficiência é de R$ 4 mi na segunda janela, apesar do saldo final positivo."
    feedback:
      correct: "Correto. A necessidade surge na data deficitária, não no encerramento do horizonte."
      incorrect: "Some cada fluxo ao saldo anterior e identifique o menor saldo."
  - id: maturity-vs-repricing
    type: single-choice
    learning_objective: "Distinguir vencimento do principal de reprecificação de taxas."
    prompt: "Um financiamento de três anos tem taxa pós-fixada que acompanha diariamente um indexador, mas seu principal vence integralmente ao fim dos três anos. O que podemos afirmar?"
    options:
      - {id: a, label: "O principal vence a cada atualização diária da taxa."}
      - {id: b, label: "A exposição a juros reprecifica diariamente, embora o vencimento do principal seja em três anos."}
      - {id: c, label: "Como o contrato dura três anos, sua taxa permanece fixa pelos três anos."}
    answer:
      correct_ids: [b]
      explanation: "O calendário da taxa e o calendário de pagamentos de principal são dimensões diferentes. Isso afeta tanto as projeções de juros quanto as de liquidez."
    feedback:
      correct: "Exato. Identifique separadamente as datas de atualização da taxa e de pagamento."
      incorrect: "Observe a diferença entre a regra do indexador e a obrigação de devolver o principal."
  - id: nonrenewed-wholesale
    type: numeric
    learning_objective: "Reconhecer desembolso líquido de uma captação parcialmente renovada."
    prompt: "Vence uma dívida de principal R$ 40 mi. Novas captações recebidas no mesmo momento cobrem somente 60% desse valor. Ignorando juros e outros fluxos, qual a saída líquida em magnitude, em R$ mi?"
    answer:
      expected_value: 16
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "Paga-se 40 mi e recebe-se 24 mi na nova captação. A saída líquida é 16 mi. A parcela renovada depende do acesso à captação."
    feedback:
      correct: "Isso. O vencimento inteiro precisa ser pago, e a captação nova compensa apenas parte dele."
      incorrect: "Calcule o valor recebido na renovação e subtraia da obrigação original."
  - id: repricing-gap
    type: numeric
    learning_objective: "Aplicar sensibilidade de juros efetiva com beta diferente de 100%."
    prompt: "Uma carteira tem R$ 50 mi de ativos que acompanham integralmente a referência de juros, R$ 80 mi de depósitos com beta 50% e R$ 30 mi de outras dívidas de repasse integral. Demais itens têm taxas fixas ou não remuneram. Saldo estático por um ano, choque imediato de +1,5 p.p., sem hedge. Qual a variação de NII no ano, em R$ mi, com sinal?"
    answer:
      expected_value: -0.3
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "Gap efetivo=50−(80×0,5+30)=−20 mi. Delta=−20×0,015=−0,3 mi. A despesa varia mais que a receita."
    feedback:
      correct: "Isso. A base sensível ponderada dos passivos excede a dos ativos."
      incorrect: "Pondere depósitos pelo beta e converta 1,5 ponto percentual em 0,015."
  - id: fixed-float-swap
    type: numeric
    learning_objective: "Calcular o nocional teórico que neutraliza a sensibilidade anual linear."
    prompt: "O gap efetivo de reprecificação de uma carteira é −R$ 35 mi. No modelo linear da aula, um swap recebe variável e paga fixo, tem o mesmo indexador do choque, de forma que seu fluxo anual incremental é H×Δr. Qual nocional H, em R$ mi, neutraliza exatamente a sensibilidade do resultado de juros nesse modelo?"
    answer:
      expected_value: 35
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "Gap após hedge = −35+H. Logo H=35 mi. Isso neutraliza o delta de juros nesse modelo, sem assegurar neutralidade de liquidez, valor econômico ou riscos de base."
    feedback:
      correct: "Correto. O swap acrescenta exposição positiva de juros ao gap negativo."
      incorrect: "Some ao gap original a sensibilidade positiva do swap na direção especificada."
  - id: value-vs-nii
    type: single-choice
    learning_objective: "Reconhecer sensibilidade de valor presente sem reprecificação de cupom."
    prompt: "Um título prefixado com pagamentos futuros fixos não muda os cupons contratuais quando a taxa de desconto de mercado sobe. O que pode acontecer nesse instante, mantidas as demais hipóteses?"
    options:
      - {id: a, label: "Seu valor presente pode cair, mesmo que os fluxos contratuais prometidos não mudem."}
      - {id: b, label: "O valor econômico não pode mudar, porque a taxa contratual é fixa."}
      - {id: c, label: "O principal passa a vencer imediatamente cada vez que os juros sobem."}
    answer:
      correct_ids: [a]
      explanation: "Com os mesmos fluxos futuros positivos e taxa de desconto maior, o valor presente diminui. Essa é uma lente de valor econômico, que não se confunde com a variação imediata dos juros contratuais nem com o lançamento contábil."
    feedback:
      correct: "Exato. Fluxo contratual fixo ainda tem valor econômico sensível ao mercado."
      incorrect: "Aplique a lógica de valor presente aos mesmos pagamentos futuros, com nova taxa de desconto."
  - id: ftp-internal-shift
    type: numeric
    learning_objective: "Calcular efeito de uma mudança interna de FTP sobre juros consolidados."
    prompt: "Uma instituição mantém R$ 80 mi de empréstimos a 11% a.a., R$ 50 mi de depósitos a 5% a.a. e R$ 30 mi de captação externa a 9% a.a. por um ano. O FTP dos empréstimos sobe de 8% para 10% a.a., com todos os contratos externos e saldos mantidos. Qual é o resultado consolidado anual de juros após a mudança, em R$ mi?"
    answer:
      expected_value: 3.6
      unit: "R$ mi"
      tolerance: 0.000001
      explanation: "Receita externa 8,8 mi menos despesas externas 2,5 mi e 2,7 mi = 3,6 mi. A cobrança FTP adicional de 1,6 mi redistribui resultado do crédito para a tesouraria, se houver contrapartida interna integral."
    feedback:
      correct: "Isso. Atribuição interna se anula na visão consolidada."
      incorrect: "Considere os juros externos e elimine as duas pontas de toda transferência interna."
  - id: ftp-liquidity-purpose
    type: single-choice
    learning_objective: "Reconhecer a função econômica do FTP e seus limites."
    prompt: "Uma unidade propõe financiar ativos de longo prazo com recursos de curto prazo porque a taxa de captação observada hoje é baixa. Qual abordagem está alinhada à finalidade gerencial de FTP?"
    options:
      - {id: a, label: "Atribuir custo zero de funding à unidade para estimular volume de concessão."}
      - {id: b, label: "Usar sempre a mesma taxa instantânea de captação para todos os prazos e ignorar risco de renovação."}
      - {id: c, label: "Atribuir custos de funding e liquidez compatíveis com as características do negócio, segundo metodologia interna, considerando o risco transferido ou mantido."}
    answer:
      correct_ids: [c]
      explanation: "FTP deve refletir economicamente o uso ou fornecimento de recursos de acordo com a política e as características dos negócios. Não cria funding externo nem elimina os riscos por lançamento gerencial."
    feedback:
      correct: "Correto. O objetivo inclui alinhar incentivos com custos e riscos do balanço."
      incorrect: "Pense no custo marginal, na necessidade de sustentar o ativo e no risco de renovação ao longo do horizonte do negócio."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Gabarito: 4, b, 16, -0.3, 35, a, 3.6, c. Tolerância absoluta conforme as respostas numéricas."
  - "Aceitar vírgula ou ponto decimal não ambíguo e sinal; manter unidade R$ mi junto ao campo numérico. Campo vazio não é zero."
  - "Dar feedback e justificativa apenas após tentativa explícita. Permitir nova tentativa; alternativas incorretas não recebem sucesso."
  - "Fallback e impressão mantêm enunciados e gabarito em locais separados."
```

## 10. Key Takeaways

- A tesouraria administra recursos e exposições da instituição; ALM conecta características de ativos e passivos à estratégia e ao risco do balanço.
- Uma projeção de liquidez organiza entradas, saídas e disponibilidades por data. O risco de refinanciamento existe porque custo e acesso à nova captação podem mudar.
- Maturidade e reprecificação são dimensões diferentes. O gap efetivo de reprecificação ajuda a estimar a sensibilidade dos juros em um cenário simplificado.
- Hedge de juros altera sensibilidade de resultado e pode mudar valor econômico, mas não substitui funding, disponibilidade de garantia ou gestão de liquidez.
- FTP transfere custos e benefícios gerenciais de recursos e riscos entre áreas. Atribuições internas se anulam no consolidado, mantidos contratos externos.

**Próxima aula — Mesas de trading e market making:** vamos distinguir as funções de uma mesa, como ela oferece preços, gere posições e produz resultado diante de riscos e custos de execução.

## 11. Referências

- Basel Committee on Banking Supervision. [Liquidity risk management and supervision — LQY10](https://www.bis.org/committees/bcbs/basel-consolidated-guidelines/module/lqy/10). Projeção abrangente de fluxos, contingência, reservas de liquidez e alocação dos custos e benefícios das atividades.
- BCBS. [Basel Framework — Liquidity Coverage Ratio](https://www.bis.org/committees/bcbs/basel-framework/standard/lcr?allChapters=true) e [NSF20 — Calculation and reporting](https://www.bis.org/committees/bcbs/basel-framework/standard/nsf/20/inforce/2019-12-15/published/2019-12-15). Conceitos de resiliência de liquidez em 30 dias e estrutura de funding estável; parâmetros normativos não utilizados nos simuladores.
- BCBS. [Basel Framework — SRP31: Interest rate risk in the banking book](https://www.bis.org/committees/bcbs/basel-framework/standard/srp/31/inforce/2026-01-01/published/2024-07-16) e [SRP98 — Application guidance on IRRBB](https://www.bis.org/committees/bcbs/basel-framework/standard/srp/98/inforce/2019-12-15/published/2019-12-15). Diferença conceitual entre impacto de juros sobre resultado e valor econômico, risco de reprecificação e hipóteses dos modelos. O modelo linear desta aula não replica cálculos prudenciais.
- Financial Stability Institute (2011). [Liquidity transfer pricing: a guide to better practice](https://www.bis.org/publications/fsi-paper-10-liquidity-transfer-pricing-guide-better-practice). Gestão do FTP, custo marginal e relação entre maturidade e preço interno.
- Federal Reserve, FDIC e OCC (2016). [Interagency Guidance on Funds Transfer Pricing Related to Funding and Contingent Liquidity Risks](https://www.federalreserve.gov/frrs/guidance/interagency-guidance-on-funds-transfer-pricing-related-to-funding-and-contingent-liquidity-risks.htm). Atribuição de custos de funding e liquidez contingente, alinhamento de incentivos e centralização de riscos; utilizada como referência conceitual, não como regra aplicável a todos os mercados.

<!-- AUTHOR: Aula 12 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema técnico 1.0. Todos os exemplos hipotéticos em BRL/R$ mi; projeção de liquidez por buckets sem timing intrajanela; repricing estático anual com beta e swap simplificados (resultado econômico, não contábil); FTP gerencial de um bloco incremental, não balanço bancário completo ou modelo de regras de uma instituição. Referências consultadas em 28/12/2026. Markdown canônico para revisão; implementação e QA visual do HTML pelo agente implementador. -->
