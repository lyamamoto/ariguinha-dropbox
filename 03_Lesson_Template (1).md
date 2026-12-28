---
schema_version: "1.0"
course: "Applied Quantitative Finance"
language: "pt-BR"
week: 1
week_title: "[[TÍTULO DA SEMANA CONFORME A EMENTA]]"
lesson_number: 1
lesson_id: "aqf-w01-l01"
title: "[[TÍTULO DA AULA CONFORME A EMENTA]]"
version: "0.1.0"
status: "draft"
guiding_question: "[[PERGUNTA NORTEADORA]]"
prerequisites: []
learning_objectives:
  - "[[OBJETIVO OBSERVÁVEL 1]]"
  - "[[OBJETIVO OBSERVÁVEL 2]]"
  - "[[OBJETIVO OBSERVÁVEL 3]]"
estimated_minutes:
  guided_study: 45
  independent_reading: 90
  labs_and_exercises: 45
  review_or_mentoring: 60
tags: []
---
 
<!--
AUTHOR: AQF Lesson Template v2.0.0 (schema técnico 1.0).
Copiar para NN_Nome_da_Aula.md; consultar Specification v2.0 e Design System v1.1.
A ementa original de 20 aulas é fixa. O objetivo é ensinar mercado a quem
já domina matemática e computação, não ensinar matemática a quem é de mercado.
Substituir TODOS os marcadores [[...]]. Ajustar título, semana, ID, objetivos,
pré-requisitos, tempo e next_lesson_id conforme o mapa; os tempos são ilustrativos.
Os oito blocos pedagógicos abaixo são essenciais, mas seus títulos e agrupamentos
podem variar. Recursos opcionais entram junto do conceito e só ficam se úteis.
Não copiar os exemplos de schema como texto de aula. Não criar lacunas.
Dados fictícios identificados, BRL usual; USD e outras moedas se pertinentes.
Não trazer à aula conceitos de momentos posteriores sem necessidade.
Meta indicativa para aula inicial: 2.500–3.500 palavras para o leitor,
8–10 H2, 3–4 visuais quando úteis, 5–8 questões. Não preencher quotas.
Ocultar este comentário e demais instruções técnicas do HTML.
-->

# [[TÍTULO DA AULA — IGUAL AO FRONT MATTER]]

## 1. Motivação

[[ABERTURA CURTA, UM PROBLEMA OU PARADOXO CONCRETO. Por que importa ao profissional de mercado? Não duplicar um subtítulo do hero.]]

## 2. Objetivos de aprendizagem

- [[OBJETIVO OBSERVÁVEL 1]]
- [[OBJETIVO OBSERVÁVEL 2]]
- [[OBJETIVO OBSERVÁVEL 3]]

<!-- AUTHOR: 3–5 em geral. Coerentes com o front matter; exibir uma só vez no HTML. -->
**Pré-requisitos:** [[Somente os de mercado específicos; não listar novamente matemática/programação já presumidas.]]

## 3. [[NOME DO PRIMEIRO MECANISMO]]

[[EXPLICAÇÃO EM LINGUAGEM NATURAL: agentes, motivações, restrições, o que acontece e por quê. Introduza o termo de mercado na primeira ocorrência. Um exemplo cotidiano ou financeiro concreto, com moeda/quantidade, se ajudar.]]

<!-- AUTHOR: Se uma equação, exemplo resolvido ou callout ajudar, inclua aqui.
Explique símbolos, unidades, convenções, resultado e significado econômico;
não reensine aritmética nem repita a demonstração em outro capítulo. -->

## 4. [[NOME DO SEGUNDO MECANISMO OU RELAÇÃO]]

[[DESENVOLVA A RELAÇÃO ENTRE OS CONCEITOS. Que condições permanecem fixas? Mostre como a mudança de uma entrada altera o resultado. Agrupe conceitos intimamente relacionados; use H3 somente quando preciso.]]

