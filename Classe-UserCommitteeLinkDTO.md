Saída da consulta do RF13: uma comissão da organização com a situação do integrante nela.

**Camada:** API (dto). **Arquivo:** [dto/UserCommitteeLinkDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/UserCommitteeLinkDTO.java#L10).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `committeeId` | `Long` | Identificador da comissão do vínculo. |
| `committeeName` | `String` | Nome da comissão do vínculo. |
| `description` | `String` | Descrição da comissão. |
| `linked` | `boolean` | Indicação de vínculo existente. |
| `membershipStatus` | `CommitteeMembershipStatus` | Situação do vínculo com a comissão. |
| `role` | `CommitteeRole` | Papel da conta ou do vínculo. |
| `membershipId` | `Long` | Identificador do vínculo. |

## Métodos ou funções declarados

### `UserCommitteeLinkDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `UserCommitteeLinkDTO`: Instância de `UserCommitteeLinkDTO` inicializada com as entradas indicadas nesta linha.

### `UserCommitteeLinkDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `committeeId: Long` (Identificador da comissão do vínculo)
- `committeeName: String` (Nome da comissão do vínculo)
- `description: String` (Descrição da comissão)
- `linked: boolean` (Indicação de vínculo existente)
- `membershipStatus: CommitteeMembershipStatus` (Situação do vínculo com a comissão)
- `role: CommitteeRole` (Papel da conta ou do vínculo)
- `membershipId: Long` (Identificador do vínculo)

#### Retorno
- `UserCommitteeLinkDTO`: Instância de `UserCommitteeLinkDTO` inicializada com as entradas indicadas nesta linha.

### `getCommitteeId`
Retorna o campo `committeeId`: identificador da comissão do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da comissão do vínculo.

### `setCommitteeId`
Altera o campo `committeeId`: identificador da comissão do vínculo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (Identificador da comissão do vínculo)

#### Retorno
- `void`: sem valor de retorno.

### `getCommitteeName`
Retorna o campo `committeeName`: nome da comissão do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da comissão do vínculo.

### `setCommitteeName`
Altera o campo `committeeName`: nome da comissão do vínculo. Visibilidade: público.

#### Entrada
- `committeeName: String` (Nome da comissão do vínculo)

#### Retorno
- `void`: sem valor de retorno.

### `getDescription`
Retorna o campo `description`: descrição da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Descrição da comissão.

### `setDescription`
Altera o campo `description`: descrição da comissão. Visibilidade: público.

#### Entrada
- `description: String` (Descrição da comissão)

#### Retorno
- `void`: sem valor de retorno.

### `isLinked`
Retorna o indicador `linked`: indicação de vínculo existente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de vínculo existente.

### `setLinked`
Altera o campo `linked`: indicação de vínculo existente. Visibilidade: público.

#### Entrada
- `linked: boolean` (Indicação de vínculo existente)

#### Retorno
- `void`: sem valor de retorno.

### `getMembershipStatus`
Retorna o campo `membershipStatus`: situação do vínculo com a comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeMembershipStatus`: Situação do vínculo com a comissão.

### `setMembershipStatus`
Altera o campo `membershipStatus`: situação do vínculo com a comissão. Visibilidade: público.

#### Entrada
- `membershipStatus: CommitteeMembershipStatus` (Situação do vínculo com a comissão)

#### Retorno
- `void`: sem valor de retorno.

### `getRole`
Retorna o campo `role`: papel da conta ou do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeRole`: Papel da conta ou do vínculo.

### `setRole`
Altera o campo `role`: papel da conta ou do vínculo. Visibilidade: público.

#### Entrada
- `role: CommitteeRole` (Papel da conta ou do vínculo)

#### Retorno
- `void`: sem valor de retorno.

### `getMembershipId`
Retorna o campo `membershipId`: identificador do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do vínculo.

### `setMembershipId`
Altera o campo `membershipId`: identificador do vínculo. Visibilidade: público.

#### Entrada
- `membershipId: Long` (Identificador do vínculo)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
