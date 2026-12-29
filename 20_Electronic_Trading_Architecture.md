---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 4
week_title: "Digital Assets & Electronic Trading"
lesson_number: 20
lesson_id: "aqf-w04-l20"
title: "Arquitetura de execução eletrônica"
version: "0.1.0"
status: "draft"
guiding_question: "Como organizar sistemas de dados, decisão, ordens, risco e pós-trade para executar operações de mercado de forma consistente, rápida e confiável?"
prerequisites: ["aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l10", "aqf-w03-l13", "aqf-w03-l15", "aqf-w04-l16", "aqf-w04-l18", "aqf-w04-l19"]
learning_objectives:
  - "Explicar a arquitetura lógica de uma plataforma de execução eletrônica e a função de market data, estratégia, OMS, EMS, gateways, risco e posições."
  - "Reconstruir e validar um book local a partir de snapshots e atualizações incrementais, distinguindo falha de sequência de ausência de negócios."
  - "Interpretar o ciclo de vida de uma ordem, incluindo fills parciais, cancelamento, timeout, deduplicação e exposição pendente."
  - "Relacionar algoritmos de execução, roteamento entre venues, liquidez, limites e custos à implementação dos sistemas."
  - "Comparar topologias de execução distribuída, calcular um orçamento de latência e reconhecer trade-offs de confiabilidade e risco."
estimated_minutes:
  guided_study: 55
  independent_reading: 55
  labs_and_exercises: 50
  review_or_mentoring: 20
tags: ["electronic-trading", "market-data", "OMS", "EMS", "FIX", "websocket", "smart-order-routing", "latency", "resilience", "risk", "reconciliation"]
---

# Arquitetura de execução eletrônica

## 1. Motivação — Entre identificar uma oportunidade e conseguir negociá-la, o que acontece?

Imagine que uma estratégia detecte uma diferença de preço entre duas exchanges de cripto. Em uma delas, a mesa quer comprar BTC; na outra, vender um perpétuo de BTC. A hipótese financeira é conhecida, os preços parecem atraentes e o cálculo é simples.

Mas quando a ordem chega ao mercado, o preço exibido ainda estará disponível? O sistema sabe quanto já possui, quanto está em ordens abertas e quanto pode negociar? Se uma conexão cair após a transmissão do pedido, como determinar se houve execução sem duplicar a exposição? Quando os negócios forem confirmados, como garantir que o P&L e a posição registrados correspondam aos da venue?

A execução eletrônica é a camada que conecta aquela hipótese à realidade. Seu compromisso é realizar decisões financeiras em um ambiente distribuído, onde mensagens atrasam, eventos acontecem simultaneamente e as consequências de um erro podem ser monetárias.

Todos os fluxos, parâmetros, topologias, quantidades e preços da aula são hipotéticos. A arquitetura é genérica e não representa uma plataforma, instituição ou implantação real.

## 2. Objetivos de aprendizagem

- Explicar a arquitetura lógica de uma plataforma de execução eletrônica e a função de market data, estratégia, OMS, EMS, gateways, risco e posições.
- Reconstruir e validar um book local a partir de snapshots e atualizações incrementais, distinguindo falha de sequência de ausência de negócios.
- Interpretar o ciclo de vida de uma ordem, incluindo fills parciais, cancelamento, timeout, deduplicação e exposição pendente.
- Relacionar algoritmos de execução, roteamento entre venues, liquidez, limites e custos à implementação dos sistemas.
- Comparar topologias de execução distribuída, calcular um orçamento de latência e reconhecer trade-offs de confiabilidade e risco.

**Pré-requisitos:** microestrutura, posições e P&L, margem, market making, trade lifecycle, ativos digitais, perpétuos e estratégias quantitativas.

## 3. Visão de conjunto: quem faz o quê?

Em uma arquitetura de trading, é útil distinguir as responsabilidades lógicas antes de decidir como implementá-las. Não há uma única distribuição correta de processos, servidores e bibliotecas. A mesma aplicação pode acumular funções que, em outra implementação, seriam serviços separados.

| Componente | Responsabilidade |
|---|---|
| **Market data** | Receber, validar, reconstruir e distribuir preços, books, negócios e demais eventos de mercado. |
| **Instrument reference data** | Identificar o ativo e o contrato corretos, moeda, tick size, lot size, multiplicador e regras operacionais. |
| **Strategy / pricing** | Calcular preço justo, sinais, parâmetros de cotação, posição-alvo ou intenção de execução. |
| **EMS — Execution Management System** | Transformar uma intenção em plano de execução: quando, como, quanto e em qual mercado negociar. |
| **OMS — Order Management System** | Manter identidade e estado das ordens; controlar submissões, alterações, cancelamentos, respostas e fills. |
| **Risco pré-trade** | Autorizar ou rejeitar ordens conforme posição, exposição em aberto, limites, disponibilidade de caixa/margem e qualidade dos dados. |
| **Venue gateways** | Traduzir mensagens normalizadas para protocolos específicos de cada venue, gerir sessão, autenticação, respostas e recuperação. |
| **Positions / PMS e pós-trade** | Consolidar negócios, posições, caixa, margem e P&L, conciliar extratos e acompanhar liquidação. |

<!-- AUTHOR: Figura principal original e responsiva: duas venues na direita (A spot, B perp; caixas genéricas sem marcas); acima, setas inbound A/B → conectores market data → normalização e book → estratégia/pricing; referência de instrumentos alimenta normalização, estratégia e gateways. Centro: estratégia → EMS/SOR → validação de risco e reserva de limite → OMS/gateway de ordens → A/B. Retorno de ACK/fill/cancel/reject A/B → OMS → posição/PMS e realimentação EMS/estratégia/risco. Abaixo, registro de eventos → pós-trade/reconciliação, configuração/monitoramento fora do fluxo crítico quando possível. Setas nomeadas com seus significados; não comunicar que risco ocorre apenas depois da ordem. Pode desenhar OMS e risco como bloco integrado, se garantir validação antes do envio. Legenda de tipos de mensagens e caminhos; alternativa textual é a tabela e o parágrafo. Em desktop ocupar largura do conteúdo; em mobile empilhar grupos, manter legibilidade e evitar scroll horizontal da página. -->

As duas trajetórias fundamentais são a de **dados de mercado para decisão** e a de **ordens para o mercado e seus resultados de volta**. A primeira relata condições de mercado: não confirma uma operação própria. A segunda relata a situação de pedidos específicos. Juntas, permitem realimentar estratégia, risco, posição e preço.

Uma intenção como "comprar até 100 unidades" não é necessariamente uma ordem enviada como 100 unidades. O EMS pode fracioná-la em ordens filhas; o OMS mantém as ordens e recebe confirmações; o sistema de risco considera tanto o que foi executado quanto o que ainda pode executar.

## 4. Market data — Como enxergar o mercado corretamente?

Um book exibido pela aplicação é uma reconstrução local do estado do mercado. A venue pode fornecer top of book, profundidade agregada por nível de preço, informações por ordem e negócios. A granularidade disponível depende do feed.

O fluxo frequentemente combina:

- **Snapshot:** imagem completa da profundidade fornecida em uma referência definida.
- **Atualização incremental (delta):** mudança em relação ao estado anterior. Pode representar quantidade absoluta de um nível, alteração de quantidade ou um evento por ordem, conforme protocolo.
- **Identificador de sequência:** quando fornecido, permite identificar lacunas ou duplicações, respeitando o escopo e a regra daquele feed.
- **Timestamp:** horário de origem e/ou recepção, necessário para avaliar atualidade e comparar mercados.

Não é seguro interpretar o número 0,4 recebido como mais 0,4 BTC se a mensagem define uma quantidade absoluta de 0,4 BTC. De maneira análoga, uma quantidade zero pode mandar remover um nível, quando essa é a convenção do protocolo.

### Exemplo de reconstrução

Um snapshot sintético de BTC/USD, sequência 100, apresenta:

| Bid (USD/BTC) | BTC | Ask (USD/BTC) | BTC |
|---:|---:|---:|---:|
| 49.990 | 1,2 | 50.010 | 1,0 |
| 49.980 | 2,0 | 50.020 | 1,5 |

Se a mensagem 101 define o ask de 50.010 como 0,4 BTC, a quantidade local passa de 1,0 para 0,4. Se a 102 o define como zero, o best ask passa a 50.020. Se a aplicação receber 103 sem ter processado 102, continuar a usar o book anterior como se estivesse íntegro pode mostrar liquidez que já desapareceu.

