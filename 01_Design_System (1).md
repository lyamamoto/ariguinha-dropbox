---
document: "AQF Design System"
version: "1.1.0"
status: "baseline"
language: "pt-BR"
course: "Applied Quantitative Finance"
companion_documents:
  - "02_Lesson_Specification.md"
  - "03_Lesson_Template.md"
---

# Applied Quantitative Finance — Design System v1.1

> Padrão visual e de interação para transformar as aulas em um livro digital educacional autocontido, legível e consistente.

Este documento estabelece o **como apresentar**. O conteúdo, os modelos financeiros, as equações, as respostas e os comportamentos específicos vêm do Markdown da aula e da Lesson Specification. Não substitua conteúdo pedagógico por decoração, nem introduza precisão aparente que o modelo não oferece.

A identidade parte do HTML de visão geral *Applied Quantitative Finance*: fundo claro, cabeçalho azul-petróleo, tipografia sem serifa, navegação lateral, cartões de exercícios e visualizações vetoriais. A trilha é independente, não vinculada a uma empresa, instituição ou programa corporativo.

## 1. Princípios de design

1. **Compreensão antes da estética.** Um gráfico, exemplo ou diagrama deve esclarecer uma relação específica. Evite visuais apenas decorativos.
2. **Progressão natural.** Organize a aula como uma leitura contínua: motivação → intuição → mecanismo → aplicação → consolidação. Fórmulas, exemplos e experimentos entram no ponto relevante, sem etapas visuais artificiais.
3. **Simplicidade sem perda de rigor.** Defina os termos, mantenha as hipóteses e as unidades visíveis e explique o significado econômico das fórmulas.
4. **Uma interação, um objetivo central.** Cada widget tem uma questão que a pessoa poderá investigar. Controles devem alterar os resultados de modo observável.
5. **Consistência funcional.** Elementos com funções iguais têm aparência e comportamento iguais. Reutilize componentes; não reinvente a interface a cada aula.
6. **Leitura independente.** O texto deve ser suficientemente completo mesmo se as interações estiverem indisponíveis.
7. **Neutralidade.** Referências a instituições, produtos e mercados são genéricas ou públicas. Exemplos e topologias experimentais são explicitamente hipotéticos.

## 2. Identidade visual

### 2.1 Paleta e tokens

A paleta preserva os tokens do HTML de visão geral. As variantes auxiliares abaixo tornam estados semânticos e foco de teclado mais claros; estas são decisões do sistema v1.0, não descrições de uma marca externa.

| Token CSS | Hex | Uso |
|---|---|---|
| `--ink` | `#162838` | Texto principal |
| `--muted` | `#526878` | Notas, legendas e texto secundário |
| `--navy` | `#102B40` | Barra superior e início do hero |
| `--navy-end` | `#1C4C65` | Final do degradê do hero |
| `--accent` | `#1B628B` | Links, foco, seleção e valores em destaque |
| `--blue` | `#3979AE` | Mercado, séries primárias, demanda e exemplos |
| `--green` | `#21805E` | Engenharia, ofertas de compra quando aplicável, séries secundárias |
| `--gold` | `#B37A24` | Matemática no Venn, equilíbrio e alertas |
| `--purple` | `#7767AB` | Formalização matemática, insights e integração |
| `--slate` | `#65768C` | Referências e elementos neutros |
| `--positive` | `#17714F` | Resultado positivo e acerto |
| `--negative` | `#A22A38` | Resultado negativo, erro, ofertas de venda quando aplicável |
| `--line` | `#D9E2E7` | Bordas e divisórias |
| `--soft` | `#F2F6F8` | Métricas, exemplos, painéis secundários |
| `--bg` | `#F7F9FB` | Fundo geral |
| `--white` | `#FFFFFF` | Conteúdo, cartões e tabelas |

- O esquema padrão é claro. Hero escuro, com contraste suficiente; texto branco e subtítulo azul-claro.
- Em gráfico de oferta e demanda, use azul para demanda e verde para oferta; marcador dourado para equilíbrio. Em gráfico de P&L, use sinal e rótulo além de verde/vermelho. Não atribua automaticamente uma cor fixa a todo ativo ou instrumento.
- No Venn de competências, mantenha mercado azul, software verde e matemática dourado. Roxo é usado em caixas de insight e interseções quando útil.
- Não dependa exclusivamente da cor para transmitir significado: use rótulo, forma, padrão de linha, ícone semântico e/ou sinal. Use cores escuras de texto para legendas; cores de série podem funcionar como linhas e símbolos.
- Contraste mínimo pretendido: WCAG AA (4,5:1 para texto normal, 3:1 para texto grande e controles/elementos gráficos necessários). Verifique de fato no HTML gerado, ajustando contraste dos tokens de destaque quando necessário.
- Nenhum logo, fotografia institucional, marca ou referência de infraestrutura privada.

