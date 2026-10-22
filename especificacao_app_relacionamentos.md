# Especificação funcional e técnica — Gestão de Officers e Grupos Econômicos

**Versão:** 1.0  
**Data:** 22/10/2026  
**Status:** proposta para implementação

## 1. Objetivo

Substituir uma planilha Excel utilizada simultaneamente como base de dados e interface por uma aplicação desktop Windows, executada localmente por poucos usuários de uma área corporativa, para consultar e alterar:

- Cadastro de officers;
- Cadastro de grupos econômicos;
- Officer responsável por cada grupo econômico;
- Catálogo de parâmetros configuráveis pela própria interface;
- Valores dos parâmetros para cada grupo econômico;
- Histórico e auditoria das alterações.

A aplicação não dependerá de serviço/backend hospedado nem de banco de dados centralizado. Os dados ficarão em um diretório compartilhado de rede corporativa acessível por SMB.

## 2. Decisões e premissas

1. Poucos usuários; edições simultâneas são possíveis, mas pouco frequentes.
2. Cada grupo econômico tem **exatamente um officer responsável** em um dado momento. Um officer pode atender vários grupos.
3. **A troca de officer não apaga nem reinicia os parâmetros existentes**: todos os valores são preservados no grupo econômico. O histórico registra o officer anterior e o novo.
4. Parâmetros são definidos globalmente por usuários autorizados, sem mudanças de código, e aparecem para **todos** os grupos, mesmo quando ainda não possuem valor.
5. Na versão inicial, parâmetros são propriedades persistentes do **grupo econômico**, e não de uma instância histórica do vínculo officer–grupo. Isso implementa a regra de preservação de valores após reatribuição.
6. O frontend React não acessa o filesystem diretamente; toda persistência ocorre na camada C# local.
7. A planilha original será fonte para migração e poderá ser exportada, mas não será a base transacional da aplicação.
8. A segurança efetiva dos arquivos depende das permissões corporativas de acesso ao compartilhamento; permissões de interface, isoladamente, não impedem alterações diretas aos JSON.

## 3. Escopo funcional

### 3.1 Officers

- Listar, pesquisar, cadastrar, editar e desativar officers.
- Campos iniciais: `id` imutável, `name`, `active`, `createdAt`, `updatedAt`.
- Impedir exclusão física de officers com grupos associados; preferir desativação.
- Permitir visualizar os grupos sob responsabilidade de cada officer.

### 3.2 Grupos econômicos

- Listar, filtrar, ordenar, pesquisar, cadastrar, editar e desativar grupos.
- Campos iniciais: `id` imutável, `name`, `externalCode` opcional, `officerId` obrigatório, `active`, `version`, datas e autor da última atualização.
- Garantir unicidade de `id` e, quando configurado, de `externalCode`.
- Permitir reatribuição de officer sem alterar nenhum valor de parâmetro.
- Mostrar parâmetros cadastrados, inclusive os sem valor, na edição do grupo.
- Diferenciar visualmente `não preenchido`, `valor padrão sugerido` e `valor explicitamente preenchido`.

### 3.3 Catálogo de parâmetros dinâmicos

- Criar, renomear, reordenar, categorizar e desativar parâmetros pela interface.
- Identificador interno (`id`) imutável; alteração de nome não muda o identificador.
- Campos de definição: `id`, `name`, `description`, `type`, `required`, `defaultValue` opcional, `options` para seleções, `section`, `displayOrder`, `active`, `validation`, `createdAt`, `updatedAt`.
- Tipos mínimos: texto, texto longo, inteiro, decimal, booleano, data e seleção única; seleção múltipla pode ser adicionada posteriormente.
- Validações opcionais: mínimo/máximo numérico, tamanho de texto, opções válidas, obrigatoriedade.
- Mudanças de tipo ou remoção de opções que invalidem valores existentes exigem análise de impacto, confirmação explícita e política de migração; na primeira versão, **bloquear mudanças incompatíveis** e permitir desativação.
- Parâmetros desativados não aparecem por padrão na edição, mas seus valores permanecem armazenados e auditáveis.
- `defaultValue` é sugestão lógica e **não deve ser gravado automaticamente em todos os grupos**; somente persistir após confirmação de edição, conforme regra de produto.

