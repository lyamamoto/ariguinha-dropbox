---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 4
week_title: "Digital Assets & Electronic Trading"
lesson_number: 16
lesson_id: "aqf-w04-l16"
title: "Fundamentos de ativos digitais"
version: "0.1.0"
status: "draft"
guiding_question: "O que muda quando a transferência e a negociação de um ativo financeiro passam a depender de um ledger distribuído e de regras executadas por protocolo?"
prerequisites: ["aqf-w01-l02", "aqf-w01-l03", "aqf-w01-l04", "aqf-w01-l05", "aqf-w02-l06", "aqf-w03-l13", "aqf-w03-l14", "aqf-w03-l15"]
learning_objectives:
  - "Distinguir blockchain, ledger, criptomoeda nativa e tokens, identificando suas diferentes funções econômicas."
  - "Explicar como uma transferência é autorizada, validada, incluída e confirmada, distinguindo os modelos UTXO e de contas."
  - "Relacionar consenso, incentivos, taxas e finalização à disponibilidade e ao risco de um ativo."
  - "Distinguir custódia própria e intermediada, transações on-chain e registros internos de plataformas."
  - "Comparar negociação em CEXs e DEXs e interpretar a formação de preços e o impacto de execução em um AMM simples."
estimated_minutes:
  guided_study: 55
  independent_reading: 50
  labs_and_exercises: 50
  review_or_mentoring: 25
next_lesson_id: "aqf-w04-l17"
tags: ["digital assets", "blockchain", "bitcoin", "ethereum", "UTXO", "consensus", "custody", "CEX", "DEX", "AMM"]
---

# Fundamentos de ativos digitais

## 1. Motivação — O que exatamente comprei ao comprar bitcoin em uma exchange?

Uma pessoa compra 0,01 BTC em uma plataforma de negociação. Seu aplicativo mostra saldo de bitcoin, mas ela ainda não informou um endereço de recebimento na blockchain. Se vender esse saldo cinco minutos depois, talvez não tenha acontecido uma única transferência de bitcoin na rede.

Em outro cenário, duas pessoas fazem uma transferência diretamente entre suas carteiras, sem uma exchange. Uma delas paga uma taxa, aguarda a inclusão em um bloco e verifica o registro público.

As duas situações envolvem BTC, mas usam infraestruturas distintas. A primeira pode ser apenas uma mudança de registros dentro de um intermediário. Na segunda, muda o estado do próprio ledger da rede.

Nas aulas anteriores, vimos que um negócio, uma posição econômica, um saldo em custódia e uma entrega efetiva são coisas diferentes. Nesta aula, aplicaremos esse mesmo raciocínio a ativos digitais. Todos os preços, montantes e regras dos simuladores são hipotéticos, salvo referências conceituais identificadas.

## 2. Objetivos de aprendizagem

- Distinguir blockchain, ledger, criptomoeda nativa e tokens, identificando suas diferentes funções econômicas.
- Explicar como uma transferência é autorizada, validada, incluída e confirmada, distinguindo os modelos UTXO e de contas.
- Relacionar consenso, incentivos, taxas e finalização à disponibilidade e ao risco de um ativo.
- Distinguir custódia própria e intermediada, transações on-chain e registros internos de plataformas.
- Comparar negociação em CEXs e DEXs e interpretar a formação de preços e o impacto de execução em um AMM simples.

**Pré-requisitos:** moeda e ledgers, estrutura do mercado, microestrutura, posição e P&L, mercado à vista, formação de preços, câmbio e ciclo de vida de operações.

## 3. O que é um ativo digital?

Um saldo bancário, uma ação escriturada e uma negociação em bolsa já são representados eletronicamente. O fato de algo existir em formato digital não é, portanto, a novidade das criptomoedas. Nesta semana utilizaremos **ativos digitais** no sentido de ativos representados e transferíveis por sistemas com registros criptográficos, especialmente redes de blockchain.

Um **ledger** é um registro de posições, direitos, obrigações ou transações. Em um sistema bancário, determinada instituição administra o seu livro contábil. Uma blockchain é uma forma de ledger compartilhado: múltiplos participantes mantêm ou verificam registros seguindo regras comuns, com blocos de dados que referenciam criptograficamente seus predecessores.

A inovação não está apenas na base de dados. Está na combinação de autorização criptográfica, validação independente, mecanismos de consenso e incentivos, que permite coordenar atualizações sem depender de um único operador central do livro em redes públicas como Bitcoin e Ethereum. Nem toda tecnologia de ledger distribuído utiliza blocos, e nem toda blockchain possui as mesmas regras de acesso, governança ou descentralização. Existem redes públicas e redes com participantes autorizados.

### Uma rede não é a mesma coisa que seu ativo

| Conceito | Exemplos | Função econômica |
|---|---|---|
| Rede/protocolo | Bitcoin, Ethereum | Define as regras pelas quais registros são validados e atualizados. |
| Ativo nativo (coin) | BTC na rede Bitcoin; ETH na Ethereum | Existe segundo a própria regra do protocolo; pode servir para transferência de valor, taxas e/ou incentivos. |
| Token fungível | Token emitido em contrato com interface ERC-20 | Unidades intercambiáveis de um mesmo tipo; pode representar um ativo, direito econômico ou utilidade. |
| Stablecoin | Token que busca acompanhar uma referência, como USD | Procura reduzir volatilidade em relação à referência; a promessa depende do mecanismo e dos riscos do produto. |
| Token não fungível (NFT) | Identificador único em um contrato | Representa uma unidade identificável, com regras ou metadados próprios. |
| Ativo tokenizado | Representação digital de um título ou direito sobre outro ativo | Pode vincular um registro on-chain a direitos sobre ativos ou obrigações externas, conforme a estrutura aplicável. |

Essas categorias podem se sobrepor. Uma stablecoin pode ser um token fungível; uma ação tokenizada também. E um token específico não confere automaticamente a propriedade de um ativo externo: é preciso entender os direitos que lhe são atribuídos, as obrigações do emissor e os mecanismos de resgate, se existirem.

### De onde vem o preço?

Como vimos na Aula 01, o preço é uma relação entre oferta e demanda. Um ativo pode ter oferta limitada por uma regra de emissão, demanda por uso da rede, expectativa de valorização, função como colateral ou capacidade de gerar fluxos econômicos. Diferentes moedas e tokens têm diferentes características. Uma ação, por exemplo, representa participação em uma empresa; BTC não representa uma participação acionária nem um direito contratual aos lucros de um negócio.

Considere um token que negocie a R$ 2,00 e tenha 10 milhões de unidades em circulação. A capitalização convencional seria R$ 20 milhões. Isso não significa que exista R$ 20 milhões de caixa respaldando o token, nem que seja possível vender todas as unidades a esse preço. A medida combina preço marginal e quantidade; a liquidez executável depende do mercado e da profundidade.

> **Intuição —** Uma blockchain é a infraestrutura de registro. O ativo é aquilo que o registro representa. O mercado determina a que preços ele pode ser trocado, e não o hash de um bloco.

## 4. Como uma transferência acontece na blockchain?

Um usuário possui as credenciais que permitem autorizar a movimentação de seus ativos. Em um modelo típico de controle por chaves criptográficas, uma chave privada permite produzir assinaturas; a rede verifica a autorização por meio de informações públicas e regras de validação. Um endereço identifica uma condição ou destino de recebimento conforme a rede. Não é uma senha, nem necessariamente uma identidade civil. A assinatura demonstra autorização criptográfica válida, não garante que a intenção do usuário foi legítima ou que o destinatário é quem ele imaginava.

Uma carteira (wallet) é, nesse contexto, um sistema que gerencia credenciais, identifica ativos controláveis e constrói e/ou assina operações. Os ativos não estão fisicamente armazenados no celular; o estado da rede é o registro de referência. Se a credencial necessária for perdida ou comprometida, a capacidade de movimentação pode ser perdida ou transferida a terceiros.

### Dois modelos de registro

- **UTXO (*unspent transaction output*)**, como no Bitcoin: o saldo controlável é a soma de saídas de transações anteriores ainda não gastas. Uma nova transação referencia saídas disponíveis como entradas e cria novas saídas. Uma entrada previamente gasta não pode ser consumida novamente na mesma história válida.
- **Modelo de contas**, como o Ethereum: o estado inclui contas com informações como saldo nativo e nonce; contratos podem manter estados adicionais, inclusive saldos de tokens. Uma transferência atualiza esses registros segundo as regras do protocolo. A execução de contratos pode produzir diversas alterações de estado em uma única transação.

**Exemplo resolvido — Pagamento em UTXOs.** Uma carteira tem duas saídas, 0,004 BTC e 0,006 BTC. Quer enviar 0,005 BTC. Como no caso de escolher uma cédula para pagar uma compra, pode consumir a saída de 0,006 BTC inteira, criar uma saída de 0,005 BTC ao destinatário e outra ao remetente (troco). A diferença entre as entradas e as saídas é a taxa da transação.

Por hipótese, a transação tem 140 vbytes de tamanho virtual e taxa de 11 sat/vbyte. Um satoshi é 0,00000001 BTC.

$$\text{taxa}=140\times11=1.540\text{ sats}=0,00001540\text{ BTC}$$

O troco é 0,006 − 0,005 − 0,00001540 = 0,00098460 BTC. A saída não selecionada de 0,004 BTC permanece intacta; após uma transferência válida e confirmada, a carteira do remetente teria 0,00498460 BTC, desconsiderando outros eventos. Uma referência hipotética de R$ 300.000/BTC valorizaria a taxa em R$ 4,62.

