---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 3
week_title: "Banking & Treasury"
lesson_number: 15
lesson_id: "aqf-w03-l15"
title: "Ciclo de vida de uma operação financeira"
version: "0.1.0"
status: "draft"
guiding_question: "Como uma intenção de negociação se transforma em uma posição, uma obrigação de entrega e, finalmente, registros financeiros reconciliados?"
prerequisites: ["aqf-w01-l03", "aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l06", "aqf-w02-l08", "aqf-w02-l10", "aqf-w03-l11", "aqf-w03-l12", "aqf-w03-l13", "aqf-w03-l14"]
learning_objectives:
  - "Distinguir ordem, execução, negócio registrado, posição econômica e saldo liquidado."
  - "Interpretar estados de uma ordem e calcular exposição confirmada e potencial durante execuções parciais e cancelamentos."
  - "Explicar as funções de registro, alocação, confirmação, clearing, liquidação e custódia."
  - "Calcular obrigações brutas e líquidas e distinguir risco de mercado de necessidade de liquidez."
  - "Identificar divergências de posição e P&L a partir de eventos de execução, correção e reconciliação."
estimated_minutes:
  guided_study: 50
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 25
next_lesson_id: "aqf-w04-l16"
tags: ["trade lifecycle", "order lifecycle", "execution report", "trade capture", "clearing", "settlement", "reconciliation", "drop copy"]
---

# Ciclo de vida de uma operação financeira

## 1. Motivação — Comprei uma ação. Em que momento ela é minha?

Imagine que uma mesa de trading envie uma ordem para comprar 1.000 ações de uma empresa fictícia a, no máximo, R$ 50,10 por ação. A ordem é aceita no mercado, mas somente 300 ações são negociadas inicialmente. A mesa pede o cancelamento do restante. Enquanto o pedido está sendo processado, outras 200 ações são executadas. Finalmente chega a confirmação de cancelamento.

Quantas ações a mesa comprou? Qual o preço médio? Quanto ela ainda poderá comprar por meio daquela ordem? Já possui 500 ações disponíveis na custódia? O dinheiro já saiu da conta?

As respostas dependem de **qual etapa da operação estamos observando**. A intenção inicial era comprar 1.000 ações; a execução efetiva terminou em 500; o restante deixou de poder executar após a confirmação do cancelamento. A posição econômica criada pelos negócios pode existir antes da entrega dos ativos e do pagamento.

A última aula da semana de Banking & Treasury reúne os conceitos anteriores em uma visão integrada de mercado, tesouraria e sistemas. Todos os exemplos são fictícios, simplificados e independentes de uma instituição específica.

## 2. Objetivos de aprendizagem

- Distinguir ordem, execução, negócio registrado, posição econômica e saldo liquidado.
- Interpretar estados de uma ordem e calcular exposição confirmada e potencial durante execuções parciais e cancelamentos.
- Explicar as funções de registro, alocação, confirmação, clearing, liquidação e custódia.
- Calcular obrigações brutas e líquidas e distinguir risco de mercado de necessidade de liquidez.
- Identificar divergências de posição e P&L a partir de eventos de execução, correção e reconciliação.

**Pré-requisitos:** estrutura do mercado, microestrutura, posições, P&L, mercado à vista, derivativos, margem, balanço, tesouraria, execução e pagamentos.

## 3. O mapa da operação: da decisão à entrega

Uma operação financeira não é uma chamada de API isolada. Ela estabelece compromissos econômicos e jurídicos que precisam ser autorizados, executados, registrados, administrados e cumpridos.

| Momento | Pergunta respondida | Resultado típico |
|---|---|---|
| Pré-trade | O que queremos negociar? Estamos autorizados e dentro dos limites? | Intenção, cotação, decisão e controles |
| Execução | Qual parte da intenção encontrou contraparte? | Negócios efetivamente executados |
| Registro e confirmação | Quem negociou, o quê, a qual preço, em qual conta e para qual data? | Operação registrada; termos validados |
| Compensação (clearing) | O que cada participante deve entregar e receber? | Obrigações apuradas; controles de risco |
| Liquidação (settlement) | Os recursos e ativos foram efetivamente entregues? | Movimentações finais nos sistemas aplicáveis |
| Reconciliação | Os registros independentes concordam? | Divergências identificadas, investigadas e tratadas |

<!-- AUTHOR: Para reforçar o mapa, renderize a tabela como faixa sequencial horizontal de seis etapas com setas, descrição acessível e rótulos; no mobile, vertical. Reconciliação deve também aparecer como uma faixa de controle transversal desde execução até liquidação, não como processo que necessariamente só acontece no fim. Não incluir prazos, empresas ou dependências que não estejam no texto. A tabela é fallback completo. -->

Em muitas instituições, as atividades de negociação e relacionamento com o cliente estão no *front office*, as de risco e controles em funções de *middle office*, e as de registro operacional, liquidação e reconciliação em funções de *back office*. Essa divisão é uma forma de compreender responsabilidades; a estrutura real varia, e controles de risco e reconciliação podem ser contínuos.

Não há um ciclo idêntico para todos os instrumentos. Uma ação spot tende a gerar entrega de ativo e dinheiro. Um futuro gera exposição e ajustes conforme as regras da câmara, podendo terminar em liquidação financeira ou entrega. Um derivativo OTC pode durar anos e criar fluxos intermediários de margem, juros ou outros pagamentos. As etapas podem se sobrepor e repetir-se.

## 4. Pré-trade e execução: uma ordem não é um negócio

Antes de enviar uma ordem, uma mesa combina dados de mercado, intenção econômica, quantidade disponível, limites de risco e condições operacionais. Um sistema pode validar preço, tamanho, crédito, posição e disponibilidade de negociação do instrumento. A aprovação pré-trade permite submeter uma ordem; não garante execução nem entrega.

Em trading eletrônico, o **OMS (Order Management System)** acompanha e administra ordens. Uma ordem possui instruções — comprar ou vender, quantidade, tipo, preço-limite quando houver, validade e destino. A venue (ambiente de negociação) utiliza suas regras para decidir se e como a ordem é aceita, alterada, executada ou cancelada.

Uma execução (*fill*) surge quando parte da ordem encontra contraparte e é efetivamente negociada. Uma única ordem pode produzir vários negócios, em preços distintos. Relatórios de execução (*execution reports*) transmitem eventos de mercado e estados de ordens, inclusive confirmações sem novo negócio. Um ack aceitando a ordem não é um fill.

Para a ordem-limite de compra de 1.000 ações a R$ 50,10 da motivação, supomos a sequência abaixo. Ações compradas são positivas para a posição, a instituição começa sem posição no ativo e os negócios têm liquidação posterior.

| Evento observado | Executado no evento | Executado acumulado | Ainda potencialmente executável |
|---|---:|---:|---:|
| Envio e confirmação da nova ordem | 0 | 0 | 1.000 |
| Fill A a R$ 50,00 | 300 | 300 | 700 |
| Solicitação de cancelamento | 0 | 300 | 700 |
| Fill B a R$ 50,08 | 200 | 500 | 500 |
| Cancelamento confirmado do restante | 0 | 500 | 0 |

A quantidade final negociada é 500. O valor financeiro a pagar pelo principal é R$ 25.016, composto de R$ 15.000 e R$ 10.016. O preço médio ponderado pelas quantidades é:

$$\bar p=\frac{300\times50{,}00+200\times50{,}08}{500}=\text{R\$ }50{,}032\text{ por ação}.$$

O saldo de 500 ações não executadas foi cancelado. Não é necessário vender as ações já compradas para cancelar a ordem; para desfazer a exposição por negociação, a mesa precisaria executar uma venda. A anulação ou correção formal de um negócio por erro é um processo distinto.

### Por que o cancelamento pendente importa?

Uma ordem enviada pode ter sido aceita sem que a notícia já tenha chegado ao sistema local. Uma ordem cujo cancelamento foi solicitado pode estar executando enquanto o pedido trafega ou está sendo processado. Uma rejeição ao cancelamento não é necessariamente uma rejeição à ordem original.

O risco deve considerar tanto a **posição confirmada** (a partir dos negócios conhecidos) quanto a quantidade das ordens que ainda podem executar. Depois do primeiro fill do exemplo, a posição conhecida é +300 ações, mas a mesa pode chegar a +1.000 por meio da mesma ordem. Liberar toda a reserva de risco no instante do pedido de cancelamento, ou enviar outra ordem sem considerar o saldo potencial da anterior, pode causar exposição não desejada.