### 3.4 Edição dos parâmetros

- Ao abrir um grupo, carregar o catálogo atual e os valores salvos.
- Renderizar um controle apropriado para cada definição ativa, mesmo que o `id` não exista no mapa de valores do grupo.
- Suportar salvar alterações de múltiplos campos em uma operação.
- Validar no frontend para experiência de uso e **revalidar no C#** antes de persistir.
- Permitir limpar um valor (ausente/`null`, segundo política uniforme), sem confundir com `false`, `0` ou string vazia.
- Indicar campos modificados e avisar sobre alterações não salvas.
- A reatribuição de officer deve preservar integralmente o mapa `values`.

### 3.5 Pesquisa e visão tabular

- Tela principal em grade com uma linha por grupo, officer atual e parâmetros selecionáveis como colunas.
- Busca por nome/código de grupo e nome do officer; filtros por officer, status e parâmetros.
- Ordenação e seleção de colunas; edição inline opcional após MVP.
- Exibição de data e usuário da última alteração.
- Exportação para CSV/XLSX pode ser adicionada sem usar Excel como banco.

### 3.6 Auditoria

- Registrar criação, alteração, desativação, troca de officer e mudanças de definição de parâmetros.
- Cada evento deve conter identificador, timestamp UTC, identidade do usuário Windows (ex.: `DOMINIO\\usuario`), máquina, entidade, ID, versão anterior/nova e diferenças antes/depois.
- Histórico consultável por grupo e por intervalo de datas.
- Auditoria deve ser protegida contra colisões de escrita; não confiar em append simultâneo sem coordenação.
- A identidade Windows é informativa; trilha imutável/à prova de adulteração **não é garantida** com acesso direto de escrita ao compartilhamento.

## 4. Arquitetura

```text
Estação A                          Estação B
┌──────────────────────┐           ┌──────────────────────┐
│ React + TypeScript   │           │ React + TypeScript   │
│ WebView2             │           │ WebView2             │
│ C#/.NET local        │           │ C#/.NET local        │
│ File repository      │           │ File repository      │
└──────────┬───────────┘           └──────────┬───────────┘
           └──────────────┬───────────────────┘
                          │ SMB
                  ┌───────▼───────────────┐
                  │ Pasta compartilhada   │
                  │ JSON + locks + audit  │
                  │ backup                │
                  └───────────────────────┘
```

**Stack sugerida:** .NET 10 (Windows), WebView2, React, TypeScript, Vite, shadcn/ui, AG Grid Community (verificar licença vigente), React Hook Form + Zod, `System.Text.Json`.

Comunicação React ↔ C#: ponte WebView2 (`window.chrome.webview.postMessage` e evento de retorno), com mensagens tipadas, `requestId`, `command`, `payload`, `success/error`. O host deve validar comandos, origem e payload; não expor acesso arbitrário ao filesystem. Não é necessário iniciar um servidor HTTP local.

### 4.1 Camadas C#

- `WebViewBridge`: recebe comandos e retorna respostas correlacionadas.
- `ApplicationServices`: regras de negócio e autorização de operações.
- `Domain`: entidades, validações e invariantes.
- `Repositories`: leitura, escrita, serialização e controle de versão.
- `FileLockCoordinator`: exclusividade entre processos/computadores.
- `AuditService`: geração de eventos auditáveis.
- `BackupRecoveryService`: backup e recuperação.

Comandos mínimos: `ListOfficers`, `SaveOfficer`, `ListGroups`, `GetGroup`, `CreateGroup`, `UpdateGroup`, `ReassignOfficer`, `GetParameterDefinitions`, `CreateParameterDefinition`, `UpdateParameterDefinition`, `DeactivateParameterDefinition`, `GetGroupAudit`, `ExportData`.

## 5. Modelo de dados

### 5.1 Officer

```json
{
  "id": "officer_003",
  "name": "Ana Martins",
  "active": true,
  "version": 2
}
```

