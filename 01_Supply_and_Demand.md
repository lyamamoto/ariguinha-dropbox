---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 1
week_title: "Market Foundations"
lesson_number: 1
lesson_id: "aqf-w01-l01"
title: "Fundamentos econômicos e formação de preços"
version: "0.1.0"
status: "draft"
guiding_question: "Por que o preço de um ativo sobe ou desce?"
prerequisites: []
learning_objectives:
  - "Explicar como escassez, custo de oportunidade, incentivos e preços de reserva motivam trocas."
  - "Distinguir demanda e oferta, movimento ao longo de uma curva e deslocamento de uma curva."
  - "Calcular e interpretar o equilíbrio de mercado, os efeitos de choques e a elasticidade-preço."
  - "Explicar como expectativas, assimetria de informação e novas informações afetam a formação de preços."
  - "Distinguir equilíbrio econômico, eficiência informacional e descoberta de preços em mercados financeiros."
  - "Traduzir um problema de formação de preços em um modelo computacional simples, testável e com limitações explícitas."
estimated_minutes:
  guided_study: 60
  independent_reading: 60
  labs_and_exercises: 90
  review_or_mentoring: 30
next_lesson_id: "aqf-w01-l02"
tags: ["microeconomia", "equilíbrio", "elasticidade", "eficiência informacional", "price discovery"]
---

# Fundamentos econômicos e formação de preços

**Pergunta norteadora:** por que o preço de um ativo sobe ou desce?

Imagine abrir uma tela de mercado e observar o preço de um ativo subir de 100 para 105 em poucos segundos. O ativo não mudou de identidade. Não foi necessariamente produzido mais valor naquele instante. A oferta total de ativos em circulação pode continuar exatamente igual. Ainda assim, alguém aceitou pagar um preço maior.

O que mudou? Os compradores se tornaram mais dispostos a pagar? Os vendedores passaram a exigir mais? Surgiu uma informação relevante? Uma parte da liquidez desapareceu? Talvez não exista uma única resposta.

Nesta primeira aula, vamos construir a intuição necessária para distinguir essas hipóteses e entender por que **formação de preços é um problema econômico, informacional e computacional ao mesmo tempo**.

Todos os mercados, preços, agentes e dados numéricos apresentados nos exemplos e laboratórios são hipotéticos. Usaremos UM para unidade monetária e u para unidade do bem ou ativo. Nenhum exemplo é uma orientação para negociar um ativo real.

## 1. Motivação — O que existe por trás de um preço?

Pense em um show com 1.000 ingressos e 2.000 pessoas interessadas. O espaço físico é limitado. Se todos desejam assistir ao show, alguém ficará sem ingresso.

Se o ingresso custa 50 UM, pode haver mais compradores dispostos a pagar do que ingressos disponíveis. Se custa 1.000 UM, muitos compradores poderão desistir. Ao variar o preço, alteramos quem está disposto a comprar, mas não necessariamente a capacidade física do local.

Agora imagine que o evento foi anunciado há meses, mas um artista muito aguardado acaba de confirmar presença. A capacidade do local continua igual, porém o interesse por ingressos aumenta. É possível que o preço suba antes que ocorra qualquer mudança na oferta de lugares.

O preço não é, portanto, uma propriedade imutável do ingresso. É o resultado de condições de negociação: recursos escassos, preferências, oportunidades alternativas, expectativas e regras do mercado.

O mesmo raciocínio se aplica a ativos financeiros com uma diferença decisiva: as pessoas frequentemente os negociam em função do que esperam receber, conseguir vender ou proteger no futuro.

> **Intuição** — O preço de uma transação expressa as condições que permitiram que um comprador e um vendedor negociassem naquele momento. Ele carrega informação, mas não revela sozinho todas as razões que produziram a transação.

Ao final da aula, a expressão informal "o preço subiu porque teve mais compradores" será substituída por um raciocínio mais preciso: *a que preço? Em que intervalo? Quais quantidades estavam disponíveis? Que variável mudou? O que era conhecido antes e depois?*

## 2. Objetivos de aprendizagem e pré-requisitos

Ao final desta aula, você será capaz de:

- Explicar como escassez, custo de oportunidade, incentivos e preços de reserva motivam trocas.
- Distinguir demanda e oferta, movimento ao longo de uma curva e deslocamento de uma curva.
- Calcular e interpretar o equilíbrio de mercado, os efeitos de choques e a elasticidade-preço.
- Explicar como expectativas, assimetria de informação e novas informações afetam a formação de preços.
- Distinguir equilíbrio econômico, eficiência informacional e descoberta de preços em mercados financeiros.
- Traduzir um problema de formação de preços em um modelo computacional simples, testável e com limitações explícitas.

**Pré-requisitos:** nenhum conhecimento prévio de mercado financeiro. Familiaridade com álgebra elementar, gráficos cartesianos e porcentagens ajuda, mas os cálculos serão explicados. A parte de código usa Python básico e pode ser estudada sem programar durante a leitura inicial.

**Como estudar:** use cerca de uma hora para leitura guiada; uma hora para revisar conceitos e explorar as referências; uma hora e meia para os laboratórios e exercícios; e trinta minutos para explicar as conclusões em suas próprias palavras ou discuti-las com um mentor. O plano de quatro horas é uma referência flexível. Ao encontrar uma fórmula, tente antecipar seu sentido antes de substituir números. Em cada simulador, formule uma hipótese antes de mover um controle.

## 3. Intuição fundamental — Da escassez à troca

### 3.1 Escassez: por que precisamos escolher?

Em economia, escassez não significa simplesmente que algo é raro. Significa que os recursos disponíveis não são suficientes para realizar simultaneamente todos os usos que gostaríamos de fazer deles.

Você tem duas horas livres. Pode estudar, trabalhar, descansar ou encontrar amigos. Mesmo que nenhuma dessas atividades exija pagamento, o tempo é limitado. Escolher uma delas implica abrir mão de outras.

O mesmo vale para um participante de mercado. Um produtor possui capacidade limitada de produção. Um comprador tem orçamento e alternativas. Um intermediário financeiro dispõe de caixa, capital, limites de risco, capacidade operacional e tempo de seus sistemas.

Um recurso pode ser abundante em termos absolutos e, ainda assim, escasso relativamente à demanda por ele em determinado momento.

> **Definição** — **Custo de oportunidade** (*opportunity cost*) é o valor da melhor alternativa viável sacrificada ao escolher determinada ação. Não é a soma de todas as alternativas abandonadas.

Suponha que você possa trabalhar durante duas horas e receber 80 UM ou usar esse intervalo para estudar. Se trabalhar é sua melhor alternativa de remuneração, o custo monetário de oportunidade do estudo é 80 UM. Isso não significa que estudar seja uma decisão ruim: o aprendizado pode valer mais para você do que os 80 UM.

Em finanças, esse princípio reaparece quando comparamos usos alternativos de capital. Se uma operação exige uma quantidade de caixa, devemos levar em conta o que esse caixa poderia fazer em outro uso. Na Aula 02, estudaremos o valor do dinheiro no tempo; na Aula 09, o custo de financiamento e carrego. Por enquanto, basta entender que **o custo econômico não se limita a desembolsos explícitos**.

### 3.2 Incentivos e decisões na margem

As escolhas mudam quando mudam os incentivos. Um incentivo é uma circunstância que altera a atratividade relativa de uma ação: preço, custo, recompensa, penalidade, disponibilidade de alternativas, risco ou conveniência.

Em muitos problemas, a decisão útil não é "quero ou não quero esse bem?", mas "quero mais uma unidade do bem a esse preço?".

Considere um vendedor de água em uma praça:

| Unidade adicional | Quanto um comprador estaria disposto a pagar, UM/u |
|---|---:|
| Primeira | 12 |
| Segunda | 8 |
| Terceira | 4 |

A primeira garrafa pode resolver a sede mais urgente; a terceira tem menor utilidade adicional. Se cada garrafa custar 6 UM, o comprador decide adquirir duas sob essas preferências e sem restrição adicional de orçamento. A primeira e a segunda valem mais para ele do que o preço, a terceira vale menos.

O benefício de uma unidade adicional é chamado de benefício marginal. O custo adicional de fornecer uma unidade é o custo marginal. Essas comparações de uma unidade a mais são fundamentais para construir curvas de demanda e oferta.

Diminuição do benefício marginal é uma intuição útil, não uma regra universal que descreve qualquer bem ou estratégia financeira. Preferências, complementaridades, risco, escala e restrições podem alterar a relação.

### 3.3 Preço de reserva e excedente da troca

Cada comprador pode ter um preço máximo que aceita pagar, seu **preço de reserva** ou disposição a pagar (*willingness to pay*). Cada vendedor pode ter um preço mínimo que aceita receber (*willingness to accept*).

Imagine dois agentes negociando um equipamento:

- Ana aceita pagar, no máximo, 90 UM.
- Bruno aceita vender por, no mínimo, 60 UM.
- Eles concordam em 75 UM.

Ana compra algo que valoriza em 90 por 75 e obtém 15 UM de excedente. Bruno recebe 75 por algo que aceita vender a 60 e também obtém 15 UM. O excedente total da troca é 30 UM, diferença entre os dois preços de reserva.

| Preço de negociação (UM) | Excedente de Ana (UM) | Excedente de Bruno (UM) | Excedente total (UM) |
|---:|---:|---:|---:|
| 65 | 25 | 5 | 30 |
| 75 | 15 | 15 | 30 |
| 85 | 5 | 25 | 30 |

Sob esses pressupostos, qualquer preço entre 60 e 90 possibilita a troca, com indiferença em uma das fronteiras. O preço escolhido divide os ganhos da troca; não altera o ganho total nesse exemplo.

Fora desse intervalo, uma das partes não quer negociar voluntariamente. No mundo real, poder de negociação, custos, liquidez, concorrência e regras do mercado afetam o preço final.

> **Intuição** — O comprador não precisa acreditar que o vendedor está errado. Dois agentes podem atribuir valores distintos ao mesmo ativo por causa de diferentes necessidades, horizontes, riscos ou oportunidades alternativas. Essa diferença cria espaço para negociar.

### 3.4 Preço, valor, custo e resultado não são sinônimos

| Conceito | Pergunta que responde | Exemplo hipotético |
|---|---|---|
| Preço | Por quanto posso negociar agora, em determinada quantidade e condição? | 75 UM por um equipamento. |
| Valor | Quanto esse bem ou ativo representa para mim ou para um modelo? | Disposição de Ana a pagar 90 UM. |
| Custo | Quais recursos sacrifico para obter ou fornecer algo? | Preço pago, taxas, tempo e alternativas. |
| Resultado | Qual ganho ou perda decorre de uma operação, segundo uma medida? | Excedente de Ana de 15 UM no exemplo. |

Valor econômico e resultado contábil são conceitos diferentes. A diferença entre disposição a pagar e preço em nosso exemplo é excedente econômico; não é automaticamente receita ou lucro contábil da pessoa. Preço de mercado também não é um certificado de "valor justo".

## 4. Desenvolvimento conceitual

### 4.1 Demanda — uma relação, não uma vontade abstrata

Imagine um mercado fictício de equipamentos padronizados, observado durante um mesmo período. Cinco fatores podem influenciar a procura: preço, renda ou orçamento, preferências, preço de alternativas e expectativas.

Para analisar o efeito do preço, mantemos inicialmente os outros fatores constantes (*ceteris paribus*).

**Quantidade demandada** é a quantidade que os compradores estão dispostos e aptos a adquirir a um preço específico, dadas as condições do problema. **Demanda** é toda a relação entre preços possíveis e quantidades demandadas.

Considere a tabela sintética abaixo. Ela será reconciliada com as equações na seção 5.

| Preço (UM/u) | Quantidade demandada (u/período) |
|---:|---:|
| 40 | 66,67 |
| 45 | 58,33 |
| 50 | 50,00 |
| 55 | 41,67 |
| 60 | 33,33 |

A um preço de 40, os compradores desejam adquirir mais unidades do que a 60. Um preço maior torna alternativas relativamente mais atraentes e, frequentemente, reduz a capacidade ou interesse de comprar aquele bem.

No gráfico econômico convencional, colocamos preço no eixo vertical e quantidade no horizontal. A curva da demanda, no caso usual, desce da esquerda para a direita.

### 4.2 Oferta — quantidade disponibilizada sob certas condições

**Quantidade ofertada** é a quantidade que os vendedores estão dispostos e aptos a disponibilizar a determinado preço, nas condições consideradas. **Oferta** é a relação entre preços possíveis e quantidades ofertadas.

Sob preços mais elevados, pode ser vantajoso produzir mais, liberar estoques ou aceitar a venda de uma unidade antes retida. No modelo convencional, a quantidade ofertada aumenta com o preço, mantendo os demais determinantes fixos.

| Preço (UM/u) | Quantidade ofertada (u/período) |
|---:|---:|
| 40 | 30,00 |
| 45 | 40,00 |
| 50 | 50,00 |
| 55 | 60,00 |
| 60 | 70,00 |

Desenhe uma linha ascendente: a cada preço mais alto, um número maior de unidades é disponibilizado.

Oferta não é simplesmente o estoque físico existente. Um proprietário pode possuir 100 unidades e disponibilizar apenas 10 a um dado preço. Em um mercado financeiro, a emissão total de um ativo pode ficar constante enquanto a quantidade oferecida para venda muda rapidamente.

### 4.3 Equilíbrio — compatibilizando as intenções

Junte as duas tabelas anteriores:

| Preço (UM/u) | Demanda (u/período) | Oferta (u/período) | Demanda menos oferta (u/período) |
|---:|---:|---:|---:|
| 40 | 66,67 | 30,00 | +36,67 |
| 45 | 58,33 | 40,00 | +18,33 |
| 50 | 50,00 | 50,00 | 0,00 |
| 55 | 41,67 | 60,00 | −18,33 |
| 60 | 33,33 | 70,00 | −36,67 |

A um preço de 40, muita gente quer comprar, mas apenas 30 unidades são oferecidas. Há **excesso de demanda** (*shortage* ou insuficiência de oferta ao preço considerado). Em condições que permitem ajustes de preço, compradores podem oferecer termos melhores e vendedores podem rever seus preços.

A um preço de 60, a oferta supera a demanda. Alguns vendedores não conseguem vender a quantidade desejada. Podem aceitar preços menores, retirar ofertas ou manter estoques.

Ao preço de 50, as duas quantidades coincidem em 50 unidades por período. Esse é o **preço de equilíbrio** e a quantidade associada no modelo.

> **Definição** — Um equilíbrio competitivo de mercado, nesta representação, ocorre quando a quantidade demandada é igual à ofertada a um preço. Ele não significa que todos estejam felizes, que toda a sociedade tenha acesso ao produto ou que esse preço permaneça imóvel.

A igualdade relevante é entre as **intenções de negociar** ao preço considerado. Em toda transação já realizada, a quantidade comprada é igual à vendida por construção. Por isso, não se pode identificar excesso de demanda simplesmente subtraindo o volume de compras executadas do volume de vendas executadas.

#### Uma experiência discreta: seis compradores e seis vendedores

Em um mercado menor, cada agente deseja negociar apenas uma unidade. Os compradores têm preços de reserva diferentes, assim como os vendedores. Ao escolher um preço comum, conte quantos de cada lado estariam dispostos a negociar.

