# ARQ Education — Etapa 2/10

Progresso do programa: **20%**

1. A natureza do dinheiro e do saldo digital
2. **Stablecoins: emissão, lastro e resgate**
3. On-ramp e off-ramp: o papel da Avenia
4. Precificação, liquidez, inventário e hedge
5. Cartões: authorization, clearing e settlement
6. Tesouraria, custódia e liquidação internacional
7. Arquitetura societária e jurisdições
8. Regulação brasileira: pagamentos, cripto e câmbio
9. Regulação internacional, tributação e arbitragem regulatória
10. Arquitetura consolidada, riscos e due diligence

# Stablecoins: emissão, lastro e resgate

**Objetivo:** entender como dólares fiduciários se transformam em dólares digitais, como a paridade é mantida, quem ganha dinheiro nesse processo e por que o ARQ decidiu ter uma stablecoin dedicada.

## 1. Uma stablecoin é uma representação digital de valor

No caso das stablecoins fiduciariamente lastreadas, como USDC e USDs, existe uma entidade emissora que mantém reservas financeiras para sustentar os tokens em circulação.

| Mundo fiduciário | Mundo on-chain |
|---|---|
| **US$ 1 milhão** | **1 milhão USDs** |
| Caixa e títulos públicos | Tokens em circulação |

Índice de cobertura das reservas: **100%**

A blockchain registra a existência, a titularidade por endereço e a movimentação dos tokens. Já as reservas financeiras existem predominantemente fora da blockchain.

**O token está on-chain. O lastro está off-chain.**

## 2. Mint e burn: como uma stablecoin nasce e morre

Existem duas operações fundamentais no mercado primário de stablecoins.

### Mint — Emissão

```mermaid
flowchart LR
 A["Cliente institucional: US$ 100.000"] --> B["Emissor: recebe dólares"] --> C["+100.000 tokens: novos tokens criados"]
```

A oferta aumenta

### Burn — Resgate

```mermaid
flowchart LR
 A["Cliente institucional: 100.000 tokens"] --> B["Emissor: recebe e destrói tokens"] --> C["US$ 100.000: dólares devolvidos"]
```

A oferta diminui

No USDC, essa função é desempenhada pela Circle. No USDs do ARQ, pela Bridge.

Apenas participantes autorizados pelo emissor conseguem realizar diretamente determinadas operações de emissão e resgate.

### Simulador de emissão e resgate

Emissor hipotético com reservas iniciais de US$ 1 milhão

| Indicador | Estado da simulação |
|---|---:|
| Reservas financeiras | **US$ 550.000** |
| Tokens em circulação | **550.000** |
| Mint acumulado | +0 |
| Burn acumulado | −450.000 |
| **Cobertura das reservas** | **100%** |

*Reiniciar simulação*

Observe que mint e burn, quando realizados integralmente ao par, alteram simultaneamente as reservas e a oferta monetária digital.

## 3. Mercado primário vs. mercado secundário

Nem toda compra de stablecoin gera uma nova emissão.

| Característica | Mercado primário | Mercado secundário |
|---|---|---|
| Contraparte | Emissor | Exchange, LP ou outro investidor |
| Operação | Mint ou redeem | Compra e venda |
| Oferta de tokens | Pode mudar | Não muda |
| Reservas do emissor | Podem mudar | Não mudam |
| Preço | Geralmente ao par | Determinado pelo mercado |
| Exemplo | Mint na Circle | Comprar USDC na Binance |

```mermaid
flowchart LR
 subgraph P[Mercado primário]
 A[Circle] <-->|USD/USDC| B[Liquidity Provider]
 end
 subgraph S[Mercado secundário]
 C[Liquidity Provider] <-->|BRL/USDC| D[Avenia / ARQ]
 end
```

Quando a Avenia vende USDC ao ARQ, ela pode simplesmente entregar tokens que já existem em seu inventário ou que adquiriu de outro LP.

A Circle não precisa participar daquela operação.

Essa distinção será fundamental para entender o on-ramp na etapa 3.

## 4. Como a stablecoin mantém a paridade com o dólar?

O principal mecanismo econômico é a **arbitragem entre o mercado primário e o secundário**.

### Stablecoin abaixo do par

**$0,98**

1. Comprar no mercado por $0,98.
2. Resgatar com o emissor por $1,00.
3. Reduzir a oferta via burn.

Lucro bruto por token: **$0,02**

Pressão de alta no preço ↑

### Stablecoin acima do par

**$1,02**

1. Emitir token por $1,00.
2. Vender no mercado por $1,02.
3. Aumentar a oferta via mint.

Lucro bruto por token: **$0,02**

Pressão de baixa no preço ↓

### Simulador de arbitragem