```aqf-widget
schema_version: '1.0'
id: utxo-payment-and-change
type: financial-simulator
title: Como uma carteira consome entradas e cria o troco?
learning_objective: Reconciliar entradas, saída do destinatário, troco e taxa de uma transferência no modelo UTXO.
instruction: Escolha a(s) saída(s) a consumir, a quantidade a enviar e a taxa por tamanho virtual. Verifique se
  a transação hipotética é financiável e observe o estado resultante.
data:
  kind: hypothetical
  utxo_A_sats: 400000
  utxo_B_sats: 600000
  one_input_virtual_bytes: 140
  two_inputs_virtual_bytes: 210
  btc_per_sat: 1.0e-08
  btc_reference_BRL: 300000
assumptions:
- Carteira com duas UTXOs válidas e gastáveis, A=400.000 sats e B=600.000 sats; ambas controladas pelo remetente,
  sem outras transações. Seleção A, B ou ambas; a simulação impõe duas saídas, destinatário e troco, com tamanho
  virtual ilustrativo de 140 vbytes para uma entrada e 210 vbytes para duas. Não é estimador de tamanho ou política
  de relay real.
- Quantidade e taxa em satoshis inteiros; fee_rate em sat/vbyte. Tamanhos e grade de parâmetros garantem troco estritamente
  positivo em todo cenário financiável. Não modelar dust, assinatura, tipos de script, seleção automática de moedas,
  RBF, confirmação, tarifa de exchange, tributos ou preço atual.
- 'Se valor de entradas não cobrir envio mais taxa estimada, não há transação construída no modelo: indicar insuficiência,
  não descontar fee nem criar saídas ou alterar saldo. Se financiável, apresentar apenas estado hipotético após
  transferência válida e confirmada; nenhuma transferência real.'
- R$ 300.000 por BTC é uma referência arbitrária fixa de valorização, não cotação atual; custo de rede é cobrado
  em BTC, não em BRL.
inputs:
- id: selection
  label: Saídas escolhidas como entradas
  type: select
  unit: seleção
  options:
  - id: a
    label: A — 400.000 sats
  - id: b
    label: B — 600.000 sats
  - id: both
    label: A + B — 1.000.000 sats
  default: b
- id: amount_sats
  label: Valor a enviar ao destinatário
  type: slider
  unit: sats
  min: 100000
  max: 900000
  step: 100000
  default: 500000
- id: fee_rate
  label: Taxa por tamanho virtual
  type: slider
  unit: sat/vbyte
  min: 1
  max: 41
  step: 5
  default: 11
model:
  definitions:
  - symbol: selection
    unit: seleção
    meaning: UTXOs selecionadas
  - symbol: amount_sats
    unit: sats
    meaning: Valor desejado ao destinatário
  - symbol: fee_rate
    unit: sat/vbyte
    meaning: Taxa hipotética por tamanho virtual
  - symbol: initial_balance
    unit: sats
    meaning: Saldo inicial total de duas saídas
  - symbol: input_count
    unit: entradas
    meaning: Número de UTXOs escolhidas
  - symbol: selected_sats
    unit: sats
    meaning: Soma das UTXOs selecionadas
  - symbol: untouched_sats
    unit: sats
    meaning: Valor das UTXOs não selecionadas
  - symbol: virtual_size
    unit: vbytes
    meaning: Tamanho hipotético da transação
  - symbol: fee_estimate
    unit: sats
    meaning: Taxa do projeto de transação
  - symbol: required_sats
    unit: sats
    meaning: Valor de envio mais taxa estimada
  - symbol: shortfall
    unit: sats
    meaning: Quanto falta nas entradas para financiar o projeto
  - symbol: is_valid
    unit: indicador 0/1
    meaning: 1 quando financiável sob as hipóteses, 0 caso contrário
  - symbol: recipient_sats
    unit: sats
    meaning: Saída criada ao destinatário somente se financiável
  - symbol: change_sats
    unit: sats
    meaning: Saída de troco criada somente se financiável
  - symbol: paid_fee
    unit: sats
    meaning: Taxa efetivamente descontada no estado simulado somente se financiável
  - symbol: sender_after
    unit: sats
    meaning: Saldo final do remetente no estado modelado; se inválido inalterado
  - symbol: fee_estimate_brl
    unit: BRL
    meaning: Equivalência hipotética da taxa estimada
  - symbol: amount_btc
    unit: BTC
    meaning: Valor solicitado em BTC
  - symbol: change_btc
    unit: BTC
    meaning: Troco criado em BTC
  - symbol: sender_after_btc
    unit: BTC
    meaning: Saldo final simulado em BTC
  expressions:
  - target: initial_balance
    formula: '1000000'
  - target: input_count
    formula: 2 if selection == 'both' else 1
  - target: selected_sats
    formula: 400000 if selection == 'a' else (600000 if selection == 'b' else 1000000)
  - target: untouched_sats
    formula: initial_balance-selected_sats
  - target: virtual_size
    formula: 140 if input_count == 1 else 210
  - target: fee_estimate
    formula: virtual_size*fee_rate
  - target: required_sats
    formula: amount_sats+fee_estimate
  - target: shortfall
    formula: max(0,required_sats-selected_sats)
  - target: is_valid
    formula: 1 if shortfall == 0 else 0
  - target: recipient_sats
    formula: amount_sats if is_valid == 1 else 0
  - target: change_sats
    formula: selected_sats-required_sats if is_valid == 1 else 0
  - target: paid_fee
    formula: fee_estimate if is_valid == 1 else 0
  - target: sender_after
    formula: initial_balance-recipient_sats-paid_fee
  - target: fee_estimate_brl
    formula: fee_estimate*300000/100000000
  - target: amount_btc
    formula: amount_sats/100000000
  - target: change_btc
    formula: change_sats/100000000
  - target: sender_after_btc
    formula: sender_after/100000000
visualization:
  kind: utxo-ledger-flow
  layout: 'Três colunas: carteira antes (UTXO A 400.000 sats e B 600.000 sats, seleção destacada e não selecionada
    preservada); projeto (N entradas, vbytes, envio solicitado, fee estimada, total requerido); estado hipotético
    após. Se is_valid=1, setas de entradas consumidas para duas novas saídas, destinatário e troco; taxa fica como
    diferença entradas−saídas, não desenhar uma terceira saída de fee da transação. Mostrar cartão taxa para minerador,
    saldo não selecionado intacto e saldo final remetente=untouched_sats+change_sats. Usar diagrama com setas e
    valores em cada nó, não larguras proporcionais de medidas distintas; mostrar totais em BTC com 8 casas onde
    útil e sats sem casas. Se is_valid=0, marcar projeto insuficiente e shortfall em sats; não desenhar novas saídas
    como efetivadas; estado da carteira inalterado com A e B, nenhum pagamento/fee, indicar estimativa de custo
    separada. Rótulo de situação não depende só de cor. Tabela de reconciliação selecionado vs saídas+taxa para
    estado válido, e tabela de insuficiência (requerido−selecionado) para estado inválido. Casos com nenhuma saída
    criada mostram não aplicável ou 0 explicitamente como não criado, não como transação zero. Mobile empilhar.'
outputs:
- id: selected-sats
  variable: selected_sats
  label: Entradas selecionadas
  unit: sats
  decimals: 0
- id: untouched-sats
  variable: untouched_sats
  label: Saldo não selecionado
  unit: sats
  decimals: 0
- id: virtual-size
  variable: virtual_size
  label: Tamanho virtual assumido
  unit: vbytes
  decimals: 0
- id: fee-estimate
  variable: fee_estimate
  label: Taxa estimada
  unit: sats
  decimals: 0
- id: fee-estimate-brl
  variable: fee_estimate_brl
  label: Equivalência hipotética da taxa
  unit: BRL
  decimals: 2
- id: required-sats
  variable: required_sats
  label: Total requerido nas entradas
  unit: sats
  decimals: 0
- id: shortfall
  variable: shortfall
  label: Insuficiência das entradas
  unit: sats
  decimals: 0
- id: recipient-sats
  variable: recipient_sats
  label: Saída do destinatário criada (se válida)
  unit: sats
  decimals: 0
- id: change-sats
  variable: change_sats
  label: Troco criado (se válida)
  unit: sats
  decimals: 0
- id: paid-fee
  variable: paid_fee
  label: Taxa descontada no estado modelado
  unit: sats
  decimals: 0
- id: sender-after-btc
  variable: sender_after_btc
  label: Saldo final hipotético do remetente
  unit: BTC
  decimals: 8
behavior:
  update: A cada alteração reconstruir projeto desde as duas UTXOs originais. Entradas insuficientes são um cenário
    econômico válido; manter controles e mostrar insuficiência, sem executar ou alterar saldo. Para domínio inválido
    de parâmetro preservar último estado válido e avisar pelo controle. Não acumular pagamentos entre manipulações/reset.
    Mostrar valores inteiros em sats e conversões com moeda explícita; sem arredondar valores internos. Não assinar,
    transmitir nem solicitar chaves ou acesso a wallet.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: 'Padrão: B, 500.000 sats, 11 sat/vbyte.'
  question: Todo o saldo B precisa sair?
  expected_insight: A entrada B inteira é consumida, mas 98.460 sats voltam como troco; A permanece intacta, destinatário
    recebe 500.000, taxa 1.540.
- action: Mantenha envio e taxa, selecione A.
  question: A carteira como um todo é suficiente. E a seleção?
  expected_insight: Selecionado 400.000, requerido 501.540; faltam 101.540 sats. Nenhuma transferência ou taxa é
    registrada no cenário.
- action: Selecione ambas mantendo o mesmo valor enviado.
  question: Por que a taxa aumentou sem mudar o pagamento?
  expected_insight: Tamanho virtual passa a 210 vbytes, fee 2.310 sats; aumenta em 770 sats, pois há mais entradas
    no modelo.
fallback:
  description: 'Padrão: B=600.000 sats; envio 500.000; tamanho 140; fee rate 11; fee 1.540 (0,00001540 BTC, R$ 4,62
    pela referência). Troco 98.460 e UTXO A intacta 400.000; remetente após 498.460 sats=0,00498460 BTC. Entradas
    600.000 = 500.000+98.460+1.540.'
  default_inputs:
    selection: b
    amount_sats: 500000
    fee_rate: 11
  default_outputs:
    input_count: 1
    selected_sats: 600000
    untouched_sats: 400000
    virtual_size: 140
    fee_estimate: 1540
    required_sats: 501540
    shortfall: 0
    is_valid: 1
    recipient_sats: 500000
    change_sats: 98460
    paid_fee: 1540
    sender_after: 498460
    fee_estimate_brl: 4.62
    sender_after_btc: 0.0049846
  alternative_text: Seleciona B, consome 600 mil sats e cria duas saídas; resta 98.460 sats de troco e 1.540 de
    taxa. A saída A permanece intacta, não foi consumida.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      selection: b
      amount_sats: 500000
      fee_rate: 11
    expected:
      selected_sats: 600000
      fee_estimate: 1540
      recipient_sats: 500000
      change_sats: 98460
      sender_after: 498460
      is_valid: 1
    tolerance: 1.0e-06
  - name: wrong_selection
    inputs:
      selection: a
      amount_sats: 500000
      fee_rate: 11
    expected:
      shortfall: 101540
      is_valid: 0
      recipient_sats: 0
      change_sats: 0
      paid_fee: 0
      sender_after: 1000000
    tolerance: 1.0e-06
  - name: both_inputs
    inputs:
      selection: both
      amount_sats: 500000
      fee_rate: 11
    expected:
      input_count: 2
      virtual_size: 210
      fee_estimate: 2310
      change_sats: 497690
      sender_after: 497690
      fee_estimate_brl: 6.93
    tolerance: 1.0e-06
  - name: fee_makes_insufficient
    inputs:
      selection: a
      amount_sats: 400000
      fee_rate: 1
    expected:
      fee_estimate: 140
      shortfall: 140
      is_valid: 0
      paid_fee: 0
    tolerance: 1.0e-06
  - name: max_both
    inputs:
      selection: both
      amount_sats: 900000
      fee_rate: 41
    expected:
      fee_estimate: 8610
      change_sats: 91390
      sender_after: 91390
      is_valid: 1
    tolerance: 1.0e-06
  - name: min_send
    inputs:
      selection: a
      amount_sats: 100000
      fee_rate: 1
    expected:
      fee_estimate: 140
      change_sats: 299860
      sender_after: 899860
      recipient_sats: 100000
      fee_estimate_brl: 0.42
    tolerance: 1.0e-06
  invariants:
  - initial_balance=selected_sats+untouched_sats. Fee=virtual_size*fee_rate inteiro; required_sats=amount_sats+fee_estimate;
    shortfall=max(0,required_sats−selected_sats).
  - Se financiável, change_sats>0, selected_sats=recipient_sats+change_sats+paid_fee, sender_after=untouched_sats+change_sats
    e sender_after+recipient_sats+paid_fee=1000000.
  - Se insuficiente, não há saída criada nem taxa descontada, saldo inicial permanece. Todas grandezas em sats inteiras
    e não negativas; nunca gerar troco negativo.
  interactions:
  - Selecionar apenas A, apenas B e ambas para o mesmo pedido; observar mudança de tamanho/fee.
  - Testar envio igual ao selecionado e taxas extremas; insuficiência não trava controles.
  - Restaurar retorna B/500000/11; estado da carteira não é acumulado e está legível sem hover.
```