```aqf-widget
schema_version: '1.0'
id: execution-market-data-recovery
type: financial-simulator
title: Reconstrução do book sob falhas de entrega
learning_objective: Aplicar incrementos absolutos, detectar quebra de sequência, distinguir perda não detectada
  de gap detectado e recuperar o book a partir de snapshot.
instruction: Escolha um padrão de entrega e avance pelos sete eventos. Observe o book que a aplicação conhece, a
  sequência esperada e quando os dados ficam bloqueados.
data:
  kind: hypothetical
  initial_snapshot:
    seq: 100
    bids:
    - - 49990
      - 1.2
    - - 49980
      - 2
    asks:
    - - 50010
      - 1
    - - 50020
      - 1.5
  increments:
  - seq: 101
    side: ask
    price: 50010
    qty: 0.4
  - seq: 102
    side: ask
    price: 50010
    qty: 0
  - seq: 103
    side: bid
    price: 50000
    qty: 0.6
  - seq: 104
    side: ask
    price: 50015
    qty: 0.8
  - seq: 105
    side: bid
    price: 49990
    qty: 0
  recovery_snapshot:
    seq: 105
    bids:
    - - 50000
      - 0.6
    - - 49980
      - 2
    asks:
    - - 50015
      - 0.8
    - - 50020
      - 1.5
  schedules:
    normal:
    - 101
    - 102
    - 103
    - null
    - 104
    - 105
    - snapshot
    gap:
    - 101
    - null
    - 103
    - null
    - 104
    - 105
    - snapshot
    duplicate:
    - 101
    - 102
    - 103
    - 103
    - 104
    - 105
    - snapshot
    reordered:
    - 101
    - 103
    - 102
    - null
    - 104
    - 105
    - snapshot
assumptions:
- Um único book didático BTC/USD, profundidade limitada às linhas fornecidas. Snapshot inicial já válido e incrementos
  com sequência unitária contígua no escopo deste instrumento; quantidade absoluta em BTC por nível, zero remove
  o nível. Sem eventos reais, ordens próprias, negócios ou mudanças não listadas. Preços em USD/BTC.
- A entrega é um cenário de aplicação (não alegação de reordenação dentro de um fluxo TCP íntegro). Step=0 snapshot
  inicial; slots 1..7 conforme schedules; None significa nada entregue, sem relógio/timeout simulado. Reordering
  refere-se à ordem em que eventos já gerados chegam à aplicação, não momento de geração da venue. No slot 7 snapshot
  autoritativo coerente substitui o estado integralmente, sem deltas pendentes posteriores; hipótese simplificada.
- 'Regra conservadora: se receber seq maior que último aplicado+1, invalidar e congelar último book coerente, descartar
  deltas seguintes até novo snapshot; duplicatas/antigas seq<=última enquanto válido são ignoradas. Não tentar preencher
  gap por chegada tardia neste modelo. Snapshot restaura validade. Sem detecção de stale por idade/heartbeat aqui:
  ausência de gap conhecido não prova dado atual. Se inválido, todos os números do book são apenas último estado
  coerente (não BBO executável).'
inputs:
- id: delivery
  label: Padrão de entrega
  type: select
  unit: cenário
  options:
  - id: normal
    label: Entrega normal
  - id: gap
    label: Mensagem 102 ausente
  - id: duplicate
    label: Duplicata de 103
  - id: reordered
    label: 103 chega antes de 102
  default: gap
- id: step
  label: Etapa da entrega
  type: slider
  unit: etapa
  min: 0
  max: 7
  step: 1
  default: 3
model:
  definitions:
  - symbol: delivery
    unit: cenário
    meaning: Calendário selecionado
  - symbol: step
    unit: etapa
    meaning: Último slot processado
  - symbol: state
    unit: registro
    meaning: Resultado do replay com book, log, estado e contadores
  - symbol: last_seq
    unit: sequência
    meaning: Última sequência aplicada do book coerente
  - symbol: next_seq
    unit: sequência
    meaning: Próxima sequência esperada conforme último aplicado
  - symbol: valid
    unit: 0/1
    meaning: 'Sem gap detectado ou snapshot recuperado: 1; bloqueado: 0'
  - symbol: gaps
    unit: eventos
    meaning: Número de gaps detectados
  - symbol: duplicates
    unit: eventos
    meaning: Duplicatas/antigas ignoradas enquanto válido
  - symbol: discarded
    unit: eventos
    meaning: Deltas descartados após gap incluindo delta que o detectou
  - symbol: best_bid
    unit: USD/BTC
    meaning: Maior bid do último book coerente
  - symbol: bid_qty
    unit: BTC
    meaning: Quantidade do best bid
  - symbol: best_ask
    unit: USD/BTC
    meaning: Menor ask do último book coerente
  - symbol: ask_qty
    unit: BTC
    meaning: Quantidade do best ask
  - symbol: spread
    unit: USD/BTC
    meaning: Best ask menos best bid do último book coerente
  expressions:
  - target: state
    formula: Reexecutar ALGORITMO BOOK em behavior.update com data (snapshot, increments, schedules, recovery_snapshot),
      delivery e step. Retorna bids, asks, log, last_seq, valid, gaps, duplicates, discarded.
  - target: last_seq
    formula: state.last_seq
  - target: valid
    formula: state.valid
  - target: gaps
    formula: state.gaps
  - target: duplicates
    formula: state.duplicates
  - target: discarded
    formula: state.discarded
  - target: next_seq
    formula: last_seq+1
  - target: best_bid
    formula: max(preços de state.bids)
  - target: bid_qty
    formula: state.bids[best_bid]
  - target: best_ask
    formula: min(preços de state.asks)
  - target: ask_qty
    formula: state.asks[best_ask]
  - target: spread
    formula: best_ask-best_bid
visualization:
  kind: order-book-sequence-recovery
  layout: Acima, linha do tempo 0..7 em etapas discretas com snapshot inicial, sequências entregues/depois, slot
    sem entrega e snapshot de recuperação; distinguir ausência de evento entregue de ausência de negociação. Highlight
    etapa selecionada e última aplicada. Tabela de logs até a etapa (ordem de entrega, seq, operação, ação aplicada/ignorou/gap/snapshot);
    motivo textual. Book lado a lado bids desc e asks asc, preço USD/BTC e tamanho BTC, barras horizontais consistentes
    0..2 BTC e rótulos dos níveis incluindo best bid/ask e spread. Em valid=0 bloquear indicação de aptidão e mostrar
    book congelado com legenda "último estado coerente — NÃO utilizar como cotação atual"; valores numéricos continuam
    visíveis apenas como histórico, nunca preço executável. Em valid=1 dizer "sem gap detectado neste modelo", e
    não "garantido atual". Na etapa de slot sem mensagem, manter estado e exibir ausência de entrega; no cenário
    gap, o aluno sabe que 102 faltou, mas a aplicação só detecta ao receber 103. Mostrar last_seq / next_seq, gaps,
    duplicates, discarded. Snapshot de recuperação ressincroniza book; contadores históricos permanecem. Mobile
    empilhar, etapa e log acessíveis; adicionar botões anterior/próximo opcionais operando step (limitar 0..7),
    sem autoplay.
outputs:
- id: last-seq
  variable: last_seq
  label: Última sequência aplicada
  unit: seq
  decimals: 0
- id: next-seq
  variable: next_seq
  label: Próxima sequência esperada
  unit: seq
  decimals: 0
- id: valid
  variable: valid
  label: Integridade sequencial local (1=sem gap detectado, 0=bloqueado)
  unit: 0/1
  decimals: 0
- id: best-bid
  variable: best_bid
  label: Último best bid coerente
  unit: USD/BTC
  decimals: 2
- id: bid-qty
  variable: bid_qty
  label: Quantidade no último best bid
  unit: BTC
  decimals: 1
- id: best-ask
  variable: best_ask
  label: Último best ask coerente
  unit: USD/BTC
  decimals: 2
- id: ask-qty
  variable: ask_qty
  label: Quantidade no último best ask
  unit: BTC
  decimals: 1
- id: spread
  variable: spread
  label: Spread do último book coerente
  unit: USD/BTC
  decimals: 2
- id: gaps
  variable: gaps
  label: Gaps detectados
  unit: eventos
  decimals: 0
- id: duplicates
  variable: duplicates
  label: Duplicatas ignoradas enquanto válido
  unit: eventos
  decimals: 0
- id: discarded
  variable: discarded
  label: Deltas descartados por gap
  unit: eventos
  decimals: 0
behavior:
  update: 'ALGORITMO BOOK: inicializar cópia independente dos mapas de bids/asks do initial_snapshot, last_seq=100,
    valid=1, gaps=duplicates=discarded=0; log inicial snapshot. Para slot=1..step ler schedules[delivery][slot−1].
    Se null, registrar "sem mensagem entregue" e não alterar estado. Se "snapshot", substituir ambos mapas com recovery_snapshot,
    last_seq=105 e valid=1; preservar cumulativos, registrar recuperação. Caso sequência inteira: recuperar delta
    pelo seq em increments. Se valid=0, discarded+=1 e ignorar. Se valid=1 e seq<=last_seq, duplicates+=1 e ignorar.
    Se valid=1 e seq>last_seq+1, set valid=0, gaps+=1, discarded+=1 e ignorar delta (sem atualizar last_seq/book).
    Se seq=last_seq+1 e valid=1, atualizar mapa indicado: qty=0 remover price, caso contrário atribuir exatamente
    qty ao price; last_seq=seq. Registrar ação com motivo. Ao fim extrair melhores níveis dos mapas e spread. Em
    todos estados há pelo menos um bid e ask. Reprocessar a partir do snapshot inicial ao mudar modo/step, inclusive
    voltando etapas, não acumular mutações. Nenhum envio de ordens. Reset gap/3.'
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: 'Padrão: mensagem 102 ausente, etapa 3.'
  question: A aplicação aceita 103 e mostra 50.000 como bid?
  expected_insight: Não; detecta que esperava 102, congela último book coerente seq101, best bid 49.990 e ask 50.010
    (0,4), bloqueado.
- action: No mesmo cenário volte à etapa 2.
  question: A aplicação já detectou que 102 não chegou?
  expected_insight: Não. Nenhuma mensagem nova, mantém seq101 e sem gap detectado; o modelo não mede timeout/idade.
- action: Escolha entrega normal e avance à etapa 3.
  question: Por que ask mudou?
  expected_insight: 102 removeu 50.010; ask 50.020 com 1,5 BTC. 103 adicionou bid 50.000 de 0,6 BTC.
- action: Escolha duplicata na etapa 4, depois reordered etapa 3 e finalmente etapa 7.
  question: Duplicar ou receber o faltante tarde recupera automaticamente?
  expected_insight: Duplicata enquanto válido é ignorada; reordered bloqueia a aplicação e descarta 102 tardio.
    Em ambos, snapshot final restabelece seq105.
fallback:
  description: 'Padrão entrega gap, etapa 3: após 101 (ask 50.010 passa a 0,4), 102 não chega, 103 provoca gap.
    Book congelado seq101; best bid 49.990 (1,2), ask 50.010 (0,4), spread 20 USD/BTC, gaps 1, descartados 1; não
    utilizável como cotação atual.'
  default_inputs:
    delivery: gap
    step: 3
  default_outputs:
    last_seq: 101
    next_seq: 102
    valid: 0
    best_bid: 49990
    bid_qty: 1.2
    best_ask: 50010
    ask_qty: 0.4
    spread: 20
    gaps: 1
    duplicates: 0
    discarded: 1
  alternative_text: O book congelado reflete a sequência 101; a sequência 103 não é aplicada porque 102 faltou.
    Bloqueio até o snapshot de recuperação.
validation:
  numerical_cases:
  - name: baseline_gap
    inputs:
      delivery: gap
      step: 3
    expected:
      last_seq: 101
      valid: 0
      best_bid: 49990
      best_ask: 50010
      ask_qty: 0.4
      gaps: 1
      discarded: 1
    tolerance: 1.0e-06
  - name: initial_snapshot
    inputs:
      delivery: normal
      step: 0
    expected:
      last_seq: 100
      valid: 1
      best_bid: 49990
      best_ask: 50010
      ask_qty: 1
      spread: 20
      gaps: 0
      discarded: 0
    tolerance: 1.0e-06
  - name: silent_missing
    inputs:
      delivery: gap
      step: 2
    expected:
      last_seq: 101
      valid: 1
      ask_qty: 0.4
      gaps: 0
      discarded: 0
    tolerance: 1.0e-06
  - name: normal_book
    inputs:
      delivery: normal
      step: 3
    expected:
      last_seq: 103
      valid: 1
      best_bid: 50000
      bid_qty: 0.6
      best_ask: 50020
      ask_qty: 1.5
      spread: 20
    tolerance: 1.0e-06
  - name: duplicate_ignored
    inputs:
      delivery: duplicate
      step: 4
    expected:
      last_seq: 103
      valid: 1
      duplicates: 1
      gaps: 0
      bid_qty: 0.6
      best_ask: 50020
    tolerance: 1.0e-06
  - name: out_of_order_not_repaired
    inputs:
      delivery: reordered
      step: 3
    expected:
      last_seq: 101
      valid: 0
      gaps: 1
      discarded: 2
      best_ask: 50010
      ask_qty: 0.4
    tolerance: 1.0e-06
  - name: recovery
    inputs:
      delivery: gap
      step: 7
    expected:
      last_seq: 105
      valid: 1
      gaps: 1
      discarded: 3
      best_bid: 50000
      bid_qty: 0.6
      best_ask: 50015
      ask_qty: 0.8
      spread: 15
    tolerance: 1.0e-06
  invariants:
  - Enquanto válido, só aplicar seq=last_seq+1; seq<=last_seq não altera quantidade. Enquanto inválido, last_seq
    e mapas congelados até snapshot. Quantidades positivas nos mapas, zero remove; best ask>best bid em todos os
    estados.
  - Ao término etapa 7, todos cenários atingem seq105 com os mesmos mapas da recuperação; contadores históricos
    diferentes. O modo gap em etapa2 ainda tem valid=1 (não há detector temporal no modelo).
  - Repetir 103 nunca soma 0,6 novamente; entrega tardia não imita recuperação automática.
  interactions:
  - Testar cada modo em todas as 8 etapas, incl. avançar/retroceder; validar rótulo de bloqueio, contadores e estado
    final.
  - Reset, teclas de etapa e acessibilidade dos logs/níveis.
```