<!-- AUTHOR: Exemplo de bloco opcional de widget (esqueleto, não funcional).
Substituir todos os valores, inclusive os ilustrativos, ou remover o bloco.
Mover para o ponto onde a interação melhor demonstra o conceito. Não abrir
capítulo separado apenas para alojar widgets. Usar o exemplo completo da
Specification para os detalhes do schema. Texto visível curto; lógica e testes
podem ser detalhados, ficam ocultos. -->
```aqf-widget
schema_version: "1.0"
id: "example-widget-replace"
type: interactive-chart
title: "[[TÍTULO EXIBIDO]]"
learning_objective: "[[OBJETIVO PEDAGÓGICO OBSERVÁVEL]]"
instruction: "[[O QUE MANIPULAR, COMPARAR E OBSERVAR]]"
data:
  kind: hypothetical
  description: "[[DESCRIÇÃO DOS DADOS E CENÁRIO; INCLUIR FIXOS/SÉRIES/FONTE SE NECESSÁRIO]]"
assumptions:
  - "[[HIPÓTESE 1]]"
  - "[[HIPÓTESE 2 OU LIMITAÇÃO]]"
inputs:
  - id: x
    label: "[[RÓTULO DO CONTROLE]]"
    type: slider
    unit: "[[UNIDADE]]"
    min: 0
    max: 10
    step: 1
    default: 5
model:
  definitions:
    - {symbol: x, unit: "[[UNIDADE DE x]]", meaning: "[[SIGNIFICADO DE x]]"}
    - {symbol: y, unit: "[[UNIDADE DE y]]", meaning: "[[SIGNIFICADO DO RESULTADO]]"}
  expressions:
    - {target: y, formula: "[[FÓRMULA OU ALGORITMO VERIFICÁVEL]]"}
visualization:
  kind: cartesian
  x_axis: {label: "[[RÓTULO DO EIXO X]]", unit: "[[UNIDADE]]", domain: [0, 10], scale: linear}
  y_axis: {label: "[[RÓTULO DO EIXO Y]]", unit: "[[UNIDADE]]", domain: [0, 10], scale: linear}
  series:
    - {variable: y, label: "[[NOME DA SÉRIE]]", color_token: blue, line: solid}
  highlights: []
outputs:
  - {id: result, variable: y, label: "[[RÓTULO DO RESULTADO]]", unit: "[[UNIDADE]]", decimals: 2}
behavior:
  update: "[[COMO E QUANDO ATUALIZAR ESTADO, GRÁFICO E RESULTADO]]"
  reset: true
  invalid_input: "[[REGRA PARA ENTRADAS INVÁLIDAS]]"
  persistence: false
experiments:
  - action: "[[AJUSTE DE PARÂMETROS]]"
    question: "[[QUESTÃO DE EXPLORAÇÃO]]"
    expected_insight: "[[INTERPRETAÇÃO ESPERADA SOB AS PREMISSAS]]"
fallback:
  description: "[[DESCREVER ESTADO PADRÃO, RELAÇÃO OBSERVÁVEL E HIPÓTESES]]"
  default_inputs: {x: 5}
  default_outputs: {y: "[[NÚMERO CALCULADO]]"}
  alternative_text: "[[DESCRIÇÃO ACESSÍVEL E RESULTADOS ESSENCIAIS]]"
validation:
  numerical_cases:
    - {name: baseline, inputs: {x: 5}, expected: {y: "[[VALOR BRUTO CORRETO]]"}, tolerance: 0.000001}
    - {name: alternative, inputs: {x: 10}, expected: {y: "[[VALOR BRUTO CORRETO]]"}, tolerance: 0.000001}
  invariants:
    - "[[RELAÇÃO MATEMÁTICA OU FINANCEIRA QUE DEVE PERMANECER VERDADEIRA]]"
  interactions:
    - "[[EFEITO OBSERVÁVEL DA MUDANÇA DE CONTROLE]]"
    - "Restaurar retorna ao estado inicial."
```

[[INTERPRETAÇÃO DO QUE SE OBSERVA. Evitar duplicar a instrução, o resultado ou o fallback do próprio widget.]]

## 5. [[APLICAÇÃO CONCRETA EM MERCADO]]