A sequência usual de uma operação direta inclui construção, assinatura, propagação à rede (*broadcast*), validação, inclusão em bloco e confirmações. Uma transação transmitida pode ainda não estar incluída; a camada de aplicação precisa monitorar o resultado. Em redes que executam contratos, a inclusão pode ocorrer mesmo quando a execução de uma instrução falha, conforme suas regras, e pode haver taxa de execução.

## 5. Consenso, incentivos e finalização

Suponha duas pessoas que tentem gastar a mesma unidade de um ativo digital em transferências incompatíveis. Como uma rede distribuída decide qual operação faz parte do histórico aceito?

Uma assinatura válida, sozinha, não impede o duplo gasto. É necessário que participantes validem as operações em relação a um estado e coordenem a escolha de uma história que respeite as regras. Hashes ligam os blocos e tornam alterações detectáveis; o consenso é o conjunto de regras e incentivos que permite convergir em relação a um histórico.

| Mecanismo | Como funciona em linhas gerais | Incentivo e custo |
|---|---|---|
| Proof-of-Work (PoW) | Mineradores buscam produzir blocos com prova computacional válida; no Bitcoin, nós verificam validade e seguem, entre cadeias válidas, a de maior trabalho acumulado. | Recursos computacionais, energia e remuneração mediante recompensas e taxas, conforme regras. |
| Proof-of-Stake (PoS) | Protocolos como Ethereum coordenam propostas e votos de validadores que comprometem ativos em stake. | Recompensas pela participação; certas falhas e condutas podem gerar penalidades, incluindo slashing no protocolo aplicável. |

Ter muitos computadores conectados não equivale a possuir muitos votos ou muito trabalho de consenso. O mecanismo é desenhado justamente para dificultar que a simples criação de identidades falsas conceda domínio sobre a rede.

O Bitcoin possui uma regra de emissão programada, com subsídio por bloco e reduções periódicas. Custos de produção e incentivos dos mineradores estão relacionados à segurança, mas não fixam um preço obrigatório para BTC no mercado. No PoS, *staking* compromete capital em um protocolo em troca de participação e recompensas sob suas regras, não é um depósito bancário com juros garantidos. Exposição ao token, penalidades, disponibilidade para retirada e intermediários podem alterar o resultado econômico.

### Taxas de rede: preço do espaço e da execução

O espaço disponível em blocos e a capacidade de computação são recursos escassos. A taxa de uma transação não é necessariamente proporcional ao seu valor financeiro. Em Bitcoin, o tamanho virtual da transação e as condições do mercado de taxas influenciam o custo. No Ethereum, *gas* é a unidade que mede o trabalho computacional consumido; o custo efetivo depende do gas utilizado e do preço efetivo por unidade. Uma interação complexa com contratos pode consumir mais gas do que uma transferência nativa simples. Essas taxas são diferentes das tarifas de corretagem, spreads e custos cobrados por custodiante.

### Confirmação não equivale a uma certeza absoluta

No Bitcoin, a inclusão de uma transação no bloco da cadeia aceita representa uma confirmação, novas extensões acrescentam confirmações. Uma mudança para outra cadeia válida preferida pelas regras do consenso pode substituir blocos recentes (*chain reorganization* ou reorg). Em caráter geral, a confirmação probabilística se torna mais robusta com a acumulação de trabalho sob hipóteses de segurança; não há um número universal que garanta irreversibilidade. Em protocolos como Ethereum PoS, há também um estado explícito de finalização baseado nas regras de consenso, diferente de simplesmente contar blocos. Falar de finalidade técnica do protocolo não é, necessariamente, falar de liquidação final no sentido jurídico ou de crédito disponível em um prestador de serviços.

Suponha que um depósito de 0,005 BTC tenha duas confirmações e uma exchange o credite assim que observar duas. Se uma reorganização substituir ambos os blocos e a transação não estiver na nova cadeia, o depósito deixa de estar incluído no histórico aceito. Se o cliente tiver usado esse crédito para receber um pagamento irreversível, o intermediário pode ficar sem os BTC que esperava receber. Se ainda não o utilizou, o prestador pode suspender e ajustar o saldo de acordo com sua política.

