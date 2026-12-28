---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 1
week_title: "Market Foundations"
lesson_number: 1
lesson_id: "aqf-w01-l01"
title: "Fundamentos econômicos e formação de preços"
version: "0.2.1"
status: "draft"
guiding_question: "Por que o preço de um ativo sobe ou desce?"
prerequisites: []
learning_objectives:
  - "Explicar como escassez, custo de oportunidade e preços de reserva motivam escolhas e trocas."
  - "Interpretar oferta, demanda, equilíbrio e mudanças nas condições de mercado."
  - "Explicar como expectativas e informações influenciam preços financeiros."
  - "Explicar a formação do preço de negociação a partir das ofertas disponíveis no mercado."
estimated_minutes:
  guided_study: 35
  independent_reading: 65
  labs_and_exercises: 25
  review_or_mentoring: 30
next_lesson_id: "aqf-w01-l02"
tags: ["microeconomia", "oferta e demanda", "formação de preços", "price discovery"]
---

# Fundamentos econômicos e formação de preços

## 1. Motivação — O que faz um preço mudar?

Imagine que o preço de uma ação acabou de subir de R$ 100 para R$ 105. A empresa é a mesma. A quantidade de ações em circulação não mudou. E, para cada ação comprada naquele intervalo, houve exatamente uma ação vendida.

Então, por que o preço mudou?

É comum ouvir que um ativo subiu porque houve mais compras do que vendas. A frase captura uma intuição, mas não descreve corretamente o que aconteceu: toda negociação concluída tem um comprador e um vendedor. Precisamos entender as **condições em que essas duas pessoas aceitaram negociar**.

Nesta aula, vamos sair da lógica mais elementar de uma troca, passar pelo conceito de oferta e demanda e chegar a uma tela de mercado eletrônico. No caminho, entenderemos por que até uma informação que não altera nada fisicamente no presente pode mudar o preço de um ativo imediatamente.

Os exemplos desta aula são hipotéticos. Os preços e as quantidades foram escolhidos para facilitar a compreensão, não representam cotações reais.

## 2. Objetivos de aprendizagem

Ao final da aula, você será capaz de:

- Explicar como escassez, custo de oportunidade e preços de reserva motivam escolhas e trocas.
- Interpretar oferta, demanda, equilíbrio e mudanças nas condições de mercado.
- Explicar como expectativas e informações influenciam preços financeiros.
- Explicar a formação do preço de negociação a partir das ofertas disponíveis no mercado.

**Pré-requisitos:** nenhum conhecimento prévio de mercado financeiro.

## 3. Da escassez à troca

### Escassez e escolhas

Um estádio tem capacidade para 50 mil pessoas. Se 80 mil quiserem assistir à final de um campeonato, nem todas conseguirão entrar. O recurso é escasso em relação ao interesse por ele.

Escassez não significa necessariamente que exista pouca coisa em termos absolutos. Significa que os recursos disponíveis são limitados diante das necessidades e dos desejos de quem poderia utilizá-los. Dinheiro, tempo, espaço, energia e capacidade de produção são exemplos de recursos que não podemos usar indefinidamente.

O preço é uma das formas de coordenar quem vai utilizar um recurso escasso. Alguns torcedores pagarão R$ 200 por um ingresso, outros até R$ 1.000. Uma pessoa que não acompanha futebol talvez não pague absolutamente nada. O mesmo ingresso tem utilidades diferentes para cada pessoa.

E gastar R$ 200 no jogo implica abrir mão de outra maneira de usar esse dinheiro. O **custo de oportunidade** é o valor da melhor alternativa de que abrimos mão ao fazer uma escolha. Não é a soma de todas as alternativas descartadas.

Pense agora em uma empresa com R$ 10 mil em caixa que pode usar esse dinheiro para financiar um projeto ou mantê-lo em uma aplicação hipotética que lhe renderia R$ 1 mil em um ano.

- Se escolher o projeto, comprometerá os R$ 10 mil: esse é o desembolso inicial.
- Mesmo que não precise tomar dinheiro emprestado nem pagar juros, abrirá mão dos R$ 1 mil que poderia ganhar na aplicação: esse é o custo de oportunidade do capital durante o ano, considerando essa sua melhor alternativa comparável.

Se o projeto devolver os R$ 10 mil mais R$ 600 no fim do ano, haverá um ganho financeiro de R$ 600, mas ele ficará R$ 400 abaixo da alternativa. Isso não significa que a empresa registrou um prejuízo de R$ 400 em sua contabilidade; significa que, sob essas hipóteses, ganhou menos do que poderia.

> **Intuição** — Usar dinheiro próprio não significa usar capital sem custo econômico. Toda decisão deve ser compreendida em relação à melhor alternativa disponível, considerando prazo e risco comparáveis.

Essa mesma lógica explica, na próxima aula, por que receber R$ 100 hoje não é necessariamente equivalente a receber R$ 100 daqui a um ano.

### O que torna uma negociação possível?

Imagine que Ana queira comprar um ingresso. Ela está disposta a pagar até R$ 300. Bruno possui um ingresso, mas prefere vendê-lo caso receba pelo menos R$ 200.

Esses limites são seus **preços de reserva**: o maior preço que Ana aceita pagar e o menor preço que Bruno aceita receber.

| Preço da negociação | Ana aceita comprar? | Bruno aceita vender? |
|---:|:---:|:---:|
| R$ 180 | Sim | Não |
| R$ 250 | Sim | Sim |
| R$ 320 | Não | Sim |

Se negociarem a R$ 250, Ana paga R$ 50 a menos do que estava disposta a pagar e Bruno recebe R$ 50 a mais do que seu mínimo. Os dois ganham em relação às suas alternativas, ainda que tenham opiniões diferentes sobre quanto vale o ingresso.

O preço exato dentro desse intervalo dependerá da negociação e da existência de alternativas. É justamente a diversidade de interesses entre muitos compradores e vendedores que torna possível a formação de um mercado.

## 4. Oferta, demanda e equilíbrio

### Um mercado, duas perspectivas

Pense em um pequeno mercado de café torrado. Para simplificar, vamos supor que o café tenha a mesma qualidade e que todos negociem durante o mesmo dia.

Se o preço de um quilo for baixo, muitos compradores considerarão a compra atraente, mas poucos fornecedores estarão dispostos a vender. Se o preço for alto, a situação tende a se inverter: mais fornecedores querem vender, enquanto parte dos compradores desiste.