Em feeds reais, existe uma regra específica para inicialização e recuperação. Um padrão comum é assinar o stream, armazenar eventos enquanto se obtém um snapshot e aplicar apenas os incrementos compatíveis com a sequência do snapshot. O laboratório utiliza recuperação conservadora por um novo snapshot integral; não substitui a documentação do feed real.

A ausência de uma lacuna detectada não garante que o book esteja atualizado: uma interrupção silenciosa pode ser percebida apenas por timeout, heartbeat, idade do dado ou comparação com outras fontes. Um feed conectado também pode publicar dados atrasados. Validade sequencial, atualidade temporal e disponibilidade do transporte são verificações diferentes.

### Normalização: mesma interface não significa mesmo mercado

Um conector deve distinguir BTC spot, perpétuo linear e perpétuo inverso, ainda que as venues usem símbolos semelhantes. Deve conhecer preço em moeda de cotação por ativo, quantidade em ativo ou contratos, multiplicador, precisão e moeda de liquidação. Um timestamp sem unidade ou origem clara pode introduzir erro de milhares de vezes na medição de latência.

A normalização permite distribuir um formato econômico comum para as estratégias, sem apagar atributos específicos necessários para executar corretamente. Guardar o evento original para auditoria ajuda a investigar discrepâncias. Um book válido em uma venue não garante que o book de outra esteja atualizado no mesmo instante.

## 5. OMS — Do pedido de compra ao estado financeiro

Considere uma estratégia que deseja adquirir 100 unidades de um ativo. O OMS gera um identificador da ordem, registra o pedido e o transmite após validação de risco. Uma resposta de aceitação (*acknowledgment*, ACK) não é uma execução: confirma a situação definida pelo protocolo, normalmente aceitação da ordem ou do pedido. Fills são eventos que informam negócios efetivamente realizados.

O OMS precisa representar estados intermediários. Em uma ordem de compra:

| Estado ilustrativo | Significado para a mesa |
|---|---|
| Pending New | Pedido transmitido; ainda sem confirmação de aceitação. |
| New / Open | Ordem ativa conforme resposta da venue. |
| Partially Filled | Parte foi executada; outra parte pode executar. |
| Pending Cancel | Cancelamento solicitado, sem certeza de que foi efetivado. |
| Filled | Quantidade integral executada; não há saldo ativo. |
| Canceled | Saldo não executado cancelado; fills anteriores permanecem. |
| Rejected | Pedido de ordem recusado, conforme resposta e escopo. |
| Unknown | Estado local incerto por perda de comunicação ou reconciliação; não é necessariamente status retornado pela venue. |

<!-- AUTHOR: Diagrama conceitual de estados sem sugerir ordem universal: Pending New → Open (ou Rejected); Open ↔ Partially Filled (fills adicionais podem manter parcial) → Filled; Open/Partial → Pending Cancel (pedido) → Canceled (confirmação), → Filled (negociou antes do cancel), → Open/Partial (cancel reject com estado conhecido). De qualquer estado não terminal após perda de confirmação → Unknown local; Unknown → estado reconciliado pela evidência correspondente. Não desenhar Canceled → Filled como fluxo padrão; distinguir cancelamento rejeitado de ordem rejeitada. Labels acima nas arestas; fills possíveis durante pending cancel. Representação acessível em tabela; notação didática, não matriz FIX universal. -->

Suponha ordem de 100 unidades, com 20 unidades executadas. Após solicitar cancelamento, a mesa recebe um novo fill de 30 antes da confirmação do cancelamento. Quando o saldo é efetivamente cancelado, a posição adquirida é 50 unidades: as restantes 50 não negociaram. O saldo da intenção para uma eventual nova ordem passa a 50 unidades, e não às 80 inicialmente não executadas.

Em termos simplificados para ordens de compra, a exposição potencial da intenção de compra é o preenchimento já confirmado mais a quantidade que ainda pode ser preenchida. Enquanto um cancelamento estiver pendente, precisamos manter uma reserva conservadora para o saldo em risco.