```aqf-widget
schema_version: '1.0'
id: chain-confirmations-credit-risk
type: financial-simulator
title: O crédito na exchange permanece respaldado após uma reorganização?
learning_objective: Relacionar confirmações de uma transação de depósito, política de crédito e risco residual se
  a inclusão desaparecer.
instruction: Escolha as confirmações observadas, a quantidade mínima para creditar, a profundidade da reorganização
  e se o cliente já utilizou o crédito em um pagamento irreversível.
data:
  kind: hypothetical
  deposit_sats: 500000
  block_window_slots: 8
assumptions:
- Modelo discreto de cadeia com finalidade probabilística, inicialmente transação de depósito de 500.000 sats (0,005
  BTC) incluída entre os últimos oito blocos da cadeia inicialmente aceita. conf_before conta o próprio bloco de
  inclusão e os seguintes. A profundidade d substitui exatamente d dos oito últimos blocos por ramo válido preferido,
  na mesma altura final (não modelar seleção de consenso, tempo ou probabilidade). d=0 significa nenhuma reorganização.
- Ramo substituto não reinclui a transação dentro da janela. Se d>=conf_before, sai o bloco que continha o depósito
  e a inclusão desaparece; caso contrário o bloco de inclusão permanece e a contagem de confirmações é igual, pois
  a altura final não mudou. Não pressupor que depósito ausente retornou a mempool ou foi definitivamente perdido.
- 'Política hipotética: crédito integral de 0,005 BTC assim que conf_before>=credit_threshold; nunca fracionar.
  Quando crédito_use=used e crédito existia, supor que o cliente recebeu antes da reorganização uma contraprestação
  de pagamento irreversível equivalente ao depósito inteiro. Se não havia crédito, uso é 0.'
- Se depósito removido após crédito, reconhecer a divergência em sats; hipótese de ajuste integral de crédito não
  utilizado na conta. O montante já utilizado em pagamento irreversível é exposição principal residual equivalente
  em BTC, não perda realizada, dívida definitivamente incobrável ou probabilidade de perda. Nenhum preço, transferência
  ou política real.
inputs:
- id: conf_before
  label: Confirmações inicialmente observadas
  type: slider
  unit: blocos
  min: 1
  max: 8
  step: 1
  default: 2
- id: credit_threshold
  label: Mínimo exigido para crédito interno
  type: slider
  unit: confirmações
  min: 1
  max: 6
  step: 1
  default: 2
- id: reorg_depth
  label: Últimos blocos substituídos (0 = sem reorg)
  type: slider
  unit: blocos
  min: 0
  max: 8
  step: 1
  default: 2
- id: credit_use
  label: Uso do crédito antes da reorganização
  type: select
  unit: estado
  options:
  - id: unused
    label: Crédito não utilizado
  - id: used
    label: Crédito utilizado em pagamento irreversível, se disponível
  default: used
model:
  definitions:
  - symbol: conf_before
    unit: blocos
    meaning: Contagem de confirmações inicialmente observadas
  - symbol: credit_threshold
    unit: blocos
    meaning: Regra de reconhecimento de saldo
  - symbol: reorg_depth
    unit: blocos
    meaning: Quantos blocos de ponta foram trocados
  - symbol: credit_use
    unit: estado
    meaning: Hipótese de uso prévio
  - symbol: deposit_sats
    unit: sats
    meaning: Valor do depósito
  - symbol: deposit_slot
    unit: índice 1..8
    meaning: Bloco inicial da janela que contém a transação
  - symbol: retained_slots
    unit: blocos
    meaning: Número de blocos iniciais preservados
  - symbol: included_after
    unit: indicador 0/1
    meaning: 1 se transação permanece na cadeia aceita, senão 0
  - symbol: conf_after
    unit: blocos
    meaning: Confirmações pós-reorg; 0 se ausente; não significa mempool garantida
  - symbol: credit_before
    unit: sats
    meaning: Crédito interno reconhecido antes da troca de ramo
  - symbol: paid_equivalent
    unit: sats
    meaning: Contraprestação irreversível já utilizada, equivalente ao depósito
  - symbol: available_before
    unit: sats
    meaning: Saldo de crédito não utilizado antes do evento
  - symbol: chain_after
    unit: sats
    meaning: Depósito incluído na cadeia após evento
  - symbol: eligible_after
    unit: sats
    meaning: Depósito que satisfaz a política depois do evento
  - symbol: unbacked_credit
    unit: sats
    meaning: Crédito anteriormente reconhecido sem depósito incluído após evento
  - symbol: reversed_credit
    unit: sats
    meaning: Crédito não utilizado ajustado após remoção
  - symbol: remaining_exposure
    unit: sats
    meaning: Exposição principal residual equivalente após ajuste
  - symbol: available_after
    unit: sats
    meaning: Saldo de crédito disponível após uso e eventual ajuste
  - symbol: exposure_btc
    unit: BTC
    meaning: Exposição residual em equivalência BTC
  expressions:
  - target: deposit_sats
    formula: '500000'
  - target: deposit_slot
    formula: 9-conf_before
  - target: retained_slots
    formula: 8-reorg_depth
  - target: included_after
    formula: 1 if deposit_slot <= retained_slots else 0
  - target: conf_after
    formula: conf_before if included_after == 1 else 0
  - target: credit_before
    formula: deposit_sats if conf_before >= credit_threshold else 0
  - target: paid_equivalent
    formula: credit_before if credit_use == 'used' else 0
  - target: available_before
    formula: credit_before-paid_equivalent
  - target: chain_after
    formula: deposit_sats*included_after
  - target: eligible_after
    formula: deposit_sats if conf_after >= credit_threshold else 0
  - target: unbacked_credit
    formula: credit_before if included_after == 0 else 0
  - target: reversed_credit
    formula: available_before if included_after == 0 else 0
  - target: remaining_exposure
    formula: unbacked_credit-reversed_credit
  - target: available_after
    formula: available_before-reversed_credit
  - target: exposure_btc
    formula: remaining_exposure/100000000
visualization:
  kind: block-reorg-and-ledger
  layout: 'Duas linhas ou dois painéis sincronizados com oito blocos da janela, alturas relativas i=1..8, ponta
    à direita. Antes: destacar depósito somente em deposit_slot, escrever contagem de conf_before incluindo próprio
    bloco. Depois: i<=retained_slots mantém identidade e conteúdo, i>retained_slots é bloco substituto com identificador
    diferente, sem depósito; marcar remoção e conf_after. Se depth=0, todas as identidades e conteúdo preservados;
    se depth>0 mas depósito fica, mostrar mesma confirmação porque ponta final na mesma altura. Mostrar a antiga
    parte substituída como contorno ou na linha antes, nunca duas cadeias simultaneamente aceitas. Tabela estado
    econômico por fase: crédito_before, uso paid_equivalent, disponível available_before, inclusão chain_after,
    elegibilidade eligible_after, crédito sem lastro naquele depósito unbacked_credit, ajuste reversed_credit, saldo
    available_after e exposição remaining_exposure. Unidades sats e conversões em BTC, valores sem sinal de lucro/prejuízo.
    Cartão em destaque: não creditado vs crédito ainda respaldado vs depósito removido com crédito não usado ajustado
    vs depósito removido com uso residual; se não havia crédito, seleção used sem efeito, comunicar. Não desenhar
    probabilidade, “segurança %”, hora, relógio nem garantia de irreversibilidade. Em mobile blocos em duas linhas
    alinhadas com índices ou rolagem local, tabela acessível e rótulos.'
outputs:
- id: conf-after
  variable: conf_after
  label: Confirmações depois do evento
  unit: blocos
  decimals: 0
- id: credit-before
  variable: credit_before
  label: Crédito concedido antes do evento
  unit: sats
  decimals: 0
- id: paid-equivalent
  variable: paid_equivalent
  label: Uso irreversível equivalente antes do evento
  unit: sats
  decimals: 0
- id: chain-after
  variable: chain_after
  label: Depósito ainda incluído
  unit: sats
  decimals: 0
- id: eligible-after
  variable: eligible_after
  label: Valor elegível pelo critério após evento
  unit: sats
  decimals: 0
- id: available-before
  variable: available_before
  label: Crédito não utilizado antes do evento
  unit: sats
  decimals: 0
- id: unbacked-credit
  variable: unbacked_credit
  label: Crédito sem depósito na cadeia após evento
  unit: sats
  decimals: 0
- id: reversed-credit
  variable: reversed_credit
  label: Crédito não utilizado ajustado
  unit: sats
  decimals: 0
- id: available-after
  variable: available_after
  label: Saldo disponível após ajuste
  unit: sats
  decimals: 0
- id: exposure-btc
  variable: exposure_btc
  label: Exposição principal residual equivalente
  unit: BTC
  decimals: 8
behavior:
  update: Recalcular os oito blocos e as projeções de crédito em cada mudança. Nunca emitir pagamento, nem realmente
    reverter saldo. credit_use=used sem crédito tem efeito zero. Se cadeia muda fora do bloco de inclusão, confirmação
    permanece igual neste modelo de mesma altura. Se bloco de inclusão foi substituído, nunca manter conf positiva.
    Ausência de inclusão não garante status do mempool. Após perda da inclusão, ajuste do saldo não usado é hipotético;
    preservar exposição equivalente de contraprestação irreversível já entregue sem afirmar perda final. Reset volta
    ao padrão, comparar cenários sem acumular histórico.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: Use 2 confirmações, política 2, reorg profundidade 2, crédito utilizado.
  question: Por que o saldo interno não prova que o ativo foi entregue definitivamente?
  expected_insight: O bloco do depósito saiu da cadeia aceita; houve uso irreversível de 500.000 sats equivalentes,
    exposição residual 0,005 BTC.
- action: Mude política para 3 sem alterar os dois blocos observados.
  question: Qual a consequência nesse cenário?
  expected_insight: A exchange hipotética não havia creditado; uso zero, exposição zero apesar da remoção do depósito.
    Isso não define política ótima nem garantia universal.
- action: Com política 2 e 2 conf, mude profundidade a 1.
  question: Perdeu alguma confirmação nesse modelo?
  expected_insight: Não. O bloco do depósito permanece e o topo foi substituído por bloco da mesma altura; mantém
    duas confirmações e o crédito fica respaldado por inclusão.
- action: Na configuração padrão, use crédito não utilizado.
  question: Qual parte do crédito pode ser ajustada sob a hipótese?
  expected_insight: A totalidade de 500.000 sats ainda disponível, sem exposição principal residual no exemplo.
fallback:
  description: 'Padrão: janela 8, depósito no bloco 7 (2 confirmações); política 2 concede 500.000 sats; crédito
    inteiro usado. Reorg substitui blocos 7 e 8 por ramo sem depósito. Confirmações depois zero; valor incluído
    e elegível zero. Crédito anterior 500.000; saldo não usado zero; ajuste zero; exposição residual equivalente
    0,005 BTC. Não há estimativa de perda definitiva.'
  default_inputs:
    conf_before: 2
    credit_threshold: 2
    reorg_depth: 2
    credit_use: used
  default_outputs:
    deposit_slot: 7
    retained_slots: 6
    included_after: 0
    conf_after: 0
    credit_before: 500000
    paid_equivalent: 500000
    available_before: 0
    chain_after: 0
    eligible_after: 0
    unbacked_credit: 500000
    reversed_credit: 0
    remaining_exposure: 500000
    available_after: 0
    exposure_btc: 0.005
  alternative_text: Antes, a transação está no penúltimo bloco e foi creditada. Depois, os dois últimos blocos são
    substituídos e a transação não está na nova cadeia. O prestador já entregou a contraprestação e há exposição
    de 0,005 BTC equivalente, não necessariamente perda final.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      conf_before: 2
      credit_threshold: 2
      reorg_depth: 2
      credit_use: used
    expected:
      included_after: 0
      conf_after: 0
      credit_before: 500000
      paid_equivalent: 500000
      unbacked_credit: 500000
      remaining_exposure: 500000
    tolerance: 1.0e-06
  - name: not_yet_credited
    inputs:
      conf_before: 2
      credit_threshold: 3
      reorg_depth: 2
      credit_use: used
    expected:
      credit_before: 0
      paid_equivalent: 0
      conf_after: 0
      unbacked_credit: 0
      remaining_exposure: 0
    tolerance: 1.0e-06
  - name: retained
    inputs:
      conf_before: 2
      credit_threshold: 2
      reorg_depth: 1
      credit_use: used
    expected:
      deposit_slot: 7
      retained_slots: 7
      included_after: 1
      conf_after: 2
      eligible_after: 500000
      paid_equivalent: 500000
      remaining_exposure: 0
    tolerance: 1.0e-06
  - name: unused_credit_reversed
    inputs:
      conf_before: 2
      credit_threshold: 2
      reorg_depth: 2
      credit_use: unused
    expected:
      credit_before: 500000
      available_before: 500000
      reversed_credit: 500000
      remaining_exposure: 0
      available_after: 0
    tolerance: 1.0e-06
  - name: no_reorg
    inputs:
      conf_before: 8
      credit_threshold: 6
      reorg_depth: 0
      credit_use: unused
    expected:
      included_after: 1
      conf_after: 8
      credit_before: 500000
      available_after: 500000
      remaining_exposure: 0
    tolerance: 1.0e-06
  - name: all_replaced
    inputs:
      conf_before: 8
      credit_threshold: 6
      reorg_depth: 8
      credit_use: used
    expected:
      deposit_slot: 1
      retained_slots: 0
      included_after: 0
      conf_after: 0
      remaining_exposure: 500000
    tolerance: 1.0e-06
  - name: retained_short_policy
    inputs:
      conf_before: 1
      credit_threshold: 6
      reorg_depth: 0
      credit_use: used
    expected:
      conf_after: 1
      chain_after: 500000
      credit_before: 0
      eligible_after: 0
      paid_equivalent: 0
      remaining_exposure: 0
    tolerance: 1.0e-06
  invariants:
  - deposit_slot=9−conf_before; retained_slots=8−reorg_depth. included_after=1 se deposit_slot<=retained_slots;
    caso contrário zero. Se mantém depósito, conf_after=conf_before; se não, zero.
  - paid_equivalent+available_before=credit_before; eligible_after<=chain_after; credit_before<=deposit_sats; valores
    não negativos. Se removido, unbacked_credit=reversed_credit+remaining_exposure; sem remoção, ambos zero.
  - remaining_exposure>0 somente se crédito concedido, utilizado e depósito removido. Se credit_use=unused, exposição
    residual zero sob hipótese de ajuste. Saldo após ajuste nunca negativo.
  interactions:
  - Testar depth igual, inferior e superior a conf_before; depth 0 e 8; verificar reuso dos blocos.
  - Alterar credit_use sem crédito disponível; nenhuma contraprestação deve ser inventada.
  - Restaurar 2/2/2/used; esclarecer regras no gráfico, nos rótulos e tabela.
```