```aqf-widget
schema_version: '1.0'
id: reservation-price-market
type: scenario-analysis
title: Mercado de preços de reserva
learning_objective: Distinguir intenções de compra/venda, excesso de demanda e quantidade máxima de trocas.
instruction: Escolha um preço comum. Observe quem aceita negociar, conte as intenções de cada lado e identifique
  se há excesso de demanda ou oferta.
data:
  kind: hypothetical
  description: Seis compradores e seis vendedores, uma unidade por agente.
  buyer_reservations:
  - 90
  - 75
  - 60
  - 50
  - 40
  - 25
  seller_reservations:
  - 20
  - 35
  - 50
  - 60
  - 75
  - 90
  unit: UM/u
assumptions:
- Cada agente deseja transacionar uma unidade.
- Agentes com preço igual ao de reserva são incluídos como indiferentes e dispostos a negociar para fins de contagem.
- Não há custos, outras ordens ou restrições; uma troca exige uma contraparte.
- A simulação calcula quantidade máxima de trocas ao preço escolhido, não executa um leilão nem determina um preço
  único.
inputs:
- id: price
  label: Preço comum
  type: slider
  unit: UM/u
  min: 20
  max: 90
  step: 5
  default: 55
model:
  definitions:
  - symbol: price
    unit: UM/u
    meaning: Preço comum
  - symbol: buyer_reservations
    unit: UM/u
    meaning: Lista de preços de reserva dos compradores
  - symbol: seller_reservations
    unit: UM/u
    meaning: Lista de preços de reserva dos vendedores
  - symbol: D
    unit: u
    meaning: Compradores dispostos
  - symbol: O
    unit: u
    meaning: Vendedores dispostos
  - symbol: imbalance
    unit: u
    meaning: Demanda menos oferta
  - symbol: matches
    unit: u
    meaning: Quantidade máxima de trocas
  expressions:
  - target: D
    formula: count(buyer_reservations[i] >= price)
  - target: O
    formula: count(seller_reservations[i] <= price)
  - target: imbalance
    formula: D - O
  - target: matches
    formula: min(D, O)
visualization:
  kind: agent-comparison
  layout: Duas colunas, compradores à esquerda (maior preço de reserva primeiro), vendedores à direita (menor primeiro).
    Em telas estreitas empilhar sem alterar ordem.
  rows: 'Mostrar 6 agentes por lado, com preço de reserva e estado textual: disposto, indiferente (igual, incluído),
    fora do mercado. Não parear agentes artificialmente.'
  price_indicator: Exibir preço comum geralmente acima das duas listas; barras opcionais de quantidade 0–6 com escala
    idêntica.
  legend: Azul ou verde para agentes dispostos, cinza para fora; mostrar estado em texto e ícone, nunca só cor.
outputs:
- id: demand-intentions
  variable: D
  label: Compradores dispostos
  unit: u
  decimals: 0
- id: supply-intentions
  variable: O
  label: Vendedores dispostos
  unit: u
  decimals: 0
- id: imbalance
  variable: imbalance
  label: Demanda menos oferta
  unit: u
  decimals: 0
- id: max-matches
  variable: matches
  label: Máximo de trocas possíveis
  unit: u
  decimals: 0
behavior:
  update: Recontar imediatamente ao variar price; atualizar todos os estados e números a partir da mesma regra.
    Rotular desequilíbrio positivo como excesso de demanda, negativo como excesso de oferta e zero como intenções
    compatíveis.
  reset: true
  invalid_input: Impedir entradas fora dos limites e informar erro; não calcular com entrada inválida.
  persistence: false
experiments:
- action: Mude de 55 para 45 UM/u.
  question: Quantas pessoas querem comprar, e quantas podem conseguir uma contraparte?
  expected_insight: Quatro compradores, dois vendedores, excesso de demanda de duas unidades e no máximo duas trocas.
- action: Mude para 65 UM/u.
  question: Qual lado limita as trocas?
  expected_insight: Dois compradores, quatro vendedores, excesso de oferta de duas unidades e duas trocas possíveis.
- action: Teste 50, 55 e 60.
  question: O preço é único no modelo discreto? Como a regra de indiferença afeta as fronteiras?
  expected_insight: 55 gera igualdade. Nas fronteiras 50 e 60 os agentes indiferentes entram nas contagens; no contínuo
    aberto entre 50 e 60 há três contra três.
fallback:
  description: A 55 UM/u, as três primeiras reservas de compra e as três primeiras de venda são compatíveis; sob
    preço comum há no máximo três trocas.
  default_inputs:
    price: 55
  default_outputs:
    D: 3
    O: 3
    imbalance: 0
    matches: 3
  alternative_text: 'Compras: 90, 75 e 60 aceitam; vendas: 20, 35 e 50 aceitam. D=O=3, desequilíbrio zero. A 45,
    D=4 e O=2. A 65, D=2 e O=4.'
validation:
  numerical_cases:
  - name: baseline
    inputs:
      price: 55
    expected:
      D: 3
      O: 3
      imbalance: 0
      matches: 3
    tolerance: 1.0e-06
  - name: excess-demand
    inputs:
      price: 45
    expected:
      D: 4
      O: 2
      imbalance: 2
      matches: 2
    tolerance: 1.0e-06
  - name: excess-supply
    inputs:
      price: 65
    expected:
      D: 2
      O: 4
      imbalance: -2
      matches: 2
    tolerance: 1.0e-06
  - name: indifference-at-50
    inputs:
      price: 50
    expected:
      D: 4
      O: 3
      imbalance: 1
      matches: 3
    tolerance: 1.0e-06
  - name: low-bound
    inputs:
      price: 20
    expected:
      D: 6
      O: 1
      imbalance: 5
      matches: 1
    tolerance: 1.0e-06
  - name: high-bound
    inputs:
      price: 90
    expected:
      D: 1
      O: 6
      imbalance: -5
      matches: 1
    tolerance: 1.0e-06
  invariants:
  - D e O são inteiros entre 0 e 6; matches nunca excede D nem O.
  - Ao aumentar price, D não aumenta e O não diminui.
  - Igualdade à reserva é incluída e rotulada indiferente.
  interactions:
  - Slider atualiza estados, números e rótulo sem recarregar.
  - Restaurar retorna a 55.
  - Todos os 12 agentes permanecem visíveis e rotulados em desktop e mobile.
```

**O que perceber:** a um preço de 55 UM/u há três compradores e três vendedores dispostos. A 45 UM/u existem quatro compradores e dois vendedores; é possível realizar, no máximo, duas trocas sob as regras do exercício, restando dois compradores sem contraparte. A 65 UM/u existem dois compradores e quatro vendedores. O número de transações efetivamente possíveis é limitado pelo lado menor.

Neste modelo discreto, os preços estritamente entre 50 e 60 produzem a mesma igualdade de três contra três; preços de reserva nas fronteiras podem envolver agentes indiferentes. Não há necessariamente um único preço de equilíbrio. As regras de um leilão ou de negociação podem escolher um preço específico.

A curva contínua que estudaremos a seguir é uma aproximação agregada, não a obrigação de que toda oferta real seja suave.

### 4.4 Mudança de preço versus mudança das condições do mercado

Há uma distinção que evita grande parte dos erros de interpretação.

**Movimento ao longo de uma curva:** o próprio preço muda, mantendo os demais determinantes constantes. Por exemplo, aumentar o preço de 50 para 60 reduz a quantidade demandada de 50 para 33,33 no modelo apresentado. A curva não mudou.

**Deslocamento de uma curva:** algum outro determinante mudou. Por exemplo, consumidores passam a desejar mais equipamentos após uma mudança tecnológica. Agora, mesmo que o preço seja 50, demandam mais do que antes. A relação inteira entre preço e quantidade mudou.

| Evento, mantendo o resto constante | Efeito primário no modelo usual |
|---|---|
| Aumento do próprio preço | Movimento ao longo das duas curvas existentes. |
| Bem se torna mais desejado | Demanda se desloca para a direita. |
| Alternativa substituta fica mais barata | Demanda pelo bem pode se deslocar para a esquerda. |
| Queda do custo de produção | Oferta se desloca para a direita. |
| Aumento do custo de produção ou restrição de capacidade | Oferta se desloca para a esquerda. |
| Expectativa de preço futuro maior | Pode elevar a demanda presente e/ou reduzir a oferta presente; depende de armazenamento, horizonte, restrições e alternativas. |

Direita e esquerda referem-se à quantidade disponibilizada ou desejada **a um mesmo preço**. Para curvas inversas, um aumento de demanda também pode ser descrito como deslocamento vertical para cima: maior disposição a pagar a uma mesma quantidade. Um aumento de oferta corresponde a menor preço de reserva para a mesma quantidade, deslocando a curva inversa para baixo.

A análise de um choque utiliza quatro passos: estabelecer a situação de referência; identificar qual curva muda e em que sentido; encontrar a nova interseção; comparar preço e quantidade. Se duas curvas mudam, não atribua o efeito a apenas uma.

```aqf-widget
schema_version: '1.0'
id: supply-demand-equilibrium
type: interactive-chart
title: Equilíbrio e deslocamentos de oferta e demanda
learning_objective: Interpretar o efeito de mudanças nas duas curvas sobre o preço e a quantidade de equilíbrio.
instruction: Comece no cenário sem choques. Desloque apenas uma curva, restaure e teste a outra. Por fim, mova as
  duas simultaneamente.
data:
  kind: hypothetical
  description: Mercado linear contínuo; a=80, c=25, b=0.6, k=0.5; período fixo.
  constants:
    a: 80
    c: 25
    b: 0.6
    k: 0.5
assumptions:
- Mercado competitivo estilizado, bem divisível, sem impostos, custos adicionais, capacidade rígida ou externalidades.
- Curvas lineares válidas no domínio mostrado; valores fixos a,c,b,k.
- Choques d/s deslocam verticalmente; maior s reduz preço de oferta a uma mesma quantidade.
- Comparação de equilíbrios, não trajetória temporal de ajuste.
inputs:
- id: d
  label: Deslocamento da demanda
  type: slider
  unit: UM/u
  min: -20
  max: 20
  step: 1
  default: 0
- id: s
  label: Deslocamento da oferta
  type: slider
  unit: UM/u
  min: -20
  max: 20
  step: 1
  default: 0
model:
  definitions:
  - symbol: Q
    unit: u/período
    meaning: Quantidade no eixo
  - symbol: d
    unit: UM/u
    meaning: Deslocamento da demanda
  - symbol: s
    unit: UM/u
    meaning: Deslocamento da oferta
  - symbol: Pd
    unit: UM/u
    meaning: Demanda inversa
  - symbol: Ps
    unit: UM/u
    meaning: Oferta inversa
  - symbol: Qeq
    unit: u/período
    meaning: Equilíbrio em quantidade
  - symbol: Peq
    unit: UM/u
    meaning: Equilíbrio em preço
  expressions:
  - target: Pd
    formula: 80 + d - 0.6 * Q
  - target: Ps
    formula: 25 - s + 0.5 * Q
  - target: Qeq
    formula: (55 + d + s) / 1.1
  - target: Peq
    formula: 80 + d - 0.6 * Qeq
visualization:
  kind: cartesian
  x_axis:
    label: Quantidade
    unit: u/período
    domain:
    - 0
    - 100
    scale: linear
  y_axis:
    label: Preço
    unit: UM/u
    domain:
    - 0
    - 100
    scale: linear
  series:
  - variable: Pd
    label: Demanda
    color_token: blue
    line: solid
  - variable: Ps
    label: Oferta
    color_token: green
    line: solid
  - formula: 80 - 0.6 * Q
    label: Demanda original
    color_token: blue
    line: dashed
  - formula: 25 + 0.5 * Q
    label: Oferta original
    color_token: green
    line: dashed
  highlights:
  - x: Qeq
    y: Peq
    label: Equilíbrio atual
    color_token: gold
    guides_to_axes: true
  - x: 50
    y: 50
    label: Equilíbrio original
    color_token: slate
    marker: hollow
  label_policy: Se curvas ou marcadores coincidem, não desenhar rótulos sobrepostos; indicar baseline igual ao atual
    na legenda. Eixos fixos, legenda, unidades e sinal de d/s visíveis.
outputs:
- id: price
  variable: Peq
  label: Preço de equilíbrio
  unit: UM/u
  decimals: 2
- id: quantity
  variable: Qeq
  label: Quantidade de equilíbrio
  unit: u/período
  decimals: 2
behavior:
  update: Recalcular Pd/Ps e Peq/Qeq, atualizar rótulos, linhas e marcador. Domínios fixos no gráfico.
  reset: true
  invalid_input: Impedir entradas fora dos limites e informar erro; não calcular com entrada inválida.
  persistence: false
experiments:
- action: d=10, s=0
  question: Como mudam preço e quantidade?
  expected_insight: Peq ≈54,55 e Qeq ≈59,09; ambos aumentam.
- action: d=0, s=10
  question: Qual é o efeito da expansão da oferta?
  expected_insight: Peq ≈44,55 e Qeq ≈59,09; preço diminui, quantidade aumenta.
- action: d=10, s=10
  question: É possível demanda maior e preço menor?
  expected_insight: Sim; preço ≈49,09, quantidade ≈68,18 porque o efeito da oferta supera o da demanda no preço.
- action: d=10, s=-10
  question: Os choques de quantidade se compensam?
  expected_insight: Sim, Qeq=50 e Peq=60.
fallback:
  description: No baseline, as duas linhas se cruzam em Q=50 u/período e P=50 UM/u. Com d=10, s=0, novo equilíbrio
    ≈59,09 e ≈54,55; com d=0, s=10, ≈59,09 e ≈44,55.
  default_inputs:
    d: 0
    s: 0
  default_outputs:
    Qeq: 50
    Peq: 50
  alternative_text: Curva demanda descendente de (0,80) a (100,20); oferta ascendente de (0,25) a (100,75); interseção
    (50,50). Deslocamentos movem as curvas mantendo inclinações.
validation:
  numerical_cases:
  - name: baseline
    inputs:
      d: 0
      s: 0
    expected:
      Qeq: 50
      Peq: 50
    tolerance: 1.0e-06
  - name: demand-up
    inputs:
      d: 10
      s: 0
    expected:
      Qeq: 59.0909090909
      Peq: 54.5454545455
    tolerance: 1.0e-06
  - name: supply-up
    inputs:
      d: 0
      s: 10
    expected:
      Qeq: 59.0909090909
      Peq: 44.5454545455
    tolerance: 1.0e-06
  - name: both-up
    inputs:
      d: 10
      s: 10
    expected:
      Qeq: 68.1818181818
      Peq: 49.0909090909
    tolerance: 1.0e-06
  - name: demand-up-supply-down
    inputs:
      d: 10
      s: -10
    expected:
      Qeq: 50
      Peq: 60
    tolerance: 1.0e-06
  - name: lower-bound
    inputs:
      d: -20
      s: -20
    expected:
      Qeq: 13.6363636364
      Peq: 51.8181818182
    tolerance: 1.0e-06
  - name: upper-bound
    inputs:
      d: 20
      s: 20
    expected:
      Qeq: 86.3636363636
      Peq: 48.1818181818
    tolerance: 1.0e-06
  invariants:
  - Pd(Qeq)=Ps(Qeq)=Peq; Qeq e Peq permanecem dentro do domínio.
  - Aumentar d isoladamente aumenta Peq e Qeq; aumentar s reduz Peq e aumenta Qeq.
  - Eixos e inclinações não mudam ao mover controles.
  interactions:
  - Cada slider atualiza curvas, marcador e saídas imediatamente.
  - Restaurar retorna d=s=0 e Qeq=Peq=50.
  - No baseline não sobrepor rótulos coincidentes.
```

Para investigar um acontecimento, será útil observar preço **e** quantidade. No modelo de uma curva ascendente e outra descendente, uma expansão de demanda isolada eleva os dois; uma contração de oferta isolada eleva o preço e reduz a quantidade.

Mas atenção: isso não é uma prova causal sobre qualquer mercado real. Choques simultâneos, restrições e mudanças das inclinações podem produzir o mesmo movimento observado. A análise empírica exige identificar o mecanismo, não só reconhecer um padrão.

### 4.5 Elasticidade — o quanto uma variável responde?

Duas demandas podem diminuir quando o preço sobe, mas uma pode responder muito mais do que a outra.

Compare dois exemplos hipotéticos para ilustrar a mesma elevação de preço, de 50 para 60 UM/u:

| Mercado | Quantidade inicial | Quantidade após alta | Receita inicial (UM/período) | Receita após alta (UM/período) |
|---|---:|---:|---:|---:|
| X | 50 | 45 | 2.500 | 2.700 |
| Y | 50 | 35 | 2.500 | 2.100 |

No mercado X, a perda de quantidade é pequena em relação à mudança do preço. No Y, ela é maior. A receita aumenta em X e diminui em Y.

O fenômeno que queremos medir é a **elasticidade-preço**: resposta relativa da quantidade a uma mudança relativa do preço. Uma mudança de cinco unidades representa muito mais para uma quantidade inicial de dez do que para uma quantidade inicial de mil. A elasticidade normaliza essa comparação.