```aqf-widget
schema_version: '1.0'
id: execution-oms-cancel-race
type: financial-simulator
title: 'OMS: cancelamento não é confirmação'
learning_objective: Acompanhar fills, cancelamento, incerteza, deduplicação e reserva conservadora de exposição
  de uma intenção de compra.
instruction: Escolha como a venue responde ao cancelamento da ordem e avance os eventos. Confira posição adquirida,
  quantidade ainda em risco e saldo seguro da intenção.
data:
  kind: hypothetical
  parent_target_units: 100
  order_qty_units: 100
  initial_position_units: 0
  illustrative_limit_BRL_per_unit: 50
  common_events:
  - step: 0
    event: inicial
  - step: 1
    event: submissão de A1
  - step: 2
    event: aceitação de A1
  - step: 3
    event: fill E1 +20
  - step: 4
    event: pedido cancel C1
  scenario_events:
    partial_cancel:
    - fill E2 +30
    - cancel confirmado
    - duplicata E2
    filled_first:
    - fill E2 +80
    - cancel rejeitado porque já filled
    - duplicata E2
    timeout_canceled:
    - timeout
    - duplicata E1
    - 'reconciliação: fill E2 +30 e confirmação canceled'
    timeout_open:
    - timeout
    - duplicata E1
    - 'reconciliação: fill E2 +30 e parcial ativa'
assumptions:
- Uma intenção hipotética de adquirir até 100 unidades de um ativo cotado em BRL, posição inicial zero; única ordem
  original A1 de compra 100, preço limite ilustrativo R$ 50/unidade. Trabalhar em quantidades, não margem, preço
  efetivo, P&L ou caixa. Nenhuma outra ordem, posição, correção de trade ou concorrência externa. IDs E1/E2 são
  execuções únicas no escopo didático de A1; C1 é pedido de cancelamento distinto; sem tratá-los como matriz FIX
  específica.
- Todo fill único aumenta posição confirmada. Reserva conservadora de unidades = 100−confirmed enquanto A1 enviada
  e não terminal (incluindo unknown); zero antes do envio ou após estado terminal conciliado. Cancelamento solicitado
  ou timeout nunca libera reserva. Capacidade sob o limite da intenção = 100−confirmed−reserved, não autorização
  automática de envio (outras condições de risco não modeladas).
- No caminho timeout, resposta faltante deixa situação local unknown, inclusive quantidade executada ainda não comprovada;
  E1 repetido não acumula fill. Reconciliação na etapa 7 recupera E2 de +30 por histórico de trades e comprova estado
  final parcial ativo ou cancelado conforme cenário. Não inventar fill com status isolado. Caso terminal confirmado,
  reserva do saldo é zero; nenhum novo envio simulado.
- 'Contrafactual pedagógico: se uma aplicação com ordem ainda em risco reenviar quantidade 100−confirmed como se
  a ordem anterior estivesse encerrada, max possível=confirmed+reserved+(100−confirmed). Não executar essa ação.
  É uma cota de exposição possível, não posição real. No exemplo depois de cancel pedido com fill20 pode atingir
  180 unidades.'
inputs:
- id: scenario
  label: Resultado do cancelamento
  type: select
  unit: cenário
  options:
  - id: partial_cancel
    label: Fill parcial durante cancel; cancel confirma
  - id: filled_first
    label: Ordem completa antes do cancel
  - id: timeout_canceled
    label: Timeout; reconciliação encontra cancelada
  - id: timeout_open
    label: Timeout; reconciliação encontra ordem ativa
  default: timeout_canceled
- id: step
  label: Etapa da ordem
  type: slider
  unit: etapa
  min: 0
  max: 7
  step: 1
  default: 5
model:
  definitions:
  - symbol: scenario
    unit: cenário
    meaning: Caminho selecionado
  - symbol: step
    unit: etapa
    meaning: Eventos aplicados até esta etapa
  - symbol: state
    unit: registro
    meaning: 'Estado da ordem reconstruído: filled, status, ids, log, duplicated'
  - symbol: target
    unit: unidades
    meaning: Alvo e limite de quantidade
  - symbol: confirmed
    unit: unidades
    meaning: Posição adquirida comprovada
  - symbol: status
    unit: texto
    meaning: Estado local exibido
  - symbol: active
    unit: 0/1
    meaning: A1 ainda pode executar, inclusive estado incerto
  - symbol: reserved
    unit: unidades
    meaning: Quantidade conservadora ainda potencialmente executável
  - symbol: max_exposure
    unit: unidades
    meaning: Posição confirmada + potencial em A1
  - symbol: safe_new
    unit: unidades
    meaning: Capacidade remanescente dentro do alvo
  - symbol: naive_residual
    unit: unidades
    meaning: Saldo do alvo ignorando a reserva de A1
  - symbol: worst_if_naive
    unit: unidades
    meaning: Cota de exposição caso saldo ingênuo também fosse preenchido
  - symbol: over_limit_if_naive
    unit: unidades
    meaning: Excesso potencial acima do alvo
  - symbol: duplicates
    unit: eventos
    meaning: Reenvios de fill já contabilizado ignorados
  expressions:
  - target: state
    formula: Executar ALGORITMO OMS de behavior.update com scenario e step. Retorna confirmed,status,active,duplicates,events,ids;
      reconstruir do zero.
  - target: target
    formula: '100'
  - target: confirmed
    formula: state.confirmed
  - target: status
    formula: state.status
  - target: active
    formula: state.active
  - target: duplicates
    formula: state.duplicates
  - target: reserved
    formula: (target-confirmed)*active
  - target: max_exposure
    formula: confirmed+reserved
  - target: safe_new
    formula: target-max_exposure
  - target: naive_residual
    formula: target-confirmed
  - target: worst_if_naive
    formula: max_exposure+naive_residual
  - target: over_limit_if_naive
    formula: max(0,worst_if_naive-target)
visualization:
  kind: oms-state-and-exposure
  layout: 'Timeline 0..7 com descrição de evento (ordem, ACK, fill, pedido cancel, timeout, reconciliação, duplicata
    etc.), etapa corrente e status local com rótulo claro: not-sent=Não enviada; pending-new=Pendente de aceitação;
    open=Ativa; partial=Parcial; pending-cancel=Cancelamento pendente; filled=Integralmente preenchida; canceled=Saldo
    cancelado; unknown=Estado desconhecido. Cabeçalho "Intenção: comprar até 100 unidades" e preço limite hipotético
    apenas contextual. Gráfico empilhado horizontal com confirmed, reserved e safe_new em escala 0..100 unidades,
    rótulos e legenda (reserva não é posição confirmada). Por baixo, tabela de fills identificados E1/E2, qty e
    deduplicação; log de mensagens até etapa. Para unknown, mostrar aviso "não foi comprovado se houve fill adicional/cancelamento;
    reservar exposição potencial". Comparação separada (não botão de envio) de max_exposure (0..100) com worst_if_naive
    (0..200) em barras com eixo 0..200 e linha do limite 100; texto "contrafactual: se saldo fosse reenviado sem
    considerar A1 e tudo executasse"; destaque sobre excesso somente se >0. Em step0 ou terminal, sinalizar que
    não há reserva anterior; capacidade não significa autorização de mercado. No mobile empilhar; leitura não depende
    de cor/hover; botões etapa anterior/próxima opcionais sincronizados ao slider.'
outputs:
- id: confirmed
  variable: confirmed
  label: Posição adquirida confirmada
  unit: unidades
  decimals: 0
- id: reserved
  variable: reserved
  label: Reserva de quantidade pendente/incerta
  unit: unidades
  decimals: 0
- id: max-exposure
  variable: max_exposure
  label: Exposição possível de A1
  unit: unidades
  decimals: 0
- id: safe-new
  variable: safe_new
  label: Capacidade livre da intenção (não autorização)
  unit: unidades
  decimals: 0
- id: naive-residual
  variable: naive_residual
  label: Saldo ignorando reserva (contrafactual)
  unit: unidades
  decimals: 0
- id: worst-if-naive
  variable: worst_if_naive
  label: Exposição máxima se reenvio ingênuo
  unit: unidades
  decimals: 0
- id: over-limit-if-naive
  variable: over_limit_if_naive
  label: Excesso potencial (contrafactual)
  unit: unidades
  decimals: 0
- id: duplicates
  variable: duplicates
  label: Fills duplicados ignorados
  unit: eventos
  decimals: 0
behavior:
  update: 'ALGORITMO OMS: inicializar confirmed=0, status=not-sent, active=0, ids={}, duplicates=0, events=[]; reproduzir
    eventos do step 1 até step escolhido. Step1: status=pending-new, active=1 (submissão A1). Step2: status=open,
    active=1 (aceitação). Step3: contabilizar fill E1 qty20 pelo procedimento FILL; status=partial. Step4: status=pending-cancel,
    active=1, pedido C1.

    Step5: partial_cancel: FILL E2 qty30, status=pending-cancel, active=1; filled_first: FILL E2 qty80, status=filled,
    active=0; timeout_canceled ou timeout_open: status=unknown, active=1, sem fill novo.

    Step6: partial_cancel: confirmação canceled, active=0; filled_first: cancel rejeitado pois A1 filled, status
    continua filled, active=0; timeouts: FILL E1 qty20 repetido, manter unknown, active=1.

    Step7: partial_cancel: FILL E2 qty30 repetido, manter canceled; filled_first: FILL E2 qty80 repetido, manter
    filled; timeout_canceled: recuperar FILL E2 qty30 de histórico único, estado comprovado canceled, active=0;
    timeout_open: recuperar FILL E2 qty30, estado comprovado partial, active=1. Para FILL(id,qty): se id já registrado,
    incrementar duplicates e ignorar efeito econômico; senão registrar id e qty, confirmed+=qty. Todos fills são
    compras da mesma A1, não há correções. Guardar log cronológico e valores.

    Recalcular reserva e cotas segundo expressões ao final de cada etapa. Repetir do zero ao mudar step/cenário,
    nunca reenviar ou acumular de forma real. Reset timeout_canceled/5. O estado desconhecido local não é um status
    normativo da exchange; o indicador active significa potencial, não certeza de ordem aberta.'
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão timeout_canceled, etapa 5.
  question: Timeout libera as 80 unidades?
  expected_insight: Não. 20 comprovadas, reserva 80, exposição limite 100, capacidade livre 0. Reenvio ingênuo pode
    elevar a cota a 180.
- action: No mesmo caminho avance a 6, depois 7.
  question: Por que E1 repetido não aumenta posição e quando libera reserva?
  expected_insight: 'E1 duplicado não altera posição. Na reconciliação chega E2 +30 único e canceled comprovada:
    confirmed 50, reserva zero, capacidade 50.'
- action: Compare partial_cancel na etapa 5 e 6.
  question: Como o fill durante o cancel altera a nova capacidade?
  expected_insight: Etapa5 confirma 50 e reserva 50; etapa6 saldo cancelado, libera 50.
- action: Compare filled_first em etapa 6 com timeout_open em etapa7.
  question: Cancel reject ou reconciliação com parcial são equivalentes a cancelamento?
  expected_insight: Não. Filled_first já atingiu 100 e não há capacidade. Timeout_open confirma 50, mantém reserva
    50 e capacidade zero.
fallback:
  description: 'Padrão etapa 5 de timeout_canceled: E1 +20 comprovado, cancel solicitado e timeout, estado unknown
    local. 20 confirmadas + 80 reservadas = 100; capacidade zero. Se reenviasse ingênuas 80 unidades, exposição
    potencial 180 (80 a mais), não posição efetiva.'
  default_inputs:
    scenario: timeout_canceled
    step: 5
  default_outputs:
    confirmed: 20
    status: unknown
    active: 1
    reserved: 80
    max_exposure: 100
    safe_new: 0
    naive_residual: 80
    worst_if_naive: 180
    over_limit_if_naive: 80
    duplicates: 0
  alternative_text: Após timeout não sabemos se A1 permaneceu ativa. Reservar suas 80 unidades pendentes evita reenvio
    inadequado do saldo.
validation:
  numerical_cases:
  - name: baseline_unknown
    inputs:
      scenario: timeout_canceled
      step: 5
    expected:
      confirmed: 20
      status: unknown
      reserved: 80
      safe_new: 0
      worst_if_naive: 180
      duplicates: 0
    tolerance: 1.0e-06
  - name: initial
    inputs:
      scenario: partial_cancel
      step: 0
    expected:
      confirmed: 0
      status: not-sent
      reserved: 0
      safe_new: 100
      worst_if_naive: 100
    tolerance: 1.0e-06
  - name: pending_new
    inputs:
      scenario: filled_first
      step: 1
    expected:
      confirmed: 0
      status: pending-new
      reserved: 100
      safe_new: 0
      worst_if_naive: 200
    tolerance: 1.0e-06
  - name: fill_racing_cancel
    inputs:
      scenario: partial_cancel
      step: 5
    expected:
      confirmed: 50
      status: pending-cancel
      reserved: 50
      safe_new: 0
      worst_if_naive: 150
    tolerance: 1.0e-06
  - name: cancel_and_duplicate
    inputs:
      scenario: partial_cancel
      step: 7
    expected:
      confirmed: 50
      status: canceled
      reserved: 0
      safe_new: 50
      worst_if_naive: 100
      duplicates: 1
    tolerance: 1.0e-06
  - name: filled_cancel_reject
    inputs:
      scenario: filled_first
      step: 6
    expected:
      confirmed: 100
      status: filled
      reserved: 0
      safe_new: 0
      worst_if_naive: 100
    tolerance: 1.0e-06
  - name: duplicate_during_unknown
    inputs:
      scenario: timeout_open
      step: 6
    expected:
      confirmed: 20
      status: unknown
      reserved: 80
      safe_new: 0
      duplicates: 1
    tolerance: 1.0e-06
  - name: timeout_reconciled_cancel
    inputs:
      scenario: timeout_canceled
      step: 7
    expected:
      confirmed: 50
      status: canceled
      reserved: 0
      safe_new: 50
      duplicates: 1
    tolerance: 1.0e-06
  - name: timeout_reconciled_open
    inputs:
      scenario: timeout_open
      step: 7
    expected:
      confirmed: 50
      status: partial
      reserved: 50
      safe_new: 0
      worst_if_naive: 150
      duplicates: 1
    tolerance: 1.0e-06
  invariants:
  - 0<=confirmed<=100, soma de IDs únicos; confirmed não decresce no modelo sem correções. max_exposure=confirmed+reserved<=100,
    safe_new=100−max_exposure, nunca negativo.
  - active=1 para pending-new/open/partial/pending-cancel/unknown; active=0 para not-sent/filled/canceled. Reserva
    nunca liberada apenas por pedido ou timeout. Worst_if_naive=100+reserved; excesso potencial=reserved.
  - E1 repetido não aumenta posição; E2 repetido em terminal não reabre ordem. Cancels não apagam fills.
  interactions:
  - Testar as 8 etapas nos quatro cenários, retroceder e avançar; verificar dedupe e status do cancel rejeitado.
  - Exibir contrafactual como cota possível e não posição de fato; não permitir executar reenvio. Reset, teclado
    e texto legível.
```