O laboratório não estima probabilidade de reorg, tempo de bloco, política real de exchange ou possibilidade de reversão. Ele demonstra por que um estado de crédito interno exige validação e reconciliação com a cadeia.

## 6. Custódia e contratos programáveis

### Controle direto versus saldo perante um prestador

Em custódia própria (*self-custody*), o usuário controla as credenciais exigidas para movimentar os ativos. Em custódia intermediada, um prestador pode administrar as chaves e contas em nome de clientes e manter registros próprios de titularidade e saldos, conforme o arranjo.

| Evento | On-chain | Registro de uma plataforma centralizada |
|---|---|---|
| Depósito externo | Transferência é incluída e vai se confirmando. | Prestador observa e reconhece crédito quando atende aos critérios internos. |
| Compra dentro da plataforma | Pode não existir transferência blockchain individual. | Negócio altera saldos/posições internas de clientes. |
| Saque para carteira externa | Prestador constrói, autoriza e transmite uma transferência; inclusão e confirmação dependem da rede. | Solicitação, eventual bloqueio, débito, aprovação e acompanhamento do saque. |

Um prestador pode manter ativos de vários clientes em carteiras omnibus e usar um ledger interno para individualizar direitos. Dispor de um endereço on-chain que contém determinado saldo não permite concluir, por si só, quais clientes possuem direitos econômicos sobre aquele saldo, quais outras obrigações o custodiante tem ou se o ativo está livre de ônus. Por isso, reconcile-se posição econômica, saldos internos e ativos/obrigações custodiados com o contexto apropriado, como na Aula 15.

*Hot wallets* operam com credenciais acessíveis a ambientes online para movimentação; *cold wallets* mantêm credenciais em ambientes isolados, conforme o desenho. Soluções de múltiplas assinaturas, aprovação e computação multipartidária (MPC) podem distribuir controle de autorização. São técnicas diferentes, não garantias de segurança ou solvência. Uma operação pode estar tecnicamente autorizada e ainda assim violar uma política interna.

### Smart contracts: o ledger também pode executar regras

Uma rede como Ethereum permite executar programas cujo estado e resultados são verificados segundo as regras da rede. Um *smart contract* pode, por exemplo, manter saldos de um token, implementar uma permissão de transferência ou administrar ativos em um mecanismo de troca.

O padrão ERC-20 define uma interface para tokens fungíveis em contratos: operações como consultar saldo, transferir e conceder permissões. A interface não obriga todos os tokens a ter o mesmo valor, número de casas decimais, risco ou política de emissão. Em particular, o símbolo de um token não é um identificador global; dois contratos podem usar o mesmo símbolo, e o mesmo ativo econômico pode ter representações diferentes em redes diferentes.

A programação em cadeia permite combinar funções de contratos em uma única transação, sob as regras de execução. Isso é uma das bases do ecossistema de finanças descentralizadas (DeFi). Uma transferência de token, uma troca e uma operação de empréstimo podem ser combinadas, mas um erro de código, uma permissão mal configurada, uma dependência de oráculo (fonte de informação externa) ou falha de governança pode ter efeito financeiro. Um contrato não verifica sozinho a existência de uma reserva fora da blockchain.

> **Quant Perspective —** Identifique ativos por rede e identificador nativo ou endereço de contrato; normalize a quantidade a partir das unidades inteiras e das casas decimais pertinentes. Registre o txid ou hash, saída ou índice do evento conforme a rede, e o bloco canônico correspondente. Não confunda a intenção submetida, a execução efetiva e os eventos resultantes. Trate reorgs e estados pendentes como parte da reconciliação, não como meros erros de comunicação.

## 7. Onde os ativos digitais são negociados?

Uma *centralized exchange* (CEX) normalmente opera sistemas centrais de execução, controle de risco e saldos, podendo manter um livro de ofertas e fornecer acesso por interfaces e APIs. A lógica de bid/ask, spread, profundidade, ordens e fills da Aula 04 continua válida. Também existem negociação bilateral/OTC, plataformas institucionais e outros ambientes.

Uma *decentralized exchange* (DEX) permite negociar por regras implementadas em protocolos, frequentemente mediante smart contracts. Nem toda DEX é AMM; há também modelos com livro de ordens, RFQ e outros mecanismos. Em um AMM (*automated market maker*), a liquidez pode ser fornecida por participantes que disponibilizam ativos em um pool, e a razão e quantidade dos estoques determinam preços executáveis segundo uma função explícita.

### Exemplo resolvido — O AMM de produto constante

Considere um pool hipotético com 1.000 TOK (token-base) e 100.000 USDx (token de cotação fictício, assumido igual a US$ 1 para valorar o exemplo). A regra idealizada, inicialmente sem taxa, é:

$$x\cdot y=k,\qquad p_0=\frac{y}{x}=100\text{ USDx/TOK}.$$

O preço $p_0$ é marginal, antes de uma ordem finita. Se um cliente entregar 10.000 USDx para comprar TOK, o estoque de USDx passa a 110.000 e o de TOK deve passar a:

$$x'=\frac{100.000.000}{110.000}\approx909,0909\text{ TOK}.$$

O cliente recebe cerca de 90,9091 TOK, a um preço médio de 110 USDx/TOK. O preço marginal após a troca vai para 121 USDx/TOK. O preço observado antes da negociação era 100; o preço médio de execução é maior porque o próprio consumo de liquidez move a relação entre reservas.

Se o pool fosse cinco vezes mais profundo nas duas moedas, mantendo exatamente a mesma proporção, a mesma compra de 10.000 USDx teria menor impacto. Se houver uma taxa de swap retida no pool, o mecanismo pode usar apenas o valor líquido da taxa para calcular a saída, mas incorporar a entrada bruta às reservas efetivas. A taxa reduz o valor obtido pelo tomador de liquidez e aumenta o produto real das reservas nessa versão simplificada.