### 5.2 Definição de parâmetro

```json
{
  "id": "creditLimit",
  "name": "Limite de crédito",
  "description": "Limite aprovado para o grupo",
  "type": "decimal",
  "required": false,
  "defaultValue": null,
  "section": "Crédito",
  "displayOrder": 10,
  "active": true,
  "validation": { "min": 0 }
}
```

Para precisão monetária, o backend deve utilizar `decimal` em C# e definir escala e arredondamento; não depender de `float`/`double` para valores financeiros. Se o frontend usar `number` JavaScript, deve tratar limites de precisão; uma alternativa segura é transportar decimais como strings canônicas na ponte e no JSON, validando-os no C#.

### 5.3 Grupo econômico e valores

```json
{
  "schemaVersion": 1,
  "id": "group_001",
  "name": "Grupo Econômico ABC",
  "externalCode": "ABC001",
  "officerId": "officer_003",
  "active": true,
  "version": 7,
  "values": {
    "creditLimit": "15000000.00",
    "riskLevel": "Alto",
    "isActiveRelationship": true
  },
  "updatedAt": "2026-10-22T15:00:00Z",
  "updatedBy": "DOMINIO\\usuario"
}
```

**Regra central:** a propriedade `officerId` pode mudar, mas `values` deve permanecer idêntico, salvo alterações de parâmetros expressamente feitas na mesma operação. Isso também deve ser coberto por teste automatizado.

### 5.4 Histórico de atribuições

Não é necessária uma entidade `Relationship` separada para os dados correntes. O histórico pode ser derivado dos eventos de reatribuição:

```json
{
  "eventId": "evt_01",
  "entityType": "economicGroup",
  "entityId": "group_001",
  "action": "officerReassigned",
  "before": { "officerId": "officer_002" },
  "after": { "officerId": "officer_003" },
  "occurredAt": "2026-10-22T15:00:00Z",
  "actor": "DOMINIO\\usuario"
}
```

## 6. Organização dos arquivos

```text
\\servidor\compartilhamento\officer-app\
├── catalog\
│   ├── officers.json
│   └── parameters.json
├── groups\
│   ├── group_001.json
│   ├── group_002.json
│   └── ...
├── audit\
│   └── 2026-10\
│       └── ...eventos...
├── locks\
├── backups\
└── metadata.json
```

- `officers.json` e `parameters.json` têm versão própria e lock próprio.
- Um arquivo por grupo reduz contenção entre edições de grupos diferentes.
- IDs de arquivo são gerados pelo sistema e nunca derivados diretamente de nomes digitados pelo usuário.
- `metadata.json` guarda a versão do esquema e metadados da instalação.
- Nunca tratar o nome do arquivo como dado de negócio editável.

## 7. Concorrência e consistência

### 7.1 Estratégia

Usar **concorrência otimista por versão + lock exclusivo interprocessos no SMB**.

Fluxo de gravação:

1. UI envia `groupId`, `expectedVersion` e mudanças desejadas (preferir patch de campos a objeto inteiro).
2. C# adquire o lock exclusivo do grupo com timeout definido.
3. Sob o lock, relê o arquivo e verifica integridade e `version`.
4. Se a versão divergir, identifica conflito e retorna dados atuais e campos divergentes; não sobrescreve silenciosamente.
5. Valida regras de negócio, catálogo de parâmetros e officer de destino.
6. Prepara o novo documento com `version + 1` e evento de auditoria.
7. Grava em temporário **no mesmo volume/diretório**, faz flush conforme suporte, e substitui o arquivo de forma segura para o compartilhamento validado.
8. Confirma a operação e libera o lock; notifica a UI.

O mecanismo de lock deve usar handles e modos de compartilhamento do Windows/.NET compatíveis com SMB, não apenas a existência de arquivos `.lock`. A aquisição e a substituição devem ser testadas em duas máquinas reais e com a configuração específica do servidor de arquivos. Não assumir atomicidade, durabilidade ou semântica idêntica entre todos os NAS/servidores SMB.