Exemplo de tokens iniciais (adaptar apenas o que for necessário para acessibilidade):

```css
:root {
  --ink:#162838; --muted:#526878; --navy:#102b40;
  --navy-end:#1c4c65; --accent:#1b628b;
  --blue:#3979ae; --green:#21805e; --gold:#b37a24;
  --purple:#7767ab; --slate:#65768c;
  --positive:#17714f; --negative:#a22a38;
  --line:#d9e2e7; --soft:#f2f6f8; --bg:#f7f9fb; --white:#fff;
  --radius-card:12px; --radius-control:7px;
  --space-1:4px; --space-2:8px; --space-3:12px;
  --space-4:16px; --space-6:24px; --space-8:32px; --space-12:48px;
}
```

### 2.2 Tipografia

Use uma pilha de fontes do sistema, sem requisições web: `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`. Código e números de tabelas de execução podem usar `ui-monospace, SFMono-Regular, Consolas, monospace`. Use algarismos tabulares para resultados dinâmicos.

| Elemento | Tamanho sugerido | Tratamento |
|---|---|---|
| Título do hero (H1) | `clamp(38px, 6vw, 64px)` | Peso 750–800; altura de linha 1,08 |
| Título de seção (H2) | `clamp(24px, 4vw, 34px)` | Peso 700; linha 1,25; separação clara |
| Subtítulo (H3) | `clamp(19px, 3vw, 25px)` | Peso 650–750; linha 1,3 |
| Título de componente (H4 ou equivalente) | 17–19 px | Peso 650–750 |
| Texto corrente | 16–17 px | Linha 1,6–1,7; largura confortável |
| Tabelas e controles | 14–15 px | Padding generoso, unidade junto ao número |
| Legendas e notas | 13–14 px | Evite informação essencial ilegível |
| Rótulos de gráficos | 12–14 px na visualização final | Dimensão responsiva; sem colisões |
| Métricas | 22–30 px | Número principal, unidade, rótulo e sinal |

Não use textos em caixa alta fora de marcas de navegação ou metadados concisos. Evite longos parágrafos em negrito. Empregue o negrito para termos definidos e conclusões importantes.

### 2.3 Layout geral

- Largura máxima do shell: aproximadamente 1280 px.
- Desktop: coluna lateral de cerca de 245 px, gap de 32–36 px e coluna principal até 940 px. Texto corrido pode ter largura de leitura menor, aproximadamente 65–80 caracteres por linha; gráficos, tabelas e componentes podem usar toda a coluna.
- Barra superior fixa/sticky: marca **QUANT / LEARNING**, identificação abreviada da aula e ação real de imprimir/PDF. Evite cabeçalho que oculte headings ao navegar; use scroll-padding adequado.
- Sumário lateral: links para as seções reais da aula, estado ativo opcional, foco de teclado e navegação acessível. Sem links fictícios para aulas ainda não geradas. Se houver navegação anterior/próxima, só inclua destinos verificados e compatíveis com o modo de entrega.
- Hero: degrade de azul-petróleo para azul profundo; identificação `WEEK 01 · LESSON 01`, título, questão norteadora (quando fornecida), tempo estimado e objetivos resumidos sem duplicar a seção de objetivos.
- Conteúdo contínuo, de cima a baixo, não uma sequência rígida de slides. Respeite os títulos reais da fonte; não adicione etapas ou divisórias apenas para preencher um padrão. Exiba os objetivos só uma vez. Seções longas são subdivididas em tópicos claros e visualmente escaneáveis.
- Mobile (aprox. abaixo de 850 px): uma coluna, índice compacto ou recolhível e cartões responsivos. Não esconda seções ou ações essenciais. Sem rolagem horizontal da página; tabelas/códigos excepcionalmente largos podem ter rolagem local, com indicação visível.
- Rodapé: "Applied Quantitative Finance · Material educacional independente", versão da aula quando informada e notas de fonte quando pertinentes.

