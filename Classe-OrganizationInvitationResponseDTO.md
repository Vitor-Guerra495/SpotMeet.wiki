Dados do convite devolvidos ao líder e ao destinatário.

**Camada:** API (dto). **Arquivo:** [dto/OrganizationInvitationResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/OrganizationInvitationResponseDTO.java#L7).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador do convite para a organização. |
| `organizationId` | `Long` | Identificador da organização do convite. |
| `organizationName` | `String` | Nome da organização do convite. |
| `userId` | `Long` | Identificador da conta do convite para a organização. |
| `invitedById` | `Long` | Identificador de conta que enviou o convite. |
| `invitedByName` | `String` | Nome de conta que enviou o convite. |
| `status` | `InvitationStatus` | Situação do convite para a organização. |
| `createdAt` | `Instant` | Instante de criação do convite para a organização. |
| `expiresAt` | `Instant` | Instante de expiração do convite para a organização. |
| `respondedAt` | `Instant` | Instante em que a resposta foi registrada. |

## Métodos ou funções declarados

### `fromEntity`
Monta o objeto de resposta a partir da entidade recebida. Visibilidade: público, estático.

#### Entrada
- `invitation: OrganizationInvitation` (convite de participação)

#### Retorno
- `OrganizationInvitationResponseDTO`: Novo DTO com os identificadores da organização, destinatário e autor, nomes de organização/autor, situação e instantes de criação, expiração e resposta; resposta pode estar ausente.

### `getId`
Retorna o campo `id`: identificador do convite para a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do convite para a organização.

### `getOrganizationId`
Retorna o campo `organizationId`: identificador da organização do convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização do convite.

### `getOrganizationName`
Retorna o campo `organizationName`: nome da organização do convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização do convite.

### `getUserId`
Retorna o campo `userId`: identificador da conta do convite para a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da conta do convite para a organização.

### `getInvitedById`
Retorna o campo `invitedById`: identificador de conta que enviou o convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador de conta que enviou o convite.

### `getInvitedByName`
Retorna o campo `invitedByName`: nome de conta que enviou o convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome de conta que enviou o convite.

### `getStatus`
Retorna o campo `status`: situação do convite para a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `InvitationStatus`: Situação do convite para a organização.

### `getCreatedAt`
Retorna o campo `createdAt`: instante de criação do convite para a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Instant`: Instante de criação do convite para a organização.

### `getExpiresAt`
Retorna o campo `expiresAt`: instante de expiração do convite para a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Instant`: Instante de expiração do convite para a organização.

### `getRespondedAt`
Retorna o campo `respondedAt`: instante em que a resposta foi registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Instant`: Instante em que a resposta foi registrada.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