```aqf-widget
schema_version: '1.0'
id: constant-product-amm
type: financial-simulator
title: Como tamanho e profundidade mudam o preço de um AMM?
learning_objective: Calcular saídas, preço médio, preço marginal pós-trade e efeito da taxa em um modelo de produto
  constante.
instruction: Escolha compra ou venda de TOK, tamanho da ordem, reservas e taxa de swap. Compare a execução com o
  preço marginal inicial e com a mesma ordem sem taxa.
data:
  kind: hypothetical
  base_asset: TOK (fictício)
  quote_asset: USDx (fictício, assume paridade USD para interpretação)
  initial_price_USDx_per_TOK: 100
assumptions:
- Pool fictício de produto constante com base TOK e cotação USDx, tratado como unidade equivalente a USD somente
  neste exemplo. x0=base_reserve e y0=100*x0, logo referência marginal inicial p0 sempre 100 USDx/TOK. Reservas
  variam proporcionalmente para separar profundidade do nível inicial de preço.
- 'Ordem expressa em USDx de referência: na compra, entregar exatamente order_notional USDx; na venda, entregar
  exatamente order_notional/100 TOK (contravalor à referência, não receita garantida). Operação integral e isolada
  sem outra mudança do pool; sem arredondamento discreto, gas, MEV, arbitragem, roteamento, taxas externas ou slippage
  de mudança de estado.'
- 'Modelo com fee em bps da moeda de entrada. Para calcular saída usar entrada líquida de fee: base_out=x0−k/(y0+quote_in*(1−f))
  na compra; quote_out=y0−k/(x0+base_in*(1−f)) na venda. A entrada bruta é incorporada às reservas efetivas e a
  fee permanece no pool; k_after>=k, estritamente maior para fee positiva. Não assumir que o produto real permanece
  constante quando há fee retida.'
- Preço médio usa valores brutos de entrada e efetivos de saída; valor marginal pós-troca = y_after/x_after, referência
  de reserva sem cobrar a taxa da próxima execução. Custo relativo à referência = diferença de valor do input bruto
  e output à marca inicial, em USDx; não é tarifa cobrada nem perda realizada pela mesa. Comparar com contrafactual
  sem taxa no mesmo tamanho/pool. Não reproduz lógica completa de qualquer versão de um protocolo real.
inputs:
- id: side
  label: Direção do tomador de liquidez
  type: select
  unit: lado
  options:
  - id: buy
    label: Comprar TOK com USDx
  - id: sell
    label: Vender TOK por USDx
  default: buy
- id: base_reserve
  label: Reserva inicial em TOK (USDx=100×TOK)
  type: slider
  unit: TOK
  min: 1000
  max: 5000
  step: 1000
  default: 1000
- id: order_notional
  label: Ordem em USDx de referência
  type: slider
  unit: USDx
  min: 1000
  max: 20000
  step: 1000
  default: 10000
- id: fee_bps
  label: Taxa sobre ativo de entrada
  type: slider
  unit: bps
  min: 0
  max: 50
  step: 10
  default: 0
model:
  definitions:
  - symbol: side
    unit: lado
    meaning: Direção cliente
  - symbol: base_reserve
    unit: TOK
    meaning: Reserva inicial da moeda-base
  - symbol: order_notional
    unit: USDx
    meaning: Valor bruto de entrada na compra; contravalor de TOK a p0 na venda
  - symbol: fee_bps
    unit: bps
    meaning: Taxa sobre entrada bruta
  - symbol: p0
    unit: USDx/TOK
    meaning: Preço marginal inicial
  - symbol: x0
    unit: TOK
    meaning: Reserva base inicial
  - symbol: y0
    unit: USDx
    meaning: Reserva quote inicial
  - symbol: k0
    unit: TOK×USDx
    meaning: Produto inicial
  - symbol: f
    unit: decimal
    meaning: Fee como fração de entrada
  - symbol: base_in
    unit: TOK
    meaning: Input bruto de TOK cliente→pool
  - symbol: quote_in
    unit: USDx
    meaning: Input bruto de USDx cliente→pool
  - symbol: base_fee
    unit: TOK
    meaning: Fee da entrada base
  - symbol: quote_fee
    unit: USDx
    meaning: Fee da entrada quote
  - symbol: net_base_in
    unit: TOK
    meaning: Input base usado na fórmula
  - symbol: net_quote_in
    unit: USDx
    meaning: Input quote usado na fórmula
  - symbol: base_out
    unit: TOK
    meaning: Saída TOK pool→cliente
  - symbol: quote_out
    unit: USDx
    meaning: Saída USDx pool→cliente
  - symbol: base_out_no_fee
    unit: TOK
    meaning: Saída TOK contrafactual sem taxa
  - symbol: quote_out_no_fee
    unit: USDx
    meaning: Saída USDx contrafactual sem taxa
  - symbol: x_after
    unit: TOK
    meaning: Reserva base após incorporar entrada bruta
  - symbol: y_after
    unit: USDx
    meaning: Reserva quote após incorporar entrada bruta
  - symbol: k_after
    unit: TOK×USDx
    meaning: Produto efetivo depois da troca
  - symbol: p_after
    unit: USDx/TOK
    meaning: Preço marginal sem fee da próxima troca
  - symbol: avg_price
    unit: USDx/TOK
    meaning: Preço médio exec com fee
  - symbol: avg_no_fee
    unit: USDx/TOK
    meaning: Preço médio contrafactual sem fee
  - symbol: client_base_flow
    unit: TOK
    meaning: Fluxo líquido da base para o cliente
  - symbol: client_quote_flow
    unit: USDx
    meaning: Fluxo líquido da cotação para o cliente
  - symbol: nominal_fee_value
    unit: USDx à referência
    meaning: Fee no ativo de entrada valorizada a p0
  - symbol: reference_cost
    unit: USDx
    meaning: Diferença entre input bruto e output valorizados a p0
  - symbol: curve_cost_no_fee
    unit: USDx
    meaning: Diferença de valor a p0 em contrafactual sem fee
  - symbol: fee_effect
    unit: USDx
    meaning: Custo adicional em relação ao contrafactual sem fee
  - symbol: avg_deviation_bps
    unit: bps
    meaning: Prêmio da média em compra ou desconto em venda relativo a p0, incluindo fee
  - symbol: k_growth_pct
    unit: '%'
    meaning: Crescimento do produto de reservas efetivas
  expressions:
  - target: p0
    formula: '100'
  - target: x0
    formula: base_reserve
  - target: y0
    formula: p0*x0
  - target: k0
    formula: x0*y0
  - target: f
    formula: fee_bps/10000
  - target: base_in
    formula: order_notional/p0 if side == 'sell' else 0
  - target: quote_in
    formula: order_notional if side == 'buy' else 0
  - target: base_fee
    formula: base_in*f
  - target: quote_fee
    formula: quote_in*f
  - target: net_base_in
    formula: base_in-base_fee
  - target: net_quote_in
    formula: quote_in-quote_fee
  - target: base_out
    formula: x0-k0/(y0+net_quote_in) if side == 'buy' else 0
  - target: quote_out
    formula: y0-k0/(x0+net_base_in) if side == 'sell' else 0
  - target: base_out_no_fee
    formula: x0-k0/(y0+quote_in) if side == 'buy' else 0
  - target: quote_out_no_fee
    formula: y0-k0/(x0+base_in) if side == 'sell' else 0
  - target: x_after
    formula: x0+base_in-base_out
  - target: y_after
    formula: y0+quote_in-quote_out
  - target: k_after
    formula: x_after*y_after
  - target: p_after
    formula: y_after/x_after
  - target: avg_price
    formula: quote_in/base_out if side == 'buy' else quote_out/base_in
  - target: avg_no_fee
    formula: quote_in/base_out_no_fee if side == 'buy' else quote_out_no_fee/base_in
  - target: client_base_flow
    formula: base_out-base_in
  - target: client_quote_flow
    formula: quote_out-quote_in
  - target: nominal_fee_value
    formula: quote_fee+base_fee*p0
  - target: reference_cost
    formula: -(client_quote_flow+client_base_flow*p0)
  - target: curve_cost_no_fee
    formula: quote_in-base_out_no_fee*p0 if side == 'buy' else base_in*p0-quote_out_no_fee
  - target: fee_effect
    formula: reference_cost-curve_cost_no_fee
  - target: avg_deviation_bps
    formula: 10000*(avg_price/p0-1) if side == 'buy' else 10000*(1-avg_price/p0)
  - target: k_growth_pct
    formula: 100*(k_after/k0-1)
visualization:
  kind: amm-reserve-curve
  layout: 'Painel de reservas: gráfico cartesiano de x reserva TOK (eixo X) e y reserva USDx (eixo Y) em escala
    linear, domínio X=[0,75*x0,1,25*x0] e Y=[0,75*y0,1,36*y0], unidade real e limites rotulados. Curva inicial y=k0/x
    com 101 amostras uniformemente espaçadas no domínio; marcador inicial (x0,y0); marcador real pós-troca (x_after,y_after);
    quando fee>0, desenhar também curva efetiva pós-troca y=k_after/x, tracejada e rótulo fee retida; não obrigar
    ponto final a cair na curva inicial. Com fee=0, única curva, rotular k inalterado. Seta entre os dois pontos
    indica direção do movimento, não trajetória contínua intranegócio. Linhas finas de projeção e valores em tabela;
    evitar sobreposição ou depender de hover; eixos reescalados proporcionalmente às reservas, rótulos em valores
    reais, comparação por cartões de preço/impacto. Painel de execução: fluxo bruto cliente→pool e saída pool→cliente
    com moedas separadas (não misturar TOK e USDx na mesma escala de barras). Comparar p0, avg_no_fee, avg_price
    e p_after em gráfico de barras/marcadores com eixo USDx/TOK fixo 60 a 150 e rótulo de preço de referência, média
    sem taxa, média efetiva, marginal posterior; explicitar que p_after não inclui fee da próxima execução. Se preços
    coincidirem manter rótulos/valores legíveis. Tabela reservas antes/depois de ambos ativos, produto antes/depois,
    fee em moeda de entrada (mostrar somente moeda aplicável), reference_cost, curve_cost_no_fee, fee_effect. Custo
    referente à marca, não receita garantida do pool. Desktop dois painéis, controles perto do gráfico; mobile empilhar.'
outputs:
- id: p0
  variable: p0
  label: Preço marginal inicial
  unit: USDx/TOK
  decimals: 4
- id: avg-price
  variable: avg_price
  label: Preço médio efetivo
  unit: USDx/TOK
  decimals: 4
- id: avg-no-fee
  variable: avg_no_fee
  label: Preço médio se fee zero
  unit: USDx/TOK
  decimals: 4
- id: p-after
  variable: p_after
  label: Preço marginal depois do swap
  unit: USDx/TOK
  decimals: 4
- id: client-base-flow
  variable: client_base_flow
  label: Fluxo de TOK do cliente (+ recebe)
  unit: TOK
  decimals: 6
- id: client-quote-flow
  variable: client_quote_flow
  label: Fluxo de USDx do cliente (+ recebe)
  unit: USDx
  decimals: 4
- id: avg-deviation-bps
  variable: avg_deviation_bps
  label: Prêmio/desconto médio contra referência
  unit: bps
  decimals: 2
- id: x-after
  variable: x_after
  label: Reserva TOK final
  unit: TOK
  decimals: 6
- id: y-after
  variable: y_after
  label: Reserva USDx final
  unit: USDx
  decimals: 4
- id: k-growth-pct
  variable: k_growth_pct
  label: Variação do produto efetivo
  unit: '%'
  decimals: 6
- id: nominal-fee-value
  variable: nominal_fee_value
  label: Valor da fee de entrada à referência
  unit: USDx
  decimals: 4
- id: reference-cost
  variable: reference_cost
  label: Custo relativo à referência
  unit: USDx
  decimals: 4
- id: curve-cost-no-fee
  variable: curve_cost_no_fee
  label: Custo relativo se fee zero
  unit: USDx
  decimals: 4
- id: fee-effect
  variable: fee_effect
  label: Acréscimo de custo ante caso sem fee
  unit: USDx
  decimals: 4
behavior:
  update: Recalcular pool inicial, execução e reservas posteriores a partir dos controles a cada alteração, sem
    acumular swaps. Em buy, order_notional é USDx entregue; em sell, o valor só determina TOK a entregar a partir
    de p0=100 e não garante esse valor de saída. Atualizar gráficos, tabela, fluxo e unidade de taxa juntos. Produto
    após taxa calculado pelas reservas reais, não impor k fixo após gross inflow com taxa. Não usar avg_price como
    p_after. Usar precisão integral no cálculo e arredondar somente na exibição (TOK 6 casas, preço 4). Rejeitar
    parâmetros fora do domínio, nunca criar divisão por zero. Não conectar à wallet, assinar ou executar swap.
  reset: true
  invalid_input: Rejeitar entrada não finita, fora de domínio, passo ou opção; indicar erro no controle e manter
    último estado válido. Não calcular com substituição silenciosa.
  persistence: false
experiments:
- action: 'Padrão: compra 10.000 USDx, 1.000 TOK iniciais, fee zero.'
  question: Por que preço médio é 110 e marginal final é 121, embora referência seja 100?
  expected_insight: Recebe 90,909091 TOK; pool perde TOK e recebe USDx, deslocando-se na curva. Uma ordem finita
    não executa inteira ao preço marginal.
- action: Aumente a reserva inicial para 5.000 TOK, sem mudar tamanho ou fee.
  question: O que acontece com o impacto?
  expected_insight: O preço marginal inicial fica 100; preço médio passa a 102 e marginal final a 104,04. Maior
    profundidade reduz o impacto para a mesma ordem.
- action: Volte à reserva 1.000 e altere side para venda, sem fee.
  question: Qual preço médio e direção da reserva?
  expected_insight: Vende 100 TOK, recebe 9.090,9091 USDx, média 90,9091. Pool recebe TOK e entrega USDx.
- action: 'Compra padrão: aumente fee a 30 bps.'
  question: O produto efetivo continua constante?
  expected_insight: Não. Recebe aproximadamente 90,661089 TOK, média 110,3009; a taxa de 30 USDx fica no pool e
    k_after>k0. O caso sem fee permanece referência comparativa.
fallback:
  description: 'Padrão: x0=1000, y0=100000, k=100000000, preço inicial 100. Compra entregando 10000 USDx sem fee
    recebe 90,9090909 TOK, preço médio 110. Reservas finais 909,090909 TOK e 110000 USDx; preço marginal final 121.
    Produto igual a k. Custo relativo a 100 USDx/TOK=909,090909 USDx; diferença média em relação à referência 1000
    bps.'
  default_inputs:
    side: buy
    base_reserve: 1000
    order_notional: 10000
    fee_bps: 0
  default_outputs:
    p0: 100
    x0: 1000
    y0: 100000
    k0: 100000000
    base_in: 0
    quote_in: 10000
    base_out: 90.9090909090909
    quote_out: 0
    x_after: 909.0909090909091
    y_after: 110000
    k_after: 100000000
    p_after: 121
    avg_price: 110
    avg_no_fee: 110
    client_base_flow: 90.9090909090909
    client_quote_flow: -10000
    reference_cost: 909.0909090909091
    curve_cost_no_fee: 909.0909090909091
    fee_effect: 0
    avg_deviation_bps: 1000
    k_growth_pct: 0
  alternative_text: Reserva de TOK cai e reserva de USDx sobe na mesma curva; o preço médio (110) situa-se entre
    a referência (100) e o preço marginal depois da troca (121).
validation:
  numerical_cases:
  - name: baseline
    inputs:
      side: buy
      base_reserve: 1000
      order_notional: 10000
      fee_bps: 0
    expected:
      base_out: 90.9090909090909
      avg_price: 110
      p_after: 121
      k_after: 100000000
      reference_cost: 909.0909090909091
    tolerance: 1.0e-06
  - name: sell_no_fee
    inputs:
      side: sell
      base_reserve: 1000
      order_notional: 10000
      fee_bps: 0
    expected:
      base_in: 100
      quote_out: 9090.90909090909
      avg_price: 90.9090909090909
      p_after: 82.64462809917356
      reference_cost: 909.0909090909091
      k_after: 100000000
    tolerance: 1.0e-06
  - name: deep_pool
    inputs:
      side: buy
      base_reserve: 5000
      order_notional: 10000
      fee_bps: 0
    expected:
      base_out: 98.03921568627452
      avg_price: 102
      p_after: 104.04
      reference_cost: 196.07843137254903
      k_after: 2500000000
    tolerance: 1.0e-06
  - name: fee_buy
    inputs:
      side: buy
      base_reserve: 1000
      order_notional: 10000
      fee_bps: 30
    expected:
      quote_fee: 30
      base_out: 90.66108938801491
      avg_price: 110.30090270812437
      avg_no_fee: 110
      p_after: 120.967
      reference_cost: 933.8910611985087
    tolerance: 1.0e-06
  - name: max_sell_fee
    inputs:
      side: sell
      base_reserve: 1000
      order_notional: 20000
      fee_bps: 50
    expected:
      base_in: 200
      base_fee: 1
      quote_out: 16597.164303586324
      p_after: 69.50236308034474
      avg_price: 82.98582151793161
      reference_cost: 3402.835696413678
    tolerance: 1.0e-06
  - name: max_buy_fee
    inputs:
      side: buy
      base_reserve: 1000
      order_notional: 20000
      fee_bps: 50
    expected:
      quote_fee: 100
      base_out: 165.97164303586322
      p_after: 143.88
      avg_price: 120.50251256281408
      reference_cost: 3402.835696413678
    tolerance: 1.0e-06
  - name: min_size_deep_sell
    inputs:
      side: sell
      base_reserve: 5000
      order_notional: 1000
      fee_bps: 0
    expected:
      quote_out: 998.003992015968
      avg_price: 99.8003992015968
      p_after: 99.60119680798084
      reference_cost: 1.996007984031936
    tolerance: 1.0e-06
  invariants:
  - x0>0,y0>0,x_after>0,y_after>0. Cliente recebe uma moeda e entrega outra, fluxos opostos e reservas conciliam
    x_after=x0−client_base_flow, y_after=y0−client_quote_flow.
  - 'Sem fee k_after=k0. Com fee positiva, k_after>k0; pós-troca virtual usando entrada líquida satisfaz k0 (compra:
    x_after*(y0+net_quote_in)=k0; venda: (x0+net_base_in)*y_after=k0).'
  - 'Compra: avg_price>=avg_no_fee>p0 e p_after>p0; venda: avg_price<=avg_no_fee<p0 e p_after<p0. Não exigir média
    efetiva entre p0 e p_after em todos os casos com fee, pois é taxa da entrada.'
  - reference_cost>=curve_cost_no_fee>0; fee_effect>=0 e fee_effect=0 se fee zero. Os pontos reais e curvas estão
    nos domínios definidos; preços exibidos entre 60 e 150.
  - Para mesma ordem, maior profundidade com mesmo p0 reduz desvio de execução, mantidas as outras hipóteses. A
    alteração de fee não altera as reservas iniciais.
  interactions:
  - Testar ambos os lados, fee zero e máxima, ordem máxima/profundidade mínima e vice-versa.
  - Conferir estado inicial e pós-troca nos gráficos, trajetória e curva pós-taxa distinta; se fee zero não duplicar
    curva.
  - Reset restaura buy/1000/10000/0. Alterar controles repetidamente não acumula swaps. Rótulos e tabelas acessíveis
    sem hover.
```