### 2.4 Espaçamento e superfícies

- Grade de espaçamento de 4 px; use 12–16 px entre itens relacionados, 20–24 px de padding dos cartões, 32–48 px entre seções.
- Densidade visual: use prosa livre para explicações, um único componente por mecanismo quando possível e callouts seletivos. Evite cartões aninhados, badges redundantes e duplicação entre título de seção e título do widget. Não esconda explicações essenciais para reduzir altura; gabaritos e aprofundamentos opcionais podem usar detalhes recolhíveis.
- Cartão: fundo branco, borda de 1 px, raio de 12 px, sombra muito leve (opcional). Não envolva todo parágrafo em cartão.
- Callouts: fundo suave, faixa lateral de 4 px, raio de 6–8 px, ícone/rótulo, título e texto. Evite alertas visualmente agressivos para explicações comuns.
- Tabelas: linhas discretas, cabeçalhos com fundo `#E7EFF5`, linhas alternadas quando úteis, alinhamento numérico à direita. A unidade e base de cálculo devem estar no cabeçalho ou célula.
- Espaço após fórmulas, exemplos e figuras. O título nunca deve colidir com conteúdo, mesmo em viewport estreito.

## 3. Componentes pedagógicos

Os tipos implementáveis e as suas especificações estão na Lesson Specification. Esta seção define a apresentação.

### 3.1 Callouts

| Rótulo | Cor de acento | Conteúdo |
|---|---|---|
| **Intuição** | Dourado | Fenômeno explicado em linguagem natural antes da técnica. |
| **Definição** | Azul | Termo e significado; pode informar o termo em inglês. |
| **Mathematical Insight** | Roxo | Equação, variáveis, pressupostos, interpretação, consequência. |
| **Real-World Application** | Azul | Contexto típico de mercado, factual ou hipotético conforme indicado. |
| **Quant Perspective** | Verde | Tradução do problema econômico em dados, modelo e sistema. |
| **Common Pitfall** | Dourado | Confusão frequente, limitação ou risco. Use vermelho apenas para erro/estado que realmente o exija. |
| **Key Takeaway** | Azul/verde | Conclusão essencial, breve e acionável para o aprendizado. |

Renderize os rótulos dos blockquotes definidos no Markdown, sem depender de formatos proprietários. A apresentação não substitui o texto-fonte por um resumo.

### 3.2 Worked Example (exemplo resolvido)

Use um cartão ou subseção com contexto, dados iniciais (e unidades), etapas numeradas quando forem passos reais, cálculo e interpretação. Mostre o resultado junto das premissas; não esconda o exemplo inteiro atrás de uma interação. Se usar tabela, mantenha-a legível no mobile.

### 3.3 Interactive Chart

- Título que nomeia o fenômeno; questão ou instrução curta fornecida na aula.
- Eixos nomeados, unidade, escala e intervalos explícitos. Use escala linear por padrão; log apenas quando solicitado e explicado.
- Séries, legenda próxima ao gráfico, linha de referência tracejada e marcador de ponto de interesse quando especificados.
- Controles logo abaixo ou à direita em telas largas; no mobile, sempre na ordem de leitura. Atualize gráfico, métricas e valores rotulados a partir do mesmo estado.
- Use SVG responsivo quando adequado. Para gráficos densos, canvas é aceitável se existir alternativa textual acessível ou tabela.
- Não use animações de transição que atrasem a leitura. Não suavize séries discretas de modo a inventar dados. Não corte eixos para induzir conclusões equivocadas.

### 3.4 Financial Simulator

- Bloco de contexto e hipóteses; campos ou sliders com nome, unidade, valor atual, limites e botão Restaurar quando especificado.
- Resultado destacado; detalhamento de componentes (P&L, fees, funding, colateral etc.) conforme definido.
- Use o número de casas solicitado, com cálculo em precisão integral e arredondamento apenas de exibição, salvo regra de instrumento explicitamente diferente.
- Estado inválido: indique erro perto do campo, não calcule com valor silenciosamente substituído por zero. Evite NaN, Infinity e truncamentos enganosos.
- Deixe explícito se os dados são hipotéticos, se há custos omitidos e se a simulação depende de premissas idealizadas.

### 3.5 Conceptual Diagram

