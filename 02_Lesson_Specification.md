---
document: "AQF Lesson Specification"
version: "1.0.0"
schema_version: "1.0"
status: "baseline"
language: "pt-BR"
course: "Applied Quantitative Finance"
companion_documents:
  - "01_Design_System.md"
  - "03_Lesson_Template.md"
---

# Applied Quantitative Finance — Lesson Specification v1.0

> Contrato editorial, pedagógico e técnico para a produção das aulas em Markdown e a sua transformação fiel em HTML interativo.

## 1. Objetivo e escopo

Cada aula tem **um Markdown canônico**, completo e revisável por uma pessoa. O arquivo inclui o texto integral do material de estudo e, em blocos estruturados, a especificação de figuras, simuladores e avaliações. O agente implementador recebe essa fonte mais este contrato e o Design System para gerar um único HTML offline.

A trilha forma um profissional que conecta três disciplinas: mercado financeiro, matemática/estatística e engenharia de software. O público padrão tem raciocínio lógico ou formação em exatas, mas não se presume conhecimento prévio de mercado. O material é independente e pode ser usado para estudo individual ou com mentor.

Use quatro semanas de formação comum, com cinco aulas por semana (20 aulas; 80 horas totais sugeridas, não obrigatórias). Uma aula corresponde a um tópico do overview. Em um dia de quatro horas, o tempo pode ser dividido entre leitura/explicação, estudo complementar, laboratórios e discussão/reflexão. **O HTML não precisa durar quatro horas de leitura contínua.** Duração e profundidade são estimadas de acordo com o assunto, sem impor quantidade artificial de páginas ou widgets.

### Mapa da trilha

Números e títulos abaixo correspondem à ementa do overview. Nomes dos arquivos são slugs estáveis sugeridos; o título em português é usado no material didático.

| Semana | Aula | Título | Slug do arquivo (sem extensão) |
|---|---:|---|---|
| 1 — Market Foundations | 01 | Fundamentos econômicos e formação de preços | 01_Supply_and_Demand |
| 1 | 02 | Moeda, juros e valor do dinheiro no tempo | 02_Money_and_Interest_Rates |
| 1 | 03 | Estrutura do sistema financeiro | 03_Financial_System |
| 1 | 04 | Microestrutura de mercado | 04_Market_Microstructure |
| 1 | 05 | Posições, risco e resultado financeiro | 05_Positions_Risk_and_PnL |
| 2 — Financial Instruments & Derivatives | 06 | Classes de ativos e mercado à vista | 06_Asset_Classes_and_Spot |
| 2 | 07 | Introdução aos derivativos | 07_Introduction_to_Derivatives |
| 2 | 08 | Contratos futuros e a termo | 08_Futures_and_Forwards |
| 2 | 09 | Carrego e custo de funding | 09_Cost_of_Carry_and_Funding |
| 2 | 10 | Margem, colateral e gestão de risco | 10_Margin_Collateral_and_Risk |
| 3 — Banking & Treasury | 11 | Balanço patrimonial de uma instituição financeira | 11_Bank_Balance_Sheet |
| 3 | 12 | Tesouraria bancária e ALM | 12_Treasury_and_ALM |
| 3 | 13 | Mesas de trading e market making | 13_Trading_and_Market_Making |
| 3 | 14 | Mercado de câmbio e pagamentos internacionais | 14_FX_and_Cross_Border_Payments |
| 3 | 15 | Ciclo de vida de uma operação financeira | 15_Trade_Lifecycle |
| 4 — Digital Assets & Electronic Trading | 16 | Fundamentos de ativos digitais | 16_Digital_Assets |
| 4 | 17 | Stablecoins e infraestrutura de pagamentos | 17_Stablecoins_and_Payments |
| 4 | 18 | Contratos perpétuos e funding rate | 18_Perpetuals_and_Funding |
| 4 | 19 | Estratégias quantitativas em cripto | 19_Quantitative_Crypto_Strategies |
| 4 | 20 | Arquitetura de execução eletrônica | 20_Electronic_Trading_Architecture |

## 2. Arquivos, responsabilidades e precedência