Em geral, uma demanda pode ser mais sensível ao preço quando existem substitutos próximos ou quando os participantes têm tempo para alterar suas escolhas. Uma oferta pode ser pouco sensível no curto prazo se a capacidade é rígida, mas tornar-se mais sensível quando é possível expandir a produção ou transferir recursos.

Um caso limitante ajuda: o local de um evento possui capacidade fixa para determinada sessão. Se a oferta de ingressos desse lote está inteiramente disponível e a capacidade não muda com o preço, a curva de oferta pode ser vertical. O choque de demanda pode aumentar muito o preço sem aumentar a quantidade. Esse é um caso estilizado de oferta perfeitamente inelástica naquele intervalo.

Elasticidade depende do bem, do ponto da curva, da definição do mercado e do horizonte. Não confunda baixa elasticidade com ausência de liquidez. Um mercado financeiro pode ter oferta de venda pouco elástica em certo instante, mas alta elasticidade em outro.

### 4.6 Expectativas — negociamos hoje em função do amanhã

Imagine um contrato fictício que paga um valor ao final de um período. Sua liquidação será de 120 UM em um cenário favorável e 80 UM em um desfavorável. Nada muda no contrato, mas uma informação nova altera a probabilidade que os participantes atribuem ao cenário favorável. A disposição a pagar pode mudar imediatamente.

- Antes da notícia: probabilidade hipotética de 60% para o cenário favorável.
- Após a notícia: a probabilidade passa para 75%.

Deixando de lado prêmio de risco, desconto e fricções, o valor esperado sobe. A Aula 02 introduzirá o desconto de fluxos futuros; nesta aula, o modelo deliberadamente retira esse efeito para mostrar apenas a revisão da expectativa.

Um anúncio que parece "bom" pode provocar queda no preço se for menos favorável do que o mercado esperava. Analogamente, um resultado ruim pode levar a uma alta se era esperado algo ainda pior. A direção não depende do rótulo da notícia isoladamente; depende da revisão de expectativas, dos riscos e das condições de negociação.

> **Common Pitfall** — Não confunda um fato positivo com uma surpresa positiva. Um preço anterior pode já incorporar expectativas favoráveis. O que interessa à revisão do modelo é a diferença entre a informação nova e o que estava razoavelmente refletido nas expectativas anteriores.

### 4.7 Assimetria de informação — os agentes não enxergam o mesmo mundo

**Assimetria de informação** ocorre quando uma parte sabe algo relevante que a outra não conhece ou não consegue verificar igualmente. Não é só discordância de opinião: existe diferença de acesso, qualidade ou oportunidade da informação.

Imagine um mercado hipotético de notebooks usados. Metade é de alta qualidade, avaliada pelos compradores em 100 UM; a outra metade é de baixa qualidade, avaliada em 40 UM. Vendedores conhecem a qualidade; compradores não conseguem distingui-la inicialmente. Compradores são neutros ao risco e conhecem a proporção inicial de 50%/50%.

A disposição a pagar por uma unidade indistinguível, no exemplo de valor esperado, é de 70 UM. Porém, proprietários de notebooks de alta qualidade exigem pelo menos 90 UM. Proprietários dos de baixa qualidade aceitam 30 UM.

Aos 70 UM, os vendedores dos produtos melhores não participam. Essa saída reduz a qualidade média do grupo oferecido. Se os compradores entendem o comportamento dos vendedores, revisam a disposição a pagar para 40 UM, preço em que apenas notebooks de baixa qualidade são negociados no modelo.

Mesmo sendo possível trocar um notebook de alta qualidade por um preço entre 90 e 100, a falta de informação verificável pode impedir a troca.

Esse mecanismo é uma forma de **seleção adversa** (*adverse selection*): as condições da negociação selecionam os tipos de contraparte de maneira desfavorável para a parte menos informada. Certificação, garantias, reputação e divulgação confiável podem atenuar o problema, mas têm custos e limitações. Essa intuição tem origem clássica na análise de Akerlof sobre qualidade não observável [5].

No trading eletrônico, um provedor de liquidez oferece preços de compra e venda sem conhecer integralmente as motivações de quem negocia. Se alguém possui informação relevante mais atual, pode negociar contra uma cotação que ainda não a incorporou. O provedor pode assumir risco de seleção adversa e rever os seus preços. As condições temporais, a liquidez e a mensuração desse risco serão estudadas nas Aulas 04, 13 e 20.

Seleção adversa não é sinônimo de qualquer prejuízo, nem prova de uso de informação privilegiada. Há também operações legítimas por necessidade de liquidez, hedge ou preferências distintas.

### 4.8 Descoberta de preços — da informação à transação

**Descoberta de preços** (*price discovery*) é o processo pelo qual interesses de negociação, informações, expectativas e regras de mercado vão produzindo preços observáveis.

Um esquema conceitual:

```aqf-widget
schema_version: '1.0'
id: price-discovery-loop
type: conceptual-diagram
title: Descoberta de preços como processo informacional
learning_objective: Relacionar informação, decisões, cotações, negociações e feedback.
instruction: Leia o caminho principal e depois observe as setas tracejadas de feedback das cotações e transações
  para decisões futuras.
data:
  kind: none
  description: Diagrama conceitual original; não há dados quantitativos nem uma arquitetura institucional.
assumptions:
- Fluxo lógico, não uma sequência temporal obrigatória.
- Múltiplos agentes têm informação, restrições e preferências diferentes.
- A cotação pode mudar sem transação; preço não é sinônimo de valor intrínseco.
inputs: []
model:
  definitions: []
  expressions: []
visualization:
  kind: directed-graph
  layout: 'Desktop: entrada de informação à esquerda; crenças/restrições, ordens e mecanismo no centro; estado do
    livro/cotações e negócios em dois ramos à direita. Mobile: top-down com ramos empilhados e feedback tracejado
    pelas margens. Sem cruzar textos.'
  nodes:
  - id: news
    label: Informações, eventos e dados
    detail: Públicos ou acessíveis a cada agente
    color_token: blue
  - id: beliefs
    label: Expectativas, incentivos e restrições
    detail: Valor percebido e necessidade de negociar
    color_token: purple
  - id: orders
    label: Ordens e cancelamentos
    detail: Preços, tamanhos, urgência
    color_token: green
  - id: mechanism
    label: Mecanismo de negociação
    detail: Regras e interação de ofertas
    color_token: slate
  - id: quotes
    label: Cotações e liquidez visível
    detail: Estado observável; pode mudar sem negócio
    color_token: blue
  - id: trades
    label: Transações e preços executados
    detail: Quando há contraparte compatível
    color_token: gold
  edges:
  - from: news
    to: beliefs
    label: revisão
    style: solid
  - from: beliefs
    to: orders
    label: decisão
    style: solid
  - from: orders
    to: mechanism
    label: interação
    style: solid
  - from: mechanism
    to: quotes
    label: atualização de ofertas
    style: solid
  - from: mechanism
    to: trades
    label: match quando possível
    style: solid
  - from: quotes
    to: beliefs
    label: 'feedback: dados de mercado'
    style: dashed
  - from: trades
    to: beliefs
    label: 'feedback: preços e volume'
    style: dashed
  legend: 'Seta sólida: fluxo lógico; tracejada: informação de feedback. As duas saídas são distintas.'
  accessibility: Descrição textual na ordem dos nós e das duas realimentações.
outputs: []
behavior:
  update: Diagrama estático; sem controles ou animações necessárias.
  reset: false
  invalid_input: Não aplicável.
  persistence: false
experiments: []
fallback:
  description: Informação influencia expectativas e restrições, que influenciam ordens. O mecanismo atualiza as
    cotações e pode produzir transações. Dados de ambos os ramos retroalimentam expectativas.
  default_inputs: {}
  default_outputs: {}
  alternative_text: 'Seis nós: informações → expectativas → ordens → negociação → cotações ou transações. Ambos
    os ramos finais retornam dados às expectativas.'
validation:
  numerical_cases: []
  invariants:
  - Todas as 7 arestas têm direção e rótulo; cotações e transações são saídas distintas.
  - A seta para transações deve indicar condição de contraparte compatível; não representar que toda ordem executa.
  - Não associar o diagrama a uma instituição real.
  interactions:
  - Sem interação; verificar legibilidade e ordem lógica em desktop e mobile.
```

O diagrama não representa uma sequência obrigatória em todo mercado. Notícias, novas ordens, cancelamentos, cotações e transações podem ocorrer simultaneamente. Preços e dados de negociação também alimentam expectativas e decisões futuras.

Em um mercado centralizado de ofertas, compradores e vendedores enviam intenções de compra e venda. Uma ordem agressiva pode aceitar a oferta existente de outra parte; ordens e cancelamentos mudam a liquidez observável. Uma transação produz um preço negociado. Mesmo sem transação, as melhores cotações podem se alterar.

O preço da última transação, o melhor preço disponível para compra, o melhor preço disponível para venda e o valor de referência de um modelo não são a mesma coisa. A Aula 04 aprofundará essa distinção.

### 4.9 Eficiência de mercado — uma hipótese, não um dogma

Existem pelo menos três ideias diferentes de eficiência. Separá-las evita confundir uma propriedade econômica com uma tecnológica.

| Conceito | Questão central | Limitação |
|---|---|---|
| Eficiência alocativa | Os recursos e as trocas geram o maior excedente possível sob as hipóteses? | Externalidades, poder de mercado e restrições podem alterar a conclusão. |
| Eficiência informacional | Com que grau e rapidez os preços refletem um conjunto de informações? | Depende do conjunto informacional, dos custos e de um modelo de risco/retorno. |
| Eficiência operacional | Com que custo, rapidez e confiabilidade é possível negociar? | Um mercado rápido não é necessariamente informacionalmente perfeito ou justo. |

A **hipótese dos mercados eficientes** (*Efficient Market Hypothesis*, EMH) é uma forma de investigar em que medida preços incorporam informações relevantes. A classificação tradicional discutida por Fama [6] distingue três conjuntos de informação:

| Forma | Conjunto informacional | Interpretação da hipótese |
|---|---|---|
| Fraca | Histórico de preços e outros dados históricos de negociação abrangidos pela formulação | Esse conjunto, por si só, não permite explorar retornos anormais de forma sistemática, dadas as hipóteses de avaliação. |
| Semiforte | Informações públicas relevantes | Sinais públicos deveriam ter seus efeitos incorporados de modo suficientemente eficiente para dificultar ganhos anormais sistemáticos. |
| Forte | Informações públicas e privadas | Hipótese extrema de incorporação mesmo de informação não pública. Não deve ser tomada como descrição literal de todos os mercados. |

Retorno anormal significa retorno acima do esperado segundo um modelo de referência, ajustado às exposições relevantes; não significa simplesmente ganhar dinheiro. Um teste de eficiência é conjuntamente um teste da hipótese informacional **e** do modelo usado para definir retorno esperado. Um modelo de risco ruim pode fazer um prêmio de risco legítimo parecer anomalia.

A ideia de eficiência não implica que:

- preços correspondem sempre a um valor intrínseco único;
- o retorno esperado de todo ativo é zero;
- todo caminho de preço é imprevisível em todos os horizontes ou segue literalmente uma caminhada aleatória;
- não existe volatilidade, erro de avaliação, fricção, oportunidade de pesquisa ou participante que perde dinheiro;
- informação gratuita, instantânea e completa está disponível a todos.

Grossman e Stiglitz [7] mostram uma tensão importante em um modelo com informação custosa: se os preços transmitissem toda a informação perfeitamente, os agentes deixariam de ter incentivo econômico para investir na sua obtenção. Em mercados com informação custosa e fricções, o processo de incorporar informação pode ser imperfeito.

Para um quant, a questão produtiva não é declarar que o mercado é eficiente ou ineficiente em termos absolutos. É formular uma hipótese mensurável: existe sinal incremental fora da amostra, depois de custos, riscos e restrições? Qual informação estava realmente disponível naquele momento? Qual seria a explicação econômica do efeito?

## 5. Formalização matemática — do comportamento ao modelo

Vamos tornar explícitas as relações usadas até agora. A matemática descreve um modelo; não transforma premissas em verdades sobre o mercado.

### 5.1 Modelo linear contínuo de oferta e demanda

Em um mercado fictício de bens divisíveis, assumimos curvas inversas lineares:

$$
P_d(Q)=a+d-bQ,qquad P_s(Q)=c-s+kQ.
$$

As curvas são inversas porque expressam preço em função da quantidade. Para evitar confusão, $P_d$ é o preço máximo marginal implícito na demanda para uma quantidade; $P_s$ é o preço mínimo marginal implícito na oferta para uma quantidade.

| Símbolo | Significado | Unidade / domínio |
|---|---|---|
| $Q$ | Quantidade do bem em um período fixo | u/período; no laboratório, 0–100 |
| $P_d(Q)$, $P_s(Q)$ | Preços implícitos nas curvas | UM/u |
| $a$ | Intercepto inicial da demanda inversa | UM/u |
| $c$ | Intercepto inicial da oferta inversa | UM/u |
| $b$ | Intensidade da queda da demanda inversa por unidade adicional | (UM/u)/(u/período); $b>0$ |
| $k$ | Intensidade da alta da oferta inversa por unidade adicional | (UM/u)/(u/período); $k>0$ |
| $d$ | Deslocamento vertical da demanda (positivo = expansão) | UM/u |
| $s$ | Deslocamento da oferta (positivo = expansão, menor preço de reserva) | UM/u |

Hipóteses: agentes tomadores de preço, bem padronizado, ausência de impostos, taxas, controle de preços e externalidades, condições fixas em cada cenário, curvas lineares válidas no domínio considerado e equilíbrio interior possível. Não é um modelo de formação de preço de uma ordem individual. Abstraímos as regras e o tempo de ajuste necessários para alcançar equilíbrio.

As funções diretas são:

$$
Q_d(P)=\frac{a+d-P}{b},\qquad
Q_s(P)=\frac{P-c+s}{k}.
$$

Fora do domínio interno, quantidades economicamente viáveis não podem ser negativas; um modelo real deve incluir fronteiras/capacidade. Aqui usamos apenas as regiões e cenários estipulados.

### 5.2 Encontrando a interseção

No equilíbrio, a mesma quantidade é demandada e ofertada ao mesmo preço:

$$
P_d(Q^*)=P_s(Q^*).
$$

Igualando as curvas:

$$
a+d-bQ^*=c-s+kQ^*
$$

$$
(b+k)Q^*=a-c+d+s.
$$

Logo:

$$
\boxed{Q^*=\frac{a-c+d+s}{b+k}}
$$

Substituindo em qualquer curva:

$$
\boxed{P^*=a+d-bQ^*=c-s+kQ^*}
$$

Escolhemos $a=80$, $c=25$, $b=0,6$ e $k=0,5$, com unidade conforme a tabela. Sem choques ($d=s=0$):

$$
Q^*=\frac{80-25}{0,6+0,5}=50\ \text{u/período}
$$

$$
P^*=80-0,6\times50=50\ \text{UM/u}.
$$

Substituindo $P=40$:

$$
Q_d(40)=\frac{80-40}{0,6}\approx66,67;
\quad Q_s(40)=\frac{40-25}{0,5}=30.
$$

O excesso de demanda é de aproximadamente 36,67 u/período. Esse valor representa as intenções não compatibilizadas, não o volume de uma ordem pendente real.

### 5.3 Sensibilidade a choques: estática comparativa

Podemos derivar o efeito de cada deslocamento mantendo as demais variáveis fixas:

$$
\frac{\partial Q^*}{\partial d}=\frac{1}{b+k},\qquad
\frac{\partial Q^*}{\partial s}=\frac{1}{b+k},
$$

$$
\frac{\partial P^*}{\partial d}=\frac{k}{b+k},\qquad
\frac{\partial P^*}{\partial s}=-\frac{b}{b+k}.
$$

A derivada é uma sensibilidade: quanto a saída varia por uma pequena mudança no parâmetro, mantendo o restante fixo. Aqui, por linearidade, a mesma razão também vale para mudanças finitas de $d$ e $s$ dentro do domínio. A primeira tem unidade de quantidade por unidade de deslocamento de preço; as sensibilidades de preço são razões adimensionais.