| Parâmetro | Valor |
|---|---:|
| Preço no mercado secundário | **US$ 0.989** |
| Quantidade de tokens | **2.000.000** |
| Custo total da operação | **5 bps** |

Estratégia: **Comprar no secundário → resgatar com o emissor**

Resultado bruto: **US$ 22.000**

Resultado líquido teórico: **US$ 21.000**

Pressupõe acesso ao mercado primário, resgate ao par, liquidez suficiente e ausência de risco de execução.

A paridade não é garantida pelo smart contract. Ela é sustentada pela capacidade de resgate, pela confiança nas reservas e pela atuação dos arbitradores.

Se o resgate for interrompido ou houver dúvidas sobre o lastro, esse mecanismo pode deixar de funcionar adequadamente.

## 5. Como o emissor ganha dinheiro?

Aqui está um dos aspectos mais interessantes do modelo econômico das stablecoins.

O emissor recebe dólares, emite tokens e pode investir parte das reservas em títulos públicos de curto prazo, conforme a regulamentação aplicável.

O detentor da stablecoin não recebe necessariamente os juros gerados pelo lastro.

Reservas do emissor: **US$ 300 milhões**

Aplicação a 4% a.a.

Receita financeira bruta anual: **US$ 12 milhões**

Exemplo hipotético com todas as reservas remuneradas, antes de custos, impostos e compartilhamento de receitas.

### Simulador da economia do lastro

| Parâmetro | Valor |
|---|---:|
| Reservas totais | **US$ 300 mi** |
| Parcela remunerada das reservas | **94%** |
| Yield anual | **4.00%** |
| Revenue share hipotético do distribuidor | **95%** |
| Receita financeira bruta anual | **US$ 11.28 mi** |
| Emissor | **US$ 0.56 mi** |
| Distribuidor | **US$ 10.72 mi** |

Modelo econômico ilustrativo. O acordo comercial entre ARQ e Bridge não é público.

Economicamente, esse modelo se assemelha à captura de float ou de uma forma de senhoriagem privada, embora juridicamente seja diferente da emissão de moeda soberana.

## 6. Por que o ARQ migrou de USDC para USDs?

### Modelo original

[File:Circle USDC Logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/eUxAZt1ME1r3eYn3VwlT7sAAqd8lPCHCUcaTnKVPf9XjU7sMFPevoQe9YZsW_Upg-Sw0AWOE3rqb7Y-w_eMjA7PymIi9ZjB4qf6cy5OtqGD-sgc_yLCiHJMITeZumsJndIGvfMaoFFe9FGjcYUBHHgXgPW18K7JtX8xPcI2pJUo?purpose=inline)

**USDC**

```mermaid
flowchart LR
 A[Circle] --> B[ARQ] --> C[Clientes]
```

Stablecoin genérica de terceiros

### Novo modelo

**USDs**

**USDs**

```mermaid
flowchart LR
 A[Bridge / Stripe] --> B[ARQ] --> C[Clientes]
```

Stablecoin dedicada ao ecossistema

| Característica | USDC | USDs |
|---|---|---|
| Emissor | Circle | Bridge |
| Distribuição | Global | Dedicada ao ARQ |
| Liquidez secundária | Ampla | Mais dependente do ecossistema |
| Customização | Limitada | Potencialmente maior |
| Receita do lastro | Conforme acordos comerciais | Potencial revenue share dedicado |
| Dependência principal | Circle | Bridge |
| Responsabilidade pela emissão | Circle | Bridge |

As potenciais vantagens estratégicas para o ARQ são maior controle sobre o produto, maior integração tecnológica, melhores condições comerciais e possibilidade de capturar parte da receita financeira das reservas.

O ARQ pode obter essas vantagens sem precisar se tornar diretamente o emissor da stablecoin.

## 7. Quais riscos existem nessa estrutura?

| Risco | O que pode acontecer | Principal ator exposto |
|---|---|---|
| Depeg | Token perde a paridade | Emissor e detentores |
| Bank run | Volume elevado de resgates simultâneos | Emissor |
| Liquidez | Reservas existem, mas não estão imediatamente disponíveis | Emissor |
| Custódia | Perda ou indisponibilidade dos tokens | ARQ e custodiante |
| Regulatório | Emissão ou distribuição sofre restrições | Bridge e ARQ |
| Sanções | Tokens ou endereços são bloqueados | Emissor e detentores |
| Smart contract | Falha no código ou comprometimento de chaves administrativas | Emissor |
| Insolvência | Disputa jurídica sobre reservas ou tokens | Toda a cadeia |

### Solvência não é liquidez

Emissor hipotético