Podemos representar essas duas intenções coletivas em um único gráfico:

- **Demanda:** quantidade que os compradores estão dispostos a adquirir para cada preço, mantidas as demais condições. Em geral, quanto maior o preço, menor a quantidade demandada.
- **Oferta:** quantidade que os vendedores estão dispostos a disponibilizar para cada preço, mantidas as demais condições. Em geral, quanto maior o preço, maior a quantidade ofertada.

A relação não decorre de um comprador individual ou de um vendedor individual. Ela representa o conjunto de decisões possíveis naquele mercado.

| Preço por kg | Kg demandados por dia | Kg ofertados por dia | Intenções de negociação |
|---:|---:|---:|---|
| R$ 40 | 60 | 20 | Excesso de demanda |
| R$ 60 | 40 | 40 | Equilíbrio |
| R$ 80 | 20 | 60 | Excesso de oferta |

A R$ 40, os compradores gostariam de adquirir 60 kg, mas apenas 20 kg estão disponíveis. Quem não conseguir comprar pode oferecer um preço maior para tentar garantir seu café; vendedores também podem perceber que conseguem cobrar mais.

A R$ 80, os vendedores querem vender 60 kg, mas os compradores só querem 20 kg. Alguns vendedores podem reduzir o preço para encontrar compradores.

A R$ 60, as intenções de compra e venda coincidem em 40 kg. Esse é o **preço de equilíbrio** deste modelo. No gráfico, ele é a interseção entre as curvas; a coordenada horizontal indica a quantidade de equilíbrio.

Repare que falamos de quantidades que as pessoas *desejam* negociar, não de quantidades já negociadas. No primeiro cenário, se 20 kg forem vendidos, exatamente 20 kg terão sido comprados. Os outros 40 kg desejados não foram comprados.

### Quando muda o mercado, muda o equilíbrio

Até aqui, variamos apenas o preço. Agora, imagine dois acontecimentos independentes:

- Uma nova cafeteria começa a comprar café na região. Para o mesmo preço, haverá mais interesse em comprar. A **curva de demanda** se desloca.
- Uma boa colheita aumenta a disponibilidade de café. Para o mesmo preço, haverá mais café disponível. A **curva de oferta** se desloca.

A distinção é importante: uma mudança no próprio preço representa um movimento ao longo de uma curva existente. Uma alteração nas condições que determinam as intenções de compra ou venda modifica a curva.

```aqf-widget
schema_version: "1.0"
id: supply-demand-equilibrium
type: interactive-chart
title: "Explore o preço de equilíbrio"
learning_objective: "Distinguir movimentos ao longo das curvas de deslocamentos e interpretar os efeitos sobre preço e quantidade."
instruction: "Altere as condições de demanda e oferta, uma de cada vez. Compare o novo equilíbrio com o ponto de partida."
data:
  kind: hypothetical
  description: "Mercado diário fictício de café torrado, negociado por kg. As curvas são lineares no domínio didático."
assumptions:
  - "Café homogêneo, mercado competitivo simplificado, demais condições mantidas constantes."
  - "O resultado representa um equilíbrio teórico, não uma previsão de transações reais."
inputs:
  - {id: d, label: "Mudança na demanda", type: slider, unit: "BRL/kg", min: -20, max: 20, step: 5, default: 0}
  - {id: s, label: "Mudança na oferta", type: slider, unit: "BRL/kg", min: -20, max: 20, step: 5, default: 0}
model:
  definitions:
    - {symbol: Q, unit: "kg/dia", meaning: "Quantidade no eixo horizontal"}
    - {symbol: d, unit: "BRL/kg", meaning: "Deslocamento vertical da demanda; positivo significa mais demanda"}
    - {symbol: s, unit: "BRL/kg", meaning: "Redução vertical do preço de oferta; positivo significa mais oferta"}
    - {symbol: Pd, unit: "BRL/kg", meaning: "Preço na curva de demanda na quantidade Q"}
    - {symbol: Ps, unit: "BRL/kg", meaning: "Preço na curva de oferta na quantidade Q"}
    - {symbol: Qeq, unit: "kg/dia", meaning: "Quantidade de equilíbrio"}
    - {symbol: Peq, unit: "BRL/kg", meaning: "Preço de equilíbrio"}
  expressions:
    - {target: Pd, formula: "100 + d - Q"}
    - {target: Ps, formula: "20 - s + Q"}
    - {target: Qeq, formula: "(80 + d + s) / 2"}
    - {target: Peq, formula: "100 + d - Qeq"}
visualization:
  kind: cartesian
  x_axis: {label: "Quantidade", unit: "kg/dia", domain: [0, 80], scale: linear}
  y_axis: {label: "Preço", unit: "BRL/kg", domain: [0, 120], scale: linear}
  series:
    - {variable: Pd, label: "Demanda", color_token: blue, line: solid}
    - {variable: Ps, label: "Oferta", color_token: green, line: solid}
    - {formula: "100 - Q", label: "Demanda inicial", color_token: blue, line: dashed}
    - {formula: "20 + Q", label: "Oferta inicial", color_token: green, line: dashed}
  highlights:
    - {x: Qeq, y: Peq, label: "Equilíbrio atual", color_token: gold, guides_to_axes: true}
  layout: "Gráfico com linhas diretamente identificadas, projeções até os eixos, controles e duas métricas. Curvas tracejadas aparecem apenas quando a respectiva curva se afasta da inicial."
  reference: "Se houver mudança, marcar também o ponto inicial (40,60) com círculo vazado neutro, sem sobrepor rótulos."
outputs:
  - {id: price, variable: Peq, label: "Preço de equilíbrio", unit: "BRL/kg", decimals: 2}
  - {id: quantity, variable: Qeq, label: "Quantidade de equilíbrio", unit: "kg/dia", decimals: 0}
behavior:
  update: "A cada ajuste, recalcular as curvas, o marcador, as projeções e as duas métricas. Valores monetários em R$, rótulos de controles esclarecem que + aumenta demanda/oferta e − reduz. Mostrar antes/depois nas métricas usando estado inicial fixo 60 e 40."
  reset: true
  invalid_input: "Restringir ambos os controles ao domínio e passo definidos; não exibir resultado inválido."
  persistence: false
experiments:
  - action: "Aumente a demanda para +20, mantenha a oferta em 0."
    question: "O que acontece com preço e quantidade?"
    expected_insight: "O preço sobe de R$ 60 para R$ 70 e a quantidade de 40 para 50 kg."
  - action: "Restaure. Aumente a oferta para +20."
    question: "A quantidade também aumenta. Por que agora o preço cai?"
    expected_insight: "O preço cai para R$ 50 e a quantidade sobe para 50 kg, pois existe mais disponibilidade a cada preço."
  - action: "Mantenha a oferta em +20 e aumente a demanda para +20."
    question: "É possível o preço não mudar apesar de dois choques?"
    expected_insight: "Sim. Neste modelo simétrico o preço retorna a R$ 60 e a quantidade aumenta para 60 kg."
fallback:
  description: "No estado inicial, a demanda decrescente e a oferta crescente se cruzam em 40 kg/dia a R$ 60/kg. Mais demanda eleva a interseção ao longo da oferta; mais oferta reduz o preço ao longo da demanda."
  default_inputs: {d: 0, s: 0}
  default_outputs: {Peq: 60, Qeq: 40}
  alternative_text: "Tabela de referência: baseline (40 kg, R$ 60); demanda +20 (50, R$ 70); oferta +20 (50, R$ 50); ambas +20 (60, R$ 60)."
validation:
  numerical_cases:
    - {name: baseline, inputs: {d: 0, s: 0}, expected: {Peq: 60, Qeq: 40}, tolerance: 0.000001}
    - {name: demand_increase, inputs: {d: 20, s: 0}, expected: {Peq: 70, Qeq: 50}, tolerance: 0.000001}
    - {name: supply_increase, inputs: {d: 0, s: 20}, expected: {Peq: 50, Qeq: 50}, tolerance: 0.000001}
    - {name: both_increase, inputs: {d: 20, s: 20}, expected: {Peq: 60, Qeq: 60}, tolerance: 0.000001}
    - {name: both_decrease, inputs: {d: -20, s: -20}, expected: {Peq: 60, Qeq: 20}, tolerance: 0.000001}
    - {name: demand_rise_supply_fall, inputs: {d: 20, s: -20}, expected: {Peq: 80, Qeq: 40}, tolerance: 0.000001}
    - {name: demand_fall_supply_rise, inputs: {d: -20, s: 20}, expected: {Peq: 40, Qeq: 40}, tolerance: 0.000001}
  invariants:
    - "Pd(Qeq) = Ps(Qeq) = Peq; 20 <= Qeq <= 60 e 40 <= Peq <= 80 em todo o domínio."
    - "As curvas completas permanecem dentro dos eixos em todas as 81 combinações válidas dos sliders."
    - "Mais demanda com oferta fixa eleva Peq e Qeq; mais oferta com demanda fixa reduz Peq e eleva Qeq."
  interactions:
    - "Cada slider controla somente a sua curva e atualiza as métricas e a interseção de forma consistente."
    - "Linhas originais tracejadas e marcador inicial aparecem somente quando distintos do cenário atual."
    - "Restaurar recupera preço de R$ 60 e quantidade 40."
    - "Controles acessíveis por teclado, leitura de unidade e sem NaN/Infinity."
```

