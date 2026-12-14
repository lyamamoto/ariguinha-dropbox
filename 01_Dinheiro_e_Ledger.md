# ARQ Education — Da arquitetura financeira à regulação

A ideia é construir um modelo mental completo do funcionamento do ARQ, de modo que, ao final das dez etapas, você consiga entender, questionar e até desenhar uma operação semelhante do ponto de vista tecnológico, financeiro, societário e regulatório.

**Progresso do programa: 1/10**

1. A natureza do dinheiro e do saldo digital
2. Stablecoins: emissão, lastro e resgate
3. On-ramp e off-ramp: o papel da Avenia
4. Precificação, liquidez, inventário e hedge
5. Cartões: authorization, clearing e settlement
6. Tesouraria, custódia e liquidação internacional
7. Arquitetura societária e jurisdições
8. Regulação brasileira: pagamentos, cripto e câmbio
9. Regulação internacional, tributação e arbitragem regulatória
10. Arquitetura consolidada, riscos e due diligence

# Etapa 1/10 — O que é o dinheiro que aparece na sua conta?

**Objetivo:** entender a diferença entre dinheiro, ativos financeiros, direitos creditórios e registros contábeis. Esse fundamento explica praticamente toda a arquitetura do ARQ.

## 1. O saldo não é o dinheiro em si

Quando você abre um aplicativo financeiro e visualiza um saldo de US$ 1.000, esse número é um registro em um sistema computacional (ledger).

O que importa é o direito jurídico e econômico que esse registro representa.

> Saldo disponível no aplicativo
>
> **US$ 1.000,00**

**O que existe por trás desse número?**

| | |
|---|---|
| **Depósito bancário** | Crédito contra um banco |
| **Conta de pagamento** | Recursos sujeitos a regime de proteção específico |
| **Stablecoin** | Ativo virtual referenciado em dólar |
| **Crédito contratual** | Direito contra uma empresa |

A experiência visual pode ser idêntica. A natureza jurídica pode ser completamente diferente.

## 2. As quatro formas de manter dinheiro

| Característica | Dinheiro físico | Depósito bancário | Conta de pagamento | Stablecoin |
|---|---|---|---|---|
| Exemplo | Nota de R$ 100 | Saldo no Itaú | Saldo em uma IP | USDC ou USDs |
| Natureza | Moeda estatal | Direito creditório | Recursos de pagamento | Ativo virtual |
| Responsável | Autoridade monetária | Banco | IP | Emissor e eventuais intermediários |
| Infraestrutura | Física | Ledger bancário | Ledger de pagamentos | Blockchain |
| FGC | Não se aplica | Quando elegível | Não | Não |

Essa distinção é fundamental porque cada categoria possui diferentes requisitos regulatórios, riscos de contraparte e mecanismos de proteção patrimonial.

## 3. O ledger e o ativo subjacente

Imagine uma fintech com três clientes.

### Ledger interno da fintech

| | Saldo |
|---|---:|
| Cliente A | **US$ 1.000** |
| Cliente B | **US$ 2.000** |
| Cliente C | **US$ 3.000** |
| **Saldo total dos clientes** | **US$ 6.000** |

```mermaid
flowchart TD
    A["Cliente A: US$ 1.000"] --> L["Saldo total dos clientes: US$ 6.000"]
    B["Cliente B: US$ 2.000"] --> L
    C["Cliente C: US$ 3.000"] --> L
    L -->|Reconciliação| W["Wallet coletiva (omnibus): 6.000 USDs<br/>Ativos mantidos em custódia"]
```

Não é necessário que cada cliente tenha uma carteira individual na blockchain. A fintech pode manter os ativos em uma carteira coletiva e individualizar as posições em seu ledger interno.

Se o cliente A transferir US$ 500 para o cliente B, basta atualizar o ledger, sem necessariamente movimentar a blockchain.

| | Antes da transferência | Depois da transferência |
|---|---:|---:|
| Cliente A | $1.000 | $500 |
| Cliente B | $2.000 | $2.500 |
| Cliente C | $3.000 | $3.000 |
| **Wallet** | **6.000 USDs** | **6.000 USDs** |

Esse desacoplamento entre o ledger interno e a movimentação efetiva dos ativos é um dos fundamentos da escalabilidade de uma fintech de cripto.

## 4. Aplicando ao ARQ

No modelo simplificado do ARQ, existem três camadas distintas.

```mermaid
flowchart TD
    L["Camada 1 — Ledger<br/>US$ 1.000<br/>Saldo exibido no aplicativo ARQ"]
    V["Camada 2 — Ativo virtual<br/>1.000 USDs<br/>Stablecoins emitidas pela Bridge"]
    R["Camada 3 — Reservas financeiras<br/>US$ 1.000<br/>Caixa e títulos do Tesouro americano"]
    L -->|Representação econômica| V
    V -->|Lastro da emissão| R
```

Cada camada possui sua própria infraestrutura, suas próprias entidades jurídicas e seus próprios riscos.

Esse é um modelo conceitual. A estrutura exata de titularidade e custódia do ARQ não foi confirmada na nossa pesquisa anterior.

## 5. Por que isso importa do ponto de vista regulatório?

Porque o regulador não está interessado apenas no número exibido na tela. Ele precisa determinar:

- Quem recebeu o dinheiro do cliente?
- Quem é o proprietário jurídico dos ativos?
- Quem mantém a custódia?
- Quem possui a obrigação de restituição?
- O que acontece se alguma dessas empresas falir?

É justamente por isso que uma operação como a do ARQ envolve diferentes pessoas jurídicas, licenças e jurisdições.

## 6. Teste de conhecimento

**1. Se o ARQ mostra US$ 1.000 no aplicativo, isso significa necessariamente que você possui um depósito bancário em dólares?**

- [ ] Sim
- [x] Não

**Correto**

O saldo pode representar uma posição em ativos virtuais ou outro direito jurídico, e não um depósito bancário.

**2. Uma transferência entre dois clientes da mesma fintech precisa necessariamente gerar uma transação on-chain?**

- [ ] Sim
- [x] Não

**Correto**

Uma atualização do ledger interno pode ser suficiente, dependendo da estrutura de custódia.

**3. Se uma stablecoin possui 100% de lastro, o cliente está necessariamente protegido contra a falência da fintech que a custodia?**

- [ ] Sim
- [x] Não

**Correto**

O lastro da stablecoin não garante a segregação patrimonial nem a restituição dos ativos mantidos pelo intermediário.

### Resultado: 3/3

## TL;DR — O que você precisa memorizar

- **Ledger:** registro de quanto pertence ou é devido a cada cliente.
- **Ativo subjacente:** aquilo que efetivamente sustenta o saldo.
- **Custódia:** quem controla e mantém o ativo.
- **Lastro:** aquilo que sustenta o valor do ativo emitido.
- **Segregação patrimonial:** proteção dos ativos dos clientes contra credores do intermediário.

A frase mais importante desta etapa é:

**Saldo, ativo, custódia e lastro são quatro coisas diferentes, que podem estar sob responsabilidade de quatro pessoas jurídicas diferentes.**

---

Próxima etapa · 2/10

**Stablecoins: emissão, lastro e resgate**

Como dólares bancários se transformam em tokens, quem pode criá-los, destruí-los e como a paridade é mantida.

Avançar