| Artefato | Responsabilidade |
|---|---|
| `applied_quantitative_finance.html` | Overview de referência: filosofia, ementa e identidade existente. |
| `01_Design_System.md` | Aparência, componentes visuais, interação, acessibilidade e impressão. |
| `02_Lesson_Specification.md` | Este contrato: autoria, estrutura, schema, implementação, validações e entrega. |
| `03_Lesson_Template.md` | Modelo de partida para escrever a aula, não um conteúdo final e não uma aula. |
| `NN_Nome_da_Aula.md` | Fonte canônica: objetivos, explicações, equações, dados, exemplos, problemas, respostas e widgets. |
| `NN_Nome_da_Aula.html` | Renderização fiel, interativa, legível e independente do mesmo conteúdo. |

1. A autoria define explicitamente os fatos, modelos, hipóteses, exemplos e regras de cada aula. Sua revisão humana deve anteceder a geração definitiva.
2. O contrato global define sintaxe, requisitos de qualidade e limites. O Design System determina apresentação.
3. Em conflito de conteúdo (ex.: fórmula divergente do exemplo ou resultado esperado), **não escolha silenciosamente**: relate a inconsistência, proponha correção no Markdown e só então renderize a versão aprovada. Ajustes cosméticos de layout que não alterem significado são permitidos.
4. O HTML não deve diluir exemplos, remover qualificações, alterar valores, adicionar fatos não verificados nem introduzir recomendações financeiras ou projetos institucionais. Não transforme a tarefa de implementação em uma nova tarefa de pesquisa.
5. Novos componentes podem ser propostos no processo de autoria. Se não estiverem no catálogo, atualizar o contrato ou especificar uma extensão compatível de forma explícita antes de implementar.
6. Uma atualização de conteúdo deve partir do Markdown, e a versão HTML correspondente deve ser regenerada. Evite divergência entre as fontes.

## 3. Método de autoria

### 3.1 Sequência didática

**Intuição → conceituação → mecanismo/visualização → formalização → experimentação → aplicação → consolidação**.

- Comece por uma pergunta genuína, um fenômeno ou um problema concreto. Não comece por uma lista de jargões de mercado.
- Use exemplos cotidianos quando ajudam a intuição e introduza gradualmente o vocabulário financeiro. Na primeira ocorrência, dê o termo em inglês entre parênteses quando útil (ex.: preço de compra, *bid*).
- Mostre o mecanismo com exemplos resolvidos; explique a lógica de cada etapa e o porquê econômico, não apenas o cálculo.
- Formalize somente depois de dar significado às variáveis. Indique símbolos, unidades, hipóteses, convenção de sinais e horizonte de tempo.
- Conecte a aula a conhecimento anterior. Faça referência prospectiva ao que será estudado mais adiante, sem pressupor domínio.
- Pense como quant: explicite *qual problema econômico*, *quais dados e hipóteses* e *como implementar, testar e medir*.
- Cada visual deve cumprir uma função. Use widgets onde mudar parâmetros, explorar cenários ou responder perguntas melhora a aprendizagem. Nem toda seção precisa de widget.
- Alterne texto, gráficos, diagramas, exemplos e breves verificações de entendimento. A aula deve ser atraente por clareza, não por excesso de elementos.
- Encerre com síntese substantiva, exercícios com resolução e preparação para a aula seguinte.

### 3.2 Rigor financeiro, factual e numérico

- Distinga fatos, simplificações, hipóteses e cenários. Exemplo fictício deve ser identificado; fontes de dados reais precisam de identificação, período e data da observação. Não misturar fatos atuais com cenário sem indicar.
- Escreva taxas, unidades e bases de cálculo explicitamente. Diferencie aporte, exposição, colateral, P&L e fluxo de caixa. Defina sinais, moeda, calendário, periodicidade e custos incluídos/excluídos, conforme o tema.
- Procure referências primárias ou livros reconhecidos durante a autoria, quando houver necessidade de verificação (especialmente regras vigentes, especificações de venues, taxas e regulação). Referências factuais devem ser verificadas, não inventadas. A implementação não deve consultar notícias ou dados ao vivo para "atualizar" conteúdo sem pedido.
- Não reproduza extensamente textos ou imagens de fontes protegidas. Produza explicações próprias, cite a origem e respeite licenças.
- A aula ensina modelos e técnicas, não recomenda alocação, contratação ou operação financeira. Se houver decisões financeiras reais, dados sensíveis ou autorizações regulatórias, separar claramente da atividade educacional.
- Validar exemplos com cálculo independente e reconciliar gráfico, equação, texto, tabela e testes do widget. Se a aula discute uma hipótese sem solução única, declarar as alternativas e limitações em vez de forçar resposta.