| Choque isolado | Novo preço de equilíbrio | Nova quantidade |
|---|---|---|
| Expansão da demanda ($d>0$) | Aumenta | Aumenta |
| Contração da demanda ($d<0$) | Diminui | Diminui |
| Expansão da oferta ($s>0$) | Diminui | Aumenta |
| Contração da oferta ($s<0$) | Aumenta | Diminui |

Quando ambos os parâmetros mudam, o efeito no preço é a soma dos dois efeitos, com sinais diferentes. A quantidade também pode ter efeitos que se compensam.

> **Mathematical Insight** — Um mesmo aumento de demanda provoca maior aumento de preço quando, mantida a demanda inversa e a magnitude do choque, a oferta inversa é mais inclinada. Com oferta pouco responsiva em quantidade, o ajuste acontece relativamente mais via preço. No modelo linear, esse resultado aparece em $k/(b+k)$.

### 5.4 Elasticidade pontual e de arco

Se $Q_d(P)$ é a quantidade demandada a um preço $P$, a elasticidade-preço pontual da demanda é:

$$
\varepsilon_d=\frac{dQ_d}{dP}\frac{P}{Q_d}.
$$

A derivada $dQ_d/dP$ mede variação absoluta. O fator $P/Q_d$ converte isso em uma resposta relativa. O resultado é adimensional. Para pequenas variações e $P,Q_d>0$, uma elasticidade de −2 indica que um aumento de aproximadamente 1% no preço se associa a uma redução de aproximadamente 2% na quantidade, ao longo da mesma curva.

No nosso modelo, $dQ_d/dP=-1/b$, então, no equilíbrio inicial:

$$
\varepsilon_d=-\frac{1}{0,6}\frac{50}{50}
=-1,6667.
$$

A elasticidade-preço da oferta, definida analogamente, é $\varepsilon_s=(dQ_s/dP)P/Q_s$. No mesmo ponto ela vale $(1/0,5)(50/50)=2$. É uma medida local, não o efeito de dois choques simultâneos.

Convencionalmente classificamos a demanda pela magnitude $|\varepsilon_d|$:

| Magnitude | Classificação | Interpretação local |
|---:|---|---|
| Menor que 1 | Inelástica | Quantidade responde proporcionalmente menos que o preço. |
| Igual a 1 | Elasticidade unitária | Mudanças relativas de mesma magnitude, em primeira ordem. |
| Maior que 1 | Elástica | Quantidade responde proporcionalmente mais que o preço. |

Para mudanças finitas entre dois pontos, use a elasticidade de arco pelo método do ponto médio:

$$
\varepsilon_{arc}=\frac{(Q_1-Q_0)/((Q_0+Q_1)/2)}
{(P_1-P_0)/((P_0+P_1)/2)}.
$$

$P_0,Q_0$ e $P_1,Q_1$ são preços e quantidades inicial e final; devem pertencer à mesma curva. Usar médias evita que a medida mude apenas porque invertemos a direção do cálculo. Se não há variação de preço, ou um denominador não é válido, essa medida de arco não é definida.

No mercado X da seção 4.5, $\Delta Q=-5$, $\overline Q=47,5$, $\Delta P=10$ e $\overline P=55$.

$$
\varepsilon_{arc}=\frac{-5/47,5}{10/55}\approx-0,5789.
$$

No mercado Y, o cálculo equivalente resulta em $(-15/42,5)/(10/55)\approx-1,9412$. X é inelástico no intervalo; Y é elástico.

A receita bruta por período é $R(P)=P Q_d(P)$, em UM/período, sob a hipótese de que toda quantidade demandada é vendida. Pela regra do produto:

$$
\frac{dR}{dP}=Q_d+P\frac{dQ_d}{dP}
=Q_d(1+\varepsilon_d).
$$

Assim, para uma pequena alta de preço: receita aumenta quando $-1<\varepsilon_d<0$, diminui quando $\varepsilon_d<-1$ e, em primeira ordem, fica estacionária quando $\varepsilon_d=-1$. Uma mudança grande precisa ser calculada integralmente; o sinal local pode mudar ao longo da curva. Receita não é lucro, pois não descontamos custos. Essa relação não é uma prescrição de precificação real.

### 5.5 Excedente econômico no modelo contínuo

A disposição marginal a pagar ao longo da curva de demanda permite calcular o ganho agregado dos compradores em relação ao preço comum. Analogamente, com a curva de oferta representando o custo marginal relevante, podemos medir o excedente dos vendedores.

No caso linear, sem custos externos e com área economicamente interpretável:

$$
EC=\tfrac12(a+d-P^*)Q^*,\qquad
EP=\tfrac12(P^*-(c-s))Q^*.
$$

$EC$ é excedente do consumidor e $EP$ excedente do produtor, ambos em UM/período. No baseline: $EC=0,5(80-50)50=750$; $EP=0,5(50-25)50=625$. Excedente total: 1.375 UM/período.

Em condições competitivas e sem externalidades, realizar trocas em que o benefício marginal supera o custo marginal aumenta o excedente total; além da interseção, trocas adicionais têm custo marginal superior à disposição a pagar. Esse é um resultado do modelo de eficiência alocativa, não uma prova de justiça distributiva. Excedente do produtor não é necessariamente lucro líquido — por exemplo, custos fixos podem não estar representados.

### 5.6 Expectativa matemática como modelo simplificado de valor

Retomemos o contrato fictício da seção 4.6. Se $X$ é o pagamento ao final de um período (UM por contrato) e $p$ é a probabilidade do cenário favorável, em decimal entre 0 e 1:

$$
\mathbb{E}[X]=pX_H+(1-p)X_L,
\quad X_H=120,\quad X_L=80.
$$

Com neutralidade ao risco, taxa de desconto zero, ausência de custos e mesma crença sobre as probabilidades, usamos um valor-modelo $V=\mathbb{E}[X]$ apenas para isolar a informação.

$$
V_{antes}=0,60\times120+0,40\times80=104\ \text{UM/contrato}
$$

$$
V_{depois}=0,75\times120+0,25\times80=110\ \text{UM/contrato}.
$$

A revisão é de +6 UM por contrato, equivalente a $6/104\times100\approx5,77\%$ do valor-modelo inicial.

A diferença entre os 120 e 80 UM não mudou; o que mudou foi a probabilidade atribuída aos dois estados. Com a probabilidade favorável de 100%, o pagamento do modelo é certo e igual a 120; com 0%, igual a 80. Isso não significa que reais ativos arriscados podem ser precificados usando qualquer probabilidade subjetiva e ignorando risco, tempo, fluxo de caixa e restrições. Voltaremos a essas dimensões mais adiante.

## 6. Exemplos resolvidos — ligando as peças

### Exemplo 1 — A demanda aumenta, mas a oferta não muda

**Cenário hipotético:** no nosso mercado de equipamentos, uma nova aplicação torna o bem mais desejado. À mesma quantidade, a disposição marginal a pagar sobe 10 UM/u. Usamos as curvas lineares da seção 5.

| Parâmetro | Inicial | Após o choque | Unidade |
|---|---:|---:|---|
| $d$ — choque de demanda | 0 | +10 | UM/u |
| $s$ — choque de oferta | 0 | 0 | UM/u |
| $a,c,b,k$ | 80; 25; 0,6; 0,5 | Idênticos | Conforme seção 5.1 |

**Passo 1 — Deslocar a curva correta.** A nova demanda inversa é $P_d(Q)=90-0,6Q$. A oferta permanece $25+0,5Q$.

**Passo 2 — Calcular a nova quantidade.**

$$
Q^*=\frac{80-25+10}{1,1}=\frac{65}{1,1}\approx59,0909.
$$

**Passo 3 — Calcular e interpretar o preço.**

$$
P^*=90-0,6\times59,0909\approx54,5455.
$$

| Resultado | Antes | Depois | Variação |
|---|---:|---:|---:|
| Quantidade (u/período) | 50,00 | 59,09 | +9,09 |
| Preço (UM/u) | 50,00 | 54,55 | +4,55 |

**Interpretação:** nem todo o deslocamento de 10 UM aparece no preço final porque a oferta também responde ao preço. Parte do ajuste ocorre via quantidade.

### Exemplo 2 — Choques simultâneos e identificação

Agora a demanda cresce 10 UM/u, enquanto uma melhora tecnológica expande a oferta em 10 UM/u ($s=10$). As curvas tornam-se $P_d(Q)=90-0,6Q$ e $P_s(Q)=15+0,5Q$.

$$
Q^*=\frac{80-25+10+10}{1,1}\approx68,1818
$$

$$
P^*=90-0,6\times68,1818\approx49,0909.
$$

A quantidade sobe para 68,18 u/período, porém o preço cai para 49,09 UM/u. Mesmo com expansão da demanda, a expansão da oferta mais do que compensa o efeito sobre o preço neste modelo.

Imagine observar apenas esses dois preços sem saber que ambos os choques ocorreram. Seria incorreto concluir automaticamente que o interesse pela compra diminuiu. Um mesmo movimento de preço pode ser produzido por diferentes mudanças das condições do mercado.

### Exemplo 3 — Um preço mais alto pode reduzir receita

Para o mercado X, com $P_0=50$, $Q_0=50$, $P_1=60$, $Q_1=45$:

$$
R_0=50\times50=2.500,\quad R_1=60\times45=2.700.
$$

A receita sobe em 200 UM/período (8%). O método do ponto médio resulta em elasticidade −0,5789.

No mercado Y, $Q_1=35$. A receita final é $60\times35=2.100$, queda de 400 UM/período (−16%). A elasticidade de arco é −1,9412. O mesmo movimento de preço tem efeitos opostos sobre a receita porque a resposta de quantidade difere. Sem informação sobre custos e condições de oferta, não sabemos qual seria o lucro nem qual preço seria efetivamente praticável.

### Exemplo 4 — Notícia favorável, revisão desfavorável

Utilizamos o mesmo contrato de 80/120 UM, com as hipóteses do modelo simplificado da seção 5.6. Antes de uma comunicação do emissor, os participantes atribuíam 90% de probabilidade ao estado favorável. Depois da notícia, que ainda indica um cenário majoritariamente favorável, a probabilidade passa para 75%.

$$
V_{antes}=80+40\times0,90=116,
\quad V_{depois}=80+40\times0,75=110.
$$

A variação é −6 UM/contrato, ou $-6/116\times100\approx-5,17\%$.

O estado favorável ainda tem probabilidade alta no modelo. Entretanto, ele se tornou menos provável que o suposto anteriormente. A informação é desfavorável **relativamente à expectativa prévia**. Na realidade, também poderiam mudar o desconto, a aversão a risco e a liquidez, fazendo o preço observado divergir do exemplo.

## 7. Laboratórios interativos — experimentar antes de concluir

Os dois primeiros laboratórios já apareceram próximos aos conceitos de preço de reserva e deslocamento. Nesta seção, vamos investigar elasticidade e expectativas. Formule uma previsão para cada alteração antes de observar a resposta.

### Laboratório — Elasticidade e receita

Vamos comparar demandas que passam pelo mesmo ponto inicial (50 UM/u, 50 u/período), mas têm inclinações diferentes. O exercício isola a resposta de quantidade à mudança de preço, sem impor que a economia consiga oferecer todas as quantidades nem que o preço seja o equilíbrio de mercado.

```aqf-widget
schema_version: '1.0'
id: elasticity-revenue
type: financial-simulator
title: Elasticidade local, preço e receita
learning_objective: Comparar a sensibilidade da quantidade e da receita para a mesma mudança de preço; distinguir
  elasticidade pontual de arco.
instruction: Escolha uma sensibilidade e um deslocamento de preço. Compare quantidade, receita, elasticidade local
  inicial e elasticidade de arco; teste também variação zero.
data:
  kind: hypothetical
  description: Três ou mais curvas lineares variáveis, ancoradas em P0=50 UM/u e Q0=50 u/período.
  constants:
    P0: 50
    Q0: 50
    R0: 2500
  price_domain:
  - 30
  - 70
assumptions:
- Demanda Q(P)=50-response*(P-50), domínio P de 30 a 70; response positivo.
- Curvas passam pelo mesmo ponto inicial, representam mercados distintos. Alterar response altera curva; alterar
  dp move o ponto ao longo da curva selecionada.
- Toda a quantidade demandada é vendida no modelo; receita bruta sem custos, não lucro ou preço de equilíbrio.
- Elasticidade de arco não definida quando variação de preço é zero; apresentar explicitamente N/A, sem NaN ou infinito.
inputs:
- id: response
  label: Sensibilidade da quantidade ao preço
  type: slider
  unit: (u/período)/(UM/u)
  min: 0.25
  max: 1.5
  step: 0.25
  default: 0.5
- id: dp
  label: Variação do preço em relação a 50
  type: slider
  unit: UM/u
  min: -20
  max: 20
  step: 5
  default: 10
model:
  definitions:
  - symbol: response
    unit: (u/período)/(UM/u)
    meaning: Magnitude da derivada negativa da demanda
  - symbol: dp
    unit: UM/u
    meaning: Diferença de preço
  - symbol: P
    unit: UM/u
    meaning: Preço ao traçar a curva
  - symbol: P1
    unit: UM/u
    meaning: Preço final
  - symbol: Q_curve
    unit: u/período
    meaning: Quantidade demandada para preço P
  - symbol: Q1
    unit: u/período
    meaning: Quantidade final
  - symbol: price_point_elasticity
    unit: dimensionless
    meaning: Elasticidade pontual da demanda no ponto inicial
  - symbol: arc_elasticity
    unit: dimensionless
    meaning: Elasticidade de arco entre baseline e novo ponto; nula/indefinida para dp=0
  - symbol: R1
    unit: UM/período
    meaning: Receita final
  - symbol: delta_R
    unit: UM/período
    meaning: Variação de receita versus baseline
  expressions:
  - target: P1
    formula: 50 + dp
  - target: Q_curve
    formula: 50 - response * (P - 50)
  - target: Q1
    formula: 50 - response * dp
  - target: price_point_elasticity
    formula: -response * (50 / 50)
  - target: arc_elasticity
    formula: if dp == 0 return null; otherwise ((Q1 - 50) / ((Q1 + 50)/2)) / (dp / ((P1 + 50)/2))
  - target: R1
    formula: P1 * Q1
  - target: delta_R
    formula: R1 - 2500
visualization:
  kind: cartesian-plus-revenue-comparison
  x_axis:
    label: Quantidade
    unit: u/período
    domain:
    - 0
    - 100
    scale: linear
  y_axis:
    label: Preço
    unit: UM/u
    domain:
    - 0
    - 80
    scale: linear
  series:
  - parametric:
      parameter: P
      domain:
      - 30
      - 70
      x: Q_curve
      y: P
    label: Demanda selecionada
    color_token: blue
    line: solid
  highlights:
  - x: 50
    y: 50
    label: Ponto inicial
    color_token: slate
    marker: hollow
  - x: Q1
    y: P1
    label: Novo ponto
    color_token: gold
    guides_to_axes: true
  comparison:
    kind: bar
    label: Receita bruta inicial vs final
    values:
    - label: Inicial
      value: 2500
    - label: Final
      variable: R1
    unit: UM/período
    domain_from_zero: true
  label_policy: Padrão x=quantidade, y=preço; não incluir curva de oferta; não mostrar igualdade de marcadores como
    duas etiquetas sobrepostas. Exibir os sinais e valores das duas elasticidades; N/A para arco com dp=0.
outputs:
- id: final-price
  variable: P1
  label: Preço final
  unit: UM/u
  decimals: 2
- id: quantity
  variable: Q1
  label: Quantidade demandada
  unit: u/período
  decimals: 2
- id: point-elasticity
  variable: price_point_elasticity
  label: Elasticidade pontual no ponto inicial
  unit: dimensionless
  decimals: 4
- id: arc-elasticity
  variable: arc_elasticity
  label: Elasticidade de arco
  unit: dimensionless
  decimals: 4
- id: revenue
  variable: R1
  label: Receita bruta final
  unit: UM/período
  decimals: 2
- id: revenue-change
  variable: delta_R
  label: Variação de receita
  unit: UM/período
  decimals: 2
behavior:
  update: Recalcular a curva, marcadores, métricas e barras. Se dp=0, exibir arco como "N/A — sem variação de preço";
    no cálculo, retornar null. Mostrar sinal da variação; não chamar receita de lucro.
  reset: true
  invalid_input: Impedir entradas fora dos limites e informar erro; não calcular com entrada inválida.
  persistence: false
experiments:
- action: response=0,5; dp=10
  question: Qual a resposta do mercado X?
  expected_insight: Q1=45, R1=2.700, arco ≈−0,5789.
- action: response=1,5; dp=10
  question: O que acontece com receita frente à mesma alta?
  expected_insight: Q1=35, R1=2.100, arco ≈−1,9412.
- action: response=1; dp=10
  question: Elasticidade pontual −1 preserva receita para uma alta finita?
  expected_insight: Não. R1=2.400; o ponto inicial tem derivada zero, mas o arco difere.
- action: dp=0
  question: Há elasticidade de arco sem intervalo?
  expected_insight: Não. A pontual inicial continua definida e receita volta a 2.500.
fallback:
  description: No default P1=60, Q1=45; elasticidade pontual inicial −0,5, arco ≈−0,5789, receita final=2.700; diferença=+200
    UM/período.
  default_inputs:
    response: 0.5
    dp: 10
  default_outputs:
    P1: 60
    Q1: 45.0
    price_point_elasticity: -0.5
    arc_elasticity: -0.5789473684210525
    R1: 2700.0
    delta_R: 200.0
  alternative_text: A curva selecionada passa pelo ponto inicial (Q=50,P=50); a P=60, Q=45. A receita de 2.500 aumenta
    a 2.700 com a sensibilidade inicial de 0,5.
validation:
  numerical_cases:
  - name: inelastic
    inputs:
      response: 0.5
      dp: 10
    expected:
      P1: 60
      Q1: 45
      price_point_elasticity: -0.5
      arc_elasticity: -0.578947368421
      R1: 2700
      delta_R: 200
    tolerance: 1.0e-06
  - name: elastic
    inputs:
      response: 1.5
      dp: 10
    expected:
      P1: 60
      Q1: 35
      price_point_elasticity: -1.5
      arc_elasticity: -1.941176470588
      R1: 2100
      delta_R: -400
    tolerance: 1.0e-06
  - name: unit-point
    inputs:
      response: 1
      dp: 10
    expected:
      P1: 60
      Q1: 40
      price_point_elasticity: -1
      arc_elasticity: -1.222222222222
      R1: 2400
      delta_R: -100
    tolerance: 1.0e-06
  - name: zero-change
    inputs:
      response: 0.5
      dp: 0
    expected:
      P1: 50
      Q1: 50
      price_point_elasticity: -0.5
      arc_elasticity: null
      R1: 2500
      delta_R: 0
    tolerance: 1.0e-06
  - name: min-price-max-sensitivity
    inputs:
      response: 1.5
      dp: -20
    expected:
      P1: 30
      Q1: 80
      price_point_elasticity: -1.5
      arc_elasticity: -0.923076923077
      R1: 2400
      delta_R: -100
    tolerance: 1.0e-06
  invariants:
  - Q1 permanece positiva em todo domínio; P1 entre 30 e 70.
  - Com dp=0, estado de arco é null e delta_R=0; sem divisão por zero.
  - Receita é P1*Q1; curva passa por (50,50).
  interactions:
  - Ambos sliders alteram marcadores, curva ou métricas quando pertinente.
  - Reset restaura response=.5 e dp=10.
  - Labels informam unidade de sensibilidade, diferença de arco/pontual e moeda da receita.
```