```aqf-widget
schema_version: '1.0'
id: order-cancel-race
type: financial-simulator
title: O cancelamento chegou antes do último negócio?
learning_objective: Reconstruir quantidade executada, restante potencial, estado da ordem e obrigações a partir
  dos eventos observados.
instruction: Escolha os tamanhos dos dois fills e a resposta de cancelamento. Avance ou volte na linha de eventos
  para observar posição, saldo potencial e preço médio.
data:
  kind: hypothetical
  order_qty: 1000
  limit_price_BRL: 50.1
  first_price_BRL: 50
  second_price_BRL: 50.08
  events:
  - stage: 0
    label: Ordem enviada — aguarda notícia da aceitação
  - stage: 1
    label: Aceitação da ordem confirmada
  - stage: 2
    label: Primeiro fill a R$ 50,00
  - stage: 3
    label: Pedido de cancelamento enviado
  - stage: 4
    label: Possível fill durante cancelamento a R$ 50,08
  - stage: 5
    label: Resposta ao cancelamento observada
assumptions:
- Compra limitada de 1.000 ações, limite R$ 50,10, inicialmente sem posição; o modelo registra os eventos na sequência
  didática, sem rejeição inicial, modificação, trades bust ou outros negócios. Os dois fills respeitam limite e
  somam no máximo 1.000.
- Antes de receber ack ou confirmação terminal, reservar conservadoramente a quantidade ainda não executada. Etapa
  0 significa enviada e incerta, não comprovadamente ativa. Etapa 3 é solicitação local de cancelamento ainda pendente,
  não pressupõe aceitação pela venue. Etapa 4 pode conter fill adicional ou não.
- Se houver saldo restante na etapa 5, resposta escolhida accept cancela todo o restante; reject rejeita a solicitação
  e mantém o saldo ainda potencialmente executável. Se os fills completarem a ordem na etapa 4, ela fica totalmente
  executada e o pedido de cancelamento não pode cancelar saldo zero; opção de resposta é superada e informar cancelamento
  sem efeito, sem assumir código real de protocolo.
- A posição e a obrigação financeira derivam de fills conhecidos, não de saldo liquidado. Todos os recursos serão
  entregues depois do horizonte mostrado; preços médios sem tarifas. Reserva = residual potencial × limite, uma
  estimativa conservadora de principal, não margem, bloqueio de conta nem modelo real de risco.
inputs:
- id: stage
  label: Etapa observada (0 = envio, 5 = resposta)
  type: slider
  unit: evento
  min: 0
  max: 5
  step: 1
  default: 5
- id: first_qty
  label: Quantidade do primeiro fill a R$ 50,00
  type: slider
  unit: ações
  min: 100
  max: 600
  step: 100
  default: 300
- id: race_qty
  label: Quantidade adicional a R$ 50,08 durante cancelamento
  type: slider
  unit: ações
  min: 0
  max: 400
  step: 100
  default: 200
- id: cancel_result
  label: Resposta se houver restante
  type: select
  unit: resultado
  options:
  - id: accept
    label: Cancelamento confirmado
  - id: reject
    label: Pedido de cancelamento rejeitado
  default: accept
model:
  definitions:
  - symbol: stage
    unit: evento
    meaning: Etapa observada
  - symbol: first_qty
    unit: ações
    meaning: Tamanho programado do fill A
  - symbol: race_qty
    unit: ações
    meaning: Tamanho programado do fill B, zero se não ocorrer
  - symbol: cancel_result
    unit: resultado
    meaning: Resposta escolhida quando há saldo remanescente
  - symbol: order_qty
    unit: ações
    meaning: Quantidade da ordem original
  - symbol: limit_price
    unit: BRL/ação
    meaning: Limite de preço da compra
  - symbol: first_price
    unit: BRL/ação
    meaning: Preço fill A
  - symbol: second_price
    unit: BRL/ação
    meaning: Preço fill B
  - symbol: filled_first
    unit: ações
    meaning: Quantidade confirmada do fill A na etapa
  - symbol: filled_race
    unit: ações
    meaning: Quantidade confirmada do fill B na etapa
  - symbol: executed_qty
    unit: ações
    meaning: Quantidade executada acumulada
  - symbol: not_executed_qty
    unit: ações
    meaning: Diferença entre quantidade original e executada acumulada
  - symbol: canceled_qty
    unit: ações
    meaning: Quantidade restante cancelada com confirmação
  - symbol: potential_qty
    unit: ações
    meaning: Restante conservador que ainda pode executar ou cujo estado é incerto
  - symbol: confirmed_position
    unit: ações
    meaning: Posição econômica confirmada pelos fills
  - symbol: max_position
    unit: ações
    meaning: Posição máxima modelada caso todo residual potencial execute
  - symbol: gross_principal
    unit: BRL
    meaning: Valor a pagar pelo principal dos fills confirmados
  - symbol: average_price
    unit: BRL/ação
    meaning: Preço médio de execução; zero interno quando não há fill, mostrar não aplicável
  - symbol: has_fills
    unit: indicador 0/1
    meaning: 1 quando preço médio tem significado
  - symbol: potential_principal
    unit: BRL
    meaning: Reserva conservadora de principal para quantidade potencial ao limite
  - symbol: total_principal_ceiling
    unit: BRL
    meaning: Principal contratado mais reserva potencial
  - symbol: last_fill_qty
    unit: ações
    meaning: Quantidade nova somente nas etapas de fill
  - symbol: status
    unit: texto
    meaning: Estado local simplificado, não mensagem normativa do protocolo
  expressions:
  - target: order_qty
    formula: '1000'
  - target: limit_price
    formula: '50.10'
  - target: first_price
    formula: '50'
  - target: second_price
    formula: '50.08'
  - target: filled_first
    formula: first_qty if stage >= 2 else 0
  - target: filled_race
    formula: race_qty if stage >= 4 else 0
  - target: executed_qty
    formula: filled_first+filled_race
  - target: not_executed_qty
    formula: order_qty-executed_qty
  - target: canceled_qty
    formula: not_executed_qty if stage == 5 and cancel_result == 'accept' else 0
  - target: potential_qty
    formula: not_executed_qty-canceled_qty
  - target: confirmed_position
    formula: executed_qty
  - target: max_position
    formula: confirmed_position+potential_qty
  - target: gross_principal
    formula: filled_first*first_price+filled_race*second_price
  - target: has_fills
    formula: 1 if executed_qty > 0 else 0
  - target: average_price
    formula: gross_principal/executed_qty if has_fills == 1 else 0
  - target: potential_principal
    formula: potential_qty*limit_price
  - target: total_principal_ceiling
    formula: gross_principal+potential_principal
  - target: last_fill_qty
    formula: filled_first if stage == 2 else (filled_race if stage == 4 else 0)
  - target: status
    formula: '''sent-uncertain'' if stage == 0 else (''new'' if stage == 1 else (''filled'' if executed_qty == order_qty
      else (''partially-filled'' if stage == 2 else (''cancel-pending'' if stage < 5 else (''canceled-remainder''
      if cancel_result == ''accept'' else ''cancel-rejected-working'')))))'
visualization:
  kind: order-state-timeline
  layout: 'Linha temporal com seis cartões de evento (0..5) rotulados como data.events e controle stage; incluir
    botões Anterior/Próximo acessíveis que ajustam stage dentro do domínio, com disabled nos limites, sem outras
    transições automáticas. Destaque de etapa selecionada; não apresentar eventos futuros como observados. Na etapa
    4, se race_qty=0, rótulo nenhum fill adicional; se a ordem completar, indicar totalmente executada, pedido anterior
    ainda sem resposta até etapa 5. Na etapa 5, se full, indicar cancelamento sem efeito sobre o total executado;
    caso contrário indicar confirmado/rejeitado. Mapa status: sent-uncertain = Enviada — estado incerto; new = Aceita,
    ativa; partially-filled = Parcialmente executada; cancel-pending = Cancelamento solicitado — restante ainda
    potencial; filled = Totalmente executada; canceled-remainder = Restante cancelado, negócios preservados; cancel-rejected-working
    = Pedido rejeitado — restante ainda potencial. Barra horizontal empilhada de exatamente 1.000 ações (eixo 0
    a 1000): executed_qty, potential_qty e canceled_qty, com legendas e quantidades; nenhum fill fictício para estado
    de envio. Cartões posição confirmada e posição máxima caso residual execute; principal dos fills e reserva conservadora
    apresentados separadamente. Preço médio em R$/ação com 4 casas; se has_fills=0 mostrar — (sem execução), nunca
    0 como preço médio real. Tabela para os eventos já observados: etapa, novo fill, preço quando fill>0 (50,00
    na etapa 2, 50,08 na etapa 4), acumulado, potencial, cancelado, obrigação e estado; derivar cada linha reaplicando
    mesmas funções com stage de 0 a atual. Não exibir preço/quantidade de fill futuro no histórico. Controles q1,
    q2, resposta e timeline; em mobile empilhar. Não confundir reserva com dinheiro já liquidado.'
outputs:
- id: executed-qty
  variable: executed_qty
  label: Quantidade executada acumulada
  unit: ações
  decimals: 0
- id: potential-qty
  variable: potential_qty
  label: Restante potencial/incerto
  unit: ações
  decimals: 0
- id: canceled-qty
  variable: canceled_qty
  label: Restante cancelado
  unit: ações
  decimals: 0
- id: confirmed-position
  variable: confirmed_position
  label: Posição confirmada
  unit: ações
  decimals: 0
- id: max-position
  variable: max_position
  label: Posição máxima se o restante executar
  unit: ações
  decimals: 0
- id: gross-principal
  variable: gross_principal
  label: Principal contratado a pagar
  unit: BRL
  decimals: 2
- id: average-price
  variable: average_price
  label: Preço médio ponderado (se aplicável)
  unit: BRL/ação
  decimals: 4
- id: potential-principal
  variable: potential_principal
  label: Reserva de principal ao limite
  unit: BRL
  decimals: 2
- id: total-principal-ceiling
  variable: total_principal_ceiling
  label: Contratado + reserva potencial
  unit: BRL
  decimals: 2
behavior:
  update: Recalcular histórico e estado deterministicamente desde etapa zero para qualquer controle; navegação temporal
    não gera nova ordem/fill. Mostrar status por mapeamento, não inventar mensagens de venue. Na etapa 0 não houve
    confirmação, mas reserva potencial integral. Na etapa 3 não liberar reserva; atualizar somente após novos fills
    ou resposta terminal. Etapa 5 com cancel reject e saldo mantém a reserva; se totalmente preenchida, não importa
    opção de resposta, potencial e cancelado são zero. avg_price calculado integralmente, valor zero interno serve
    só de sentinela quando has_fills=0, mostrar não aplicável. Cálculo não envia ordens reais; reset restaura todos
    os defaults.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão 300/200 e cancelamento confirmado. Vá às etapas 3, 4 e 5.
  question: O que fica comprometido em cada etapa?
  expected_insight: 'Etapa 3: posição 300 e potencial 700. Etapa 4: posição 500, potencial 500. Etapa 5: posição
    500, potencial zero, canceladas 500. Principal final R$ 25.016 e preço médio R$ 50,032.'
- action: Na etapa 5, altere resposta para rejeitada com 300/200.
  question: O pedido de cancelamento elimina o risco do restante?
  expected_insight: Não. Restam 500 ações potenciais, posição máxima 1.000, principal reservado R$ 25.050.
- action: Use primeiro fill 600 e adicional 400. Observe etapas 4 e 5.
  question: É possível cancelar 400 ações que já executaram?
  expected_insight: Não. Total executado 1.000, sem restante para cancelar em ambas as etapas; principal R$ 50.032
    e posição +1.000.
fallback:
  description: Padrão etapa 5, A=300, B=200, cancelamento confirmado. Negociadas 500 ações por R$ 25.016, média
    R$ 50,032 por ação. Outras 500 canceladas, potencial zero, posição confirmada +500. Antes da resposta na etapa
    4, mesma posição e obrigação, porém ainda 500 ações potencialmente executáveis; reserva R$ 25.050.
  default_inputs:
    stage: 5
    first_qty: 300
    race_qty: 200
    cancel_result: accept
  default_outputs:
    order_qty: 1000
    filled_first: 300
    filled_race: 200
    executed_qty: 500
    not_executed_qty: 500
    canceled_qty: 500
    potential_qty: 0
    confirmed_position: 500
    max_position: 500
    gross_principal: 25016
    has_fills: 1
    average_price: 50.032
    potential_principal: 0
    total_principal_ceiling: 25016
    last_fill_qty: 0
    status: canceled-remainder
  default_rows:
    columns:
    - stage
    - last_fill
    - cum
    - potential
    - canceled
    - principal_BRL
    - status
    rows:
    - - 0
      - 0
      - 0
      - 1000
      - 0
      - 0
      - sent-uncertain
    - - 1
      - 0
      - 0
      - 1000
      - 0
      - 0
      - new
    - - 2
      - 300
      - 300
      - 700
      - 0
      - 15000
      - partially-filled
    - - 3
      - 0
      - 300
      - 700
      - 0
      - 15000
      - cancel-pending
    - - 4
      - 200
      - 500
      - 500
      - 0
      - 25016
      - cancel-pending
    - - 5
      - 0
      - 500
      - 0
      - 500
      - 25016
      - canceled-remainder
  alternative_text: A ordem de 1.000 resulta em dois fills (300 e 200) e um cancelamento confirmado de 500. Até
    o último evento ainda havia quantidade potencial; somente os fills formam posição.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      stage: 5
      first_qty: 300
      race_qty: 200
      cancel_result: accept
    expected:
      executed_qty: 500
      potential_qty: 0
      canceled_qty: 500
      gross_principal: 25016
      average_price: 50.032
      status: canceled-remainder
    tolerance: 1.0e-06
  - name: sent
    inputs:
      stage: 0
      first_qty: 300
      race_qty: 200
      cancel_result: accept
    expected:
      executed_qty: 0
      potential_qty: 1000
      canceled_qty: 0
      gross_principal: 0
      has_fills: 0
      average_price: 0
      potential_principal: 50100
      status: sent-uncertain
    tolerance: 1.0e-06
  - name: accepted
    inputs:
      stage: 1
      first_qty: 300
      race_qty: 200
      cancel_result: accept
    expected:
      executed_qty: 0
      potential_qty: 1000
      has_fills: 0
      status: new
    tolerance: 1.0e-06
  - name: cancel_pending
    inputs:
      stage: 3
      first_qty: 300
      race_qty: 200
      cancel_result: accept
    expected:
      executed_qty: 300
      potential_qty: 700
      potential_principal: 35070
      gross_principal: 15000
      average_price: 50
      max_position: 1000
      status: cancel-pending
    tolerance: 1.0e-06
  - name: fill_crossing
    inputs:
      stage: 4
      first_qty: 300
      race_qty: 200
      cancel_result: accept
    expected:
      executed_qty: 500
      potential_qty: 500
      canceled_qty: 0
      potential_principal: 25050
      total_principal_ceiling: 50066
      last_fill_qty: 200
      status: cancel-pending
    tolerance: 1.0e-06
  - name: cancel_rejected
    inputs:
      stage: 5
      first_qty: 300
      race_qty: 200
      cancel_result: reject
    expected:
      executed_qty: 500
      potential_qty: 500
      canceled_qty: 0
      potential_principal: 25050
      max_position: 1000
      status: cancel-rejected-working
    tolerance: 1.0e-06
  - name: filled_before_reply
    inputs:
      stage: 4
      first_qty: 600
      race_qty: 400
      cancel_result: accept
    expected:
      executed_qty: 1000
      potential_qty: 0
      canceled_qty: 0
      gross_principal: 50032
      average_price: 50.032
      status: filled
    tolerance: 1.0e-06
  - name: full_cancel_no_effect
    inputs:
      stage: 5
      first_qty: 600
      race_qty: 400
      cancel_result: reject
    expected:
      executed_qty: 1000
      potential_qty: 0
      canceled_qty: 0
      gross_principal: 50032
      status: filled
    tolerance: 1.0e-06
  - name: no_race_fill
    inputs:
      stage: 5
      first_qty: 100
      race_qty: 0
      cancel_result: accept
    expected:
      executed_qty: 100
      canceled_qty: 900
      potential_qty: 0
      gross_principal: 5000
      average_price: 50
      status: canceled-remainder
    tolerance: 1.0e-06
  invariants:
  - executed_qty+potential_qty+canceled_qty=1000; todos não negativos. potential_qty>=0 e confirmed_position=executed_qty;
    max_position<=1000.
  - Enquanto stage<5, canceled_qty=0. Quando cancel_result=reject, canceled_qty=0. Se executado integral, residual
    e cancelado são zero independentemente de resposta.
  - Para qualquer cenário fixo, executed_qty não diminui ao avançar e max_position só diminui quando cancelamento
    do residual confirmado. Preço médio com fill está entre 50,00 e 50,08; jamais acima do limite; antes não há
    preço aplicável.
  - gross_principal+potential_principal<=50100, sem liquidar BRL ou ações. Nunca contabilizar solicitação, aceitação
    ou resposta de cancelamento como novo negócio.
  interactions:
  - Navegar pelos seis estados e voltar, confirmando que o histórico não acumula fills.
  - 'Mudar cancel_result com stage<5: nenhuma alteração nos negócios e reserva. Mudar stage=5 para resposta reject
    e conferir saldo.'
  - Testar quantidade máxima, race zero, reset e navegação por teclado; status e legenda não dependem só de cor.
```