| Mudança isolada | Preço de equilíbrio | Quantidade de equilíbrio |
|---|:---:|:---:|
| Aumento da demanda | Sobe | Sobe |
| Redução da demanda | Cai | Cai |
| Aumento da oferta | Cai | Sobe |
| Redução da oferta | Sobe | Cai |

Esses resultados assumem curvas com as inclinações do exemplo e uma única mudança de cada vez. Se ambas se deslocarem simultaneamente, o resultado dependerá da intensidade das mudanças. Essa é a primeira lição importante para interpretar dados financeiros: **observar que um preço subiu não basta para identificar sua causa**.

## 5. Expectativas e informação — Por que o futuro muda o presente?

### Preços refletem o que esperamos que aconteça

Em mercados financeiros, compramos e vendemos ativos e contratos que muitas vezes dão direito a algo no futuro. Por isso, nossas expectativas sobre eventos ainda não realizados influenciam quanto estamos dispostos a pagar hoje.

Considere uma partida de futebol. Imagine um contrato hipotético que paga R$ 100 se o time A vencer e R$ 0 se não vencer (inclusive em caso de empate, conforme a regra fictícia). Para entender apenas a relação entre probabilidade e preço, vamos assumir que o preço-modelo corresponde ao pagamento esperado.

Antes do jogo, você atribui 50% de probabilidade à vitória de A. O valor estimado do contrato é R$ 50. Aos 60 minutos, A marca um gol. Ao incorporar o placar e o tempo restante, você passa a estimar uma probabilidade de vitória de 75%. O valor aumenta para R$ 75.

Observe que o contrato continua prometendo exatamente R$ 100 se A vencer. O pagamento possível não mudou. Ainda assim, o **valor estimado hoje** mudou porque sua percepção da probabilidade mudou.