[[CASO IDENTIFICADO COMO HIPOTÉTICO OU PÚBLICO COM FONTE. Desenvolver o processo de forma sequencial e visual quando útil: quem faz o quê, por que, o que observamos e o que podemos concluir.]]

<!-- AUTHOR: Este bloco pode ser absorvido pelo desenvolvimento conceitual.
Adicionar outras H2/H3 se o conteúdo exigir. Quant Perspective, exemplo
resolvido, estudo de caso, código ou exercício independente são opcionais.
Quando necessários, ligar ao problema econômico, fornecer entradas, saídas,
premissas, testes e respostas; evitar atividades que repetem o quiz/lab. -->

## 6. Armadilhas conceituais

| Confusão frequente | Como raciocinar corretamente |
|---|---|
| [[ERRO RELEVANTE]] | [[CORREÇÃO E MOTIVO]] |
| [[ERRO RELEVANTE]] | [[CORREÇÃO E MOTIVO]] |

## 7. Knowledge Check

<!-- AUTHOR: Questões proporcionais aos objetivos, com situações novas,
não apenas repetição de definições. Esqueleto de quiz abaixo. Usar tipos
single-choice, multiple-choice, numeric ou open conforme Specification.
Questões abertas têm rubrica, não nota automática. Gabarito visível após
tentativa, disponível sem JS em separado; não repetir o quiz em prosa. -->

```aqf-quiz
schema_version: "1.0"
id: lesson-knowledge-check
title: "Knowledge Check"
intro: "[[INSTRUÇÃO DO QUIZ]]"
questions:
  - id: question-01
    type: single-choice
    learning_objective: "[[OBJETIVO AVALIADO]]"
    prompt: "[[PERGUNTA CLARA E AUTOSSUFICIENTE]]"
    options:
      - {id: a, label: "[[ALTERNATIVA A]]"}
      - {id: b, label: "[[ALTERNATIVA B]]"}
      - {id: c, label: "[[ALTERNATIVA C]]"}
      - {id: d, label: "[[ALTERNATIVA D]]"}
    answer:
      correct_ids: [b]
      explanation: "[[JUSTIFICATIVA COMPLETA DA ALTERNATIVA CORRETA E DISTINÇÃO DAS INCORRETAS]]"
    feedback:
      correct: "[[FEEDBACK POSITIVO COM EXPLICAÇÃO CONCEITUAL]]"
      incorrect: "[[ORIENTAÇÃO PARA REVER O RACIOCÍNIO SEM HUMILHAR OU APENAS DIZER ERRADO]]"
behavior:
  submission: explicit
  retry: true
  show_score: false
  persistence: false
validation:
  - "[[IDENTIFICAR RESPOSTAS CORRETAS E INCORRETAS]]"
  - "Não exibir solução antes da tentativa."
  - "Permitir nova tentativa; manter a explicação acessível."
```

## 8. Key Takeaways

- [[IDEIA ESSENCIAL 1]]
- [[IDEIA ESSENCIAL 2]]
- [[IDEIA ESSENCIAL 3]]

**Próxima aula:** [[PONTE BREVE E SE PERTINENTE; SEM ANTECIPAR O CONTEÚDO.]]

## 9. Referências

- [[FONTE EFETIVAMENTE USADA, autor/instituição, título, seção ou edição, link verificado; indicar relevância.]]

<!-- AUTHOR: Adicionar leitura complementar somente se valer o tempo do aluno. -->

<!--
AUTHOR: Checklist pré-entrega.
[ ] Ementa, ID, título, objetivos e pré-requisitos preservados.
[ ] Cada conceito indispensável tem uma explicação compreensível.
[ ] Excluídos filler, teoria repetida, antecipações, atividades redundantes.
[ ] Exemplos concretos, hipóteses essenciais e unidades consistentes.
[ ] Widgets escolhidos pelo ganho didático; schema 1.0 completo,
    IDs exclusivos, fallback, cálculos, invariantes e testes verificados.
[ ] Questões e gabaritos coerentes, soluções separadas; referências verificadas.
[ ] Sem placeholders, dados internos ou dependências externas obrigatórias.
[ ] Markdown em draft para revisão; HTML apenas após aprovação e QA.
-->