A máquina de estados deste exemplo é propositalmente pequena. Protocolos como FIX representam separadamente a natureza de um evento e o estado de uma ordem, além de campos de execução acumulada, remanescente e preço médio. Os códigos, precedências e exceções dependem da especificação do protocolo e da venue; não basta reproduzir os nomes de estados de um desenho didático em um sistema de produção.

> **Quant Perspective —** Dados de mercado informam sobre oportunidades de negociação; relatórios privados informam o que ocorreu com nossas ordens e negócios. Ver um trade público no market data não prova que uma ordem da mesa executou. A posição deve refletir os próprios negócios válidos, e a reserva de risco deve considerar ordens ainda incertas.

## 5. Pós-trade: transformar execuções em compromissos administráveis

Depois da execução, ainda é preciso traduzir os eventos de mercado para as estruturas de operações, posições, risco, contabilidade e liquidação. Cada sistema responde a perguntas diferentes e pode representar a mesma operação com diferentes níveis de detalhe.

### Registro, alocação e confirmação

O registro do negócio (trade capture ou booking, conforme o processo) grava os termos econômicos necessários. Entre os dados importantes estão identificadores do instrumento, lado, quantidade, preço, moeda, instante e data de negociação, conta ou entidade, contraparte e data-valor. Os identificadores de ordem ligam a execução à instrução original; identificadores de negócio distinguem execuções efetivas.

Um gestor pode, por exemplo, executar 500 ações em uma ordem destinada a dois fundos, e depois alocar 300 ao fundo A e 200 ao fundo B, respeitando uma regra aplicável. A soma das quantidades alocadas deve reconciliar com os negócios. A alocação determina quem tem a exposição econômica; não cria uma nova compra de 500 ações. Tarifas e valores devem ser rateados conforme o modelo acordado.

Em uma negociação bilateral de balcão, a confirmação ajuda as partes a estabelecer que seus registros concordam sobre os termos contratados. Em um ambiente listado, procedimentos de **alocação, aceitação e registro** podem diferir de um fluxo bilateral de confirmações. Não confundir uma mensagem técnica de recebimento com o reconhecimento de todas as obrigações econômicas.

### O negócio pode continuar produzindo eventos

Um futuro pode passar por ajustes financeiros diários; uma opção pode expirar ou ser exercida; um título pode pagar juros; uma ação pode gerar dividendos; um repo tem uma operação de retorno. Um contrato pode ser modificado ou encerrado nos termos acordados. O livro de posições e obrigações precisa incorporar tais eventos, e não apenas o fill da origem.

Se uma execução tiver sido reportada incorretamente, a venue ou contraparte pode encaminhar, segundo as regras aplicáveis, uma correção ou anulação formal do negócio (*trade correction* ou *trade bust*). A correção deve substituir os efeitos econômicos da versão anterior, e a anulação deve revertê-los. Manter as versões e o vínculo causal facilita reconstruir o estado e auditá-lo.

## 6. Clearing, liquidação e custódia: o que realmente será entregue?

**Compensação (clearing)**, neste contexto, é a apuração e administração das obrigações geradas por operações. Pode envolver netting (compensação de direitos contra obrigações), cálculo de garantias e administração do risco de contraparte.

Em mercados com contraparte central (CCP, *central counterparty*), a CCP interpõe-se entre os participantes de operações aceitas para compensação, em conformidade com as regras do arranjo. Ela administra riscos e mecanismos de salvaguarda; não significa que o negócio esteja livre de qualquer risco. Existe também compensação sem CCP, e contratos bilaterais podem ser liquidados de outras formas.

**Liquidação (settlement)** é o cumprimento das obrigações mediante transferências de ativos e/ou dinheiro. Em operações com entrega de valores mobiliários, o mecanismo *delivery versus payment* (DvP) vincula a entrega final do ativo à transferência final dos recursos. É a ideia análoga ao PvP apresentado na aula anterior, agora aplicada à troca de ativo por dinheiro.

**Custódia e depósito centralizado** envolvem registros e serviços relativos à manutenção de ativos em contas. A posição que uma mesa negocia economicamente não é necessariamente igual ao saldo já liquidado ou ao saldo efetivamente livre para uso: podem existir entregas pendentes, bloqueios, garantias e empréstimos. Uma mesma organização pode oferecer diferentes funções de infraestrutura, mas elas não se confundem.

### Exemplo resolvido — Compensar obrigações antes de liquidar

Uma mesa dispõe de 1.000 ações já liquidadas e R$ 10.000 em caixa. No mesmo dia, faz dois negócios sobre o mesmo ativo, mesma conta, moeda e data de liquidação:

| Negócio | Ativos a receber | Ativos a entregar | BRL a pagar | BRL a receber |
|---|---:|---:|---:|---:|
| Compra 600 × R$ 50 | 600 | 0 | R$ 30.000 | R$ 0 |
| Venda 400 × R$ 51 | 0 | 400 | R$ 0 | R$ 20.400 |
| **Obrigações líquidas** | **200** | **0** | **R$ 9.600** | **R$ 0** |

A posição econômica após a execução é +1.200 ações: 1.000 anteriores mais 200 novas líquidas. As 1.000 ações já liquidadas não se tornam 1.200 movimentações de custódia só porque o sistema de trading registrou os novos fills.

Se o arranjo admitir a compensação líquida dessas obrigações, na data de liquidação a instituição paga R$ 9.600 e recebe 200 ações. Seu saldo liquidado passa a 1.200 ações e o caixa remanescente a R$ 400 (ignorando outros fluxos). Caso liquide negócio a negócio e tenha que pagar integralmente a compra antes de receber a venda, precisará dispor de R$ 30.000 naquele momento — ou R$ 20.000 a mais do que seu caixa inicial. Depois de ambas as liquidações e do eventual repagamento da ponte financeira, o fluxo de principal líquido é o mesmo, antes de custos de financiamento.