```aqf-widget
schema_version: "1.0"
id: football-expectations
type: financial-simulator
title: "Uma informação muda o preço"
learning_objective: "Relacionar revisão de expectativas à revisão do valor de um contrato com pagamento futuro."
instruction: "Compare o cenário antes do jogo com o cenário após o gol. Ajuste a probabilidade estimada de vitória do time A e observe o valor-modelo."
data:
  kind: hypothetical
  payoff_win_BRL: 100
  payoff_nonwin_BRL: 0
  before_probability_percent: 50
  description: "Partida fictícia; início 0 × 0, cenário ilustrativo após o gol aos 60 minutos: 1 × 0 para A."
assumptions:
  - "O contrato fictício paga R$ 100 se A vencer e R$ 0 se não vencer. Seu valor neste exercício é o pagamento esperado."
  - "Probabilidades são escolhidas para fins didáticos, não previsões de futebol nem cotações de apostas reais."
inputs:
  - {id: p, label: "Probabilidade estimada de vitória de A após o gol", type: slider, unit: "%", min: 0, max: 100, step: 1, default: 75}
model:
  definitions:
    - {symbol: p, unit: "%", meaning: "Probabilidade no cenário posterior"}
    - {symbol: v0, unit: "BRL", meaning: "Valor-modelo anterior"}
    - {symbol: v, unit: "BRL", meaning: "Valor-modelo posterior"}
    - {symbol: delta, unit: "BRL", meaning: "Variação do valor-modelo"}
  expressions:
    - {target: v0, formula: "100 * 50 / 100"}
    - {target: v, formula: "100 * p / 100"}
    - {target: delta, formula: "v - v0"}
visualization:
  kind: comparison
  layout: "Dois cartões lado a lado (empilhados em mobile): antes do jogo 0×0, probabilidade 50%, valor R$ 50; após gol aos 60 min 1×0, probabilidade p%, valor v. Uma seta ou rótulo 'Nova informação: gol de A' conecta os cartões. Em cada cartão, barra horizontal de probabilidade com escala comum de 0 a 100%, texto junto à barra. Acima ou abaixo da comparação, indicar os dois pagamentos possíveis, iguais em ambos os cenários. Não simular placar em tempo real nem reproduzir interface de aposta."
  labels: ["Antes do jogo", "Após o gol", "Nova informação", "Valor-modelo"]
  comparison_baseline: {p: 50, v: 50}
outputs:
  - {id: after-value, variable: v, label: "Valor-modelo após o gol", unit: "BRL", decimals: 2}
  - {id: change, variable: delta, label: "Mudança no valor-modelo", unit: "BRL", decimals: 2}
behavior:
  update: "Ao ajustar p, atualizar somente o cartão posterior, sua barra, valor v e variação delta com sinal; o cenário anterior permanece imutável. Mostrar a expressão curta 'R$ 100 × [p]%'."
  reset: true
  invalid_input: "Aceitar apenas inteiros de 0 a 100."
  persistence: false
experiments:
  - action: "Ajuste a probabilidade posterior para 90%."
    question: "O pagamento prometido pelo contrato mudou?"
    expected_insight: "Não; a mudança de valor de R$ 50 para R$ 90 decorre somente da nova estimativa de probabilidade."
  - action: "Ajuste para 50%."
    question: "E se o evento não alterasse sua expectativa líquida de vitória?"
    expected_insight: "O valor-modelo não mudaria em relação ao cenário inicial."
fallback:
  description: "Antes: 50% e R$ 50. Depois do gol: cenário de 75% e R$ 75, diferença de +R$ 25; pagamento de R$ 100 em caso de vitória e R$ 0 caso contrário nos dois cenários."
  default_inputs: {p: 75}
  default_outputs: {v: 75, delta: 25}
  alternative_text: "Uma nova estimativa de probabilidade afeta o valor esperado, sem mudar o pagamento possível."
validation:
  numerical_cases:
    - {name: default, inputs: {p: 75}, expected: {v: 75, delta: 25}, tolerance: 0.000001}
    - {name: unchanged, inputs: {p: 50}, expected: {v: 50, delta: 0}, tolerance: 0.000001}
    - {name: lower_limit, inputs: {p: 0}, expected: {v: 0, delta: -50}, tolerance: 0.000001}
    - {name: higher_limit, inputs: {p: 100}, expected: {v: 100, delta: 50}, tolerance: 0.000001}
    - {name: higher_probability, inputs: {p: 90}, expected: {v: 90, delta: 40}, tolerance: 0.000001}
  invariants:
    - "v0 permanece em R$ 50; delta = v - v0."
    - "v pertence a [0,100]; um aumento de p de 1 ponto percentual eleva v em R$ 1."
    - "Pagamentos possíveis e placares ilustrativos não mudam quando o controle é alterado."
  interactions:
    - "O valor posterior, a barra e a variação respondem ao slider; reset retorna aos 75%."
    - "Barra do cenário anterior fixa; ambas usam a mesma escala; mostrar sinais e moeda."
```

No mercado de ações, o raciocínio é semelhante. Uma empresa que divulga um resultado melhor do que o esperado pode se valorizar porque o mercado passa a esperar resultados futuros melhores. Mas uma notícia aparentemente boa pode já estar incorporada às expectativas: o preço talvez pouco se altere ou até caia se a informação for pior do que o que os participantes esperavam.

O que importa não é apenas se a notícia é "boa" ou "ruim", mas **o quanto ela altera o que os participantes já acreditavam**.

### Nem todos enxergam a mesma informação

Imagine duas pessoas negociando um carro usado. O vendedor conhece melhor o histórico do carro. O comprador, por não saber se existe um problema oculto, talvez ofereça um preço menor.

Essa diferença entre o que cada participante sabe é chamada de **assimetria de informação**. Também existe no mercado financeiro: participantes podem ter dados, interpretações ou velocidades de atualização diferentes.

> **Quant Perspective** — No trading eletrônico, duas estratégias podem receber a mesma informação pública em instantes diferentes. Uma atualiza sua oferta de venda rapidamente; a outra ainda exibe um preço calculado com os dados anteriores. Com isso, uma oferta que era razoável há instantes pode se tornar desfavorável para quem a publicou. A velocidade de recebimento, processamento e atualização de informações pode ter relevância econômica.

Preços de mercados competitivos tendem a incorporar informações disponíveis à medida que participantes reagem e negociam. Isso não significa que sejam sempre corretos, nem que oportunidades desapareçam instantaneamente. Se um mesmo ativo estiver negociável simultaneamente a preços diferentes, participantes podem tentar explorar a diferença comprando mais barato e vendendo mais caro. Essa é a intuição que retomaremos ao estudar arbitragem.

## 6. O mercado em funcionamento — Como uma negociação produz um preço

### A história de uma ordem de compra

O gráfico de oferta e demanda explica a formação de preços em nível agregado. Mas em um mercado eletrônico, a execução acontece entre ordens específicas, em quantidades e preços discretos.

Imagine que você queira comprar ações de uma empresa fictícia e encontre três vendedores oferecendo ações em uma plataforma:

| Vendedor | Quantidade disponível | Preço pedido por ação |
|---|---:|---:|
| A | 2 | R$ 100 |
| B | 3 | R$ 101 |
| C | 5 | R$ 103 |

A plataforma tem também compradores interessados, mas que ainda não aceitaram pagar o preço dos vendedores. O mais disposto a pagar oferece R$ 99 por ação.

Se você quiser comprar **seis ações imediatamente**, não há seis ações à venda pelo menor preço. Você tem que consumir ofertas sucessivamente:

1. As duas ações de A custam R$ 100 cada: R$ 200.
2. As três ações de B custam R$ 101 cada: R$ 303.
3. Falta uma ação. Ela será comprada de C a R$ 103.

Você comprou seis ações por R$ 606 e pagou, em média, R$ 101 por ação.

Agora observe o mercado depois de suas compras. As ofertas de R$ 100 e R$ 101 desapareceram, e restam quatro ações de C a R$ 103.

