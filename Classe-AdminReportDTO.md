Resposta dos relatórios, com o tipo aninhado AuditActivityDTO.

**Camada:** API (dto). **Arquivo:** [dto/AdminReportDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AdminReportDTO.java#L10).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `totalUsers` | `long` | Quantidade total de contas. |
| `verifiedUsers` | `long` | Quantidade de contas com e-mail confirmado. |
| `usersByRole` | `Map<String, Long>` | Quantidade de usuários agrupada por papel. |
| `totalOrganizations` | `long` | Quantidade total de organizações. |
| `approvedOrganizations` | `long` | Quantidade de organizações aprovadas. |
| `pendingOrganizations` | `long` | Quantidade de organizações aguardando análise. |
| `totalCommittees` | `long` | Quantidade total de comissões consultadas. |
| `totalAuditLogs` | `long` | Quantidade total de eventos da auditoria. |
| `recentActivities` | `List<AuditActivityDTO>` | Eventos recentes da auditoria. |
| `generatedAt` | `LocalDateTime` | Instante de geração. |

## Métodos ou funções declarados

### `AdminReportDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AdminReportDTO`: Instância de `AdminReportDTO` inicializada com as entradas indicadas nesta linha.

### `getTotalUsers`
Retorna o campo `totalUsers`: quantidade total de contas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade total de contas.

### `setTotalUsers`
Altera o campo `totalUsers`: quantidade total de contas. Visibilidade: público.

#### Entrada
- `totalUsers: long` (Quantidade total de contas)

#### Retorno
- `void`: sem valor de retorno.

### `getVerifiedUsers`
Retorna o campo `verifiedUsers`: quantidade de contas com e-mail confirmado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade de contas com e-mail confirmado.

### `setVerifiedUsers`
Altera o campo `verifiedUsers`: quantidade de contas com e-mail confirmado. Visibilidade: público.

#### Entrada
- `verifiedUsers: long` (Quantidade de contas com e-mail confirmado)

#### Retorno
- `void`: sem valor de retorno.

### `getUsersByRole`
Retorna o campo `usersByRole`: quantidade de usuários agrupada por papel. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Map<String, Long>`: Quantidade de usuários agrupada por papel.

### `setUsersByRole`
Altera o campo `usersByRole`: quantidade de usuários agrupada por papel. Visibilidade: público.

#### Entrada
- `usersByRole: Map<String, Long>` (Quantidade de usuários agrupada por papel)

#### Retorno
- `void`: sem valor de retorno.

### `getTotalOrganizations`
Retorna o campo `totalOrganizations`: quantidade total de organizações. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade total de organizações.

### `setTotalOrganizations`
Altera o campo `totalOrganizations`: quantidade total de organizações. Visibilidade: público.

#### Entrada
- `totalOrganizations: long` (Quantidade total de organizações)

#### Retorno
- `void`: sem valor de retorno.

### `getApprovedOrganizations`
Retorna o campo `approvedOrganizations`: quantidade de organizações aprovadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade de organizações aprovadas.

### `setApprovedOrganizations`
Altera o campo `approvedOrganizations`: quantidade de organizações aprovadas. Visibilidade: público.

#### Entrada
- `approvedOrganizations: long` (Quantidade de organizações aprovadas)

#### Retorno
- `void`: sem valor de retorno.

### `getPendingOrganizations`
Retorna o campo `pendingOrganizations`: quantidade de organizações aguardando análise. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade de organizações aguardando análise.

### `setPendingOrganizations`
Altera o campo `pendingOrganizations`: quantidade de organizações aguardando análise. Visibilidade: público.

#### Entrada
- `pendingOrganizations: long` (Quantidade de organizações aguardando análise)

#### Retorno
- `void`: sem valor de retorno.

### `getTotalCommittees`
Retorna o campo `totalCommittees`: quantidade total de comissões consultadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade total de comissões consultadas.

### `setTotalCommittees`
Altera o campo `totalCommittees`: quantidade total de comissões consultadas. Visibilidade: público.

#### Entrada
- `totalCommittees: long` (Quantidade total de comissões consultadas)

#### Retorno
- `void`: sem valor de retorno.

### `getTotalAuditLogs`
Retorna o campo `totalAuditLogs`: quantidade total de eventos da auditoria. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade total de eventos da auditoria.

### `setTotalAuditLogs`
Altera o campo `totalAuditLogs`: quantidade total de eventos da auditoria. Visibilidade: público.

#### Entrada
- `totalAuditLogs: long` (Quantidade total de eventos da auditoria)

#### Retorno
- `void`: sem valor de retorno.

### `getRecentActivities`
Retorna o campo `recentActivities`: eventos recentes da auditoria. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<AuditActivityDTO>`: Eventos recentes da auditoria.

### `setRecentActivities`
Altera o campo `recentActivities`: eventos recentes da auditoria. Visibilidade: público.

#### Entrada
- `recentActivities: List<AuditActivityDTO>` (Eventos recentes da auditoria)

#### Retorno
- `void`: sem valor de retorno.

### `getGeneratedAt`
Retorna o campo `generatedAt`: instante de geração. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de geração.

### `setGeneratedAt`
Altera o campo `generatedAt`: instante de geração. Visibilidade: público.

#### Entrada
- `generatedAt: LocalDateTime` (Instante de geração)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `AdminReportDTO.AuditActivityDTO`

Evento de auditoria do relatório administrativo, com a conta, a ação, o detalhe mascarado e o instante.

**Camada:** API (dto). **Arquivo:** [dto/AdminReportDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AdminReportDTO.java#L28).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador do evento de auditoria. |
| `action` | `String` | Ação solicitada ou registrada na auditoria. |
| `executorName` | `String` | Nome do executor da ação administrativa. |
| `executorEmailMasked` | `String` | E-mail do executor com parte dos caracteres ocultos. |
| `sanitizedDetails` | `String` | Detalhes da auditoria com dados pessoais ocultos. |
| `createdAt` | `LocalDateTime` | Instante de criação do evento de auditoria. |

### Métodos ou funções declarados

#### `AuditActivityDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `AuditActivityDTO`: Instância de `AuditActivityDTO` inicializada com as entradas indicadas nesta linha.

#### `AuditActivityDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
- `id: Long` (Identificador do evento de auditoria)
- `action: String` (Ação solicitada ou registrada na auditoria)
- `executorName: String` (Nome do executor da ação administrativa)
- `executorEmailMasked: String` (E-mail do executor com parte dos caracteres ocultos)
- `sanitizedDetails: String` (Detalhes da auditoria com dados pessoais ocultos)
- `createdAt: LocalDateTime` (Instante de criação do evento de auditoria)

##### Retorno
- `AuditActivityDTO`: Instância de `AuditActivityDTO` inicializada com as entradas indicadas nesta linha.

#### `getId`
Retorna o campo `id`: identificador do evento de auditoria. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador do evento de auditoria.

#### `setId`
Altera o campo `id`: identificador do evento de auditoria. Visibilidade: público.

##### Entrada
- `id: Long` (Identificador do evento de auditoria)

##### Retorno
- `void`: sem valor de retorno.

#### `getAction`
Retorna o campo `action`: ação solicitada ou registrada na auditoria. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Ação solicitada ou registrada na auditoria.

#### `setAction`
Altera o campo `action`: ação solicitada ou registrada na auditoria. Visibilidade: público.

##### Entrada
- `action: String` (Ação solicitada ou registrada na auditoria)

##### Retorno
- `void`: sem valor de retorno.

#### `getExecutorName`
Retorna o campo `executorName`: nome do executor da ação administrativa. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do executor da ação administrativa.

#### `setExecutorName`
Altera o campo `executorName`: nome do executor da ação administrativa. Visibilidade: público.

##### Entrada
- `executorName: String` (Nome do executor da ação administrativa)

##### Retorno
- `void`: sem valor de retorno.

#### `getExecutorEmailMasked`
Retorna o campo `executorEmailMasked`: e-mail do executor com parte dos caracteres ocultos. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: E-mail do executor com parte dos caracteres ocultos.

#### `setExecutorEmailMasked`
Altera o campo `executorEmailMasked`: e-mail do executor com parte dos caracteres ocultos. Visibilidade: público.

##### Entrada
- `executorEmailMasked: String` (E-mail do executor com parte dos caracteres ocultos)

##### Retorno
- `void`: sem valor de retorno.

#### `getSanitizedDetails`
Retorna o campo `sanitizedDetails`: detalhes da auditoria com dados pessoais ocultos. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Detalhes da auditoria com dados pessoais ocultos.

#### `setSanitizedDetails`
Altera o campo `sanitizedDetails`: detalhes da auditoria com dados pessoais ocultos. Visibilidade: público.

##### Entrada
- `sanitizedDetails: String` (Detalhes da auditoria com dados pessoais ocultos)

##### Retorno
- `void`: sem valor de retorno.

#### `getCreatedAt`
Retorna o campo `createdAt`: instante de criação do evento de auditoria. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante de criação do evento de auditoria.

#### `setCreatedAt`
Altera o campo `createdAt`: instante de criação do evento de auditoria. Visibilidade: público.

##### Entrada
- `createdAt: LocalDateTime` (Instante de criação do evento de auditoria)

##### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