### 3.3 Estrutura editorial

Use uma única H1 com o título. As subseções H2 a seguir são o padrão. Não precisa repetir exatamente todos os títulos, mas os elementos marcados **E** são essenciais para cada aula, e os **C** são aplicados conforme pertinência (se omitidos, a justificativa fica no comentário de autoria, não na aula).

| Ordem | Seção | Status | Função |
|---:|---|---|---|
| 1 | Motivação | E | Problema instigante que justifica o conteúdo. |
| 2 | Objetivos de aprendizagem e pré-requisitos | E | 3–6 resultados observáveis e ponte com a ementa. |
| 3 | Intuição fundamental | E | Explicação qualitativa com analogia/exemplo. |
| 4 | Desenvolvimento conceitual | E | Mecanismos, vocabulário, relações e contexto. |
| 5 | Formalização matemática | C | Modelos, derivação, convenções, hipóteses e interpretação. Não inventar equação onde não cabe. |
| 6 | Exemplos resolvidos | E | Ao menos um caso passo a passo; priorizar variedade quando útil. |
| 7 | Laboratório interativo | C | Exploração controlada, instruída por pergunta e tarefa. Pode ser distribuído pelo texto. |
| 8 | Aplicação no mercado | E | Contexto representativo, genérico ou público. |
| 9 | Quant Perspective | E | Dados → modelo → software → métricas → riscos. |
| 10 | Armadilhas e limitações | E | O que não pode ser inferido; erros frequentes. |
| 11 | Knowledge Check | E | Autoavaliação com explicações e retomada. Pode aparecer também ao longo da aula. |
| 12 | Exercícios práticos | E | Tarefas independentes, critérios de sucesso e solução. |
| 13 | Key Takeaways e ponte para próxima aula | E | Síntese, relação com a trilha e competências. |
| 14 | Referências | E | Fontes utilizadas e leituras complementares; sem referência inventada. |

Blocos visuais e questões devem aparecer próximos aos conceitos que ilustram, mesmo se a ordem incluir uma seção consolidada de laboratório. Não criar seções vazias, títulos redundantes ou repetir uma demonstração inteira apenas para preencher um template.

### 3.4 Formato de prosa

- Português brasileiro, terminologia financeira original em inglês quando usual; traduza ou explique na primeira ocorrência.
- Seção típica: motivação local → explicação → exemplo → conclusão. Parágrafos claros com subtítulos quando necessário, tabelas para comparações, fórmulas separadas do texto quando longas.
- Callouts em Markdown convencional, com rótulo reconhecido pelo Design System:

```markdown
> **Intuição** — [Explicação realmente simples.]
>
> [Parágrafo complementar, se necessário.]
```

Rótulos aceitos nessa versão: Intuição, Definição, Mathematical Insight, Real-World Application, Quant Perspective, Common Pitfall e Key Takeaway. O texto entre colchetes acima é somente ilustração; não deve aparecer em aula final.

- Fórmulas em LaTeX (`$...$` inline, `$$...$$` bloco); todo símbolo definido no texto. Em soluções passo a passo, mostre fórmula, substituição, resultado, unidade e interpretação.
- Use Markdown padrão (UTF-8, headings, listas, tabelas, links, blockquotes e fenced code). Códigos de programação vão em fences normais como `python`.
- O Markdown final não contém placeholders, instruções soltas de geração, seções vazias, metacomentários destinados ao leitor ou dependências ocultas. Comentários HTML `<!-- AUTHOR: ... -->` são somente de autoria e jamais são visíveis no HTML.

## 4. Contrato do arquivo-fonte

### 4.1 Metadados YAML no início do Markdown

Campos obrigatórios: `schema_version`, `course`, `language`, `week`, `week_title`, `lesson_number`, `lesson_id`, `title`, `version`, `status`, `prerequisites`, `learning_objectives`, `estimated_minutes`. Opcionais: `guiding_question`, `subtitle`, `next_lesson_id`, `tags`.

Exemplo ilustrativo de front matter válido:

```yaml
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
  - "Explicar a formação de preços em um modelo de oferta e demanda."
  - "Distinguir deslocamento de uma curva de movimento ao longo dela."
  - "Identificar o equilíbrio e interpretar mudanças de cenário."
estimated_minutes:
  guided_study: 60
  independent_reading: 60
  labs_and_exercises: 90
  review_or_mentoring: 30
next_lesson_id: "aqf-w01-l02"
tags: ["microeconomia", "formação de preços"]
---
```

- `week`: inteiro 1–4; `lesson_number`: inteiro 1–20. A semana é `floor((lesson_number - 1)/5) + 1`.
- `lesson_id`: padrão `aqf-wNN-lNN` (semana e número global em dois dígitos); imutável na revisão. `prerequisites` lista IDs anteriores, ou vazia.
- `version`: SemVer. `status`: `draft` (em autoria), `reviewed` (conteúdo revisado), `released` (conteúdo aprovado + HTML validado). Não promover automaticamente sem verificação.
- Tempo em minutos, quatro inteiros não negativos. A estimativa não precisa ser 240 minutos; some e mostre a totalização de forma consistente. Dados do hero devem partir dos metadados, sem inventar duração.
- Objetivos são resultados observáveis com verbos (explicar, calcular, comparar, implementar etc.). Se repetidos na seção de objetivos em prosa, devem ser idênticos ou elaborar o mesmo sentido. O HTML pode exibir a lista uma só vez, sem perder conteúdo.
- Front matter não aparece como código na apresentação. Título H1 e metadata devem coincidir.

### 4.2 Dois tipos de fences estruturados

O Markdown contém blocos YAML com marcador no início da fence:

- `aqf-widget`: especifica uma visualização, modelo, simulador ou componente.
- `aqf-quiz`: especifica uma avaliação objetiva ou aberta com feedback/resolução.

O agente deve interpretar e substituir o bloco por seu componente exatamente no ponto da leitura. **Não exiba a especificação como código ao leitor.** Qualquer fence normal (Python, SQL, JSON ou YAML usado como conteúdo) continua visível. A ordem de leitura, explicações, exemplos adjacentes e hipóteses são preservados.

Os blocos usam YAML sem tags customizadas ou código arbitrário. Números em decimal com ponto. IDs internos são únicos por aula e em kebab-case (`[a-z][a-z0-9-]*`); ids de pergunta também únicos dentro do quiz. Fórmulas são strings declarativas; não usar `eval`, Function, execução de código não confiável ou expressão dinâmica não validada. Implementar cálculos em funções puras explícitas ou AST validada. Qualquer comportamento aleatório deve ter seed e método especificados, com condição de reprodução.

## 5. Schema de widget v1.0

### 5.1 Campos

A tabela é normativa. Para tipos estáticos, use listas vazias para controles, variáveis e resultados que não se aplicam. Um simulador não pode se declarar estático para omitir regras numéricas.

| Campo | Obrigatoriedade | Significado |
|---|---|---|
| `schema_version` | Sim | String "1.0". |
| `id` | Sim | ID único. HTML prefixa pelo ID da aula. |
| `type` | Sim | Tipo do catálogo abaixo. |
| `title` | Sim | Título pedagógico exibido. |
| `learning_objective` | Sim | Uma habilidade específica. |
| `instruction` | Sim | O que observar, ajustar ou executar; texto visível. |
| `data` | Sim | `kind: hypothetical/public/none`, valores fixos/series quando necessários, fonte/data se públicos. |
| `assumptions` | Sim | Lista de hipóteses/limitações, exibida junto ao widget; vazia apenas quando não aplicável. |
| `inputs` | Sim | Lista de controles; cada um com id/símbolo, label, type, unit, default; domínio conforme tipo. |
| `model` | Sim | `definitions` (variáveis com símbolo/unidade) e `expressions` (lista ordenada de cálculos/algoritmos). Estáticos podem usar listas vazias. |
| `visualization` | Sim | Descrição completa da representação, eixos/unidades, séries ou nós/arestas conforme tipo; `kind: none` se não aplicável. |
| `outputs` | Sim | Lista de resultados com id, label, variável, unidade, precisão e destaque quando cabível. |
| `behavior` | Sim | Eventos, atualização, reset, estado inválido, persistência e condições especiais. |
| `experiments` | C | Desafios curtos com ação e questão para reflexão, próximos ao widget. |
| `fallback` | Sim | Texto completo ou dados/estado de referência para renderizar sem JS e na impressão; descrição acessível. |
| `validation` | Sim | Casos numéricos/estruturais, eventos e invariantes que serão testados. |