Se o pedido expirar do ponto de vista da aplicação, o estado real pode ser desconhecido. Reenviar a ordem como nova, sem identificação idempotente e verificação, pode transformar uma aquisição de 100 em uma aquisição de 180 unidades: 20 já confirmadas, as 80 ainda potencialmente executáveis da ordem original e outras 80 indevidamente enviadas. O problema não é apenas de software; é exposição econômica.

### Eventos, identificadores e reconciliação

A integração precisa distinguir identificador da intenção/ordem local, identificador atribuído pela venue e identificadores de execuções. Uma mesma execução pode chegar por confirmação em sessão de ordens, uma sessão de cópias de negócios (*drop copy*) ou uma consulta durante recuperação. O evento econômico deve ser aplicado uma única vez, usando a chave correta no escopo da venue, conta e sessão ou instrumento conforme especificação.

Deduplicar reenvios não significa ignorar correções/cancelamentos legítimos de negócios. Um ajuste identificado e reconciliado deve alterar o ledger segundo sua semântica. Consultas de estado e histórico de trades podem recuperar eventos faltantes; o estado terminal, a quantidade cumulativa e os negócios precisam ser reconciliados antes de liberar risco indevidamente.

O ledger de ordens/trades deve permitir reconstituir a posição após falha. Um banco de dados confiável, mensagens identificadas e reprocessamento seguro ajudam, mas não criam uma entrega exatamente uma vez entre sistemas externos sem as garantias e mecanismos apropriados. Em caso de dúvida, é preferível representar a incerteza e impedir exposição adicional não autorizada.

## 6. EMS e risco — Como transformar uma intenção em execução?

O EMS pode implementar diferentes políticas de execução. Alguns exemplos:

| Política | Decisão de execução |
|---|---|
| Envio imediato ao melhor preço | Buscar execução rapidamente até a quantidade/limite definidos, respeitando profundidade e risco. |
| TWAP (*Time-Weighted Average Price*) | Distribuir a quantidade em um horizonte temporal segundo uma cadência; benchmark e algoritmo não são garantia de alcançar a média. |
| VWAP (*Volume-Weighted Average Price*) | Buscar distribuição relacionada ao volume esperado ou observado; benchmark é a média ponderada por volume de mercado. |
| SOR (*Smart Order Router*) | Selecionar mercados e quantidades considerando preços executáveis, custo, risco e disponibilidade de saldo. |
| Cotação / hedge | Atualizar bids e asks segundo preço, inventário e risco; ao executar uma perna, avaliar a necessidade de hedge da exposição residual. |

### Roteamento é uma decisão econômica

Suponha que um pedido de compra de 1 BTC possa ser direcionado a duas venues já habilitadas, com preços em USD/BTC:

- Venue A: 0,4 BTC a 50.000 e mais 0,6 a 50.050; fee de 5 bps.
- Venue B: 0,6 BTC a 50.020; fee de 2 bps.

O primeiro nível de A parece mais barato antes das taxas, mas custa 50.025 USD/BTC após fee. O primeiro nível de B custa 50.030,004 USD/BTC. Sob execução integral nas quantidades indicadas e ausência de outros custos, o roteador aloca 0,4 BTC a A e 0,6 BTC a B. O total para 1 BTC é aproximadamente US$ 50.028,00, versus US$ 50.055,02 ao comprar tudo em A.

Esse é um problema idealizado. Na prática, o SOR deve considerar disponibilidade de saldo, lot size, tick size, limites de mensagens, condições de ordem, latência, concorrência pela liquidez e quantidades efetivamente preenchidas. Se B só confirma 0,2 BTC dos 0,6 solicitados, o saldo de 0,4 BTC continua sendo alvo da execução, mas pode ainda estar exposto em ordem ativa; o próximo envio exige observar a posição e ordens pendentes.

Nem toda venue possui book de ordens contínuo. Em mecanismos de **RFQ** (request for quote), um cliente solicita preço para uma quantidade, e um ou mais provedores respondem com cotações e respectivas condições/validade. A decisão de execução é diferente: não se supõe que uma cotação indicativa ainda seja executável ou que uma aceitação não possa ser rejeitada conforme o protocolo.

### Controles de risco precisam fazer parte da execução

- Validade dos preços de referência e das ordens, limites de quantidade, notional e desvio de preço.
- Limites de posição, ordens abertas, custo, utilização de saldo/margem e concentração por venue.
- Regras de qualidade de dados e saúde da conexão, limites de frequência e proteção contra duplicidade.
- Mecanismos de interrupção (*kill switch*), quando autorizados, para bloquear novas submissões e solicitar cancelamento de ordens existentes; acompanhar confirmações e reconciliar exposição residual.

Uma checagem de limite que libera duas ordens concorrentes usando o mesmo saldo pode exceder o limite, mesmo que cada uma pareça válida isoladamente. Reserva e liberação de capacidade precisam de uma autoridade consistente (por exemplo, um orçamento local exclusivo ou atualização atômica de limite), sem assumir que uma ordem pendente foi cancelada.

## 7. Protocolos, latência e distribuição dos sistemas

### O protocolo de comunicação não é a arquitetura

As venues podem oferecer APIs REST (requisição-resposta), streams WebSocket e protocolos binários ou FIX (*Financial Information eXchange*). A escolha depende de especificação de produto, acesso, latência, recuperação, limites e semântica. REST é muitas vezes usado para snapshot, consulta e operações; WebSocket para eventos e também ordens em determinadas venues. FIX possui padrões de mensagens de negócio e de sessão. Em qualquer caso, a semântica da venue é indispensável.

TCP fornece um fluxo de bytes confiável e ordenado dentro de uma conexão; isso não equivale a garantir que uma ordem de negócio foi aceita, nem que todos os eventos foram recebidos depois de reconectar. A sessão FIX, por exemplo, define mecanismos de sequência e recuperação no nível de sessão, distintos de confirmações de ordens. Um erro de aplicação, reconexão ou estado distribuído continua exigindo recuperação e reconciliação explícitas.

### Latência é o tempo de um fluxo definido

A latência relevante para uma estratégia reativa pode ser o tempo desde a geração de uma atualização de mercado até a chegada da ordem correspondente ao matching engine. Não confundir com tempo para receber ACK, tempo até execução ou liquidação.

Uma maneira de decompor esse caminho é:

$$L=L_{\text{dados}}+L_{\text{decisão/risco}}+L_{\text{ordens}}.$$

Há processamento, filas, serialização e deserialização, passagem pela rede e espera por recursos. A distância impõe um limite físico: aproximando a velocidade de propagação em fibra a 200.000 km/s, são cerca de 5 microssegundos por km, por trajeto unidirecional. Para 3.000 km em distância geográfica e rota 20% mais longa, apenas a propagação de ida em 3.600 km é aproximadamente 18 ms. Filas e equipamentos adicionam atraso.

Compare três arquiteturas hipotéticas:

1. **Centralizada:** market data, decisão e gateway de ordens em região remota; evento atravessa a rede até a estratégia e ordem volta à venue.
2. **Apenas conectores regionais:** adaptadores de dados e ordens próximos à venue, mas sinal e decisão ainda dependem de uma região distante. Há duas travessias remotas no caminho crítico.
3. **Loop crítico regional:** book, estratégia, risco pré-trade delegado e envio de ordem próximos à venue; configuração, registro e consolidação podem ser distribuídos de forma assíncrona, com limites locais e trilha de auditoria.

Para visualizar a relevância do atraso, suponha ainda que mudanças relevantes de cotação ocorram segundo um processo de Poisson de intensidade constante $\lambda$ (eventos por segundo). A probabilidade de pelo menos uma mudança durante $L$ milissegundos seria $1-e^{-\lambda L/1000}$. É apenas uma aproximação ilustrativa: mudanças reais são agrupadas, heterogêneas e ligadas ao mercado, e uma mudança não implica necessariamente piora de preço, perda financeira ou impossibilidade de execução.

