Resposta ao administrador, com e-mail do dono e CNPJ mascarados, motivo, justificativa e data do reenvio e totais de integrantes e de comissões.

**Camada:** API (dto). **Arquivo:** [dto/AdminOrganizationDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AdminOrganizationDTO.java#L12).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador da organização vista pelo administrador. |
| `name` | `String` | Nome da organização vista pelo administrador. |
| `accessKey` | `String` | Chave pública de acesso à organização, com prefixo #. |
| `ownerId` | `Long` | Identificador do dono da organização. |
| `ownerName` | `String` | Nome do dono da organização. |
| `ownerEmailMasked` | `String` | E-mail do dono com parte dos caracteres ocultos. |
| `cnpjMasked` | `String` | CNPJ com parte dos caracteres ocultos. |
| `approved` | `boolean` | Indica se a organização foi aprovada pelo administrador. |
| `status` | `String` | Situação da organização vista pelo administrador. |
| `moderationReason` | `String` | Justificativa da decisão administrativa sobre a organização. |
| `resubmissionNote` | `String` | Justificativa do responsável ao reenviar a organização. |
| `resubmittedAt` | `LocalDateTime` | Instante de reenvio para análise. |
| `createdAt` | `LocalDateTime` | Instante de criação da organização vista pelo administrador. |
| `totalMembers` | `int` | Quantidade total de integrantes consultados. |
| `totalCommittees` | `int` | Quantidade total de comissões consultadas. |

## Métodos ou funções declarados

### `getModerationReason`
Retorna o campo `moderationReason`: justificativa da decisão administrativa sobre a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Justificativa da decisão administrativa sobre a organização.

### `setModerationReason`
Altera o campo `moderationReason`: justificativa da decisão administrativa sobre a organização. Visibilidade: público.

#### Entrada
- `moderationReason: String` (Justificativa da decisão administrativa sobre a organização)

#### Retorno
- `void`: sem valor de retorno.

### `getResubmissionNote`
Retorna o campo `resubmissionNote`: justificativa do responsável ao reenviar a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Justificativa do responsável ao reenviar a organização.

### `setResubmissionNote`
Altera o campo `resubmissionNote`: justificativa do responsável ao reenviar a organização. Visibilidade: público.

#### Entrada
- `resubmissionNote: String` (Justificativa do responsável ao reenviar a organização)

#### Retorno
- `void`: sem valor de retorno.

### `getResubmittedAt`
Retorna o campo `resubmittedAt`: instante de reenvio para análise. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de reenvio para análise.

### `setResubmittedAt`
Altera o campo `resubmittedAt`: instante de reenvio para análise. Visibilidade: público.

#### Entrada
- `resubmittedAt: LocalDateTime` (Instante de reenvio para análise)

#### Retorno
- `void`: sem valor de retorno.

### `AdminOrganizationDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AdminOrganizationDTO`: Instância de `AdminOrganizationDTO` inicializada com as entradas indicadas nesta linha.

### `AdminOrganizationDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador da organização vista pelo administrador)
- `name: String` (Nome da organização vista pelo administrador)
- `accessKey: String` (Chave pública de acesso à organização, com prefixo #)
- `ownerId: Long` (Identificador do dono da organização)
- `ownerName: String` (Nome do dono da organização)
- `ownerEmailMasked: String` (E-mail do dono com parte dos caracteres ocultos)
- `cnpjMasked: String` (CNPJ com parte dos caracteres ocultos)
- `approved: boolean` (Indica se a organização foi aprovada pelo administrador)
- `status: String` (Situação da organização vista pelo administrador)
- `createdAt: LocalDateTime` (Instante de criação da organização vista pelo administrador)
- `totalMembers: int` (Quantidade total de integrantes consultados)
- `totalCommittees: int` (Quantidade total de comissões consultadas)

#### Retorno
- `AdminOrganizationDTO`: Instância de `AdminOrganizationDTO` inicializada com as entradas indicadas nesta linha.

### `getId`
Retorna o campo `id`: identificador da organização vista pelo administrador. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização vista pelo administrador.

### `setId`
Altera o campo `id`: identificador da organização vista pelo administrador. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador da organização vista pelo administrador)

#### Retorno
- `void`: sem valor de retorno.

### `getName`
Retorna o campo `name`: nome da organização vista pelo administrador. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização vista pelo administrador.

### `setName`
Altera o campo `name`: nome da organização vista pelo administrador. Visibilidade: público.

#### Entrada
- `name: String` (Nome da organização vista pelo administrador)

#### Retorno
- `void`: sem valor de retorno.

### `getAccessKey`
Retorna o campo `accessKey`: chave pública de acesso à organização, com prefixo #. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Chave pública de acesso à organização, com prefixo #.

### `setAccessKey`
Altera o campo `accessKey`: chave pública de acesso à organização, com prefixo #. Visibilidade: público.

#### Entrada
- `accessKey: String` (Chave pública de acesso à organização, com prefixo #)

#### Retorno
- `void`: sem valor de retorno.

### `getOwnerId`
Retorna o campo `ownerId`: identificador do dono da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do dono da organização.

### `setOwnerId`
Altera o campo `ownerId`: identificador do dono da organização. Visibilidade: público.

#### Entrada
- `ownerId: Long` (Identificador do dono da organização)

#### Retorno
- `void`: sem valor de retorno.

### `getOwnerName`
Retorna o campo `ownerName`: nome do dono da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome do dono da organização.

### `setOwnerName`
Altera o campo `ownerName`: nome do dono da organização. Visibilidade: público.

#### Entrada
- `ownerName: String` (Nome do dono da organização)

#### Retorno
- `void`: sem valor de retorno.

### `getOwnerEmailMasked`
Retorna o campo `ownerEmailMasked`: e-mail do dono com parte dos caracteres ocultos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail do dono com parte dos caracteres ocultos.

### `setOwnerEmailMasked`
Altera o campo `ownerEmailMasked`: e-mail do dono com parte dos caracteres ocultos. Visibilidade: público.

#### Entrada
- `ownerEmailMasked: String` (E-mail do dono com parte dos caracteres ocultos)

#### Retorno
- `void`: sem valor de retorno.

### `getCnpjMasked`
Retorna o campo `cnpjMasked`: CNPJ com parte dos caracteres ocultos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: CNPJ com parte dos caracteres ocultos.

### `setCnpjMasked`
Altera o campo `cnpjMasked`: CNPJ com parte dos caracteres ocultos. Visibilidade: público.

#### Entrada
- `cnpjMasked: String` (CNPJ com parte dos caracteres ocultos)

#### Retorno
- `void`: sem valor de retorno.

### `isApproved`
Retorna o indicador `approved`: indica se a organização foi aprovada pelo administrador. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indica se a organização foi aprovada pelo administrador.

### `setApproved`
Altera o campo `approved`: indica se a organização foi aprovada pelo administrador. Visibilidade: público.

#### Entrada
- `approved: boolean` (Indica se a organização foi aprovada pelo administrador)

#### Retorno
- `void`: sem valor de retorno.

### `getStatus`
Retorna o campo `status`: situação da organização vista pelo administrador. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Situação da organização vista pelo administrador.

### `setStatus`
Altera o campo `status`: situação da organização vista pelo administrador. Visibilidade: público.

#### Entrada
- `status: String` (Situação da organização vista pelo administrador)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedAt`
Retorna o campo `createdAt`: instante de criação da organização vista pelo administrador. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de criação da organização vista pelo administrador.

### `setCreatedAt`
Altera o campo `createdAt`: instante de criação da organização vista pelo administrador. Visibilidade: público.

#### Entrada
- `createdAt: LocalDateTime` (Instante de criação da organização vista pelo administrador)

#### Retorno
- `void`: sem valor de retorno.

### `getTotalMembers`
Retorna o campo `totalMembers`: quantidade total de integrantes consultados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade total de integrantes consultados.

### `setTotalMembers`
Altera o campo `totalMembers`: quantidade total de integrantes consultados. Visibilidade: público.

#### Entrada
- `totalMembers: int` (Quantidade total de integrantes consultados)

#### Retorno
- `void`: sem valor de retorno.

### `getTotalCommittees`
Retorna o campo `totalCommittees`: quantidade total de comissões consultadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade total de comissões consultadas.

### `setTotalCommittees`
Altera o campo `totalCommittees`: quantidade total de comissões consultadas. Visibilidade: público.

#### Entrada
- `totalCommittees: int` (Quantidade total de comissões consultadas)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