Tipos v1.0: `interactive-chart`, `financial-simulator`, `conceptual-diagram`, `scenario-analysis`, `quant-implementation` e `progress-checklist`. Gráficos estáticos podem usar `interactive-chart` sem inputs; diagramas detalham geometria lógica/nós, arestas, critérios de layout e descrição do significado.

**Inputs:** `slider` ou `number` exigem `min`, `max`, `step` e valor default dentro do domínio; quando o parâmetro não tem limite econômico, use limites educacionais com explicação, não "infinito". `select`/ `toggle` exigem opções id/label e default válido; `checkbox` usa default booleano. Campo livre precisa regra de validação. As unidades representam o valor digitado (%, bps, dias etc.); definir transformação para taxa decimal explicitamente.

**Model:** cada entrada tem símbolo correspondente em `definitions` ou seu id é o símbolo; variáveis auxiliares e saídas identificadas em `definitions`; ordem e unidades claras. Um algoritmo pode ser pseudocódigo declarativo com passos e invariantes; não entregar a lógica incompleta para o implementador.

**Outputs:** `variable` aponta para resultado definido no modelo; `decimals` é precisão de exibição, não arredondamento intermediário. Informar `unit` (por exemplo `USD`, `bps`, `%`, `unidade` ou `dimensionless`); usar sinal e moeda conforme conteúdo.

**Validation:** testes numéricos usam entradas e resultados brutos, `tolerance` explícita (absoluta ou relativa). Casos típicos: default, cenário alternativo, limites e inválidos pertinentes, além de invariantes. Interações: mudança de cada controle altera os resultados corretos; reset volta ao default; estado inválido mostra diagnóstico; nenhum NaN/Infinity; controles funcionam por teclado/touch. Diagramas estáticos incluem critérios de relações e rotulagem. Se não houver cálculo, casos numéricos podem estar vazios, com verificações estruturais descritivas.

### 5.2 Exemplo completo (referência de sintaxe, não uma aula)

Exemplo fictício de oferta e demanda. As curvas são preços de reserva agregados num mercado simplificado: P_d = 80 + d − 0,6Q e P_s = 25 − s + 0,5Q. Um deslocamento positivo da oferta reduz o preço de oferta para a mesma quantidade. A igualdade define o equilíbrio. No baseline Q = 50 e P = 50. Os valores são unidades hipotéticas, não dados de ativos reais.