- Use SVG para relações, processos e topologias. O elemento explicativo central deve ser maior que seus rótulos; leia da esquerda para direita ou de cima para baixo.
- Arestas distinguem fluxo de comando, dados, dinheiro ou dependência (rótulo e/ou estilo). Use seta quando houver direção. Não misture direção com posição geográfica sem explicação.
- Use nós com texto, não apenas ícones. Labels devem ter contraste e espaço; não sobreponha texto a arestas, pontos ou áreas de gráfico.
- Diagramas de Venn são conceituais; não insinuam que áreas ou posições medem quantitativamente competências a menos que o conteúdo defina a métrica. Radar é complementar.
- Use uma descrição acessível da relação exibida. Nenhuma arquitetura fictícia pode ser apresentada como a topologia real de uma empresa.

### 3.6 Scenario Analysis / Comparison

Use comparação lado a lado no desktop e empilhada no mobile. Mesmas escalas, unidades, horizonte e baseline. Destaque a diferença ou métrica relevante; deixe visível o cenário selecionado. Se pressupostos divergirem, mostre-os explicitamente.

### 3.7 Quant Implementation

Bloco de código legível, com linguagem, propósito, entradas e saída esperada. Mostre a relação do algoritmo com o modelo econômico. Se um botão Copiar for incluído, deve copiar de fato e fornecer feedback de sucesso ou alternativa manual. Não exija internet, credenciais ou execução externa para compreender a aula. Código que executa no navegador deve estar limitado a simulações locais previamente especificadas.

### 3.8 Knowledge Check

- Pergunta direta; alternativas de escolha única como radio buttons, múltipla como checkboxes; rótulos e agrupamento acessíveis.
- Não sinalize a resposta correta antes de o usuário responder. Utilize confirmação explícita quando o formato exigir; mostre feedback explicativo e permita nova tentativa.
- A resposta e justificativa não devem depender de rede nem de IA. Correção determinística conforme Markdown.
- Questões abertas podem exibir resposta-modelo mediante ação do leitor; não atribua uma nota automática sem critério verificável.
- Se houver placar, explique claramente denominador e política de tentativas. Não trate campos não respondidos como erros antes de enviar.
- Em versão estática, disponibilize o gabarito separado ou em detalhes expansíveis; na impressão, inclua a resolução ao final da aula ou da seção, não ao lado da pergunta.

### 3.9 Checklist / Progress

Mostre apenas progresso pedagógico real: objetivos marcados pelo participante ou questões respondidas. Informar "x de y" e percentual. Não simular conclusão. Persistência local é opcional; deve ser restrita à aula e não armazenar dados pessoais. Ofereça limpar progresso se persistido; se houver falha de armazenamento, a aula continua utilizável.

## 4. Convenções de gráficos, números e matemática

- Use a notação definida pelo conteúdo. Prefira moedas e quantidades concretas: BRL para exemplos genéricos; outras moedas conforme contexto, ativos e contratos com unidades explícitas. Para exemplos em português: formato local `1.234,56`, código e entradas estruturadas com ponto decimal, `R$`, `US$`, `€` ou moeda explícita conforme o caso. Não misture moeda, unidade ou milhares/milhões implicitamente.
- Indique a taxa como % por período, bps ou taxa decimal, distinguindo 1 bps de 1%. Datas e periodicidade devem ser explícitas.
- Diferencie grandezas por unidade: notional, margem, capital, preço e quantidade não são substituíveis.
- No gráfico, unidades em eixos e legendas. Tabela equivalente quando exigida na especificação. Evite efeitos 3D, excesso de legendas e gradientes em séries.
- Formatos matemáticos padrão: LaTeX no Markdown (`$...$`, `$$...$$`). No HTML converter para MathML ou incluir um renderizador embarcado/licenciado; nunca depender de CDN. Preservar texto alternativo ou expressão legível; fórmulas longas devem quebrar ou rolar localmente, sem reduzir a fonte a tamanho inviável.
- A legenda de toda figura explica o detalhe visual e, quando pertinente, a hipótese. Se a visualização usa exemplo sintético, identificar como tal. Para dados reais, usar fonte e data especificadas na aula; não inventar valores.
- Paleta e estilo podem ser adaptados dentro da identidade para preservar contraste, clareza e fidelidade. Não acrescentar imagens aleatórias de pregão, pessoas ou telas apenas para decorar. Imagens/ilustrações só quando informativas; use originais ou ativos com permissão e incorpore os bytes no arquivo (sem links remotos como dependência). Se não houver ativo permitido, preferir gráfico ou diagrama original.