**O que observar:** com uma sensibilidade de 0,5 u/período por UM/u e aumento de 10 UM/u no preço, a receita sobe a 2.700. Com sensibilidade 1,5, cai para 2.100. Com sensibilidade 1, o ponto inicial possui elasticidade pontual −1, mas a mudança discreta de 50 para 60 leva a receita a 2.400, não 2.500. A elasticidade pontual descreve um efeito local; não garante receita constante para qualquer aumento finito.

### Laboratório — Informação nova e valor-modelo

O contrato tem os mesmos dois pagamentos possíveis em todos os cenários. Manipularemos apenas a probabilidade antes e depois de uma notícia para investigar a diferença entre nível de expectativa e surpresa.

```aqf-widget
schema_version: '1.0'
id: expectations-revision
type: financial-simulator
title: Revisão de expectativas e valor-modelo
learning_objective: Entender que a revisão depende da probabilidade anterior e posterior, não apenas do nível final
  de expectativa.
instruction: Fixe a probabilidade depois da notícia em 75%. Compare o resultado quando a crença anterior era 60%
  e quando era 90%. Depois teste probabilidades iguais.
data:
  kind: hypothetical
  description: Contrato hipotético com dois pagamentos mutuamente exclusivos em um período, 80 UM ou 120 UM por
    contrato.
  constants:
    low_payoff: 80
    high_payoff: 120
assumptions:
- Probabilidades subjetivas apenas para fins didáticos; são complementares em cada cenário.
- Neutralidade ao risco, taxa de desconto zero, sem custos ou liquidez.
- Valores-modelo são médias ponderadas, não preço observado, previsão ou recomendação.
inputs:
- id: prior
  label: Probabilidade favorável antes
  type: slider
  unit: '%'
  min: 0
  max: 100
  step: 5
  default: 60
- id: posterior
  label: Probabilidade favorável depois
  type: slider
  unit: '%'
  min: 0
  max: 100
  step: 5
  default: 75
model:
  definitions:
  - symbol: prior
    unit: '%'
    meaning: Probabilidade inicial
  - symbol: posterior
    unit: '%'
    meaning: Probabilidade após notícia
  - symbol: prior_value
    unit: UM/contrato
    meaning: Valor esperado antes
  - symbol: posterior_value
    unit: UM/contrato
    meaning: Valor esperado após
  - symbol: change
    unit: UM/contrato
    meaning: Revisão absoluta
  - symbol: change_pct
    unit: '%'
    meaning: Revisão sobre valor inicial
  expressions:
  - target: prior_value
    formula: (prior/100)*120 + (1-prior/100)*80
  - target: posterior_value
    formula: (posterior/100)*120 + (1-posterior/100)*80
  - target: change
    formula: posterior_value - prior_value
  - target: change_pct
    formula: 100 * change / prior_value
visualization:
  kind: scenario-comparison
  layout: 'Dois cartões Antes e Depois com barras 100% empilhadas: favorável e desfavorável, ambos rotulados e com
    pagamentos 120/80. Abaixo, dois valores esperados lado a lado e diferença sinalizada. No mobile empilhar.'
  probability_series:
  - label: Favorável
    before: prior
    after: posterior
    color_token: blue
  - label: Desfavorável
    before: 100-prior
    after: 100-posterior
    color_token: slate
  value_comparison:
    kind: bar
    unit: UM/contrato
    variables:
    - prior_value
    - posterior_value
    domain:
    - 0
    - 120
  label_policy: Se change=0, rotular sem revisão; se negativo, rotular revisão para baixo. Não dizer que o mercado
    real subiu/caiu.
outputs:
- id: initial
  variable: prior_value
  label: Valor-modelo antes
  unit: UM/contrato
  decimals: 2
- id: updated
  variable: posterior_value
  label: Valor-modelo depois
  unit: UM/contrato
  decimals: 2
- id: delta
  variable: change
  label: Revisão absoluta
  unit: UM/contrato
  decimals: 2
- id: delta-percent
  variable: change_pct
  label: Revisão relativa
  unit: '%'
  decimals: 2
behavior:
  update: Atualizar ambas probabilidades complementares, médias ponderadas, barras e deltas. Reset restaura 60 e
    75.
  reset: true
  invalid_input: Impedir entradas fora dos limites e informar erro; não calcular com entrada inválida.
  persistence: false
experiments:
- action: prior=60; posterior=75
  question: Como muda a expectativa?
  expected_insight: 'De 104 para 110: +6 UM (+5,77%).'
- action: prior=90; posterior=75
  question: O mesmo posterior pode representar surpresa negativa?
  expected_insight: 'De 116 para 110: −6 UM (−5,17%).'
- action: prior=75; posterior=75
  question: Uma crença favorável igual antes e depois exige revisão?
  expected_insight: 'Não no modelo: valor não muda.'
- action: prior=0; posterior=100
  question: Quais os limites do valor-modelo?
  expected_insight: 80 e 120 são os dois pagamentos extremos.
fallback:
  description: 'No default, valor esperado 104 antes e 110 depois: +6 UM, +5,77%. A 90→75, revisão −6 UM.'
  default_inputs:
    prior: 60
    posterior: 75
  default_outputs:
    prior_value: 104.0
    posterior_value: 110.0
    change: 6.0
    change_pct: 5.769230769230769
  alternative_text: 'Antes: 60% de 120 e 40% de 80. Depois: 75% de 120 e 25% de 80. Valores-modelo 104 e 110.'
validation:
  numerical_cases:
  - name: positive
    inputs:
      prior: 60
      posterior: 75
    expected:
      prior_value: 104
      posterior_value: 110
      change: 6
      change_pct: 5.76923076923
    tolerance: 1.0e-06
  - name: negative
    inputs:
      prior: 90
      posterior: 75
    expected:
      prior_value: 116
      posterior_value: 110
      change: -6
      change_pct: -5.1724137931
    tolerance: 1.0e-06
  - name: unchanged
    inputs:
      prior: 75
      posterior: 75
    expected:
      prior_value: 110
      posterior_value: 110
      change: 0
      change_pct: 0
    tolerance: 1.0e-06
  - name: boundaries
    inputs:
      prior: 0
      posterior: 100
    expected:
      prior_value: 80
      posterior_value: 120
      change: 40
      change_pct: 50
    tolerance: 1.0e-06
  invariants:
  - Cada par de probabilidades soma 100%.
  - Valores-modelo entre 80 e 120; prior_value sempre positivo.
  - Delta positivo se posterior>prior e negativo se posterior<prior.
  interactions:
  - Ambos sliders atualizam deltas e barras; reset volta ao default.
  - Nenhum rótulo interpreta o resultado como cotação, rentabilidade ou aconselhamento.
```

**O que observar:** uma probabilidade atual de 75% pode representar uma revisão positiva se antes era 60%, ou negativa se antes era 90%. Os estados e pagamentos permanecem iguais. Não há previsão de rentabilidade; trata-se de um exercício determinístico de média ponderada e revisão de crença.

## 8. Aplicação no mercado — da curva agregada às ofertas eletrônicas

### 8.1 Por que cada negócio tem comprador e vendedor, mas o preço varia?

Considere um mercado eletrônico hipotético de um ativo, com uma lista de intenções disponíveis para compra e venda. Essa lista é chamada de livro de ofertas (*order book*).

- O **bid** é uma oferta de compra. Para uma negociação imediata de venda, o melhor bid é o maior preço de compra visível.
- O **ask** é uma oferta de venda. Para uma negociação imediata de compra, o melhor ask é o menor preço de venda visível.
- O **spread** é melhor ask menos melhor bid, em unidade de preço; também pode ser expresso relativamente a um preço de referência.
- Profundidade é a quantidade visível disponível nos diferentes níveis de preço, e liquidez é conceito mais amplo, relacionado à possibilidade de negociar em quantidade, tempo e custo adequados.

Uma ordem limitada expressa uma condição de preço e pode não executar. Uma ordem a mercado procura execução imediata contra a liquidez disponível, mas o preço não é garantido; em certos estados de mercado, execução completa pode não ocorrer. [8]

Agora, suponha melhor bid de 99,90 UM/u e melhor ask de 100,10 UM/u. O preço médio das melhores cotações (*mid-price*) é $(99,90+100,10)/2=100,00$. O spread absoluto é 0,20 UM/u.

O mercado oferece:

| Preço de venda (UM/u) | Quantidade disponível (u) |
|---:|---:|
| 100,10 | 3 |
| 100,20 | 4 |
| 100,40 | 5 |

Uma pessoa compra 8 unidades de forma agressiva. No modelo idealizado de livro congelado, sem outras ordens, ela executa 3 unidades a 100,10, 4 a 100,20 e 1 a 100,40. São oito unidades compradas e oito vendidas; não houve uma quantidade maior comprada do que vendida.

Por que o preço da última transação chegou a 100,40? Porque as ofertas mais baratas tinham quantidade limitada. A ordem agressiva consumiu os níveis mais próximos e precisou alcançar preços mais altos. O comportamento das ofertas disponíveis, e não uma desigualdade no volume de compras e vendas já realizadas, explica o caminho nesse simulador.

O custo financeiro total, sem taxas, é:

$$
C=3\times100,10+4\times100,20+1\times100,40=801,50\ \text{UM}.
$$

O preço médio ponderado por quantidade é:

$$
\overline P=\frac{801,50}{8}=100,1875\ \text{UM/u}.
$$

Comparado ao melhor ask inicial de 100,10, o custo adicional é $801,50-8\times100,10=0,70$ UM. O desvio relativo é $100,1875/100,10-1\approx0,08741\%$, ou 8,74 pontos-base (bps; 1 bp = 0,01%).

O último preço negociado (100,40) não é o preço médio de execução (100,1875), e nenhum deles é necessariamente o próximo preço executável. O cenário usa uma fotografia do livro; em mercado real, novas ofertas, outras transações, prioridade de execução, cancelamentos, liquidez oculta, fees e latência alteram a execução.