O último preço, portanto, foi R$ 103.

### Veja o antes e o depois

```aqf-widget
schema_version: "1.0"
id: order-book-execution
type: financial-simulator
title: "Como uma ordem de compra consome o livro de ofertas"
learning_objective: "Entender o consumo de ofertas passivas, distinguir último preço, preço médio e preço disponível."
instruction: "Escolha quantas ações o comprador deseja adquirir imediatamente e observe as ofertas consumidas e remanescentes. Cada ajuste simula uma nova ordem sobre o livro inicial."
data:
  kind: hypothetical
  instrument: "Ação fictícia negociada em BRL"
  before_bids:
    - {price: 99, quantity: 4}
    - {price: 98, quantity: 6}
    - {price: 97, quantity: 8}
  before_asks:
    - {price: 100, quantity: 2}
    - {price: 101, quantity: 3}
    - {price: 103, quantity: 5}
  description: "Livro estático com três níveis de compra e três de venda."
assumptions:
  - "Compra com execução imediata nas ofertas de venda, da mais barata para a mais cara; não chegam novas ordens ou cancelamentos durante a simulação."
  - "Quantidade inteira de ações; há dez ações ofertadas no total. Exemplo sem taxas."
inputs:
  - {id: q, label: "Quantidade a comprar imediatamente", type: slider, unit: "ações", min: 1, max: 10, step: 1, default: 6}
model:
  definitions:
    - {symbol: q, unit: "ações", meaning: "Quantidade solicitada"}
    - {symbol: f1, unit: "ações", meaning: "Quantidade executada a R$ 100"}
    - {symbol: f2, unit: "ações", meaning: "Quantidade executada a R$ 101"}
    - {symbol: f3, unit: "ações", meaning: "Quantidade executada a R$ 103"}
    - {symbol: r1, unit: "ações", meaning: "Quantidade remanescente a R$ 100"}
    - {symbol: r2, unit: "ações", meaning: "Quantidade remanescente a R$ 101"}
    - {symbol: r3, unit: "ações", meaning: "Quantidade remanescente a R$ 103"}
    - {symbol: filled, unit: "ações", meaning: "Quantidade total comprada e vendida"}
    - {symbol: total, unit: "BRL", meaning: "Desembolso total"}
    - {symbol: average, unit: "BRL/ação", meaning: "Preço médio ponderado das execuções"}
    - {symbol: last, unit: "BRL/ação", meaning: "Preço da última execução desta ordem"}
    - {symbol: remaining, unit: "ações", meaning: "Quantidade total remanescente nas ofertas de venda"}
  expressions:
    - {target: f1, formula: "min(q, 2)"}
    - {target: f2, formula: "min(max(q - 2, 0), 3)"}
    - {target: f3, formula: "min(max(q - 5, 0), 5)"}
    - {target: filled, formula: "f1 + f2 + f3"}
    - {target: total, formula: "100 * f1 + 101 * f2 + 103 * f3"}
    - {target: average, formula: "total / filled"}
    - target: last
      algorithm: "Se f3 > 0, last = 103; senão, se f2 > 0, last = 101; senão last = 100."
    - {target: r1, formula: "2 - f1"}
    - {target: r2, formula: "3 - f2"}
    - {target: r3, formula: "5 - f3"}
    - {target: remaining, formula: "r1 + r2 + r3"}
visualization:
  kind: order-book
  layout: "Mercado TEMPO 1 (antes), bloco central de execuções, mercado TEMPO 2 (depois), na ordem esquerda→direita em desktop; em mobile, empilhar. Priorizar antes/depois com duas tabelas visuais alinhadas. Exibir vendas acima de compras, preços do melhor ao pior a partir da fronteira entre os lados. Use mesmo alinhamento, escala de quantidade e preços nos dois quadros. No quadro depois, mantenha níveis esgotados em tom neutro com quantidade 0 e rótulo 'esgotado', sem representá-los como cotações válidas."
  before_panel:
    bids: "R$ 99 × 4, R$ 98 × 6, R$ 97 × 8; melhor compra R$ 99."
    asks: "R$ 100 × 2, R$ 101 × 3, R$ 103 × 5; melhor venda R$ 100."
  execution_panel:
    sequence: "Renderizar linhas de execução apenas quando f_i>0, na ordem 100,101,103. Cada linha mostra preço × quantidade e subtotal. Pode usar barras segmentadas para as quantidades; indicar ordem 1, 2, 3 quando houver mais de uma execução."
  after_panel:
    bids: "Mesmos três níveis de compra e quantidades, pois a ordem consome apenas vendas."
    asks: "R$ 100 × r1, R$ 101 × r2, R$ 103 × r3. Destacar quantidade consumida (padrão/sinal) e disponível (preenchimento), com escala comum 0 a 8 ações."
    best_ask_rule: "Primeiro dentre 100,101,103 cuja quantidade r_i seja positiva. Se remaining=0, mostrar 'Nenhuma oferta de venda neste livro'; nunca mostrar preço zero ou R$ 103 como oferta remanescente."
  color_conventions: "Verde para compra (bid), vermelho discreto para venda (ask), com rótulos explícitos; dourado para execução. Exibir quantidades inteiras legíveis, não depender de cor."
  important: "Distinguir visualmente a oferta disponível da última execução e do preço médio. Não representar quantidade comprada como desprovida de uma contraparte."
outputs:
  - {id: filled, variable: filled, label: "Quantidade comprada = quantidade vendida", unit: "ações", decimals: 0}
  - {id: total, variable: total, label: "Total pago", unit: "BRL", decimals: 2}
  - {id: average, variable: average, label: "Preço médio pago", unit: "BRL/ação", decimals: 2}
  - {id: last, variable: last, label: "Último preço negociado", unit: "BRL/ação", decimals: 2}
behavior:
  update: "Toda mudança recalcula a ordem inteira sobre o mesmo livro inicial. Atualizar execuções, subtotais, níveis consumidos, quantidades remanescentes, melhor venda e métricas no mesmo ciclo. Quando remaining=0, mostrar mensagem clara de que não há mais venda disponível no exemplo; último preço e preço médio continuam válidos."
  reset: true
  invalid_input: "Restringir q a 1–10 ações inteiras; não extrapolar liquidez; evitar divisão por zero."
  persistence: false
experiments:
  - action: "Compre uma ação, depois três."
    question: "Por que o último preço pode ter mudado mesmo que a quantidade comprada seja igual à vendida?"
    expected_insight: "Com q=1 há execução apenas a R$ 100. Com q=3, esgotam-se as duas ações a R$ 100 e uma é comprada a R$ 101."
  - action: "Compre as dez ações."
    question: "Ainda existe algum preço disponível para comprar imediatamente?"
    expected_insight: "Não há mais oferta de venda no livro fictício. R$ 103 é o último preço negociado, não uma promessa de execução adicional."
fallback:
  description: "Antes: compras 4@R$ 99, 6@R$ 98, 8@R$ 97; vendas 2@R$ 100, 3@R$ 101, 5@R$ 103. Ordem de seis: 2@100 + 3@101 + 1@103. Depois: níveis de venda 100 e 101 esgotados; restam 4@103; compras intactas."
  default_inputs: {q: 6}
  default_outputs: {filled: 6, total: 606, average: 101, last: 103, remaining: 4, r1: 0, r2: 0, r3: 4}
  alternative_text: "O comprador consumiu seis ações por R$ 606, preço médio R$ 101; seis ações foram vendidas. Última execução R$ 103; restam quatro ações nesse preço."
validation:
  numerical_cases:
    - {name: one, inputs: {q: 1}, expected: {f1: 1, f2: 0, f3: 0, filled: 1, total: 100, average: 100, last: 100, r1: 1, r2: 3, r3: 5, remaining: 9}, tolerance: 0.000001}
    - {name: first_level, inputs: {q: 2}, expected: {f1: 2, f2: 0, f3: 0, filled: 2, total: 200, average: 100, last: 100, r1: 0, r2: 3, r3: 5, remaining: 8}, tolerance: 0.000001}
    - {name: second_level, inputs: {q: 3}, expected: {f1: 2, f2: 1, f3: 0, filled: 3, total: 301, average: 100.33333333333333, last: 101, r1: 0, r2: 2, r3: 5, remaining: 7}, tolerance: 0.000001}
    - {name: first_two_levels, inputs: {q: 5}, expected: {f1: 2, f2: 3, f3: 0, filled: 5, total: 503, average: 100.6, last: 101, r1: 0, r2: 0, r3: 5, remaining: 5}, tolerance: 0.000001}
    - {name: baseline, inputs: {q: 6}, expected: {f1: 2, f2: 3, f3: 1, filled: 6, total: 606, average: 101, last: 103, r1: 0, r2: 0, r3: 4, remaining: 4}, tolerance: 0.000001}
    - {name: all_liquidity, inputs: {q: 10}, expected: {f1: 2, f2: 3, f3: 5, filled: 10, total: 1018, average: 101.8, last: 103, r1: 0, r2: 0, r3: 0, remaining: 0}, tolerance: 0.000001}
  invariants:
    - "filled = q = quantidade vendida; filled + remaining = 10."
    - "Cada f_i + r_i corresponde à quantidade inicial no nível i; nenhuma quantidade negativa."
    - "average está entre R$ 100 e last; last e average não diminuem quando q aumenta."
    - "A ordem não modifica níveis de compra; nenhum nível consumido integralmente é cotação disponível."
  interactions:
    - "q=1: melhor venda remanescente R$ 100; q=2: R$ 101 embora last=100; q=5: R$ 103 embora last=101; q=10: nenhuma oferta."
    - "Alterar e restaurar q não acumula negócios; default q=6 deve repetir fielmente o caso em prosa."
    - "Comparação antes/depois conserva preços e quantidades com rótulos legíveis em desktop e mobile."
```