```aqf-widget
schema_version: '1.0'
id: execution-regional-latency-budget
type: financial-simulator
title: O que muda quando aproximamos os serviços da venue?
learning_objective: Decompor o caminho crítico de três topologias e comparar latências e probabilidade ilustrativa
  de mudança de cotação durante o atraso.
instruction: Ajuste distância, extensão da rota de fibra, atraso adicional de rede e intensidade de eventos. Compare
  centralizado, apenas conectores regionais e loop crítico regional.
data:
  kind: hypothetical
  propagation_ms_per_km: 0.005
  local_market_data_leg_ms: 0.1
  local_order_leg_ms: 0.1
  central_processing_ms: 0.5
  regional_adapters_extra_ms: 0.2
  regional_loop_processing_ms: 0.7
assumptions:
- Topologias hipotéticas de uma venue e uma região central. Distância geográfica d em km; comprimento fibra = d×stretch;
  propagação aproximada 0,005 ms/km unidirecional em fibra; queue_ms = atraso adicional de equipamentos/filas por
  travessia remota, simétrico e constante por cenário. As duas pernas locais fixas de 0,1ms representam interfaces
  de acesso desde/até venue e custos comuns; não são especificação real. d=0 e fila zero é limite matemático.
- 'Centralizado: mercado→perna local dados→travessia WAN até central→processamento/decisão/risco 0,5ms→travessia
  WAN de retorno→perna local ordem→chegada ao matching engine. Conectores regionais com decisão remota: mesmas travessias
  e processamento, mais 0,2ms total dos adaptadores locais (0,1 cada) por hipótese. Loop crítico regional: dados/decisão/risco
  local delegado e OMS/gateway com processamento total fixo 0,7ms; usa as duas pernas locais, sem travessia síncrona
  remota. Controle e telemetria assíncronos não modelados.'
- Métrica = evento de mercado até chegada da ordem ao matching engine, não tempo de matching, ACK, fill ou liquidação.
  Supor que há uma decisão/ordem, sem atrasos de agenda, processamento da exchange, perdas, retransmissão, variação
  estatística de latência ou dados de outra venue. Valores de processamento são ilustrativos; local não é sempre
  menor, especialmente em distância zero.
- Eventos relevantes de alteração de cotação são hipoteticamente processo de Poisson homogêneo com intensidade λ=events_per_s
  e independente do atraso fixado; P(ao menos um evento em L)=1−exp(−λL/1000), L em ms. Essa probabilidade não é
  chance de slippage, fill, rejeição, perda ou deterioração de spread. Não calibrado a mercado real. Não traduzir
  a redução em ganho financeiro garantido.
inputs:
- id: distance_km
  label: Distância geográfica central–venue
  type: slider
  unit: km
  min: 0
  max: 10000
  step: 500
  default: 3000
- id: stretch
  label: Rota de fibra / distância geográfica
  type: slider
  unit: x
  min: 1
  max: 1.6
  step: 0.2
  default: 1.2
- id: queue_ms
  label: Atraso adicional por travessia WAN
  type: slider
  unit: ms
  min: 0
  max: 5
  step: 1
  default: 1
- id: events_per_s
  label: Intensidade de mudanças relevantes (hipótese)
  type: slider
  unit: eventos/s
  min: 0
  max: 100
  step: 10
  default: 20
model:
  definitions:
  - symbol: distance_km
    unit: km
    meaning: Distância geográfica
  - symbol: stretch
    unit: x
    meaning: Multiplicador de comprimento de fibra
  - symbol: queue_ms
    unit: ms
    meaning: Atraso adicional por travessia WAN
  - symbol: events_per_s
    unit: eventos/s
    meaning: Intensidade Poisson
  - symbol: fiber_km
    unit: km
    meaning: Comprimento de fibra aproximado
  - symbol: propagation
    unit: ms
    meaning: Propagação unidirecional
  - symbol: wan
    unit: ms
    meaning: Tempo unidirecional travessia remota
  - symbol: both_wan
    unit: ms
    meaning: Duas travessias do caminho crítico remoto
  - symbol: access
    unit: ms
    meaning: Duas pernas locais somadas
  - symbol: processing_c
    unit: ms
    meaning: Processamento centralizado
  - symbol: processing_g
    unit: ms
    meaning: Processamento centralizado mais adaptadores regionais
  - symbol: processing_l
    unit: ms
    meaning: Processamento total regional
  - symbol: latency_c
    unit: ms
    meaning: Evento até chegada da ordem centralizado
  - symbol: latency_g
    unit: ms
    meaning: Evento até chegada com conectores regionais
  - symbol: latency_l
    unit: ms
    meaning: Evento até chegada loop regional
  - symbol: saving
    unit: ms
    meaning: Centralizado menos regional; pode ser negativo
  - symbol: prob_c
    unit: '%'
    meaning: Probabilidade de evento durante latency_c
  - symbol: prob_g
    unit: '%'
    meaning: Probabilidade de evento durante latency_g
  - symbol: prob_l
    unit: '%'
    meaning: Probabilidade de evento durante latency_l
  expressions:
  - target: fiber_km
    formula: distance_km*stretch
  - target: propagation
    formula: 0.005*fiber_km
  - target: wan
    formula: propagation+queue_ms
  - target: both_wan
    formula: 2*wan
  - target: access
    formula: '0.2'
  - target: processing_c
    formula: '0.5'
  - target: processing_g
    formula: 0.5+0.2
  - target: processing_l
    formula: '0.7'
  - target: latency_c
    formula: access+both_wan+processing_c
  - target: latency_g
    formula: access+both_wan+processing_g
  - target: latency_l
    formula: access+processing_l
  - target: saving
    formula: latency_c-latency_l
  - target: prob_c
    formula: 100*(1-exp(-events_per_s*latency_c/1000))
  - target: prob_g
    formula: 100*(1-exp(-events_per_s*latency_g/1000))
  - target: prob_l
    formula: 100*(1-exp(-events_per_s*latency_l/1000))
visualization:
  kind: latency-topology-comparison
  layout: 'Três diagramas alinhados de fluxo (rótulos perto de ligações): evento venue → região central via WAN
    → decisão central → retorno WAN → ordem venue; segundo inclui adaptadores locais mas ainda decisão central;
    terceiro evento → loop local book/estratégia/risco/ordens → chegada à venue, central por seta tracejada assíncrona
    fora do caminho crítico. Cada caminho mostrar 0,1ms nas duas pernas locais, WAN unidirecional (quando existe),
    processamento escolhido e total. Não desenhar ACK como volta WAN neste orçamento: duas travessias são dados
    e ordem; a métrica termina na chegada da ordem. Segundo painel barras empilhadas horizontais em ms 0..180 fixos:
    acesso local total, processamento, propagação remota 2×propagation, atraso adicional remoto 2×queue_ms; zero
    para remotas no loop local. Valores totais em texto inclusive 0,9ms e componentes pequenos. Terceiro painel
    probabilidades % 0..100, rotular explicitamente "≥1 mudança relevante no modelo Poisson"; valores com seis casas
    ou, perto de 100, precisão que evite apresentar 100 exatos se <100. Mostrar saving assinado, com texto “central
    mais rápido” se negativo; não assumir local vence sempre. Distância de fibra, propagação unidirecional, WAN
    e comparações tabulares legíveis sem hover. Em mobile empilhar e manter ordem das três topologias; nenhuma dependência
    externa ou mapas geográficos.'
outputs:
- id: fiber-km
  variable: fiber_km
  label: Comprimento aproximado da fibra
  unit: km
  decimals: 0
- id: propagation
  variable: propagation
  label: Propagação unidirecional
  unit: ms
  decimals: 2
- id: wan
  variable: wan
  label: Travessia WAN unidirecional
  unit: ms
  decimals: 2
- id: both-wan
  variable: both_wan
  label: Duas travessias no caminho remoto
  unit: ms
  decimals: 2
- id: latency-c
  variable: latency_c
  label: Centralizado
  unit: ms
  decimals: 2
- id: latency-g
  variable: latency_g
  label: Conectores regionais, decisão remota
  unit: ms
  decimals: 2
- id: latency-l
  variable: latency_l
  label: Loop crítico regional
  unit: ms
  decimals: 2
- id: saving
  variable: saving
  label: Centralizado − regional (diferença assinada)
  unit: ms
  decimals: 2
- id: prob-c
  variable: prob_c
  label: Prob. ≥1 evento — centralizado
  unit: '%'
  decimals: 6
- id: prob-g
  variable: prob_g
  label: Prob. ≥1 evento — conectores regionais
  unit: '%'
  decimals: 6
- id: prob-l
  variable: prob_l
  label: Prob. ≥1 evento — loop regional
  unit: '%'
  decimals: 6
behavior:
  update: Recalcular todos os caminhos com os mesmos parâmetros, sem somar ACK ou tempo de matching e sem extrapolar
    ganhos financeiros. exp é exponencial natural; intensidade em eventos/s e latência em ms, converter /1000. Aumentar
    lambda altera apenas probabilidades. WAN e distância não alteram loop regional fixo sob premissas; gateway-only
    mantém ambas travessias. Mostrar valores com precisão suficiente, sem saturar 100% (no domínio o máximo é menor
    que 100). Reset 3000/1,2/1/20, sem rede externa ou medição real.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Padrão 3.000km, stretch 1,2, fila 1ms e λ=20.
  question: Qual parcela domina o caminho remoto?
  expected_insight: Fibra 3.600km, propagação 18ms por travessia, WAN 19ms, duas 38ms. Centralizado 38,7ms, apenas
    gateways 38,9ms, loop regional 0,9ms; probabilidade ilustrativa de >=1 mudança 53,883528% vs 1,783897% central/regional.
- action: Aumente distância e fila ao máximo.
  question: Mover somente conectores elimina custo de WAN?
  expected_insight: Não. Ambos caminhos remotos incluem duas travessias; loop regional fixo por hipótese, não necessariamente
    viável com coordenação remota síncrona.
- action: Reduza λ a 0 sem mudar distâncias.
  question: A redução de latência ainda é relevante no modelo de mudanças de cotação?
  expected_insight: A latência calculada permanece, mas probabilidade de mudança é zero em todos. Benefício de menor
    atraso depende da sensibilidade do problema.
- action: Coloque distância e fila em zero, λ=100.
  question: A topologia regional é necessariamente mais rápida?
  expected_insight: 'Não: central 0,7ms e regional 0,9ms por processamento ilustrativo. Saving negativo −0,2ms;
    topologia exige medição real.'
fallback:
  description: 'Padrão distância 3.000km, fibra 3.600km, propagação 18ms, WAN 19ms/ida, duas travessias críticas
    38ms. Centralizado 38,7ms, conectores 38,9ms, loop regional 0,9ms: diferença central−regional 37,8ms. λ=20/s:
    prob. ≥1 evento ≈53,883528%, 54,067626% e 1,783897%. Não são probabilidade de slippage.'
  default_inputs:
    distance_km: 3000
    stretch: 1.2
    queue_ms: 1
    events_per_s: 20
  default_outputs:
    fiber_km: 3600
    propagation: 18
    wan: 19
    both_wan: 38
    latency_c: 38.7
    latency_g: 38.9
    latency_l: 0.9
    saving: 37.8
    prob_c: 53.883528479134156
    prob_g: 54.06762592486296
    prob_l: 1.7838967641699233
  alternative_text: Duas travessias longas dominam latência remota no padrão; mover somente os conectores não as
    remove. Loop regional evita WAN no caminho sob hipóteses. As probabilidades modelam eventos de mudança de cotação,
    não sucesso de execução.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      distance_km: 3000
      stretch: 1.2
      queue_ms: 1
      events_per_s: 20
    expected:
      fiber_km: 3600
      propagation: 18
      wan: 19
      both_wan: 38
      latency_c: 38.7
      latency_g: 38.9
      latency_l: 0.9
      saving: 37.8
      prob_c: 53.883528479134156
      prob_g: 54.06762592486296
      prob_l: 1.7838967641699233
    tolerance: 1.0e-06
  - name: zero_distance_zero_event
    inputs:
      distance_km: 0
      stretch: 1
      queue_ms: 0
      events_per_s: 0
    expected:
      propagation: 0
      wan: 0
      latency_c: 0.7
      latency_g: 0.9
      latency_l: 0.9
      saving: -0.2
      prob_c: 0
      prob_g: 0
      prob_l: 0
    tolerance: 1.0e-06
  - name: max_distance_max_rate
    inputs:
      distance_km: 10000
      stretch: 1.6
      queue_ms: 5
      events_per_s: 100
    expected:
      propagation: 80
      wan: 85
      latency_c: 170.7
      latency_g: 170.9
      latency_l: 0.9
      saving: 169.8
      prob_c: 99.99999613994765
      prob_g: 99.99999621638182
      prob_l: 8.60688147287718
    tolerance: 1.0e-06
  - name: short_route
    inputs:
      distance_km: 1000
      stretch: 1
      queue_ms: 0
      events_per_s: 10
    expected:
      propagation: 5
      wan: 5
      latency_c: 10.7
      latency_g: 10.9
      latency_l: 0.9
      saving: 9.8
      prob_c: 10.14743270096945
      prob_g: 10.326958250176455
      prob_l: 0.8959621227116354
    tolerance: 1.0e-06
  - name: same_latency_no_events
    inputs:
      distance_km: 3000
      stretch: 1.2
      queue_ms: 1
      events_per_s: 0
    expected:
      latency_c: 38.7
      latency_g: 38.9
      latency_l: 0.9
      prob_c: 0
      prob_g: 0
      prob_l: 0
    tolerance: 1.0e-06
  - name: local_overhead_matters
    inputs:
      distance_km: 0
      stretch: 1
      queue_ms: 0
      events_per_s: 100
    expected:
      latency_c: 0.7
      latency_l: 0.9
      saving: -0.2
      prob_c: 6.760618009405173
      prob_l: 8.60688147287718
    tolerance: 1.0e-06
  - name: stretched_queued
    inputs:
      distance_km: 3000
      stretch: 1.6
      queue_ms: 5
      events_per_s: 20
    expected:
      propagation: 24
      wan: 29
      latency_c: 58.7
      latency_g: 58.9
      latency_l: 0.9
      saving: 57.8
      prob_c: 69.08720468713196
      prob_g: 69.21060889542794
      prob_l: 1.7838967641699233
    tolerance: 1.0e-06
  invariants:
  - Todas latências positivas em 0..180; latency_g−latency_c=0,2ms com os overheads estipulados; latency_l=0,9ms
    fixa; saving=latency_c−latency_l pode ser negativo. Duas travessias de dados/ordens, não ACK.
  - Probabilidades 0<=p<100 no domínio e 0 para lambda=0; monotônicas no atraso e lambda; converter ms para segundos.
    Distância/stretch/fila não influenciam latency_l nem prob_l dado lambda.
  - Nenhum cenário informa probabilidade de execução ou lucro; valores de overhead hipotéticos.
  interactions:
  - Cruzar distâncias, stretch e filas extremos, lambda zero e máximo; comparar composição, escala e rótulos.
  - Verificar ausência de travessia WAN no terceiro caminho e presença em ambos demais; saving negativo quando d=fila=0;
    reset.
```

