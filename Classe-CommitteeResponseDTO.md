Saída de comissão, com os contadores totalActiveMembers e totalPending.

**Camada:** API (dto). **Arquivo:** [dto/CommitteeResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/CommitteeResponseDTO.java#L9).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador da comissão. |
| `name` | `String` | Nome da comissão. |
| `description` | `String` | Descrição da comissão. |
| `organizationId` | `Long` | Identificador da organização da comissão. |
| `organizationName` | `String` | Nome da organização da comissão. |
| `totalActiveMembers` | `long` | Quantidade de integrantes ativos da comissão. |
| `totalPending` | `long` | Quantidade de vínculos da comissão ainda aguardando aceite do convidado ou aprovação da liderança. |
| `createdAt` | `LocalDateTime` | Instante de criação da comissão. |
| `presidentName` | `String` | Nome do presidente da comissão. |

## Métodos ou funções declarados

### `CommitteeResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeResponseDTO`: Instância de `CommitteeResponseDTO` inicializada com as entradas indicadas nesta linha.

### `withPresident`
Acrescenta a identificação do presidente à representação da comissão. Visibilidade: público.

#### Entrada
- `name: String` (Nome da comissão)

#### Retorno
- `CommitteeResponseDTO`: A mesma instância do DTO, com presidentName substituído pelo valor recebido, inclusive null.

### `fromEntity`
Monta o objeto de resposta a partir da entidade recebida. Visibilidade: público, estático.

#### Entrada
- `c: Committee` (Comissão da organização (tabela committees): nome, descrição, organização e data de criação; nome único por organização (uq_committee_org_name))
- `totalActive: long` (quantidade de integrantes ativos)
- `totalPending: long` (Quantidade de vínculos da comissão ainda aguardando aceite do convidado ou aprovação da liderança)

#### Retorno
- `CommitteeResponseDTO`: Novo DTO com dados da comissão/organização e os totais de ativos e pendentes recebidos; o nome do presidente não é preenchido por esta fábrica.

### `getId`
Retorna o campo `id`: identificador da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da comissão.

### `getName`
Retorna o campo `name`: nome da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da comissão.

### `getDescription`
Retorna o campo `description`: descrição da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Descrição da comissão.

### `getOrganizationId`
Retorna o campo `organizationId`: identificador da organização da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização da comissão.

### `getOrganizationName`
Retorna o campo `organizationName`: nome da organização da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização da comissão.

### `getTotalActiveMembers`
Retorna o campo `totalActiveMembers`: quantidade de integrantes ativos da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade de integrantes ativos da comissão.

### `getTotalPending`
Retorna o campo `totalPending`: quantidade de vínculos da comissão ainda aguardando aceite do convidado ou aprovação da liderança. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade de vínculos da comissão ainda aguardando aceite do convidado ou aprovação da liderança.

### `getCreatedAt`
Retorna o campo `createdAt`: instante de criação da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de criação da comissão.

### `getPresidentName`
Retorna o campo `presidentName`: nome do presidente da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome do presidente da comissão.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
