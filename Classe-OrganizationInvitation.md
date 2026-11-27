Entidade da tabela organization_invitations, com status PENDING, ACCEPTED ou REJECTED e prazo.

**Camada:** API (model). **Arquivo:** [model/OrganizationInvitation.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/OrganizationInvitation.java#L6).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único do convite para a organização, gerado automaticamente. |
| `organization` | `Organization` | Organização para a qual o usuário foi convidado. |
| `user` | `User` | Conta convidada para a organização. |
| `invitedBy` | `User` | Líder que enviou o convite. |
| `status` | `InvitationStatus` | `PENDING`, `ACCEPTED` ou `REJECTED`. Padrão `PENDING`, definido no Java. |
| `createdAt` | `Instant` | Data e hora (com fuso) do convite. |
| `expiresAt` | `Instant` | Data e hora (com fuso) em que o convite expira, 24 horas depois de criado. |
| `respondedAt` | `Instant` | Data e hora (com fuso) da resposta; nulo enquanto o convite está pendente. |

## Métodos ou funções declarados

### `getId`
Retorna o campo `id`: identificador único do convite para a organização, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único do convite para a organização, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único do convite para a organização, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único do convite para a organização, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getOrganization`
Retorna o campo `organization`: organização para a qual o usuário foi convidado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Organization`: Organização para a qual o usuário foi convidado.

### `setOrganization`
Altera o campo `organization`: organização para a qual o usuário foi convidado. Visibilidade: público.

#### Entrada
- `organization: Organization` (Organização para a qual o usuário foi convidado)

#### Retorno
- `void`: sem valor de retorno.

### `getUser`
Retorna o campo `user`: conta convidada para a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Conta convidada para a organização.

### `setUser`
Altera o campo `user`: conta convidada para a organização. Visibilidade: público.

#### Entrada
- `user: User` (Conta convidada para a organização)

#### Retorno
- `void`: sem valor de retorno.

### `getInvitedBy`
Retorna o campo `invitedBy`: líder que enviou o convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Líder que enviou o convite.

### `setInvitedBy`
Altera o campo `invitedBy`: líder que enviou o convite. Visibilidade: público.

#### Entrada
- `invitedBy: User` (Líder que enviou o convite)

#### Retorno
- `void`: sem valor de retorno.

### `getStatus`
Retorna o campo `status`: `PENDING`, `ACCEPTED` ou `REJECTED`. Padrão `PENDING`, definido no Java. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `InvitationStatus`: `PENDING`, `ACCEPTED` ou `REJECTED`. Padrão `PENDING`, definido no Java.

### `setStatus`
Altera o campo `status`: `PENDING`, `ACCEPTED` ou `REJECTED`. Padrão `PENDING`, definido no Java. Visibilidade: público.

#### Entrada
- `status: InvitationStatus` (`PENDING`, `ACCEPTED` ou `REJECTED`. Padrão `PENDING`, definido no Java)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedAt`
Retorna o campo `createdAt`: data e hora (com fuso) do convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Instant`: Data e hora (com fuso) do convite.

### `setCreatedAt`
Altera o campo `createdAt`: data e hora (com fuso) do convite. Visibilidade: público.

#### Entrada
- `createdAt: Instant` (Data e hora (com fuso) do convite)

#### Retorno
- `void`: sem valor de retorno.

### `getExpiresAt`
Retorna o campo `expiresAt`: data e hora (com fuso) em que o convite expira, 24 horas depois de criado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Instant`: Data e hora (com fuso) em que o convite expira, 24 horas depois de criado.

### `setExpiresAt`
Altera o campo `expiresAt`: data e hora (com fuso) em que o convite expira, 24 horas depois de criado. Visibilidade: público.

#### Entrada
- `expiresAt: Instant` (Data e hora (com fuso) em que o convite expira, 24 horas depois de criado)

#### Retorno
- `void`: sem valor de retorno.

### `getRespondedAt`
Retorna o campo `respondedAt`: data e hora (com fuso) da resposta; nulo enquanto o convite está pendente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Instant`: Data e hora (com fuso) da resposta; nulo enquanto o convite está pendente.

### `setRespondedAt`
Altera o campo `respondedAt`: data e hora (com fuso) da resposta; nulo enquanto o convite está pendente. Visibilidade: público.

#### Entrada
- `respondedAt: Instant` (Data e hora (com fuso) da resposta; nulo enquanto o convite está pendente)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `OrganizationInvitation.InvitationStatus`

Situação do convite para a organização.

**Camada:** API (model). **Arquivo:** [model/OrganizationInvitation.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/OrganizationInvitation.java#L39).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PENDING` | `InvitationStatus` | Convite para a organização aguardando decisão. |
| `ACCEPTED` | `InvitationStatus` | Convite para a organização aceito. |
| `REJECTED` | `InvitationStatus` | Convite para a organização recusado. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