Uma topologia pode ser adequada para uma estratégia lenta e inadequada para outra sensível a preço em microssegundos ou milissegundos. Aproximar a aplicação da venue reduz a parcela de propagação até aquele mercado, mas mover apenas o gateway não elimina o trajeto se toda decisão ainda depende de um servidor distante. Telecomunicações, data centers, políticas de disponibilidade e acesso diferem; proximidade geográfica aparente não garante rota de rede curta.

Se a decisão depende de dois mercados geograficamente separados, não existe proximidade simultânea perfeita de todos os eventos. O desenho precisa considerar dados remotos, sincronização, reposicionamento, limites por local e risco de execução não simultânea. Uma réplica desatualizada não deve autorizar ordens como se conhecesse todo o risco global.

### O trade-off: desempenho e confiabilidade

Separar plano de controle (configuração, pesquisa, coordenação e monitoramento) do caminho sensível à latência pode evitar dependência remota síncrona em cada evento. Contudo, serviços regionais precisam conhecer explicitamente quais contas, instrumentos, limites e ordens podem gerir. Failover não pode criar dois responsáveis ativos pela mesma sessão ou pelo mesmo orçamento. Uma troca de instância exige autoridade inequívoca, estado/reconciliação e limites preservados.

A medição precisa observar distribuições (p.ex. p50, p95, p99), não só média. Picos de latência e *jitter* (variação) importam: uma aplicação rápida na média pode atrasar num momento de pressão. Timestamps comparados entre máquinas exigem relógios sincronizados com erro conhecido; relógio monotônico serve para medir intervalos locais. Medir estágio a estágio ajuda a separar propagação, filas e processamento; observar taxa de mensagens, gaps, rejeições, cancelamentos pendentes e divergência de posição liga engenharia a risco.

## 8. Encerrando o ciclo: da estratégia ao P&L reconciliado

Imagine uma estratégia que pretende comprar 0,2 BTC spot e vender 0,2 BTC equivalentes de perpétuo. Após observar books válidos, calcula o spread executável e verifica limites e saldo. O EMS distribui as ordens segundo suas regras. O spot confirma compra de 0,2 BTC, mas o perpétuo confirma apenas venda de 0,1 BTC. A posição confirmada tem exposição residual de +0,1 BTC ao movimento comum de preço. O restante da ordem perp pode ou não estar ativo: não se pode vender novamente 0,1 sem verificar isso.

O sistema de posições deve registrar fills únicos e reconciliar quantidades no multiplicador correto. Se cada venue usa moeda de liquidação diferente, deve registrar também esses fluxos. Funding futuro é estimativa, e o pagamento efetivo só entra contabilmente de acordo com a ocorrência do evento. Reconciliar posição, trade, taxas, funding e caixa por moeda/conta é o fechamento do ciclo de negócio, não um mero relatório posterior.

<!-- AUTHOR: Diagrama integrador de seis etapas: books validados → estratégia alvo spot +0,2/perp −0,2 → risco e EMS → duas ordens paralelas via OMS → fills spot +0,2 e perp −0,1 → posição confirmada +0,1 BTC equivalente; destacar "perp remanescente pode estar ativo: verificar antes de nova ordem"; trilha de eventos/ledger ao longo do fluxo; setas para reconciliação pós-trade. Valores hipotéticos, sem alegar que hedge existe integralmente. -->

Para validar a arquitetura, um projeto pode começar por reproduzir eventos de mercado e ordens em ambiente offline, incluir cenários de falha e exercícios de reconciliação, comparar a latência local de cada estágio e executar modo shadow sem ordens reais. A avaliação deveria incluir:

| Dimensão | Critério observável |
|---|---|
| Correção | Book reproduzível; ausência de dupla contabilização; posição conciliada com fills e status. |
| Execução | Fluxos de ordens/ACKs/fills, taxa de rejeição, fill ratio, custo relativo ao benchmark, exposição pendente. |
| Latência | Distribuição por caminho e estágio, origem/recepção de eventos; erro de sincronização explicitado. |
| Resiliência | Recuperação de snapshot, sessão e ledger; timeouts, duplicatas, quedas, limites preservados e failover seguro. |
| Economia | Custo e qualidade de execução reconciliados, capacidade financeira e risco efetivo, em vez de velocidade isolada. |

> **Key Takeaway** — Um sistema de execução não termina no envio da ordem. Seu resultado é uma posição e um conjunto de fluxos financeiros cuja origem, estado e risco podem ser verificados.

## 9. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Receber preço pelo feed confirma que minha ordem executou. | Market data e mensagens de execução própria têm funções diferentes. |
| Pedido de cancelamento significa ordem cancelada. | Fills podem chegar antes da confirmação; manter reserva até conhecer o estado. |
| Um timeout prova que a ordem não existiu. | Pode ter sido aceita ou executada; recuperar estado sem duplicar exposição. |
| Alterar um serviço de região elimina toda latência. | Só remove travessias que saem do caminho crítico; processamento e outros mercados permanecem. |
| O melhor price no SOR é necessariamente a melhor execução. | Avaliar quantidade, taxas, atualização, risco, custos e possibilidade de completar as pernas. |
| Sistema rápido e sem erros no caso ideal está pronto. | É preciso validar estados concorrentes, falhas, recuperação, limites e reconciliação. |

## 10. Knowledge Check