## 5. Interação e acessibilidade

- Toda ação deve funcionar por clique e teclado. Use elementos nativos (`button`, `input`, `select`, `fieldset`) e labels associados; gerencie foco em componentes expansíveis.
- Áreas de toque recomendadas de 44×44 CSS px; use espaçamento suficiente entre controles. Não dependa apenas de hover, drag ou gesto específico.
- Foco visível com contorno de 2–3 px de acento e offset. ARIA somente quando complementa o HTML semântico. Resultados que mudam podem usar `aria-live="polite"` com moderação.
- Use `lang="pt-BR"`, hierarquia de headings válida, landmarks header/nav/main/footer, link de pular para o conteúdo quando pertinente e alt ou descrição para visuais.
- Redução de movimento: respeitar `prefers-reduced-motion`; nada pisca ou toca áudio automaticamente.
- Testar zoom 200%, navegação por teclado, contraste, textos longos e tamanhos de tela de referência: 360, 390, 768, 1024 e 1366 px. Não reduzir fontes a ponto de prejudicar compreensão.

## 6. Entrega técnica e impressão

O produto é um **único arquivo HTML por aula**, autocontido. O agente pode usar ferramentas de geração e bibliotecas durante o build, desde que o produto final abra por `file://` e não faça requisição a CDNs, fontes web, trackers, APIs ou servidores.

- CSS/JS/ativos embutidos; JS com escopo por aula/widget, IDs únicos e sem uso de `eval` ou de HTML não confiável.
- Renderize todos os parágrafos, fórmulas, exercícios e exemplos completos na página. Interações são aprimoramentos progressivos sobre conteúdo semântico e fallback estático.
- Estado opcional: `aqf:v1:<lesson_id>:<widget_id>` em armazenamento local protegido por tratamento de exceções. Não persistir dados sensíveis ou conteúdo identificável. Não compartilhar estado entre aulas sem especificação.
- Impressão via botão real que chama o diálogo do navegador. CSS `@media print`: ocultar navegação, controles que não imprimem bem e botões; mostrar valores, figuras, unidades, hipóteses e respostas em formato estático útil. Evitar quebras no meio de gráficos, mas permitir que uma seção longa quebre normalmente.
- O tamanho final deve ser proporcional ao conteúdo. Prefira vetor e ativos otimizados; mantenha o HTML auditável.
- Se um componente não puder funcionar, não entregar controle decorativo. Explicitar o bloqueio, preservar o fallback e tratar como QA incompleto; não afirmar que a aula interativa está pronta.

## 7. Checklist visual de aceitação

- [ ] Título, metadados e navegação coerentes com o Markdown; nenhum texto genérico desnecessário.
- [ ] Paleta e tipografia consistentes com o overview e com as demais aulas.
- [ ] Diagramas, tabelas, fórmulas e legendas legíveis; sem cortes, sobreposição ou rótulos deslocados.
- [ ] Variáveis, unidades e resultados próximos dos controles que os determinam.
- [ ] Contraste, foco de teclado, labels e alternativas textuais adequados.
- [ ] Layout verificado em desktop e mobile, zoom e impressão.
- [ ] Todos os botões executam ações reais; interação e valores respeitam especificações e testes.
- [ ] Fallback legível com JavaScript desativado; HTML funciona offline.
- [ ] Nenhuma referência privada, marca institucional implícita, credencial, tracking ou dependência remota.
- [ ] Fontes e dados identificados; não há representação visual enganosa.
- [ ] Se inspeção visual real não pôde ser feita, indicar exatamente o que foi e não foi testado.

## 8. Evolução do padrão

A v1.1.0 preserva a identidade visual e o contrato de interação da v1.0.0. Após o primeiro piloto, incorpora apresentação mais enxuta, integração de componentes e preferência por unidades concretas, em compatibilidade com Lesson Specification v2.0.0 e schema 1.0. Ajustes que melhorem legibilidade sem mudar o contrato podem ser patches; novos componentes compatíveis podem ser versões menores; mudanças de semântica, estrutura obrigatória ou schema exigem versão maior. Uma atualização deve declarar o motivo, os arquivos afetados e a compatibilidade. A nova versão só se torna referência quando aprovada.

A versão revisada da Aula 01 é o segundo piloto para validar o design, a facilidade de leitura e a fidelidade do render. Não é necessário mudar a identidade do curso para absorver melhorias pontuais.