```aqf-widget
schema_version: '1.0'
id: visible-depth-execution
type: financial-simulator
title: Liquidez visível e preço de execução
learning_objective: Explicar por que o preço médio, o último preço negociado e a melhor cotação inicial podem divergir.
instruction: Escolha o tamanho da compra e o cenário de profundidade. Compare o consumo de cada nível, a quantidade
  executada e os custos. Teste uma ordem de 15 unidades no mercado raso.
data:
  kind: hypothetical
  description: Livro de venda congelado; cenário raso e profundo têm os mesmos níveis de preço e diferentes quantidades
    visíveis. Bid inicial apenas para calcular spread.
  best_bid: 99.9
  best_ask: 100.1
  scenarios:
    shallow:
    - price: 100.1
      available: 3
    - price: 100.2
      available: 4
    - price: 100.4
      available: 5
    deep:
    - price: 100.1
      available: 10
    - price: 100.2
      available: 12
    - price: 100.4
      available: 15
assumptions:
- Somente uma compra agressiva de cada vez; prioridade de preço (menor ask primeiro). Não simular fila entre ordens
  de mesmo nível.
- Não há novas ofertas, cancelamentos, outras transações, taxas ou latência.
- Se não há volume suficiente, preencher apenas até o volume disponível e rotular saldo não executado; não inventar
  novos níveis. Regras de saldo reais dependem da venue e tipo de ordem.
- O desvio e custo adicional usam o melhor ask inicial e somente a quantidade executada. Não são custo total de
  transação nem impacto causal estimado em mercado vivo.
- Não enviar ordens reais.
inputs:
- id: scenario
  label: Profundidade do livro
  type: select
  unit: categorical
  default: shallow
  options:
  - id: shallow
    label: 'Raso: 3 / 4 / 5 u'
  - id: deep
    label: 'Profundo: 10 / 12 / 15 u'
- id: qty
  label: Quantidade desejada de compra
  type: slider
  unit: u
  min: 1
  max: 15
  step: 1
  default: 8
model:
  definitions:
  - symbol: scenario
    unit: categorical
    meaning: Livro de venda selecionado
  - symbol: qty
    unit: u
    meaning: Quantidade desejada
  - symbol: prices
    unit: UM/u
    meaning: Preços de venda fixos ordenados
  - symbol: available
    unit: u
    meaning: Quantidades disponíveis por nível
  - symbol: fills
    unit: u
    meaning: Quantidade executada por nível
  - symbol: Qfill
    unit: u
    meaning: Quantidade efetivamente executada
  - symbol: remaining
    unit: u
    meaning: Quantidade não executada
  - symbol: total
    unit: UM
    meaning: Custo financeiro de aquisição sem taxas
  - symbol: avg
    unit: UM/u
    meaning: Preço médio ponderado por quantidade executada
  - symbol: last
    unit: UM/u
    meaning: Último preço simulado em que fill>0
  - symbol: extra_cost
    unit: UM
    meaning: Custo adicional versus melhor ask inicial para quantidade executada
  - symbol: slippage_bps
    unit: bps
    meaning: Desvio relativo do preço médio versus ask inicial
  - symbol: spread_bps
    unit: bps
    meaning: Spread inicial em bps sobre o mid
  expressions:
  - target: prices
    formula: '[100.10,100.20,100.40]'
  - target: available
    formula: scenarios[scenario].available, na ordem de preços ascendente
  - target: fills
    formula: 'Inicialize remaining_work = qty. Para i em 0,1,2: fills[i] = min(available[i], remaining_work); remaining_work
      = remaining_work - fills[i]. Se remaining_work=0 continuar com fills=0. Recriar estado a cada alteração, sem
      consumir o snapshot permanentemente.'
  - target: Qfill
    formula: sum(fills)
  - target: remaining
    formula: qty - Qfill
  - target: total
    formula: sum(prices[i] * fills[i])
  - target: avg
    formula: total / Qfill (Qfill > 0 pelo domínio; caso contrário null)
  - target: last
    formula: último prices[i] com fills[i] > 0 (null se não houver fill)
  - target: extra_cost
    formula: total - 100.10 * Qfill
  - target: slippage_bps
    formula: 10000 * (avg / 100.10 - 1)
  - target: spread_bps
    formula: 10000 * (100.10 - 99.90) / ((100.10 + 99.90) / 2)
visualization:
  kind: order-book-with-execution
  layout: 'Tabela ou barras horizontais por nível de ask, preço e quantidade; indicar disponível, executada e remanescente
    de cada nível. Mostrar referência bid/ask inicial acima e status totalmente/parcialmente executada. Mobile:
    tabela estreita ou cards com labels completos.'
  levels: Renderizar preços [100.10,100.20,100.40] e disponíveis do cenário. Barra de disponível usa escala única
    (15 unidades por nível), fatia preenchida mostra fill com rótulo textual. Quantidade remanescente por nível=available[i]-fills[i].
  label_policy: O último preço simulado não é nova cotação; nenhum preço suposto além do livro. Se saldo>0, nota
    de execução parcial; se todos os níveis consumidos, dizer não há mais oferta neste snapshot.
outputs:
- id: filled
  variable: Qfill
  label: Quantidade executada
  unit: u
  decimals: 0
- id: unfilled
  variable: remaining
  label: Saldo não executado
  unit: u
  decimals: 0
- id: average
  variable: avg
  label: Preço médio executado
  unit: UM/u
  decimals: 4
- id: last
  variable: last
  label: Último preço simulado
  unit: UM/u
  decimals: 2
- id: total
  variable: total
  label: Custo total sem taxas
  unit: UM
  decimals: 2
- id: extra
  variable: extra_cost
  label: Custo acima do ask inicial
  unit: UM
  decimals: 2
- id: slippage
  variable: slippage_bps
  label: Desvio sobre melhor ask inicial
  unit: bps
  decimals: 2
- id: spread
  variable: spread_bps
  label: Spread inicial sobre mid
  unit: bps
  decimals: 2
behavior:
  update: Recalcular fills do snapshot original quando cenário ou quantidade muda. Atualizar tabela/barras, métricas
    e status de execução. Se saldo>0, não inventar preço nem calcular custo para o saldo. Comparar com ask inicial,
    mantendo mid e spread iniciais constantes.
  reset: true
  invalid_input: Impedir entradas fora dos limites e informar erro; não calcular com entrada inválida.
  persistence: false
experiments:
- action: shallow, qty=8
  question: Quais níveis são consumidos e a que preço médio?
  expected_insight: 3, 4 e 1; preço médio 100,1875, último 100,40 e custo 801,50.
- action: deep, qty=8
  question: A mesma cotação inicial determina o mesmo custo?
  expected_insight: 'Não: 8 unidades executam a 100,10, custo 800,80 e desvio zero.'
- action: shallow, qty=15
  question: Pode-se calcular média sobre as 15 desejadas?
  expected_insight: Não; 12 executadas e 3 não executadas, média calculada sobre 12.
fallback:
  description: 'Livro raso, compra de 8: fills [3,4,1], custo 801,50 UM, média 100,1875, último 100,40, custo acima
    do ask 0,70 UM e desvio ≈8,74 bps. O spread inicial é 20 bps.'
  default_inputs:
    scenario: shallow
    qty: 8
  default_outputs:
    Qfill: 8
    remaining: 0
    total: 801.5
    avg: 100.1875
    last: 100.4
    extra_cost: 0.7000000000000455
    slippage_bps: 8.741258741258306
    spread_bps: 20.0
  alternative_text: 'Nível 100,10: 3 de 3; nível 100,20: 4 de 4; nível 100,40: 1 de 5. São 8 unidades executadas
    com custo 801,50 UM.'
validation:
  numerical_cases:
  - name: baseline
    inputs:
      scenario: shallow
      qty: 8
    expected:
      Qfill: 8
      remaining: 0
      total: 801.5
      avg: 100.1875
      last: 100.4
      extra_cost: 0.7
      slippage_bps: 8.7412587412587
      spread_bps: 20
    tolerance: 1.0e-06
  - name: deep-same-size
    inputs:
      scenario: deep
      qty: 8
    expected:
      Qfill: 8
      remaining: 0
      total: 800.8
      avg: 100.1
      last: 100.1
      extra_cost: 0
      slippage_bps: 0
      spread_bps: 20
    tolerance: 1.0e-06
  - name: exercise-size
    inputs:
      scenario: shallow
      qty: 10
    expected:
      Qfill: 10
      remaining: 0
      total: 1002.3
      avg: 100.23
      last: 100.4
      extra_cost: 1.3
      slippage_bps: 12.987012987013
      spread_bps: 20
    tolerance: 1.0e-06
  - name: partial
    inputs:
      scenario: shallow
      qty: 15
    expected:
      Qfill: 12
      remaining: 3
      total: 1203.1
      avg: 100.258333333333
      last: 100.4
      extra_cost: 1.9
      slippage_bps: 15.817515817516
      spread_bps: 20
    tolerance: 1.0e-06
  - name: one-unit
    inputs:
      scenario: shallow
      qty: 1
    expected:
      Qfill: 1
      remaining: 0
      total: 100.1
      avg: 100.1
      last: 100.1
      extra_cost: 0
      slippage_bps: 0
      spread_bps: 20
    tolerance: 1.0e-06
  invariants:
  - sum(fills)=Qfill; Qfill+remaining=qty; fills[i] entre 0 e available[i].
  - Nenhum nível posterior é preenchido enquanto nível anterior tem saldo (prioridade de preço).
  - Avg ponderado pelas unidades efetivamente executadas, entre melhor ask e último fill.
  - Sem custo inventado para o saldo; extra_cost e slippage_bps não negativos dentro da precisão numérica.
  interactions:
  - Cenário altera profundidade sem mudar bid/ask inicial.
  - Slider altera quantidade e barras imediatamente; reset volta a shallow/8.
  - Caso parcial informa 3 u não executadas; nenhum NaN ou próximo preço fictício.
```

**O que observar:** mantendo as cotações iniciais iguais, aumentar a profundidade pode reduzir o custo de execução para uma ordem de mesmo tamanho. No cenário com dez unidades disponíveis no melhor ask, as oito unidades do exemplo executam a 100,10. A mesma melhor cotação não garante o mesmo custo de execução para qualquer tamanho de ordem.

> **Real-World Application** — Em negociação eletrônica, uma mudança de preço observada pode resultar de novas informações, redução da quantidade oferecida, urgência de execução, exposição de inventário ou ordens que atingem níveis diferentes do livro. A Aula 04 tratará formalmente da microestrutura e a Aula 20 da tecnologia de execução.

### 8.2 O que pode deslocar demanda e oferta em diferentes mercados?

A tabela oferece possíveis mecanismos, não regras universais de direção:

| Mercado | Evento hipotético | Mecanismo possível | O que mais precisa ser avaliado |
|---|---|---|---|
| Commodity agrícola | Safra abaixo do esperado | Menor disponibilidade; contração da oferta | Estoques, substitutos e efeito já antecipado. |
| Câmbio | Empresas têm pagamentos externos concentrados em certo período | Maior procura por moeda estrangeira ao preço anterior | Fluxos opostos, hedge prévio, juros e intermediação. |
| Ações | Revisão de expectativa de geração de caixa | Disposição a pagar muda | Taxa de desconto, risco, revisão anterior e liquidez. |
| Ativos digitais | Aumenta a demanda por liquidez em um ativo | Pode aumentar a urgência compradora ou vendedora | Qual lado, contraparte, fragmentação, custo e capacidade da venue. |
| Renda fixa | Expectativa sobre juros futuros muda | Reavaliação de pagamentos futuros e da atratividade relativa | Vencimento, indexação e risco; temas das próximas aulas. |

Antes de concluir uma direção, formule o cenário completo: qual curva ou expectativa muda, o que permanece fixo e qual informação já estava refletida. A mesma manchete pode afetar participantes de maneiras diferentes.

## 9. Quant Perspective — como transformar formação de preços em modelos e software

Um quant não precisa ter acesso a uma curva teórica perfeita para raciocinar sobre preços. Precisa definir o que deseja explicar, quais variáveis pode observar e quais hipóteses tornam o modelo útil.

| Dimensão | Pergunta | Aplicação nesta aula |
|---|---|---|
| Mercado | Por que uma transação ocorre a determinado preço? | Incentivos, preços de reserva, liquidez, expectativas e informação. |
| Matemática e estatística | Como formalizar e medir o mecanismo? | Curvas, equilíbrio, sensibilidade, elasticidade e revisão de expectativa. |
| Engenharia de software | Como transformar as relações em uma solução reproduzível? | Entradas validadas, funções determinísticas, visualização e testes. |

### 9.1 O problema quantitativo: previsão, explicação e identificação

Imagine que temos séries de preços e quantidades negociadas de um mercado. É tentador estimar uma regressão simples da quantidade sobre o preço e chamar o coeficiente de “elasticidade da demanda”.

Mas, a cada intervalo, oferta e demanda podem se deslocar. O preço observado é resultado da interação entre elas. Preço e quantidade são determinados simultaneamente. Uma associação positiva entre os dois pode refletir expansão de demanda ao longo da oferta, e não uma curva de demanda ascendente.

Esse é um problema de **endogeneidade**: uma variável explicativa pode estar relacionada ao mecanismo não observado que influencia o resultado. A relação estatística não identifica automaticamente a causalidade.

O que fazer em uma pesquisa?

1. Formular uma pergunta específica: estimar a sensibilidade da execução de uma ordem? Identificar um choque de oferta? Prever uma revisão de valor?
2. Escolher dados e horizonte apropriados: cotações, negócios, volume, profundidade, horários de notícias e condições de mercado, conforme a pergunta.
3. Estabelecer mecanismo e hipóteses de identificação. Conhecer variações exógenas plausíveis ou separar regimes pode ajudar, mas exige justificativa; não é uma solução automática.
4. Construir um baseline simples, testar em dados não usados no ajuste e avaliar robustez.
5. Medir custos, restrições e impacto econômico. Um resultado estatístico isolado não basta.

Um problema preditivo pode usar associação sem pretender causalidade, desde que validado fora da amostra e coerente com os dados disponíveis no instante da decisão. Um problema causal exige premissas adicionais. Um sistema operacional ainda precisa de disponibilidade, segurança, latência e controles adequados.

### 9.2 Exemplo de implementação: função de equilíbrio

O objetivo é reproduzir o nosso modelo contínuo, não estimar uma curva real. Dados de exemplo são sintéticos. O código usa apenas a biblioteca padrão do Python 3.

**Contrato:** recebe interceptos e inclinações, deslocamentos, retorna quantidade e preço ou rejeita entradas/solução fora do domínio educacional. A função é determinística e não depende de conexão externa.

```python
from math import isfinite, isclose

def equilibrium(a=80.0, c=25.0, b=0.6, k=0.5, d=0.0, s=0.0):
    """Equilíbrio interior do modelo linear educacional.
    Retorna (quantidade em u/período, preço em UM/u).
    """
    params = (a, c, b, k, d, s)
    if not all(isfinite(v) for v in params) or b <= 0 or k <= 0:
        raise ValueError("Parâmetros finitos e inclinações positivas são necessários.")

    q = (a - c + d + s) / (b + k)
    p_d = a + d - b * q
    p_s = c - s + k * q

    if not (0 < q <= 100 and 0 <= p_d <= 100):
        raise ValueError("Equilíbrio fora do domínio educacional.")
    if not isclose(p_d, p_s, rel_tol=1e-12, abs_tol=1e-10):
        raise ArithmeticError("As duas curvas não coincidem no equilíbrio.")
    return q, p_d

for d, s in [(0, 0), (10, 0), (0, 10), (10, 10)]:
    q, p = equilibrium(d=d, s=s)
    print(f"d={d:2} s={s:2} -> Q={q:.2f}, P={p:.2f}")

assert all(isclose(v, 50.0) for v in equilibrium())
assert equilibrium(d=10)[0] > equilibrium()[0]
assert equilibrium(d=10)[1] > equilibrium()[1]
assert equilibrium(s=10)[1] < equilibrium()[1]
```

Saída esperada (formato de código com ponto decimal):

```text
d= 0 s= 0 -> Q=50.00, P=50.00
d=10 s= 0 -> Q=59.09, P=54.55
d= 0 s=10 -> Q=59.09, P=44.55
d=10 s=10 -> Q=68.18, P=49.09
```

Este exemplo demonstra um princípio de engenharia: separar **motor de cálculo** da interface que o apresenta. A função não precisa saber se os parâmetros vêm de um slider, arquivo ou teste automatizado. A interface não deveria possuir cópias divergentes da mesma fórmula.

Em um código real, validação de tipos, precisão numérica, unidade mínima de negociação e limites de domínio merecem atenção adicional. O modelo de equilíbrio diz respeito a uma quantidade contínua; o livro de ofertas do laboratório é discreto. Não reutilize aritmética de quantidade contínua indiscriminadamente num motor de ordens.

> **Quant Perspective** — Um modelo não é útil só porque gera um gráfico convincente. Seu valor começa em uma pergunta econômica bem definida e passa por hipóteses auditáveis, matemática coerente, dados adequados e software testável.

## 10. Armadilhas conceituais e limitações

| Erro frequente | Por que está errado | Como raciocinar corretamente |
|---|---|---|
| "Houve mais compras do que vendas no volume executado." | Cada unidade executada tem comprador e vendedor. | Distinguir ordens agressoras, intenções, cancelamentos e liquidez. |
| "Oferta é o estoque de ativos existente." | Nem toda unidade está ofertada ao preço considerado. | Separar estoque, fluxo, curva econômica e quantidade visível. |
| "Preço subiu; a demanda deslocou." | A alta pode resultar de contração da oferta ou de choques simultâneos. | Formular contrafactuais e identificar os determinantes que mudaram. |
| "Demanda caiu porque acrescentei 10 ao preço." | Isso descreve movimento ao longo de uma curva fixa. | Reservar deslocamento para alteração de fatores não representados pelo próprio preço. |
| "Inclinação e elasticidade são a mesma coisa." | A inclinação tem unidades; a elasticidade usa mudanças relativas. | Calcular no ponto/intervalo e usar as unidades corretas. |
| "Elasticidade −1 implica receita idêntica para qualquer preço." | Elasticidade pontual unitária indica derivada local nula; pode mudar ao longo da curva. | Calcular a receita integralmente para variações finitas. |
| "Equilíbrio sempre é único, permanente e justo." | Depende de funções, restrições e instituições. | Indicar hipóteses; separar compatibilidade de intenções e bem-estar distributivo. |
| "Uma notícia boa faz o ativo subir." | O preço anterior pode incorporar uma expectativa ainda melhor. | Analisar a surpresa, risco e outras revisões em relação ao cenário anterior. |
| "Retorno positivo prova que o mercado é ineficiente." | O retorno pode remunerar risco ou ser aleatório. | Usar benchmark, ajuste ao risco, custos, testes fora da amostra e evidência de persistência. |
| "Preço da última transação é o preço garantido para negociar." | Liquidez e condições podem mudar; preço de referência difere da execução. | Considerar bid, ask, profundidade, volume e condições de execução. |
| "Uma regressão de volume em preço mede a demanda." | Ambos são resultados do equilíbrio e podem responder a choques simultâneos. | Separar associação, previsão e identificação causal. |
| "Cada mercado é linear e competitivo." | O modelo linear simplifica inclinações, capacidade e regras. | Usá-lo como instrumento de raciocínio; validar ou modificar hipóteses na aplicação. |