```aqf-widget
schema_version: "1.0"
id: supply-demand-equilibrium
type: interactive-chart
title: "Formação do preço de equilíbrio"
learning_objective: "Interpretar os efeitos de deslocamentos das curvas."
instruction: "Aumente primeiro a demanda, depois restaure e aumente a oferta. Compare o preço e a quantidade de equilíbrio."
data:
  kind: hypothetical
  description: "Curvas lineares sintéticas, sem ativo de referência."
assumptions:
  - "Mercado competitivo simplificado."
  - "Curvas lineares válidas apenas no domínio educacional."
  - "Todas as demais condições permanecem constantes."
inputs:
  - id: d
    label: "Deslocamento da demanda"
    type: slider
    unit: "unidade monetária por unidade"
    min: -20
    max: 20
    step: 1
    default: 0
  - id: s
    label: "Deslocamento da oferta"
    type: slider
    unit: "unidade monetária por unidade"
    min: -20
    max: 20
    step: 1
    default: 0
model:
  definitions:
    - {symbol: Q, unit: "unidade", meaning: "quantidade no eixo"}
    - {symbol: d, unit: "unidade monetária por unidade", meaning: "deslocamento da demanda"}
    - {symbol: s, unit: "unidade monetária por unidade", meaning: "deslocamento da oferta"}
    - {symbol: Pd, unit: "unidade monetária por unidade", meaning: "preço da demanda na quantidade Q"}
    - {symbol: Ps, unit: "unidade monetária por unidade", meaning: "preço da oferta na quantidade Q"}
    - {symbol: Qeq, unit: "unidade", meaning: "quantidade de equilíbrio"}
    - {symbol: Peq, unit: "unidade monetária por unidade", meaning: "preço de equilíbrio"}
  expressions:
    - {target: Pd, formula: "80 + d - 0.6 * Q"}
    - {target: Ps, formula: "25 - s + 0.5 * Q"}
    - {target: Qeq, formula: "(55 + d + s) / 1.1"}
    - {target: Peq, formula: "80 + d - 0.6 * Qeq"}
visualization:
  kind: cartesian
  x_axis: {label: "Quantidade", unit: "unidade", domain: [0, 100], scale: linear}
  y_axis: {label: "Preço", unit: "unidade monetária por unidade", domain: [0, 100], scale: linear}
  series:
    - {variable: Pd, label: "Demanda", color_token: blue, line: solid}
    - {variable: Ps, label: "Oferta", color_token: green, line: solid}
    - {formula: "80 - 0.6 * Q", label: "Demanda original", color_token: blue, line: dashed}
    - {formula: "25 + 0.5 * Q", label: "Oferta original", color_token: green, line: dashed}
  highlights:
    - {x: Qeq, y: Peq, label: "Equilíbrio", color_token: gold, guides_to_axes: true}
outputs:
  - {id: quantity, variable: Qeq, label: "Quantidade de equilíbrio", unit: "unidade", decimals: 2}
  - {id: price, variable: Peq, label: "Preço de equilíbrio", unit: "unidade monetária por unidade", decimals: 2}
behavior:
  update: "Recalcular as curvas e o equilíbrio a cada alteração de slider."
  reset: true
  invalid_input: "Impedir fora do domínio; não exibir resultados inválidos."
  persistence: false
experiments:
  - action: "Ajuste d para +10 e s para 0."
    question: "O preço e a quantidade mudam em que direção?"
    expected_insight: "Ambos aumentam em relação ao baseline."
  - action: "Ajuste d para 0 e s para +10."
    question: "Qual é a diferença em relação ao primeiro cenário?"
    expected_insight: "A quantidade aumenta e o preço diminui."
fallback:
  description: "Curvas de oferta crescente e demanda decrescente se cruzam em Q=50 e P=50 no baseline."
  default_inputs: {d: 0, s: 0}
  default_outputs: {Qeq: 50, Peq: 50}
  alternative_text: "No baseline, oferta e demanda têm o mesmo preço à quantidade 50. Aumentar a demanda eleva preço e quantidade; aumentar a oferta eleva quantidade e reduz preço."
validation:
  numerical_cases:
    - {name: baseline, inputs: {d: 0, s: 0}, expected: {Qeq: 50, Peq: 50}, tolerance: 0.000001}
    - {name: higher_demand, inputs: {d: 10, s: 0}, expected: {Qeq: 59.0909090909, Peq: 54.5454545455}, tolerance: 0.000001}
    - {name: higher_supply, inputs: {d: 0, s: 10}, expected: {Qeq: 59.0909090909, Peq: 44.5454545455}, tolerance: 0.000001}
    - {name: lower_both, inputs: {d: -20, s: -20}, expected: {Qeq: 13.6363636364, Peq: 51.8181818182}, tolerance: 0.000001}
  invariants:
    - "No ponto Qeq, os preços Pd e Ps são iguais a Peq."
    - "Qeq permanece positivo no domínio informado."
  interactions:
    - "Os dois sliders atualizam as séries, o marcador e os resultados sem recarregar; os domínios fixos dos eixos permanecem inalterados."
    - "Restaurar retorna d=s=0 e Qeq=Peq=50."
    - "Nenhum valor ou curva sai do domínio gráfico definido."
```

Para uso no Markdown de uma aula real, o bloco deve ser antecedido pela explicação em prosa e seguido, quando útil, por uma interpretação ou exemplo resolvido. O schema não substitui a aula.

## 6. Schema de quiz v1.0

`aqf-quiz` contém grupo de questões com correção determinística.

| Campo | Requisito |
|---|---|
| `schema_version`, `id`, `title`, `intro` | Obrigatórios. Mesmo padrão de id. Texto pedagógico. |
| `questions` | Lista não vazia; cada questão tem id, type, prompt e learning_objective. |
| `options` | Obrigatório para `single-choice` e `multiple-choice`; opções com ids e labels únicos. |
| `answer` | `correct_ids` para questões objetivas, `expected_value` + `unit` + `tolerance` para `numeric`, `model_answer` + `rubric` para `open`. Todas têm `explanation`. |
| `feedback` | `correct` e `incorrect` para respostas objetivas ou feedback da rubrica para abertas; opcional feedback por alternativa. Feedback errado indica como raciocinar, sem humilhar. |
| `behavior` | Política de submissão `immediate` / `explicit`, `retry`, `show_score`, `persistence`. Se houver pontuação, definir denominador e regra de tentativas. |
| `validation` | Verificações de respostas certas/erradas/não respondidas, formato, tolerância e estado de reinício. |