> **Intuição** — Não houve mais ações compradas do que vendidas. O preço avançou durante a execução porque o comprador consumiu as ofertas disponíveis a preços progressivamente maiores. Ele priorizou executar imediatamente, em vez de esperar por um preço menor.

### Agora, o vocabulário do mercado

O conjunto das ofertas de compra e venda disponíveis em um mercado eletrônico é chamado de **livro de ofertas** (*order book*). A partir da situação inicial do exemplo:

| Termo | Significado | Exemplo inicial |
|---|---|---|
| Bid | Oferta de compra; o maior preço disponível é o melhor *bid*. | R$ 99 |
| Ask | Oferta de venda; o menor preço disponível é o melhor *ask*. | R$ 100 |
| Spread | Diferença entre o melhor ask e o melhor bid | R$ 1 |
| Profundidade (*depth*) | Quantidade disponível em cada nível de preço | 2 ações a R$ 100; 3 a R$ 101; 5 a R$ 103 |

O comprador que aceita negociar imediatamente com os vendedores disponíveis é o **agressor** da negociação. Os vendedores que já tinham colocado suas ofertas no livro fornecem liquidez para a execução. O contrário também acontece: um vendedor que deseja vender imediatamente pode aceitar as ofertas de compra existentes e consumir os níveis do lado comprador, do preço mais alto para os menores.

O exemplo mostra três preços diferentes, todos úteis:

- **Último preço negociado:** R$ 103. Informa a transação mais recente.
- **Preço médio da sua execução:** R$ 101. Informa quanto você efetivamente pagou, em média.
- **Preço disponível para comprar mais:** R$ 103 no cenário das seis ações. É a melhor oferta de venda remanescente, naquele instante e para até quatro ações.

O último preço e o disponível coincidiram neste caso, mas isso não é uma regra. Se você tivesse comprado apenas duas ações, o último preço seria R$ 100 e o próximo ask seria R$ 101.

O preço de um ativo vai sendo descoberto por esse processo de revisão de ofertas e realização de negócios (*price discovery*). Uma negociação grande pode deslocar temporariamente os preços observados, mesmo sem mudança nas expectativas de longo prazo. Ofertas também podem ser inseridas ou canceladas sem que ocorra uma transação.

### O mesmo mecanismo em situações diferentes

| Situação hipotética | O que pode acontecer nas ofertas? | O que observar |
|---|---|---|
| Uma empresa anuncia lucros maiores que o esperado | Compradores aceitam pagar mais; vendedores podem elevar os preços pedidos. | Revisão de expectativas. |
| Um investidor precisa vender uma posição rapidamente | Consome as ofertas de compra, da mais alta para as mais baixas. | A execução pode ocorrer a preços menores sem notícia sobre a empresa. |
| Muitos vendedores retiram suas ofertas durante uma divulgação | Reduz-se a quantidade disponível para comprar a cada nível. | A próxima compra pode custar mais, mesmo antes de ocorrer um negócio. |