### 7.2 Auditoria e recuperação de falhas

**A atualização do JSON do grupo e a gravação do evento de auditoria em arquivos diferentes não formam uma transação atômica.** Para mitigar:

- Utilizar journal de operação com ID único e estados `prepared`/`committed`, ou outro protocolo recuperável.
- Tornar reprocessamento idempotente por `operationId`.
- Na inicialização, detectar operações incompletas e reconciliar antes de permitir novas gravações.
- Não apresentar sucesso ao usuário antes da confirmação do protocolo escolhido.
- Implementar backup e teste periódico de restauração.

Para o MVP, documentar e testar esse protocolo antes de declarar a auditoria confiável. Se a complexidade operacional ficar excessiva, reduzir o escopo da auditoria ou reconsiderar a restrição de não usar um serviço centralizado.

### 7.3 Conflitos

- Se dois usuários alterarem **o mesmo parâmetro**, bloquear gravação automática e mostrar comparação dos valores.
- Se alterarem **parâmetros diferentes**, permitir merge após revalidar a versão e reaplicar somente os campos modificados, sob lock.
- Se um usuário alterar o officer e outro um parâmetro, preservar ambas as alterações, desde que não exista outra regra de negócio impeditiva.
- Mudanças concorrentes no catálogo (`parameters.json`) devem ser verificadas na gravação dos grupos para evitar salvar valores inválidos.
- Novos grupos devem usar ID único e criação exclusiva; a restrição de unicidade de `externalCode`, se ativada, precisa de coordenação global.

## 8. Telas e fluxos

### 8.1 Lista principal

Grade com grupo, código, officer, status, atualização e colunas de parâmetros selecionadas. Busca, filtros, ordenação e acesso à edição.

### 8.2 Editor do grupo

- Cabeçalho com nome/código do grupo e seletor de officer.
- Seções dinâmicas de parâmetros; controles gerados conforme tipo.
- Campos ausentes exibidos vazios ou com sugestão de padrão, sem gravação implícita.
- Botões `Salvar` e `Cancelar`; indicador de alterações pendentes.
- Exibição de conflitos com possibilidade de recarregar ou mesclar.

### 8.3 Administração de parâmetros

- Lista de definições com nome, tipo, seção, ordem, obrigatoriedade e status.
- Criação de parâmetros e edição das propriedades compatíveis.
- Prévia do controle de input e regras de validação.
- Confirmação para mudanças que afetem todos os grupos.

### 8.4 Auditoria

Linha do tempo de alterações por grupo, incluindo troca de officer e valores antes/depois.

## 9. Segurança e governança

- Distribuir executável assinado, quando exigido pela TI, e definir processo de atualização de versões.
- Usar ACLs do compartilhamento e NTFS, com princípio de menor privilégio.
- Validar política corporativa para armazenamento de dados de clientes/grupos e logs.
- Evitar dados sensíveis desnecessários nos logs de aplicação.
- Registrar usuário Windows e hostname; não presumir que isso fornece autenticação forte contra manipulação direta dos arquivos.
- Caso seja necessário separar administradores de parâmetros de usuários comuns, **a separação robusta exige enforcement fora da UI**, por exemplo permissões distintas no filesystem; todos os clientes com escrita irrestrita nos mesmos arquivos conseguem contornar restrições da interface.
- Implementar modo somente leitura quando compartilhamento estiver indisponível ou usuário não tiver permissão de escrita; nunca trabalhar em cópia local divergente com sincronização implícita.

## 10. Migração da planilha

1. Mapear colunas atuais para officers, grupos e parâmetros.
2. Identificar chaves estáveis e normalizar nomes de officers.
3. Detectar grupos duplicados, officers inconsistentes e valores inválidos.
4. Gerar catálogo de parâmetros com tipos inferidos **e revisão humana**.
5. Importar grupos com seu officer atual e valores preservados.
6. Gerar relatório de erros, duplicidades e campos sem correspondência.
7. Validar contagens e amostras contra a planilha antes do corte.
8. Congelar edição na planilha e fazer importação final; manter cópia de segurança somente leitura.