Tipos: `single-choice`, `multiple-choice` (conjunto exato por padrão), `numeric` (tolerância absoluta por padrão; decimal local aceito com conversão inequívoca) e `open` (autoavaliação por rubrica; sem nota automática). A opção correta deve pertencer às opções. Respostas não devem ser alteradas pelo implementador.

```aqf-quiz
schema_version: "1.0"
id: equilibrium-check
title: "Knowledge Check: equilíbrio"
intro: "Escolha a alternativa; depois leia a explicação."
questions:
  - id: higher-demand
    type: single-choice
    learning_objective: "Interpretar um deslocamento da demanda."
    prompt: "Com oferta crescente fixa e demanda decrescente, o que ocorre se a curva de demanda se deslocar à direita?"
    options:
      - {id: a, label: "Preço aumenta e quantidade diminui."}
      - {id: b, label: "Preço e quantidade aumentam."}
      - {id: c, label: "Preço diminui e quantidade aumenta."}
    answer:
      correct_ids: [b]
      explanation: "A interseção se desloca ao longo da oferta crescente, aumentando preço e quantidade."
    feedback:
      correct: "Correto. Observe o novo equilíbrio ao longo da curva de oferta."
      incorrect: "Reveja a inclinação positiva da oferta e compare as duas interseções no simulador."
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "A alternativa b é aceita; a e c não são."
  - "Não mostrar a solução antes da primeira tentativa."
  - "Permitir nova tentativa e manter justificativa disponível."
```

No Markdown puro, o enunciado, alternativas e explicação estão dentro do bloco legível. Para avaliação sem spoilers, a renderização HTML separa perguntas do gabarito; texto de exercício fora do schema pode usar seção separada de resolução. Nunca criar respostas automáticas com rede ou modelo externo.

## 7. Exercícios, laboratório e visualização

- Cada laboratório deve ter uma questão orientadora, premissas, instrução de manipulação, expectativa verificável e reflexão. Não exigir que os valores do participante correspondam a uma conclusão pré-fixada fora das hipóteses.
- Exercícios práticos são textuais, além dos quizzes; inclua dados de entrada suficientes, critérios de conclusão, resposta-modelo ou resolução. Se houver atividade de programação, forneça interfaces, dados sintéticos ou arquivos incorporados, saídas esperadas, invariantes/testes e limitações. Evite dependência de conta/API para completar exercício; leitura de dados públicos é explicitamente opcional ou possui fallback local.
- Se um desenho ilustrar um detalhe específico, descreva precisamente os elementos visíveis, relação causal/fluxo e o que não deve aparecer. Não usar placeholder de foto irrelevante.
- Preserve a possibilidade de estudo sem JavaScript. O fallback deve incluir figura ou descrição com estado default/calculado e conclusões; resultados estáticos precisam coincidir com os calculados. Quizzes têm resposta em gabarito separado/recolhível. Referências bibliográficas podem ser links externos explícitos, mas sua leitura não é necessária para carregar ou usar a aula.

## 8. Prompt de implementação reutilizável

Use o texto abaixo na solicitação a um agente, anexando os três documentos globais (o template é referência) e o Markdown da aula. Anexe também o overview se disponível para comparar identidade visual.

```text
Você é o implementador do livro digital Applied Quantitative Finance.
Recebeu uma aula em Markdown, o Design System e a Lesson Specification.
Transforme a aula em um arquivo HTML autocontido de mesmo basename.

1. Faça preflight: confira metadados, ordem e conteúdo, unicidade de IDs,
   dependências, modelos, dados, hipóteses, respostas e testes.
2. Preserve integralmente o conteúdo pedagógico. Não resuma, não invente
   exemplos, números, respostas, URLs ou detalhes institucionais.
   Identifique conflitos no conteúdo antes de implementar.
3. Siga o Design System, com layout editorial responsivo e navegação real.
   Renderize Markdown, tabelas e matemática. Converta cada fence
   aqf-widget/aqf-quiz no componente correspondente exatamente no local,
   usando estado independente, cálculos determinísticos e fallback estático.
   Não exiba as especificações técnicas ao aluno.
4. Entregue HTML único e offline, com código e ativos incorporados,
   sem rede, telemetria ou credenciais. Sem ações decorativas.
5. Execute testes de cada comportamento e caso numérico, verifique
   links, console, renderização desktop/mobile, teclado, offline e
   impressão. Corrija defeitos; compare HTML contra o Markdown.
6. Retorne o HTML e informe testes executados, seus resultados e qualquer
   validação que não foi possível. Se um requisito estiver bloqueado,
   não simule cumprimento; preserve fallback e explique o bloqueio.

Não altere o Markdown canônico sem aprovação. Não declare a aula liberada
sem validação. Mantenha toda a experiência independente de instituições.
```