O AMM não cria liquidez do nada. Os provedores de liquidez disponibilizam capital e suportam risco de variação relativa dos ativos; taxas podem compensar parte desses riscos, sem garantia de lucro. O preço no pool pode divergir do preço em outros mercados. Arbitradores podem negociar essas diferenças e aproximar preços, mas arcando com taxas, impacto, custo de transferência e risco de execução. Mais adiante estudaremos estratégias quantitativas.

### A consequência para uma mesa de trading

Cripto é negociado em vários mercados, frequentemente com disponibilidade contínua, mas a infraestrutura de fiat, depósitos, saques e crédito de uma instituição pode seguir janelas próprias. O saldo em uma exchange pode não estar disponível em outra; uma diferença entre preços exibidos não é automaticamente arbitragem executável. Há riscos de custódia e crédito da plataforma, diferentes produtos e regras de margem, liquidez desigual e custos de movimentar fundos.

No ambiente on-chain, há ainda concorrência por inclusão, ordenação de transações e mudanças do estado entre a leitura de um preço e sua execução. Um sistema precisa considerar tanto o preço quanto o caminho pelo qual aquela troca se cumpre. A possibilidade de tratar etapas em uma mesma transação de contrato não garante atomicidade entre plataformas ou redes distintas.

## 8. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| Meu saldo bancário já é digital, logo é uma criptomoeda. | Nesta aula distinguimos registros eletrônicos tradicionais de ativos e transferências definidos/registrados por protocolos criptográficos. |
| A wallet guarda fisicamente as moedas. | Ela gerencia autorizações e acesso ao estado da rede. |
| Broadcast equivale a transferência definitiva. | É preciso verificar inclusão, resultado e finalização conforme a rede e os controles de crédito. |
| Se uma transação foi assinada, não pode haver tentativa de duplo gasto. | Assinaturas autorizam; a validação e o consenso coordenam a história em que os gastos são válidos. |
| Comprar BTC em uma CEX sempre gera um novo registro na Bitcoin. | Compras internas podem apenas atualizar o ledger da plataforma. |
| Preço marginal do AMM é preço garantido para qualquer quantidade. | A quantidade negociada altera o estoque e o preço médio de execução. |

## 9. Knowledge Check