```aqf-widget
schema_version: '1.0'
id: gross-versus-net-settlement
type: financial-simulator
title: Quanto caixa preciso para liquidar os negócios?
learning_objective: Comparar obrigações brutas e líquidas, posição econômica e saldo liquidado, medindo a necessidade
  de caixa sob duas hipóteses de liquidação.
instruction: Altere as quantidades comprada e vendida e o caixa inicial. Compare os fluxos brutos de uma compra
  liquidada primeiro com os fluxos líquidos de obrigações elegíveis a netting.
data:
  kind: hypothetical
  initial_settled_shares: 1000
  buy_price_BRL: 50
  sell_price_BRL: 51
assumptions:
- Uma instituição, uma conta, um ativo spot, mesma moeda BRL e mesma data-valor para as duas obrigações; arranjo
  hipotético admite netting de ambos. A venda é de até 1.000 ações disponíveis inicialmente; não há empréstimo de
  ativos. Sem outras ordens, custos, impostos, margens, juros ou mudanças de preço.
- 'Ponto de partida: 1.000 ações já liquidadas e dinheiro initial_cash. Negócios são firmes e não liquidados durante
  o dia de negociação. Posição econômica é calculada pelos fills mais saldo inicial; saldo atual liquidado continua
  1.000 até a entrega.'
- 'Cenário bruto: compra liquida contra pagamento antes de receber o financeiro da venda. Cenário líquido: ambas
  obrigações são compensadas antes da liquidação. Ambos têm o mesmo fluxo principal líquido após liquidação completa,
  se os recursos necessários estiverem disponíveis.'
- Funding gap é necessidade adicional no momento de maior desembolso no cenário (max de zero e desembolso necessário
  menos caixa inicial), não dívida final, custo, margem nem promessa de crédito. Se caixa insuficiente, liquidar
  exige obter recursos; saldo hipotético negativo após fluxos de principal é déficit residual, não caixa disponível
  negativo real.
inputs:
- id: buy_qty
  label: Quantidade comprada a R$ 50
  type: slider
  unit: ações
  min: 200
  max: 1000
  step: 200
  default: 600
- id: sell_qty
  label: Quantidade vendida a R$ 51
  type: slider
  unit: ações
  min: 0
  max: 1000
  step: 200
  default: 400
- id: initial_cash
  label: Caixa BRL disponível antes da liquidação
  type: slider
  unit: BRL
  min: 0
  max: 50000
  step: 5000
  default: 10000
model:
  definitions:
  - symbol: buy_qty
    unit: ações
    meaning: Quantidade de compra
  - symbol: sell_qty
    unit: ações
    meaning: Quantidade de venda, magnitude
  - symbol: initial_cash
    unit: BRL
    meaning: Saldo de caixa antes da liquidação
  - symbol: base_shares
    unit: ações
    meaning: Saldo liquidado inicial
  - symbol: buy_price
    unit: BRL/ação
    meaning: Preço da compra
  - symbol: sell_price
    unit: BRL/ação
    meaning: Preço da venda
  - symbol: gross_pay
    unit: BRL
    meaning: Obrigação bruta a pagar
  - symbol: gross_receive
    unit: BRL
    meaning: Direito bruto a receber
  - symbol: gross_cash_volume
    unit: BRL
    meaning: Soma dos valores financeiros brutos
  - symbol: net_shares
    unit: ações
    meaning: Quantidade líquida a receber (sinal positivo) ou entregar (sinal negativo)
  - symbol: net_cash
    unit: BRL
    meaning: Valor líquido a receber (positivo) ou pagar (negativo)
  - symbol: net_delivery
    unit: ações
    meaning: Magnitude de ativo a entregar após netting
  - symbol: net_receipt
    unit: ações
    meaning: Magnitude de ativo a receber após netting
  - symbol: net_pay
    unit: BRL
    meaning: Magnitude de valor financeiro a pagar após netting
  - symbol: net_receive
    unit: BRL
    meaning: Magnitude de valor financeiro a receber após netting
  - symbol: net_cash_volume
    unit: BRL
    meaning: Magnitude do financeiro líquido
  - symbol: cash_volume_reduction
    unit: BRL
    meaning: Diferença de volumes financeiros bruto e líquido
  - symbol: economic_position
    unit: ações
    meaning: Posição econômica após trades
  - symbol: current_settled_shares
    unit: ações
    meaning: Saldo liquidado antes da data de entrega
  - symbol: final_settled_shares
    unit: ações
    meaning: Saldo após liquidação completa, se cumprida
  - symbol: gross_gap
    unit: BRL
    meaning: 'Funding adicional: pagar a compra antes da venda'
  - symbol: net_gap
    unit: BRL
    meaning: 'Funding adicional: liquidar o financeiro líquido'
  - symbol: gap_reduction
    unit: BRL
    meaning: Redução de necessidade adicional sob cenário netting
  - symbol: end_cash_before_funding
    unit: BRL
    meaning: Saldo teórico após ambos fluxos de principal sem captação externa; se negativo, déficit residual
  - symbol: residual_deficit
    unit: BRL
    meaning: Déficit residual em BRL após fluxo líquido, se houver
  expressions:
  - target: base_shares
    formula: '1000'
  - target: buy_price
    formula: '50'
  - target: sell_price
    formula: '51'
  - target: gross_pay
    formula: buy_qty*buy_price
  - target: gross_receive
    formula: sell_qty*sell_price
  - target: gross_cash_volume
    formula: gross_pay+gross_receive
  - target: net_shares
    formula: buy_qty-sell_qty
  - target: net_cash
    formula: gross_receive-gross_pay
  - target: net_delivery
    formula: max(0,-net_shares)
  - target: net_receipt
    formula: max(0,net_shares)
  - target: net_pay
    formula: max(0,-net_cash)
  - target: net_receive
    formula: max(0,net_cash)
  - target: net_cash_volume
    formula: net_pay+net_receive
  - target: cash_volume_reduction
    formula: gross_cash_volume-net_cash_volume
  - target: economic_position
    formula: base_shares+net_shares
  - target: current_settled_shares
    formula: base_shares
  - target: final_settled_shares
    formula: economic_position
  - target: gross_gap
    formula: max(0,gross_pay-initial_cash)
  - target: net_gap
    formula: max(0,net_pay-initial_cash)
  - target: gap_reduction
    formula: gross_gap-net_gap
  - target: end_cash_before_funding
    formula: initial_cash+net_cash
  - target: residual_deficit
    formula: max(0,-end_cash_before_funding)
visualization:
  kind: settlement-obligation-comparison
  layout: 'Painel de posições e obrigações: tabela com duas linhas de negócio (compra/venda) e colunas direção,
    quantidade de ativo a receber/entregar e BRL a pagar/receber, depois linha de líquido exibindo quatro magnitudes
    net_receipt, net_delivery, net_pay, net_receive. Se net_shares=0 e net_cash!=0, mostrar nenhuma entrega líquida
    de ativo mas fluxo financeiro residual. Não pressupor que sinais de ativo e de BRL sejam sempre opostos após
    netting. Painel comparativo lado a lado: cenário bruto pagador primeiro e cenário líquido. Gráfico de barras
    horizontais magnitudes com eixo BRL fixo 0..51000: bruto gross_pay e gross_receive; líquido net_pay e net_receive.
    Duas séries ou barras identificadas por rótulo de pagar/receber. Uma linha de comparação separada para gross_gap
    e net_gap, eixo BRL fixo 0..50000, mais cartão gap_reduction. Informar saldo inicial; não chamar diferença de
    volumes financeiros de economia de funding. Mini tabela cronológica em ações: antes dos trades posição 1000,
    liquidado 1000; após trades posição economic_position, liquidado 1000; após liquidação completa posição e saldo
    final iguais a final_settled_shares, rotular cenário pressupõe recursos e entrega. Mostrar end_cash_before_funding
    apenas como saldo teórico; se negativo, destacar déficit residual magnitude e escrever que exige financiamento
    adicional. BRL e ações em painéis/eixos distintos; mobile empilhar e rótulos legíveis sem hover.'
outputs:
- id: gross-pay
  variable: gross_pay
  label: BRL a pagar no bruto
  unit: BRL
  decimals: 2
- id: gross-receive
  variable: gross_receive
  label: BRL a receber no bruto
  unit: BRL
  decimals: 2
- id: net-shares
  variable: net_shares
  label: Ações líquidas a receber (+) ou entregar (−)
  unit: ações
  decimals: 0
- id: net-cash
  variable: net_cash
  label: Financeiro líquido a receber (+) ou pagar (−)
  unit: BRL
  decimals: 2
- id: economic-position
  variable: economic_position
  label: Posição econômica após negócios
  unit: ações
  decimals: 0
- id: current-settled-shares
  variable: current_settled_shares
  label: Saldo liquidado antes da entrega
  unit: ações
  decimals: 0
- id: final-settled-shares
  variable: final_settled_shares
  label: Saldo após liquidação completa (condicional)
  unit: ações
  decimals: 0
- id: gross-gap
  variable: gross_gap
  label: Necessidade adicional BRL no bruto
  unit: BRL
  decimals: 2
- id: net-gap
  variable: net_gap
  label: Necessidade adicional BRL no líquido
  unit: BRL
  decimals: 2
- id: gap-reduction
  variable: gap_reduction
  label: Redução do pico de funding no modelo
  unit: BRL
  decimals: 2
- id: end-cash-before-funding
  variable: end_cash_before_funding
  label: Saldo teórico de BRL após fluxos (sem financiamento)
  unit: BRL
  decimals: 2
- id: residual-deficit
  variable: residual_deficit
  label: Déficit residual a cobrir
  unit: BRL
  decimals: 2
behavior:
  update: Atualizar ambos cenários juntos, sem executar ordens nem captações reais. Não usar volume de caixa bruto
    como necessidade de funding; cenário bruto respeita explicitamente compra antes da venda. Exibir direitos e
    obrigações com direção e magnitudes; net_receipt/net_delivery e net_pay/net_receive não negativos. Sentidos
    líquidos podem ser independentes quando preços diferem. Se não há venda, comparar cenários idênticos; quando
    gross_gap ou net_gap = 0, não desenhar barra com extensão fictícia. Se residual_deficit>0, não representar liquidação
    real sem obtenção de recursos. Sem arredondar intermediários; restabelecer defaults no reset.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Use compra 600, venda 400, caixa R$ 10.000.
  question: Por que o funding adicional é diferente apesar de ambos os trades serem os mesmos?
  expected_insight: Bruto precisa pagar R$ 30.000 antes de receber R$ 20.400, déficit R$ 20.000; líquido paga R$
    9.600, sem déficit. Posição econômica +1.200, saldo liquidado ainda 1.000 até entrega.
- action: Use compra 600 e venda 600, caixa zero.
  question: Quantidade líquida zero significa financeiro líquido zero?
  expected_insight: Não. Recebe R$ 600 líquidos pela diferença de preço. Sem netting e com compra primeiro, precisa
    de R$ 30.000 antes de receber venda.
- action: Use compra 1.000 e venda zero, caixa R$ 10.000.
  question: Netting elimina a necessidade de funding?
  expected_insight: Não há obrigação oposta para compensar. Ambos precisam de R$ 40.000 adicionais; déficit residual
    igual.
fallback:
  description: 'Padrão: compra 600 por R$ 30.000 e venda 400 por R$ 20.400. Posição econômica 1.200 ações; saldo
    liquidado antes da entrega 1.000. Obrigações líquidas: receber 200 ações e pagar R$ 9.600. Com R$ 10.000 iniciais,
    precisa R$ 20.000 de funding adicional no cenário bruto compra primeiro, zero no líquido. Após liquidação completa,
    posição e saldo 1.200, caixa teórico R$ 400 antes de outros custos.'
  default_inputs:
    buy_qty: 600
    sell_qty: 400
    initial_cash: 10000
  default_outputs:
    gross_pay: 30000
    gross_receive: 20400
    gross_cash_volume: 50400
    net_shares: 200
    net_cash: -9600
    net_delivery: 0
    net_receipt: 200
    net_pay: 9600
    net_receive: 0
    net_cash_volume: 9600
    cash_volume_reduction: 40800
    economic_position: 1200
    current_settled_shares: 1000
    final_settled_shares: 1200
    gross_gap: 20000
    net_gap: 0
    gap_reduction: 20000
    end_cash_before_funding: 400
    residual_deficit: 0
  alternative_text: A compensação reduz os pagamentos brutos ao valor líquido devido e reduz o pico de necessidade
    de recursos na sequência de caixa simulada. A posição negociada é diferente do saldo liquidado até o dia de
    entrega.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      buy_qty: 600
      sell_qty: 400
      initial_cash: 10000
    expected:
      gross_pay: 30000
      gross_receive: 20400
      net_shares: 200
      net_cash: -9600
      economic_position: 1200
      gross_gap: 20000
      net_gap: 0
      end_cash_before_funding: 400
    tolerance: 1.0e-06
  - name: flat_new_trades
    inputs:
      buy_qty: 600
      sell_qty: 600
      initial_cash: 0
    expected:
      net_shares: 0
      net_cash: 600
      net_receive: 600
      net_pay: 0
      gross_gap: 30000
      net_gap: 0
      economic_position: 1000
      end_cash_before_funding: 600
    tolerance: 1.0e-06
  - name: no_offset
    inputs:
      buy_qty: 1000
      sell_qty: 0
      initial_cash: 10000
    expected:
      net_shares: 1000
      net_cash: -50000
      gross_gap: 40000
      net_gap: 40000
      gap_reduction: 0
      end_cash_before_funding: -40000
      residual_deficit: 40000
    tolerance: 1.0e-06
  - name: net_sale
    inputs:
      buy_qty: 200
      sell_qty: 1000
      initial_cash: 0
    expected:
      gross_pay: 10000
      gross_receive: 51000
      net_shares: -800
      net_delivery: 800
      net_cash: 41000
      net_receive: 41000
      economic_position: 200
      gross_gap: 10000
      net_gap: 0
    tolerance: 1.0e-06
  - name: no_gap
    inputs:
      buy_qty: 1000
      sell_qty: 1000
      initial_cash: 50000
    expected:
      gross_pay: 50000
      gross_receive: 51000
      net_shares: 0
      net_cash: 1000
      gross_gap: 0
      net_gap: 0
      gap_reduction: 0
      end_cash_before_funding: 51000
    tolerance: 1.0e-06
  - name: net_partial_gap
    inputs:
      buy_qty: 1000
      sell_qty: 400
      initial_cash: 10000
    expected:
      net_cash: -29600
      net_pay: 29600
      gross_gap: 40000
      net_gap: 19600
      gap_reduction: 20400
      residual_deficit: 19600
    tolerance: 1.0e-06
  invariants:
  - net_receipt-net_delivery=net_shares; net_receive-net_pay=net_cash. Na liquidação completa os mesmos fluxos líquidos
    decorrem de ambos os cenários e final_settled_shares=economic_position.
  - gross_gap>=net_gap>=0; gap_reduction>=0; end_cash_before_funding=initial_cash+net_cash e residual_deficit=net_gap.
  - gross_cash_volume>=net_cash_volume>=0; cash_volume_reduction é redução de montante movimentado, não redução
    direta de pico de funding. Todas magnitudes de pagar/receber <=51000; funding gaps <=50000.
  - current_settled_shares=1000 para qualquer cenário antes da liquidação. Venda <=1000, saldo econômico final não
    negativo. Sem venda gross_gap=net_gap.
  interactions:
  - Testar compra=venda, venda zero, venda maior que compra e caixa zero; verificar sinais líquidos não assumidos.
  - Aumentar initial_cash muda gaps e saldo, não obrigações nem posição.
  - Com déficit residual, indicar recursos necessários; reset restaura 600/400/10000.
```