São mecanismos possíveis, não previsões. Para interpretar uma oscilação de preço, o quant precisa conhecer, quando disponíveis, as informações que chegaram, as ofertas e as transações que ocorreram. O livro de ofertas é um retrato local e momentâneo de intenções de negociação, não a totalidade das curvas econômicas de demanda e oferta.

## 7. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| "Quando o preço sobe, a demanda necessariamente aumentou." | O preço pode subir mesmo com a demanda inalterada, por exemplo, se a oferta diminuir. |
| "Uma notícia boa sempre faz o preço subir." | O efeito depende da diferença entre a notícia e as expectativas que já estavam incorporadas. |
| "Houve mais ações compradas do que vendidas." | A quantidade executada é necessariamente igual nos dois lados. Investigue quem aceitou os preços disponíveis e quanta liquidez havia. |
| "O último preço é o preço pelo qual consigo comprar qualquer quantidade." | A execução depende das ofertas disponíveis e de suas quantidades. |
| "O preço observado revela o valor verdadeiro do ativo." | Ele é resultado das condições e informações presentes em uma negociação; pode mudar à medida que essas condições mudam. |

## 8. Knowledge Check

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Teste sua compreensão"
intro: "Tente responder com base nos mecanismos da aula antes de consultar as explicações."
questions:
  - id: reserve-prices
    type: single-choice
    learning_objective: "Interpretar preços de reserva."
    prompt: "Uma compradora pagaria até R$ 120 por um livro. Um vendedor aceitaria pelo menos R$ 90. Qual preço torna a troca voluntária possível?"
    options:
      - {id: a, label: "R$ 85"}
      - {id: b, label: "R$ 105"}
      - {id: c, label: "R$ 130"}
      - {id: d, label: "Somente R$ 120"}
    answer:
      correct_ids: [b]
      explanation: "R$ 105 está entre R$ 90 e R$ 120: atende aos dois preços de reserva. Não há necessidade de o preço ser exatamente o limite de um dos participantes."
    feedback:
      correct: "Isso. Os dois podem ganhar em relação às suas alternativas."
      incorrect: "Procure um preço que a compradora aceite pagar e que o vendedor aceite receber."
  - id: opportunity-cost
    type: single-choice
    learning_objective: "Interpretar o custo de oportunidade do capital próprio."
    prompt: "Uma empresa emprega R$ 20 mil de recursos próprios num projeto que devolve o capital e R$ 800 ao fim de um ano. Sua melhor alternativa comparável renderia R$ 1.200 no mesmo prazo. O que podemos concluir?"
    options:
      - {id: a, label: "O projeto gerou prejuízo contábil de R$ 400."}
      - {id: b, label: "Seu ganho foi R$ 400 inferior ao da melhor alternativa, embora tenha obtido ganho de R$ 800."}
      - {id: c, label: "Não existe custo de oportunidade porque a empresa não tomou empréstimo."}
    answer:
      correct_ids: [b]
      explanation: "Os R$ 1.200 são o rendimento sacrificado; R$ 800 − R$ 1.200 = −R$ 400 é a diferença econômica em relação à alternativa. Não é um prejuízo contábil automático."
    feedback:
      correct: "Exatamente. O capital próprio também tem custo de oportunidade."
      incorrect: "Compare os ganhos das duas alternativas no mesmo prazo, sem confundir a diferença com desembolso ou prejuízo contábil."
  - id: curve-shift
    type: single-choice
    learning_objective: "Interpretar deslocamentos e movimentos ao longo de curvas."
    prompt: "Uma quebra de safra reduz a quantidade de café que os produtores disponibilizam a cada preço. Com demanda decrescente inalterada e oferta crescente, qual efeito esperamos no equilíbrio?"
    options:
      - {id: a, label: "O preço e a quantidade caem."}
      - {id: b, label: "A demanda se desloca e o preço cai."}
      - {id: c, label: "O preço sobe e a quantidade cai."}
      - {id: d, label: "O preço e a quantidade sobem."}
    answer:
      correct_ids: [c]
      explanation: "A curva de oferta se desloca para a esquerda: menor quantidade a cada preço. O novo equilíbrio encontra-se mais acima e à esquerda sobre a mesma curva de demanda."
    feedback:
      correct: "Correto. A escassez relativa aumentou."
      incorrect: "Mantenha a demanda fixa. Imagine o deslocamento da oferta e acompanhe a nova interseção."
  - id: expectations
    type: single-choice
    learning_objective: "Distinguir notícia de revisão de expectativas."
    prompt: "Uma empresa anuncia lucro de R$ 80 milhões, maior que no ano anterior. O mercado esperava R$ 100 milhões. Por que sua ação poderia cair?"
    options:
      - {id: a, label: "O lucro cresceu, então a ação não poderia cair."}
      - {id: b, label: "O resultado foi inferior ao que o mercado esperava."}
      - {id: c, label: "O número de ações compradas necessariamente foi menor que o de vendidas."}
    answer:
      correct_ids: [b]
      explanation: "Um resultado pode ser favorável em relação ao passado e desfavorável em relação às expectativas que orientavam o preço. A direção não é garantida; outros fatos também importam."
    feedback:
      correct: "Isso: a surpresa em relação à expectativa pode importar mais que a comparação histórica."
      incorrect: "Compare o anúncio não apenas com o lucro anterior, mas com o que o mercado já esperava."
  - id: football-price
    type: numeric
    learning_objective: "Relacionar probabilidade e valor esperado sob a hipótese da aula."
    prompt: "No contrato fictício que paga R$ 100 em caso de vitória e R$ 0 nos demais casos, a probabilidade estimada passa de 75% para 40%. Qual é o novo valor-modelo em reais?"
    answer:
      expected_value: 40
      unit: "BRL"
      tolerance: 0.01
      explanation: "Sob a hipótese da aula, o valor é o pagamento esperado: 40% de R$ 100, ou R$ 40."
    feedback:
      correct: "Correto. O possível pagamento não mudou; mudou a expectativa."
      incorrect: "Calcule o valor esperado com a nova probabilidade, não a variação em relação ao valor anterior."
  - id: information-asymmetry
    type: single-choice
    learning_objective: "Relacionar atualização de informação e ofertas em trading eletrônico."
    prompt: "Uma informação relevante acaba de tornar o ativo mais desejado. Uma estratégia ainda mantém uma oferta de venda pelo preço anterior. O que pode ocorrer?"
    options:
      - {id: a, label: "A oferta antiga é automaticamente impossível de executar."}
      - {id: b, label: "Outra pessoa pode aceitar o preço antigo antes de a estratégia conseguir atualizá-lo."}
      - {id: c, label: "A informação só afeta o preço quando a quantidade total de ativos em circulação muda."}
    answer:
      correct_ids: [b]
      explanation: "Enquanto uma oferta válida a um preço anterior permanece disponível, outro participante pode aceitá-la. A velocidade de atualização tem consequência econômica."
    feedback:
      correct: "Isso explica por que receber e processar a informação em tempo hábil importa."
      incorrect: "Considere a diferença de tempo entre receber a informação e atualizar a oferta efetivamente disponível."
  - id: book-average
    type: numeric
    learning_objective: "Calcular preço médio executado a partir das ofertas disponíveis no livro fictício."
    prompt: "Um livro oferece 2 ações a R$ 100, 3 a R$ 101 e 5 a R$ 103. Você compra quatro ações imediatamente, da oferta mais barata para a mais cara. Qual é o preço médio em R$/ação?"
    answer:
      expected_value: 100.5
      unit: "BRL/ação"
      tolerance: 0.005
      explanation: "Duas ações a R$ 100 e duas a R$ 101 custam R$ 402 no total. O preço médio é R$ 402 ÷ 4 = R$ 100,50; o último preço é R$ 101."
    feedback:
      correct: "Correto. O preço médio depende das quantidades de cada execução."
      incorrect: "Consuma primeiro o nível de R$ 100, depois o de R$ 101; divida o valor efetivamente pago pelo número de ações."
  - id: remaining-ask
    type: single-choice
    learning_objective: "Distinguir último preço de preço disponível e igualdade de volume."
    prompt: "No mesmo livro (2 ações a R$ 100, 3 a R$ 101 e 5 a R$ 103), uma nova ordem compra exatamente cinco ações sobre o estado inicial. Sem outras alterações, qual afirmação é verdadeira?"
    options:
      - {id: a, label: "Último preço R$ 101; melhor oferta de venda R$ 103; cinco ações vendidas."}
      - {id: b, label: "Último preço R$ 103; melhor oferta de venda R$ 101; cinco ações vendidas."}
      - {id: c, label: "Último preço R$ 101; cinco ações compradas, mas apenas duas vendidas."}
    answer:
      correct_ids: [a]
      explanation: "A ordem consome os dois primeiros níveis integralmente. A última execução ocorreu a R$ 101 e o próximo ask é R$ 103. Cinco compras correspondem a cinco vendas."
    feedback:
      correct: "Exatamente. Última transação e próxima oferta disponível são conceitos distintos."
      incorrect: "Reveja o estado do livro depois de consumir 2 + 3 ações. Toda execução tem as duas pontas."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "Aceitar somente b, b, c, b, 40 (tolerância absoluta 0,01), b, 100,50 (tolerância absoluta 0,005) e a, respectivamente."
  - "Campos numéricos aceitam ponto ou vírgula decimal sem ambiguidades; campo vazio não é zero e não exibe solução antes de tentativa."
  - "Cada pergunta tem confirmação explícita; somente após tentativa mostrar feedback e explicação correspondente; permitir nova tentativa."
  - "Alternativas não sinalizam o gabarito antecipadamente. Fallback e impressão separam perguntas e respostas."