> **Common Pitfall** — O modelo de oferta e demanda é poderoso como linguagem para formular hipóteses. Torna-se perigoso quando usado como explicação retrospectiva impossível de refutar: qualquer movimento de preço pode ser narrado depois de ocorrido. Sempre pergunte que evidência distinguiria hipóteses concorrentes.

## 11. Knowledge Check

Responda antes de revelar as explicações. A meta é verificar o raciocínio, não memorizar fórmulas. Se errar, volte à seção correspondente e tente reconstruir o conceito com um exemplo próprio.

```aqf-quiz
schema_version: '1.0'
id: lesson-01-knowledge-check
title: Knowledge Check — formação de preços
intro: Responda a cada questão e confirme antes do feedback. Nas de múltipla escolha selecione todas as corretas.
  Nas numéricas use a unidade pedida e aceite vírgula decimal ou ponto inequívoco. Na questão aberta compare sua
  resposta com a rubrica.
questions:
- id: opportunity-cost
  type: single-choice
  learning_objective: Identificar a alternativa sacrificada.
  prompt: Você tem duas horas e pode estudar, receber 80 UM fazendo um trabalho, ou receber 50 UM em outro trabalho.
    Se o trabalho de 80 UM é sua melhor alternativa e você escolhe estudar, qual é o custo monetário de oportunidade?
  options:
  - id: a
    label: 0 UM, pois estudar não exige pagamento.
  - id: b
    label: 50 UM, a menor alternativa.
  - id: c
    label: 80 UM, a melhor alternativa abandonada.
  - id: d
    label: 130 UM, soma das duas alternativas.
  answer:
    correct_ids:
    - c
    explanation: O custo de oportunidade mede a melhor alternativa viável sacrificada, não a soma.
  feedback:
    correct: Correto. O custo de oportunidade mede a melhor alternativa viável sacrificada, não a soma.
    incorrect: Reveja a escolha mutuamente exclusiva e identifique a melhor alternativa não escolhida.
- id: reservation-price
  type: single-choice
  learning_objective: Distinguir possibilidade de troca de preço de reserva.
  prompt: Uma pessoa aceita pagar até 90 UM, e outra aceita vender a partir de 60 UM. Sem custos, qual afirmação
    é correta?
  options:
  - id: a
    label: A transação tem que ocorrer exatamente a 75 UM.
  - id: b
    label: Entre 60 e 90 UM pode haver ganho total de 30 UM sob os pressupostos.
  - id: c
    label: Qualquer preço acima de 90 UM favorece ambos.
  - id: d
    label: O preço define sozinho o valor de reserva de cada lado.
  answer:
    correct_ids:
    - b
    explanation: O intervalo de preços é compatível com a troca; o excedente total é 90−60=30 (uma parte é indiferente
      nos extremos).
  feedback:
    correct: Correto. O intervalo de preços é compatível com a troca; o excedente total é 90−60=30 (uma parte é
      indiferente nos extremos).
    incorrect: Compare disposição a pagar e disposição a aceitar; a negociação não exige divisão igual do excedente.
- id: curve-movement
  type: single-choice
  learning_objective: Distinguir movimento ao longo de uma curva de deslocamento.
  prompt: Se outros fatores ficam constantes e o preço sobe de 50 para 60, reduzindo a quantidade demandada, o que
    ocorreu?
  options:
  - id: a
    label: Deslocamento da demanda para a esquerda.
  - id: b
    label: Deslocamento da oferta para a direita.
  - id: c
    label: Movimento ao longo da curva de demanda.
  - id: d
    label: Aumento na disposição a pagar em toda curva.
  answer:
    correct_ids:
    - c
    explanation: O próprio preço variou; a relação entre preço e quantidade não foi deslocada.
  feedback:
    correct: Correto. O próprio preço variou; a relação entre preço e quantidade não foi deslocada.
    incorrect: Pergunte se o fator alterado é o próprio preço ou outra condição do mercado.
- id: clearing-quantity
  type: numeric
  learning_objective: Calcular a quantidade de equilíbrio do modelo linear.
  prompt: Use a=80, c=25, b=0,6, k=0,5 e choques d=10, s=0. Qual é Q* em u/período? Responda com pelo menos duas
    casas decimais.
  answer:
    expected_value: 59.0909090909
    unit: u/período
    tolerance: 0.0051
    explanation: Q*=(80−25+10)/(0,6+0,5)≈59,09.
  feedback:
    correct: Correto. Q*=(80−25+10)/(0,6+0,5)≈59,09.
    incorrect: Iguale os preços inversos das curvas e isole Q. Confira o sinal do choque d.
- id: supply-contraction
  type: single-choice
  learning_objective: Interpretar contração isolada de oferta.
  prompt: Com demanda descendente fixa e oferta originalmente crescente, o que tende a ocorrer no equilíbrio após
    contração da oferta, no modelo interior?
  options:
  - id: a
    label: Preço e quantidade aumentam.
  - id: b
    label: Preço diminui e quantidade aumenta.
  - id: c
    label: Preço aumenta e quantidade diminui.
  - id: d
    label: Preço e quantidade ficam fixos.
  answer:
    correct_ids:
    - c
    explanation: A oferta inversa fica mais alta para cada quantidade; a interseção com demanda descendente tem
      preço maior e quantidade menor.
  feedback:
    correct: Correto. A oferta inversa fica mais alta para cada quantidade; a interseção com demanda descendente
      tem preço maior e quantidade menor.
    incorrect: Desenhe a oferta contraída e compare as interseções mantendo a demanda fixa.
- id: simultaneous-shocks
  type: single-choice
  learning_objective: Compreender que preço não identifica deslocamentos de modo único.
  prompt: Se demanda e oferta crescem simultaneamente, no modelo convencional, o que podemos afirmar?
  options:
  - id: a
    label: O preço necessariamente sobe.
  - id: b
    label: O preço necessariamente cai.
  - id: c
    label: A quantidade aumenta, mas a direção do preço depende das magnitudes/sensibilidades.
  - id: d
    label: A quantidade necessariamente cai.
  answer:
    correct_ids:
    - c
    explanation: Expansões de oferta e demanda elevam a quantidade; seus efeitos isolados sobre o preço são opostos.
  feedback:
    correct: Correto. Expansões de oferta e demanda elevam a quantidade; seus efeitos isolados sobre o preço são
      opostos.
    incorrect: Separe o sinal de cada choque no preço e quantidade; depois combine os efeitos.
- id: arc-elasticity
  type: numeric
  learning_objective: Calcular elasticidade de arco com o ponto médio.
  prompt: 'Preço: 50 → 60 UM/u. Quantidade demandada na mesma curva: 50 → 45 u/período. Calcule a elasticidade de
    arco com sinal, arredondada a 4 casas decimais.'
  answer:
    expected_value: -0.578947368421
    unit: dimensionless
    tolerance: 5.1e-05
    explanation: (-5/47,5)/(10/55)≈−0,5789; demanda inelástica nesse intervalo.
  feedback:
    correct: Correto. (-5/47,5)/(10/55)≈−0,5789; demanda inelástica nesse intervalo.
    incorrect: Use as médias de preço e quantidade nos denominadores e preserve o sinal negativo.
- id: revenue
  type: single-choice
  learning_objective: Distinguir efeito local e mudança finita de elasticidade unitária.
  prompt: Em um ponto de demanda, a elasticidade-preço pontual é −1. O que podemos concluir sobre receita bruta?
  options:
  - id: a
    label: A receita é constante para qualquer mudança de preço.
  - id: b
    label: A derivada local da receita em relação ao preço é zero sob a hipótese de que toda demanda é vendida.
  - id: c
    label: Lucro é necessariamente máximo.
  - id: d
    label: A oferta é perfeitamente inelástica.
  answer:
    correct_ids:
    - b
    explanation: dR/dP=Q(1+ε). A derivada local é zero em ε=−1. Mudanças finitas dependem da curva; receita não
      é lucro.
  feedback:
    correct: Correto. dR/dP=Q(1+ε). A derivada local é zero em ε=−1. Mudanças finitas dependem da curva; receita
      não é lucro.
    incorrect: Distinga derivada local de alteração finita e lembre que o modelo não considera custos.
- id: surprise
  type: single-choice
  learning_objective: Interpretar revisão relativa de expectativa.
  prompt: 'No contrato hipotético que paga 80 ou 120, a chance do estado favorável passa de 90% para 75%. Com as
    hipóteses da aula, o valor-modelo:'
  options:
  - id: a
    label: Aumenta, pois a chance ainda é maior que 50%.
  - id: b
    label: Cai de 116 para 110.
  - id: c
    label: Permanece 120.
  - id: d
    label: Não pode ser calculado no modelo.
  answer:
    correct_ids:
    - b
    explanation: Valor esperado passa de 80+40×0,90=116 para 80+40×0,75=110. Nível favorável não equivale a revisão
      favorável.
  feedback:
    correct: Correto. Valor esperado passa de 80+40×0,90=116 para 80+40×0,75=110. Nível favorável não equivale a
      revisão favorável.
    incorrect: Compare a esperança antes e depois; não analise somente a probabilidade final.
- id: adverse-selection
  type: single-choice
  learning_objective: Reconhecer seleção adversa.
  prompt: Vendedores conhecem a qualidade do notebook e compradores não. O preço que compradores aceitam inicialmente
    é insuficiente para atrair os vendedores de maior qualidade. Qual mecanismo pode surgir?
  options:
  - id: a
    label: Seleção adversa, com menor qualidade média do conjunto ofertado.
  - id: b
    label: Garantia de eficiência informacional perfeita.
  - id: c
    label: Oferta aumenta necessariamente em todas as faixas.
  - id: d
    label: Toda perda é causada por fraude.
  answer:
    correct_ids:
    - a
    explanation: Tipos de vendedor participam diferentemente sob o mesmo preço; a composição pode se tornar pior
      para o comprador.
  feedback:
    correct: Correto. Tipos de vendedor participam diferentemente sob o mesmo preço; a composição pode se tornar
      pior para o comprador.
    incorrect: Observe quem desiste e como isso muda a composição do conjunto ofertado.
- id: market-efficiency
  type: multiple-choice
  learning_objective: Distinguir afirmações legítimas e indevidas sobre eficiência informacional.
  prompt: Quais afirmações sobre eficiência informacional são corretas? Selecione todas as corretas.
  options:
  - id: a
    label: A forma semiforte se refere a informações públicas relevantes.
  - id: b
    label: Eficiência implica retorno esperado zero de todo ativo.
  - id: c
    label: Testar retorno anormal exige um modelo de retorno esperado e consideração de custos/riscos.
  - id: d
    label: Mercados rápidos são necessariamente informacionalmente perfeitos.
  answer:
    correct_ids:
    - a
    - c
    explanation: A e C. A forma semiforte delimita informação pública; retorno anormal depende de benchmark/modelo
      e custos. B e D confundem eficiência com retorno zero e velocidade operacional.
  feedback:
    correct: Correto. A e C. A forma semiforte delimita informação pública; retorno anormal depende de benchmark/modelo
      e custos. B e D confundem eficiência com retorno zero e velocidade operacional.
    incorrect: Separe conjunto de informação, expectativa de retorno e qualidade operacional.
- id: average-execution
  type: numeric
  learning_objective: Distinguir preço médio da última transação.
  prompt: Na compra hipotética de 8 u do livro raso, são 3 u a 100,10, 4 u a 100,20 e 1 u a 100,40. Qual é o preço
    médio em UM/u, com 4 casas decimais?
  answer:
    expected_value: 100.1875
    unit: UM/u
    tolerance: 5.1e-05
    explanation: (3×100,10+4×100,20+1×100,40)/8 = 100,1875 UM/u.
  feedback:
    correct: Correto. (3×100,10+4×100,20+1×100,40)/8 = 100,1875 UM/u.
    incorrect: Some preço × quantidade de cada execução e divida pela quantidade executada, não pelo número de níveis.
- id: identify-mechanism
  type: open
  learning_objective: Formular hipóteses quant e distinguir dado de causalidade.
  prompt: Um ativo sobe 5% em um intervalo. Um colega afirma que houve “mais compras do que vendas”. Explique por
    que essa frase é incompleta, apresente duas hipóteses concorrentes compatíveis com a alta e indique dados que
    ajudariam a investigar.
  answer:
    model_answer: Em toda transação concluída, o volume comprado iguala o vendido. A alta pode decorrer, por exemplo,
      de uma revisão positiva de expectativas que aumenta preços de reserva ou de uma retirada de ofertas de venda/menor
      profundidade, ou ainda de urgência de ordens agressoras. Dados de cotações, profundidade, timestamps de negócios
      e eventos informacionais ajudam a diferenciar mecanismos. Observar um preço isolado não identifica causalidade.
    rubric:
    - Distingue volume executado de intenções ou agressão.
    - Apresenta pelo menos duas hipóteses distintas, não como fatos.
    - Indica dados pertinentes e reconhece limites de identificação.
    explanation: O objetivo é formular hipóteses verificáveis com dados adequados; nenhum movimento de preço isolado
      revela uma causa única.
  feedback:
    rubric: Compare sua resposta com os três critérios. Se faltar causalidade, tente dizer qual observação distinguiria
      as hipóteses. Não há nota automática.
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
- Cada questão objetiva aceita exatamente o conjunto correct_ids; múltipla escolha exige conjunto exato e não penaliza
  antes da tentativa.
- Questões numéricas aceitam decimal com vírgula ou ponto sem separador ambíguo de milhar, e a tolerância absoluta
  informada; entrada inválida ou vazia deve pedir correção, não contar como erro.
- Questão aberta disponibiliza resposta-modelo e rubrica após ação explícita, sem scoring automático.
- Nenhuma solução visível antes de tentativa ou ação de revelar na questão aberta; feedback e nova tentativa funcionam
  independentemente.
- Gabarito completo em fallback/print separado das perguntas.
```

## 12. Exercícios práticos

### Exercício 1 — Análise econômica de um mercado

Imagine um evento em um local com capacidade de 1.000 lugares. Na sessão em análise, todos os lugares estão ofertados independentemente do preço, e a oferta é fixa. Antes de um anúncio sobre o evento, exatamente 1.000 compradores queriam ingresso ao preço de 100 UM. Depois do anúncio, ao mesmo preço, há 1.400 compradores aptos e dispostos a comprar. A demanda continua decrescente e assume-se que um preço de equilíbrio mais alto existe.

1. O que se deslocou?
2. Qual é o excesso de demanda ao preço antigo?
3. Como tendem a mudar preço de equilíbrio e quantidade de equilíbrio?
4. O que não é possível calcular sem conhecer a nova curva de demanda?

**Critério de conclusão:** distinguir capacidade, intenção de demanda e preço; explicar por que não é possível inventar um novo preço.

### Exercício 2 — Equilíbrio com contração de oferta

Use o modelo da seção 5 ($a=80$, $c=25$, $b=0,6$, $k=0,5$). Ocorre uma contração de oferta de 10 UM/u; a demanda não muda. Em seguida, no mesmo cenário, a demanda se expande em 10 UM/u.

1. Identifique os valores de $d$ e $s$ no primeiro caso.
2. Calcule quantidade e preço de equilíbrio após a contração de oferta.
3. Mantendo a oferta contraída, calcule o equilíbrio após a expansão de demanda.
4. Compare o último equilíbrio com o baseline: preço e quantidade. Explique como dois choques podem elevar preço sem alterar a quantidade.