| Indicador | Valor |
|---|---:|
| Reservas totais | **US$ 100 mi** |
| Tokens emitidos | **100 mi** |
| Caixa imediatamente disponível | **US$ 5 mi** |
| Títulos públicos | **US$ 95 mi** |
| Solicitações simultâneas de resgate | **US$ 20 mi** |

US$ 15 mi

O emissor possui lastro integral, mas precisa monetizar US$ 15 milhões em títulos ou acessar outra fonte de liquidez para honrar os resgates imediatamente.

Uma stablecoin pode estar solvente e, ainda assim, sofrer uma crise temporária de liquidez.

Essa diferença explica por que a composição, a duration, a custódia e a disponibilidade das reservas são tão importantes quanto seu valor nominal.

## 8. Teste de conhecimento

**1. Se a Avenia vende 100 mil USDC do seu inventário ao ARQ, o que acontece com a oferta global de USDC?**

- Aumenta em 100 mil
- Diminui em 100 mil
- **Permanece igual**

**Correto**

É uma operação de mercado secundário. Apenas a titularidade dos tokens muda.

**2. Uma stablecoin está sendo negociada a US$ 0,97. Qual é a arbitragem clássica?**

- Fazer mint e vender no mercado
- **Comprar no mercado e resgatar ao par**
- Fazer burn sem solicitar resgate

**Correto**

Comprar a US$ 0,97 e resgatar a US$ 1 gera um lucro bruto de US$ 0,03 por token, se o resgate estiver disponível.

**3. Qual a principal vantagem econômica potencial de o ARQ ter uma stablecoin dedicada?**

- Criar dólares sem lastro
- Eliminar todos os riscos regulatórios
- **Capturar parte da receita das reservas e aumentar o controle sobre o produto**

**Correto**

A stablecoin dedicada pode melhorar a integração e a economia do produto. A participação efetiva na receita depende do contrato comercial.

**4. Uma stablecoin com 100% de lastro pode sofrer uma crise de liquidez?**

- **Sim**
- Não

**Correto**

O valor das reservas pode ser suficiente, mas sua disponibilidade imediata pode não acompanhar a demanda por resgates.

**5. Quem assume primariamente as obrigações regulatórias de emissão do USDs?**

- Avenia
- Mastercard
- **Bridge**
- ARQ PSAV

**Correto**

A Bridge é a emissora identificada. O ARQ continua responsável pelas obrigações relacionadas à sua própria atividade de distribuição, intermediação e eventual custódia.

## Resultado: 5/5

## TL;DR — O que você precisa memorizar

- **Mint:** criação de novos tokens mediante aporte de recursos.
- **Burn:** destruição de tokens, normalmente associada ao resgate.
- **Mercado primário:** relacionamento com o emissor.
- **Mercado secundário:** negociação de tokens existentes.
- **Peg:** paridade sustentada economicamente pela arbitragem e pela capacidade de resgate.
- **Float:** recursos de reserva que podem gerar receita financeira.
- **Revenue share:** compartilhamento contratual dessa receita.
- **Solvência:** possuir ativos suficientes para honrar as obrigações.
- **Liquidez:** conseguir honrá-las no momento necessário.

A frase mais importante desta etapa é:

**Uma stablecoin fiduciariamente lastreada é uma infraestrutura de representação e transferência de valor que conecta reservas financeiras tradicionais a ativos negociáveis em blockchain, criando uma fonte potencial de receita para seu emissor e distribuidor.**

---

Próxima etapa · 3/10

**On-ramp e off-ramp: o papel da Avenia**

Como o dinheiro sai do Itaú via Pix, atravessa a infraestrutura financeira da Avenia e chega ao ledger do ARQ. Quem negocia com quem, quem recebe os reais e quem entrega as stablecoins.

*Avançar*

---

### Apêndice editorial — lógica dos simuladores

As fórmulas abaixo foram reconstruídas a partir dos valores e premissas apresentados na aula; não são uma transcrição do código original dos widgets.

- Emissão e resgate ao par: reservas finais = reservas iniciais + mint − burn; tokens finais = tokens iniciais + mint − burn; cobertura = reservas finais / tokens finais × 100, quando há tokens em circulação.
- Arbitragem: resultado bruto = quantidade × |preço secundário − 1|; custo ilustrativo = quantidade × custo em bps / 10.000; resultado líquido = bruto − custo. No cenário apresentado: 2.000.000 × 0,011 − 1.000 = US$ 21.000.
- Economia do lastro: receita bruta = reservas × parcela remunerada × yield; receita do distribuidor = receita bruta × revenue share; receita do emissor = receita bruta − receita do distribuidor. Percentuais expressos em forma decimal nas fórmulas.

Os controles interativos foram substituídos por tabelas com os estados fornecidos. O link da imagem foi preservado, sem verificação de disponibilidade.