```

## 9. Key Takeaways

- Escassez impõe escolhas, e o valor da melhor alternativa sacrificada é o custo de oportunidade. Uma troca ocorre quando as disposições a comprar e vender são compatíveis.
- Oferta e demanda descrevem intenções a diferentes preços; o equilíbrio é a interseção dessas intenções.
- Um choque pode alterar as condições de mercado e deslocar as curvas. O preço sozinho não identifica a causa.
- Expectativas e informações influenciam quanto as pessoas aceitam pagar por um ativo hoje.
- O preço de negociação depende das ofertas disponíveis e de quem as aceita. Último preço, melhor oferta e preço médio podem ser diferentes.

**Próxima aula — Moeda, juros e valor do dinheiro no tempo:** vamos entender por que receber dinheiro hoje é economicamente diferente de receber a mesma quantia no futuro.

## 10. Referências

- OpenStax. *Principles of Economics 3e*. [Capítulo 2 — Choice in a World of Scarcity](https://openstax.org/books/principles-economics-3e/pages/2-key-concepts-and-summary) e [Capítulo 3 — Demand and Supply](https://openstax.org/books/principles-economics-3e/pages/3-introduction-to-demand-and-supply). Escassez, escolhas, oferta, demanda e equilíbrio; a [seção 3.2](https://openstax.org/books/principles-economics-3e/pages/3-2-shifts-in-demand-and-supply-for-goods-and-services) aprofunda deslocamentos.
- Harris, Larry. *Trading and Exchanges: Market Microstructure for Practitioners*. Oxford University Press, 2002. [Obra e sumário](https://academic.oup.com/book/52292). Ordens, execução e informação; leitura complementar especialmente útil para as próximas aulas de microestrutura.
- Akerlof, George A. *The Market for “Lemons”: Quality Uncertainty and the Market Mechanism*. QJE, 1970. [DOI](https://doi.org/10.2307/1879431). Fundamento clássico de assimetria de informação.
- Fama, Eugene F. *Efficient Capital Markets: A Review of Theory and Empirical Work*. Journal of Finance, 1970. [DOI](https://doi.org/10.1111/j.1540-6261.1970.tb00518.x). Aprofundamento opcional sobre incorporação de informações aos preços.
- Investor.gov (SEC). [Understanding Order Types](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-14). Referência introdutória sobre ordens a mercado e limitadas; as regras concretas variam conforme o mercado.

<!-- AUTHOR: Revisão 0.2.1: refinamento localizado de custo de oportunidade após aprovação pedagógica da v0.2.0; inclui uma questão adicional. Baseado no segundo ciclo de piloto, conforme Lesson Specification 2.0.0 e Design System 1.1.0; schema técnico 1.0. Escopo: manter ementa e foco econômico; remover elasticidade, formalização autônoma, exercícios independentes e antecipações desnecessárias. Referências reutilizadas da v0.1.0, verificadas na preparação da primeira versão; dados e cenários inteiramente hipotéticos. As estimativas de tempo são indicativas e incluem leitura complementar e discussão. Widgets especificados, não implementados. -->