## 9. QA: definição de pronto

### A. Conteúdo (autoria/revisão)
- [ ] Título, número, semana e pré-requisitos correspondem à ementa.
- [ ] Objetivos observáveis, progressão didática e aplicação quant.
- [ ] Todos os símbolos, unidades, convenções, pressupostos e limitações definidos.
- [ ] Valores e exemplos recalculados independentemente; fontes verificadas quando necessárias; hipóteses claramente identificadas.
- [ ] Exemplos, testes, soluções e questões coerentes; nenhum placeholder não resolvido.
- [ ] Markdown completo, parseável e com IDs únicos.
- [ ] Especificações visuais suficientes; ausência de fatos, nomes ou dados privados.

### B. Implementação (agente)
- [ ] HTML sem dependência remota; abrir com rede desabilitada, inclusive via file://.
- [ ] O HTML contém todo o conteúdo aprovado (objetivos, conceitos, fórmulas, exemplos, hipóteses, fontes, exercícios e soluções) e todos os componentes previstos. Pode apresentar soluções de forma recolhível, mas nenhuma omissão.
- [ ] Blocos YAML estruturados não aparecem para o estudante; IDs, sumário e links funcionam.
- [ ] Testes numéricos de todos os widgets dentro da tolerância; todos os controles e reset funcionam; invalid inputs não geram resultados incoerentes.
- [ ] Quizzes: corretas, incorretas, não respondidas, tentativas, tolerâncias e feedback conforme schema; estado isolado.
- [ ] Sem erros de runtime/console; dados e unidades consistentes entre gráfico, texto, tabela e métricas.
- [ ] Acessibilidade: teclado, foco, labels, alternativa textual, contraste; redimensionamento, zoom e mobile.
- [ ] Inspeção visual em navegador real, em viewport estreito e largo; nenhuma sobreposição, texto cortado, ilegível, eixo sem unidade ou rolagem horizontal global.
- [ ] Impressão com conteúdo e resultados estáticos; no-JS utilizável; reset e copiar executam ação real quando presentes.
- [ ] Não há telemetria, rede inesperada, dados pessoais ou referências internas.

### C. Registro de validação (na entrega)
Informe, de forma sucinta e verdadeira:
- arquivo e versão de fonte e saída;
- critérios testados e evidência (por exemplo, quantidade de widgets/testes numéricos aprovados);
- eventuais restrições (ex.: o ambiente não dispõe de navegador para inspeção visual); não confundir teste de lógica em runtime simulado com teste real de UI;
- itens pendentes e impacto na liberação.

## 10. Organização e evolução

Estrutura de referência (pasta lógica do curso; não necessita de dependência de paths relativos para abrir o HTML):

```text
Applied_Quantitative_Finance/
  applied_quantitative_finance.html
  01_Design_System.md
  02_Lesson_Specification.md
  03_Lesson_Template.md
  Week_01_Market_Foundations/
    01_Supply_and_Demand.md
    01_Supply_and_Demand.html
    ... demais aulas conforme mapa
  Week_02_Financial_Instruments/
  Week_03_Banking_and_Treasury/
  Week_04_Digital_Assets/
```

Ao iniciar uma aula: copiar template, definir objetivos, produzir Markdown integral e revisá-lo; depois gerar HTML e QA. Nunca gerar HTML definitivo de um esqueleto. Baseline v1.0 será validada com a Aula 01. Mudanças que afetam o schema devem ser versionadas e as aulas afetadas migradas ou mantidas em versão anterior compatível.

Este documento não inicia o conteúdo da Aula 01. Os exemplos são apenas instâncias para testar o contrato.
