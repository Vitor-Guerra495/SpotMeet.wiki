Resposta ao usuário (id, name, accessKey, ownerId, ownerName, createdAt, myRole, approved, status, moderationReason, resubmitted), sem o CNPJ; o motivo só vai ao dono e aos administradores.

**Camada:** API (dto). **Arquivo:** [dto/OrganizationResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/OrganizationResponseDTO.java#L12).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador da organização. |
| `name` | `String` | Nome da organização. |
| `accessKey` | `String` | Chave pública de acesso à organização, com prefixo #. |
| `ownerId` | `Long` | Identificador do dono da organização. |
| `ownerName` | `String` | Nome do dono da organização. |
| `createdAt` | `LocalDateTime` | Instante de criação da organização. |
| `myRole` | `String` | Papel do usuário atual na organização. |
| `approved` | `boolean` | Indica se a organização foi aprovada pelo administrador. |
| `status` | `String` | Situação da organização. |
| `moderationReason` | `String` | Justificativa da decisão administrativa sobre a organização. |
| `resubmitted` | `boolean` | Indicação de reenvio após uma recusa. |
| `listed` | `boolean` | Indicação de que a organização aparece na lista da aba Entrar. |

## Métodos ou funções declarados

### `getModerationReason`
Retorna o campo `moderationReason`: justificativa da decisão administrativa sobre a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Justificativa da decisão administrativa sobre a organização.

### `isResubmitted`
Retorna o indicador `resubmitted`: indicação de reenvio após uma recusa. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de reenvio após uma recusa.

### `isListed`
Retorna o indicador `listed`: indicação de que a organização aparece na lista da aba Entrar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de que a organização aparece na lista da aba Entrar.

### `forViewer`
Monta os dados da organização e o papel de quem consulta, respeitando a visibilidade da decisão administrativa. Visibilidade: público, estático.

#### Entrada
- `org: Organization` (organização a converter para a resposta da API)
- `viewer: User` (usuário que consulta os dados)

#### Retorno
- `OrganizationResponseDTO`: Novo DTO da organização; inclui o motivo de moderação apenas para o dono ou observador ADMIN/SYSADMIN.

### `OrganizationResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `OrganizationResponseDTO`: Instância de `OrganizationResponseDTO` inicializada com as entradas indicadas nesta linha.

### `fromEntity`
Monta o objeto de resposta a partir da entidade recebida. Visibilidade: público, estático.

#### Entrada
- `org: Organization` (organização a converter para a resposta da API)

#### Retorno
- `OrganizationResponseDTO`: Novo DTO com identidade, chave, dono, situação, visibilidade e indicação de reenvio; não inclui o motivo de moderação. Usa APPROVED/PENDING se a situação persistida estiver null.

### `getId`
Retorna o campo `id`: identificador da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização.

### `getName`
Retorna o campo `name`: nome da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização.

### `getAccessKey`
Retorna o campo `accessKey`: chave pública de acesso à organização, com prefixo #. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Chave pública de acesso à organização, com prefixo #.

### `getOwnerId`
Retorna o campo `ownerId`: identificador do dono da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do dono da organização.

### `getOwnerName`
Retorna o campo `ownerName`: nome do dono da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome do dono da organização.

### `getCreatedAt`
Retorna o campo `createdAt`: instante de criação da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de criação da organização.

### `getMyRole`
Retorna o campo `myRole`: papel do usuário atual na organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Papel do usuário atual na organização.

### `setMyRole`
Altera o campo `myRole`: papel do usuário atual na organização. Visibilidade: público.

#### Entrada
- `myRole: String` (Papel do usuário atual na organização)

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
Retorna o campo `status`: situação da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Situação da organização.

### `setStatus`
Altera o campo `status`: situação da organização. Visibilidade: público.

#### Entrada
- `status: String` (Situação da organização)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `OrganizationResponseDTO.MemberDTO`

Integrante da organização: conta, e-mail, papel e status de presença.

**Camada:** API (dto). **Arquivo:** [dto/OrganizationResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/OrganizationResponseDTO.java#L74).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta do integrante. |
| `name` | `String` | Nome do integrante. |
| `email` | `String` | E-mail do integrante da organização. |
| `role` | `String` | Papel da conta ou do vínculo. |
| `availabilityStatus` | `String` | Status de presença do integrante (PRESENT, AWAY, BUSY ou ONLINE), visto pelos demais membros; nulo vira PRESENT. |

### Métodos ou funções declarados

#### `MemberDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
- `userId: Long` (Identificador da conta do integrante)
- `name: String` (Nome do integrante)
- `email: String` (E-mail do integrante da organização)
- `role: String` (Papel da conta ou do vínculo)
- `availabilityStatus: User.AvailabilityStatus` (status de presença da conta do integrante; nulo é devolvido como PRESENT)

##### Retorno
- `MemberDTO`: Instância de `MemberDTO` inicializada com as entradas indicadas nesta linha.

#### `getUserId`
Retorna o campo `userId`: identificador da conta do integrante. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da conta do integrante.

#### `getName`
Retorna o campo `name`: nome do integrante. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do integrante.

#### `getEmail`
Retorna o campo `email`: e-mail do integrante da organização. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: E-mail do integrante da organização.

#### `getRole`
Retorna o campo `role`: papel da conta ou do vínculo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Papel da conta ou do vínculo.

#### `getAvailabilityStatus`
Retorna o campo `availabilityStatus`: status de presença do integrante (PRESENT, AWAY, BUSY ou ONLINE), visto pelos demais membros; nulo vira PRESENT. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Status de presença do integrante (PRESENT, AWAY, BUSY ou ONLINE), visto pelos demais membros; nulo vira PRESENT.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