Não é válido compensar automaticamente quaisquer posições do portfólio. A elegibilidade depende de instrumento, moeda, entidade, conta, contraparte ou arranjo, data e regras de netting. Dois trades de compra e venda em datas de liquidação distintas podem deixar obrigações brutas relevantes mesmo quando a posição econômica líquida é zero.

A data de negociação costuma ser chamada de D ou T; uma indicação de D+n / T+n define o prazo conforme a convenção do produto, frequentemente em dias úteis. A aula não assume um ciclo de liquidação universal. A disponibilidade de recursos pode depender ainda de cutoffs, feriados, instruções corretas e situação operacional de participantes.

### E quando a liquidação não ocorre no prazo?

Uma venda pode estar devidamente executada, mas a entrega dos títulos falhar porque o vendedor não os possui disponíveis na conta requerida. Uma compra pode estar pendente pela insuficiência de caixa. Uma instrução pode estar incorreta ou chegar tarde ao sistema responsável.

Um *settlement fail* não implica que o negócio original deixou automaticamente de existir; podem permanecer obrigações e exposições, além de procedimentos e custos previstos nas regras aplicáveis. A tesouraria deve monitorar os fluxos previstos e os já liquidados e organizar recursos antes dos prazos. O risco monitora a exposição existente; as áreas de operação tratam a pendência.

## 7. Reconciliação: como saber se o sistema representa a realidade?

Até aqui, admitimos que todos os eventos foram recebidos e processados corretamente. Em sistemas reais, mensagens podem atrasar, repetir-se, chegar fora de ordem ou ficar ausentes; registros podem ter diferenças de unidade, data, conta ou preço.

A **reconciliação** compara registros que deveriam representar o mesmo fenômeno. Um resultado divergente — um *break* — precisa ser identificado, explicado e tratado. A comparação pode ocorrer intradiariamente, no fechamento ou em outras janelas, dependendo das fontes e da necessidade de controle.

| Comparação | Pergunta |
|---|---|
| OMS e registros de execução da venue | Os negócios e estados de ordem estão completos? |
| Negócios e livro de posições | Cada execução válida foi contabilizada uma única vez na posição e no P&L? |
| Registros internos e contraparte/câmara | Termos, alocações e obrigações concordam? |
| Obrigações e extratos de liquidação/custódia | Os pagamentos e entregas efetivamente ocorreram? |

Uma venue pode oferecer **drop copy**, um canal separado que fornece cópias dos eventos de negociação para monitoramento e controle. Um serviço desse tipo pode ajudar a detectar lacunas no fluxo do OMS e verificar posições. Ele deve ser interpretado conforme a cobertura, identificadores e mecanismos de recuperação oferecidos. Não é necessariamente uma fonte independente do motor de negociação e não substitui extratos de custódia ou confirmações financeiras.

### Laboratório — Um sistema zerado que na verdade está comprado

Considere esta sequência de três negócios numa conta iniciada sem posição, antes de qualquer liquidação. O último negócio foi formalmente corrigido de venda de 400 para venda de 350 ações, mantendo o preço. Para este exemplo, supomos que o registro externo da venue foi validado e é completo para as execuções em discussão.

| Negócio válido | Lado e quantidade | Preço | Fluxo de principal contratado |
|---|---:|---:|---:|
| A (v1) | +300 | R$ 50,00 | −R$ 15.000 |
| B (v1) | +200 | R$ 50,10 | −R$ 10.020 |
| C (v2, substitui v1) | −350 | R$ 50,40 | +R$ 17.640 |
| **Total** | **+150** | — | **−R$ 7.380** |

Ao preço de marcação de R$ 50,50, o P&L econômico bruto desde posição inicial zero é:

$$P=\underbrace{-7.380}_{\text{fluxo contratado}}+\underbrace{150\times50{,}50}_{\text{valor da posição}}=\text{R\$ }195.$$

O fluxo é a soma dos principais contratados (recebimentos positivos e pagamentos negativos), não a afirmação de que o dinheiro já foi liquidado. Assumimos mesma moeda, preço de marca comum e desprezamos taxas, financiamento e desconto.

Agora suponha três falhas simultâneas em um sistema local: o negócio A não foi registrado; B foi aplicado duas vezes; e a correção de C não foi aplicada. Ele enxerga duas compras de 200 ações e uma venda de 400, em posição zero, com fluxo contratado de +R$ 120. O P&L mostrado passa a R$ 120, embora a posição correta seja +150 e o resultado correto R$ 195.