```aqf-quiz
schema_version: '1.0'
id: lesson-knowledge-check
title: Teste sua compreensão
intro: Considere os cenários hipotéticos; não presuma acesso a uma blockchain ou cotação real. Use as unidades indicadas.
questions:
- id: asset-vs-network
  type: single-choice
  learning_objective: Distinguir rede, moeda nativa e token.
  prompt: Um contrato em Ethereum representa unidades de um token fungível. Qual afirmação é correta?
  options:
  - id: a
    label: Toda unidade desse token é automaticamente ETH.
  - id: b
    label: O token pode ter seu próprio estado e regras, distintos do ativo nativo ETH.
  - id: c
    label: Seu símbolo identifica necessariamente o contrato em todas as redes.
  answer:
    correct_ids:
    - b
    explanation: O ativo nativo e os estados de tokens mantidos por contratos são diferentes; identidade e direitos
      dependem da rede e do contrato.
  feedback:
    correct: Correto. O ativo nativo e os estados de tokens mantidos por contratos são diferentes; identidade e
      direitos dependem da rede e do contrato.
    incorrect: Distingua a infraestrutura e seu ativo nativo de tokens implementados sobre ela.
- id: utxo-change
  type: numeric
  learning_objective: Calcular o troco em satoshis.
  prompt: Uma entrada UTXO de 900.000 sats é usada para enviar 750.000 sats. A transação hipotética tem 150 vbytes
    e fee rate de 20 sat/vbyte. Quantos sats de troco são criados?
  answer:
    expected_value: 147000
    unit: sats
    tolerance: 1.0e-06
    explanation: Taxa 150×20=3.000 sats. Troco 900.000−750.000−3.000=147.000.
  feedback:
    correct: Correto. Taxa 150×20=3.000 sats. Troco 900.000−750.000−3.000=147.000.
    incorrect: Subtraia do valor total da entrada tanto a saída desejada quanto a taxa.
- id: consensus-double-spend
  type: single-choice
  learning_objective: Distinguir assinatura de consenso.
  prompt: Duas transações conflitantes têm assinaturas válidas para gastar a mesma UTXO. Por que a rede Bitcoin
    não deve incluir ambas como gastos válidos da mesma saída na história aceita?
  options:
  - id: a
    label: A validação de estado proíbe consumir duas vezes a mesma saída, e o consenso coordena a história válida
      aceita.
  - id: b
    label: Assinaturas tornam impossível criar duas transações conflitantes.
  - id: c
    label: A exchange escolhe qual será válida para toda a rede.
  answer:
    correct_ids:
    - a
    explanation: Uma assinatura válida não garante disponibilidade da entrada; validadores aplicam as regras de
      gasto e o consenso escolhe a história.
  feedback:
    correct: Correto. Uma assinatura válida não garante disponibilidade da entrada; validadores aplicam as regras
      de gasto e o consenso escolhe a história.
    incorrect: Considere autorização e disponibilidade do recurso como problemas diferentes.
- id: pending-reorg
  type: single-choice
  learning_objective: Interpretar risco de crédito condicionado a confirmações.
  prompt: Um depósito já creditado após duas confirmações deixa de existir na cadeia aceita depois de reorg. Qual
    conclusão é válida?
  options:
  - id: a
    label: É impossível, pois toda transação vista em um bloco é final.
  - id: b
    label: O ativo permanece necessariamente na carteira da exchange, pois ela já creditou.
  - id: c
    label: O intermediário precisa reconciliar o crédito interno; se ele foi utilizado irreversivelmente, pode haver
      exposição.
  answer:
    correct_ids:
    - c
    explanation: O registro da plataforma pode divergir do estado aceito da rede. A consequência econômica depende
      da política e do uso do crédito.
  feedback:
    correct: Correto. O registro da plataforma pode divergir do estado aceito da rede. A consequência econômica
      depende da política e do uso do crédito.
    incorrect: Não confunda inclusão, finalidade técnica e reconhecimento do saldo interno.
- id: cex-custody
  type: single-choice
  learning_objective: Distinguir negociação interna de transferência on-chain.
  prompt: Uma compra de token acontece entre dois clientes de uma CEX que mantém custódia e ledger internos. O que
    decorre necessariamente dessa execução?
  options:
  - id: a
    label: Uma nova transferência do token na blockchain para endereço próprio do comprador.
  - id: b
    label: Uma alteração dos registros econômicos da plataforma segundo as regras do negócio; uma transferência
      on-chain individual não é necessária.
  - id: c
    label: Uma mudança no protocolo de consenso.
  answer:
    correct_ids:
    - b
    explanation: A execução interna pode alterar direitos e saldos perante o prestador sem movimentar a carteira
      on-chain naquele instante.
  feedback:
    correct: Correto. A execução interna pode alterar direitos e saldos perante o prestador sem movimentar a carteira
      on-chain naquele instante.
    incorrect: Observe qual ledger foi atualizado pelo negócio.
- id: amm-output
  type: numeric
  learning_objective: Calcular quantidade de saída em produto constante.
  prompt: Um pool sem fee tem 100 TOK e 10.000 USDx. Cliente entrega 2.500 USDx. Usando xy=k e sem arredondamentos,
    quantos TOK recebe?
  answer:
    expected_value: 20
    unit: TOK
    tolerance: 1.0e-06
    explanation: k=1.000.000, nova reserva USDx=12.500, reserva TOK=80, saída=20 TOK.
  feedback:
    correct: Correto. k=1.000.000, nova reserva USDx=12.500, reserva TOK=80, saída=20 TOK.
    incorrect: Calcule a reserva final conservando o produto; a saída é a redução do estoque TOK.
- id: amm-price-average
  type: numeric
  learning_objective: Interpretar preço médio distinto do marginal.
  prompt: No cenário anterior (100 TOK, 10.000 USDx, compra de TOK com 2.500 USDx, sem fee), qual o preço médio
    em USDx por TOK?
  answer:
    expected_value: 125
    unit: USDx/TOK
    tolerance: 1.0e-06
    explanation: 2.500/20 = 125. Referência inicial 100 e marginal final 12.500/80=156,25 são conceitos distintos.
  feedback:
    correct: Correto. 2.500/20 = 125. Referência inicial 100 e marginal final 12.500/80=156,25 são conceitos distintos.
    incorrect: Divida o valor total efetivamente entregue pela quantidade total recebida, não pela reserva.
- id: cross-venue-risk
  type: single-choice
  learning_objective: Identificar restrições de execução entre mercados.
  prompt: Uma CEX mostra preço de TOK inferior ao de uma DEX. A mesa não tem inventário TOK para vender na DEX e
    depende de saque da CEX. Qual interpretação é correta?
  options:
  - id: a
    label: 'A diferença pode não ser realizável: disponibilidade, custo, prazo de transferência e mudança de preço
      importam.'
  - id: b
    label: Existe lucro garantido, porque o mercado cripto funciona continuamente.
  - id: c
    label: Como o símbolo coincide, todos os saldos estão automaticamente disponíveis em qualquer rede.
  answer:
    correct_ids:
    - a
    explanation: Preço exibido não garante execução coordenada e liquidação; antes de concluir arbitragem é necessário
      considerar instrumentos, reservas, custos e temporização.
  feedback:
    correct: Correto. Preço exibido não garante execução coordenada e liquidação; antes de concluir arbitragem é
      necessário considerar instrumentos, reservas, custos e temporização.
    incorrect: Diferencie observar spreads de conseguir executar e cumprir ambas as pernas.
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
- Gabarito b, 147000, a, c, b, 20, 125, a. Tolerância absoluta conforme respostas numéricas.
- Aceitar ponto ou vírgula decimal inequívoco com unidade explícita, campo vazio não equivale a zero.
- Gabarito e explicação somente após tentativa explícita, retry disponível; fallback e impressão com respostas separadas.
```

## 10. Key Takeaways

- Redes, ativos nativos e tokens são conceitos distintos. O valor econômico depende de oferta, demanda, direitos e utilidade, não só da tecnologia de registro.
- Autorizações criptográficas e consenso permitem atualizar o ledger; inclusão, resultado e finalidade são estados diferentes.
- No modelo UTXO, entradas são consumidas e novas saídas são criadas; no modelo de contas, transações atualizam o estado. Taxas remuneram recursos de rede.
- Custódia própria difere de saldo perante um intermediário. Um registro interno pode representar exposição financeira sem nova transferência on-chain.
- CEXs e DEXs possuem modelos de execução e riscos próprios. Num AMM de produto constante, a profundidade do pool determina o impacto de uma troca.
- Controle de identidade do ativo, unidades, confirmações e reconciliação é essencial para sistemas de trading e pagamentos com ativos digitais.

**Próxima aula — Stablecoins e infraestrutura de pagamentos:** conectaremos tokens com referência monetária, emissão/resgate, on-ramp e off-ramp, liquidez e tesouraria de pagamentos.

## 11. Referências

- Satoshi Nakamoto (2008). [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf), especialmente seções 2, 4, 5 e 11. Problema de duplo gasto, assinaturas, PoW e confirmações.
- Bitcoin Developer Guide. [Transactions](https://developer.bitcoin.org/devguide/transactions.html) e [Block Chain](https://developer.bitcoin.org/devguide/block_chain.html). UTXOs, troco, taxas e blocos. O simulador usa tamanhos virtuais fictícios, não políticas de relay ou estimativas atuais.
- Ethereum.org. [Accounts](https://ethereum.org/developers/docs/accounts/), [Transactions](https://ethereum.org/developers/docs/transactions/), [Gas and fees](https://ethereum.org/developers/docs/gas/). Estado, autorização, execução e taxas.
- Ethereum.org. [Proof-of-stake](https://ethereum.org/developers/docs/consensus-mechanisms/pos/) e [Gasper](https://ethereum.org/developers/docs/consensus-mechanisms/pos/gasper/). Incentivos, escolha de cadeia e finalização específica da rede.
- Ethereum Improvement Proposals. [EIP-20 — Token Standard](https://eips.ethereum.org/EIPS/eip-20). Interface de tokens fungíveis; não define os direitos econômicos de todos os tokens.
- Aramonte, S.; Huang, W.; Schrimpf, A. (2021). BIS, [DeFi risks and the decentralisation illusion](https://www.bis.org/publications/defi-risks-and-decentralisation-illusion), especialmente Box A sobre AMMs, liquidez e negociação descentralizada.
- Adams, H.; Zinsmeister, N.; Robinson, D. (2020). [Uniswap v2 Core](https://app.uniswap.org/whitepaper.pdf). Relação de produto constante e taxas; referência histórica, não descrição de todas as versões ou DEXs.

<!-- AUTHOR: Aula 16 v0.1.0. Design System 1.1.0, Lesson Specification e Lesson Template 2.0.0, schema técnico 1.0. Referências verificadas em 28/12/2026. Todas as cotações, UTXOs, regras de crédito e pools são exemplos hipotéticos; sem credenciais, conexão de wallet, transações reais ou recomendações de investimento. Nenhuma estimativa de probabilidade de reorg ou liquidez ao vivo. Markdown canônico para revisão, geração de HTML e QA visual pelo agente implementador. -->