**Critério de conclusão:** aplicar convenções de sinais, indicar unidades e conferir os dois preços das curvas no equilíbrio.

### Exercício 3 — Elasticidade e receita

Considere uma demanda fictícia local $Q_d(P)=80-0,5P$, em que $P$ é UM/u e quantidade é u/período no intervalo de preços de 40 a 60. O preço sobe de 40 para 60.

1. Calcule as quantidades inicial e final.
2. Calcule a elasticidade de arco pelo ponto médio e classifique a demanda no intervalo.
3. Calcule a receita inicial, final e a variação percentual.
4. Calcule a elasticidade pontual ao preço inicial. Explique por que ela difere da elasticidade de arco.
5. Pode-se concluir que o lucro aumentou? Por quê?

**Critério de conclusão:** distinguir medidas relativas, pontuais e de arco; não confundir receita com lucro.

### Exercício 4 — Expectativa e informação

O contrato da seção 5.6 paga 120 ou 80 UM. Antes de uma notícia, o cenário favorável tem probabilidade de 40%; depois, de 65%. Use as mesmas premissas de taxa zero, neutralidade ao risco, ausência de custos.

1. Calcule os dois valores-modelo.
2. Calcule a diferença absoluta e percentual.
3. Dê um exemplo de informação favorável em termos absolutos que poderia produzir revisão negativa de preço.
4. Se dois participantes atribuem probabilidades distintas ao mesmo cenário, isso implica necessariamente assimetria de informação? Explique.
5. Cite dois fatores excluídos do modelo cuja mudança poderia alterar o preço de um ativo real.

**Critério de conclusão:** separar fato, crença, expectativa, surpresa e preço transacionado.

### Exercício 5 — Da visão econômica à execução

Use o livro raso da seção 8.1 e uma ordem agressiva sintética de compra de 10 unidades.

1. Informe as quantidades executadas a cada preço.
2. Calcule o custo total e preço médio.
3. Calcule o custo acima do melhor ask inicial em UM e o desvio em bps.
4. Como muda a interpretação se a quantidade desejada for 15 unidades e nenhuma nova oferta chegar?
5. É possível concluir a causa de uma alta observada apenas pelo aumento do preço médio de uma execução? Explique.

**Critério de conclusão:** distinguir quantidade solicitada, executada e remanescente, bem como último preço, preço médio e referência de custo.

### Exercício 6 — Hands-on: pequeno motor de equilíbrio

Implemente duas funções determinísticas em uma linguagem à sua escolha, usando os mesmos dados e domínios do modelo linear:

1. `equilibrium(d, s)`: para $d,s\in[-20,20]$ (UM/u), retorne quantidade e preço de equilíbrio.
2. `excess_demand(price, d, s)`: dado um preço no intervalo em que ambas as funções diretas são não negativas ($c-s\le P\le a+d$) e dentro de [0,100], calcule $Q_d(P)-Q_s(P)$ em u/período.

**Entregável:** funções, testes automatizados, tabela dos quatro cenários do exemplo da seção 9.2 e breve interpretação de quando o modelo deixaria de ser adequado.

**Requisitos:** entradas finitas e no domínio; não substituir entradas inválidas silenciosamente por zero; cálculo em precisão integral; arredondar apenas na exibição; sem conexão com exchanges ou APIs.

**Invariantes:** o preço de equilíbrio deve zerar o excesso de demanda dentro de tolerância absoluta de $10^{-9}$ u/período; aumento isolado em $d$ eleva preço e quantidade; aumento isolado em $s$ reduz preço e eleva quantidade; entradas inválidas são rejeitadas.

### Resoluções e gabarito

#### Exercício 1

1. A demanda se deslocou para a direita; a capacidade e curva de oferta fixa não mudaram.
2. Excesso ao preço antigo: $1.400-1.000=400$ ingressos.
3. Com oferta vertical, o preço de equilíbrio aumenta e a quantidade continua 1.000, sob as hipóteses do exercício.
4. Falta a relação entre preço e demanda após o anúncio. Não é possível determinar o novo preço numericamente apenas pela demanda a 100. Uma curva que cai rapidamente com preço exige um aumento menor que uma que cai lentamente.

#### Exercício 2

Contração de oferta de 10 significa $s=-10$; demanda inicial fixa, $d=0$.

$$
Q^*=\frac{55+0-10}{1,1}=40,9091,
\quad P^*=80-0,6\times40,9091=55,4545.
$$

Preço da oferta: $25-(-10)+0,5\times40,9091=55,4545$ (mesmo resultado, salvo arredondamento). Depois, $d=10$ e $s=-10$:

$$
Q^*=\frac{55+10-10}{1,1}=50,
\quad P^*=90-0,6\times50=60.
$$

O baseline era 50 u/período e 50 UM/u. Os efeitos dos choques sobre a quantidade se cancelaram; os efeitos sobre o preço reforçaram-se. O preço final é 60 UM/u e a quantidade é 50 u/período.

#### Exercício 3

Quantidades: $Q_0=80-0,5\times40=60$ e $Q_1=80-0,5\times60=50$ u/período.

$$
\varepsilon_{arc}=\frac{(50-60)/55}{(60-40)/50}
=\frac{-10/55}{20/50}\approx-0,4545.
$$

Demanda inelástica no intervalo. Receita: $R_0=40\times60=2.400$, $R_1=60\times50=3.000$ UM/período. Variação de +600 UM/período ou +25%.

Elasticidade pontual a 40: $-0,5\times40/60=-0,3333$. A primeira é medida relativa no ponto; a segunda compara variação finita com as médias do intervalo. A elasticidade de uma demanda linear não é constante em toda curva. Não sabemos o lucro: faltam os custos, restrições de produção e condições efetivas de venda.

#### Exercício 4

$$
V_0=80+40\times0,40=96,
\quad V_1=80+40\times0,65=106\ \text{UM/contrato}.
$$

A diferença é +10 UM/contrato, ou $10/96\times100\approx10,42\%$.

Exemplo de revisão negativa: esperava-se notícia que justificaria probabilidade favorável de 90%; o anúncio indica uma probabilidade percebida de 65%, ainda superior a 50%, mas abaixo do que se esperava. Mesmo com cenário ainda majoritariamente favorável, a revisão do modelo é negativa.

Probabilidades diferentes podem decorrer de opiniões, parâmetros e interpretações distintas sobre a mesma informação; não provam assimetria informacional. Entre os fatores omitidos: valor do dinheiro no tempo, prêmio de risco, liquidez, custos, restrições e revisão dos próprios pagamentos possíveis. Qualquer dois corretamente explicados são suficientes.

#### Exercício 5

Executam-se 3 unidades a 100,10, 4 a 100,20 e 3 a 100,40.

$$
C=300,30+400,80+301,20=1.002,30\ \text{UM}.
$$

$$
\overline P=1.002,30/10=100,23\ \text{UM/u}.
$$

Custo acima do ask inicial: $1.002,30-10\times100,10=1,30$ UM.

$$
\left(\frac{100,23}{100,10}-1\right)\times10.000
\approx12,99\ \text{bps}.
$$

Com desejo de 15 unidades e apenas 12 disponíveis, sob a nossa regra de livro congelado, 12 executam e 3 ficam sem execução. O custo efetivo é $3\times100,10+4\times100,20+5\times100,40=1.203,10$ UM; preço médio sobre as 12 executadas é aproximadamente 100,2583 UM/u. Não deve ser dividido por 15. O tratamento real do saldo depende das regras da ordem e da venue; neste exercício nenhum novo preço é suposto.

Uma alta do preço médio de execução pode refletir menor profundidade, maior tamanho ou nível de preços diferente, entre outros fatores. Para atribuir causalidade a informação ou mudança fundamental, são necessários dados e hipótese adicional.

#### Exercício 6

Uma implementação de referência em Python (pode ser comparada à função mais geral da seção 9.2):

```python
from math import isfinite, isclose

def validate_shocks(d, s):
    if not all(isfinite(v) and -20 <= v <= 20 for v in (d, s)):
        raise ValueError("Choques precisam ser finitos e pertencer a [-20, 20].")

def equilibrium(d, s):
    validate_shocks(d, s)
    q = (55 + d + s) / 1.1
    p = 80 + d - 0.6 * q
    if not (0 < q <= 100 and 0 <= p <= 100):
        raise ValueError("Equilíbrio fora do domínio.")
    return q, p

def excess_demand(price, d, s):
    validate_shocks(d, s)
    if not isfinite(price) or not (max(0, 25 - s) <= price <= min(100, 80 + d)):
        raise ValueError("Preço fora da região de quantidades não negativas.")
    demand = (80 + d - price) / 0.6
    supply = (price - 25 + s) / 0.5
    return demand - supply

for d, s in [(0, 0), (10, 0), (0, 10), (10, 10), (-20, -20), (20, 20)]:
    q, p = equilibrium(d, s)
    assert abs(excess_demand(p, d, s)) <= 1e-9
    if d in (0, 10) and s in (0, 10):
        print(f"{d:2} {s:2} | Q={q:.2f} | P={p:.2f}")

q0, p0 = equilibrium(0, 0)
qd, pd = equilibrium(10, 0)
qs, ps = equilibrium(0, 10)
assert qd > q0 and pd > p0
assert qs > q0 and ps < p0
assert isclose(excess_demand(50, 0, 0), 0, abs_tol=1e-9)

for operation in (
    lambda: equilibrium(21, 0),
    lambda: equilibrium(float("nan"), 0),
    lambda: excess_demand(0, 0, 0),
):
    try:
        operation()
    except ValueError:
        pass
    else:
        raise AssertionError("Entrada inválida não foi rejeitada")
```

Saída esperada:

```text
 0  0 | Q=50.00 | P=50.00
10  0 | Q=59.09 | P=54.55
 0 10 | Q=59.09 | P=44.55
10 10 | Q=68.18 | P=49.09
```

Uma solução correta em outra linguagem deve preservar os resultados e invariantes, não a sintaxe. Observar que as funções assumem curvas lineares, equilíbrio interior, mercado fictício e período fixo. Não são adequadas sem adaptação para livro discreto, capacidade rígida, limites de preço, agentes estratégicos, choques dependentes do preço, custos de negociação ou estimação empírica de curvas.

## 13. Key Takeaways — o que levar desta aula

- Escassez e alternativas conferem custo de oportunidade às decisões. Trocas voluntárias podem criar ganhos porque as disposições a comprar e vender são distintas.
- Demanda e oferta são relações condicionais. Quantidade demandada ou ofertada é um ponto específico dessas relações; mudar o preço não equivale a mudar a curva.
- Equilíbrio é compatibilidade das intenções a um preço e sob hipóteses. Toda transação concluída já tem comprador e vendedor; o desequilíbrio relevante está nas intenções e na liquidez, não na contagem dupla do volume executado.
- Choques podem mudar preço e quantidade conjuntamente. Não é possível deduzir a causa de uma mudança de preço sem hipóteses e evidências adicionais.
- Elasticidade mede resposta relativa, depende do ponto/horizonte e não é sinônimo de inclinação ou de lucro.
- Preços financeiros dependem de expectativas e riscos. Uma informação deve ser interpretada em relação ao que era conhecido ou esperado anteriormente.
- Assimetria informacional pode alterar a participação e o custo de liquidez. Eficiência informacional é uma hipótese a testar com referência a custos, riscos, informação e modelos.
- Descoberta de preços é um processo de mercado. Último preço, preço disponível, preço médio de execução e valor-modelo são medidas diferentes.
- Uma solução quant começa pelo mecanismo econômico, formaliza premissas e medidas e termina em uma implementação reproduzível, validada e útil.

> **Key Takeaway** — Preços não são dados isolados. São resultados de decisões sob restrições, informações, expectativas e regras de negociação. A primeira tarefa de um quant é entender o processo que gerou o dado antes de modelá-lo.

**Ponte para a Aula 02 — Moeda, juros e valor do dinheiro no tempo:** usamos preços e expectativas em um contrato com um pagamento futuro, mas tratamos 100 UM hoje e 100 UM recebidos depois como equivalentes. Essa hipótese retirou da análise um elemento central da economia financeira: o tempo. Na próxima aula, vamos estudar moeda, juros nominais e reais, capitalização, desconto e custo de oportunidade do capital.

## 14. Referências

### Fontes utilizadas e leitura principal

Os exemplos, diagramas conceituais, problemas, modelagem numérica e código desta aula foram elaborados para fins educacionais. Os textos abaixo embasam os conceitos, não são fontes dos nossos dados hipotéticos. As referências e os títulos/links foram consultados para a preparação da aula, em 23 de dezembro de 2026.

1. OpenStax. *Principles of Economics 3e*. [Capítulo 2 — Choice in a World of Scarcity: resumo](https://openstax.org/books/principles-economics-3e/pages/2-key-concepts-and-summary). Escassez, restrição orçamentária, custo de oportunidade e escolhas na margem. Leitura principal para a seção 3.
2. OpenStax. *Principles of Economics 3e*. [Capítulo 3 — Demand and Supply](https://openstax.org/books/principles-economics-3e/pages/3-introduction-to-demand-and-supply); [§3.2 — Shifts in Demand and Supply for Goods and Services](https://openstax.org/books/principles-economics-3e/pages/3-2-shifts-in-demand-and-supply-for-goods-and-services); [§3.5 — Demand, Supply, and Efficiency](https://openstax.org/books/principles-economics-3e/pages/3-5-demand-supply-and-efficiency). Equilíbrio, movimentos versus deslocamentos e excedentes.
3. OpenStax. *Principles of Economics 3e*. [§5.1 — Price Elasticity of Demand and Price Elasticity of Supply](https://openstax.org/books/principles-economics-3e/pages/5-1-price-elasticity-of-demand-and-price-elasticity-of-supply). Elasticidade e método do ponto médio.
4. Harris, Larry. *Trading and Exchanges: Market Microstructure for Practitioners*. Oxford University Press, 2002. [Página da obra e sumário](https://academic.oup.com/book/52292). Em particular, capítulos 4 (ordens), 5–6 (estruturas de mercado) e 10 (traders informados e eficiência). Aprofunda descoberta de preços e microestrutura. A página do editor identifica a obra; leitura integral pode exigir acesso.
5. Akerlof, George A. *The Market for “Lemons”: Quality Uncertainty and the Market Mechanism*. Quarterly Journal of Economics, 84(3), 488–500, 1970. [Referência editorial/DOI](https://doi.org/10.2307/1879431). Leitura clássica para informação assimétrica e seleção adversa; o exemplo de notebooks é próprio da aula, não reprodução do artigo.
6. Fama, Eugene F. *Efficient Capital Markets: A Review of Theory and Empirical Work*. Journal of Finance, 25(2), 383–417, 1970. [DOI](https://doi.org/10.1111/j.1540-6261.1970.tb00518.x). Hipótese dos mercados eficientes, conjuntos de informação e teste de retornos.
7. Grossman, Sanford J.; Stiglitz, Joseph E. *On the Impossibility of Informationally Efficient Markets*. American Economic Review, 70(3), 393–408, 1980. [Cópia acadêmica hospedada pela University of Maryland](https://terpconnect.umd.edu/~wermers/ftpsite/FAME/grossman_stiglitz_%281980%29.pdf). Tensão entre informação custosa e incorporação de informação aos preços.
8. Investor.gov (SEC). [Understanding Order Types — Investor Bulletin](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-14). Introdução às ordens a mercado e limitadas para o contexto de ações; regras específicas de outros mercados podem variar.

### Aprofundamento opcional

- Leia primeiro os capítulos 2, 3 e 5 de OpenStax para consolidar microeconomia. Experimente reproduzir os gráficos da aula com curvas diferentes, mantendo as unidades e os domínios explícitos.
- A leitura dos artigos de Akerlof, Fama e Grossman–Stiglitz é opcional nesta fase; comece pelas questões econômicas que procuram responder, sem necessidade de dominar toda a matemática dos artigos.
- Use o sumário de Larry Harris para orientar temas que serão retomados nas Aulas 04 e 20. Observe quais problemas são de ordem, estrutura, liquidez e informação.

<!-- AUTHOR: Versão 0.1.0, conteúdo elaborado para revisão humana antes do HTML. Os widgets especificados não foram implementados nesta etapa. -->