```aqf-widget
schema_version: '1.0'
id: trade-reconciliation-breaks
type: financial-simulator
title: Uma posição incorreta pode parecer zerada?
learning_objective: Diagnosticar efeitos de lacunas, duplicatas e versões desatualizadas, reconciliando negócios,
  P&L e fluxo financeiro contratado por identificador.
instruction: Ative ou desative falhas no registro local, altere a marcação comum e compare com o registro externo
  validado. Alterne entre o processamento incorreto e a reconstrução reconciliada.
data:
  kind: hypothetical
  trades:
  - trade_id: A
    version: v1
    side: buy
    signed_qty: 300
    price_BRL: 50.0
  - trade_id: B
    version: v1
    side: buy
    signed_qty: 200
    price_BRL: 50.1
  - trade_id: C
    version: v1
    side: sell
    signed_qty: -400
    price_BRL: 50.4
    status: superseded
  - trade_id: C
    version: v2
    side: sell
    signed_qty: -350
    price_BRL: 50.4
    supersedes: C/v1
    status: valid
  initial_position: 0
  initial_contracted_flow_BRL: 0
assumptions:
- Três negócios lógicos A, B, C na mesma conta, moeda, instrumento e data-valor. Registro de referência externo
  completo, verificado e autoritativo apenas para o conjunto de negócios do laboratório. C/v2 substitui integralmente
  C/v1 (não constitui outra venda); outras versões válidas A/v1 e B/v1.
- 'Falhas locais independentes: A ausente (0 aplicação); B duplicado (2 aplicações idênticas de B/v1 em vez de 1);
  C desatualizado (aplicado C/v1 em vez de C/v2). O cenário simula software incorreto, não comportamento recomendado.
  Nenhum negócio é inventado ou reenviado à venue.'
- Vista raw = projeção local com falhas selecionadas; vista repaired = reconstrução didática a partir do registro
  verificado, sem alterar os eventos originais, após recuperar A, deduplicar B por identidade e substituir C/v1
  por C/v2 com referência à correção. Em produção, investigar cada break, validar escopo/datas e fazer ajustes auditáveis;
  não sobrescrever indiscriminadamente uma posição.
- 'Sinais: compras positivas em ações e negativas no fluxo contratado; vendas inversas. P&L bruto com posição inicial
  e fluxo zero = soma dos principais assinados + posição líquida × marca comum. Não há tarifas, juros, custo de
  carrego, desconto ou liquidação dentro do horizonte. Fluxo contratado não é caixa liquidado. Marcação é hipotética,
  não preço executável.'
inputs:
- id: a_delivery
  label: Aplicação do negócio A
  type: select
  unit: estado
  options:
  - id: present
    label: Registrado uma vez
  - id: missing
    label: Registro ausente
  default: missing
- id: b_delivery
  label: Aplicação do negócio B
  type: select
  unit: estado
  options:
  - id: once
    label: Registrado uma vez
  - id: duplicate
    label: Registrado duas vezes
  default: duplicate
- id: c_version
  label: Versão do negócio C no sistema local
  type: select
  unit: versão
  options:
  - id: current
    label: C/v2 (venda corrigida de 350)
  - id: stale
    label: C/v1 (venda original de 400)
  default: stale
- id: phase
  label: Vista do estado local
  type: select
  unit: vista
  options:
  - id: raw
    label: Antes da reconciliação — projeção incorreta
  - id: repaired
    label: Após reconstrução reconciliada
  default: raw
- id: mark_price
  label: Preço de marcação comum
  type: slider
  unit: BRL/ação
  min: 48
  max: 53
  step: 0.5
  default: 50.5
model:
  definitions:
  - symbol: a_delivery
    unit: estado
    meaning: Falha de aplicação de A
  - symbol: b_delivery
    unit: estado
    meaning: Falha de aplicação de B
  - symbol: c_version
    unit: versão
    meaning: Correção de C aplicada ou ausente
  - symbol: phase
    unit: vista
    meaning: Projeção local escolhida
  - symbol: mark_price
    unit: BRL/ação
    meaning: Preço comum para ambas as projeções
  - symbol: a_count_raw
    unit: aplicações
    meaning: Quantidade de aplicações de A na projeção bruta
  - symbol: b_count_raw
    unit: aplicações
    meaning: Quantidade de aplicações de B na projeção bruta
  - symbol: a_qty_raw
    unit: ações
    meaning: Quantidade bruta A com sinal
  - symbol: b_qty_raw
    unit: ações
    meaning: Quantidade bruta B com sinal
  - symbol: c_qty_raw
    unit: ações
    meaning: Quantidade aplicada em C com sinal
  - symbol: a_qty_local
    unit: ações
    meaning: Quantidade de A na vista local selecionada
  - symbol: b_qty_local
    unit: ações
    meaning: Quantidade de B na vista selecionada
  - symbol: c_qty_local
    unit: ações
    meaning: Quantidade de C na vista selecionada
  - symbol: a_count_local
    unit: aplicações
    meaning: Aplicações de A na vista local
  - symbol: b_count_local
    unit: aplicações
    meaning: Aplicações de B na vista local
  - symbol: c_local_version
    unit: texto
    meaning: Versão C na vista local
  - symbol: raw_record_count
    unit: aplicações
    meaning: Registros aplicados localmente antes de corrigir, incluindo repetição
  - symbol: local_record_count
    unit: aplicações
    meaning: Número de registros aplicados na vista selecionada
  - symbol: reference_qty
    unit: ações
    meaning: Posição líquida externa validada
  - symbol: reference_cashflow
    unit: BRL
    meaning: Fluxo de principal contratado externo validado
  - symbol: reference_pnl
    unit: BRL
    meaning: P&L econômico referencial
  - symbol: raw_qty
    unit: ações
    meaning: Posição bruta local incorreta antes de tratar
  - symbol: raw_cashflow
    unit: BRL
    meaning: Fluxo bruto local antes de tratar
  - symbol: raw_pnl
    unit: BRL
    meaning: P&L bruto local antes de tratar
  - symbol: local_qty
    unit: ações
    meaning: Posição econômica na vista selecionada
  - symbol: local_cashflow
    unit: BRL
    meaning: Fluxo contratado na vista selecionada
  - symbol: local_pnl
    unit: BRL
    meaning: P&L na vista selecionada
  - symbol: a_break
    unit: indicador 0/1
    meaning: A difere em número de aplicações na vista escolhida
  - symbol: b_break
    unit: indicador 0/1
    meaning: B difere em número de aplicações na vista escolhida
  - symbol: c_break
    unit: indicador 0/1
    meaning: C tem versão divergente na vista escolhida
  - symbol: raw_breaks
    unit: negócios
    meaning: Quantidade de IDs divergentes antes de reconstruir
  - symbol: break_count
    unit: negócios
    meaning: Quantidade de IDs divergentes na vista escolhida
  - symbol: qty_diff
    unit: ações
    meaning: Local menos referência, diferença de posição
  - symbol: cashflow_diff
    unit: BRL
    meaning: Local menos referência, diferença de fluxo contratado
  - symbol: pnl_diff
    unit: BRL
    meaning: Local menos referência, diferença de resultado econômico
  expressions:
  - target: a_count_raw
    formula: 0 if a_delivery == 'missing' else 1
  - target: b_count_raw
    formula: 2 if b_delivery == 'duplicate' else 1
  - target: a_qty_raw
    formula: 300*a_count_raw
  - target: b_qty_raw
    formula: 200*b_count_raw
  - target: c_qty_raw
    formula: -400 if c_version == 'stale' else -350
  - target: raw_record_count
    formula: a_count_raw+b_count_raw+1
  - target: a_qty_local
    formula: a_qty_raw if phase == 'raw' else 300
  - target: b_qty_local
    formula: b_qty_raw if phase == 'raw' else 200
  - target: c_qty_local
    formula: c_qty_raw if phase == 'raw' else -350
  - target: a_count_local
    formula: a_count_raw if phase == 'raw' else 1
  - target: b_count_local
    formula: b_count_raw if phase == 'raw' else 1
  - target: c_local_version
    formula: '''v1'' if phase == ''raw'' and c_version == ''stale'' else ''v2'''
  - target: local_record_count
    formula: a_count_local+b_count_local+1
  - target: reference_qty
    formula: 300+200-350
  - target: reference_cashflow
    formula: -(300*50+200*50.10-350*50.40)
  - target: reference_pnl
    formula: reference_cashflow+reference_qty*mark_price
  - target: raw_qty
    formula: a_qty_raw+b_qty_raw+c_qty_raw
  - target: raw_cashflow
    formula: -(a_qty_raw*50+b_qty_raw*50.10+c_qty_raw*50.40)
  - target: raw_pnl
    formula: raw_cashflow+raw_qty*mark_price
  - target: local_qty
    formula: a_qty_local+b_qty_local+c_qty_local
  - target: local_cashflow
    formula: -(a_qty_local*50+b_qty_local*50.10+c_qty_local*50.40)
  - target: local_pnl
    formula: local_cashflow+local_qty*mark_price
  - target: a_break
    formula: 1 if a_count_local != 1 else 0
  - target: b_break
    formula: 1 if b_count_local != 1 else 0
  - target: c_break
    formula: 1 if c_local_version != 'v2' else 0
  - target: raw_breaks
    formula: (1 if a_delivery == 'missing' else 0)+(1 if b_delivery == 'duplicate' else 0)+(1 if c_version == 'stale'
      else 0)
  - target: break_count
    formula: a_break+b_break+c_break
  - target: qty_diff
    formula: local_qty-reference_qty
  - target: cashflow_diff
    formula: local_cashflow-reference_cashflow
  - target: pnl_diff
    formula: local_pnl-reference_pnl
visualization:
  kind: trade-break-reconciliation
  layout: 'Tabela principal por ID lógico A/B/C; colunas referência validada (versão, número de aplicações 1, quantidade
    assinada, preço, fluxo contratado = -quantidade*preço), estado local da vista selecionada (versão, aplicações,
    quantidade, preço e fluxo), diferença de quantidade e estado do break (ausente, duplicado, versão anterior,
    conciliado). A ausente: quantidade zero, aplicações 0, versão/preço locais não aplicáveis; não renderizar uma
    compra de zero ao preço fictício. B duplicado: informar duas aplicações do MESMO B/v1, não dois IDs legítimos;
    qtd 400 agregada, preço 50,10 ambos. C/v1 e C/v2 são uma venda, manter referência visível e realçar versão obsoleta
    quando aplicável; em vista repaired indicar ações hipotéticas tomadas para recuperar/dedup/substituir, e número
    raw_breaks original continua disponível. Comparação local e referência por métricas: posição em ações gráfico
    horizontal divergente com zero e eixo fixo −250 a +400; P&L em BRL eixo fixo −1100 a +1200, duas barras ou marcadores
    com sinal e legenda; fluxo contratado em BRL somente tabela/cartões com sinais. Mostrar qty_diff, cashflow_diff
    e pnl_diff em cartões, rótulo local−referência, break_count de IDs (não número de mensagens). Mostrar local_record_count
    e referência 3, não usar contagem de registros agregada como garantia. Painel secundário opcional mini comparação
    de raw_pnl e referência preservando estado raw original ao selecionar repaired; se coincidem rotular as duas
    séries. Eixos separados para moedas e ações. Ao alterar mark_price, atualizar P&L de ambos e diferenças, sem
    alterar quantidade ou fluxo/breaks. No mobile empilhar e disponibilizar tabela legível sem hover.'
outputs:
- id: reference-qty
  variable: reference_qty
  label: Posição de referência validada
  unit: ações
  decimals: 0
- id: local-qty
  variable: local_qty
  label: Posição local (vista escolhida)
  unit: ações
  decimals: 0
- id: qty-diff
  variable: qty_diff
  label: Diferença de posição local − referência
  unit: ações
  decimals: 0
- id: reference-cashflow
  variable: reference_cashflow
  label: Fluxo de principal referência
  unit: BRL
  decimals: 2
- id: local-cashflow
  variable: local_cashflow
  label: Fluxo de principal local
  unit: BRL
  decimals: 2
- id: cashflow-diff
  variable: cashflow_diff
  label: Diferença financeira local − referência
  unit: BRL
  decimals: 2
- id: reference-pnl
  variable: reference_pnl
  label: P&L referência
  unit: BRL
  decimals: 2
- id: local-pnl
  variable: local_pnl
  label: P&L local
  unit: BRL
  decimals: 2
- id: pnl-diff
  variable: pnl_diff
  label: Diferença de P&L local − referência
  unit: BRL
  decimals: 2
- id: local-record-count
  variable: local_record_count
  label: Aplicações de registro locais
  unit: aplicações
  decimals: 0
- id: raw-breaks
  variable: raw_breaks
  label: IDs divergentes antes de tratar
  unit: negócios
  decimals: 0
- id: break-count
  variable: break_count
  label: IDs divergentes na vista atual
  unit: negócios
  decimals: 0
behavior:
  update: 'Recalcular projeções de forma pura para cada alteração de falhas, fase ou marcação. phase=repaired deriva
    estado de negócios validados a partir da mesma entrada e preserva a projeção raw para comparação; não somar
    correção ao trade original. Alternar fases repetidamente deve ser idempotente: nenhuma ordem, negócio, financiamento
    ou modificação real é enviada. Na tabela, calcular cada diferença por negócio comparando quantidades, versões
    e número de aplicações; raw e repaired não alteram o registro externo. Sem exceção, preço de marca é idêntico
    entre referências e projeções; exibir precisão de exibição sem arredondar durante cálculo. Zero de P&L ou posições
    não prova reconciliação: manter break_count e detalhes.'
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: 'Padrão: A ausente, B duplicado, C desatualizado, marca R$ 50,50.'
  question: Por que o sistema local apresenta posição zero apesar dos negócios?
  expected_insight: A foi omitido, B duplicado compra +400 e C antigo vende −400. Local tem três aplicações como
    o externo, mas três IDs divergentes. P&L local 120; referência posição 150, fluxo −7380, P&L 195.
- action: Mantenha as falhas e alterne para fase reconciliada.
  question: Como o estado econômico é corrigido?
  expected_insight: A é recuperado, B deduplicado e C/v1 substituído por C/v2; posição 150 e fluxo −7380. A diferença
    em P&L fica zero; voltar à vista raw não cria novos eventos.
- action: Marque A presente, B uma vez, C/v1 desatualizado; vista raw. Mude a marca de R$ 50,50 para R$ 48,00.
  question: Por que a divergência de P&L muda sem novo negócio?
  expected_insight: 'Erro de posição −50 permanece. Fluxo local é R$ 2520 maior (venda de 50 ações extras a 50,40).
    Diferença P&L = 2520 − 50×marca: −R$ 5 a 50,50 e +R$ 120 a 48,00.'
- action: Com as três falhas padrão, mude a marca para R$ 50,00.
  question: Se o P&L passar a coincidir, os negócios estão conciliados?
  expected_insight: Não. Os dois P&Ls são R$ 120 nessa marca, mas posição difere em −150 e fluxo em +R$ 7500; três
    breaks permanecem. Coincidência de totais não comprova integridade.
fallback:
  description: 'Padrão: referência A +300, B +200, C/v2 −350; posição +150, fluxo −R$ 7380, P&L R$ 195 à marca 50,50.
    Local A ausente, B aplicado duas vezes +400, C/v1 −400; posição zero, fluxo +R$ 120 e P&L R$ 120. Três aplicações
    em ambos mas três IDs divergentes. Diferenças local−referência: posição −150, fluxo +R$ 7500, P&L −R$ 75. Após
    reconstrução por ID/versão, os três indicadores de divergência são zero.'
  default_inputs:
    a_delivery: missing
    b_delivery: duplicate
    c_version: stale
    phase: raw
    mark_price: 50.5
  default_outputs:
    a_count_raw: 0
    b_count_raw: 2
    a_qty_local: 0
    b_qty_local: 400
    c_qty_local: -400
    c_local_version: v1
    reference_qty: 150
    reference_cashflow: -7380
    reference_pnl: 195
    raw_qty: 0
    raw_cashflow: 120
    raw_pnl: 120
    local_qty: 0
    local_cashflow: 120
    local_pnl: 120
    local_record_count: 3
    raw_breaks: 3
    break_count: 3
    qty_diff: -150
    cashflow_diff: 7500
    pnl_diff: -75
  default_rows:
    columns:
    - id
    - ref_version
    - ref_qty
    - local_version
    - local_count
    - local_qty
    - qty_diff
    - break
    rows:
    - - A
      - v1
      - 300
      - —
      - 0
      - 0
      - -300
      - ausente
    - - B
      - v1
      - 200
      - v1
      - 2
      - 400
      - 200
      - duplicado
    - - C
      - v2
      - -350
      - v1
      - 1
      - -400
      - -50
      - versão anterior
  alternative_text: Comparação por negócio mostra os três erros locais apesar de ambas as projeções terem três registros
    aplicados. A referência está comprada em 150 e o sistema local erroneamente zerado. A reconstrução corrige A,
    B e C sem criar ou reenviar negócios.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      a_delivery: missing
      b_delivery: duplicate
      c_version: stale
      phase: raw
      mark_price: 50.5
    expected:
      reference_qty: 150
      reference_cashflow: -7380
      reference_pnl: 195
      local_qty: 0
      local_cashflow: 120
      local_pnl: 120
      qty_diff: -150
      cashflow_diff: 7500
      pnl_diff: -75
      break_count: 3
      local_record_count: 3
    tolerance: 1.0e-06
  - name: repaired
    inputs:
      a_delivery: missing
      b_delivery: duplicate
      c_version: stale
      phase: repaired
      mark_price: 50.5
    expected:
      raw_breaks: 3
      break_count: 0
      local_qty: 150
      local_cashflow: -7380
      local_pnl: 195
      qty_diff: 0
      cashflow_diff: 0
      pnl_diff: 0
    tolerance: 1.0e-06
  - name: clean
    inputs:
      a_delivery: present
      b_delivery: once
      c_version: current
      phase: raw
      mark_price: 50.5
    expected:
      break_count: 0
      local_qty: 150
      local_pnl: 195
      pnl_diff: 0
    tolerance: 1.0e-06
  - name: missing_a_only
    inputs:
      a_delivery: missing
      b_delivery: once
      c_version: current
      phase: raw
      mark_price: 50.5
    expected:
      local_qty: -150
      local_cashflow: 7620
      local_pnl: 45
      qty_diff: -300
      cashflow_diff: 15000
      pnl_diff: -150
      break_count: 1
    tolerance: 1.0e-06
  - name: dup_b_only
    inputs:
      a_delivery: present
      b_delivery: duplicate
      c_version: current
      phase: raw
      mark_price: 50.5
    expected:
      local_qty: 350
      local_cashflow: -17400
      local_pnl: 275
      qty_diff: 200
      cashflow_diff: -10020
      pnl_diff: 80
      break_count: 1
    tolerance: 1.0e-06
  - name: stale_c_only
    inputs:
      a_delivery: present
      b_delivery: once
      c_version: stale
      phase: raw
      mark_price: 50.5
    expected:
      local_qty: 100
      local_cashflow: -4860
      local_pnl: 190
      qty_diff: -50
      cashflow_diff: 2520
      pnl_diff: -5
      break_count: 1
    tolerance: 1.0e-06
  - name: stale_c_stress
    inputs:
      a_delivery: present
      b_delivery: once
      c_version: stale
      phase: raw
      mark_price: 48
    expected:
      local_qty: 100
      local_pnl: -60
      reference_pnl: -180
      pnl_diff: 120
      break_count: 1
    tolerance: 1.0e-06
  - name: equal_pnl_with_breaks
    inputs:
      a_delivery: missing
      b_delivery: duplicate
      c_version: stale
      phase: raw
      mark_price: 50
    expected:
      local_qty: 0
      local_pnl: 120
      reference_pnl: 120
      pnl_diff: 0
      break_count: 3
      qty_diff: -150
    tolerance: 1.0e-06
  - name: upper_mark
    inputs:
      a_delivery: present
      b_delivery: duplicate
      c_version: current
      phase: raw
      mark_price: 53
    expected:
      local_qty: 350
      local_pnl: 1150
      reference_pnl: 570
      pnl_diff: 580
      break_count: 1
    tolerance: 1.0e-06
  invariants:
  - reference_qty=150, reference_cashflow=−7380 em todos estados. raw_record_count= a_count_raw+b_count_raw+1, pode
    ser 3 mesmo se raw_breaks>0.
  - local_pnl=local_cashflow+local_qty*mark_price; pnl_diff=cashflow_diff+qty_diff*mark_price. Alterar marcação
    não altera qty, cashflow, versões ou breaks.
  - phase=repaired ou cenário sem falhas implica qty_diff=cashflow_diff=pnl_diff=break_count=0. Se pnl_diff=0 não
    implica break_count=0. Uma correção de C nunca contém C/v1 e C/v2 somados.
  - Todas quantidades cabem no eixo de posição; todos P&Ls no domínio definido para gráfico. Os totais da tabela
    por ID coincidem com cartões e barras.
  interactions:
  - Testar separadamente cada falha e todas juntas, comparar contagem de aplicações e contagem de IDs divergentes.
  - 'Alterar marca para 50 na falha tripla: P&Ls iguais mas divergências de posição/registro permanecem.'
  - Alternar raw/repaired diversas vezes e alterar falhas enquanto reconciliado; reconstrução deve produzir a mesma
    referência sem duplicação; reset volta ao padrão.
```