```aqf-quiz
schema_version: '1.0'
id: lesson-knowledge-check
title: Teste sua compreensão
intro: Use as premissas didáticas; os protocolos reais dependem de especificação e condições da venue.
questions:
- id: component-roles
  type: single-choice
  learning_objective: Distinguir market data, OMS e EMS.
  prompt: Uma estratégia decide adquirir 100 unidades, fracionadas em ordens filhas. Qual divisão de responsabilidades
    faz sentido?
  options:
  - id: a
    label: Market data é responsável por confirmar os fills próprios pela observação do mid.
  - id: b
    label: EMS decide como distribuir a execução; OMS acompanha identidade, estado e fills das ordens; risco autoriza
      antes do envio.
  - id: c
    label: EMS pode enviar sem limites porque o pós-trade verificará as ordens mais tarde.
  answer:
    correct_ids:
    - b
    explanation: EMS planeja execução; OMS gerencia estado e eventos; market data fornece mercado, e controles de
      risco participam antes do envio.
  feedback:
    correct: Correto. EMS planeja execução; OMS gerencia estado e eventos; market data fornece mercado, e controles
      de risco participam antes do envio.
    incorrect: Distinga decisões de execução de registro de estado e avaliação pré-trade.
- id: sequence-gap
  type: single-choice
  learning_objective: Interpretar lacuna de sequência.
  prompt: Feed hipotético tem incrementos contíguos, último aplicado seq201. Chega seq203 sem seq202. No modelo
    conservador da aula, o que fazer?
  options:
  - id: a
    label: Aplicar 203, pois é mais recente que 201.
  - id: b
    label: Somar a quantidade de 203 a todos os níveis e seguir.
  - id: c
    label: Bloquear uso do book como atual, preservar último estado coerente e recuperar conforme protocolo.
  answer:
    correct_ids:
    - c
    explanation: Sem 202 o estado não é reconstruível com segurança; recuperar com snapshot compatível ou outro
      mecanismo especificado.
  feedback:
    correct: Correto. Sem 202 o estado não é reconstruível com segurança; recuperar com snapshot compatível ou outro
      mecanismo especificado.
    incorrect: Uma atualização incremental não substitui necessariamente toda informação anterior.
- id: absolute-quantity
  type: numeric
  learning_objective: Interpretar quantidade absoluta.
  prompt: Snapshot tem ask de 2,0 BTC a determinado preço. Incremento válido define quantidade absoluta naquele
    nível como 0,7 BTC. Qual quantidade local após a atualização, em BTC?
  answer:
    expected_value: 0.7
    unit: BTC
    tolerance: 1.0e-06
    explanation: Atribuir 0,7, não somar 0,7 à quantidade anterior.
  feedback:
    correct: Correto. Atribuir 0,7, não somar 0,7 à quantidade anterior.
    incorrect: A semântica é valor absoluto, não delta aritmético.
- id: cancel-exposure
  type: numeric
  learning_objective: Calcular exposição potencial durante cancelamento.
  prompt: Intenção comprar até 100 unidades; order A1 de 100, fill confirmado 35, cancel pendente. Se o sistema
    reenviar ingenuamente 65 unidades sem esperar o estado anterior, e ambas as ordens executarem seus saldos, qual
    a posição máxima possível em unidades?
  answer:
    expected_value: 165
    unit: unidades
    tolerance: 1.0e-06
    explanation: 35 confirmadas +65 ainda possíveis em A1 +65 reenviadas =165.
  feedback:
    correct: Correto. 35 confirmadas +65 ainda possíveis em A1 +65 reenviadas =165.
    incorrect: Cancelar solicitado não elimina a quantidade ainda potencialmente ativa.
- id: timeout-idempotency
  type: single-choice
  learning_objective: Preservar risco diante de estado incerto.
  prompt: Uma ordem foi transmitida; a aplicação perde conexão antes de receber ACK. Qual conduta representa corretamente
    o estado?
  options:
  - id: a
    label: Estado incerto; reservar exposição potencial e recuperar estado/trades identificados antes de qualquer
      reenvio inseguro.
  - id: b
    label: Considerar rejeitada e enviar imediatamente nova ordem independente.
  - id: c
    label: Contabilizar toda ordem como preenchida e liberar reserva.
  answer:
    correct_ids:
    - a
    explanation: O timeout não prova existência nem ausência da ordem; estado e fills precisam ser recuperados de
      forma identificada.
  feedback:
    correct: Correto. O timeout não prova existência nem ausência da ordem; estado e fills precisam ser recuperados
      de forma identificada.
    incorrect: Diferencie falha de comunicação de resposta de negócio.
- id: latency-fiber
  type: numeric
  learning_objective: Calcular propagação do caminho dados–ordem.
  prompt: Uma estratégia remota depende de evento de mercado que percorre 2.000 km de fibra até ela e ordem que
    percorre os mesmos 2.000 km de fibra de volta à venue. Aproxime 0,005 ms/km, sem outros atrasos. Qual a latência
    em ms até chegada da ordem?
  answer:
    expected_value: 20
    unit: ms
    tolerance: 1.0e-06
    explanation: Cada trajeto 2.000×0,005=10ms; dois trajetos dados e ordem=20ms.
  feedback:
    correct: Correto. Cada trajeto 2.000×0,005=10ms; dois trajetos dados e ordem=20ms.
    incorrect: Não confunda uma travessia unidirecional com o loop dados–ordem.
- id: regional-topology
  type: single-choice
  learning_objective: Identificar travessias mantidas após migração.
  prompt: Apenas gateways de market data e ordens são deslocados para perto da venue; a decisão ainda requer processamento
    síncrono remoto. Qual afirmação é correta?
  options:
  - id: a
    label: Todas as travessias de longa distância desaparecem.
  - id: b
    label: A decisão remota ainda exige a ida de dados e a volta da ordem; avaliar caminho completo e overhead.
  - id: c
    label: O resultado será igual em toda arquitetura porque a distância é irrelevante.
  answer:
    correct_ids:
    - b
    explanation: Aproximar um componente não remove necessariamente a rede do caminho crítico da decisão.
  feedback:
    correct: Correto. Aproximar um componente não remove necessariamente a rede do caminho crítico da decisão.
    incorrect: Siga a informação do evento inicial até a chegada da ordem.
- id: residual-hedge
  type: numeric
  learning_objective: Calcular exposição residual confirmada.
  prompt: Estratégia deseja long spot 0,3 BTC e short perp linear 0,3 BTC equivalentes. Confirma compra de 0,3 spot
    e venda de apenas 0,1 perp. Qual exposição líquida direcional confirmada, em BTC equivalentes (positivo long)?
  answer:
    expected_value: 0.2
    unit: BTC equivalentes
    tolerance: 1.0e-06
    explanation: 0,3−0,1=+0,2 BTC equivalentes. Restante do perp pode ainda estar em ordem pendente, verificar estado
      antes de novo envio.
  feedback:
    correct: Correto. 0,3−0,1=+0,2 BTC equivalentes. Restante do perp pode ainda estar em ordem pendente, verificar
      estado antes de novo envio.
    incorrect: Use fills confirmados; intenção-alvo não é posição real.
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
- Gabarito b, c, 0,7, 165, a, 20, b, 0,2. Tolerância absoluta conforme questões numéricas.
- Aceitar sinal e ponto/vírgula decimal inequívoco; campo vazio não é zero.
- Feedback somente após tentativa explícita; retry e fallback impresso com respostas separadas.
```

## 11. Key Takeaways — Conclusão da trilha

- Market data fornece o estado observado do mercado; o OMS mantém ordens e confirmações; o EMS coordena a execução; risco, posições e pós-trade vinculam decisões à exposição e ao ledger.
- Um book sem sequência confiável ou dado atual não é necessariamente apto para execução; normalização deve preservar semântica econômica.
- A posição confirmada e a exposição ainda possível de ordens pendentes são distintas. Timeout e cancelamento solicitado não liberam automaticamente a capacidade de risco.
- Distribuir execução pode reduzir latência no caminho crítico, desde que o desenho preserve autoridade sobre ordens, limites e recuperação.
- Qualidade da execução depende de preço e custo, confiabilidade e risco; latência é um componente, não o objetivo isolado.

**Síntese do Applied Quantitative Finance.** Ao longo das 20 aulas, partimos de formação de preços, moeda, juros e microestrutura; passamos por instrumentos, derivativos, carrego, margem, balanço e tesouraria; conectamos ativos digitais, pagamentos, perpétuos e estratégias quantitativas à execução eletrônica.

O objetivo dessa educação é formar capacidade de raciocinar nas três dimensões do trabalho quant: mercado, matemática/estatística e engenharia de software. O profissional deve ser capaz de explicar a origem econômica de um resultado, construir um modelo testável e garantir que o sistema reproduza o comportamento pretendido com risco controlado. A próxima etapa prática é escolher um problema, explicitar hipótese e critérios de sucesso, desenvolver em incrementos e demonstrar a validade do resultado; não há uma escolha obrigatória de projeto.

## 12. Referências

- FIX Trading Community. [FIX Protocol](https://fixtrading.org/standards/fix-protocol/), documentação de Trade e Order State Changes. Semântica de ordens, respostas e corridas de cancelamento/execução; o laboratório usa representação didática, não matriz normativa.
- FIX Trading Community. [FIX Session Layer](https://fixtrading.org/standards/fixsession/). Sessão, mensagens sequenciais e recuperação de comunicação.
- Coinbase Developer Documentation. [Exchange WebSocket Channels — Full Channel](https://docs.cdp.coinbase.com/exchange/websocket-feed/channels). Exemplo público de reconstrução por snapshot e atualizações de stream; a semântica dos eventos é específica do feed.
- IETF (2022). [RFC 9293 — Transmission Control Protocol](https://datatracker.ietf.org/doc/html/rfc9293), seção 2.2. Distinção entre garantias de transporte e estado de aplicação.
- Cisco. [Design Guide for Virtualized Workload Mobility, capítulo 1](https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Data_Center/DCI/4-0/Netapp/dciNetapp.pdf), figura 1-2. Aproximação de propagação em fibra óptica, não medição de rede de trading.
- BIS Markets Committee (2020). [FX execution algorithms and market functioning](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning). Princípios econômicos da execução algorítmica e considerações sobre risco e liquidez, no contexto de câmbio.

<!-- AUTHOR: Aula 20 v0.1.0; Design System v1.1.0, Lesson Specification e Lesson Template v2.0.0, schema técnico 1.0. Referências verificadas em 28/12/2026. Fluxos, latências, eventos, valores e topologias didáticos e genéricos, sem informações internas de nenhuma instituição. A aula finaliza o conjunto de Markdown canônico em draft, não a aprovação ou validação dos HTML. -->