## 11. Requisitos não funcionais

- **Disponibilidade:** leitura depende do SMB; falhas devem ser explicitadas sem perda silenciosa de edição.
- **Desempenho:** carregar catálogo uma vez e grupos sob demanda; considerar cache em memória com invalidação por versão/mtime e refresh manual.
- **Consistência:** nenhum conflito pode sobrescrever silenciosamente dados recentes.
- **Recuperação:** backups versionados e procedimento de restauração documentado.
- **Observabilidade:** logs locais de erro com IDs de operação, sem expor conteúdo sensível indevido.
- **Compatibilidade:** Windows corporativo com runtime WebView2 e .NET adequados; verificar políticas de instalação, proxy e antivírus.
- **Schema evolution:** cada documento ou coleção tem versão de esquema e migrador explícito para futuras releases.

## 12. Testes de aceitação

1. Criar um parâmetro novo e verificar que aparece em todos os grupos, inicialmente sem valor.
2. Preencher e salvar valores de tipos diferentes; reiniciar aplicação e verificar persistência.
3. Trocar officer do Grupo A e confirmar que **todos os valores de parâmetros permanecem inalterados**.
4. Confirmar que cada grupo possui somente um officer atual.
5. Dois usuários editam grupos diferentes ao mesmo tempo sem bloquear um ao outro desnecessariamente.
6. Dois usuários editam o mesmo grupo: detectar conflito, sem perda silenciosa.
7. Dois usuários editam parâmetros distintos do mesmo grupo: merge preserva ambos, quando válido.
8. Dois usuários tentam criar/alterar definições simultaneamente: catálogo continua consistente.
9. Desativar parâmetro sem excluir valores históricos.
10. Simular queda da aplicação entre preparação, escrita e auditoria; recuperação não produz estado parcial não detectado.
11. Simular indisponibilidade do SMB e falta de permissão; mostrar erro acionável e não alegar salvamento.
12. Restaurar backup em ambiente de teste e validar integridade e versões.
13. Testar criação simultânea de grupos com o mesmo código externo, caso unicidade esteja habilitada.

## 13. Etapas de implementação

**Fase 1 — Protótipo local:** shell WebView2, bridge tipada, telas React e repositório JSON em diretório local de teste.

**Fase 2 — Domínio e formulários:** cadastro de officers/grupos, catálogo de parâmetros, editor dinâmico e validação.

**Fase 3 — Persistência compartilhada:** locks SMB, versionamento, gravação segura, conflito e merge; testes em duas máquinas.

**Fase 4 — Resiliência:** journal, auditoria, recuperação, backup e restauração.

**Fase 5 — Migração e rollout:** importador Excel, testes de aceitação, documentação, empacotamento e distribuição.

## 14. Fora do escopo inicial

- Backend HTTP/serviço hospedado;
- Banco SQL/SQLite acessado diretamente pela rede;
- Sincronização offline;
- Workflows de aprovação;
- Permissões sofisticadas sem suporte de ACLs;
- Exclusão física automática de dados históricos;
- Alterações destrutivas automáticas do tipo de parâmetros;
- Integrações externas.

## 15. Pontos a confirmar antes de codificar

1. Caminho UNC e características do servidor SMB, incluindo comportamento de locks e substituição de arquivos.
2. Campos obrigatórios do cadastro de officers e grupos e eventual identificador corporativo.
3. Se usuários comuns podem criar parâmetros ou se isso será restrito por processo/permissões.
4. Regras de unicidade de nomes/códigos de grupo.
5. Quantidade estimada de grupos, parâmetros e usuários concorrentes.
6. Política de retenção de backups e auditoria.
7. Tipos de parâmetros adicionais (percentual, moeda, lista múltipla etc.).

---

**Decisão final de modelagem:** embora o frontend apresente os parâmetros como dados do “relacionamento do officer com o grupo”, seus valores pertencem persistentemente ao **grupo econômico**. O officer é uma atribuição corrente mutável, com histórico auditável. Isso garante que a troca de officer preserve os parâmetros, conforme requisito confirmado.