Reconciliar apenas quantidades agregadas não é suficiente. Se uma compra e uma venda iguais forem ambas omitidas, a posição líquida pode continuar correta, enquanto o volume, o fluxo financeiro e o P&L estão errados. É preferível comparar negócios individualmente, com suas versões e atributos, e também verificar invariantes agregados.

### Perspectiva quant — projetar o estado a partir de eventos

Um sistema robusto distingue a identidade de uma instrução da identidade de uma execução e da identidade de cada evento recebido. Dois fills distintos de uma mesma ordem precisam ser contabilizados; duas entregas da mesma execução precisam ser reconhecidas como duplicata. A identidade deve ter escopo conhecido (por exemplo, venue, conta ou sessão e identificador definido pela especificação). Uma correção válida não é duplicata do evento anterior: é um evento novo que referencia o negócio a corrigir.

Se uma aplicação recebe a notícia de uma execução duas vezes, aplicar a mesma informação novamente não deve duplicar seus efeitos. Essa propriedade é chamada de **idempotência**. Se recebe uma correção antes do evento referido, precisa recuperá-lo ou resolver o estado com uma fonte validada, não presumir que uma quantidade ausente vale zero. Números de sequência, quando oferecidos pelo canal, ajudam a detectar mensagens ausentes, mas não substituem a identificação semântica do negócio.

Um fluxo simplificado de formação de estado pode ser pensado assim:

1. Receber e preservar o evento original, seu identificador e contexto.
2. Validar identidade, referência, coerência e escopo; detectar lacunas e duplicatas.
3. Aplicar uma negociação ou substituir/reverter uma versão anterior **uma única vez**, atualizando efeitos econômicos relacionados de forma consistente.
4. Derivar posição, obrigações e P&L dos negócios válidos; marcar posições com referências adequadas.
5. Reconciliar com fontes distintas e tratar divergências de maneira auditável; quando necessário, reconstruir projeções a partir dos eventos validados.

Não se trata de impor uma arquitetura de software. É uma consequência do problema econômico: ordens, posições, dinheiro e custódia devem ser explicáveis por acontecimentos rastreáveis. Uma diferença não deve ser eliminada simplesmente forçando o número local a coincidir com uma fonte, sem investigar os registros e suas datas.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Enviei uma ordem de 1.000; logo comprei 1.000. | O envio é intenção. A posição efetiva vem dos negócios. |
| Solicitei cancelamento; posso liberar todo o limite imediatamente. | Considere execuções possíveis até estado terminal confirmado, incluindo mensagens pendentes. |
| Cancelar ordem desfaz os negócios previamente executados. | Cancela-se o restante; uma reversão econômica exige nova negociação ou correção formal válida. |
| Posição líquida zero significa que não há nada a liquidar. | Datas, contas e obrigações brutas podem deixar necessidade de entregar ativos ou caixa. |
| A posição negociada é o saldo livre de custódia. | Entregas pendentes, bloqueios e outras restrições podem diferenciá-los. |
| O P&L agregado bate, portanto todos os negócios estão corretos. | Erros podem compensar-se. Reconciliar negócios e atributos, além dos totais. |

## 9. Knowledge Check

```aqf-quiz
schema_version: '1.0'
id: lesson-knowledge-check
title: Teste sua compreensão
intro: Considere os cenários hipotéticos e seus próprios fills; ignore custos e outras operações quando não informados.
questions:
- id: ack-not-fill
  type: single-choice
  learning_objective: Distinguir envio, aceitação e negócio.
  prompt: Uma ordem de compra de 800 ações foi aceita pela venue; nenhum fill foi recebido. Qual afirmação é correta
    com base apenas nos eventos observados?
  options:
  - id: a
    label: Posição confirmada +800; a ordem está liquidada.
  - id: b
    label: Ainda não há posição confirmada originada dessa ordem; até 800 ações podem executar.
  - id: c
    label: A posição é certamente zero em todos os sistemas, e não há risco de exposição.
  answer:
    correct_ids:
    - b
    explanation: A aceitação não é um fill. A posição conhecida ainda não mudou; é preciso reservar a quantidade
      potencial.
  feedback:
    correct: Correto. A aceitação não é um fill. A posição conhecida ainda não mudou; é preciso reservar a quantidade
      potencial.
    incorrect: Diferencie intenção aceita de quantidade efetivamente executada.
- id: cancel-race-quantity
  type: numeric
  learning_objective: Calcular posição em corrida de cancelamento.
  prompt: 'Compra limitada de 900 ações: fill de 250, pedido de cancelamento, mais um fill de 150 antes de confirmação
    terminal do restante. Quantas ações a ordem efetivamente comprou?'
  answer:
    expected_value: 400
    unit: ações
    tolerance: 1.0e-06
    explanation: 'Somar os fills válidos: 250+150=400; o cancelamento confirma apenas o fim da quantidade restante.'
  feedback:
    correct: 'Correto. Somar os fills válidos: 250+150=400; o cancelamento confirma apenas o fim da quantidade restante.'
    incorrect: Inclua negócios executados antes da confirmação, mesmo após pedir cancelamento.
- id: average-execution
  type: numeric
  learning_objective: Calcular média ponderada dos fills.
  prompt: Uma ordem compra 100 ações a R$ 20 e 300 a R$ 20,40. Qual é o preço médio em BRL por ação?
  answer:
    expected_value: 20.3
    unit: BRL/ação
    tolerance: 1.0e-06
    explanation: (100×20+300×20,40)/400 = 20,30.
  feedback:
    correct: Correto. (100×20+300×20,40)/400 = 20,30.
    incorrect: Pondere preços pela quantidade efetivamente negociada, não pela quantidade inicialmente solicitada.
- id: clearing-vs-settlement
  type: single-choice
  learning_objective: Distinguir compensação de liquidação.
  prompt: Após calcular as obrigações líquidas de uma instituição, a câmara ainda não efetuou as transferências
    finais de ativos e dinheiro. Qual etapa ocorreu e qual falta?
  options:
  - id: a
    label: Liquidação ocorreu; compensação falta.
  - id: b
    label: A custódia prova que ambos os processos finalizaram.
  - id: c
    label: Apuração/compensação ocorreu; liquidação ainda falta.
  answer:
    correct_ids:
    - c
    explanation: Apurar obrigações não é cumpri-las. A liquidação realiza as transferências devidas.
  feedback:
    correct: Correto. Apurar obrigações não é cumpri-las. A liquidação realiza as transferências devidas.
    incorrect: Identifique a diferença entre apurar o dever e efetuar a entrega.
- id: net-settlement-funding
  type: numeric
  learning_objective: Calcular necessidade adicional para obrigações líquidas.
  prompt: Uma conta compra 500 ações a R$ 40 e vende 300 a R$ 42, com obrigações elegíveis a netting na mesma data.
    Tem R$ 5.000 de caixa. Qual funding adicional em BRL precisa para pagar o líquido?
  answer:
    expected_value: 2400
    unit: BRL
    tolerance: 1.0e-06
    explanation: Paga 20.000, recebe 12.600, débito líquido 7.400. Com caixa 5.000, faltam R$ 2.400.
  feedback:
    correct: Correto. Paga 20.000, recebe 12.600, débito líquido 7.400. Com caixa 5.000, faltam R$ 2.400.
    incorrect: Calcule o financeiro líquido primeiro; só então desconte recursos disponíveis.
- id: dvp
  type: single-choice
  learning_objective: Entender a proteção DvP.
  prompt: Qual é a finalidade específica de um mecanismo DvP aplicável à liquidação de valores mobiliários?
  options:
  - id: a
    label: Vincular entrega final do ativo à transferência final do dinheiro devida.
  - id: b
    label: Garantir que a ação jamais se desvalorize.
  - id: c
    label: Tornar dispensável caixa para liquidar a compra.
  answer:
    correct_ids:
    - a
    explanation: DvP condiciona as transferências do ativo e do pagamento, tratando o risco de entregar sem receber;
      não elimina risco de mercado ou liquidez.
  feedback:
    correct: Correto. DvP condiciona as transferências do ativo e do pagamento, tratando o risco de entregar sem
      receber; não elimina risco de mercado ou liquidez.
    incorrect: A proteção se refere às duas pernas da entrega, não ao preço nem à disponibilidade de recursos.
- id: correction-replace
  type: numeric
  learning_objective: Aplicar uma correção formal sem duplicação.
  prompt: Uma compra de 600 ações foi registrada a R$ 10. A venue emite correção válida da quantidade para 450,
    ao mesmo preço, substituindo a execução original. Partindo de posição zero, qual a posição correta em ações?
  answer:
    expected_value: 450
    unit: ações
    tolerance: 1.0e-06
    explanation: O efeito corrigido é +450; equivalentemente, retirar 600 anteriores e aplicar 450, delta −150.
  feedback:
    correct: Correto. O efeito corrigido é +450; equivalentemente, retirar 600 anteriores e aplicar 450, delta −150.
    incorrect: Não some a versão corrigida à original.
- id: recon-net-flat
  type: single-choice
  learning_objective: Reconhecer limites da reconciliação agregada.
  prompt: Ocorreu uma compra de 100 ações a R$ 30 e uma venda de 100 a R$ 31; ambas ausentes no sistema local iniciado
    sem posição. O que pode passar despercebido se apenas a posição líquida for comparada?
  options:
  - id: a
    label: 'Nada: posição zero significa que os negócios são irrelevantes.'
  - id: b
    label: A posição local coincide com a correta (zero), mas faltam ambos os negócios e R$ 100 de P&L bruto.
  - id: c
    label: A posição externa é necessariamente +100 ações.
  answer:
    correct_ids:
    - b
    explanation: 'Os dois fills se anulam na quantidade, não no fluxo financeiro: paga 3.000, recebe 3.100, P&L
      100. Reconciliar por negócio além dos totais.'
  feedback:
    correct: 'Correto. Os dois fills se anulam na quantidade, não no fluxo financeiro: paga 3.000, recebe 3.100,
      P&L 100. Reconciliar por negócio além dos totais.'
    incorrect: Considere a diferença de preço e compare fluxo de principal, além de quantidade.
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
- 'Gabarito: b, 400, 20.3, c, 2400, a, 450, b. Tolerância absoluta conforme as respostas numéricas.'
- Número com ponto ou vírgula decimal inequívoco aceito; unidade explícita; entrada vazia não significa zero.
- Não exibir solução antes de submissão explícita por questão. Permitir novas tentativas; fallback e impressão preservam
  gabarito separado.
```

## 10. Key Takeaways

- A ordem expressa a intenção; o fill cria a exposição; os registros identificam e mantêm os termos e seus eventos.
- Risco pré-trade inclui posições e ordens ainda potencialmente executáveis. O estado pendente de cancelamento não é igual ao terminal.
- Compensação apura compromissos; liquidação os cumpre. CCP, sistemas de liquidação e custódia têm funções relacionadas, mas distintas.
- A compensação de obrigações elegíveis pode reduzir a necessidade de caixa e ativos sem alterar o resultado econômico do principal.
- Posição econômica, saldo liquidado, caixa disponível e fluxo a liquidar precisam ser representados separadamente.
- Integridade de posições e P&L depende de completude, idempotência, tratamento correto de versões e reconciliação de negócios e saldos.

**Fim da Semana 3 — Banking & Treasury.** As três primeiras semanas estabeleceram a base econômica, os instrumentos e a perspectiva de uma instituição que executa, assume riscos e administra obrigações. Na próxima semana veremos como esses mecanismos se manifestam em ativos digitais e sistemas de execução eletrônica.

**Próxima aula — Fundamentos de ativos digitais.**

## 11. Referências

- FIX Trading Community (2023). [FIX Latest Specification — Order State Changes (EP284)](https://fixtrading.org/packages/fix-latest-specification-order-state-changes/). Estados, execuções parciais e cenários de corrida entre eventos de negociação e pedidos de modificação/cancelamento. O widget não implementa o protocolo FIX.
- FIX Trading Community. [Business Area: Trade](https://archive.fixtrading.org/online-specification/business-area-trade/). Relatórios de execução, quantidades acumuladas e referências entre correções e cancelamentos de negócios.
- B3. [Compensação, liquidação e gerenciamento de riscos](https://b3.com.br/pt_br/regulacao/estrutura-normativa/regulamentos-e-manuais/compensacao-liquidacao-e-gerenciamento-de-riscos.htm). Exemplo público de infraestrutura de pós-negociação; os prazos e procedimentos da aula não pretendem reproduzir os de um produto específico.
- CPSS-IOSCO (2012). [Principles for Financial Market Infrastructures](https://www.bis.org/publications/cpmi-paper/d101a.pdf), particularmente princípios 8, 11 e 12 sobre finalização de liquidação, centrais depositárias e sistemas de troca de valor. [Glossário CPMI — DvP](https://www.bis.org/committees/cpmi/glossary?selection=26).
- CPSS (2006). [General guidance for national payment system development](https://www.bis.org/publications/general-guidance-national-payment-system-development.pdf). Apêndice com conceitos de compensação/liquidação de valores mobiliários, depositária e contraparte central.
- CME Group. [FAQ: Drop Copy](https://www.cmegroup.com/solutions/market-access/globex/trade-on-globex/faq-drop-copy.html). Exemplo público do propósito de um serviço de cópia de mensagens de execução e monitoramento de ordens.

<!-- AUTHOR: Aula 15 v0.1.0. Design System 1.1.0, Lesson Specification 2.0.0, Lesson Template 2.0.0, schema técnico 1.0. Referências verificadas em 28/12/2026. Números fictícios, sem informações internas ou regras concretas de uma venue. Estados de ordem, netting na mesma data/conta/instrumento e reconciliação de negócios com correções são simulados, não especificações operacionais de produção. Markdown canônico para revisão; geração e QA visual do HTML pelo implementador. -->
